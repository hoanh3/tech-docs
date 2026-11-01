---
title: Use case — định tuyến linh hoạt, fan-out có chọn lọc, multi-tenant
chapter: 11
status: final
updated: 2026-10-09
---

# 11. Use case — định tuyến linh hoạt, fan-out có chọn lọc, multi-tenant

> **Tóm tắt** — Khi một luồng sự kiện phải tới nhiều nhóm consumer với điều kiện lọc khác nhau và thay đổi thường xuyên, câu hỏi quyết định là: mỗi lần thêm hoặc đổi một subscriber tốn bao nhiêu? Luận điểm: RabbitMQ lọc ở broker, nên thêm một subscriber chỉ tốn một binding. Kafka lọc ở consumer, kéo theo đọc thừa hoặc nhân topic. Đối thủ thật của RabbitMQ ở use case này là NATS và SNS filter policy, không phải Kafka. Đọc xong, bạn thiết kế được topology fan-out có chọn lọc, chọn được mô hình multi-tenant, và biết khi nào lợi thế định tuyến không còn đáng giá.
>
> **Tiền đề** — [Chương 2](./02-amqp-routing-model.md), [Chương 3](./03-queue-types.md) (loại queue), [Chương 7](./07-flow-control-resources.md) (resource alarm), [Chương 9](./09-operations.md)
>
> **Câu hỏi chương này trả lời**
> - Fan-out có chọn lọc tốn gì trên RabbitMQ, Kafka, SNS+SQS, NATS?
> - Thiết kế routing key thế nào để còn dùng được sau hai năm?
> - Mỗi bản fan-out được lưu bao nhiêu lần?
> - Tách tenant bằng vhost, bằng queue hay bằng routing key?

## 11.1 Khái niệm & bài toán gốc

Một sàn thương mại điện tử phát sự kiện đơn hàng: `order.created`, `order.paid`, `order.shipped`, `order.cancelled`, ở nhiều quốc gia và nhiều loại hàng. Các bên muốn nhận:

- Kho hàng: `paid` của các quốc gia có kho riêng.
- Chống gian lận: `created` và `paid` có giá trị trên ngưỡng.
- Email: mọi sự kiện trừ sự kiện nội bộ.
- Một đội mới tháng sau: `cancelled` của ngành hàng điện tử.

Yêu cầu không nằm ở throughput (vài nghìn sự kiện/giây là vừa). Yêu cầu nằm ở **chi phí thay đổi**: mỗi subscriber mới hoặc điều kiện lọc mới có bắt producer sửa code không, có bắt dữ liệu được chép thêm không, có bắt subscriber đọc phần mình không cần không?

Có ba nơi để lọc, ứng với ba họ công nghệ: ở **broker theo metadata** (RabbitMQ exchange, NATS subject, SNS filter policy), ở **consumer** (Kafka: đọc hết, bỏ phần không cần), hoặc ở **producer** (gửi vào nhiều topic khác nhau theo loại). Lọc ở producer là dạng coupling mà messaging được dùng để tránh: producer phải biết danh sách loại consumer, nên mỗi subscriber mới kéo theo một lần sửa và deploy producer.

## 11.2 Cơ chế hoạt động

### 11.2.1 Lọc ở broker trên RabbitMQ

Chương 2 đã trình bày các loại exchange; ở đây chỉ dùng lại. Mỗi nhóm consumer có một queue và một hoặc vài binding mô tả điều kiện lọc. Thêm subscriber là thêm queue + binding, và producer không biết gì về việc đó. Topic exchange lọc theo cấu trúc phân cấp của routing key; headers exchange lọc theo bảng thuộc tính (`x-match` = `all`/`any`/`all-with-x`/`any-with-x`); exchange-to-exchange binding cho phép phân tầng theo domain hoặc đội.

Giới hạn quan trọng: **RabbitMQ chỉ lọc theo metadata**, tức routing key và header, không theo nội dung body. Điều kiện "giá trị trên ngưỡng" chỉ lọc được ở broker nếu producer đưa giá trị (hoặc một mức phân loại như `high`/`low`) vào header. Đây là một dạng coupling mềm: producer phải biết những *chiều* mà consumer muốn lọc, dù không biết *ai* lọc.

Một giới hạn nữa: cả topic lẫn headers exchange đều không có phép phủ định (NOT). Yêu cầu "Email nhận mọi sự kiện *trừ* sự kiện nội bộ" ở 11.1 không biểu diễn được trực tiếp; producer phải phát một chiều dương, ví dụ header `visibility=public`, để Email bind `x-match=all, visibility=public`. Nếu không thì Email phải lọc ở consumer.

