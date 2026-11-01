---
title: Khi nào KHÔNG dùng RabbitMQ — anti-use-case, ma trận quyết định, kiến trúc lai
chapter: 15
status: final
updated: 2026-10-09
---

# 15. Khi nào KHÔNG dùng RabbitMQ — anti-use-case, ma trận quyết định, kiến trúc lai

> **Tóm tắt** — Chương 10–14 nói RabbitMQ thắng ở đâu; chương này là đối trọng: RabbitMQ thua ở đâu, và gom mọi kết luận thành một ma trận quyết định. Luận điểm (opinion): "RabbitMQ hay Kafka" thường là câu hỏi sai. Câu hỏi đúng là hệ thống cần queue hay log, rồi mới tới ràng buộc vận hành của tổ chức, và với đa số hệ thống backend câu trả lời là cả hai, mỗi cái một vai trò. Đọc xong, bạn chọn được công nghệ cho một tập yêu cầu cụ thể, biết khi nào kết hợp, và đọc được benchmark công khai mà không bị dắt mũi.
>
> **Tiền đề** — [Chương 1](./01-broker-model.md), [Chương 10](./10-usecase-task-queue.md)–[Chương 14](./14-usecase-ordering-streams.md)
>
> **Câu hỏi chương này trả lời**
> - Những use case nào RabbitMQ thua vì lý do cơ chế, không phải vì cấu hình?
> - Với từng nhu cầu, công nghệ nào là mặc định hợp lý?
> - Kiến trúc lai RabbitMQ + Kafka nên vẽ ranh giới ở đâu?
> - Đọc benchmark "X nhanh hơn Y" thế nào cho đúng?

## 15.1 Khái niệm & bài toán gốc

Mọi chương use case trước đều có một mục "khi nào thua". Gom lại, chúng quy về đúng hai trục của chương 1: **mô hình dữ liệu** (queue hay log) và **nơi định tuyến** (broker hay consumer), cộng thêm trục thứ ba ít được nói tới nhưng thường là trục quyết định: **ai vận hành**.

Lý do chương này tồn tại: một bộ tài liệu chỉ liệt kê điểm mạnh của RabbitMQ sẽ đẩy người đọc tới việc dùng nó cho cả những bài toán nó làm kém. Các lỗi thiết kế tốn kém nhất mà mình gặp không đến từ cấu hình sai, mà đến từ chọn sai *mô hình*: dùng queue làm kho sự kiện, rồi một năm sau cần đọc lại lịch sử.

## 15.2 Cơ chế hoạt động

### 15.2.1 Anti-use-case và lý do cơ chế

| Nhu cầu | Vì sao RabbitMQ thua | Cơ chế gốc | Lựa chọn tốt hơn |
|---|---|---|---|
| Event store / nguồn sự thật dài hạn | Queue xoá khi ack; stream không có compaction, không có tiered storage | Mô hình queue; stream giới hạn bởi đĩa cục bộ (chương 3, 14) | Kafka (compaction, tiered storage), hoặc DB chuyên dụng |
| Stream processing (join, window, stateful) | Không có hệ sinh thái tương đương Kafka Streams/Flink/Connect | Hệ sinh thái, không phải broker | Kafka + Flink/Kafka Streams |
| Backlog khổng lồ làm buffer dài ngày | Chi phí queue tăng theo backlog; alarm chặn toàn cluster | Chương 1 (chi phí theo backlog), chương 7 (alarm) | Log có retention: Kafka, hoặc stream nếu vừa đĩa |
| Fan-in throughput rất cao cho analytics, đọc tuần tự | Trạng thái per-message và routing là chi phí thừa khi không ai cần | Mô hình queue | Kafka; RabbitMQ stream nếu đã có RabbitMQ |
| Active-active đa vùng, RPO = 0 (RPO: lượng dữ liệu tối đa được phép mất khi sự cố) | Cluster cho LAN; federation/shovel bất đồng bộ | Raft qua WAN (chương 8) | Không broker nào trong bộ này cho RPO = 0 qua WAN mà không trả bằng latency ghi đồng bộ liên vùng. Thực tế: chấp nhận RPO > 0 (federation/shovel, Pulsar geo-replication tích hợp sẵn), hoặc đưa bảo đảm xuống tầng DB/ứng dụng |
| Đội không muốn vận hành broker | Self-hosted cần người hiểu Raft, alarm, nâng cấp | Vận hành | SQS/SNS; hoặc RabbitMQ managed (Amazon MQ, CloudAMQP) |
| IoT hàng chục triệu kết nối, cần QoS 2 | Không có QoS 2, shared subscription; retained node-local | Plugin MQTT (chương 13) | EMQX, HiveMQ |

