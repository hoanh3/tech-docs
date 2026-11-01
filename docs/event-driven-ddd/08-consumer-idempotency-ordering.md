---
title: Phía consumer — idempotency, ordering, retry và DLQ
chapter: 8
status: final
updated: 2026-10-09
---

# 8. Phía consumer — idempotency, ordering, retry và DLQ

> **Tóm tắt** — Chương 7 kết thúc với một sự thật: outbox cho at-least-once, nên consumer sẽ nhận trùng. Chương này nhận phần trách nhiệm đó. Consumer phải xử lý đúng khi message trùng lặp, đến sai thứ tự, hoặc liên tục lỗi — và cả ba đều là chuyện bình thường hằng ngày ở production, không phải trường hợp biên. Luận điểm: ở mức nghiệp vụ không tồn tại exactly-once delivery giữa các hệ thống; tính đúng đắn đến từ idempotent consumer cộng ordering theo key, và đó là trách nhiệm thiết kế, không phải một cấu hình broker.
>
> **Tiền đề** — [Chương 7](./07-reliable-publishing-outbox.md)
>
> **Câu hỏi chương này trả lời**
> - Làm sao để xử lý cùng một event hai lần cho cùng kết quả?
> - Thứ tự được đảm bảo ở đâu, mất ở đâu, và khi nào sai thứ tự là vô hại?
> - Retry, DLQ và poison message nên thiết kế ra sao để không đổi lỗi này lấy lỗi khác?

## 8.1 Khái niệm & bài toán gốc

Consumer nhận trùng vì ít nhất bốn lý do độc lập: relay outbox gửi lại sau sự cố (chương 7); consumer xử lý xong nhưng chết trước khi commit offset; rebalance chuyển partition sang consumer khác trước khi offset kịp commit; và người vận hành chủ động replay từ một offset cũ. Lý do 2 và 3 có thể loại bỏ bằng cách lưu offset trong cùng transaction với side effect rồi seek khi được giao partition; nhưng lý do 1 (relay gửi lại) và lý do 4 (replay chủ động) vẫn còn, nên consumer vẫn phải chịu được trùng.

Thứ tự cũng không được đảm bảo như nhiều người nghĩ. Kafka đảm bảo thứ tự trong *một partition*; ngoài ra mọi thứ khác — giữa các partition, giữa các topic, sau khi retry đưa message sang topic khác — đều có thể đảo.

Lỗi xử lý là trạng thái thường trực. Database của consumer tạm thời chậm, API bên thứ ba trả 503, một event có dữ liệu mà code không lường trước. Bài toán của chương là thiết kế một consumer mà cả ba điều này không làm sai dữ liệu nghiệp vụ.

Kafka có exactly-once semantics, nhưng như [chương 7](./07-reliable-publishing-outbox.md) đã chỉ ra, phạm vi của nó là bên trong Kafka. Khi consumer ghi vào PostgreSQL hoặc gọi cổng thanh toán, hệ quả nằm ngoài phạm vi đó, và "effectively-once" phải được xây ở tầng ứng dụng. *Effectively-once* nghĩa là message có thể đến nhiều lần nhưng tác động nghiệp vụ chỉ xảy ra một lần. Đối lập là *at-most-once* (commit offset trước khi xử lý): không trùng, nhưng mất message khi process chết giữa chừng.

## 8.2 Cơ chế hoạt động

### 8.2.1 Idempotency: ba cách

