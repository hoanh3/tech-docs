---
title: Use case — thứ tự theo key, replay và RabbitMQ Streams — khi nào khỏi cần Kafka
chapter: 14
status: final
updated: 2026-10-09
---

# 14. Use case — thứ tự theo key, replay và RabbitMQ Streams — khi nào khỏi cần Kafka

> **Tóm tắt** — Ba nhu cầu thường đẩy đội ngũ sang Kafka: giữ thứ tự theo key mà vẫn xử lý song song, đọc lại lịch sử, và fan-out cho nhiều nhóm đọc. Chương này xét RabbitMQ đáp ứng được tới đâu bằng [consistent hash exchange](./appendix-a-glossary.md#consistent-hash-exchange), single active consumer, stream và super stream. Luận điểm: ở quy mô vừa, RabbitMQ Streams và super stream đủ cho replay và fan-out lớn mà không cần dựng thêm Kafka. Chúng không thay được Kafka khi cần [log compaction](./appendix-a-glossary.md#log-compaction), transaction hoặc hệ sinh thái Connect/Streams/Flink. Theo mình, với đa số hệ thống ở quy mô vừa, throughput không phải yếu tố phân định giữa hai bên; hệ sinh thái mới là lý do quyết định. Đọc xong, bạn xác định được ranh giới chuyển sang Kafka cho hệ thống của mình.
>
> **Tiền đề** — [Chương 3](./03-queue-types.md), [Chương 5](./05-consumer-flow.md)
>
> **Câu hỏi chương này trả lời**
> - Làm sao giữ thứ tự theo key với nhiều consumer, và cách nào vỡ khi scale?
> - Super stream giống và khác Kafka partition + consumer group ở đâu?
> - Stream của RabbitMQ nhanh tới đâu theo số liệu chính thức, và điều gì quyết định con số đó?
> - Những gì Kafka có mà RabbitMQ Streams không có?

## 14.1 Khái niệm & bài toán gốc

**Ordering theo key.** Sự kiện của cùng một tài khoản (nạp tiền, rút tiền, khoá tài khoản) phải được xử lý đúng thứ tự, nhưng các tài khoản khác nhau xử lý song song được. Chương 5 đã chỉ ra: một queue với nhiều consumer phá thứ tự, còn một queue với single active consumer giữ thứ tự nhưng throughput chỉ bằng một consumer. Lời giải chung là **chia theo key**: N phân vùng, mỗi phân vùng một consumer tại một thời điểm, mọi message cùng key luôn vào cùng phân vùng.

**Replay và fan-out lớn.** Service mới cần lịch sử 30 ngày; model fraud đổi thì phải chạy lại; mười nhóm đọc cùng một luồng. Mô hình queue không làm được (chương 1), mô hình log thì làm được. RabbitMQ có stream (chương 3) cho mô hình log.

Câu hỏi của chương không phải "RabbitMQ có làm được không", mà là "làm được tới mức nào, và cái giá vận hành so với Kafka ra sao".

## 14.2 Cơ chế hoạt động

### 14.2.1 Consistent hash exchange + single active consumer

Plugin `rabbitmq_consistent_hash_exchange` có sẵn trong bản phân phối nhưng phải bật. Exchange type `x-consistent-hash` băm routing key (mặc định), hoặc một header (`hash-header`), hoặc một property (`hash-property`: `message_id`, `correlation_id`, `timestamp`); hai tuỳ chọn sau loại trừ nhau. **Binding key là một số**, là trọng số (số "ô" trên vòng hash) của queue đó. Docs khuyên mỗi queue một ô. Bảo đảm: mỗi message vào tối đa một queue, và phân phối tỉ lệ với trọng số.

Ghép với [single active consumer](./appendix-a-glossary.md#single-active-consumer) trên mỗi queue (chương 5): N queue, mỗi queue có nhiều consumer đăng ký nhưng chỉ một hoạt động. Thứ tự theo key được giữ trong mỗi queue, và mất một consumer thì consumer dự phòng tiếp quản. Ứng dụng phải tự quyết định instance nào consume queue nào; không có cơ chế chia queue tự động như SAC của super stream.

**Giới hạn mà README của plugin nói rõ: ánh xạ key → queue không ổn định.** Vòng hash nằm trong bộ nhớ và được dựng lại từ binding khi node khởi động hoặc khi binding thay đổi; vị trí tương đối của các queue trên vòng không được giữ qua lần dựng lại. "Consistent" ở đây chỉ nói về *độ đều của phân phối*, không nói về việc một key luôn vào cùng queue. Hệ quả: thêm hoặc bớt queue (scale), hoặc một lần restart, có thể chuyển một key sang queue khác trong khi message cũ của key đó còn nằm ở queue cũ. Hai consumer khác nhau xử lý cùng key song song, và thứ tự vỡ đúng lúc rescale. Kafka có cùng vấn đề khi đổi số partition, nhưng ở Kafka đó là thao tác hiếm và có chủ đích.

Docs 4.3 còn mô tả exchange type `x-modulus-hash` (hash routing key modulo số queue, bỏ qua binding key) cùng mẫu N queue + SAC; trang này không nêu phiên bản ra mắt, hãy kiểm tra release notes trước khi dùng. Modulo xáo trộn gần như mọi key khi số queue đổi, nên nó không giải quyết được vấn đề rescale.

### 14.2.2 Stream: replay, offset, filtering, dedup

Stream là log nhân bản, consume không phá huỷ, đọc theo [offset](./appendix-a-glossary.md#offset) (cơ chế lưu trữ ở chương 3). Những tính năng phục vụ use case này:

- **Offset bắt đầu**: đầu stream, cuối stream, một offset cụ thể, hoặc một thời điểm. Qua AMQP 0-9-1 dùng argument `x-stream-offset` với các giá trị như `first`, `last`, một số, một timestamp hoặc một khoảng thời gian.
- **Offset tracking phía server**: consumer lưu offset vào chính stream (dạng dữ liệu không phải message) để khởi động lại đúng chỗ. Chỉ có qua stream protocol. Java client mặc định tự lưu offset mỗi 10.000 message hoặc mỗi 5 giây, nên sau khi restart hay failover, một đoạn message kể từ offset đã lưu sẽ được giao lại.
- **Deduplication phía publisher**: publisher có tên + publishing ID tăng dần, đặt tường minh trên từng message; broker nhớ ID cao nhất của mỗi publisher trên mỗi stream, bỏ bản có ID nhỏ hơn hoặc bằng nhưng vẫn confirm. Sau khi restart, publisher đọc `getLastPublishingId()` và tiếp tục từ đó. Docs gọi kết quả là "effectively-once" thay cho transaction kiểu Kafka. Chỉ có qua stream protocol.
- **Filtering** (từ 3.13): publisher gắn một giá trị lọc cho mỗi message; broker dựng Bloom filter cho mỗi chunk trước khi ghi. Bloom filter có thể **dương tính giả**, nên client vẫn phải lọc lại. Ở 4.3, docs mô tả ba tầng: Bloom filter (theo chunk, dùng được qua mọi giao thức), filter expression (theo property hoặc SQL, mức message, không dương tính giả, nhưng *chỉ qua AMQP 1.0*, không qua stream protocol hay 0-9-1), và lọc phía client.

### 14.2.3 Super stream

Super stream (từ 3.11) là một stream logic gồm nhiều **partition stream**, dựng từ một direct exchange + các partition stream + binding. Tạo bằng `rabbitmq-streams add_super_stream` hoặc API của client. Docs không mô tả cách thêm partition vào một super stream đã tồn tại, nên coi số partition là cố định. Client stream che phần phức tạp: producer định tuyến theo key (hash hoặc routing tuỳ chỉnh), consumer gắn vào mọi partition. Kết hợp với single active consumer, mỗi partition có đúng một consumer hoạt động trong một nhóm tên, nên **thứ tự trong mỗi partition được giữ**. Trang so sánh chính thức đặt tương ứng: super stream ≈ topic Kafka, stream ≈ partition, SAC ≈ consumer group.

Khác với consistent hash exchange, Java client mặc định băm key bằng murmur3 rồi lấy modulo số partition. Với số partition không đổi, cùng key luôn ra cùng partition, nên key → partition ổn định như Kafka. Docs cảnh báo super stream thêm độ phức tạp, không nên là mặc định: chỉ dùng khi một stream đơn đã chạm giới hạn. Dedup, super stream và SAC cho stream **chỉ có qua stream protocol**, không qua AMQP 0-9-1.

### 14.2.4 Throughput: số liệu và điều quyết định nó

Trang so sánh RabbitMQ–Kafka chính thức nêu: một stream đạt trên **4 triệu message/giây** đầu-cuối với sub-entry batching, và năm stream trên **17 triệu message/giây**. Trang đó không công bố cấu hình phần cứng, và viết rằng không bên nào có lợi thế tốc độ mang tính cấu trúc so với bên kia ("Neither has a structural speed advantage over the other here"). Chunk là đơn vị ghi và gửi của stream, gồm một hoặc nhiều message. Sub-entry batching gói nhiều message vào một entry (có thể nén). Read-ahead là broker đọc trước dữ liệu từ đĩa để gửi gộp khi chunk nhỏ. Một bài blog năm 2025 trên cluster 3 node AWS m7i.4xlarge cho thấy *kích thước chunk* quyết định mạnh: với chunk 1 message (message 12 byte), read-ahead (`stream.read_ahead`, mặc định bật) nâng throughput từ khoảng 16.000 lên khoảng 134.000 message/giây. Batch lớn mới cho con số hàng triệu.

Suy ra: throughput của stream phụ thuộc batching ở publisher nhiều hơn phụ thuộc broker. Một hệ thống publish từng message nhỏ, không batch, sẽ không thấy con số triệu. Điều này cũng đúng với Kafka (linger, batch size). Docs khuyến nghị stream protocol để có throughput tốt nhất; đọc stream qua AMQP 0-9-1 thì từng message đi qua channel và cơ chế ack-như-credit (chương 3), thay vì gửi nguyên chunk.

### 14.2.5 Những gì Kafka có mà RabbitMQ Streams không có

Theo trang so sánh chính thức và tài liệu streams:

- **Log compaction**: stream chỉ giữ theo thời gian/kích thước; GitHub issue về compaction không có kế hoạch. Use case "bảng trạng thái mới nhất theo key" (changelog; KTable là bảng trạng thái của Kafka Streams dựng từ compacted topic) cần compaction.
- **[Tiered storage](./appendix-a-glossary.md#tiered-storage)**: stream bị giới hạn bởi đĩa cục bộ. Kafka có tiered storage production-ready từ 3.9.
- **Transaction / exactly-once trong Kafka**: Kafka có ghi nguyên tử nhiều partition kèm commit offset (read-process-write trong Kafka). RabbitMQ có dedup ("effectively-once") ở publisher.
- **Hệ sinh thái**: Kafka Connect, Kafka Streams, Flink, Spark, Iceberg, ksqlDB… RabbitMQ Streams có client chính thức cho Java, Go, .NET, Rust, Python, nhưng không có hệ sinh thái connector và stream processing tương đương.

## 14.3 Ví dụ thực tế

Bối cảnh: ví điện tử với khoảng 2 triệu tài khoản, 3.000 giao dịch/giây đỉnh. Ba nhu cầu: (a) cập nhật số dư theo đúng thứ tự giao dịch của từng tài khoản; (b) fraud, đối soát và analytics cùng đọc luồng giao dịch, giữ 14 ngày; (c) chạy lại 14 ngày khi model fraud đổi. Hạ tầng hiện có: RabbitMQ, không có Kafka. Ngôn ngữ: Java.

Thiết kế: **một super stream `transactions` với 12 partition stream**, key = `accountId`.

```bash
# --max-age dùng định dạng ISO 8601 (P14D = 14 ngày), khác đơn vị của argument x-max-age.
rabbitmq-streams add_super_stream transactions --partitions 12 \
  --max-age P14D --stream-max-segment-size-bytes 100000000
```

```java
// Producer: hash theo accountId → cùng tài khoản luôn vào cùng partition.
Environment env = Environment.builder().uri("rabbitmq-stream://rabbit:5552").build();
Producer producer = env.producerBuilder()
    .superStream("transactions")
    .routing(msg -> msg.getProperties().getMessageIdAsString())  // messageId = accountId (ví dụ)
    .producerBuilder()
    .name("ledger-writer")            // tên producer: điều kiện để dedup
    .build();

// Gửi: publishing ID lấy từ sequence của bảng outbox → bản gửi lại sau sự cố có CÙNG ID
// và bị broker bỏ. Nếu để client tự cấp ID, bản gửi lại nhận ID mới và KHÔNG bị loại.
producer.send(producer.messageBuilder()
        .publishingId(row.sequence())
        .properties().messageId(row.accountId()).messageBuilder()
        .addData(row.payload())
        .build(),
    status -> { if (status.isConfirmed()) outbox.markSent(row.sequence()); });

// Consumer cập nhật số dư: SAC theo tên nhóm → mỗi partition đúng một consumer hoạt động.
Consumer balance = env.consumerBuilder()
    .superStream("transactions")
    .name("balance-updater")
    .singleActiveConsumer()
    .offset(OffsetSpecification.first())
    .messageHandler((ctx, msg) -> balances.applyIdempotent(msg))   // bỏ qua transactionId đã ghi
    .build();
```

Lý do thiết kế:

- **Super stream thay vì consistent hash exchange + queue**: thứ tự số dư không được vỡ khi scale hoặc restart. Hash của super stream là xác định với số partition cố định; vòng hash của consistent hash exchange thì không ổn định (mục 14.2.1).
- **12 partition stream**: tối đa 12 consumer hoạt động cho nhóm số dư, dư cho 3.000 giao dịch/giây nếu mỗi giao dịch xử lý dưới khoảng 4 ms (12 × 250/giây). Số partition coi như cố định, nên chọn dư từ đầu, nhưng không dư hàng chục lần: mỗi partition là một stream có replica riêng, partition thừa tốn tài nguyên mà không tăng throughput.
- **Số dư phải idempotent**: offset được lưu theo chu kỳ, nên sau failover của SAC hay restart, một đoạn message được giao lại. `applyIdempotent` bỏ qua giao dịch có `transactionId` đã ghi; cách khác là lưu offset cùng transaction DB với số dư.
- **Fraud, đối soát, analytics là ba nhóm consumer tên khác nhau** trên cùng super stream, mỗi nhóm có offset riêng. Một bản ghi, ba nhóm đọc (so với 3 quorum queue × 3 replica ở chương 11).
- **Replay**: model fraud mới chạy như nhóm consumer mới với offset `first()`, đọc lại 14 ngày song song với nhóm cũ.
- **Tên producer + publishing ID xác định** bật dedup: relay gửi lại sau sự cố mang cùng ID nên không tạo giao dịch trùng trong stream.
- **Quy mô**: 3.000 giao dịch/giây × ~1 KB × 14 ngày ≈ 3,6 TB, nhân 3 replica ≈ 11 TB trên toàn cluster. Con số này phải vừa đĩa cục bộ, vì stream không có tiered storage. Đó là ý nghĩa cụ thể của "quy mô vừa" trong chương này: retention × throughput × số replica vừa với đĩa của các node, và số partition stream ở mức hàng chục.
- **Điều sẽ làm mình chuyển sang Kafka**: cần bảng số dư dạng compacted topic để service khác khởi động từ trạng thái mới nhất; cần giữ dữ liệu hàng năm (tiered storage); hoặc đội data muốn dùng Flink/Connect với luồng này.

## 14.4 Trade-off & so sánh

| Lựa chọn | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Một queue + SAC | Một consumer hoạt động, có dự phòng | Thứ tự toàn cục, tải nhỏ | Throughput = một consumer | Thấp |
| Consistent hash exchange + N queue + SAC | Hash vòng → queue; SAC mỗi queue | Ordering theo key, giữ được DLX/retry từng message, topology ít đổi | Key → queue không ổn định khi đổi binding/restart; tự gán consumer cho queue | Trung bình |
| Stream đơn | Log, offset, filter, dedup | Replay, nhiều nhóm đọc, ở quy mô một stream | Không DLX/requeue từng message; không compaction | Trung bình |
| Super stream + SAC | Partition stream, hash xác định, SAC theo nhóm | Ordering theo key + replay + nhiều nhóm đọc, khi đã có RabbitMQ | Chỉ qua stream protocol; số partition khó đổi; không có hệ sinh thái Kafka | Trung bình |
| Kafka topic + consumer group | Partition, offset, consumer group | Hệ sinh thái (Connect, Streams, Flink), compaction, tiered storage, transaction | Retry/DLQ từng message phải tự dựng (hoặc share group, chương 10); thêm một hệ thống nếu chưa có | Cao nếu chưa có |
| Pulsar (Key_Shared / Failover) | Subscription theo key trên log; storage BookKeeper | Ordering theo key + queue semantics + tiered storage trong một hệ | Vận hành nhiều thành phần; hệ sinh thái tích hợp nhỏ hơn Kafka (đánh giá của mình) | Cao |

**Khuyến nghị.** Nếu đã có RabbitMQ và nhu cầu là **ordering theo key + replay vừa phải + vài nhóm đọc**, dùng **super stream + SAC** thay vì dựng thêm Kafka. Chỉ dùng consistent hash exchange khi cần tính năng per-message của queue (DLX, retry) *và* chấp nhận ordering có thể vỡ lúc đổi topology. Mình chuyển sang **Kafka** khi xuất hiện một trong ba thứ: compaction, retention dài vượt đĩa cục bộ, hoặc nhu cầu hệ sinh thái stream processing. Những thứ đó là lợi thế cấu trúc của Kafka, còn throughput thì không: ở 3.000 msg/s như ví dụ 14.3, cả hai hệ đều dư năng lực nhiều lần theo số liệu ở 14.2.4, nên thứ phân định là Connect/Flink và compaction. Nếu tổ chức đã vận hành Kafka, mặc định dùng Kafka cho luồng log.

## 14.5 Best practices

- **Với ordering theo key cần bền qua rescale, dùng super stream thay vì consistent hash exchange.** Vì sao: hash của super stream xác định theo số partition cố định; vòng hash của plugin được dựng lại khi binding đổi. Khi không áp dụng: cần DLX/retry từng message và topology hầu như không đổi.
- **Chọn số partition dư từ đầu, khoảng 2–3 lần số consumer dự kiến.** Vì sao: đổi số partition làm key đổi chỗ, giống Kafka; nhưng mỗi partition là một stream có replica riêng, nên dư hàng chục lần chỉ tốn tài nguyên. Khi không áp dụng: luồng không cần ordering theo key → stream đơn.
- **Batch ở publisher khi cần throughput stream cao.** Vì sao: số liệu chính thức cho thấy kích thước chunk quyết định throughput. Khi không áp dụng: latency từng message quan trọng hơn throughput.
- **Đặt tên producer và publishing ID xác định từ nguồn khi publisher có thể gửi lại.** Vì sao: broker nhớ publishing ID cao nhất của mỗi tên producer và bỏ bản có ID nhỏ hơn hoặc bằng; điều này chỉ có tác dụng khi ID lấy xác định từ nguồn (ví dụ sequence của outbox). Khi không áp dụng: dữ liệu chấp nhận trùng hoặc consumer idempotent theo khoá.
- **Luôn lọc lại phía client khi dùng Bloom filter của stream.** Vì sao: Bloom filter có dương tính giả. Khi không áp dụng: dùng filter expression mức message (4.3) không có dương tính giả; lưu ý nó cần client AMQP 1.0, không dùng được với stream Java client ở 14.3.

## 14.6 Lỗi thường gặp trong production

- **Triệu chứng**: sau khi thêm queue vào consistent hash exchange để scale, số dư một số tài khoản sai tạm thời. **Nguyên nhân**: vòng hash dựng lại, key chuyển queue khi message cũ còn ở queue cũ; hai consumer xử lý song song. **Phát hiện**: version thực thể đi lùi; thời điểm trùng với thay đổi binding. **Khắc phục**: drain trước khi đổi topology. Drain chỉ cứu được thay đổi có kế hoạch; restart ngoài ý muốn thì không phòng được, nên nếu thứ tự là bắt buộc, chuyển sang super stream.
- **Triệu chứng**: consumer stream qua AMQP 0-9-1 throughput thấp hơn kỳ vọng nhiều lần. **Nguyên nhân**: đọc stream qua AMQP thay vì stream protocol; prefetch thấp. **Phát hiện**: so sánh với công cụ benchmark chính thức `stream-perf-test`. **Khắc phục**: client stream protocol; tăng prefetch nếu phải dùng AMQP.
- **Triệu chứng**: consumer nhận message không khớp bộ lọc. **Nguyên nhân**: Bloom filter dương tính giả, client không lọc lại. **Phát hiện**: kiểm tra giá trị lọc trong message nhận được. **Khắc phục**: lọc phía client, hoặc dùng filter expression.
- **Triệu chứng**: đĩa đầy vì stream; yêu cầu "giữ 1 năm" không đáp ứng được. **Nguyên nhân**: stream không có tiered storage. **Phát hiện**: dung lượng stream so với đĩa. **Khắc phục**: giảm retention, xuất dữ liệu cũ sang object storage bằng consumer riêng, hoặc chuyển luồng này sang Kafka có tiered storage.

## 14.7 Câu hỏi Senior/Architect

1. "Consistent" trong consistent hash exchange bảo đảm điều gì, và không bảo đảm điều gì? *Ý chính*: phân phối đều theo trọng số; không bảo đảm key → queue ổn định khi binding đổi hoặc restart.
2. So sánh super stream + SAC với Kafka topic + consumer group. Điểm nào tương đương, điểm nào không? *Ý chính*: partition, ordering, offset; khác ở hệ sinh thái, compaction, tiered storage, transaction; chỉ qua stream protocol.
3. Vì sao con số "4 triệu message/giây" có thể không bao giờ xuất hiện trong hệ thống của bạn? *Ý chính*: sub-entry batching, chunk size, giao thức đọc, phần cứng không công bố.
4. Thiết kế replay 14 ngày cho model fraud mới mà không ảnh hưởng nhóm đang chạy. *Ý chính*: nhóm consumer mới, offset `first`, đọc độc lập; tải đọc lên broker.
5. Khi nào thiếu log compaction là lý do đủ để chọn Kafka? *Ý chính*: trạng thái mới nhất theo key cho service khởi động, changelog, event-carried state transfer.
6. Đội của bạn chưa có Kafka. Lập luận cho và chống việc thêm Kafka chỉ để có replay. *Ý chính*: stream đủ ở quy mô vừa; chi phí vận hành thêm hệ thống; khi nào hệ sinh thái biện minh được.

## Nguồn tham khảo

- RabbitMQ docs — Streams: https://www.rabbitmq.com/docs/streams
- RabbitMQ Stream Java client — reference (super stream routing, dedup, offset tracking): https://rabbitmq.github.io/rabbitmq-stream-java-client/stable/htmlsingle/
- RabbitMQ docs — Stream plugin: https://www.rabbitmq.com/docs/stream
- RabbitMQ docs — Stream filtering: https://www.rabbitmq.com/docs/stream-filtering
- RabbitMQ docs — Stream core vs plugin comparison: https://www.rabbitmq.com/docs/stream-core-plugin-comparison
- RabbitMQ docs — Compare RabbitMQ and Kafka: https://www.rabbitmq.com/docs/compare/kafka
- RabbitMQ blog — Stream delivery optimization (2025-09-26): https://www.rabbitmq.com/blog/2025/09/26/stream-delivery-optimization
- rabbitmq_consistent_hash_exchange README: https://github.com/rabbitmq/rabbitmq-server/tree/main/deps/rabbitmq_consistent_hash_exchange
- RabbitMQ docs — Modulus hash exchange: https://www.rabbitmq.com/docs/modulus-hash-exchange
- rabbitmq-server issue #8677 — stream compaction: https://github.com/rabbitmq/rabbitmq-server/issues/8677
- Apache Kafka 3.9.0 release announcement (tiered storage): https://kafka.apache.org/blog/2024/11/06/apache-kafka-3.9.0-release-announcement/
- Apache Pulsar — Messaging concepts: https://pulsar.apache.org/docs/next/concepts-messaging/
