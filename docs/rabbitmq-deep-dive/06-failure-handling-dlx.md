---
title: Khi message không xử lý được — reject, TTL, length limit, dead-lettering, retry
chapter: 6
status: final
updated: 2026-10-09
---

# 6. Khi message không xử lý được — reject, TTL, length limit, dead-lettering, retry

> **Tóm tắt** — Message có thể bị loại khỏi queue vì bốn lý do: bị từ chối, hết hạn, tràn queue, hoặc vượt delivery limit. Chương này giải thích chúng đi đâu và cách dựng retry trên nền đó. Luận điểm: RabbitMQ không có retry miễn phí. Requeue ngay là vòng lặp nóng; retry có backoff phải dựng thành [topology](./appendix-a-glossary.md#topology) riêng (TTL + [DLX](./appendix-a-glossary.md#dead-letter-exchange), hoặc delayed retry của quorum queue ở 4.3). Vì vậy topology retry là quyết định thiết kế, không phải một dòng cấu hình. Đọc xong, bạn dựng được chuỗi retry có backoff, có điểm dừng, và không chặn message khác.
>
> **Tiền đề** — [Chương 3](./03-queue-types.md), [Chương 4](./04-delivery-guarantees.md), [Chương 5](./05-consumer-flow.md)
>
> **Câu hỏi chương này trả lời**
> - Bốn lý do dead-letter là gì, và header `x-death` ghi lại gì?
> - Vì sao TTL theo từng message có thể "không hoạt động" trên classic queue?
> - Các topology retry khác nhau ở đâu, và chọn cái nào?
> - Plugin delayed message exchange còn dùng được không?

## 6.1 Khái niệm & bài toán gốc

Consumer xử lý thất bại có ba lựa chọn tự nhiên, và cả ba đều tệ nếu dùng một mình. **Requeue** (`nack` với `requeue=true`): message quay về gần đầu queue và được giao lại gần như ngay, lỗi tạm thời chưa kịp hết, nên thành vòng lặp nóng ăn CPU (chương 4, mục 4.2.3). **Bỏ** (`nack` với `requeue=false` khi không có DLX): mất message. **Giữ lại không ack**: chiếm một chỗ prefetch; trên quorum queue, consumer timeout (mặc định 30 phút) đóng channel và trả nó về queue, còn trên classic queue ở 4.3 thì nó nằm đó tới khi channel đóng (chương 5).

Cái cần là một chỗ để message lỗi *đi tới*, có thể quay lại sau một khoảng thời gian, và có điểm dừng sau N lần. RabbitMQ cung cấp nguyên liệu (DLX, [TTL](./appendix-a-glossary.md#ttl), [length limit](./appendix-a-glossary.md#length-limit), [delivery limit](./appendix-a-glossary.md#delivery-limit)) nhưng không có "retry policy" đóng gói sẵn trong bản open source. Bạn tự lắp.

## 6.2 Cơ chế hoạt động

### 6.2.1 Dead-lettering

Một queue có thể khai báo **dead letter exchange**. Khi message bị loại khỏi queue vì một trong bốn lý do dưới đây, broker publish lại message tới DLX với routing key gốc (hoặc `dead-letter-routing-key` nếu có cấu hình):

| Lý do (`reason`) | Khi nào |
|---|---|
| `rejected` | Consumer `basic.reject`/`basic.nack` với `requeue=false` |
| `expired` | Message hết TTL |
| `maxlen` | Queue vượt length limit với overflow `drop-head` hoặc `reject-publish-dlx` |
| `delivery_limit` | Quorum queue: số lần giao thất bại vượt delivery limit |

Cấu hình bằng policy (`dead-letter-exchange`, `dead-letter-routing-key`) hoặc argument (`x-dead-letter-exchange`, `x-dead-letter-routing-key`). Docs khuyến nghị dùng policy, vì argument cố định suốt vòng đời queue.

Mỗi lần dead-letter, broker thêm hoặc cập nhật header `x-death` (với AMQP 1.0 là `x-opt-deaths`). Đó là một mảng, mỗi phần tử ứng với một cặp (queue, reason) gồm `queue`, `reason`, `count`, `exchange`, `routing-keys`, `time`, cùng `original-expiration` nếu có. Lần dead-letter đầu tiên còn thêm sáu header: `x-first-death-{queue,reason,exchange}` (không bao giờ đổi) và `x-last-death-{queue,reason,exchange}` (cập nhật mỗi lần). `count` trong `x-death` là bộ đếm lần thử tự nhiên cho topology retry dựa trên broker.

Về hành vi `x-death` khi *client* tự republish message sang exchange khác, mình chỉ tìm được nguồn thứ cấp (thảo luận GitHub) cho biết ở 4.x bộ đếm có thể bắt đầu lại. Docs chính thức không nói. Đừng xây logic retry dựa trên việc `x-death` được giữ nguyên qua bước republish ở client. Spring AMQP từ 3.2 có bộ đếm `retry_count` riêng (`MessageProperties.getRetryCount()`) cho mục đích này. Ví dụ ở 6.3 tự đặt header `attempt` để không phụ thuộc framework; tên không bắt đầu bằng `x-`, vì header `x-` do client đặt có thể bị broker 4.x bỏ qua.

**Độ an toàn của dead-lettering.** Với classic queue, dead-lettering diễn ra *không có* publisher confirm nội bộ: nếu đích chưa ghi xong mà node gặp sự cố, message có thể mất. Quorum queue hỗ trợ **at-least-once dead-lettering** khi đủ ba điều kiện: `dead-letter-strategy=at-least-once`, `overflow=reject-publish` và đã cấu hình DLX. Khi đó message được giữ ở queue nguồn cho tới khi queue đích xác nhận. Mặc định là `at-most-once`.

Nếu DLX dẫn message quay về chính queue ban đầu thành chu trình mà trong cả chu trình không có lần reject nào (ví dụ chỉ toàn hết hạn), broker bỏ message để tránh vòng lặp vô hạn.

### 6.2.2 TTL

Có hai cấp TTL cho message: theo queue (`x-message-ttl` hoặc policy `message-ttl`) và theo từng message (property `expiration`, chuỗi mili giây). Có cả hai thì giá trị nhỏ hơn thắng. TTL = 0 nghĩa là hết hạn ngay nếu không giao được tức thì. Riêng **queue TTL** (`x-expires`) xoá cả queue khi queue không được dùng trong khoảng thời gian đó.

Điểm quan trọng nhất: với classic queue, message chỉ bị xoá khi hết hạn **lúc nó ở đầu queue**. Một message TTL 1 giờ nằm trước một message TTL 1 giây sẽ chặn message kia, và message 1 giây chỉ hết hạn sau khi message 1 giờ rời đầu queue. Quorum queue cũng dead-letter message hết hạn ở đầu queue (ở 4.3, quét đầu của mọi mức priority). Hệ quả cho thiết kế retry: **mọi message trong một retry queue dựa trên TTL phải có cùng TTL**. Muốn nhiều mức backoff thì dùng nhiều queue, mỗi queue một TTL.

### 6.2.3 Length limit và overflow

`x-max-length` (số message) và `x-max-length-bytes` (tổng byte body) giới hạn số message *ready*; message unacked không bị tính. Khi tràn, `x-overflow` quyết định:

- `drop-head` (mặc định): bỏ hoặc dead-letter message cũ nhất ở đầu queue.
- `reject-publish`: từ chối message mới; publisher có confirm sẽ nhận `basic.nack`.
- `reject-publish-dlx`: từ chối message mới và dead-letter nó.

Ở chương này, length limit chỉ được bàn như một lý do dead-letter. Dùng `reject-publish` làm công cụ [backpressure](./appendix-a-glossary.md#backpressure) chủ động được trình bày ở [chương 7](./07-flow-control-resources.md).

### 6.2.4 Poison message và delivery limit

Chương 3 đã trình bày cơ chế: quorum queue đếm lần giao thất bại, mặc định giới hạn 20 từ 4.0, và ở 4.3 chỉ đếm lần giao *thất bại*. Trong topology retry, delivery limit là **lưới an toàn cuối cùng**: kể cả khi consumer có bug và luôn requeue, message vẫn không quay vòng vô hạn. Nó không thay được retry có backoff, vì các lần giao lại xảy ra liên tiếp, không có khoảng nghỉ.

RabbitMQ 4.3 thêm **delayed retry** cho quorum queue: argument `x-delayed-retry-type` với các giá trị `disabled` (mặc định) / `all` / `returned` / `failed`, cùng `x-delayed-retry-min` (bắt buộc, mili giây) và `x-delayed-retry-max` (tuỳ chọn). Message trả về được giao lại sau một khoảng trễ thay vì ngay lập tức. Độ trễ tăng **tuyến tính** theo số lần (min × số lần, chặn ở max), không phải lũy thừa. Nếu bạn cần backoff 10 giây → 1 phút → 10 phút như ví dụ dưới, delayed retry không thay được bậc thang.

### 6.2.5 Delayed message: tình trạng tính tới 2026-10

Plugin `rabbitmq_delayed_message_exchange` từng là cách phổ biến để "publish với độ trễ". Repository của nó **bị archive ngày 24/09/2026**, không còn được duy trì. Lý do: plugin phụ thuộc Mnesia, mà Mnesia đã bị loại bỏ hoàn toàn ở RabbitMQ 4.3. Bản phát hành cuối là v4.2.0 (11/2025), dựng cho dòng 4.2. Ngay cả khi còn được duy trì, plugin có giới hạn đáng kể: mỗi node chỉ giữ một bản message trễ (node mất = message mất), không hợp với số lượng lớn message trễ, và không hỗ trợ cờ `mandatory`.

Các lựa chọn thay thế:

- **TTL + DLX** (mọi phiên bản, open source): mỗi mức trễ một queue (mục 6.2.2).
- **Delayed retry của quorum queue** (4.3): cho message *trả về*, không phải publish có độ trễ.
- **Delayed queue của Tanzu RabbitMQ 4.2** (`rabbitmq_delayed_queue`, nhân bản dựa trên Ra): theo tài liệu của Broadcom, chỉ có trong bản thương mại, không có trong open source.
- README của plugin cũ nói quorum queue sẽ hỗ trợ delay native từ **4.4+**. Tính tới 2026-10-07 chưa có bản 4.4, nên coi đây là dự kiến.

## 6.3 Ví dụ thực tế

Bối cảnh: service gửi webhook tới hệ thống đối tác, khoảng 200 webhook/giây. Đối tác thỉnh thoảng trả 5xx hoặc timeout trong vài phút. Yêu cầu: thử lại với backoff 10 giây → 1 phút → 10 phút, sau đó đưa vào [parking-lot queue](./appendix-a-glossary.md#parking-lot-queue) để người vận hành xem. Webhook bị từ chối hợp lệ (4xx) thì không thử lại.

```mermaid
flowchart LR
  P[publisher] --> W[(webhook.work)]
  W -->|"consumer republish (rk theo attempt), rồi ack"| RX{{webhook.retry - direct}}
  RX -->|"rk=10s"| R1[(retry.10s TTL 10s)]
  RX -->|"rk=1m"| R2[(retry.1m TTL 60s)]
  RX -->|"rk=10m"| R3[(retry.10m TTL 600s)]
  R1 & R2 & R3 -->|expired → DLX| BACK{{webhook.work.x}}
  BACK --> W
  RX -->|"rk=parking (hết lượt / lỗi vĩnh viễn / delivery limit)"| PL[(webhook.parking-lot)]
```

```java
@Configuration
class WebhookTopology {

    @Bean
    Declarables webhookRetryTopology() {
        DirectExchange work = new DirectExchange("webhook.work.x");
        DirectExchange retry = new DirectExchange("webhook.retry");

        Queue workQ = QueueBuilder.durable("webhook.work").quorum()
            .deliveryLimit(10)                    // lưới an toàn nếu consumer requeue vì bug...
            .deadLetterExchange("webhook.retry")  // ...và message chạm limit đi vào parking lot
            .deadLetterRoutingKey("parking")      // thay vì bị bỏ
            .build();
        // Mỗi mức backoff một queue, mọi message trong queue có cùng TTL (mục 6.2.2).
        // Không có consumer: message nằm tới khi hết hạn rồi về lại webhook.work.x.
        Queue r10s = retryQueue("webhook.retry.10s", 10_000);
        Queue r1m  = retryQueue("webhook.retry.1m", 60_000);
        Queue r10m = retryQueue("webhook.retry.10m", 600_000);
        Queue parking = QueueBuilder.durable("webhook.parking-lot").quorum().build();

        return new Declarables(work, retry, workQ, r10s, r1m, r10m, parking,
            BindingBuilder.bind(workQ).to(work).with("webhook"),
            BindingBuilder.bind(r10s).to(retry).with("10s"),
            BindingBuilder.bind(r1m).to(retry).with("1m"),
            BindingBuilder.bind(r10m).to(retry).with("10m"),
            BindingBuilder.bind(parking).to(retry).with("parking"));
    }

    private static Queue retryQueue(String name, int ttlMs) {
        return QueueBuilder.durable(name).quorum()
            .ttl(ttlMs)
            .deadLetterExchange("webhook.work.x")
            .deadLetterRoutingKey("webhook")
            // Dead-letter của quorum queue mặc định at-most-once; bật at-least-once
            // để message không mất ở bước quay về queue chính (mục 6.2.1).
            .withArgument("x-dead-letter-strategy", "at-least-once")
            .overflow(QueueBuilder.Overflow.rejectPublish)
            .build();
    }
}
```

```java
@Component
class WebhookListener {
    private static final String[] LADDER = {"10s", "1m", "10m"};
    private final RabbitTemplate rabbit;
    private final PartnerClient partner;

    WebhookListener(RabbitTemplate rabbit, PartnerClient partner) {
        this.rabbit = rabbit;
        this.partner = partner;
    }

    @RabbitListener(queues = "webhook.work")
    void deliver(Message msg) {
        try {
            partner.post(msg.getBody());
        } catch (PartnerRejected e) {                  // 4xx: lỗi vĩnh viễn → không thử lại
            route(msg, "parking");
        } catch (PartnerUnavailable e) {               // 5xx/timeout: lỗi tạm thời
            int attempt = attemptOf(msg);
            route(msg, attempt < LADDER.length ? LADDER[attempt] : "parking");
        }
        // Trả về bình thường → container ack bản gốc. Bản mới đã nằm ở retry/parking.
    }

    private void route(Message msg, String rk) {
        MessageProperties p = msg.getMessageProperties();
        p.getHeaders().put("attempt", attemptOf(msg) + 1);
        CorrelationData cd = new CorrelationData();
        rabbit.send("webhook.retry", rk, msg, cd);
        try {
            // Chờ confirm TRƯỚC khi trả về: nếu không, container có thể ack bản gốc
            // trong khi bản mới chưa được broker nhận → mất message.
            if (!cd.getFuture().get(5, TimeUnit.SECONDS).ack()) {
                throw new IllegalStateException("retry publish nacked");   // container trả bản gốc về queue
            }
        } catch (InterruptedException | ExecutionException | TimeoutException e) {
            throw new IllegalStateException("retry publish unconfirmed", e);
        }
    }

    private static int attemptOf(Message msg) {
        Object a = msg.getMessageProperties().getHeaders().get("attempt");
        return a instanceof Integer i ? i : 0;
    }
}
```

Lý do thiết kế:

- **Client republish sang `webhook.retry` thay vì nack → DLX.** Như vậy consumer chọn được *mức* backoff (nack chỉ có một DLX cho mỗi queue) và tự giữ bộ đếm `attempt`, không phụ thuộc vào hành vi `x-death` khi republish (mục 6.2.1). Cái giá: republish rồi ack là hai bước. Code chờ confirm (cần `publisher-confirm-type: correlated`) trước khi trả về, nên crash ở giữa chỉ sinh duplicate chứ không mất message; hệ thống đối tác phải chịu được trùng (gửi kèm idempotency key).
- **Mỗi mức backoff một queue**, vì TTL chỉ có hiệu lực ở đầu queue.
- **Retry queue là quorum với at-least-once dead-lettering.** Message đang chờ retry vẫn là dữ liệu nghiệp vụ. Classic queue không có bản sao: node mất đĩa là mất message, còn node chỉ khởi động lại thì queue không dùng được trong lúc đó. Bước hết hạn → quay về queue chính cũng là một lần dead-letter, mặc định at-most-once, nên phải bật `at-least-once` (kèm `overflow=reject-publish`).
- **`deliveryLimit(10)` + DLX trên queue chính** là lưới an toàn: nếu `PartnerClient` ném một exception không được bắt và container trả message về, message không quay vòng mãi mà vào parking lot với reason `delivery_limit`. Điều kiện: từ 4.3, `basic.reject` tăng delivery count còn `basic.nack` thì không (chương 3), nên lưới này chỉ hoạt động nếu container trả lỗi bằng reject; hãy kiểm tra trên client của bạn. Lưới chắc chắn hơn là listener tự bắt mọi exception và route sang parking như code ở trên.
- **Ví dụ khai báo bằng argument cho gọn và tự chứa.** Production nên chuyển `dead-letter-exchange`/`message-ttl` sang policy (mục 6.5), vì argument không đổi được nếu không xoá queue và thắng policy khi cùng key.
- **Parking lot không có consumer tự động.** Một alert trên độ sâu queue này là tín hiệu cần người can thiệp.

Spring AMQP cũng có retry ngay trong consumer: interceptor thử lại trong bộ nhớ, rồi một recoverer như `RepublishMessageRecoverer` đẩy message sang exchange lỗi. Từ Spring AMQP 4.0, cơ chế này không còn dựa trên Spring Retry mà dùng core retry của Spring Framework 7 (`RetryPolicy`). `RetryInterceptorBuilder` và `RepublishMessageRecoverer` vẫn giữ tên, nhưng code mẫu từ các blog cũ dùng `RetryTemplate` của Spring Retry sẽ không biên dịch được. Số lần retry mặc định cũng *không* tính lần đầu.

## 6.4 Trade-off & so sánh

| Phương án retry | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Requeue ngay | `nack` requeue=true | Lỗi race ngắn hạn cực hiếm | Lỗi kéo dài: vòng lặp nóng, ăn delivery limit | Thấp, nhưng nguy hiểm |
| Retry trong consumer (Spring interceptor) | Thử lại trong bộ nhớ, sleep giữa các lần | Lỗi rất ngắn (vài trăm ms), ít lần | Giữ chỗ prefetch và thread khi chờ; pod chết thì mất tiến độ retry | Thấp |
| Một retry queue (TTL + DLX) | Một mức trễ cố định | Backoff đơn giản, một mức | Không có backoff tăng dần | Thấp |
| Bậc thang retry queue | Mỗi mức một queue TTL | Backoff tăng dần, bền qua restart, không chiếm consumer | Nhiều queue; phải quản lý bộ đếm; thêm duplicate khi republish | Trung bình |
| Delayed retry quorum queue (4.3) | Broker trả message về với độ trễ | Đã ở 4.3, muốn ít topology | Tính năng mới; tham số thay đổi theo phiên bản | Thấp |
| Delayed message exchange plugin | Lưu message trễ trong Mnesia mỗi node | — (đã archive; không chạy trên 4.3) | Node mất = message mất; không hợp số lượng lớn | Không khuyến nghị |
| Delayed queue Tanzu (4.2+) | Nhân bản dựa trên Ra | Có licence Tanzu | Không có trong open source | Chi phí licence |

**Khuyến nghị.** Mặc định là **bậc thang retry queue (TTL + DLX) trên quorum queue, cộng parking lot và delivery limit làm lưới an toàn**, vì nó chạy trên mọi phiên bản 4.x và bền qua restart. Dùng retry trong consumer chỉ cho lỗi dưới một giây. Nếu đã chạy 4.3 và chỉ cần "trễ trước khi giao lại" với độ trễ tăng tuyến tính, delayed retry của quorum queue đơn giản hơn bậc thang. Với tính năng delay native dự kiến ở 4.4, mình sẽ đánh giá lại khuyến nghị này khi nó phát hành.

## 6.5 Best practices

- **Phân loại lỗi tạm thời và lỗi vĩnh viễn ngay trong consumer.** Vì sao: thử lại lỗi vĩnh viễn (dữ liệu sai, 4xx) chỉ tốn tài nguyên và làm trễ parking lot. Khi không áp dụng: không phân biệt được (lỗi lạ) → coi là tạm thời nhưng có giới hạn số lần.
- **Mọi chuỗi retry phải có điểm dừng.** Vì sao: thiếu điểm dừng, poison message quay vòng vô hạn trong topology dù không có vòng lặp nóng. Khi không áp dụng: không có ngoại lệ; kể cả khi muốn retry "tới khi thành công", điểm dừng là parking lot kèm công cụ replay chứ không phải vòng lặp vô hạn.
- **Đặt DLX bằng policy.** Vì sao: đổi được lúc chạy, thêm được cho queue đã tồn tại. Lưu ý: mỗi queue chỉ nhận *một* policy (policy có priority cao nhất khớp tên); nếu queue đã khớp một policy khác thì phải gộp key DLX vào policy đó, nếu không DLX bị bỏ qua. Khi không áp dụng: topology quản lý hoàn toàn bằng code và không bao giờ đổi.
- **Bật at-least-once dead-lettering khi DLQ chứa dữ liệu không được mất.** Vì sao: mặc định at-most-once có thể mất message khi node sự cố trong lúc dead-letter. Khi không áp dụng: DLQ chỉ để debug; at-least-once đòi `overflow=reject-publish`, nghĩa là queue đầy sẽ từ chối publisher.
- **Không xây mới trên delayed message exchange plugin.** Vì sao: đã archive, không chạy trên 4.3. Khi không áp dụng: hệ thống cũ còn kẹt ở ≤ 4.2 — lên kế hoạch thay thế trước khi nâng cấp.

## 6.6 Lỗi thường gặp trong production

- **Triệu chứng**: message trong retry queue không quay lại sau thời gian mong đợi, có message chờ gấp nhiều lần TTL. **Nguyên nhân**: trộn message có TTL khác nhau trong cùng một queue (per-message `expiration`); message TTL dài ở đầu chặn message TTL ngắn. **Phát hiện**: tuổi message đầu queue; queue có message nhưng không có dead-letter. **Khắc phục**: mỗi TTL một queue.
- **Triệu chứng**: DLQ trống dù consumer báo lỗi liên tục; message biến mất. **Nguyên nhân**: `nack` requeue=false nhưng queue không có DLX → message bị bỏ. **Phát hiện**: đếm số lần reject/nack ở consumer so với độ sâu DLQ; các bộ đếm `rabbitmq_global_messages_dead_lettered_*_total` không tăng; policy không áp vào queue (pattern sai, hoặc bị policy priority cao hơn che). **Khắc phục**: kiểm tra `rabbitmqctl list_queues name policy`; thêm DLX bằng policy.
- **Triệu chứng**: sau khi nâng cấp lên 4.3, node không khởi động hoặc exchange delayed không còn hoạt động. **Nguyên nhân**: plugin delayed message exchange phụ thuộc Mnesia, đã bị loại bỏ. **Phát hiện**: log khởi động; danh sách plugin. **Khắc phục**: chuyển sang TTL + DLX hoặc delayed retry *trước* khi nâng cấp.
- **Triệu chứng**: retry lặp khoảng 20 lần (bằng delivery limit mặc định) rồi message biến mất (hoặc vào DLQ với reason `delivery_limit`). **Nguyên nhân**: consumer requeue thay vì đi qua topology retry; chạm delivery limit mặc định. **Phát hiện**: `x-first-death-reason = delivery_limit`. **Khắc phục**: dùng topology retry; đặt delivery limit có chủ đích.
- **Triệu chứng**: một lần sự cố đối tác làm parking lot nhận hàng trăm nghìn message. **Nguyên nhân**: bậc thang retry ngắn hơn thời gian sự cố. **Phát hiện**: độ sâu parking lot tăng vọt. **Khắc phục**: công cụ replay từ parking lot về queue chính (shovel hoặc script); cân nhắc circuit breaker để tạm dừng consumer khi đối tác sập thay vì đốt hết lượt retry.

## 6.7 Câu hỏi Senior/Architect

1. Vì sao không dùng một retry queue với per-message `expiration` khác nhau cho backoff tăng dần? *Ý chính*: TTL chỉ có hiệu lực ở đầu queue; message dài chặn message ngắn.
2. So sánh retry trong consumer với retry qua topology broker về độ bền và việc chiếm tài nguyên. *Ý chính*: bộ nhớ/thread và prefetch so với queue bền; pod chết.
3. Dead-lettering của classic queue có thể mất message ở đâu? Quorum queue giải ra sao, và cái giá là gì? *Ý chính*: không có confirm nội bộ; at-least-once cần `reject-publish`.
4. Delivery limit và topology retry: vai trò khác nhau thế nào? *Ý chính*: lưới an toàn với giao lại liên tiếp so với retry có khoảng nghỉ và có chủ đích.
5. Hệ thống của bạn đang dùng delayed message exchange plugin trên 4.2. Lộ trình nâng cấp lên 4.3? *Ý chính*: plugin không chạy trên 4.3; thay bằng TTL+DLX/delayed retry trước; xử lý message đang trễ.
6. Bạn đặt `default-requeue-rejected=false` toàn cục. Rủi ro gì nếu một queue quên cấu hình DLX? *Ý chính*: message lỗi bị bỏ âm thầm; operator policy *không* đặt được DLX, nên cần một policy thường có pattern rộng đặt DLX (gộp với các key khác vì mỗi queue chỉ nhận một policy) và kiểm tra tự động `list_queues name policy` trong CI.

## Nguồn tham khảo

- RabbitMQ docs — Dead Letter Exchanges: https://www.rabbitmq.com/docs/dlx
- RabbitMQ docs — Time-To-Live and Expiration: https://www.rabbitmq.com/docs/ttl
- RabbitMQ docs — Queue Length Limit: https://www.rabbitmq.com/docs/maxlength
- RabbitMQ docs — Quorum Queues: https://www.rabbitmq.com/docs/quorum-queues
- RabbitMQ blog — RabbitMQ 4.3 release (2026-04-23): https://www.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release
- rabbitmq-delayed-message-exchange (archived 2026-09-24): https://github.com/rabbitmq/rabbitmq-delayed-message-exchange
- Broadcom TechDocs — Tanzu RabbitMQ 4.2 Delayed queues: https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rabbitmq-oci/4-2/tanzu-rabbitmq-oci-image/site-delayed-queues.html
- Spring AMQP PR #3167 — Migrate to Spring Framework core retry: https://github.com/spring-projects/spring-amqp/pull/3167
- Spring AMQP reference — Resilience: https://docs.spring.io/spring-amqp/reference/amqp/resilience-recovering-from-errors-and-broker-failures.html
- rabbitmq-server discussion #12490 (x-death khi client republish — nguồn thứ cấp): https://github.com/rabbitmq/rabbitmq-server/discussions/12490
