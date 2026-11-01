---
title: Use case — IoT, thiết bị và đa giao thức (MQTT, STOMP, AMQP 1.0)
chapter: 13
status: final
updated: 2026-10-09
---

# 13. Use case — IoT, thiết bị và đa giao thức (MQTT, STOMP, AMQP 1.0)

> **Tóm tắt** — Khi nguồn message là thiết bị hoặc trình duyệt, giao thức không còn là AMQP mà là MQTT, STOMP, WebSocket. Luận điểm: lợi thế riêng của RabbitMQ trong IoT là một broker vừa nhận MQTT từ thiết bị vừa phục vụ AMQP cho backend. MQTT topic được ánh xạ thẳng sang topic exchange, nên không cần dựng cầu nối giữa hai hệ thống. Khi cần đầy đủ tính năng MQTT (QoS 2, shared subscription, retained message nhân bản), hoặc khi số kết nối vượt khỏi vùng đã có số đo công khai cho RabbitMQ (khoảng 1 triệu), broker MQTT chuyên dụng vẫn hơn. Đọc xong, bạn biết RabbitMQ đủ cho dự án IoT của mình tới đâu và ranh giới để chuyển sang EMQX/HiveMQ hoặc kiến trúc hai tầng.
>
> **Tiền đề** — [Chương 2](./02-amqp-routing-model.md), [Chương 8](./08-clustering-ha.md)
>
> **Câu hỏi chương này trả lời**
> - MQTT đi vào RabbitMQ thế nào, và message MQTT tới consumer AMQP ra sao?
> - RabbitMQ hỗ trợ và *không* hỗ trợ những phần nào của MQTT?
> - Chi phí bộ nhớ mỗi kết nối là bao nhiêu, và nó quyết định quy mô ra sao?
> - Khi nào cần broker MQTT chuyên dụng, khi nào cần Kafka phía sau?

## 13.1 Khái niệm & bài toán gốc

