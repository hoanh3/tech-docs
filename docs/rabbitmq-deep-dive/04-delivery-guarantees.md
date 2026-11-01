---
title: Không mất message — publisher confirm, consumer ack, persistence, idempotency
chapter: 4
status: final
updated: 2026-10-09
---

# 4. Không mất message — publisher confirm, consumer ack, persistence, idempotency

> **Tóm tắt** — Message có thể mất hoặc bị nhân đôi ở ba chặng: producer → broker, lưu trữ tại broker, và broker → consumer. Mỗi chặng có cơ chế riêng để chặn. Luận điểm: RabbitMQ chỉ cho at-least-once khi có đủ cả bốn điều kiện: durable queue (quorum queue hoặc classic với persistent message), [publisher confirm](./appendix-a-glossary.md#publisher-confirm), manual ack sau khi xử lý xong, và không có đường mất do định tuyến. Thiếu một điều kiện là mất bảo đảm. Bốn điều kiện này bảo vệ đoạn từ publisher tới consumer; nếu message sinh ra từ một thay đổi DB thì cần thêm transactional outbox, nếu không message vẫn mất trước khi tới publisher. "Exactly-once" chỉ đạt được bằng [idempotency](./appendix-a-glossary.md#idempotency) ở consumer, không đạt được bằng cấu hình broker. Đọc xong, bạn rà soát được một luồng message và chỉ ra chính xác chỗ nó có thể mất.
>
> **Tiền đề** — [Chương 2](./02-amqp-routing-model.md), [Chương 3](./03-queue-types.md)
>
> **Câu hỏi chương này trả lời**
> - Broker gửi confirm vào thời điểm nào, và confirm *không* bảo đảm điều gì?
> - Auto ack, manual ack và `AcknowledgeMode.AUTO` của Spring khác nhau ra sao?
> - Duplicate sinh ra từ đâu, và vì sao không thể loại bỏ nó ở broker?
> - Làm sao ghi DB và publish message mà không mất một trong hai?

## 4.1 Khái niệm & bài toán gốc

Một message đi qua ba chặng, và mỗi chặng có một câu hỏi "ai chịu trách nhiệm lúc này":

```mermaid
flowchart LR
  A[App ghi DB] -->|"chặng 0: dual-write"| P[publisher]
  P -->|"chặng 1: mạng"| B[(broker)]
  B -->|"chặng 2: lưu trữ / node chết"| B
  B -->|"chặng 3: giao"| C[consumer]
  C -->|"xử lý + ack"| B
```

Ở **chặng 1**, publisher gửi xong chưa có nghĩa broker đã nhận: message còn nằm trong TCP buffer khi connection đứt (kể cả lúc broker đang chặn publish, khiến message nằm lâu hơn trong buffer) là mất. Ở **chặng 2**, broker đã nhận nhưng chưa ghi đĩa hoặc chưa nhân bản thì node chết sẽ làm mất message. Ở **chặng 3**, broker giao rồi coi như xong, trong khi consumer crash giữa lúc xử lý. Ngoài ba chặng còn **chặng 0**: ứng dụng ghi DB thành công rồi crash trước khi publish, hoặc publish rồi transaction DB rollback. Đây là bài toán [dual-write](./appendix-a-glossary.md#dual-write).

Mỗi cơ chế chặn mất ở một chặng đều có cùng một tác dụng phụ: nó **sinh duplicate**. Không nhận được confirm thì publisher gửi lại, dù broker có thể đã nhận bản đầu. Consumer xử lý xong nhưng crash trước khi ack thì broker giao lại. Vì vậy mức bảo đảm thực tế của RabbitMQ là **at-least-once**, và phía consumer phải chịu được trùng lặp. Không có cấu hình nào của broker loại được duplicate ở chặng 3: broker không thể biết consumer đã làm xong phần việc bên ngoài (ghi DB, gọi API) trước khi chết hay chưa.

## 4.2 Cơ chế hoạt động

### 4.2.1 Publisher confirm

Publisher bật chế độ confirm trên channel (`confirm.select`). Từ đó broker đánh số mỗi message theo thứ tự publish và trả `basic.ack` (hoặc `basic.nack`) kèm số thứ tự, có thể gộp nhiều message bằng cờ `multiple`. Theo docs, thời điểm broker ack là:

| Trường hợp | Broker ack khi |
|---|---|
| Classic queue, message persistent, queue durable | Mọi queue nhận đã chấp nhận message và message đã được ghi đĩa |
| Quorum queue | Đa số replica đã nhận và báo lại leader (chương 3, mục 3.2.3) |
| Message không định tuyến được | Exchange xác định không có route; nếu `mandatory`, `basic.return` tới **trước** `basic.ack` |

`basic.nack` từ broker hiếm: docs nói nó chỉ xảy ra khi có lỗi nội bộ ở process của queue. Có thêm một trường hợp do cấu hình: queue đặt `overflow=reject-publish` và đang đầy thì publisher nhận nack ([chương 6](./06-failure-handling-dlx.md)). Nack có nghĩa "broker không nhận trách nhiệm". Publisher quyết định gửi lại hay báo lỗi.

Còn một lựa chọn nữa là **AMQP transaction** (`tx.select`/`tx.commit`): mỗi commit chờ đồng bộ. Docs cho biết dùng transaction làm throughput giảm khoảng **250 lần** so với confirm. Không có lý do dùng `tx` cho bảo đảm giao nhận trong hệ thống mới.

Có ba cách chờ confirm, khác nhau ở chỗ đánh đổi throughput lấy độ đơn giản:

1. **Chờ từng message** (đồng bộ): đơn giản, nhưng mỗi message chờ một round-trip cộng thời gian broker ghi đĩa hoặc nhân bản, nên throughput mỗi channel tối đa ≈ 1/(RTT + độ trễ confirm).
2. **Chờ theo lô**: publish N message rồi chờ tất cả; lô lỗi thì không biết message nào, phải gửi lại cả lô.
3. **Bất đồng bộ** (correlated): giữ map `sequence → message`, xoá khi ack, gửi lại khi nack hoặc timeout. Throughput cao nhất, code phức tạp nhất.

### 4.2.2 Persistence và durable

Hai thuộc tính độc lập: queue **durable** sống sót qua restart; message **persistent** (`delivery_mode=2`) được ghi đĩa. Với classic queue cần *cả hai*: persistent message trong non-durable queue vẫn mất khi restart, transient message trong durable queue cũng vậy. Quorum queue đơn giản hơn: mọi message đều được ghi đĩa và nhân bản bất kể `delivery_mode`.

### 4.2.3 Consumer acknowledgement

Có hai chế độ ở mức AMQP:

- **Automatic ack** (`autoAck=true`): broker coi message xong ngay khi ghi vào socket. Consumer crash lúc đang xử lý thì message mất. Đây là at-most-once.
- **Manual ack**: consumer gọi `basic.ack` sau khi xử lý xong; `basic.nack` hoặc `basic.reject` khi thất bại, với `requeue=true` (đưa lại queue) hoặc `false` (dead-letter nếu có DLX, nếu không thì bỏ). Message chưa ack mà channel đóng thì broker tự đưa lại queue và đặt cờ `redelivered=true`.

Một chỗ nhầm phổ biến: **`AcknowledgeMode.AUTO` của Spring AMQP không phải auto ack của AMQP**. Ở chế độ `AUTO` (mặc định của Spring), container dùng manual ack ở mức giao thức. Listener trả về bình thường thì container ack; listener ném exception thì container nack. Requeue hay không do `defaultRequeueRejected` quyết định, và giá trị này mặc định là `true`. `AmqpRejectAndDontRequeueException` luôn buộc *không* requeue. Muốn tương đương auto ack của AMQP, phải đặt `AcknowledgeMode.NONE`.

Hệ quả nguy hiểm của mặc định Spring: một exception do dữ liệu hỏng sẽ được requeue, giao lại, lỗi lại, thành vòng lặp nóng. Với quorum queue ở 4.0–4.2, vòng lặp này bị chặn bởi delivery limit (mặc định 20, chương 3). Từ 4.3, delivery limit chỉ đếm lần giao bị coi là thất bại: `basic.reject` có tính, `basic.nack` thì không, nên nó chỉ chặn được nếu framework của bạn trả lỗi bằng reject; hãy kiểm tra. Với classic queue thì không có gì chặn. Cách xử lý đúng nằm ở [chương 6](./06-failure-handling-dlx.md).

### 4.2.4 Duplicate và idempotent consumer

Duplicate tới từ hai nguồn: publisher gửi lại khi không chắc (chặng 1), và broker giao lại message chưa ack (chặng 3). Cờ `redelivered` chỉ phủ nguồn thứ hai và chỉ là gợi ý "có thể đã xử lý". Header `x-delivery-count` của quorum queue cũng chỉ là gợi ý, và từ RabbitMQ 4.3 nó chỉ tăng khi lần giao bị coi là thất bại (`basic.reject`, consumer crash, mất kết nối) chứ không tăng với `basic.nack`. Muốn biết message đã được giao bao nhiêu lần, xem header mới `x-acquired-count`. Không header nào thay được dedup.

Muốn xử lý trùng an toàn, consumer phải **idempotent**. Ba kỹ thuật, theo thứ tự ưu tiên:

1. **Thao tác tự nhiên idempotent**: `UPSERT` theo khoá nghiệp vụ, "đặt trạng thái = PAID" thay vì "cộng thêm tiền".
2. **Bảng dedup trong cùng transaction**: lưu `message_id` đã xử lý với unique constraint, insert cùng transaction với thay đổi nghiệp vụ. Trùng thì câu insert không ghi dòng nào (`INSERT ... ON CONFLICT DO NOTHING` hoặc tương đương); consumer bỏ qua phần nghiệp vụ và trả về bình thường để được ack. Đừng dựa vào exception của unique constraint: với nhiều DB và JPA, exception đó làm hỏng cả transaction hiện tại.
3. **Kiểm tra trạng thái trước khi làm**: đọc trạng thái nghiệp vụ hiện tại; đã ở trạng thái đích thì bỏ qua. Cần khoá hoặc version để tránh race giữa hai bản trùng xử lý đồng thời.

Kỹ thuật 2 đòi hỏi `message_id` ổn định. Publisher phải đặt nó **trước lần gửi đầu tiên** và giữ nguyên khi gửi lại; nếu sinh mới mỗi lần gửi thì dedup vô dụng.

### 4.2.5 Dual-write và transactional outbox

Chặng 0 không giải được bằng confirm. Nếu publish trước rồi commit DB, DB có thể rollback sau khi message đã đi. Nếu commit DB trước rồi publish, ứng dụng có thể crash ở giữa. [Transactional outbox](./appendix-a-glossary.md#transactional-outbox) (pattern của Chris Richardson) giải bằng cách ghi message vào bảng `outbox` **trong cùng transaction** với thay đổi nghiệp vụ. Một tiến trình riêng đọc bảng outbox, publish có confirm, rồi đánh dấu đã gửi. Tiến trình đó có thể crash sau khi publish mà trước khi đánh dấu, nên outbox cũng sinh duplicate, và consumer vẫn phải idempotent. Outbox không loại bỏ duplicate; nó loại bỏ **mất message** ở chặng 0.

## 4.3 Ví dụ thực tế

Bối cảnh: service đơn hàng của một sàn thương mại điện tử, khoảng 300 đơn/giây cao điểm, mỗi đơn phải sinh đúng một sự kiện `order.created` cho service thanh toán. Mất sự kiện thì khách đã đặt mà không bao giờ bị trừ tiền; trùng sự kiện thì có nguy cơ trừ hai lần.

**Phía publisher**: outbox + relay publish có confirm (Spring Boot 4.1 / Spring AMQP 4.1).

```yaml
spring:
  rabbitmq:
    publisher-confirm-type: correlated   # confirm bất đồng bộ, gắn với CorrelationData
    publisher-returns: true              # nhận basic.return khi unroutable
    template:
      mandatory: true
```

```java
@Component
class OutboxRelay {
    private static final Logger log = LoggerFactory.getLogger(OutboxRelay.class);
    private final RabbitTemplate rabbit;
    private final OutboxRepository outbox;

    OutboxRelay(RabbitTemplate rabbit, OutboxRepository outbox) {
        this.rabbit = rabbit;
        this.outbox = outbox;
        // Unroutable: không có binding nào → coi là lỗi cấu hình, không đánh dấu đã gửi.
        // RabbitTemplate chỉ giữ một ReturnsCallback; trong thực tế khai báo ở một @Configuration duy nhất.
        rabbit.setReturnsCallback(r -> log.error("unroutable {} {}", r.getRoutingKey(), r.getReplyText()));
    }

    @Scheduled(fixedDelay = 200)
    void relay() {
        // Lấy dòng PENDING, hoặc IN_FLIGHT quá 30 s chưa có confirm; đánh dấu IN_FLIGHT trong cùng câu lệnh.
        // Nhờ vậy lô đang chờ confirm không bị gửi lại mỗi 200 ms và số message in-flight có trần.
        for (OutboxRow row : outbox.claimBatch(500, Duration.ofSeconds(30))) {
            // message_id = id của dòng outbox → giữ nguyên qua mọi lần gửi lại.
            CorrelationData cd = new CorrelationData(row.id().toString());
            rabbit.convertAndSend("orders", "order.created", row.payload(), m -> {
                m.getMessageProperties().setMessageId(row.id().toString());
                m.getMessageProperties().setDeliveryMode(MessageDeliveryMode.PERSISTENT);
                return m;
            }, cd);
            cd.getFuture().whenComplete((confirm, ex) -> {
                if (ex == null && confirm.ack() && cd.getReturned() == null) {
                    outbox.markSent(row.id());   // chỉ đánh dấu khi broker đã nhận trách nhiệm
                } else {
                    outbox.markPending(row.id());   // nack / returned → gửi lại ở lượt sau (duplicate có chủ đích)
                }
                // không có confirm sau 30 s → claimBatch lấy lại dòng này (cũng là duplicate có chủ đích)
            });
        }
    }
}
```

**Phía consumer**: manual ack ở mức AMQP (Spring `AUTO`), idempotent bằng bảng dedup trong cùng transaction.

```java
@Component
class PaymentListener {
    private final DedupRepository dedup;     // INSERT vào processed_messages, false nếu trùng khoá
    private final PaymentService payments;

    PaymentListener(DedupRepository dedup, PaymentService payments) {
        this.dedup = dedup;
        this.payments = payments;
    }

    @RabbitListener(queues = "payment.order-created")
    @Transactional
    void onOrderCreated(OrderCreated event, @Header(AmqpHeaders.MESSAGE_ID) String messageId) {
        // INSERT ... ON CONFLICT (message_id) DO NOTHING; trả false nếu 0 dòng được ghi.
        // Không dựa vào exception: exception của constraint làm hỏng transaction hiện tại.
        if (!dedup.tryRecord(messageId)) {
            return; // đã xử lý: trả về bình thường → container ack, message biến mất
        }
        payments.charge(event.orderId(), event.amount());
    }
}
```

Lý do thiết kế:

- **Không đánh dấu outbox khi bị return.** Confirm ack *cả* message unroutable (mục 4.2.1), nên chỉ dựa vào ack là sai. `cd.getReturned()` khác null nghĩa là message không vào queue nào.
- **Dedup cùng transaction với `charge`.** Nếu ghi dedup ở transaction riêng, crash giữa hai bước sẽ hoặc bỏ sót thanh toán, hoặc chặn lần xử lý lại. Điều này chỉ đúng vì ở đây `charge` ghi một bản ghi thanh toán vào *cùng DB*. Nếu nó gọi cổng thanh toán bên ngoài, transaction DB không bao được lời gọi đó: crash sau khi API thành công mà trước commit sẽ rollback dòng dedup, và lần giao lại trừ tiền lần nữa. Khi đó phải truyền `messageId` làm idempotency key cho API của cổng thanh toán, vì chỉ bên nhận lời gọi mới loại được trùng ở phía họ.
- **Nhánh trùng lặp trả về bình thường** để container ack. Ném exception ở nhánh này sẽ làm message bị requeue mãi.
- **Relay chạy 200 ms một lần, mỗi lần 500 dòng**: với 300 đơn/giây, độ trễ thêm khoảng 200 ms và mỗi lượt dư sức. Đây là đánh đổi giữa latency và tải DB của việc quét outbox.

## 4.4 Trade-off & so sánh

| Cơ chế | Chặn mất ở | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Không confirm, auto ack | — | Telemetry, metric chấp nhận mất | Mọi dữ liệu nghiệp vụ | Thấp nhất |
| Publisher confirm đồng bộ | Chặng 1 | Throughput thấp, code đơn giản | Throughput bị chặn ở ≈ 1/(RTT + độ trễ confirm) | Latency |
| Publisher confirm bất đồng bộ | Chặng 1 | Throughput cao | Code phải quản lý message đang chờ, timeout, gửi lại | Độ phức tạp code |
| AMQP transaction (`tx`) | Chặng 1 | Hầu như không còn trường hợp nào | Throughput giảm ~250 lần theo docs | Rất cao |
| Quorum queue | Chặng 2 | Mất node không mất message | Latency ghi cao hơn classic vì confirm chờ đa số replica | Tài nguyên Raft |
| Manual ack sau xử lý | Chặng 3 | Mọi consumer nghiệp vụ | Sinh duplicate khi crash sau xử lý trước ack | Cần idempotency |
| Transactional outbox | Chặng 0 | Có DB và cần nhất quán DB ↔ message | Thêm độ trễ, bảng outbox phải dọn | Tải DB + relay |
| Idempotent consumer | Duplicate (hậu quả của mọi cơ chế trên) | Luôn cần khi có at-least-once | — | Bảng dedup hoặc thiết kế thao tác |

**Khuyến nghị.** Mặc định cho dữ liệu nghiệp vụ: **quorum queue + publisher confirm bất đồng bộ + `mandatory`/AE + manual ack sau xử lý + consumer idempotent**. Thêm **outbox** khi message phát sinh từ một thay đổi DB. Mình chỉ hạ chuẩn khi dữ liệu được phép mất *và* điều đó được ghi rõ trong thiết kế. Hệ thống "không mất message" mà thiếu một mắt xích thì nguy hiểm hơn hệ thống thừa nhận mất message, vì không ai giám sát chỗ hở.

## 4.5 Best practices

- **Ack sau khi side effect đã bền vững, không ack trước.** Vì sao: ack trước rồi crash là mất; ack sau rồi crash chỉ trùng, và trùng thì xử lý được bằng idempotency. Khi không áp dụng: dữ liệu chấp nhận mất và throughput là ưu tiên.
- **Đặt `message_id` ổn định ở nguồn.** Vì sao: dedup chỉ hoạt động khi bản gửi lại mang cùng định danh. Khi không áp dụng: thao tác tự nhiên idempotent theo khoá nghiệp vụ.
- **Không ném exception cho lỗi dữ liệu khi `defaultRequeueRejected=true`.** Vì sao: message bị requeue và giao lại vô hạn (classic) hoặc tới delivery limit (quorum). Dùng `AmqpRejectAndDontRequeueException` hoặc đặt `default-requeue-rejected: false` kèm DLX. Khi không áp dụng: lỗi tạm thời mà bạn *muốn* thử lại ngay — nhưng ngay cả khi đó, retry có backoff tốt hơn ([chương 6](./06-failure-handling-dlx.md)).
- **Giới hạn số message chờ confirm phía publisher.** Vì sao: nếu broker chậm hoặc bị chặn ([chương 7](./07-flow-control-resources.md)), map chờ confirm phình vô hạn trong RAM của ứng dụng. Khi không áp dụng: publisher đồng bộ.

## 4.6 Lỗi thường gặp trong production

- **Triệu chứng**: thỉnh thoảng thiếu message dù đã bật confirm và mọi confirm đều ack. **Nguyên nhân**: message unroutable vẫn được ack. **Phát hiện**: `rabbitmq_global_messages_unroutable_dropped_total` / `rabbitmq_global_messages_unroutable_returned_total` tăng; queue AE có message. **Khắc phục**: `mandatory` + return callback hoặc AE (chương 2).
- **Triệu chứng**: CPU consumer 100%, cùng một message xuất hiện trong log hàng nghìn lần. **Nguyên nhân**: exception + requeue mặc định của Spring trên classic queue. **Phát hiện**: `rabbitmq_global_messages_redelivered_total` tăng vọt; log lặp. **Khắc phục**: DLX + không requeue cho lỗi không phục hồi được; chuyển sang quorum queue để có delivery limit.
- **Triệu chứng**: khách bị trừ tiền hai lần sau sự cố mạng. **Nguyên nhân**: consumer không idempotent; message được giao lại sau khi channel đứt giữa xử lý và ack. **Phát hiện**: đối soát nghiệp vụ; log có `redelivered=true`. **Khắc phục**: bảng dedup cùng transaction.
- **Triệu chứng**: bộ nhớ publisher tăng dần, cuối cùng OOM, trùng thời điểm broker có memory alarm. **Nguyên nhân**: broker ngừng đọc socket nên confirm không về, trong khi ứng dụng vẫn đưa message mới (hoặc bản gửi lại) vào hàng đợi nội bộ và map chờ confirm không có giới hạn. **Phát hiện**: heap ứng dụng; `connection.blocked`. **Khắc phục**: giới hạn số message in-flight; timeout confirm; xem [chương 7](./07-flow-control-resources.md).

## 4.7 Câu hỏi Senior/Architect

1. Liệt kê các chỗ một message có thể mất từ lúc ghi DB tới lúc consumer xử lý xong, và cơ chế chặn từng chỗ. *Ý chính*: dual-write/outbox; confirm; quorum/persistent; manual ack; unroutable.
2. Vì sao broker không thể cung cấp exactly-once *xử lý* cho consumer có side effect bên ngoài? *Ý chính*: broker không quan sát được side effect; crash giữa side effect và ack.
3. `AcknowledgeMode.AUTO` của Spring khác `autoAck=true` của AMQP thế nào, và mặc định nào dễ gây sự cố? *Ý chính*: Spring ack sau listener; exception → requeue mặc định → vòng lặp nóng.
4. Outbox có loại bỏ duplicate không? *Ý chính*: không; relay có thể crash sau khi publish, trước khi đánh dấu; vẫn cần idempotency.
5. Thiết kế bảng dedup: giữ bao lâu, và chuyện gì xảy ra nếu dọn quá sớm? *Ý chính*: giữ lâu hơn cửa sổ gửi lại tối đa (retry publisher + redelivery); dọn sớm → duplicate lọt qua.
6. Khi nào confirm theo lô tốt hơn confirm bất đồng bộ? *Ý chính*: publisher batch tự nhiên (job import), chấp nhận gửi lại cả lô, code đơn giản hơn.

## Nguồn tham khảo

- RabbitMQ docs — Consumer Acknowledgements and Publisher Confirms: https://www.rabbitmq.com/docs/confirms
- RabbitMQ docs — Quorum Queues: https://www.rabbitmq.com/docs/quorum-queues
- RabbitMQ docs — Publishers: https://www.rabbitmq.com/docs/publishers
- RabbitMQ docs — Queue Length Limit: https://www.rabbitmq.com/docs/maxlength
- Spring AMQP reference — Message Listener Container Configuration: https://docs.spring.io/spring-amqp/reference/amqp/containerAttributes.html
- Spring AMQP reference — Resilience: Recovering from Errors and Broker Failures: https://docs.spring.io/spring-amqp/reference/amqp/resilience-recovering-from-errors-and-broker-failures.html
- Spring Boot — Application properties: https://docs.spring.io/spring-boot/appendix/application-properties/index.html
- Spring AMQP 4.1.0 available (2026-06-09): https://spring.io/blog/2026/06/09/spring-amqp-4-1-0-available/
- Chris Richardson — Pattern: Transactional outbox: https://microservices.io/patterns/data/transactional-outbox.html
- RabbitMQ Java client API guide: https://www.rabbitmq.com/client-libraries/java-api-guide