### 15.2.2 Bức tranh của các đối thủ, tính tới 2026-10

- **Kafka**: chỉ còn KRaft (metadata dựa trên Raft, không còn ZooKeeper) từ 4.0. [Share group](./appendix-a-glossary.md#share-group-kafka) production-ready từ 4.2 mang ngữ nghĩa queue (ack từng record, không bảo đảm thứ tự, delivery count chỉ xấp xỉ), nhưng chưa có DLQ (dự kiến 4.4, chưa phát hành) và không có routing kiểu exchange. Tiered storage production-ready từ 3.9. Tài liệu KRaft của Confluent nêu thử nghiệm 2 triệu partition trên một cluster (gấp 10 lần giới hạn thời ZooKeeper); đây là giới hạn ở tầng metadata, không phải con số nên đặt cho production.
- **Pulsar**: log với storage tách khỏi broker (BookKeeper), bốn subscription type (exclusive, shared, failover, key_shared) phủ cả ngữ nghĩa queue lẫn log; multi-tenancy, tiered storage và geo-replication là tính năng tích hợp. Đổi lại: nhiều thành phần để vận hành. Các chi tiết BookKeeper/tiered/geo-replication ở đây là kiến thức nền, mình không xác minh lại cho bộ tài liệu này.
- **NATS JetStream**: lưu trữ và ack trên nền subject của NATS; consumer push/pull; có KV và Object store. Nhẹ, hợp edge. MQTT 3.1.1 với QoS 0/1/2.
- **Redis Streams**: consumer group, Pending Entries List, `XAUTOCLAIM`. Độ bền phụ thuộc cấu hình persistence: mặc định `appendfsync everysec` có thể mất khoảng 1 giây dữ liệu khi crash.
- **SQS/SNS**: không phải vận hành. SQS: message tối đa 1 MiB (từ 08/2025), retention tối đa 14 ngày, visibility timeout tối đa 12 giờ, delay tối đa 15 phút. FIFO: 300 giao dịch/giây mỗi API action, 3.000 message/giây với batch; chế độ high-throughput tuỳ region, tối đa 70.000 giao dịch/giây ở vài region lớn. SNS filter policy lọc được theo body.

### 15.2.3 Đọc benchmark công khai

Benchmark được trích dẫn nhiều nhất là bài của Confluent (08/2020), dựng trên OpenMessaging Benchmark: Kafka đạt đỉnh 605 MB/s, Pulsar 305 MB/s, RabbitMQ khoảng 38 MB/s. Ba điều cần biết trước khi dùng con số này:

1. **Phiên bản đã lỗi thời với 4.x**: bài dùng RabbitMQ 3.8.5 với *mirrored queue*. Quorum queue đã có từ 3.8 nhưng không được đo; stream (3.9) và native AMQP 1.0 (4.0) ra đời sau đó; mirrored queue đã bị bỏ ở 4.0.
2. **Vendor tự đo**: Confluent là công ty thương mại hoá Kafka. StreamNative (Pulsar, cũng là bên có lợi ích) phản bác rằng bài đo cho Pulsar độ bền đồng bộ còn Kafka độ bền bất đồng bộ (Kafka ack trước khi fsync), và tham số thử nghiệm quá hẹp.
3. **So sánh sai mô hình**: đo throughput append tuần tự là đo đúng thứ log giỏi. Benchmark đó không đo chi phí ack từng message, routing, hay retry, là những thứ queue làm mà log không làm.

Quy tắc đọc benchmark: kiểm tra phiên bản, cấu hình độ bền (fsync, replication, ack), kích thước batch và message, ai trả tiền làm benchmark, và *thao tác được đo có phải thao tác hệ thống của bạn cần không*. Trang so sánh chính thức của RabbitMQ (cũng là vendor) viết rằng không bên nào có lợi thế tốc độ mang tính cấu trúc ("Neither has a structural speed advantage over the other here") và nêu số liệu stream mà không công bố setup, nên hãy đọc nó với cùng mức hoài nghi. Khi tự đo, dùng PerfTest (công cụ đo tải chính thức của RabbitMQ) hoặc OMB (OpenMessaging Benchmark, công cụ của bài Confluent) với cấu hình độ bền thật của bạn.

## 15.3 Ví dụ thực tế

Bối cảnh: một công ty thương mại điện tử cỡ vừa, khoảng 40 service, đội platform 4 người, chưa có Kafka. Nhu cầu được liệt kê từ các chương trước: job nền (email, ảnh, báo cáo), command giữa service (thanh toán, kho), sự kiện đơn hàng cho 8 nhóm consumer có lọc, telemetry từ 5.000 thiết bị kho, lịch sử giao dịch cho fraud/analytics (replay 14 ngày), và một yêu cầu mới từ đội data: pipeline CDC (change data capture: đọc thay đổi từ log của DB và phát thành event) từ 30 bảng DB vào data lake, kèm stream processing. Lịch sử giao dịch khoảng 200 giao dịch/giây, ~1 KB mỗi giao dịch.

Phân loại theo ma trận ở mục 15.4:

| Nhu cầu | Mô hình | Lựa chọn | Lý do (chương) |
|---|---|---|---|
| Job nền | Queue | RabbitMQ quorum queue | Prefetch, priority, retry, consumer timeout (10) |
| Command giữa service | Queue | RabbitMQ | Một bên xử lý, retry/DLQ, request-reply khi cần (12) |
| Sự kiện đơn hàng, 8 nhóm có lọc | Queue + routing | RabbitMQ topic exchange | Thêm nhóm = thêm binding (11) |
| Telemetry 5.000 thiết bị | MQTT → queue/stream | RabbitMQ MQTT | Một broker cho thiết bị và backend (13) |
| Lịch sử giao dịch, replay 14 ngày | Log | RabbitMQ super stream | ~200 msg/s × 1 KB × 14 ngày ≈ 240 GB, × 3 replica ≈ 720 GB: vừa đĩa cục bộ; vượt mức đó thì chuyển sang Kafka vì stream không có tiered storage (14) |
| CDC 30 bảng + stream processing | Log + hệ sinh thái | **Kafka** (managed) | Debezium/Connect, Flink: lợi thế hệ sinh thái, không phải throughput (14) |

Kết luận: **RabbitMQ là xương sống, Kafka managed cho pipeline dữ liệu**. Ranh giới: Kafka không nhận command, RabbitMQ không làm kho dữ liệu cho data lake. Cầu nối duy nhất là các sự kiện nghiệp vụ mà đội data cần. Chúng được phát qua outbox (chương 4) vào RabbitMQ, rồi một relay hoặc connector duy nhất chuyển sang Kafka: một hướng chảy, một chỗ chuyển. Connector RabbitMQ Source của Confluent cần licence thương mại sau 30 ngày dùng thử, nên hãy tính chi phí đó trước khi chọn, hoặc tự viết một relay đơn giản.

Với đội platform 4 người, Kafka managed (Confluent Cloud, MSK…) thay vì tự vận hành là quyết định có chủ đích: thêm một hệ thống tự vận hành sẽ chia đôi năng lực của đội. Ngược lại, nếu chuyển RabbitMQ sang managed: Amazon MQ hỗ trợ RabbitMQ 4.3, 4.2 và 3.13, mặc định quorum queue trên 4.x, và có những tính năng không hỗ trợ (theo trang RabbitMQ 4 của Amazon MQ: local random exchange, vì các node đứng sau network load balancer; message interceptor; metric CloudWatch theo từng queue). Về stream, hai lần tra cứu cho bộ tài liệu này cho kết quả khác nhau: lần đầu ghi nhận stream không được hỗ trợ, lần xác minh sau không tìm thấy câu đó trên trang. Hãy kiểm tra tài liệu dịch vụ trước khi chuyển; nếu stream không được hỗ trợ, nhu cầu replay 14 ngày ở trên sẽ phải chuyển sang Kafka.

Kết luận ở đây không phổ quát. Nếu cùng công ty này đã có Kafka tự vận hành, phần lớn luồng là event cho analytics, còn job/command chỉ vài luồng, thì kết luận đảo lại: Kafka là xương sống, job chạy trên share group hoặc SQS, chấp nhận tự viết retry.

## 15.4 Trade-off & so sánh

Ma trận quyết định, tổng hợp từ chương 10–14. Mỗi ô là lựa chọn mặc định của mình kèm điều kiện đổi ý; chi tiết và lập luận nằm ở chương được dẫn.

| Nhu cầu chính | Mặc định | Đổi sang… khi | Chương |
|---|---|---|---|
| Job nền, thời gian xử lý biến động | RabbitMQ quorum queue | Kafka share group khi job đã là sự kiện trên Kafka; SQS khi ở AWS, không muốn vận hành | 10 |
| Fan-out có lọc tới nhiều nhóm | RabbitMQ topic/headers exchange | SNS filter policy khi ở AWS và cần lọc body; NATS khi cần nhẹ, độ trễ thấp; Kafka khi các nhóm đọc gần như toàn bộ dữ liệu | 11 |
| Command, request-reply | RabbitMQ | HTTP/gRPC cho query cần latency thấp nhất; NATS cho RPC nhẹ | 12 |
| Event nhiều bên đọc, cần đọc lại | Log: Kafka nếu đã có, RabbitMQ stream nếu muốn một broker | Kafka khi cần compaction, tiered storage, hệ sinh thái | 12, 14 |
| IoT, MQTT trong vùng đã có số đo (benchmark 3.12: 1 triệu kết nối ≈ 18,7 GiB trên 3 node) | RabbitMQ MQTT | EMQX/HiveMQ khi cần QoS 2, shared subscription, retained nhân bản, vượt xa vùng đã đo | 13 |
| Ordering theo key + replay quy mô vừa | RabbitMQ super stream + SAC | Kafka khi cần compaction/hệ sinh thái/retention dài | 14 |
| Stream processing, CDC, data lake | Kafka | Pulsar hoặc dịch vụ của cloud provider khi tổ chức đã gắn với hệ sinh thái đó | 14, 15 |
| Không có người vận hành broker | SQS/SNS hoặc broker managed | Tự vận hành khi chi phí managed vượt chi phí một kỹ sư, hoặc cần tính năng bị cắt | 15 |

Trục định tuyến quyết định dòng fan-out có lọc: lọc ở broker (RabbitMQ, SNS) hay ở consumer (Kafka).

| Công nghệ | Mô hình | Khi nào thắng | Khi nào thua | Chi phí vận hành (đánh giá của mình) |
|---|---|---|---|---|
| RabbitMQ | Queue + routing (+ stream) | Job, command, fan-out có lọc, IoT vừa, đa giao thức | Kho sự kiện dài hạn, stream processing, backlog khổng lồ | Trung bình |
| Kafka | Log chia partition (+ share group) | Event log, retention dài, hệ sinh thái, throughput tuần tự | Routing linh hoạt; retry/DLQ từng message (DLQ share group chưa có tới 4.3) | Cao (thấp hơn nếu managed) |
| Pulsar | Log + 4 subscription type | Cần cả queue và log trong một hệ, multi-tenancy, geo-replication | Nhiều thành phần, cộng đồng nhỏ hơn Kafka | Cao |
| NATS JetStream | Subject + stream | Nhẹ, edge, RPC, độ trễ thấp | Hệ sinh thái tích hợp nhỏ hơn | Thấp |
| Redis Streams | Log trong bộ nhớ | Đã có Redis, dữ liệu ngắn hạn, latency thấp | Độ bền phụ thuộc AOF; dung lượng giới hạn bởi RAM | Thấp nếu đã có Redis |
| SQS/SNS | Queue managed + fan-out managed | Không muốn vận hành; đã ở AWS | Gắn với AWS; giới hạn kích thước, delay, FIFO throughput | Rất thấp |

**Khuyến nghị (opinion).** Với một hệ thống backend điển hình có job, command và sự kiện: **RabbitMQ cho mô hình queue, cộng log (Kafka nếu đã có hoặc có nhu cầu hệ sinh thái, nếu không thì RabbitMQ stream) cho sự kiện cần đọc lại**. Cột chi phí vận hành ở bảng trên là đánh giá của mình, dựa trên số thành phần phải tự vận hành và mức hiểu cơ chế lỗi cần có (ví dụ Kafka "Cao" vì partition, rebalancing và hệ sinh thái Connect, dù đã bỏ ZooKeeper). Mình chỉ dồn về *một* công nghệ *tự vận hành* khi đội nhỏ, và khi đó chọn công nghệ phủ được loại nhu cầu chiếm đa số; công nghệ thứ hai nếu cần thì dùng managed (như ví dụ 15.3), vì managed chuyển gánh nặng hiểu cơ chế lỗi sang nhà cung cấp. Phần thiểu số chấp nhận chạy kém tối ưu. Giới kiến trúc thật sự chia hai phe ở đây. Một phe ("Kafka là xương sống cho mọi thứ") lập luận rằng một log duy nhất làm nguồn sự thật đơn giản hoá kiến trúc dữ liệu, và share group đã lấp phần lớn khoảng trống queue. Phe kia (gồm mình) cho rằng retry, routing và tooling cho job vẫn là công việc thật mà Kafka bắt bạn tự viết. Phe nào đúng phụ thuộc tỉ lệ command/event trong hệ thống của bạn.

## 15.5 Best practices

- **Phân loại nhu cầu theo mô hình (queue/log) trước, công nghệ sau.** Vì sao: mô hình quyết định khả năng theo cơ chế; cấu hình không bù được (chương 1). Khi không áp dụng: tổ chức đã có chuẩn nền tảng bắt buộc; khi đó dùng phân loại để biết chỗ nào phải bù bằng code.
- **Tính chi phí vận hành như một yêu cầu hạng nhất.** Vì sao: mỗi hệ thống tự vận hành cần người hiểu cơ chế lỗi của nó; đội nhỏ vận hành hai broker sẽ vận hành cả hai kém. Khi không áp dụng: tổ chức có đội platform riêng cho mỗi hệ thống.
- **Kiến trúc lai: một hướng chảy, một chỗ chuyển.** Vì sao: cầu nối hai chiều giữa RabbitMQ và Kafka tạo vòng lặp và duplicate khó lần. Khi không áp dụng: giai đoạn migration ngắn cần chạy song song; khi đó gắn header nguồn gốc để relay bỏ qua message đã đi qua, và đặt hạn kết thúc.
- **Đọc benchmark với năm câu hỏi: phiên bản, độ bền, batch, ai trả tiền, thao tác đo có phải thao tác của bạn.** Vì sao: benchmark vendor đo thứ vendor giỏi. Khi không áp dụng: không có; kể cả khi tự đo, vẫn kiểm tra cấu hình độ bền.
- **Trước khi chọn managed, kiểm tra tính năng bị cắt.** Vì sao: nhà cung cấp managed chỉ mở những tính năng họ vận hành được theo SLA, nên danh sách thường hẹp hơn bản tự vận hành (ví dụ Amazon MQ không hỗ trợ local random exchange). Khi không áp dụng: tự vận hành.

## 15.6 Lỗi thường gặp trong production

- **Triệu chứng**: một năm sau khi chọn RabbitMQ, đội data cần "toàn bộ sự kiện từ đầu" và không có. **Nguyên nhân**: dùng queue cho event cần đọc lại. **Phát hiện**: lúc nhận yêu cầu, tức đã quá muộn với dữ liệu cũ. **Khắc phục**: thêm stream/Kafka từ giờ; với dữ liệu cũ, dựng lại từ DB nguồn nếu có.
- **Triệu chứng**: hệ thống trên Kafka có hàng chục service tự viết retry topic, DLQ, delay khác nhau, không thống nhất. **Nguyên nhân**: dùng log cho workload job/command. **Phát hiện**: thư viện retry tự viết ở mỗi service; sự cố poison message. **Khắc phục**: chuẩn hoá một thư viện; cân nhắc share group (khi có DLQ) hoặc RabbitMQ cho job.
- **Triệu chứng**: chọn công nghệ dựa trên benchmark "nhanh gấp N lần", sau đó throughput thực tế không như kỳ vọng. **Nguyên nhân**: benchmark đo batch lớn/độ bền thấp; hệ thống thật gửi từng message với độ bền cao. **Phát hiện**: so cấu hình benchmark với cấu hình thật. **Khắc phục**: tự đo bằng PerfTest/OMB với cấu hình độ bền thật.
- **Triệu chứng**: chuyển lên RabbitMQ managed rồi tính năng replay ngừng hoạt động. **Nguyên nhân**: dịch vụ managed không hỗ trợ stream. **Phát hiện**: qua tài liệu dịch vụ trước khi chuyển, vì khai báo có thể không báo lỗi. **Khắc phục**: kiểm tra danh sách tính năng trước khi chuyển; tách luồng replay sang Kafka managed.

## 15.7 Câu hỏi Senior/Architect

1. Vì sao "RabbitMQ hay Kafka" là câu hỏi sai, và câu hỏi đúng là gì? *Ý chính*: queue so với log theo từng nhu cầu; ràng buộc vận hành; thường là cả hai.
2. Liệt kê ba anti-use-case của RabbitMQ và lý do cơ chế của từng cái. *Ý chính*: event store (xoá khi ack, không compaction), stream processing (hệ sinh thái), backlog khổng lồ (chi phí theo backlog, alarm toàn cluster).
3. Share group của Kafka thu hẹp khoảng cách với RabbitMQ tới đâu, tính tới Kafka 4.3? *Ý chính*: ack từng record; không thứ tự; delivery count xấp xỉ; chưa có DLQ; không routing kiểu exchange.
4. Phân tích benchmark Confluent 2020: bạn tin phần nào, bỏ phần nào khi đánh giá RabbitMQ 4.3? *Ý chính*: mirrored queue đã bỏ; vendor; thao tác đo là append tuần tự.
5. Thiết kế kiến trúc lai cho một đội platform 4 người. Cái gì tự vận hành, cái gì managed, ranh giới ở đâu? *Ý chính*: một broker tự vận hành; cái thứ hai managed; một hướng chảy qua outbox/connector.
6. Khi nào SQS/SNS là câu trả lời đúng dù RabbitMQ "nhiều tính năng hơn"? *Ý chính*: chi phí vận hành bằng 0, nhu cầu nằm trong giới hạn; gắn với AWS là chấp nhận được.

## Nguồn tham khảo

- RabbitMQ docs — Compare RabbitMQ and Kafka: https://www.rabbitmq.com/docs/compare/kafka
- Apache Kafka 4.0 release announcement: https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/
- Confluent blog — Apache Kafka 4.2 release: https://www.confluent.io/blog/apache-kafka-4-2-release/
- Kafka Release Plan 4.4.0: https://cwiki.apache.org/confluence/spaces/KAFKA/pages/429064575/Release+Plan+4.4.0
- Apache Kafka 3.9.0 release announcement: https://kafka.apache.org/blog/2024/11/06/apache-kafka-3.9.0-release-announcement/
- Confluent docs — KRaft overview (2 triệu partition): https://docs.confluent.io/platform/current/kafka-metadata/kraft.html
- Apache Pulsar — Messaging concepts: https://pulsar.apache.org/docs/next/concepts-messaging/
- NATS — JetStream: https://docs.nats.io/nats-concepts/jetstream
- Redis — Persistence: https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
- AWS — Amazon SQS message quotas: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html
- Confluent blog — Benchmarking Apache Kafka, Apache Pulsar, and RabbitMQ (2020): https://www.confluent.io/blog/kafka-fastest-messaging-system/
- StreamNative — Perspective on Pulsar's performance compared to Kafka: https://streamnative.io/blog/perspective-on-pulsars-performance-compared-to-kafka
- AWS — Amazon MQ for RabbitMQ version management: https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/rabbitmq-version-management.html
- AWS — Amazon MQ RabbitMQ 4: https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/rabbitmq-4.html
- Confluent — RabbitMQ Source Connector: https://docs.confluent.io/kafka-connectors/rabbitmq-source/current/overview.html