Thiết bị IoT có ràng buộc mà backend không có: mạng chập chờn, băng thông đắt, CPU và RAM ít, và *số lượng rất lớn*: hàng trăm nghìn tới hàng triệu kết nối gần như luôn mở, mỗi kết nối chỉ gửi vài message mỗi phút. MQTT được thiết kế cho đúng hoàn cảnh này: header nhỏ, [QoS](./appendix-a-glossary.md#mqtt-qos) theo từng message, will message khi thiết bị mất kết nối bất thường, [retained message](./appendix-a-glossary.md#retained-message) để thiết bị mới kết nối nhận ngay giá trị gần nhất.

Backend lại nói AMQP, Kafka hoặc HTTP. Kiến trúc phổ biến vì vậy có hai tầng: một broker MQTT nhận thiết bị, cộng một cầu nối (connector, bridge) đẩy dữ liệu vào hệ thống backend. Mỗi tầng là một hệ thống phải vận hành, và cầu nối là chỗ có thể mất hoặc trùng message: nó consume từ broker A rồi publish sang hệ B; nếu ack phía A trước khi B xác nhận thì crash giữa chừng làm mất message, còn nếu ack sau thì crash sau khi B đã nhận làm message bị gửi lại.

Kafka không phải nơi để thiết bị kết nối trực tiếp: client Kafka nặng (partition, offset, rebalance), và giao thức không có will message hay retained message. Confluent MQTT Proxy, lớp giúp thiết bị nói MQTT với Kafka, đã bị **deprecated từ Confluent Platform 7.9**; Confluent khuyến nghị dùng MQTT Source/Sink connector cùng một broker MQTT.

## 13.2 Cơ chế hoạt động

### 13.2.1 MQTT trong RabbitMQ

Plugin MQTT nằm sẵn trong bản phân phối chính nhưng phải bật (`rabbitmq-plugins enable rabbitmq_mqtt`; Web MQTT là plugin `rabbitmq_web_mqtt` riêng), hỗ trợ MQTT 3.1, 3.1.1 và 5.0. Cơ chế ánh xạ:

- **Publish**: MQTT topic `factory/line1/temp` trở thành routing key `factory.line1.temp` (dấu `/` thành `.`) và được publish vào exchange mặc định **`amq.topic`** (đổi bằng `mqtt.exchange`).
- **Subscribe**: mỗi subscription tạo một queue bind vào `amq.topic` với binding key tương ứng. Wildcard MQTT `+` (một cấp) và `#` (nhiều cấp) tương ứng với `*` và `#` của topic exchange. Đây là suy luận từ ngữ nghĩa topic exchange; các trường hợp biên như cấp rỗng (`a//b`), topic bắt đầu bằng `$` hay topic chứa dấu `.` chưa được kiểm chứng ở đây, hãy test nếu bạn phụ thuộc vào chúng.
- **Loại queue**: subscription QoS 0 của session không được giữ lại (MQTT 5 session expiry = 0, hoặc MQTT 3.1.1 CleanSession = 1, tức broker không giữ session sau khi client ngắt) dùng loại queue ảo `rabbit_mqtt_qos0_queue`. Nó không phải một process và không ghi đĩa; message đi thẳng tới process của connection. Subscription QoS 1 mặc định dùng classic queue; đặt `mqtt.durable_queue_type = quorum` để dùng quorum queue, nhưng docs nói chỉ dùng được với *cluster mới*: loại của một queue đã tồn tại không đổi được, nên session cũ (classic) gặp lỗi không khớp loại khi khai báo lại. Mỗi subscription QoS 1 trên quorum queue cũng là một nhóm Raft riêng, tốn kém khi thiết bị kết nối/ngắt liên tục.

Hệ quả quan trọng nhất: **message MQTT là message của topic exchange**. Một consumer AMQP ở backend chỉ cần bind một queue vào `amq.topic` với `factory.*.temp` là nhận dữ liệu từ hàng nghìn thiết bị, không cầu nối, không bản sao thứ hai. Ngược lại, backend publish vào `amq.topic` với routing key `device.42.cmd` thì thiết bị subscribe `device/42/cmd` nhận được ngay.

```mermaid
flowchart LR
  D1[thiết bị MQTT] -->|"PUBLISH factory/line1/temp (QoS 1)"| AT{{amq.topic}}
  D2[thiết bị MQTT] -->|"PUBLISH factory/line2/temp"| AT
  AT -->|"factory.*.temp"| Q1[(quorum queue: telemetry)]
  Q1 --> B[consumer AMQP / Spring]
  B -->|"publish rk=device.42.cmd"| AT
  AT -->|"subscription device/42/cmd"| D3[thiết bị 42]
  AT -->|"factory.#"| S[(stream: lịch sử telemetry)]
```

### 13.2.2 Native MQTT và chi phí mỗi kết nối

RabbitMQ 3.12 viết lại plugin MQTT thành "native MQTT": mỗi kết nối MQTT chỉ còn một Erlang process, thay vì 22 process như ở 3.11. Blog chính thức đo trên cluster 3 node: **1 triệu kết nối dùng tổng 18,7 GiB bộ nhớ ở 3.12, so với 301,1 GiB ở 3.11**, giảm khoảng 94%. Chia ra, mỗi kết nối tốn khoảng 19 KiB. Đây là phép chia của mình từ số liệu blog, không phải con số blog công bố, và nó phụ thuộc mẫu tải của bài test. Cùng blog, throughput QoS 1 trong một kịch bản cụ thể tăng từ 13.247 lên 17.995 message/giây. Docs không công bố giới hạn kết nối tối đa; con số đã kiểm chứng duy nhất mình có là bài test 1 triệu kết nối.

Docs đưa vài mẹo cho số kết nối lớn: tắt thu thập số liệu của management plugin (chương 9), ưu tiên QoS 0 nếu chấp nhận được, giảm kích thước TCP buffer, giảm số cấp của topic, và tăng giới hạn process của Erlang.

### 13.2.3 MQTT 5 và những gì không có

MQTT 5.0 được hỗ trợ từ RabbitMQ **3.13**. Các tính năng có: message expiry, subscription identifier, subscription options (No Local, Retain As Published, Retain Handling), reason code, user property, payload format indicator và content type, request-response (response topic, correlation data), topic alias, receive maximum, maximum packet size, session expiry, will delay.

Những gì **không có**, và đây là các điểm quyết định khi so với broker chuyên dụng:

- **QoS 2 không được hỗ trợ.** Client MQTT 3.x yêu cầu QoS 2 sẽ bị hạ xuống QoS 1. Client MQTT 5 publish QoS 2 bị ngắt kết nối với reason code 155. Blog MQTT 5 của RabbitMQ nói broker quảng bá Maximum QoS = 1; hành vi với *subscribe* QoS 2 hãy kiểm tra trên phiên bản của bạn.
- **Shared subscription không được hỗ trợ** (docs 4.3 vẫn ghi như vậy). Muốn nhiều backend chia tải một luồng MQTT, hãy để consumer AMQP đọc chung một queue bind vào `amq.topic`. Cách này hoạt động tốt vì đó là competing consumers thông thường.
- **Retained message là node-local.** Store dùng ETS (RAM) hoặc DETS (đĩa, giới hạn 2 GB mỗi vhost), **không nhân bản** và không truy vấn chéo node. Thiết bị kết nối lại vào node khác sẽ không thấy retained message đã lưu ở node cũ. Trong cluster có load balancer phía trước, đây là giới hạn nghiêm trọng nếu ứng dụng phụ thuộc vào retained message.
- Enhanced authentication (xác thực lại qua gói AUTH) của MQTT 5 không nằm trong danh sách hỗ trợ.

"Shared subscription" ở đây là tính năng MQTT 5 cho nhiều client cùng subscribe `$share/<group>/<topic>`, mỗi message chỉ tới một client trong nhóm, tức competing consumers phía MQTT.

### 13.2.4 STOMP, WebSocket, AMQP 1.0

- **STOMP** (1.0–1.2, cổng 61613): giao thức văn bản đơn giản, destination ánh xạ vào exchange/queue (`/exchange/...`, `/queue/...`, `/amq/queue/...`, `/topic/...`, `/temp-queue/...`).
- **Web MQTT** (cổng 15675, đường dẫn `/ws`) và **Web STOMP**: MQTT/STOMP qua WebSocket cho trình duyệt. Tính tới 4.3, docs vẫn liệt kê các plugin này và không có thông báo deprecated.
- **AMQP 1.0** native từ 4.0: tích hợp với hệ thống và client nói AMQP 1.0. Benchmark chính thức (bản beta 4.0, một node trên Intel NUC, client cùng máy, nên chỉ để so sánh tương đối) cho classic queue 99.413 message/giây so với 21.790 ở 3.13. Với 40.000 kết nối, bộ nhớ là 5,33 GB so với 12,07 GB.

Tất cả đi vào cùng một mô hình exchange/queue. Một message có thể vào bằng MQTT và ra bằng AMQP 0-9-1, STOMP hoặc AMQP 1.0.

## 13.3 Ví dụ thực tế

Bối cảnh: nhà máy với 40.000 cảm biến gửi nhiệt độ/rung mỗi 10 giây (khoảng 4.000 message/giây), 2.000 bộ điều khiển nhận lệnh từ backend, và dashboard web hiển thị realtime cho khoảng 200 kỹ sư. Backend Java/Spring. Đội vận hành 3 người.

```ini
# rabbitmq.conf — cluster mới, trước khi thiết bị kết nối
mqtt.durable_queue_type = quorum
mqtt.exchange = amq.topic
management_agent.disable_metrics_collector = true   # đã có Prometheus (chương 9)
```

```java
@Configuration
class FactoryTelemetry {

    @Bean
    Declarables telemetryTopology() {
        TopicExchange amqTopic = new TopicExchange("amq.topic");     // exchange sẵn có
        Queue alerts = QueueBuilder.durable("telemetry.vibration-alerts").quorum().build();
        Queue history = QueueBuilder.durable("telemetry.history").stream()
            .withArgument("x-max-age", "7D").build();
        return new Declarables(alerts, history,
            // Cảm biến publish MQTT "factory/<line>/<sensor>/vibration"
            BindingBuilder.bind(alerts).to(amqTopic).with("factory.*.*.vibration"),
            BindingBuilder.bind(history).to(amqTopic).with("factory.#"));
    }
}

@Component
class CommandSender {
    private final RabbitTemplate rabbit;
    CommandSender(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    // Bộ điều khiển 42 subscribe MQTT "ctrl/42/cmd" → routing key "ctrl.42.cmd"
    // Command: record của bạn, serialize bằng một JSON MessageConverter.
    void send(int controllerId, Command cmd) {
        rabbit.convertAndSend("amq.topic", "ctrl." + controllerId + ".cmd", cmd);
    }
}
```

Lý do thiết kế:

- **Một broker cho cả ba tầng**: cảm biến (MQTT), backend (AMQP), dashboard (Web MQTT). Với đội vận hành 3 người, bỏ được một broker MQTT riêng và một connector là lợi thế lớn nhất.
- **40.000 kết nối nằm xa vùng giới hạn**: theo số liệu native MQTT (khoảng 19 KiB mỗi kết nối, phép chia ở mục 13.2.2), 40.000 × ~19 KiB ≈ 0,75 GiB trên toàn cluster, khoảng 250 MiB mỗi node nếu chia đều. Chưa tính 2.000 subscription QoS 1 của bộ điều khiển: trên quorum queue đó là 2.000 nhóm Raft × 3 replica. Vẫn phải đo trên tải thật.
- **Quorum queue cho subscription QoS 1 và cho cảnh báo rung**: cảnh báo không được mất khi node chết. Cấu hình `mqtt.durable_queue_type` phải đặt *trước* khi có thiết bị.
- **Stream `telemetry.history` thay vì ghi lịch sử bằng nhiều queue**: một bản ghi, nhiều nhóm đọc (phân tích, dashboard lịch sử) theo offset (chương 3, chương 14).
- **Không dựa vào retained message** cho trạng thái bộ điều khiển: retained là node-local. Trạng thái gần nhất được lưu ở backend, và thiết bị hỏi khi kết nối lại.
- **Lệnh điều khiển là QoS 1**: RabbitMQ không có QoS 2, nên bộ điều khiển phải xử lý lệnh idempotent (theo id lệnh).

## 13.4 Trade-off & so sánh

| Lựa chọn | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| RabbitMQ (native MQTT + AMQP) | MQTT ánh xạ vào topic exchange; một broker cho thiết bị và backend | Tới khoảng một triệu kết nối (vùng có số đo công khai); backend AMQP; đội nhỏ; QoS 0/1 là đủ | Cần QoS 2, shared subscription, retained message nhân bản; vượt xa 1 triệu kết nối (chưa có số đo) | Thấp (một hệ thống) |
| EMQX | Broker MQTT chuyên dụng, cluster | Quy mô rất lớn; đủ tính năng MQTT 5. Claim của vendor: 100 triệu kết nối trên 23 node | Backend vẫn cần cầu nối sang AMQP/Kafka | Trung bình–cao (thêm hệ thống + connector) |
| HiveMQ | Broker MQTT chuyên dụng, thương mại/OSS | Quy mô rất lớn, hỗ trợ doanh nghiệp. Claim của vendor: 200 triệu kết nối trên 40 node | Chi phí licence; cầu nối backend | Trung bình–cao |
| Mosquitto | Broker MQTT một node, nhẹ (theo so sánh của EMQX — một đối thủ) | Edge, gateway, thử nghiệm | Không có clustering native; quy mô hạn chế | Thấp |
| NATS (MQTT) | MQTT 3.1.1 trên NATS, cần JetStream; QoS 0/1/2 (QoS 2 từ 2.10) | Đã dùng NATS; cần QoS 2 trong một hệ nhẹ | Không có MQTT 5 | Thấp–trung bình |
| Broker MQTT + Kafka phía sau | Thiết bị → MQTT broker → connector → Kafka | Lưu trữ dài, xử lý stream quy mô lớn | Ba thành phần; cầu nối là chỗ trùng/mất message | Cao |

**Khuyến nghị.** Với dự án IoT nằm trong vùng đã có số đo (bằng chứng công khai cho RabbitMQ dừng ở 1 triệu kết nối trên cluster 3 node), backend AMQP/Java, và QoS 0/1 là đủ, **RabbitMQ là lựa chọn mặc định**. Một hệ thống thay vì hai (broker MQTT + connector), hoặc ba nếu backend là Kafka, là lợi thế vận hành lớn. Mình chuyển sang broker MQTT chuyên dụng (EMQX/HiveMQ) khi gặp *một trong* các điều kiện: cần QoS 2 hoặc shared subscription theo đúng chuẩn; ứng dụng phụ thuộc retained message trong cluster có load balancer; hoặc số kết nối vượt xa 1 triệu, vùng mà RabbitMQ chưa có số đo còn EMQX/HiveMQ có số đo vendor ở 100–200 triệu. Khi dữ liệu thiết bị cần lưu dài hạn và xử lý stream lớn, đặt Kafka *phía sau* tầng broker, không đặt thay nó.

## 13.5 Best practices

- **Chọn `mqtt.durable_queue_type` trước khi có thiết bị kết nối.** Vì sao: docs nói đổi sang quorum chỉ an toàn trên cluster mới. Khi không áp dụng: mọi subscription là QoS 0.
- **Không phụ thuộc retained message trong cluster có load balancer.** Vì sao: retained store là node-local, không nhân bản. Khi không áp dụng: cluster một node, hoặc mọi publisher và subscriber của cùng một topic retained luôn kết nối vào cùng một node.
- **Thiết kế lệnh tới thiết bị idempotent.** Vì sao: tối đa QoS 1 → at-least-once → có thể trùng. Khi không áp dụng: lệnh tự nhiên idempotent ("đặt nhiệt độ = 22").
- **Giữ số cấp topic nhỏ và cấu trúc ổn định.** Vì sao: topic ánh xạ thành routing key (chương 11: routing key là schema); docs khuyến nghị ít cấp cho quy mô lớn. Khi không áp dụng: vài nghìn kết nối và ít binding, khi chi phí khớp không đáng kể.
- **Tắt thu thập số liệu management khi số kết nối lớn.** Vì sao: thu thập số liệu theo từng kết nối tốn tài nguyên broker. Khi không áp dụng: vài nghìn kết nối.

## 13.6 Lỗi thường gặp trong production

- **Triệu chứng**: thiết bị mới kết nối không nhận giá trị retained, nhưng chỉ thỉnh thoảng. **Nguyên nhân**: retained store node-local; thiết bị được load balancer đưa tới node khác với node đã lưu. **Phát hiện**: so sánh node kết nối của publisher retained và subscriber. **Khắc phục**: không dựa vào retained; hoặc cố định thiết bị theo node; hoặc broker MQTT chuyên dụng.
- **Triệu chứng**: client MQTT 5 bị ngắt kết nối ngay khi publish QoS 2, reason code 155. **Nguyên nhân**: RabbitMQ không hỗ trợ QoS 2. **Phát hiện**: log broker; cấu hình client. **Khắc phục**: dùng QoS 1 và idempotency.
- **Triệu chứng**: bộ nhớ broker tăng mạnh khi đội thiết bị kết nối lại hàng loạt sau sự cố mạng. **Nguyên nhân**: kết nối và subscription được tạo đồng loạt (thundering herd); thu thập số liệu theo kết nối. **Phát hiện**: tốc độ mở kết nối; bộ nhớ theo thời gian. **Khắc phục**: thiết bị reconnect với jitter/backoff; tắt metrics collector; tăng giới hạn process Erlang theo docs.
- **Triệu chứng**: sau khi đổi `mqtt.durable_queue_type` trên cluster đang chạy, thiết bị cũ kết nối lại bị lỗi khi khôi phục session. **Nguyên nhân**: loại của queue đã tồn tại không đổi được; queue subscription cũ là classic, cấu hình mới yêu cầu quorum. **Phát hiện**: lỗi không khớp loại queue trong log; liệt kê queue có tiền tố `mqtt-subscription-` thấy cả classic lẫn quorum. **Khắc phục**: chuyển đổi bằng blue-green (chương 8).

## 13.7 Câu hỏi Senior/Architect

1. Vì sao ánh xạ MQTT topic → topic exchange là lợi thế kiến trúc, không chỉ là tiện ích? *Ý chính*: không cầu nối, không bản sao thứ hai, backend dùng routing AMQP đầy đủ.
2. Ước lượng bộ nhớ cho 500.000 kết nối MQTT trên RabbitMQ. Bạn tin con số đó tới đâu? *Ý chính*: suy ra từ blog (18,7 GiB / 1 triệu); phụ thuộc mẫu tải; phải đo.
3. Ba giới hạn MQTT của RabbitMQ có thể buộc bạn chọn EMQX/HiveMQ là gì? *Ý chính*: QoS 2, shared subscription, retained không nhân bản; quy mô.
4. Thiết kế đường lệnh từ backend xuống 2.000 bộ điều khiển với at-least-once. *Ý chính*: routing key theo id, QoS 1, idempotency theo id lệnh.
5. Khi nào nên đặt Kafka sau tầng broker IoT, và vì sao không cho thiết bị nói thẳng với Kafka? *Ý chính*: lưu dài, xử lý stream; client Kafka nặng, không có tính năng MQTT; MQTT Proxy đã deprecated.
6. Bạn có hàng nghìn gateway ở các cửa hàng, mạng không ổn định. Kết hợp broker tại edge với cluster trung tâm thế nào? *Ý chính*: broker cục bộ + shovel/federation (chương 8), at-least-once, chịu được mất liên kết.

## Nguồn tham khảo

- RabbitMQ docs — MQTT Plugin: https://www.rabbitmq.com/docs/mqtt
- RabbitMQ blog — Serving Millions of Clients with Native MQTT (2023-03-21): https://www.rabbitmq.com/blog/2023/03/21/native-mqtt
- RabbitMQ blog — MQTT 5.0 support (2023-07-21): https://www.rabbitmq.com/blog/2023/07/21/mqtt5
- RabbitMQ blog — RabbitMQ 3.13.0 announcement (2024-03-11): https://www.rabbitmq.com/blog/2024/03/11/rabbitmq-3.13.0-announcement
- RabbitMQ docs — STOMP Plugin: https://www.rabbitmq.com/docs/stomp
- RabbitMQ docs — Web MQTT Plugin: https://www.rabbitmq.com/docs/web-mqtt
- RabbitMQ blog — AMQP 1.0 benchmarks (2024-08-21): https://www.rabbitmq.com/blog/2024/08/21/amqp-benchmarks
- RabbitMQ blog — Native AMQP 1.0 (2024-08-05): https://www.rabbitmq.com/blog/2024/08/05/native-amqp
- EMQX — Reaching 100M MQTT connections with EMQX 5.0 (claim của vendor): https://www.emqx.com/en/blog/reaching-100m-mqtt-connections-with-emqx-5-0
- HiveMQ — 200 million concurrent connections (claim của vendor): https://www.hivemq.com/news/hivemq-achieves-200-million-concurrent-connections-mqtt-platform/
- EMQX — Mosquitto pros and cons (nguồn từ đối thủ cạnh tranh): https://www.emqx.com/en/blog/mosquitto-mqtt-broker-pros-cons-tutorial-and-modern-alternatives
- NATS server — MQTT README: https://github.com/nats-io/nats-server/blob/main/server/README-MQTT.md
- Confluent Platform — Deprecations (MQTT Proxy): https://docs.confluent.io/platform/current/deprecations.html
