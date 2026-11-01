---
title: Use case — giao tiếp giữa service — command, request-reply, orchestration
chapter: 12
status: final
updated: 2026-10-09
---

# 12. Use case — giao tiếp giữa service — command, request-reply, orchestration

> **Tóm tắt** — Trong kiến trúc microservice, message giữa các service thuộc hai loại có tính chất trái ngược: [command](./appendix-a-glossary.md#command--event) và event. Luận điểm: command ("làm X", đúng một bên xử lý, cần kết quả) hợp với RabbitMQ; event ("X đã xảy ra", nhiều bên đọc, có thể cần đọc lại) hợp với log. Gom cả hai về một công nghệ vẫn được, miễn là biết mình đang trả giá gì. Chương này cũng trả lời khi nào [request-reply](./appendix-a-glossary.md#request-reply) qua broker đáng hơn HTTP/gRPC, và xử lý timeout, correlation, reply muộn ra sao. Đọc xong, bạn phân loại được từng message trong hệ thống và chọn được kênh cho nó.
>
> **Tiền đề** — [Chương 2](./02-amqp-routing-model.md), [Chương 4](./04-delivery-guarantees.md), [Chương 5](./05-consumer-flow.md)
>
> **Câu hỏi chương này trả lời**
> - Command, event, query khác nhau ở những tính chất nào, và tính chất nào quyết định công nghệ?
> - Request-reply qua RabbitMQ hoạt động thế nào, giới hạn của direct reply-to là gì?
> - Khi nào RPC qua broker tốt hơn HTTP/gRPC, khi nào tệ hơn?
> - Kiến trúc lai RabbitMQ (command) + Kafka (event) trông ra sao?

## 12.1 Khái niệm & bài toán gốc

Ba loại message mang ba hợp đồng khác nhau:

| Loại | Ý nghĩa | Số bên xử lý | Bên gửi cần kết quả? | Cần đọc lại? |
|---|---|---|---|---|
| Command | "Hãy làm X" | Đúng một (service sở hữu X) | Thường có, sớm hoặc muộn | Không |
| Event | "X đã xảy ra" | 0..N, bên gửi không biết | Không | Thường có (dựng lại state, service mới) |
| Query | "Cho tôi biết X" | Đúng một | Có, ngay | Không |

Command khớp với mô hình queue: một queue thuộc service đích, competing consumers, trạng thái từng message, retry/DLQ khi thất bại. Event khớp với mô hình log: ghi một lần, nhiều nhóm đọc độc lập, service mới đọc từ đầu. Query thường khớp nhất với gọi đồng bộ (HTTP/gRPC), vì bên gửi chờ kết quả ngay.

Sai lầm phổ biến theo hai chiều. Chiều thứ nhất: đẩy *mọi thứ* lên Kafka, rồi phải tự dựng retry, DLQ, correlation cho command trên một log. Chiều thứ hai: đẩy *mọi thứ* lên RabbitMQ, rồi phát hiện service mới không thể "đọc lại lịch sử sự kiện" (chương 1). Phân loại message trước khi chọn kênh tránh được cả hai.

## 12.2 Cơ chế hoạt động

### 12.2.1 Request-reply qua RabbitMQ

AMQP 0-9-1 không có RPC sẵn, nhưng có đủ nguyên liệu. Requester gửi request vào queue của service đích, kèm `reply_to` (nơi gửi reply) và `correlation_id` (định danh để ghép reply với request). Responder xử lý, rồi publish reply qua default exchange với routing key = `reply_to`, chép lại `correlation_id`.

Có hai cách để có `reply_to`:

1. **Reply queue riêng**: mỗi requester (hoặc mỗi instance) khai báo một queue exclusive, tồn tại suốt vòng đời instance. Requester giữ map `correlation_id → future`.
2. **[Direct reply-to](./appendix-a-glossary.md#direct-reply-to)**: pseudo-queue `amq.rabbitmq.reply-to`. Requester consume từ nó (bắt buộc ở chế độ no-ack), rồi publish request *trên cùng channel* với `reply_to = amq.rabbitmq.reply-to`. Broker thay giá trị bằng một định danh và chuyển reply thẳng về channel đó, không đi qua queue thật nào.

Direct reply-to rẻ hơn (không khai báo queue, không lưu reply), nhưng có ba ràng buộc theo docs. Requester phải consume ở automatic ack (no-ack), và phải bắt đầu consume `amq.rabbitmq.reply-to` *trước* khi publish request, trên cùng connection/channel. Reply **không chịu lỗi**: nếu requester ngắt kết nối, reply bị bỏ. Trên AMQP 1.0, direct reply-to được hỗ trợ từ RabbitMQ 4.2, với ràng buộc cùng connection và session; requester AMQP 1.0 với responder 0-9-1 (và ngược lại) vẫn hoạt động.

Spring AMQP che phần này bằng `RabbitTemplate.convertSendAndReceive(...)`: mặc định dùng direct reply-to, timeout chờ reply **5000 ms**, hết hạn thì trả về `null`. `AsyncRabbitTemplate` trả về `CompletableFuture` để không chặn thread; nó có `receiveTimeout` riêng, mặc định **30000 ms**, không dùng giá trị 5000 ms của `RabbitTemplate`. Reply tới sau khi requester đã hết hạn chờ không khớp `correlation_id` nào còn chờ nên bị template bỏ qua.

Exchange `x-local-random` (từ 4.0, chương 2) là công cụ riêng cho RPC: request được giao tới một queue ngẫu nhiên *trên chính node* publisher đang kết nối, tránh một bước nhảy mạng nội bộ cluster. Đổi lại, mỗi node phải có ít nhất một queue consumer được bind, nếu không message bị bỏ.

```mermaid
sequenceDiagram
  participant R as requester (service A)
  participant B as RabbitMQ
  participant S as responder (service B, 3 instance)
  R->>B: consume amq.rabbitmq.reply-to (no-ack)
  R->>B: publish → queue "pricing.rpc"<br/>reply_to=amq.rabbitmq.reply-to, correlation_id=42
  B->>S: giao cho instance rảnh (competing consumers)
  S->>B: publish reply → reply_to, correlation_id=42
  B-->>R: reply (thẳng về channel của R)
  Note over R: không có reply trong timeout (mặc định 5 s ở RabbitTemplate)<br/>→ timeout, reply tới muộn bị bỏ
```

### 12.2.2 Timeout, reply muộn và idempotency

Timeout ở phía requester *không* huỷ việc ở phía responder. Request vẫn nằm trong queue hoặc đang được xử lý, và có thể hoàn tất sau khi requester đã bỏ cuộc. Ba hệ quả:

1. **Command qua RPC phải idempotent** (chương 4): requester timeout rồi thử lại có thể khiến command được thực hiện hai lần.
2. **Đặt TTL cho request** bằng property `expiration`: lấy timeout của requester trừ p99 thời gian xử lý, vì request được lấy ra sau thời điểm đó sẽ không kịp trả lời. Request quá hạn bị loại khỏi queue (hoặc dead-letter) thay vì được xử lý khi không ai chờ nữa. Hai giới hạn: message chỉ hết hạn khi tới đầu queue (chương 6), và TTL không áp dụng cho message *đã giao nhưng chưa ack*. Vì vậy queue RPC cần prefetch thấp (1–5) để request nằm lại trong queue, nơi TTL còn có hiệu lực; với prefetch mặc định 250 của Spring, hàng nghìn request "đã chết" có thể nằm sẵn trong buffer consumer và vẫn được xử lý.
3. **Reply muộn phải được bỏ một cách an toàn** ở requester. Spring đã làm điều đó.

### 12.2.3 RPC qua broker so với HTTP/gRPC

RPC qua broker có các lợi thế mà HTTP không có: **load leveling** (đỉnh tải nằm trong queue thay vì làm responder quá tải), **không cần service discovery cho từng instance responder** (requester chỉ biết địa chỉ broker và tên queue), và **competing consumers** tự cân bằng tải theo năng lực thực (prefetch, chương 5). Cái giá: thêm ít nhất một bước nhảy mạng và phần xử lý của broker, broker trở thành phụ thuộc của mọi lời gọi, và tracing phân tán khó hơn.

Mình không đưa con số latency cho RPC qua RabbitMQ, vì không có nguồn đo đáng tin cho cấu hình tổng quát. Hãy đo trên hạ tầng của bạn.

### 12.2.4 Orchestration bằng command

Saga là chuỗi transaction cục bộ, mỗi bước có bước bù trừ. Orchestration nghĩa là một service trung tâm ra lệnh từng bước, khác choreography là các service phản ứng với event của nhau. Trong một Saga dạng orchestration, orchestrator gửi command tới từng service (`payment.charge`, `inventory.reserve`) và chờ reply hoặc sự kiện kết quả. RabbitMQ hợp với vai trò "đường ống command": mỗi service một queue command, reply hoặc kết quả đi về queue của orchestrator, thất bại đi vào DLQ để bù trừ. Trạng thái của Saga phải được lưu bền ở orchestrator (DB), không phải trong RabbitMQ (cùng lập luận với workflow engine ở chương 10). Lý thuyết Saga đầy đủ nằm ngoài phạm vi bộ tài liệu này.

### 12.2.5 Kiến trúc lai RabbitMQ + Kafka

Khi hệ thống có nhiều cả command lẫn event, một hình dạng phổ biến: service nhận command từ queue RabbitMQ, ghi DB cùng bảng outbox trong một transaction (chương 4), rồi một relay publish event lên Kafka. Dữ liệu chảy một hướng: command vào qua RabbitMQ, event ra qua Kafka. Không nên dựng một cầu nối chung biến event Kafka ngược thành command trên RabbitMQ: không ai sở hữu việc chuyển đổi, và vòng lặp (event sinh command sinh event) khó phát hiện. Service nào cần phản ứng với event thì tự consume Kafka và tự quyết định có phát command hay không.

## 12.3 Ví dụ thực tế

Bối cảnh: service đặt vé cần báo giá (pricing) theo thời gian thực. Pricing tốn 50–300 ms CPU mỗi lần tính (trung bình ~175 ms, p99 ~300 ms), chạy 6 instance lúc bình thường và scale lên 18 instance trong đợt mở bán, đỉnh 400 yêu cầu/giây. Người dùng chờ tối đa 2 giây. Ngoài ra, mỗi vé bán ra phát sự kiện `ticket.sold` cho analytics, CRM và đối soát, trong đó analytics cần đọc lại từ đầu khi đổi mô hình.

Báo giá là **query**, theo khuyến nghị ở 12.4 đáng lẽ đi HTTP/gRPC. Ở đây dùng broker vì một lý do cụ thể: đỉnh 400 req/s trong đợt mở bán, khi số instance còn đang scale lên. **Pricing: request-reply qua RabbitMQ**:

```java
@Configuration
class PricingRpcConfig {
    // Boot không tạo sẵn AsyncRabbitTemplate; dựng từ RabbitTemplate (dùng direct reply-to).
    @Bean
    AsyncRabbitTemplate pricingRpc(RabbitTemplate template) {
        AsyncRabbitTemplate async = new AsyncRabbitTemplate(template);
        async.setReceiveTimeout(2_000);   // khớp ngân sách chờ của người dùng (mặc định 30 s)
        return async;
    }

    // ...AsType cần SmartMessageConverter; Boot gắn bean converter này cho template và listener.
    @Bean
    MessageConverter json() {
        return new JacksonJsonMessageConverter();   // Spring AMQP 4.x (Jackson 3)
    }
}

@Service
class PricingClient {
    private final AsyncRabbitTemplate rabbit;

    PricingClient(AsyncRabbitTemplate pricingRpc) {
        this.rabbit = pricingRpc;
    }

    CompletableFuture<Quote> quote(QuoteRequest req) {
        return rabbit.convertSendAndReceiveAsType(
            "", "pricing.rpc", req,
            m -> { m.getMessageProperties().setExpiration("1700"); return m; },   // 2 s − p99 xử lý
            new ParameterizedTypeReference<Quote>() {});
    }
}

@Component
class PricingResponder {
    private final PricingEngine engine;

    PricingResponder(PricingEngine engine) {
        this.engine = engine;
    }

    @RabbitListener(queues = "pricing.rpc", concurrency = "4")
    Quote handle(QuoteRequest req) {           // giá trị trả về được gửi tới reply_to
        return engine.price(req);
    }
}
```

```yaml
# Responder: prefetch thấp để request chờ nằm trong queue, nơi TTL còn hiệu lực
spring.rabbitmq.listener.simple.prefetch: 2
```

**`ticket.sold`: event**. Nếu tổ chức đã có Kafka, sự kiện này đi qua Kafka; nếu không, một RabbitMQ stream bind vào exchange sự kiện ([chương 14](./14-usecase-ordering-streams.md)). Analytics đọc lại theo offset.

Lý do thiết kế:

- **Timeout 2 s, `expiration` 1,7 s, prefetch 2**: request được lấy ra sau 1,7 s không kịp trả lời trong 2 s, nên bỏ ở queue; prefetch thấp giữ request trong queue để TTL có tác dụng.
- **Capacity**: 400 req/s × ~175 ms ≈ 70 request xử lý đồng thời; 18 instance × 4 consumer = 72, vừa đủ. Load leveling chỉ có ích khi backlog xả hết trong ngân sách chờ. Trong lúc mới có 6 instance (24 consumer ≈ 140 req/s), phần vượt quá sẽ hết hạn sau 1,7 s và người dùng nhận lỗi. Broker không tạo thêm năng lực; nó biến quá tải thành timeout có kiểm soát thay vì làm sập responder.
- **Default exchange + tên queue**: báo giá là query tới đúng một service, không cần routing linh hoạt.
- **Báo giá là query không có side effect**, nên timeout rồi thử lại là an toàn. Nếu đây là command có side effect (giữ ghế), responder phải idempotent theo `correlation_id` hoặc khoá nghiệp vụ.
- **`ticket.sold` không đi qua RPC hay queue command**: nhiều bên đọc, có bên cần đọc lại, nên đó là bài toán log.

## 12.4 Trade-off & so sánh

| Kênh | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| HTTP/gRPC đồng bộ | Gọi trực tiếp qua service discovery/load balancer | Query cần kết quả ngay, latency thấp nhất, tải đều | Đỉnh tải làm responder quá tải; caller phải tự retry, circuit breaker | Thấp |
| RabbitMQ request-reply (direct reply-to) | Queue command + reply về channel | Đỉnh tải cần load leveling; responder co giãn tự do; không muốn service discovery | Thêm bước nhảy; reply mất nếu requester ngắt; broker là phụ thuộc của mọi lời gọi | Trung bình |
| RabbitMQ command một chiều (không chờ reply) | Queue command, kết quả qua event/callback | Command có thể xử lý muộn; cần retry/DLQ | Bên gửi cần kết quả đồng bộ | Trung bình |
| Kafka request-reply (Spring `ReplyingKafkaTemplate`) | Hai topic + correlation header, dựng ở thư viện | Đã chỉ có Kafka | Không phải tính năng broker; reply topic, partition, consumer group phải được thiết kế | Cao |
| NATS request-reply | Inbox subject, có sẵn trong giao thức | RPC nhẹ, độ trễ thấp, nhiều ngôn ngữ | Không có load leveling bền nếu không dùng JetStream | Thấp |
| Event qua log (Kafka / RabbitMQ stream) | Ghi một lần, nhiều nhóm đọc theo offset | Event nhiều bên đọc, cần đọc lại | Command cần đúng một bên xử lý, retry từng message | Theo công nghệ |

**Khuyến nghị.** Phân loại từng message. **Command → RabbitMQ queue** (một chiều nếu được, request-reply khi bên gửi cần kết quả mà vẫn muốn load leveling). **Event → log** (Kafka nếu đã có, hoặc cần giữ event lâu, cần compaction hay tiered storage (chương 14); RabbitMQ stream nếu muốn một broker). **Query → HTTP/gRPC** trừ khi có lý do cụ thể về đỉnh tải. Kiến trúc lai RabbitMQ + Kafka là hợp lý khi cả hai loại đều nhiều. Mình chỉ gom về một broker khi đội vận hành nhỏ, và khi đó chọn broker phủ được loại message chiếm đa số. Cái giá cụ thể: gom về RabbitMQ thì event mất compaction và tiered storage (stream bị giới hạn bởi đĩa cục bộ); gom về Kafka thì phải tự dựng retry, DLQ và correlation cho command, vì share group tới Kafka 4.3 vẫn chưa có DLQ.

## 12.5 Best practices

- **Phân loại command/event/query cho từng message trong thiết kế.** Vì sao: tính chất (số bên xử lý, nhu cầu đọc lại, nhu cầu kết quả) quyết định kênh. Khi không áp dụng: hệ thống rất nhỏ, một kênh duy nhất là đủ.
- **Đặt `expiration` cho request RPC bằng timeout của requester trừ p99 thời gian xử lý, kèm prefetch thấp.** Vì sao: request không ai chờ vẫn tốn tài nguyên responder, và TTL không áp dụng cho message đã nằm trong buffer consumer. Khi không áp dụng: command có side effect phải hoàn tất dù requester đã bỏ.
- **Responder idempotent cho mọi command có side effect.** Vì sao: timeout + retry sinh duplicate. Khi không áp dụng: query thuần.
- **Dùng `AsyncRabbitTemplate` thay vì chặn thread khi RPC tải cao.** Vì sao: mỗi lời gọi đồng bộ giữ một thread cho tới khi có reply hoặc hết timeout. Khi không áp dụng: tải thấp, code đơn giản quan trọng hơn.
- **Lưu trạng thái Saga ở orchestrator, không trong broker.** Vì sao: broker không truy vấn được "Saga X đang ở bước nào". Khi không áp dụng: Saga dạng choreography, vốn không có orchestrator nên trạng thái phân tán theo từng service.

## 12.6 Lỗi thường gặp trong production

- **Triệu chứng**: RPC timeout hàng loạt trong đỉnh tải, sau đó responder vẫn bận một lúc lâu dù traffic đã giảm. **Nguyên nhân**: request đã bị bỏ vẫn nằm trong queue và được xử lý. **Phát hiện**: độ sâu queue RPC; tỉ lệ reply bị bỏ ở requester. **Khắc phục**: `expiration` cho request; giới hạn độ dài queue RPC với `reject-publish`, kèm `publisher-confirm-type: correlated` để requester nhận `basic.nack` và trả lỗi ngay thay vì chờ hết timeout; giảm prefetch của responder.
- **Triệu chứng**: một phần reply không bao giờ tới requester. **Nguyên nhân**: requester dùng direct reply-to nhưng consume và publish trên hai channel khác nhau, hoặc requester reconnect giữa chừng. **Phát hiện**: lỗi channel về reply-to; reply bị broker bỏ. **Khắc phục**: dùng template của framework; chấp nhận rằng reply không chịu lỗi và thiết kế retry ở requester.
- **Triệu chứng**: ghế bị giữ hai lần cho cùng một yêu cầu. **Nguyên nhân**: requester timeout và thử lại command không idempotent. **Phát hiện**: đối soát theo khoá nghiệp vụ. **Khắc phục**: idempotency key cho command.
- **Triệu chứng**: service mới cần lịch sử sự kiện nhưng mọi sự kiện đã đi qua queue command. **Nguyên nhân**: dùng queue cho event cần đọc lại. **Phát hiện**: lúc thiết kế service mới. **Khắc phục**: thêm stream hoặc Kafka cho event; giữ queue cho command.

## 12.7 Câu hỏi Senior/Architect

1. Phân loại 5 message trong hệ thống của bạn thành command/event/query và chọn kênh. Lập luận theo tính chất nào? *Ý chính*: số bên xử lý, nhu cầu kết quả, nhu cầu đọc lại.
2. Direct reply-to rẻ hơn reply queue riêng ở đâu, và trả giá gì? *Ý chính*: không khai báo/lưu queue; no-ack, cùng channel, reply mất khi requester ngắt.
3. Timeout ở requester có huỷ việc ở responder không? Thiết kế gì để tránh lãng phí và duplicate? *Ý chính*: không; `expiration`, idempotency, bỏ reply muộn.
4. Khi nào RPC qua RabbitMQ tốt hơn gRPC? *Ý chính*: đỉnh tải, load leveling, không muốn discovery; tệ hơn khi cần latency thấp nhất, tải đều.
5. Vì sao `x-local-random` bỏ message khi node không có queue cục bộ, và điều đó đặt ra yêu cầu triển khai gì? *Ý chính*: mỗi node phải có responder; phân bố pod theo node.
6. Thiết kế kiến trúc lai RabbitMQ + Kafka cho một hệ thống đặt hàng. Ranh giới ở đâu và ai sở hữu việc chuyển đổi giữa hai bên? *Ý chính*: command trên RabbitMQ, event trên Kafka; outbox phát event; tránh cầu nối hai chiều.

## Nguồn tham khảo

- RabbitMQ docs — Direct Reply-to: https://www.rabbitmq.com/docs/direct-reply-to
- RabbitMQ docs — Local Random Exchange: https://www.rabbitmq.com/docs/local-random-exchange
- RabbitMQ docs — Time-To-Live and Expiration: https://www.rabbitmq.com/docs/ttl
- Spring AMQP reference — Request/Reply Messaging: https://docs.spring.io/spring-amqp/reference/amqp/request-reply.html
- Chris Richardson — Pattern: Transactional outbox: https://microservices.io/patterns/data/transactional-outbox.html
- NATS — JetStream: https://docs.nats.io/nats-concepts/jetstream