Một [idempotent consumer](./appendix-a-glossary.md#idempotent-consumer) cho cùng kết quả dù xử lý một message một lần hay nhiều lần. Có ba cách đạt được, khác nhau ở chỗ bằng chứng "đã xử lý" được lưu ở đâu.

**Idempotency tự nhiên**: thao tác vốn idempotent. `UPDATE restaurant_status SET open = false WHERE id = ?` chạy hai lần vẫn cho cùng kết quả; `UPSERT` theo khoá tự nhiên cũng vậy. Đây là cách rẻ nhất, nhưng nó *không* chịu được sai thứ tự: hai event "mở" và "đóng" đến đảo ngược sẽ để lại trạng thái sai.

**Bảng [inbox](./appendix-a-glossary.md#inbox) (dedup table)**: ghi `eventId` vào bảng `processed_events` có unique constraint, *trong cùng transaction* với side effect. Bản trùng được phát hiện bằng `INSERT ... ON CONFLICT DO NOTHING` trả về 0 dòng — không dùng `INSERT` thường, vì vi phạm constraint trên PostgreSQL sẽ abort cả transaction. Cơ chế này chỉ đúng khi side effect và bảng inbox nằm cùng một database; nếu side effect là gọi API ra ngoài, inbox không bảo vệ được.

**Kiểm tra version**: lưu `aggregateVersion` cuối cùng đã áp dụng cho mỗi aggregate; event có version ≤ version đã lưu là bản trùng hoặc cũ, bỏ qua. Cách này xử lý được cả trùng lẫn một phần sai thứ tự, với điều kiện producer phát version tăng đơn điệu theo aggregate — đó là lý do metadata ở [chương 5](./05-domain-event-design.md) có `aggregateVersion`. Giới hạn của "một phần": event bị bỏ qua thì tác động của nó mất luôn. Cách này chỉ an toàn khi event mang đủ trạng thái để thay thế các event trước (ECST), hoặc khi event mới bao hàm event cũ (huỷ bao hàm đặt). Nếu `OrderItemsChanged` v2 đến sau `OrderNoteAdded` v3 và bị bỏ, phiếu nấu sai món; trường hợp đó phải buffer event đến sớm và áp theo đúng version liên tiếp.

### 8.2.2 Side effect ra ngoài: idempotency key

Khi consumer gọi cổng thanh toán để hoàn tiền, không có transaction nào bao được cả bảng inbox lẫn API bên ngoài. Cách xử lý chuẩn là truyền một **idempotency key** suy ra từ event (ví dụ `refund-<eventId>`) cho bên thứ ba, nếu họ hỗ trợ; khi đó gọi hai lần với cùng key cho cùng kết quả ở phía họ. Nếu bên thứ ba không hỗ trợ, phải tự xây: ghi và *commit* trạng thái "đang hoàn tiền cho event X" trong một transaction riêng trước khi gọi — ghi chung transaction với phần sau thì crash sẽ xoá dấu vết và lần sau lại gọi — và khi gặp lại event X ở trạng thái đó thì *hỏi* bên thứ ba kết quả thay vì gọi lại.

### 8.2.3 Ordering: thứ tự nằm ở đâu

Producer Kafka gửi record có key vào partition xác định bởi hash của key (murmur2) modulo số partition; record không có key được phân phối theo cơ chế uniform sticky từ KIP-794 (Kafka 3.3) [KIP-794]. Vì vậy mọi event của cùng một đơn hàng, nếu key là `orderId`, nằm cùng partition và giữ đúng thứ tự ghi. Đây là thứ tự mà consumer có thể dựa vào: **thứ tự theo key, không phải thứ tự toàn cục**.

Ba thứ phá vỡ thứ tự theo key:

1. **Tăng số partition**: ánh xạ `hash(key) mod N` thay đổi, nên event mới của một đơn có thể vào partition khác với event cũ của nó. Trong khoảng chuyển tiếp, hai partition chứa event của cùng đơn và được đọc song song.
2. **Retry không chặn (non-blocking)**: chuyển message lỗi sang topic retry để partition gốc chạy tiếp. Message sau của cùng key được xử lý *trước* message đang retry. Tài liệu Spring Kafka nói rõ chiến lược `@RetryableTopic` làm mất đảm bảo thứ tự của Kafka cho topic đó [Spring Kafka retry topics].
3. **Xử lý song song trong một consumer**: đưa record vào thread pool mà không giữ thứ tự theo key.

Đối chiếu với RabbitMQ: queue cổ điển với nhiều consumer cạnh tranh không giữ thứ tự xử lý. Muốn có thứ tự theo key, cấu hình phổ biến là consistent hash exchange để route cùng key vào cùng queue, kết hợp Single Active Consumer (`x-single-active-consumer`, chỉ đặt được qua queue argument) để mỗi queue chỉ có một consumer hoạt động tại một thời điểm [RabbitMQ consumers; RabbitMQ consistent hash]. Kết quả về bản chất giống partition của Kafka. Chi tiết vận hành nằm trong bộ tài liệu [rabbitmq-deep-dive](../rabbitmq-deep-dive/README.md).

### 8.2.4 Khi nào sai thứ tự là vô hại

Không phải consumer nào cũng cần thứ tự. Sai thứ tự vô hại khi thao tác **giao hoán** (cộng dồn số đơn trong ngày — thứ tự cộng không quan trọng), hoặc khi consumer có thể **tự sắp xếp lại** bằng version (bỏ qua event version thấp hơn cái đã áp dụng, chấp nhận "last writer wins" theo version chứ không theo thời điểm đến). Sai thứ tự có hại khi trạng thái phụ thuộc vào chuỗi chuyển trạng thái — nhận `OrderCancelled` trước `OrderPlaced` có thể tạo phiếu nấu cho đơn đã huỷ.

Với trường hợp có hại, có hai lựa chọn: giữ thứ tự ở hạ tầng (cùng partition, retry chặn), hoặc làm consumer chịu được sai thứ tự (lưu event "đến sớm" để áp sau, hoặc coi event huỷ là tombstone mà event đặt đến sau phải tôn trọng).

### 8.2.5 Retry, poison message và DLQ

Phân biệt hai loại lỗi vì chúng cần hai chiến lược ngược nhau. **Lỗi tạm thời** (DB timeout, 503) sẽ tự hết; retry có backoff là đúng. **Lỗi vĩnh viễn** (dữ liệu không parse được, bug logic với một dạng input) không bao giờ hết; retry chỉ chặn partition. Một [poison message](./appendix-a-glossary.md#poison-message) là message luôn gây lỗi vĩnh viễn.

Retry có hai kiểu. **Blocking retry** thử lại ngay trên partition, giữ thứ tự nhưng chặn mọi message phía sau cùng partition trong thời gian backoff. **Non-blocking retry** chuyển message sang topic retry và đi tiếp; Spring Kafka `@RetryableTopic` mặc định dùng hậu tố `-retry` và `-dlt`, 3 lần thử (tính cả lần đầu) với backoff cố định 1000 ms [Spring Kafka retry topics] — nhanh, nhưng mất thứ tự như đã nói.

Sau khi hết lượt retry, message vào [dead letter queue](./appendix-a-glossary.md#dead-letter-queue) (DLT trong Spring Kafka). DLQ chỉ có giá trị nếu có quy trình xử lý nó: ai được báo, ai sửa, và sửa xong thì **replay** thế nào. Replay một message từ DLQ khi các message sau của cùng key đã được xử lý là một dạng sai thứ tự; consumer phải chịu được điều đó bằng kiểm tra version.

### 8.2.6 Competing consumers, share groups và lag

Trong consumer group cổ điển của Kafka, mỗi partition được giao cho đúng một consumer, nên mức song song tối đa bằng số partition. Kafka 4.0 đưa giao thức rebalance thế hệ mới (KIP-848) lên GA, nhưng client phải opt-in bằng `group.protocol=consumer`; mặc định vẫn là `classic` [Kafka 4.0 release; Kafka consumer configs]. Với consumer domain event, điểm cần nhớ không đổi dù dùng giao thức nào: rebalance vẫn có thể giao partition cho consumer khác trước khi offset được commit, nên idempotency vẫn bắt buộc.

Share groups (KIP-932, "queues for Kafka") cho phép nhiều consumer cùng xử lý một partition với ack theo từng record. Tính năng này early access ở 4.0, preview ở 4.1 và được tuyên bố production-ready ở 4.2 [Kafka 4.2 release]. Đánh đổi là thứ tự: record trong một batch được giao theo thứ tự offset tăng dần, nhưng giữa các batch không có đảm bảo [KIP-932]. Share groups vì thế hợp cho việc kiểu job queue (gửi email, resize ảnh), không hợp cho domain event cần thứ tự theo aggregate.

[Consumer lag](./appendix-a-glossary.md#consumer-lag) là tín hiệu tự nhiên để scale. KEDA có scaler `kafka` với `lagThreshold` mặc định 10, và mặc định không tạo nhiều replica hơn số partition vì consumer thừa sẽ ngồi không [KEDA Kafka scaler]. Đây là điểm giao duy nhất của bộ tài liệu với hạ tầng Kubernetes: scale theo lag chỉ hiệu quả tới giới hạn số partition, nên số partition là quyết định dung lượng phải làm từ trước.

## 8.3 Ví dụ thực tế

Bối cảnh: Kitchen context của *Ăn Liền* nghe `ordering.order.v1`, tạo và huỷ `KitchenTicket`. Topic có 24 partition, key là `orderId`. Giờ cao điểm khoảng 600 event/giây. Yêu cầu: không tạo phiếu nấu cho đơn đã huỷ; không tạo hai phiếu cho một đơn.

Bảng inbox và bảng phiếu nấu cùng database với Kitchen:

```sql
CREATE TABLE processed_events (
    event_id     uuid PRIMARY KEY,
    processed_at timestamptz NOT NULL DEFAULT now()
);
-- Dọn định kỳ: chỉ cần giữ lâu hơn cửa sổ trùng lặp tối đa (retention topic + thời gian replay).

CREATE TABLE kitchen_tickets (
    order_id          uuid PRIMARY KEY,
    status            varchar(16) NOT NULL,
    last_order_version bigint NOT NULL          -- version cuối của Order đã áp dụng
);
```

Consumer kết hợp inbox (chống trùng) với version check (chống sai thứ tự và replay từ DLQ):

```java
@Component
class OrderEventsConsumer {

    @KafkaListener(topics = "ordering.order.v1", groupId = "kitchen")
    @Transactional                                         // inbox + side effect cùng transaction
    public void on(ConsumerRecord<String, OrderEventEnvelope> rec) {
        var env = rec.value();
        // env.orderId()/env.orderVersion() = aggregateId/aggregateVersion của chương 5
        if (!inbox.markProcessed(env.eventId())) {          // INSERT ... ON CONFLICT DO NOTHING
            return;                                         // bản trùng: bỏ qua
        }
        var ticket = tickets.findByOrderId(env.orderId());
        if (ticket.isPresent() && env.orderVersion() <= ticket.get().lastOrderVersion()) {
            return;                                         // event cũ hơn trạng thái đã có: bỏ qua
        }
        switch (env.payload()) {
            case OrderPlacedV1 p -> tickets.createIfAbsent(env.orderId(), p, env.orderVersion());
            case OrderCancelledByCustomerV1 c ->
                // Nếu OrderPlaced chưa tới (sai thứ tự), vẫn ghi phiếu ở trạng thái CANCELLED
                // như tombstone: OrderPlaced tới sau sẽ thấy version thấp hơn và bị bỏ qua.
                tickets.upsertCancelled(env.orderId(), env.orderVersion());
            default -> { /* event không liên quan tới Kitchen: bỏ qua có chủ đích */ }
        }
    }
}
```

Cấu hình lỗi: blocking retry cho lỗi tạm thời, rồi đưa thẳng vào DLT; lỗi deserialize và lỗi dữ liệu không retry:

```java
@Bean
DefaultErrorHandler kitchenErrorHandler(KafkaTemplate<Object, Object> template) {
    // Mặc định gửi sang <topic>-dlt, CÙNG partition với record gốc: DLT phải có >= 24 partition.
    var recoverer = new DeadLetterPublishingRecoverer(template);
    var backoff = new ExponentialBackOffWithMaxRetries(4);         // ~4 lần, tổng vài giây
    backoff.setInitialInterval(200);
    backoff.setMultiplier(2.0);
    var handler = new DefaultErrorHandler(recoverer, backoff);
    // Lỗi vĩnh viễn: retry vô ích, chỉ chặn partition -> sang DLT ngay.
    // DeserializationException đã có sẵn trong danh sách không retry mặc định; nó chỉ tới được
    // handler này nếu value deserializer được bọc bằng ErrorHandlingDeserializer.
    handler.addNotRetryableExceptions(InvalidEventPayload.class);
    return handler;
}
```

Lý do chọn blocking retry thay vì `@RetryableTopic`: Kitchen cần thứ tự theo đơn, và lỗi tạm thời ở đây chủ yếu là database của chính Kitchen chậm trong vài giây — chặn partition vài giây là chấp nhận được, còn đảo thứ tự thì không. Theo mặc định, backoff của `DefaultErrorHandler` được thực hiện bằng cách tạm dừng thread của consumer [Spring Kafka error handling]. Từ đó suy ra: nếu thời gian thread bị dừng cộng thời gian xử lý vượt `max.poll.interval.ms`, broker coi consumer đã chết và rebalance giữa lúc retry. Với backoff dài, Spring Kafka có `ContainerPausingBackOffHandler` (từ 2.9) để pause partition thay vì dừng thread [Spring Kafka error handling]. Lưu ý thêm: mặc định không cấu hình gì, `DefaultErrorHandler` thử 10 lần không chờ rồi chỉ *log* record lỗi — tức là bỏ qua — nên luôn cấu hình recoverer gửi sang DLT.

## 8.4 Trade-off & so sánh

Trục đánh đổi: **thứ tự** với **song song và độ trễ khi có lỗi**, và **chi phí lưu trữ dedup** với **độ chính xác**.

| Kỹ thuật idempotency | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Tự nhiên (UPSERT, SET) | Thao tác vốn idempotent | Cập nhật trạng thái tuyệt đối | Sai thứ tự; thao tác cộng dồn | Không |
| Inbox / dedup table | Unique `eventId` cùng transaction | Side effect trong cùng DB | Side effect ra ngoài; bảng lớn cần dọn | Một bảng, một index |
| Version check | So `aggregateVersion` | Có version đơn điệu; cần chịu sai thứ tự và replay | Event không mang version; consumer tổng hợp nhiều aggregate | Một cột mỗi bản ghi |
| Idempotency key với bên thứ ba | Key suy từ `eventId` | API bên ngoài hỗ trợ key | Bên ngoài không hỗ trợ: phải tự dựng trạng thái "đang gọi" | Phụ thuộc bên thứ ba |

| Chiến lược retry | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Blocking retry + DLT | Thử lại tại chỗ, hết lượt thì DLT | Cần thứ tự theo key; lỗi tạm thời ngắn | Lỗi tạm thời dài: cả partition đứng; vượt `max.poll.interval.ms` | Thấp |
| Non-blocking (`@RetryableTopic`) | Topic retry theo delay | Không cần thứ tự; lỗi bên ngoài kéo dài phút | Cần thứ tự theo key | Trung bình: nhiều topic |
| Park theo key | Khi một key lỗi, đưa *mọi* message sau của key đó vào chỗ chờ | Cần thứ tự nhưng không muốn chặn cả partition | Phức tạp tự cài; cần lưu trạng thái "key đang park" | Cao |

| Mô hình tiêu thụ | Khi nào thắng | Khi nào thua |
|---|---|---|
| Consumer group cổ điển | Domain event cần thứ tự theo aggregate | Song song bị giới hạn bởi số partition |
| Share group (KIP-932) | Việc độc lập kiểu job queue, cần scale vượt số partition | Bất kỳ luồng nào cần thứ tự theo key |

Vì sao cần cả inbox lẫn version check: version check chỉ chặn event có cập nhật bản ghi trạng thái mang version; event có side effect không gắn version (ghi audit, gửi thông báo, cập nhật thống kê) chỉ inbox mới chặn được bản trùng.

**Khuyến nghị**: mặc định inbox + version check, blocking retry ngắn rồi DLT, consumer group cổ điển, key = aggregate id. Chỉ dùng `@RetryableTopic` cho consumer không cần thứ tự (Notification). Điều sẽ làm tôi đổi ý: nếu lỗi tạm thời của một phụ thuộc thường kéo dài hàng phút và việc chặn partition gây hại lớn hơn việc mất thứ tự, park theo key đáng công cài đặt.

## 8.5 Best practices

- **Ghi inbox và side effect trong cùng transaction** → vì chỉ khi đó "đã xử lý" và "đã làm" không lệch nhau → không áp dụng khi side effect ra ngoài, lúc đó dùng idempotency key.
- **Kiểm tra version, không tin thứ tự đến** → vì replay từ DLQ, tăng partition và retry đều có thể đảo thứ tự kể cả khi key đúng → không áp dụng cho consumer chỉ làm thao tác giao hoán.
- **Phân loại lỗi vĩnh viễn và không retry chúng** → vì retry poison message chỉ chặn partition → không áp dụng khi bạn không chắc lỗi là vĩnh viễn; khi đó retry ít lần rồi DLT.
- **Giữ thời gian blocking retry (cộng thời gian xử lý) dưới `max.poll.interval.ms`** → vì backoff mặc định dừng thread consumer, vượt quá sẽ gây rebalance và consumer khác xử lý lại từ offset cũ → không áp dụng khi dùng `ContainerPausingBackOffHandler`, vì partition được pause còn thread vẫn poll.
- **Chọn số partition theo mức song song tối đa dự kiến, từ đầu** → vì tăng partition sau làm xáo ánh xạ key và phá thứ tự tạm thời → không áp dụng cho topic không cần thứ tự theo key.
- **Có runbook cho DLQ: ai được báo, sửa thế nào, replay ra sao** → vì DLQ không ai xem là nơi dữ liệu biến mất có tổ chức → luôn áp dụng.

## 8.6 Lỗi thường gặp trong production

**Một partition đứng, các partition khác bình thường.** Triệu chứng: lag của đúng một partition tăng tuyến tính. Nguyên nhân gốc: poison message bị retry vô hạn. Phát hiện: lag theo partition (không chỉ tổng); log lặp cùng offset. Khắc phục: phân loại exception không retry; giới hạn số lần retry rồi DLT.

**Rebalance liên tục giờ cao điểm.** Triệu chứng: log rebalance dày đặc, throughput sụt, xử lý trùng tăng. Nguyên nhân gốc: thời gian xử lý một batch (gồm blocking retry) vượt `max.poll.interval.ms`. Phát hiện: metric thời gian xử lý mỗi poll so với ngưỡng; tần suất rebalance. Khắc phục: giảm `max.poll.records`, rút ngắn backoff, tách việc chậm ra khỏi luồng xử lý.

**Phiếu nấu cho đơn đã huỷ.** Triệu chứng: bếp nấu món cho đơn khách đã huỷ. Nguyên nhân gốc: event huỷ đến trước event đặt (retry topic, DLQ replay, hoặc hai topic khác nhau), consumer không chịu được sai thứ tự. Phát hiện: đối soát phiếu nấu với trạng thái đơn. Khắc phục: version check và tombstone như ví dụ 8.3.

**Hoàn tiền hai lần.** Triệu chứng: khách nhận hai khoản hoàn. Nguyên nhân gốc: consumer gọi API thanh toán, chết trước khi commit offset, lần sau gọi lại; inbox không bảo vệ được vì side effect ở ngoài. Phát hiện: đối soát giao dịch với nhà cung cấp. Khắc phục: idempotency key suy từ `eventId`.

**Scale thêm pod nhưng throughput không tăng.** Triệu chứng: KEDA tăng replica, lag không giảm. Nguyên nhân gốc: số replica vượt số partition, consumer thừa không được giao partition. Phát hiện: số consumer có partition được giao so với tổng số replica. Khắc phục: tăng partition có kế hoạch (chấp nhận ảnh hưởng thứ tự) hoặc tối ưu xử lý trên mỗi consumer.

## 8.7 Câu hỏi Senior/Architect

1. Liệt kê các lý do consumer nhận trùng dù producer dùng idempotent producer. — *Ý chính: relay outbox gửi lại; chết trước commit offset; rebalance; replay chủ động.*
2. Inbox table bảo vệ được gì và không bảo vệ được gì? — *Ý chính: cùng DB, cùng transaction; không bảo vệ side effect ra ngoài; cần dọn.*
3. Vì sao `@RetryableTopic` không hợp cho Kitchen nhưng hợp cho Notification? — *Ý chính: mất thứ tự theo key; Notification giao hoán/độc lập.*
4. Tăng số partition của một topic đang chạy ảnh hưởng gì tới thứ tự? — *Ý chính: hash mod N thay đổi; event cùng key ở hai partition trong giai đoạn chuyển; cần consumer chịu sai thứ tự.*
5. Share groups có thay được consumer group cho domain event không? — *Ý chính: không có thứ tự giữa batch; hợp cho job queue.*
6. Thiết kế xử lý cho trường hợp nhận `OrderCancelled` trước `OrderPlaced`. — *Ý chính: tombstone; version check; hoặc buffer event đến sớm.*
7. Bạn đặt tổng thời gian blocking retry dựa vào đâu? — *Ý chính: `max.poll.interval.ms`; SLA độ trễ; bản chất lỗi tạm thời.*

## Nguồn tham khảo

- [KIP-794] KIP-794: Strictly Uniform Sticky Partitioner. https://cwiki.apache.org/confluence/display/KAFKA/KIP-794%3A+Strictly+Uniform+Sticky+Partitioner — truy cập 2026-10-08.
- [Spring Kafka retry topics] Spring for Apache Kafka Reference, "Non-Blocking Retries". https://docs.spring.io/spring-kafka/reference/retrytopic.html — truy cập 2026-10-08.
- [Kafka 4.0 release] Apache Kafka 4.0.0 release announcement, 18/03/2025. https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/ — truy cập 2026-10-08.
- [Kafka consumer configs] Apache Kafka 4.2, Consumer Configs. https://kafka.apache.org/42/configuration/consumer-configs/ — truy cập 2026-10-08.
- [Kafka 4.2 release] Apache Kafka 4.2.0 release announcement, 17/02/2026. https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/ — truy cập 2026-10-08.
- [KIP-932] KIP-932: Queues for Kafka. https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka — truy cập 2026-10-08.
- [Spring Kafka error handling] Spring for Apache Kafka Reference, "Handling Exceptions" (DefaultErrorHandler, DeadLetterPublishingRecoverer, back off handlers). https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html — truy cập 2026-10-09.
- [KEDA Kafka scaler] KEDA, "Apache Kafka scaler". https://keda.sh/docs/latest/scalers/apache-kafka/ — truy cập 2026-10-08.
- [RabbitMQ consumers] RabbitMQ, "Consumers" (Single Active Consumer). https://www.rabbitmq.com/docs/consumers — truy cập 2026-10-08.
- [RabbitMQ consistent hash] RabbitMQ Consistent Hash Exchange plugin README. https://github.com/rabbitmq/rabbitmq-server/blob/main/deps/rabbitmq_consistent_hash_exchange/README.md — truy cập 2026-10-08.
