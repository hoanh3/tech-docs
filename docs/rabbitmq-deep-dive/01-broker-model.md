---
title: RabbitMQ là loại broker gì — queue vs log, smart broker, và bản đồ đối thủ
chapter: 1
status: final
updated: 2026-10-09
---

# 1. RabbitMQ là loại broker gì — queue vs log, smart broker, và bản đồ đối thủ

> **Tóm tắt** — Chương này đặt RabbitMQ lên bản đồ messaging bằng hai trục: mô hình dữ liệu (queue hay log) và nơi định tuyến (broker hay consumer). Luận điểm: khác biệt cốt lõi giữa RabbitMQ và Kafka nằm ở mô hình dữ liệu, không nằm ở hiệu năng. Queue xoá message khi tiêu thụ, log giữ lại; phần lớn điểm mạnh và điểm yếu được bàn ở các chương sau đều suy ra từ đó. Đọc xong, bạn phân loại được các broker phổ biến theo hai trục và đoán trước chúng giỏi gì, vụng gì.
>
> **Tiền đề** — không có.
>
> **Câu hỏi chương này trả lời**
> - Mô hình queue và mô hình log khác nhau ở đâu về mặt dữ liệu, và vì sao khác biệt đó quan trọng hơn con số throughput?
> - Các thành phần của RabbitMQ (node, virtual host, connection, channel, exchange, queue) ghép với nhau thế nào?
> - Vì sao "một queue là một Erlang process" là giới hạn throughput bạn gặp đầu tiên khi một queue nóng lên?
> - Kafka, Pulsar, NATS JetStream, Redis Streams, SQS/SNS nằm ở đâu trên cùng bản đồ?

## 1.1 Khái niệm & bài toán gốc

