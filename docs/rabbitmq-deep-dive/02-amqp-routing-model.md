---
title: Mô hình định tuyến AMQP 0-9-1 — exchange, binding, queue
chapter: 2
status: final
updated: 2026-10-09
---

# 2. Mô hình định tuyến AMQP 0-9-1 — exchange, binding, queue

> **Tóm tắt** — Chương này giải thích đường đi của message từ publisher tới queue: connection và channel, các loại exchange, binding, cùng chuyện gì xảy ra với message không định tuyến được. Luận điểm: [topology](./appendix-a-glossary.md#topology) (exchange + binding) mới là hợp đồng thật giữa producer và consumer. Producer chỉ cam kết với exchange và routing key, không cam kết với queue, nên thêm consumer mới không phải sửa producer. Đọc xong, bạn thiết kế được topology cho một luồng sự kiện và biết chỗ nào message có thể biến mất mà không ai hay.
>
> **Tiền đề** — [Chương 1](./01-broker-model.md)
>
> **Câu hỏi chương này trả lời**
> - Connection và channel khác nhau thế nào, và vì sao dùng sai channel làm hỏng dữ liệu?
> - Mỗi loại exchange khớp routing key ra sao, và chọn loại nào khi nào?
> - Message không khớp binding nào thì đi đâu, và làm sao để biết?
> - Ai nên khai báo topology — ứng dụng hay đội vận hành?

## 2.1 Khái niệm & bài toán gốc

Nếu publisher gửi thẳng vào queue theo tên, producer bị trói vào consumer. Muốn thêm một bên nhận cùng sự kiện, producer phải biết queue mới và gửi thêm một lần. Muốn tách một loại sự kiện sang worker chuyên biệt, producer phải đổi tên queue đích. Mỗi thay đổi phía tiêu thụ kéo theo một lần deploy phía sản xuất. Đây chính là coupling mà messaging được dùng để loại bỏ.

AMQP 0-9-1 chặn coupling đó bằng một tầng gián tiếp. Publisher gửi tới một [exchange](./appendix-a-glossary.md#exchange) với một [routing key](./appendix-a-glossary.md#routing-key). Queue tự "đăng ký" với exchange bằng [binding](./appendix-a-glossary.md#binding). Exchange không lưu message; nó chỉ quyết định message được chép vào những queue nào. Kết quả là producer và consumer hẹn nhau ở một *tên* (exchange) và một *ngữ pháp* (routing key), và tập hợp hai thứ đó chính là API của hệ thống.

Cái giá là có một chỗ mới để message thất lạc. Nếu không binding nào khớp, mặc định message bị bỏ âm thầm. Phần lớn sự cố "mất message" mà mình từng gặp ở RabbitMQ không phải do broker làm mất, mà do topology không có đường cho message đó đi (mục 2.6).

## 2.2 Cơ chế hoạt động

### 2.2.1 Connection và channel

Một [connection](./appendix-a-glossary.md#connection) là một TCP connection (thường có TLS) tới một node. Mở connection tốn nhiều round-trip (TCP, TLS, bắt tay AMQP, xác thực), nên connection phải **sống lâu**. Để nhiều luồng công việc dùng chung một connection, AMQP 0-9-1 multiplex nhiều [channel](./appendix-a-glossary.md#channel) trên đó. Mọi thao tác (publish, consume, ack, khai báo) diễn ra trên một channel. Lỗi ở mức channel, ví dụ khai báo queue với tham số mâu thuẫn, đóng channel đó mà không đóng connection.

Hai quy tắc suy ra từ cơ chế này:

1. **Không chia sẻ một channel giữa nhiều thread.** Tài liệu RabbitMQ cảnh báo publish đồng thời trên một channel có thể làm hỏng việc đóng khung frame trên dây. Trên dây, một lần publish gồm nhiều frame liên tiếp (method, header, một hoặc nhiều body frame), và broker ghép chúng theo thứ tự trên channel. Frame của hai thread xen nhau thì thành dữ liệu vô nghĩa. Quy ước đúng là một channel cho mỗi thread.
2. **Không mở/đóng channel cho từng message.** Mở channel là một round-trip mạng. Docs coi channel churn liên tục trên khoảng 100/giây là dấu hiệu quản lý connection kém. Spring AMQP che chuyện này bằng `CachingConnectionFactory` (cache channel); khi viết client thô, bạn tự giữ channel.

Giới hạn mặc định: `channel_max` là 2047 channel mỗi connection; `frame_max` là 131072 byte. Một thay đổi cần biết khi nâng cấp: từ 4.1.0, kích thước frame khởi tạo tối thiểu là 8192 byte (trước đó 4096). Client đàm phán 4096 sẽ không kết nối được với lỗi "lower than minimum allowed value (8192)".

### 2.2.2 Các loại exchange

```mermaid
flowchart LR
  P[publisher] -->|"rk = order.eu.created"| T{{topic exchange}}
  T -->|"order.*.created"| Q1[queue: billing]
  T -->|"order.eu.#"| Q2[queue: eu-compliance]
  T -."order.us.* (không khớp)".-x Q3[queue: us-ops]
  P2[publisher] -->|"rk = invoice"| D{{direct exchange}}
  D -->|"invoice"| Q4[queue: invoice-worker]
  P3[publisher] --> F{{fanout exchange}}
  F --> Q5[queue: cache-a]
  F --> Q6[queue: cache-b]
```

| Exchange type | Luật khớp | Dùng khi |
|---|---|---|
| default (`""`) | Routing key = tên queue | Gửi thẳng vào một queue đã biết (reply queue, test). Producer bị trói vào tên queue, nên không dùng cho sự kiện có thể có thêm consumer |
| direct | Routing key **bằng** binding key | Phân loại rời rạc: loại job, loại lệnh |
| fanout | Bỏ qua routing key, chép tới mọi queue đã bind | Broadcast: invalidate cache, cấu hình |
| topic | Routing key tách theo dấu `.`; `*` khớp **đúng một** từ, `#` khớp **không hoặc nhiều** từ | Sự kiện phân cấp (`domain.region.event`), lọc linh hoạt |
| headers | Khớp theo header, `x-match` = `all` / `any` / `all-with-x` / `any-with-x` | Lọc theo nhiều thuộc tính không xếp được thành chuỗi |
| `x-local-random` (từ 4.0) | Giao tới **một** queue ngẫu nhiên trên chính node publisher đang kết nối; bỏ qua binding key | Request-reply/RPC cần độ trễ thấp ([chương 12](./12-usecase-service-messaging.md)) |

Routing key tối đa 255 byte, vì AMQP 0-9-1 mã hoá nó dưới dạng `shortstr` với một byte độ dài. Với headers exchange, `all`/`any` bỏ qua header bắt đầu bằng `x-`; hai biến thể `-with-x` thì tính cả các header đó. Exchange `x-local-random` *bỏ* message nếu node đó không có queue nào được bind, thay vì chuyển sang node khác, vì mục đích của nó chính là tránh bước nhảy giữa các node trong cluster. Tài liệu giả định mỗi node có ít nhất một queue (thường là exclusive queue của consumer RPC).

Exchange type `x-consistent-hash` (plugin đi kèm) phân phối theo hash. Nó phục vụ bài toán ordering theo key nên được trình bày ở [chương 14](./14-usecase-ordering-streams.md).

### 2.2.3 Exchange-to-exchange binding và alternate exchange

RabbitMQ mở rộng AMQP 0-9-1 cho phép **bind exchange vào exchange** (`exchange.bind`). Ngữ nghĩa giống bind queue: binding một chiều, exchange đích tiếp tục định tuyến theo loại của nó. Broker phát hiện chu trình và bảo đảm mỗi queue nhận đúng một bản dù có nhiều đường dẫn tới nó. Nhờ vậy có thể xếp tầng: một topic exchange "cổng vào" cho mọi sự kiện, rồi các exchange con theo domain, mỗi đội quản lý binding của mình.

[Alternate exchange](./appendix-a-glossary.md#alternate-exchange) (AE) là exchange dự phòng: khi exchange chính không định tuyến được message, broker chuyển message sang AE. AE khai báo bằng argument `alternate-exchange` hoặc bằng policy cùng tên; nếu có cả hai, argument thắng. AE không áp dụng được cho default exchange.

### 2.2.4 Message không định tuyến được

Một [unroutable message](./appendix-a-glossary.md#unroutable-message) có ba số phận, tuỳ cấu hình:

1. **Mặc định**: bị bỏ, không báo lỗi gì cho publisher.
2. **Có AE**: chuyển sang AE. Message đi qua AE được tính là *đã định tuyến*.
3. **Publish với `mandatory=true`** và không có AE: broker trả message về qua `basic.return`; client phải đăng ký return handler để nhận.

Cờ `immediate` (giao ngay hoặc trả về) đã bị bỏ từ RabbitMQ 3.0; client cũ còn đặt cờ này phải bỏ nó đi.

Một chi tiết ghép với [chương 4](./04-delivery-guarantees.md): khi bật publisher confirm, message không định tuyến được vẫn nhận `basic.ack`, vì broker đã "xử lý xong" message. Confirm **không** có nghĩa là message đã vào queue nào. Chỉ `mandatory` + return handler mới báo cho publisher; AE chỉ giữ lại message để phía vận hành phát hiện sau.

### 2.2.5 Message properties

AMQP 0-9-1 định nghĩa một tập property chuẩn. Chương này chỉ định nghĩa; ý nghĩa sâu nằm ở chương dùng tới:

| Property | Ý nghĩa | Chương dùng |
|---|---|---|
| `delivery_mode` | 1 = transient, 2 = [persistent](./appendix-a-glossary.md#durable--persistent) | 3, 4 |
| `content_type`, `content_encoding` | Định dạng body | — |
| `headers` | Bảng key/value tuỳ ý; headers exchange khớp theo đây | 6, 11 |
| `correlation_id`, `reply_to` | Ghép reply với request; nơi gửi reply | 12 |
| `expiration` | TTL của riêng message (chuỗi, mili giây) | 6 |
| `message_id`, `timestamp` | Định danh, thời điểm tạo — nền cho idempotency | 4 |
| `priority` | Ưu tiên message | 10 |

### 2.2.6 AMQP 1.0 trong RabbitMQ 4.x

AMQP 1.0 không có khái niệm exchange/queue/binding. RabbitMQ 4.x ánh xạ bằng address v2 (định dạng địa chỉ AMQP 1.0 của RabbitMQ). Target `/exchanges/:exchange/:routing-key` gửi tới exchange với routing key; `/exchanges/:exchange` gửi với routing key rỗng; `/queues/:queue` gửi thẳng vào queue (qua default exchange). Một target null cho phép mỗi message tự mang địa chỉ trong trường `to`. Source để consume chỉ có dạng `/queues/:queue`. Tên phải được percent-encode (`/` thành `%2F`). Nhờ vậy client AMQP 1.0 vẫn dùng đúng topology đã thiết kế cho 0-9-1.

## 2.3 Ví dụ thực tế

Bối cảnh: nền tảng logistics, khoảng 2.000 sự kiện/giây, routing key theo dạng `<domain>.<region>.<event>` (ví dụ `shipment.eu.delivered`). Có ba đội tiêu thụ: billing (mọi sự kiện `delivered`), đội compliance châu Âu (mọi sự kiện ở `eu`), và một job đối soát chỉ chạy khi cần. Yêu cầu vận hành: không được mất sự kiện nào vì sai binding.

```java
@Configuration
class ShipmentTopology {

    @Bean
    TopicExchange shipmentEvents() {
        // AE bắt mọi sự kiện không khớp binding nào → không mất âm thầm.
        return ExchangeBuilder.topicExchange("shipment.events")
            .durable(true)
            .alternate("shipment.unrouted")
            .build();
    }

    @Bean
    FanoutExchange unrouted() {
        return ExchangeBuilder.fanoutExchange("shipment.unrouted").durable(true).build();
    }

    @Bean
    Declarables shipmentBindings(TopicExchange shipmentEvents, FanoutExchange unrouted) {
        Queue billing = QueueBuilder.durable("billing.delivered").quorum().build();
        Queue euCompliance = QueueBuilder.durable("compliance.eu").quorum().build();
        Queue unroutedQ = QueueBuilder.durable("shipment.unrouted.audit").quorum().build();
        return new Declarables(
            billing, euCompliance, unroutedQ,
            BindingBuilder.bind(billing).to(shipmentEvents).with("shipment.*.delivered"),
            BindingBuilder.bind(euCompliance).to(shipmentEvents).with("shipment.eu.#"),
            BindingBuilder.bind(unroutedQ).to(unrouted));
    }
}
```

Lý do thiết kế:

- **Routing key có cấu trúc cố định ba phần.** Nhờ đó `*` và `#` có nghĩa ổn định. Nếu thêm phần thứ tư (ví dụ version), mọi binding không kết thúc bằng `#` sẽ âm thầm ngừng khớp, kể cả `shipment.*.delivered` ở trên, vì từ cố định và `*` mỗi thứ chỉ khớp đúng một vị trí nên số từ của key phải bằng số từ của pattern. Vì vậy cấu trúc routing key phải được quản lý như một schema ([chương 11](./11-usecase-routing-fanout.md)).
- **AE + queue audit thay vì `mandatory`.** Với 2.000 sự kiện/giây và nhiều publisher, bắt `basic.return` ở mọi publisher là phân tán. AE gom mọi message lạc về một chỗ. Đổi lại, publisher không biết ngay message của mình bị lạc. Lưu ý: sự kiện hợp lệ mà chưa đội nào bind (ví dụ `shipment.us.picked_up`) cũng rơi vào AE, nên ở 2.000 sự kiện/giây queue audit sẽ luôn có message. Hãy alert theo *routing key lạ* (key không thuộc danh sách đã biết) thay vì theo số message, và đặt length limit cho queue audit để nó không phình vô hạn.
- **Job đối soát không có queue thường trực.** Nó chạy định kỳ thì nên tạo queue tạm *khi chạy*. Lưu ý queue tạo lúc chạy chỉ nhận message *từ lúc bind* (chương 1, mục 1.2.1). Nếu đối soát cần dữ liệu quá khứ, nó cần stream, không phải queue.

Phía publisher, gửi qua `RabbitTemplate` chỉ cần tên exchange và routing key, không biết gì về queue:

```java
rabbitTemplate.convertAndSend("shipment.events", "shipment.eu.delivered", event);
```

## 2.4 Trade-off & so sánh

| Lựa chọn | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| direct exchange | So khớp chuỗi bằng nhau | Tập loại message nhỏ, rời rạc, ổn định | Cần lọc theo nhiều chiều → bùng nổ số binding | Thấp |
| topic exchange | So khớp theo từng từ với wildcard | Sự kiện phân cấp, consumer cần tập con linh hoạt | Cấu trúc routing key thay đổi làm binding âm thầm sai | Trung bình: phải quản lý schema routing key |
| headers exchange | So khớp bảng header | Lọc theo thuộc tính độc lập, không xếp được thành chuỗi | Khó đọc, khó debug; ít công cụ hỗ trợ | Trung bình |
| fanout exchange | Chép tới mọi queue | Broadcast thật sự | Bất kỳ khi nào consumer chỉ cần một phần | Thấp |
| `mandatory` + return handler | Broker trả message cho publisher | Publisher phải phản ứng ngay (từ chối request của người dùng) | Nhiều publisher → logic xử lý return phân tán | Thấp ở broker, cao ở code |
| Alternate exchange | Broker chuyển message lạc sang AE | Muốn một chỗ tập trung để audit/alert | Publisher không biết ngay; cần người theo dõi queue AE | Thấp |
| App tự khai báo topology | Code khai báo lúc khởi động | Đội nhỏ, ít service, topology đổi theo code | Hai service khai báo cùng queue với tham số khác → lỗi channel | Thấp lúc đầu, cao về sau |
| Ops/GitOps khai báo (Topology Operator, definitions) | Topology là tài nguyên riêng, review được | Nhiều đội, cần kiểm soát thay đổi | Thêm bước khi đổi topology | Trung bình |

**Khuyến nghị.** Mặc định dùng **topic exchange** với routing key có cấu trúc cố định, cộng một **alternate exchange** trỏ tới queue audit. Topic phủ được direct (binding không wildcard) và đủ linh hoạt cho nhu cầu lọc về sau. AE biến "mất âm thầm" thành "mất có ghi nhận". Mình chỉ đổi sang headers exchange khi thuộc tính lọc thật sự không có thứ bậc. Khi nhiều đội cùng sửa topology, mình chuyển việc khai báo sang Topology Operator (operator Kubernetes quản lý exchange/queue/binding dưới dạng tài nguyên, [chương 9](./09-operations.md)) hoặc file definitions trong Git, vì từ lúc đó không còn service nào là chủ duy nhất của exchange/queue dùng chung, và xung đột tham số (`PRECONDITION_FAILED`) chỉ chặn được bằng review tập trung trước khi deploy.

## 2.5 Best practices

- **Coi cấu trúc routing key là một schema có version.** Vì sao: wildcard `*` khớp đúng một từ, nên thêm hoặc bớt một phần trong routing key làm binding ngừng khớp mà không có lỗi nào. Khi không áp dụng: direct exchange với tập key cố định.
- **Mọi exchange nhận sự kiện nghiệp vụ nên có alternate exchange.** Vì sao: message không định tuyến được mặc định bị bỏ âm thầm, kể cả khi đã có publisher confirm. Khi không áp dụng: exchange chỉ dùng cho dữ liệu chấp nhận mất (metric tạm thời), hoặc publisher đã xử lý `basic.return`.
- **Một channel mỗi thread; connection sống lâu; tách connection publish và consume.** Vì sao: chia sẻ channel làm hỏng frame; mở/đóng tốn round-trip; flow control chặn connection publish không nên kéo theo consume ([chương 7](./07-flow-control-resources.md)). Khi không áp dụng: request-reply dùng direct reply-to, vì broker yêu cầu publish request và consume reply trên cùng một channel ([chương 12](./12-usecase-service-messaging.md)); và ứng dụng lưu lượng rất thấp, nơi thêm connection chỉ tốn file descriptor.
- **Khai báo topology idempotent và nhất quán.** Vì sao: khai báo lại một queue với cùng tham số là no-op, nhưng khác tham số thì lỗi `PRECONDITION_FAILED` và đóng channel. Khi không áp dụng: khi topology do operator quản lý, ứng dụng chỉ nên khai báo *passive* (chỉ kiểm tra exchange/queue đã tồn tại, không tạo).

## 2.6 Lỗi thường gặp trong production

- **Triệu chứng**: một loại sự kiện "biến mất", consumer không nhận gì, publisher không báo lỗi, confirm vẫn ack. **Nguyên nhân**: không binding nào khớp routing key (gõ sai, đổi cấu trúc key, queue chưa được tạo). **Phát hiện**: bộ đếm message unroutable bị drop trong metric của Prometheus plugin ([chương 9](./09-operations.md)); tên chính xác hãy kiểm tra tại `/metrics` của phiên bản bạn chạy. Hoặc: queue AE nhận routing key lạ. **Khắc phục**: thêm AE; viết test tích hợp khẳng định mỗi routing key nghiệp vụ tới đúng queue.
- **Triệu chứng**: lỗi `PRECONDITION_FAILED - inequivalent arg` khi service khởi động, channel bị đóng. **Nguyên nhân**: hai bên khai báo cùng một queue với argument khác nhau (ví dụ một bên `x-queue-type=quorum`, một bên mặc định). **Phát hiện**: log client, log broker. **Khắc phục**: một nguồn sự thật cho topology; thuộc tính có thể đổi được thì đưa vào policy thay vì argument ([chương 3](./03-queue-types.md)).
- **Triệu chứng**: dữ liệu rác hoặc lỗi framing ngẫu nhiên khi tải cao. **Nguyên nhân**: nhiều thread publish trên cùng một channel. **Phát hiện**: lỗi protocol trong log client/broker, xuất hiện theo tải. **Khắc phục**: channel riêng cho mỗi thread, hoặc dùng connection factory có cache channel.
- **Triệu chứng**: sau khi nâng cấp lên 4.1, một số client cũ, vốn đàm phán frame size khởi tạo 4096, không kết nối được (thảo luận của maintainer nêu ví dụ thư viện amqplib cho Node.js). **Nguyên nhân**: frame size khởi tạo tối thiểu tăng lên 8192. **Phát hiện**: log broker báo frame_max thấp hơn mức tối thiểu. **Khắc phục**: nâng cấp thư viện client hoặc cấu hình frame_max của client ≥ 8192.

## 2.7 Câu hỏi Senior/Architect

1. Vì sao topology được gọi là "hợp đồng thật" giữa producer và consumer? Thay đổi nào ở topology là breaking change? *Ý chính*: producer cam kết exchange + ngữ pháp routing key; đổi cấu trúc key làm binding ngừng khớp.
2. Publisher confirm đã ack. Message có chắc đã vào queue không? *Ý chính*: không; unroutable vẫn được ack; cần `mandatory`/AE.
3. So sánh `mandatory` + return handler với alternate exchange: chọn cái nào trong hệ thống có 50 service publish? *Ý chính*: tập trung hay phân tán; độ trễ phát hiện; ai chịu trách nhiệm.
4. Thiết kế routing key cho sự kiện đa tenant, đa region. Binding nào dễ vỡ khi thêm chiều mới? *Ý chính*: `*` cố định số từ; đặt chiều hay thay đổi ở cuối và dùng `#`.
5. Khi nào exchange-to-exchange binding giúp ích, khi nào nó chỉ thêm một tầng khó debug? *Ý chính*: phân quyền theo đội, tách domain; cái giá là đường đi của message khó lần.
6. Vì sao `x-local-random` bỏ message khi không có queue cục bộ, và điều đó ảnh hưởng thiết kế RPC ra sao? *Ý chính*: tối ưu độ trễ bằng cách không đi qua mạng nội bộ cluster; phải bảo đảm mỗi node có consumer.

## Nguồn tham khảo

- RabbitMQ docs — Exchanges: https://www.rabbitmq.com/docs/exchanges
- RabbitMQ tutorials — AMQP 0-9-1 Model Explained: https://www.rabbitmq.com/tutorials/amqp-concepts
- RabbitMQ docs — Publishers: https://www.rabbitmq.com/docs/publishers
- RabbitMQ docs — Channels: https://www.rabbitmq.com/docs/channels
- RabbitMQ docs — Alternate Exchanges: https://www.rabbitmq.com/docs/ae
- RabbitMQ docs — Exchange to Exchange Bindings: https://www.rabbitmq.com/docs/e2e
- RabbitMQ docs — Local Random Exchange: https://www.rabbitmq.com/docs/local-random-exchange
- RabbitMQ docs — Configuration: https://www.rabbitmq.com/docs/configure
- RabbitMQ docs — AMQP 1.0: https://www.rabbitmq.com/docs/amqp
- RabbitMQ blog — Breaking things with RabbitMQ 3.0 (2012): https://www.rabbitmq.com/blog/2012/11/19/breaking-things-with-rabbitmq-3-0
- RabbitMQ blog — RabbitMQ 4.1.0 is released: https://www.rabbitmq.com/blog/2025/04/15/rabbitmq-4.1.0-is-released
- rabbitmq-server discussion #13616 (frame_max, 4.1 min frame size): https://github.com/rabbitmq/rabbitmq-server/discussions/13616
- Spring AMQP 4.1.0 available (2026-06-09): https://spring.io/blog/2026/06/09/spring-amqp-4-1-0-available/
- Spring AMQP 4.0.0 available (2025-11-19): https://spring.io/blog/2025/11/19/spring-amqp-4-0-0-available/