Về chi phí định tuyến: mình không tìm được mô tả cấu trúc dữ liệu hay số đo hiệu năng chính thức của topic exchange với số binding rất lớn, nên không đưa ra con số nào. Nếu topology của bạn có hàng chục nghìn binding với wildcard dày đặc, hãy đo trên tải thật.

### 11.2.2 Mỗi bản fan-out tốn bao nhiêu

Fan-out tới N queue không có nghĩa là luôn lưu N bản, và chi phí phụ thuộc loại queue (đây cũng là lý do không nên nói chung chung "RabbitMQ lưu một lần"):

- **Classic queue (CQv2, classic queue phiên bản lưu trữ 2, chương 3)**: message nhỏ hơn 4096 byte được lưu ngay trong store của từng queue, tức chép N lần. Message lớn hơn đi vào message store chung của vhost: lưu một lần, các queue giữ tham chiếu.
- **Quorum queue**: mỗi queue là một log Raft riêng, nên message được ghi cho mỗi queue × mỗi replica. Theo một phân tích năm 2018 của Jack Vanlightly, 10 quorum queue × 5 replica tạo ra 50 bản ghi. Đây là nguồn thứ cấp; mình không tìm được câu tương đương trong docs hiện tại.
- **Stream**: ghi một lần (× replica), mọi nhóm đọc theo offset riêng.

Hệ quả: fan-out *rộng* (hàng chục nhóm) trên quorum queue nhân chi phí ghi đĩa lên rất nhanh. Khi số nhóm đọc lớn và các nhóm cần gần như cùng một dữ liệu, một stream với nhiều consumer rẻ hơn ([chương 14](./14-usecase-ordering-streams.md)). Cái giá là mất DLX, requeue và trạng thái per-message, và việc lọc quay về phía consumer (stream filtering chỉ giảm được một phần, vì Bloom filter có dương tính giả).

### 11.2.3 Thiết kế routing key như schema

Routing key là ngữ pháp mà mọi binding phụ thuộc vào (chương 2). Ba nguyên tắc rút ra từ cơ chế của wildcard:

1. **Số phần cố định, thứ tự từ chung đến riêng**: `<domain>.<event>.<country>.<category>`. Wildcard `*` khớp đúng một từ, nên đổi số phần làm binding âm thầm ngừng khớp.
2. **Thêm một phần vào routing key luôn là thay đổi không tương thích** với mọi binding không kết thúc bằng `#`. Nếu muốn chừa chỗ mở rộng, binding phải kết thúc bằng `#` (ví dụ `order.paid.vn.#`), và chiều mới chỉ được thêm vào cuối.
3. **Thay đổi không tương thích → exchange mới hoặc tiền tố version** (`v2.order...`), chạy song song trong thời gian chuyển đổi.

### 11.2.4 Multi-tenancy

