---
title: Tiêu thụ — prefetch, concurrency, thứ tự, consumer timeout
chapter: 5
status: final
updated: 2026-10-09
---

# 5. Tiêu thụ — prefetch, concurrency, thứ tự, consumer timeout

> **Tóm tắt** — Chương này đi từ cách broker đẩy message tới consumer, qua [prefetch](./appendix-a-glossary.md#prefetch), tới thứ tự và giới hạn thời gian xử lý. Luận điểm: prefetch là núm vặn quan trọng nhất của hiệu năng consumer, và lệch xa giá trị đúng theo hướng nào cũng phải trả giá. Quá cao thì việc chia lệch giữa các consumer và dồn message unacked; quá thấp thì consumer ngồi chờ mạng. Giá trị đúng *tính được* từ thời gian xử lý và độ trễ round-trip (RTT); prefetch 1 chỉ đúng khi thời gian xử lý lớn hơn RTT rất nhiều. Đọc xong, bạn chọn được prefetch và concurrency cho một workload, và biết khi nào thứ tự message bị phá.
>
> **Tiền đề** — [Chương 3](./03-queue-types.md), [Chương 4](./04-delivery-guarantees.md)
>
> **Câu hỏi chương này trả lời**
> - Vì sao `basic.get` gần như luôn là lựa chọn sai?
> - Prefetch ảnh hưởng tới throughput, độ công bằng và bộ nhớ thế nào, và ước lượng nó ra sao?
> - RabbitMQ bảo đảm thứ tự đến đâu, và cái gì phá vỡ nó?
> - Consumer timeout bảo vệ ai khỏi cái gì, và nó tương tác với job dài thế nào?

## 5.1 Khái niệm & bài toán gốc

Broker có hai cách đưa message tới consumer. **Pull** (`basic.get`): consumer hỏi từng message. Mỗi message tốn một round-trip, và khi queue rỗng consumer phải hỏi lặp lại (polling). Docs RabbitMQ gọi cách này là rất kém hiệu quả và không khuyến khích ngoài test tích hợp. **Push** (`basic.consume`): consumer đăng ký một lần, broker đẩy message khi có.

Push có vấn đề của riêng nó. Nếu broker đẩy không giới hạn, mọi message trong queue dồn hết vào consumer đầu tiên kết nối: bộ nhớ consumer phình, consumer khác nằm không, và nếu consumer đó chết thì toàn bộ số message đó phải giao lại. Cần một cơ chế giới hạn "bao nhiêu message đã giao nhưng chưa ack mà một consumer được giữ". Đó là prefetch, khai báo bằng `basic.qos`.

Khi có nhiều consumer trên một queue ([competing consumers](./appendix-a-glossary.md#competing-consumers)), lại có bài toán khác: thứ tự. Queue là FIFO, nhưng hai consumer xử lý song song thì kết quả hoàn tất không còn theo thứ tự đưa vào.

## 5.2 Cơ chế hoạt động

### 5.2.1 Prefetch hoạt động thế nào

Mỗi consumer có một "cửa sổ" kích thước N = prefetch. Broker chỉ giao message mới cho consumer khi số message unacked của nó nhỏ hơn N. Mỗi ack mở thêm một chỗ. Đây là flow control dạng credit, giống cửa sổ TCP.

RabbitMQ có một điểm lệch khỏi spec AMQP 0-9-1. Spec định nghĩa `global=false` là giới hạn chung cho cả channel. RabbitMQ hiểu `global=false` là giới hạn **theo từng consumer**, còn `global=true` là giới hạn chung cho channel. Gọi `basic.qos` với cả hai giá trị thì có cả hai tầng giới hạn. Theo docs consumer prefetch, giới hạn chung cho channel chậm hơn vì broker phải phối hợp giữa các queue mà channel đang consume; giới hạn theo consumer thì không. **Quorum queue không hỗ trợ global QoS**, nên luôn dùng giới hạn per-consumer.

### 5.2.2 Ước lượng prefetch

Gọi *t* là thời gian xử lý một message ở consumer, *RTT* là thời gian round-trip giữa consumer và broker. Sau khi consumer ack một message, phải mất khoảng RTT thì message kế tiếp mới tới (ack đi, message mới về). Để consumer không bao giờ ngồi chờ, trong khoảng RTT đó nó phải có sẵn việc. Do đó:

> prefetch tối thiểu ≈ ⌈RTT / t⌉ + 1

Đây là suy luận từ cơ chế cửa sổ, không phải công thức trong docs. Ví dụ: RTT 2 ms, t = 0,5 ms → prefetch ≥ 5. RTT 2 ms, t = 2 giây (job nặng) → công thức cho 2; chọn 1 chỉ mất ~2 ms nhàn rỗi mỗi job (0,1%), đổi lại không message nào phải nằm chờ sau một job dài trong buffer của consumer này trong khi consumer khác có thể đang rảnh. Trên thực tế nên cộng thêm dư phòng, vì t dao động, GC pause và độ trễ ack khiến RTT hiệu dụng lớn hơn RTT đo bằng ping.

Docs đưa khoảng tham chiếu: prefetch **100–300** thường cho throughput tối ưu mà không làm quá tải consumer, giá trị lớn hơn cho lợi ích giảm dần, còn prefetch 1 an toàn nhất nhưng giảm throughput mạnh, nhất là khi latency mạng cao. Quorum queue giới hạn prefetch ở 2000. Spring AMQP đặt prefetch mặc định **250**: hợp với message xử lý nhanh, nhưng quá cao cho job dài.

| Đặc điểm workload | Prefetch hợp lý | Lý do |
|---|---|---|
| Message xử lý cỡ vài chục µs (t ≪ RTT) | 100–300 | RTT lớn hơn t hàng trăm lần; cần nhiều message in-flight để không chờ mạng |
| Message xử lý ~1 ms | 5–20 | Công thức cho 2–3; phần dư phòng hấp thụ dao động của t và RTT |
| Message xử lý 10–100 ms | 2–5 | Công thức cho 2; giá trị lớn hơn chỉ làm lệch phân phối |
| Job dài (giây–phút), thời gian biến động | 1 | Mỗi message giữ thêm là một job có thể chạy ở consumer khác |
| Consumer xử lý theo lô (batch insert) | ≥ kích thước lô | Cần đủ message để gom lô |

### 5.2.3 Phân phối, công bằng và consumer priority

Với nhiều consumer cùng priority, broker giao xoay vòng (round-robin) cho những consumer còn chỗ trong cửa sổ prefetch. Prefetch lớn làm phân phối lệch theo kiểu "ai kết nối trước giữ nhiều": một consumer có thể ôm 250 message trong khi consumer mới kết nối không có gì, cho tới khi cửa sổ của consumer đầu mở ra. Hiện tượng này chỉ xuất hiện khi số message trong queue nhỏ hơn tổng cửa sổ (N × số consumer) hoặc khi có consumer mới kết nối; khi backlog lớn hơn nhiều, mọi cửa sổ đều đầy và broker giao theo tốc độ ack của từng consumer.

[Consumer priority](./appendix-a-glossary.md#consumer-priority) (argument `x-priority` khi `basic.consume`, mặc định 0) đổi luật: broker giao cho consumer có priority cao nhất *đang còn chỗ*. Consumer priority thấp chỉ nhận message khi mọi consumer cao hơn bị chặn, tức cửa sổ prefetch đầy hoặc mạng nghẽn. Ứng dụng điển hình: worker trên máy rẻ, chạy sẵn, priority cao; worker trên máy đắt hoặc ở region khác priority thấp, chỉ gánh phần tràn. Đừng nhầm với message priority (priority queue) ở [chương 10](./10-usecase-task-queue.md).

### 5.2.4 Thứ tự

RabbitMQ giữ FIFO **trong một queue** (chương 1: một queue là một process tuần tự). Ba thứ phá thứ tự *xử lý*:

1. **Nhiều consumer.** Message 1 tới consumer A, message 2 tới consumer B; B xong trước.
2. **Xử lý song song trong cùng ứng dụng**: Spring `concurrency` > 1 tạo nhiều consumer trên cùng queue, nên giống mục 1. Prefetch > 1 tự nó *không* phá thứ tự nếu chỉ một thread xử lý tuần tự.
3. **Requeue.** Docs nói message requeue sẽ về vị trí cũ nếu có thể; với nhiều consumer và ack đồng thời, nó có thể nằm gần đầu queue hơn. Trong lúc đó các message sau đã được xử lý.

Cần thứ tự xử lý chặt cho *toàn bộ* queue thì phải có đúng một consumer xử lý tuần tự. [Single active consumer](./appendix-a-glossary.md#single-active-consumer) (SAC, `x-single-active-consumer: true`, hỗ trợ trên classic và quorum queue) làm điều này mà vẫn có dự phòng: nhiều consumer đăng ký, broker chỉ giao cho một, consumer đó rời đi thì consumer kế tiếp được kích hoạt. Cái giá: throughput của queue bằng throughput của một consumer. SAC khác exclusive consumer (`exclusive=true` khi `basic.consume`): exclusive không có failover, và quorum queue không hỗ trợ exclusive consumer. Cần thứ tự **theo key** mà vẫn song song thì phải chia thành nhiều queue, mỗi queue một active consumer ([chương 14](./14-usecase-ordering-streams.md)).

### 5.2.5 Consumer timeout

Consumer nhận message rồi treo, ví dụ deadlock hoặc gọi API không có timeout, thì message nằm ở trạng thái unacked mãi: job không bao giờ được làm lại, và nó chiếm chỗ prefetch. (Ở các phiên bản trước, message unacked lâu trên quorum queue còn cản việc dọn log Raft; docs 4.3 cho biết cơ chế compaction mới đã xử lý chuyện này.) [Consumer timeout](./appendix-a-glossary.md#consumer-timeout) đặt trần cho thời gian từ lúc giao tới lúc ack. Mặc định là **30 phút**, cấu hình bằng `consumer_timeout` (mili giây, toàn node), policy `consumer-timeout` hoặc argument `x-consumer-timeout` (theo queue). Broker kiểm tra khoảng mỗi phút một lần, nên thời điểm cắt thực tế có thể trễ hơn giá trị cấu hình; giá trị dưới một phút không được hỗ trợ.

Từ **RabbitMQ 4.3**, timeout chỉ được thực thi trên quorum queue. Về hành vi khi hết hạn trên AMQP 0-9-1, hai nguồn chính thức đang nói khác nhau. Trang docs "Consumers" nói channel bị đóng với `PRECONDITION_FAILED`. Blog phát hành 4.3 nói broker gửi `basic.cancel` để huỷ *riêng* consumer đó và giữ channel. Trang quorum queue (4.3) ghi "consumer bị cancel hoặc channel bị đóng". Thiết kế an toàn là xử lý được *cả hai* (bắt cancel notification và tự mở lại channel), và kiểm tra trên đúng phiên bản bạn chạy. Theo trang "Consumers", khi channel bị đóng thì mọi message unacked trên channel đó đều được trả về queue.

Broker cũng chủ động gửi `basic.cancel` khi queue bị xoá hoặc node chứa queue chết. Client chính thức bật capability nhận thông báo này mặc định. Consumer phải xử lý nó (đăng ký lại sau khi queue sẵn sàng); nếu không, consumer "sống" nhưng không nhận gì.

## 5.3 Ví dụ thực tế

Bối cảnh: service tạo thumbnail ảnh. Queue `image.resize` nhận khoảng 50 job/giây, mỗi job 200 ms tới 5 giây tuỳ kích thước ảnh, trung bình đo được khoảng 0,4 giây. Chạy 6 pod, mỗi pod 4 CPU. Yêu cầu: job lớn không làm job nhỏ chờ lâu; pod chết thì job được làm lại.

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        acknowledge-mode: auto     # Spring: ack sau khi listener trả về (manual ack ở mức AMQP)
        prefetch: 1                # job dài, thời gian biến động → không giữ job ngồi chờ
        concurrency: 4             # 4 consumer mỗi pod = số core, xử lý ảnh là CPU-bound
        max-concurrency: 4
        default-requeue-rejected: false   # lỗi → dead-letter; YÊU CẦU queue có DLX, nếu không message bị bỏ (chương 6)
```

```java
@Bean
Queue imageResize() {
    return QueueBuilder.durable("image.resize")
        .quorum()
        .deadLetterExchange("image.resize.dlx")   // bắt buộc khi default-requeue-rejected=false
        // Job dài nhất ~5 s; 5 phút dư 60 lần nhưng vẫn phát hiện consumer treo
        // nhanh hơn mặc định 30 phút. Đặt bằng argument ở đây cho dễ đọc;
        // production nên đặt bằng policy consumer-timeout (chương 3).
        .withArgument("x-consumer-timeout", 300_000)
        .build();
}
```

Lý do thiết kế:

- **Prefetch 1**: t từ 200 ms tới 5 s, RTT cỡ 1 ms → ⌈RTT/t⌉ + 1 = 2 là đủ, và 1 chỉ mất khoảng 1 ms nhàn rỗi mỗi job (0,5% ở job ngắn nhất). Đổi lại, một job 5 giây không bao giờ chặn một job nhỏ đang nằm trong buffer của cùng consumer. Với prefetch mặc định 250 của Spring, một consumer có thể ôm 250 job trong khi pod khác rảnh.
- **Concurrency = số core**: xử lý ảnh là CPU-bound, nên thêm thread chỉ tăng context switch. 6 pod × 4 = 24 consumer.
- **Kiểm tra capacity**: số job đang xử lý trung bình = tốc độ đến × thời gian xử lý trung bình = 50 × 0,4 ≈ 20 < 24, dư khoảng 20%. Nếu thời gian trung bình vượt 0,48 giây thì backlog tăng không ngừng và phải thêm pod. Prefetch 1 chỉ giải quyết việc job nhỏ chờ *trong buffer consumer*; khi cả 24 consumer cùng bận job lớn thì job nhỏ vẫn xếp hàng trong queue. Muốn tránh cả điều đó thì tách thành hai queue theo kích thước ảnh.
- **Consumer timeout 5 phút**: đủ xa job dài nhất để không cắt nhầm, đủ gần để consumer treo trả job về queue trong vài phút. Giá trị mặc định 30 phút nghĩa là job nằm chết 30 phút trước khi được làm lại.
- **Không cần thứ tự** nên không dùng SAC: thumbnail của các ảnh độc lập.

## 5.4 Trade-off & so sánh

| Lựa chọn | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| `basic.get` (pull) | Một round-trip mỗi message | Test, công cụ quản trị, thao tác thủ công | Mọi consumer thật: throughput thấp, polling tốn tài nguyên | Cao |
| Prefetch 1 | Mỗi consumer giữ tối đa 1 unacked | Job dài, thời gian biến động; cần phân phối công bằng | Message nhỏ, nhanh: consumer chờ mạng giữa các message | Throughput thấp |
| Prefetch 100–300 | Nhiều message in-flight | Message nhanh, throughput là ưu tiên | Job dài: lệch phân phối, giữ việc ở consumer có thể chết | Bộ nhớ consumer |
| Prefetch 0 (không giới hạn) | Broker đẩy hết | Không có trường hợp production hợp lý | Consumer OOM, phân phối lệch hoàn toàn | Rất cao |
| Nhiều consumer + round-robin | Phân phối cho consumer còn chỗ | Throughput, chịu lỗi | Mất thứ tự xử lý | — |
| Single active consumer | Chỉ một consumer nhận, còn lại dự phòng | Thứ tự chặt toàn queue, có failover | Throughput = một consumer | — |
| Consumer priority | Ưu tiên consumer priority cao còn chỗ | Phân tầng worker theo chi phí/vị trí | Consumer priority thấp có thể không bao giờ nhận | — |

**Khuyến nghị.** Tính ⌈RTT/t⌉ + 1 với t là p50 thời gian xử lý. Nếu t dao động mạnh (p99 gấp hơn khoảng 10 lần p50) thì hạ về 1, chấp nhận mất một RTT mỗi message để không có job nào bị kẹt sau job dài. Nếu không, cộng dư phòng rồi đo lại. Mặc định 250 của Spring chỉ khớp khi RTT lớn hơn t hàng trăm lần, tức message xử lý trong vài µs tới vài chục µs. Chỉ dùng SAC khi thứ tự chặt là yêu cầu nghiệp vụ, không phải "cho chắc". Điều làm mình đổi ý: consumer gom lô để ghi DB. Khi đó prefetch phải lớn hơn kích thước lô, bất kể công thức.

## 5.5 Best practices

- **Đặt prefetch tường minh theo thời gian xử lý, không dựa vào mặc định.** Vì sao: mặc định 250 của Spring hợp với message nhanh và gây lệch phân phối với job dài. Khi không áp dụng: không có ngoại lệ về việc *đặt* (kể cả consume stream qua AMQP 0-9-1 cũng bắt buộc có prefetch), chỉ khác giá trị.
- **Concurrency theo tính chất công việc: CPU-bound ≈ số core, IO-bound có thể lớn hơn.** Vì sao: thread CPU-bound vượt số core chỉ thêm context switch; thread IO-bound phần lớn thời gian chờ. Khi không áp dụng: cần thứ tự → concurrency 1 trên queue đó.
- **Đặt consumer timeout theo queue, gần với thời gian xử lý tối đa thực tế.** Vì sao: mặc định 30 phút giữ job của consumer treo quá lâu; giá trị quá thấp cắt nhầm job hợp lệ. Khi không áp dụng: classic queue trên RabbitMQ 4.3, vì timeout không được thực thi ở đó; phải dùng timeout trong code consumer (timeout cho lời gọi ra ngoài, watchdog) hoặc chuyển sang quorum queue. Job thật sự dài hơn 30 phút: xem xét tách job hoặc workflow engine ([chương 10](./10-usecase-task-queue.md)).
- **Xử lý consumer cancel notification.** Vì sao: broker cancel consumer khi queue bị xoá, node chết hoặc (4.3) khi timeout; consumer không đăng ký lại sẽ ngồi im. Khi không áp dụng: dùng framework đã xử lý sẵn (Spring container tự khởi động lại consumer).
- **Đừng dùng `nack` + requeue để "nhường" message khi consumer bận.** Vì sao: message quay về queue có thể giao lại ngay cho chính consumer đó; ở 4.0–4.2 mỗi lần requeue trên quorum queue còn tính vào delivery limit (ở 4.3 `basic.nack` không còn bị tính). Hãy dùng prefetch để giới hạn tải. Khi không áp dụng: consumer đang tắt có kiểm soát (shutdown); trả các message đã prefetch về queue để consumer khác nhận là đúng.

## 5.6 Lỗi thường gặp trong production

- **Triệu chứng**: một pod CPU 100%, các pod khác gần như nhàn rỗi; queue có message ready ≈ 0 nhưng message unacked cao. **Nguyên nhân**: prefetch cao với job dài; consumer kết nối trước ôm phần lớn message. **Phát hiện**: unacked tập trung ở một consumer (tab Consumers trong management UI); `rabbitmq_queue_messages_unacked` cao so với số consumer. **Khắc phục**: giảm prefetch theo công thức mục 5.2.2.
- **Triệu chứng**: throughput thấp dù consumer CPU thấp, RTT tới broker vài ms. **Nguyên nhân**: prefetch 1 với message xử lý dưới 1 ms; consumer chờ mạng phần lớn thời gian. **Phát hiện**: consumer utilisation (tỷ lệ thời gian queue giao được ngay cho consumer) thấp trên management UI. **Khắc phục**: tăng prefetch lên ⌈RTT/t⌉ + 1 hoặc cao hơn.
- **Triệu chứng**: job dài bị xử lý hai lần; log có lỗi channel `PRECONDITION_FAILED` hoặc consumer bị cancel. **Nguyên nhân**: job vượt consumer timeout; broker trả message về queue và consumer khác nhận. **Phát hiện**: log broker về timeout; `redelivered=true`. **Khắc phục**: tăng timeout cho queue đó bằng policy; tách job; bảo đảm idempotency ([chương 4](./04-delivery-guarantees.md)).
- **Triệu chứng**: sau khi một node khởi động lại, một số consumer vẫn "connected" nhưng không nhận message nào. **Nguyên nhân**: broker đã gửi `basic.cancel` (queue ở node đó tạm không khả dụng) và client không đăng ký lại. **Phát hiện**: số consumer của queue = 0 trong khi ứng dụng báo đang chạy. **Khắc phục**: xử lý cancel notification; health check dựa trên số consumer.
- **Triệu chứng**: sự kiện cập nhật của cùng một thực thể được áp sai thứ tự (trạng thái cũ ghi đè trạng thái mới). **Nguyên nhân**: nhiều consumer hoặc concurrency > 1 trên một queue chứa sự kiện cần thứ tự. **Phát hiện**: đối soát; version thực thể đi lùi. **Khắc phục**: SAC, hoặc chia queue theo key ([chương 14](./14-usecase-ordering-streams.md)), hoặc version + bỏ cập nhật cũ hơn ở consumer.

## 5.7 Câu hỏi Senior/Architect

1. Suy ra công thức prefetch tối thiểu từ cơ chế cửa sổ. Nó sai khi nào? *Ý chính*: ⌈RTT/t⌉ + 1; sai khi t biến động mạnh hoặc consumer gom lô.
2. Vì sao prefetch cao gây phân phối không công bằng giữa consumer? *Ý chính*: broker giao cho consumer còn chỗ; consumer kết nối trước giữ đầy cửa sổ.
3. RabbitMQ diễn giải cờ `global` khác spec AMQP thế nào, và vì sao quorum queue không hỗ trợ global QoS? *Ý chính*: `global=false` theo consumer; giới hạn chung kênh đòi phối hợp giữa nhiều queue/leader.
4. Single active consumer khác exclusive consumer ở điểm nào? *Ý chính*: SAC có failover tự động; exclusive không; quorum không hỗ trợ exclusive.
5. Consumer timeout bảo vệ broker khỏi điều gì với quorum queue? *Ý chính*: message unacked giữ log Raft, đĩa tăng; job treo không bao giờ được làm lại.
6. Bạn có hai loại worker: on-premise rẻ và cloud đắt. Thiết kế tiêu thụ để cloud chỉ gánh phần tràn. *Ý chính*: consumer priority; prefetch hợp lý ở worker priority cao.

## Nguồn tham khảo

- RabbitMQ docs — Consumers: https://www.rabbitmq.com/docs/consumers
- RabbitMQ docs — Consumer Prefetch: https://www.rabbitmq.com/docs/consumer-prefetch
- RabbitMQ docs — Consumer Acknowledgements and Publisher Confirms: https://www.rabbitmq.com/docs/confirms
- RabbitMQ docs — Consumer Priorities: https://www.rabbitmq.com/docs/consumer-priority
- RabbitMQ docs — Consumer Cancel Notification: https://www.rabbitmq.com/docs/consumer-cancel
- RabbitMQ docs — Quorum Queues: https://www.rabbitmq.com/docs/quorum-queues
- RabbitMQ blog — RabbitMQ 4.3 release (2026-04-23): https://www.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release
- Spring AMQP reference — Message Listener Container Configuration: https://docs.spring.io/spring-amqp/reference/amqp/containerAttributes.html
- Spring Boot — Application properties: https://docs.spring.io/spring-boot/appendix/application-properties/index.html