Hai service nói chuyện trực tiếp qua HTTP thì bị ràng buộc theo ba cách. Về thời gian, bên nhận phải đang sống đúng lúc bên gửi gọi. Về tốc độ, bên nhận phải xử lý kịp tốc độ bên gửi. Về danh tính, bên gửi phải biết địa chỉ bên nhận. Một [broker](./appendix-a-glossary.md#broker) đứng giữa để cắt cả ba: bên gửi giao [message](./appendix-a-glossary.md#message) cho broker rồi đi tiếp, broker giữ message cho tới khi bên nhận sẵn sàng. Lợi ích dễ thấy nhất là [load leveling](./appendix-a-glossary.md#load-leveling): khi traffic tăng đột biến, queue phình ra thay vì service phía sau sập.

Mọi broker đều cắt được ba ràng buộc đó, nên đó không phải điểm phân biệt. Câu hỏi phân biệt là **broker giữ message dưới dạng gì sau khi nhận**. Có hai câu trả lời, ứng với hai [mô hình](./appendix-a-glossary.md#queue-model--log-model):

- **Mô hình queue.** Mỗi message là một đơn vị có trạng thái riêng: *ready* (chờ giao), *unacked* (đã giao, chưa được xác nhận) và cuối cùng bị xoá khi consumer ack. Tiêu thụ là lấy message *ra*.
- **Mô hình log.** Message được append vào một chuỗi có thứ tự và giữ lại theo [retention](./appendix-a-glossary.md#retention). Consumer không lấy gì ra; nó chỉ ghi nhớ [offset](./appendix-a-glossary.md#offset) — "tôi đã đọc tới đây".

RabbitMQ sinh ra với mô hình queue. Từ 3.9 có thêm stream, theo mô hình log, nhưng phần lõi và phần lớn use case của nó vẫn là queue. Kafka thì ngược lại: sinh ra là log; share group (cho nhiều consumer cùng đọc một partition và ack từng record, mang ngữ nghĩa giống queue) xuất hiện dạng early access ở Kafka 4.0 và chỉ production-ready từ Kafka 4.2 (xem [chương 10](./10-usecase-task-queue.md)).

Thiếu sự phân biệt này thì việc so sánh RabbitMQ với Kafka thành so sánh táo với cam. Câu "Kafka nhanh hơn RabbitMQ" thường bị đem ra so sánh mà không ai hỏi lại: nhanh hơn cho thao tác nào? Append tuần tự vào log rẻ hơn theo dõi trạng thái từng message, vì vậy log có lợi thế throughput *cho đúng việc nó làm*. Nhưng log không trả lời được câu "message số 1.204.331 đã được xử lý xong chưa, hay đang treo ở một worker đã chết?", còn queue trả lời được, vì nó lưu đúng thông tin đó.

## 1.2 Cơ chế hoạt động

### 1.2.1 Hai mô hình nhìn từ cấu trúc dữ liệu

Giả sử bạn phải tự thiết kế broker. Cách dễ thấy khác biệt nhất là theo một message đi qua từng mô hình và xem ở mỗi bước broker phải lưu gì.

**Mô hình queue.** Mỗi queue có hai cấu trúc:

- một danh sách FIFO chứa message *ready*, tức message chưa giao cho ai;
- một bảng chứa message *unacked*. Mỗi entry ghi message nào đang giao cho consumer nào, qua channel nào, kèm một *delivery tag*. Delivery tag là số thứ tự giao trên channel đó, và consumer dùng nó để ack.

Vòng đời một message gồm bốn bước:

1. **Publish.** Message được thêm vào cuối danh sách ready.
2. **Giao.** Khi có consumer còn chỗ (số message unacked của nó chưa chạm [prefetch](./appendix-a-glossary.md#prefetch)), broker lấy message đầu danh sách ready, chuyển nó sang bảng unacked rồi gửi cho consumer đó.
3. **Ack.** Consumer báo đã xử lý xong ([consumer acknowledgement](./appendix-a-glossary.md#consumer-acknowledgement)). Broker xoá entry trong bảng unacked và xoá luôn message. Sau bước này message không còn tồn tại trong broker.
4. **Thất bại.** Consumer có thể nack/reject kèm [requeue](./appendix-a-glossary.md#requeue), hoặc connection/channel của nó đóng trước khi ack. Khi đó broker đưa message từ bảng unacked về lại ready, đánh dấu [redelivered](./appendix-a-glossary.md#redelivery) để giao cho consumer khác ([chương 5](./05-consumer-flow.md)).

Từ cấu trúc này suy ra ba hệ quả:

- **Broker luôn biết một message đang ở đâu.** Nó đang ready, hoặc unacked ở một consumer cụ thể.
- **Các message độc lập với nhau.** Message 2 treo ở consumer A không cản message 3 được giao và ack ở consumer B. Vì vậy chia việc cho N consumer không cần chuẩn bị gì thêm.
- **Chi phí lưu trữ tỉ lệ với số message ready + unacked tại một thời điểm**, không tỉ lệ với số message đã đi qua. Queue rỗng không tốn chỗ cho message, chỉ tốn chi phí cố định của chính queue (một process, mục 1.2.3).

Cái giá phải trả: mỗi message phải được ghi, đổi trạng thái rồi xoá, tức nhiều thao tác hơn một lần append. Và message đã ack thì không còn gì để đọc lại.

**Mô hình log.** Broker chỉ giữ một cấu trúc: một chuỗi append-only. Mỗi message khi vào được gán một [offset](./appendix-a-glossary.md#offset) tăng dần (0, 1, 2, ...) và không bao giờ bị sửa. Trên đĩa, chuỗi này thường được cắt thành nhiều segment file nối tiếp nhau; Kafka làm như vậy. Bốn thao tác tương ứng:

1. **Publish** là append vào cuối segment hiện tại.
2. **Đọc** là consumer yêu cầu "đọc từ offset N" và broker trả về một khúc message liên tiếp bắt đầu từ N. Đọc không thay đổi dữ liệu, nên nhiều nhóm consumer đọc cùng một log không ảnh hưởng nhau.
3. **Ghi nhận tiến độ** là consumer commit một con số duy nhất cho mỗi partition: offset tiếp theo cần đọc. Kafka lưu các con số này trong topic nội bộ `__consumer_offsets`. Commit offset 5 nghĩa là "mọi message trước 5 đã xong".
4. **Xoá** không gắn với việc đọc. Khi vượt retention (theo thời gian hoặc dung lượng), broker xoá nguyên các segment cũ, bất kể đã có ai đọc hay chưa.

Từ cấu trúc này suy ra bốn hệ quả:

- **Broker không có trạng thái per-message**, nên không biết message nào đang được xử lý. Nó chỉ biết mỗi nhóm consumer đang đứng ở offset nào.
- **Tiến độ là một con số, nên không biểu diễn được "5 xong, 4 chưa".** Consumer phải xử lý xong (hoặc chủ động bỏ qua) message 4 thì mới đẩy offset qua 5 được. Đó chính là [head-of-line blocking](./appendix-a-glossary.md#head-of-line-blocking) ở bảng dưới.
- **Chia việc phải chia theo dữ liệu, không chia theo message.** Log được tách thành nhiều [partition](./appendix-a-glossary.md#partition-kafka), mỗi partition gán cho đúng một consumer trong [consumer group](./appendix-a-glossary.md#consumer-group-kafka). Vì vậy số consumer chạy song song trong một group không vượt quá số partition. Đây là thiết kế cổ điển của Kafka; [share group](./appendix-a-glossary.md#share-group-kafka) trong Kafka 4.x thêm trạng thái per-record để vượt qua giới hạn này ([chương 10](./10-usecase-task-queue.md)).
- **Chi phí lưu trữ tỉ lệ với retention**, không phụ thuộc consumer đã đọc hay chưa. Đổi lại, append và đọc tuần tự tận dụng tốt đĩa và page cache của hệ điều hành, còn đọc lại lịch sử chỉ là dịch offset về trước.

**Cùng một sự cố trên hai mô hình.** Consumer đang xử lý message 3 thì chết.

- *Queue*: consumer A giữ m3 ở trạng thái unacked; m4 đã được consumer B ack. Broker chỉ đưa m3 về ready. m4 không bị giao lại vì broker biết nó đã xong.
- *Log*: consumer đã commit offset 3 (tức 0–2 đã xong), đã xử lý 3 và 4 nhưng chưa kịp commit. Consumer thay thế đọc tiếp từ offset 3, nên xử lý lại cả 3 lẫn 4.

Cả hai đều là at-least-once ([chương 4](./04-delivery-guarantees.md)). Khác biệt nằm ở đơn vị khôi phục: queue khôi phục đúng từng message, còn log khôi phục theo vị trí.

```mermaid
flowchart TB
  subgraph Q["Mô hình queue (RabbitMQ classic/quorum)"]
    direction LR
    P1[publisher] --> X1[exchange] --> QQ1["queue: m5 m4 m3 (ready)"]
    QQ1 -->|"m2 (unacked)"| C1[consumer A]
    QQ1 -->|"m1 (unacked)"| C2[consumer B]
    C1 -.ack m2 → xoá.-> QQ1
  end
  subgraph L["Mô hình log (Kafka, RabbitMQ stream)"]
    direction LR
    P2[producer] --> LG["log: 0 1 2 3 4 5 ..."]
    LG -->|"offset = 3"| G1[group X]
    LG -->|"offset = 5"| G2[group Y]
  end
```

Từ hai cấu trúc này, hệ quả suy ra gần như máy móc:

| Tính chất | Mô hình queue | Mô hình log | Vì sao |
|---|---|---|---|
| Chia việc cho N consumer | Tự nhiên: message ready nào cũng giao được cho consumer rảnh | Bị giới hạn bởi số partition (trước share group) | Queue theo dõi từng message; log chỉ có offset tuần tự |
| Một message chậm/lỗi | Chỉ chiếm một suất của một consumer | Chặn cả partition phía sau nó | Offset là con trỏ đơn, không "nhảy" qua message chưa xong được |
| Đọc lại lịch sử | Không — message đã ack bị xoá | Có — dịch offset về trước | Log giữ dữ liệu theo retention |
| Thêm một nhóm consumer mới | Cần queue mới + binding; chỉ nhận message *từ giờ trở đi* | Đọc được từ đầu retention | Như trên |
| Chi phí lưu trữ tăng theo | Backlog | Retention | Như trên |

### 1.2.2 Nơi định tuyến: broker hay consumer

Trục thứ hai là **ai quyết định message đi tới đâu**. Trong RabbitMQ, publisher không gửi vào queue. Nó gửi vào một [exchange](./appendix-a-glossary.md#exchange) kèm routing key; exchange đối chiếu với các [binding](./appendix-a-glossary.md#binding) để quyết định message được chép vào những queue nào. Logic định tuyến nằm *trong broker*. Đó là lý do RabbitMQ thường được gọi bằng cách nói phổ biến "[smart broker, dumb consumer](./appendix-a-glossary.md#smart-broker--dumb-consumer)". Cụm từ này không rõ ai đặt ra và chỉ là cách nói tắt, không phải thuật ngữ chuẩn.

Trong Kafka, producer chọn topic và (qua key) partition; broker không lọc nội dung. Consumer muốn một tập con thì phải đọc hết rồi tự bỏ phần không cần, hoặc hệ thống phải tạo thêm topic. Định tuyến ở broker rẻ cho người dùng nhưng tốn CPU của broker trên mỗi message. Định tuyến ở client đẩy chi phí ra ngoài và giữ cho broker đơn giản: broker không phải khớp binding cho từng message, mỗi partition chỉ là một file append, nên thêm broker chủ yếu là chuyển bớt partition sang. [Chương 11](./11-usecase-routing-fanout.md) đi sâu vào trade-off này.

### 1.2.3 Kiến trúc RabbitMQ trong một trang

Các thành phần, từ ngoài vào trong:

- **[Node](./appendix-a-glossary.md#node)**: một tiến trình Erlang VM chạy RabbitMQ. Nhiều node tạo thành một [cluster](./appendix-a-glossary.md#cluster), chia sẻ metadata (user, exchange, binding, định nghĩa queue). Metadata nằm trong Khepri, một store dựa trên [Raft](./appendix-a-glossary.md#raft) (thuật toán đồng thuận: một thao tác được commit khi đa số node đã ghi; chương 3). Khepri là mặc định cho cluster mới từ 4.2 và là store duy nhất từ 4.3, thay cho Mnesia. Message không tự động có bản sao ở node khác; chỉ quorum queue và stream mới nhân bản ([chương 3](./03-queue-types.md)).
- **[Virtual host](./appendix-a-glossary.md#virtual-host)** (vhost): namespace logic. Mỗi vhost có exchange, queue, permission riêng nhưng vẫn dùng chung CPU, RAM và alarm của cluster.
- **[Connection](./appendix-a-glossary.md#connection)** và **[channel](./appendix-a-glossary.md#channel)**: một TCP connection sống lâu, multiplex nhiều channel logic. Mọi thao tác AMQP diễn ra trên channel ([chương 2](./02-amqp-routing-model.md)).
- **Exchange → binding → queue**: đường đi của message.

Phần quan trọng nhất cho người thiết kế là mô hình process. RabbitMQ viết bằng Erlang/OTP, nơi đơn vị đồng thời là các process nhẹ, giao tiếp bằng message passing. Tài liệu chính thức nói thẳng: mỗi queue do một Erlang process đảm nhận, và nếu queue được nhân bản thì mỗi replica là một process riêng trên một node khác. Mỗi quorum queue là một nhóm Raft riêng (một leader, các follower), cài đặt bằng thư viện Ra.

Máy ảo Erlang chạy mỗi core một scheduler, và tại mỗi thời điểm một process chỉ chạy trên một scheduler. Hệ quả suy ra: **một queue xử lý tuần tự trên một process, nên throughput của một queue bị chặn trên bởi những gì một process làm được**. Thêm CPU cho node không làm *một* queue nhanh hơn; nó chỉ cho phép *nhiều* queue chạy song song. Đây là lý do khi một queue nóng không theo kịp, lời giải thường là chia thành nhiều queue (sharding theo key, [chương 14](./14-usecase-ordering-streams.md)) chứ không phải nâng cấp máy. Cũng vì mỗi queue tuần tự, thứ tự FIFO khi *giao* message là tự nhiên. Thứ tự *xử lý* chỉ còn khi có một consumer và không requeue; với nhiều consumer thì không còn ([chương 5](./05-consumer-flow.md)).

Lưu ý giới hạn "một queue = một process" đến từ cách RabbitMQ cài đặt (actor Erlang), không đến từ mô hình queue: về nguyên tắc một broker queue khác có thể chia một queue ra nhiều luồng. Nó được đặt ở đây vì đó là giới hạn bạn gặp đầu tiên khi một queue nóng lên.

### 1.2.4 Lịch sử ngắn và tình trạng hiện tại

RabbitMQ xuất hiện năm 2007, do Rabbit Technologies (liên doanh giữa LShift và CohesiveFT) phát triển. Theo Wikipedia, dự án qua tay SpringSource/VMware (2010) và Pivotal (2013), về lại VMware (2019), và hiện do Broadcom phát triển. Lịch sử này chỉ có nguồn thứ cấp, nên đừng dùng làm luận cứ kỹ thuật. Licence hiện là MPL 2.0, chuyển từ MPL 1.1 vào năm 2020.

Giao thức gốc là AMQP 0-9-1. AMQP 1.0, chuẩn OASIS từ 31/10/2012 và ISO/IEC 19464:2014, là một giao thức *khác*: nó không định nghĩa exchange, queue hay binding. RabbitMQ 4.0 hỗ trợ AMQP 1.0 native và bỏ classic mirrored queue. Tính tới 2026-10-07, bản GA mới nhất là **RabbitMQ 4.3.6** (series 4.3 phát hành 23/04/2026). Từ 31/05/2024, bản community chỉ được vá trên series mới nhất. Mọi chi tiết phiên bản trong bộ tài liệu này đều "tính tới 2026-10".

## 1.3 Ví dụ thực tế

Bối cảnh: hệ thống thương mại điện tử khoảng 300 đơn/giây giờ cao điểm. Mỗi đơn sinh ra một sự kiện `order.created` cần tới ba nơi: service thanh toán (bắt buộc xử lý, mỗi đơn đúng một lần ở mức nghiệp vụ), service email (gửi xác nhận, chấp nhận trễ vài phút) và hệ thống analytics (cần *toàn bộ* lịch sử để tính lại báo cáo khi đổi công thức).

Áp hai trục vào từng consumer cho ra ba nhu cầu khác nhau (300 đơn/giây không phải là tải lớn với cả hai mô hình, nên throughput không phải yếu tố quyết định ở đây):

| Consumer | Cần trạng thái per-message? | Cần đọc lại lịch sử? | Mô hình hợp |
|---|---|---|---|
| Thanh toán | Có: phải biết đơn nào xử lý xong, đơn nào treo | Không | Queue |
| Email | Có: mỗi email một job, retry khi SMTP lỗi | Không | Queue |
| Analytics | Không: xử lý theo lô, theo offset | Có: tính lại khi đổi công thức | Log |

Topology RabbitMQ cho hai consumer đầu viết bằng Spring AMQP (Spring Boot 4.1 / Spring AMQP 4.1):

```java
@Configuration
class OrderTopology {

    // Producer chỉ biết exchange "orders" và routing key "order.created".
    // Nó không biết có bao nhiêu consumer, queue tên gì.
    @Bean
    TopicExchange orders() {
        return ExchangeBuilder.topicExchange("orders").durable(true).build();
    }

    // Mỗi consumer có queue riêng → mỗi bên nhận bản riêng, ack độc lập.
    @Bean
    Queue paymentQueue() {
        return QueueBuilder.durable("payment.order-created").quorum().build();
    }

    @Bean
    Queue emailQueue() {
        return QueueBuilder.durable("email.order-created").quorum().build();
    }

    @Bean
    Declarables bindings(TopicExchange orders, Queue paymentQueue, Queue emailQueue) {
        return new Declarables(
            BindingBuilder.bind(paymentQueue).to(orders).with("order.created"),
            BindingBuilder.bind(emailQueue).to(orders).with("order.*"));
    }
}
```

Có ba điểm thiết kế. Thứ nhất, mỗi consumer có queue riêng, nên email chậm không làm thanh toán chậm: hai queue là hai process độc lập (mục 1.2.3). Ngoại lệ: nếu backlog email lớn tới mức kích hoạt disk hoặc memory alarm thì alarm chặn publish toàn cluster, kể cả thanh toán ([chương 7](./07-flow-control-resources.md)). Thứ hai, queue email bind bằng `order.*` nên nhận thêm `order.cancelled` mà producer không phải sửa gì. Thứ ba, analytics *không* nên là một queue thứ ba. Một queue không cho đọc lại, nên "tính lại báo cáo từ đầu" là không làm được. Lưu ý: queue cho biết message nào đã xong nhưng vẫn có thể giao lại một message (at-least-once); "đúng một lần" ở thanh toán vẫn cần consumer idempotent ([chương 4](./04-delivery-guarantees.md)). Analytics cần log: một RabbitMQ stream bind vào cùng exchange ([chương 14](./14-usecase-ordering-streams.md)) hoặc Kafka nếu tổ chức đã có sẵn ([chương 15](./15-decision-matrix.md)).

Đây là toàn bộ luận điểm của chương trong một ví dụ: chọn queue hay log được quyết định bởi *nhu cầu của từng consumer*, chưa cần nhìn tới con số throughput nào.

## 1.4 Trade-off & so sánh

Bảng dưới đặt các đối thủ trong bộ tài liệu này lên cùng hai trục, thêm trục push/pull. Mỗi công nghệ chỉ được tóm 2–4 câu; chi tiết theo từng use case nằm ở chương 10–14.

| Công nghệ | Mô hình dữ liệu | Định tuyến | Giao message | Khi nào thắng | Khi nào thua |
|---|---|---|---|---|---|
| RabbitMQ (classic/quorum) | Queue, trạng thái per-message | Ở broker (exchange/binding) | Push, giới hạn bởi prefetch | Chia việc linh hoạt, routing phức tạp, retry/DLX | Replay, retention dài, throughput một queue |
| RabbitMQ stream | Log | Exchange/binding định tuyến vào stream như với queue; consumer tự chọn offset | Push theo credit | Replay, fan-out lớn khi đã có RabbitMQ | Không compaction, không tiered storage |
| Kafka | Log chia partition | Ở producer (key → partition); không lọc ở broker | Pull | Throughput cao, retention dài, hệ sinh thái stream | Routing linh hoạt; chia việc theo message (trước share group) |
| Pulsar | Log, storage tách khỏi broker (BookKeeper) | Topic; 4 subscription type (exclusive, shared, failover, key_shared) | Push theo permit | Kết hợp queue + log, multi-tenancy | Vận hành nhiều thành phần |
| NATS JetStream | Stream lưu trữ trên core pub/sub theo subject | Subject + wildcard ở server | Push hoặc pull | Nhẹ, routing theo subject, edge | Hệ sinh thái tích hợp nhỏ hơn |
| Redis Streams | Log trong bộ nhớ, consumer group + PEL | Không có | Pull (`XREADGROUP`) | Đã có Redis, độ trễ thấp | Độ bền phụ thuộc cấu hình persistence; kể cả khi bật AOF với `appendfsync everysec` vẫn có thể mất ~1 s dữ liệu |
| SQS / SNS | Queue (SQS), fan-out (SNS) | Filter policy của SNS | Pull, [visibility timeout](./appendix-a-glossary.md#visibility-timeout) | Không phải vận hành | Gắn với AWS; giới hạn kích thước, FIFO throughput |

Thuật ngữ trong bảng: prefetch = số message chưa ack tối đa mỗi consumer (chương 5); credit/permit = hạn mức gửi do phía nhận cấp; PEL = danh sách message đã giao chưa ack của Redis; DLX = dead letter exchange (chương 6); compaction, tiered storage: chương 14; AOF = nhật ký ghi của Redis.

Ngoài bảng: ActiveMQ Artemis cùng họ "smart broker" (broker đa giao thức hướng JMS), nhưng không nằm trong tập so sánh của bộ này.

**Khuyến nghị.** Khi đứng trước một bài toán messaging, đừng hỏi "dùng RabbitMQ hay Kafka" trước. Hãy hỏi cho *từng consumer*: nó cần biết từng message đã xong chưa (→ queue) hay cần đọc lại lịch sử (→ log)? Nếu cả hệ thống chỉ có một loại nhu cầu, chọn công nghệ hợp với loại đó. Nếu có cả hai, tách vai trò, như [chương 15](./15-decision-matrix.md) lập luận. Điều làm mình đổi khuyến nghị này là ràng buộc vận hành: một đội nhỏ chỉ vận hành được một broker thì chọn broker phủ nhiều nhu cầu nhất, chấp nhận một số use case chạy kém tối ưu.

## 1.5 Best practices

- **Phân loại nhu cầu của từng consumer trước khi chọn công nghệ.** Vì sao: queue và log khác nhau về dữ liệu nên không bên nào giả lập hoàn hảo bên kia; chọn sai mô hình nghĩa là tự viết bù phần thiếu (tự lưu trạng thái per-message trên Kafka, hoặc tự lưu lịch sử bên cạnh RabbitMQ). Khi không áp dụng: prototype một service, khi chi phí đổi công nghệ sau này nhỏ hơn chi phí phân tích bây giờ.
- **Coi một queue là một đơn vị tuần tự khi ước lượng capacity.** Vì sao: mỗi queue là một Erlang process, nên throughput một queue không tăng theo số core. Khi không áp dụng: workload nhỏ, một queue dư sức; đừng chia queue sớm vì chia làm mất thứ tự toàn cục.
- **Đặt mỗi nhóm consumer độc lập lên queue riêng.** Vì sao: ack, backlog và tốc độ của mỗi queue độc lập, nên nhóm chậm không kéo nhóm nhanh. Khi không áp dụng: các consumer là bản sao của cùng một service (competing consumers), lúc đó chúng phải *chung* một queue.
- **Dùng vhost để tách môi trường hoặc tenant, không phải để tách tải.** Vì sao: vhost là namespace logic, mọi vhost dùng chung tài nguyên và alarm của cluster ([chương 7](./07-flow-control-resources.md)). Khi không áp dụng: cần cách ly tài nguyên thật thì tách cluster.

## 1.6 Lỗi thường gặp trong production

- **Triệu chứng**: một queue có backlog tăng đều trong khi CPU node chỉ ở mức thấp. **Nguyên nhân**: queue là một process tuần tự; process đó bão hoà một core trong khi các core khác rảnh. **Phát hiện**: trước hết loại trừ consumer chậm: nếu `rabbitmq_queue_messages_unacked` luôn chạm prefetch × số consumer thì nút thắt ở consumer. Chỉ khi consumer còn rảnh mà `rabbitmq_queue_messages_ready` vẫn tăng và một core bão hoà thì mới là process queue. **Khắc phục**: chia queue theo key ([chương 14](./14-usecase-ordering-streams.md)) hoặc giảm công việc mỗi message của process queue (message nhỏ hơn).
- **Triệu chứng**: đội analytics yêu cầu "chạy lại dữ liệu tháng trước" và phát hiện là không làm được. **Nguyên nhân**: dữ liệu đi qua queue, nên message đã ack đã bị xoá. **Phát hiện**: thường chỉ phát hiện khi đã quá muộn; hãy rà soát lúc thiết kế bằng bảng ở mục 1.3. **Khắc phục**: thêm một stream bind vào cùng exchange để giữ lịch sử từ giờ trở đi.
- **Triệu chứng**: dùng queue làm "kho" chứa hàng chục triệu message chờ batch đêm. **Nguyên nhân**: chi phí của queue tăng theo backlog; RabbitMQ không thiết kế để làm kho dữ liệu dài hạn. **Phát hiện**: đĩa tăng theo backlog (với classic queue thì bộ nhớ cũng có thể tăng; quorum queue 4.x không giữ message trong RAM). **Khắc phục**: chuyển nhu cầu lưu lâu sang stream hoặc log; xem [chương 7](./07-flow-control-resources.md).

## 1.7 Câu hỏi Senior/Architect

1. Giải thích vì sao "Kafka nhanh hơn RabbitMQ" là một câu thiếu ngữ cảnh. *Ý chính*: append log so với theo dõi trạng thái per-message; nhanh hơn *cho thao tác nào*; chi phí lưu trữ tăng theo retention hay theo backlog.
2. Một consumer cần biết chính xác message nào đang bị treo ở worker đã chết. Mô hình nào cho thông tin này miễn phí, và mô hình kia phải trả giá gì để có? *Ý chính*: trạng thái unacked; với log phải tự lưu bên ngoài, hoặc dùng share group.
3. Vì sao thêm CPU không làm một queue RabbitMQ nóng nhanh hơn? *Ý chính*: một queue là một Erlang process; song song nằm ở cấp nhiều queue.
4. Định tuyến ở broker và định tuyến ở client đánh đổi gì? *Ý chính*: CPU broker so với băng thông và logic phía consumer; khả năng thêm subscriber mà không đụng producer.
5. Phân loại Pulsar và NATS JetStream theo hai trục của chương. Điều gì làm chúng "lai"? *Ý chính*: Pulsar là log nhưng có subscription shared/key_shared; JetStream là stream nhưng định tuyến theo subject ở server.
6. Một hệ thống cần cả "mỗi đơn đúng một lần ở service thanh toán" lẫn "tính lại báo cáo từ đầu". Bạn thiết kế thế nào với một broker và với hai broker? *Ý chính*: queue + stream trên RabbitMQ; hoặc RabbitMQ + Kafka với vai trò rõ ràng; chi phí vận hành.

## Nguồn tham khảo

- RabbitMQ — Release information (truy cập 2026-10-07): https://www.rabbitmq.com/release-information
- RabbitMQ blog — New community support policy (2024-05-31): https://www.rabbitmq.com/blog/2024/05/31/new-community-support-policy
- RabbitMQ docs — Memory use (mỗi queue một Erlang process): https://www.rabbitmq.com/docs/memory-use
- RabbitMQ docs — Quorum queues: https://www.rabbitmq.com/docs/quorum-queues
- RabbitMQ blog — Native AMQP 1.0 (2024-08-05): https://www.rabbitmq.com/blog/2024/08/05/native-amqp
- RabbitMQ blog — RabbitMQ 4.3 release (2026-04-23): https://www.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release
- RabbitMQ licence migration (issue #2372): https://github.com/rabbitmq/rabbitmq-server/issues/2372
- Wikipedia — RabbitMQ (lịch sử sở hữu, nguồn thứ cấp): https://en.wikipedia.org/wiki/RabbitMQ
- OASIS — AMQP 1.0 approval: https://www.oasis-open.org/news/pr/amqp-1-0-approval/
- Apache Kafka 4.0 release announcement: https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/
- Apache Pulsar — Messaging concepts: https://pulsar.apache.org/docs/next/concepts-messaging/
- NATS — JetStream: https://docs.nats.io/nats-concepts/jetstream
- Redis — Streams; Persistence: https://redis.io/docs/latest/develop/data-types/streams/ ; https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
- AWS — What is Amazon SQS: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html
- Apache ActiveMQ Artemis: https://artemis.apache.org/components/artemis/