Ba mức tách [tenant](./appendix-a-glossary.md#multi-tenancy):

| Mức | Cơ chế | Cách ly | Chi phí |
|---|---|---|---|
| vhost cho mỗi tenant | Namespace riêng: exchange, queue, permission | Permission và `set_vhost_limits` riêng; tài nguyên node và alarm vẫn chung | Quản trị nhiều vhost; không route chéo vhost trực tiếp (cần shovel/federation) |
| Queue cho mỗi tenant, chung exchange | Binding theo tenant trong routing key | Backlog và tốc độ tách; permission có thể dùng topic permission | Số queue tăng theo số tenant |
| Routing key/header theo tenant, chung queue | Consumer lọc hoặc đọc tất cả | Không cách ly: một tenant ồn làm chậm mọi tenant | Rẻ nhất |

Không mức nào cách ly *tài nguyên* thật sự: mọi vhost dùng chung CPU, RAM, đĩa, và một alarm chặn mọi publisher (chương 7). Tiêu chí chọn: dùng vhost khi tenant cần permission và giới hạn riêng (`set_vhost_limits`); dùng queue theo tenant khi chỉ cần tách backlog; chỉ dùng chung queue khi các tenant cùng một đội sở hữu và chấp nhận noisy neighbour; tenant cần cách ly tài nguyên thì cần cluster riêng.

## 11.3 Ví dụ thực tế

Bối cảnh: sàn thương mại điện tử ở mục 11.1, khoảng 3.000 sự kiện/giây, 6 nhóm consumer hiện tại, trung bình mỗi quý thêm 1–2 nhóm. Routing key `order.<event>.<country>.<category>`; header `value_band` (`low`/`mid`/`high`) do producer gắn.

```java
@Configuration
class OrderEventRouting {

    @Bean
    Declarables orderRouting() {
        TopicExchange orders = ExchangeBuilder.topicExchange("order.events")
            .durable(true).alternate("order.unrouted").build();
        // Exchange con cho đội chống gian lận: lọc theo header, bind vào exchange chính.
        HeadersExchange fraudIn = ExchangeBuilder.headersExchange("fraud.in").durable(true).build();

        Queue warehouse = QueueBuilder.durable("warehouse.paid").quorum().build();
        Queue fraud = QueueBuilder.durable("fraud.review").quorum().build();
        Queue electronicsCancel = QueueBuilder.durable("returns.electronics-cancelled").quorum().build();
        // Alternate exchange + queue audit: không khai báo thì message lạc vẫn mất âm thầm.
        FanoutExchange unrouted = ExchangeBuilder.fanoutExchange("order.unrouted").durable(true).build();
        Queue unroutedQ = QueueBuilder.durable("order.unrouted").quorum().build();

        return new Declarables(orders, fraudIn, warehouse, fraud, electronicsCancel, unrouted, unroutedQ,
            BindingBuilder.bind(unroutedQ).to(unrouted),
            // Kho: paid ở VN và TH, mọi ngành hàng.
            BindingBuilder.bind(warehouse).to(orders).with("order.paid.vn.#"),
            BindingBuilder.bind(warehouse).to(orders).with("order.paid.th.#"),
            // Gian lận: mọi created/paid đi vào fraud.in (E2E binding)...
            BindingBuilder.bind(fraudIn).to(orders).with("order.created.#"),
            BindingBuilder.bind(fraudIn).to(orders).with("order.paid.#"),
            // ...rồi fraud.in chỉ giữ value_band = high.
            BindingBuilder.bind(fraud).to(fraudIn).where("value_band").matches("high"),
            // Đội mới: cancelled, ngành điện tử, mọi quốc gia.
            BindingBuilder.bind(electronicsCancel).to(orders).with("order.cancelled.*.electronics.#"));
    }
}
```

Lý do thiết kế:

- **Thêm đội mới = ba dòng**: một queue, một binding, không deploy publisher. Đây là lợi thế cốt lõi của use case này. Trong thực tế, mỗi service consumer tự khai báo queue và binding của mình; exchange `order.events` do publisher khai báo, và consumer chỉ khai báo lại với *cùng* argument (thiếu `alternate-exchange` là channel bị đóng với `PRECONDITION_FAILED`). Đoạn code trên gộp lại để dễ đọc, và chỉ minh hoạ 3 trong 6 nhóm.
- **Binding kết thúc bằng `#`**: theo nguyên tắc 2 ở 11.2.3, để việc thêm một chiều vào cuối routing key không làm binding ngừng khớp.
- **Exchange-to-exchange cho đội gian lận**: đội này sở hữu `fraud.in` và các binding headers của mình, đổi điều kiện lọc mà không chạm exchange chính. Cái giá: đường đi của message dài hơn một bước khi debug.
- **`value_band` là header do producer gắn**: RabbitMQ không lọc theo body. Producer phải phát chiều "mức giá trị". Đây là coupling mềm được chấp nhận vì chiều này ổn định: ngưỡng low/mid/high do nghiệp vụ định nghĩa một lần. Nếu đội gian lận cần ngưỡng riêng thì giả định này vỡ, và nên chuyển sang lọc ở consumer.
- **Quorum queue cho mọi nhóm**: với 6 nhóm và 3 replica, mỗi sự kiện có thể được ghi tới 18 lần (mục 11.2.2). Với 3.000 sự kiện/giây và khoảng 1 KB mỗi sự kiện, đó là tối đa khoảng 54 MB/giây dữ liệu message trên toàn cluster, chưa tính lần ghi WAL rồi mới ghi segment, nên I/O thực tế cao hơn. Nếu số nhóm tăng lên vài chục và đa số cần cùng dữ liệu, mình sẽ chuyển các nhóm chỉ-đọc sang một stream.

## 11.4 Trade-off & so sánh

| Công nghệ | Lọc ở đâu, theo gì | Thêm một subscriber tốn | Khi nào thắng | Khi nào thua |
|---|---|---|---|---|
| RabbitMQ (topic/headers + E2E) | Broker, theo routing key và header | Một queue + binding; không đụng producer | Điều kiện lọc phân cấp hoặc theo thuộc tính, thay đổi thường xuyên | Lọc theo nội dung body; fan-out rất rộng trên quorum queue (chi phí ghi nhân lên) |
| Kafka | Consumer (đọc partition rồi tự bỏ) hoặc producer (nhiều topic) | Consumer group mới đọc toàn topic, hoặc thêm topic + đổi producer | Fan-out rộng tới nhiều nhóm đọc gần như toàn bộ dữ liệu; cần replay | Nhiều nhóm chỉ cần lát mỏng: đọc thừa băng thông, CPU; nhân topic tạo coupling ở producer (giới hạn số partition không còn là rào cản chính: Confluent đã thử 2 triệu partition trên một cluster KRaft) |
| SNS + SQS filter policy | Broker (AWS), theo message attribute hoặc body (kể cả key lồng nhau) | Một subscription SQS + filter policy | Đã ở AWS; cần lọc theo body | Tối đa 5 key mỗi policy, 150 tổ hợp giá trị, 200 policy mỗi topic; đổi policy mất tới 15 phút để có hiệu lực |
| Core NATS | Server, theo subject với wildcard `*` (một token) và `>` (phần còn lại) | Một subscription theo subject | Routing theo subject nhẹ, độ trễ thấp, edge | Không lưu trữ: subscriber offline thì mất message (at-most-once) |
| NATS JetStream | Stream lưu một lần (× replica), mỗi nhóm là một consumer có filter subject ở server | Một consumer với filter subject | Fan-out bền, lọc theo subject, lưu một bản | Không lọc theo header/thuộc tính như headers exchange |
| Pulsar | Topic + 4 subscription type; tenant/namespace cho multi-tenancy | Một subscription | Multi-tenancy là khái niệm hạng nhất | Lọc nội dung ở broker hạn chế; vận hành nhiều thành phần |

**Khuyến nghị.** Khi nhu cầu chính là **nhiều nhóm consumer, mỗi nhóm một lát dữ liệu, điều kiện lọc thay đổi thường xuyên**, RabbitMQ topic exchange + alternate exchange là lựa chọn mặc định khi tự vận hành. Nếu đã ở AWS và cần lọc theo body thì chọn SNS filter policy. NATS thắng khi cần nhẹ và độ trễ thấp hơn là cần lọc theo thuộc tính. Khi phần lớn nhóm đọc *gần như toàn bộ* dữ liệu, hoặc cần replay, lợi thế lọc ở broker không còn, còn chi phí ghi nhiều bản thì vẫn ở đó. Lúc này: nếu đã vận hành RabbitMQ và không cần log compaction, tiered storage hay hệ sinh thái connector, chuyển các nhóm đó sang stream (chương 14); chọn Kafka khi cần những thứ stream không có. Cả hai cách đều đưa việc lọc về phía consumer.

## 11.5 Best practices

- **Thiết kế routing key có số phần cố định và quản lý như schema có version.** Vì sao: wildcard phụ thuộc số phần; đổi cấu trúc làm binding ngừng khớp âm thầm. Khi không áp dụng: direct exchange với tập key nhỏ, ổn định.
- **Đưa các chiều lọc ổn định vào header, không đưa danh sách consumer vào producer.** Vì sao: broker không đọc body; header là hợp đồng có thể mở rộng mà không biết ai dùng. Khi không áp dụng: chiều lọc thay đổi theo từng consumer → lọc ở consumer.
- **Mọi exchange fan-out có alternate exchange.** Vì sao: đổi routing key mà không ai bind thì mất âm thầm (chương 2). Khi không áp dụng: exchange lọc có chủ đích loại bỏ message (như `fraud.in`, nếu gắn AE thì AE đầy message hợp lệ); và khi publisher cần nhận `basic.return` qua `mandatory`, vì message vào AE được coi là đã route.
- **Đếm chi phí ghi của fan-out trước khi thêm nhóm thứ N.** Vì sao: quorum queue ghi theo từng queue × replica. Khi không áp dụng: message lớn trên classic queue (store chung) hoặc số nhóm nhỏ.
- **vhost theo tenant hoặc môi trường, kèm `set_vhost_limits`.** Vì sao: permission và giới hạn rõ ràng; một tenant không tạo được vô hạn queue. Khi không áp dụng: cần cách ly tài nguyên thật → cluster riêng.

## 11.6 Lỗi thường gặp trong production

- **Triệu chứng**: sau một bản phát hành của producer, một đội ngừng nhận sự kiện; không ai báo lỗi. **Nguyên nhân**: routing key thêm một phần, binding dùng `*` không còn khớp. **Phát hiện**: so tốc độ vào queue của từng đội với tốc độ publish theo loại sự kiện; cảnh báo khi một queue về 0 trong khi exchange vẫn nhận `order.paid.*`. Queue AE chỉ bắt được trường hợp *không còn* binding nào khớp; nếu một đội khác bind `order.#` thì message vẫn được route và AE không thấy gì. **Khắc phục**: versioning routing key; test hợp đồng giữa producer và binding.
- **Triệu chứng**: đĩa ghi của cluster tăng gấp đôi sau khi thêm vài nhóm subscriber. **Nguyên nhân**: fan-out trên quorum queue nhân bản ghi theo từng queue. **Phát hiện**: tốc độ ghi đĩa so với số queue được bind. **Khắc phục**: gộp nhóm chỉ-đọc sang stream; xem lại nhóm nào thật sự cần per-message ack.
- **Triệu chứng**: một tenant gây backlog lớn và mọi tenant khác bị chặn publish. **Nguyên nhân**: tenant dùng chung cluster; queue của tenant đó làm node chạm disk alarm. **Phát hiện**: alarm; queue lớn nhất thuộc tenant nào. **Khắc phục**: length limit + `reject-publish` cho queue của từng tenant; tenant lớn tách cluster.
- **Triệu chứng**: binding headers không khớp dù header "đúng". **Nguyên nhân**: header bắt đầu bằng `x-` bị bỏ qua với `x-match=all`/`any`. **Phát hiện**: thử với `all-with-x`/`any-with-x`. **Khắc phục**: đổi tên header hoặc dùng biến thể `-with-x`.

## 11.7 Câu hỏi Senior/Architect

1. So sánh chi phí thêm subscriber thứ 20 trên RabbitMQ, Kafka và SNS+SQS. *Ý chính*: binding; consumer group đọc toàn bộ hoặc topic mới; subscription + policy, giới hạn số policy.
2. Vì sao "RabbitMQ lưu fan-out một lần" là câu sai một nửa? *Ý chính*: CQv2 theo ngưỡng 4096 byte; quorum ghi theo từng queue × replica; stream ghi một lần.
3. Producer phải gắn header `value_band` để consumer lọc. Đó có phải coupling không? Khi nào chấp nhận được? *Ý chính*: coupling theo chiều dữ liệu, không theo danh tính consumer; chiều ổn định.
4. Thiết kế multi-tenant cho 500 tenant nhỏ và 3 tenant lớn. *Ý chính*: tenant nhỏ chung vhost/queue theo routing key hoặc vhost với limits; tenant lớn cluster riêng.
5. Khi nào NATS là lựa chọn tốt hơn RabbitMQ cho fan-out có chọn lọc? *Ý chính*: subject phân cấp đủ dùng, cần nhẹ, độ trễ thấp, edge; không cần lọc theo header.
6. Vì sao Kafka trở nên hợp lý hơn khi phần lớn nhóm đọc gần như toàn bộ dữ liệu? *Ý chính*: lợi thế lọc biến mất; ghi một lần, đọc nhiều lần; replay.

## Nguồn tham khảo

- RabbitMQ docs — Exchanges: https://www.rabbitmq.com/docs/exchanges
- RabbitMQ tutorials — AMQP 0-9-1 Model Explained: https://www.rabbitmq.com/tutorials/amqp-concepts
- RabbitMQ docs — Exchange to Exchange Bindings: https://www.rabbitmq.com/docs/e2e
- RabbitMQ docs — Alternate Exchanges: https://www.rabbitmq.com/docs/ae
- RabbitMQ docs — Classic Queues (lưu trữ theo kích thước message): https://www.rabbitmq.com/docs/classic-queues
- Jack Vanlightly — Quorum Queues: Making RabbitMQ More Competitive (2018): https://jack-vanlightly.com/blog/2018/11/20/quorum-queues-making-rabbitmq-more-competitive
- RabbitMQ docs — Virtual Hosts: https://www.rabbitmq.com/docs/vhosts
- AWS — SNS subscription filter policy constraints: https://docs.aws.amazon.com/sns/latest/dg/subscription-filter-policy-constraints.html
- NATS — JetStream: https://docs.nats.io/nats-concepts/jetstream
- Apache Pulsar — Messaging concepts: https://pulsar.apache.org/docs/next/concepts-messaging/
- Confluent docs — KRaft overview (2 triệu partition mỗi cluster): https://docs.confluent.io/platform/current/kafka-metadata/kraft.html
