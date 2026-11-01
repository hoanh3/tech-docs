---
title: Ba loại queue — classic, quorum, stream
chapter: 3
status: final
updated: 2026-10-09
---

# 3. Ba loại queue — classic, quorum, stream

> **Tóm tắt** — RabbitMQ 4.x có ba loại queue với ba cách lưu trữ và nhân bản khác nhau. Luận điểm: từ 4.0 trở đi, [quorum queue](./appendix-a-glossary.md#quorum-queue) là mặc định đúng cho mọi dữ liệu không được phép mất. [Classic queue](./appendix-a-glossary.md#classic-queue) chỉ còn chỗ cho dữ liệu tạm thời hoặc chấp nhận mất. [Stream](./appendix-a-glossary.md#stream) không phải "queue nhanh hơn" mà là một mô hình tiêu thụ khác. Đọc xong, bạn chọn đúng loại queue cho một workload và giải thích được bạn đang trả giá gì cho lựa chọn đó.
>
> **Tiền đề** — [Chương 1](./01-broker-model.md), [Chương 2](./02-amqp-routing-model.md)
>
> **Câu hỏi chương này trả lời**
> - Classic queue không còn nhân bản từ 4.0 — điều đó có nghĩa gì khi một node chết?
> - Quorum queue dùng Raft thế nào, khi nào publisher nhận confirm, và chi phí của an toàn là gì?
> - Stream lưu và giao message ra sao, khác queue ở điểm nào?
> - Argument, policy và operator policy tương tác thế nào?

## 3.1 Khái niệm & bài toán gốc

Một queue chỉ nằm trên một node gặp hai rủi ro. Node chết thì queue không dùng được cho tới khi node sống lại. Đĩa node hỏng thì message mất vĩnh viễn. Đánh dấu [durable/persistent](./appendix-a-glossary.md#durable--persistent) chỉ bảo đảm message còn nguyên khi *chính node đó* khởi động lại với đĩa còn tốt. Nó không rút ngắn thời gian queue không dùng được, và không tạo bản sao ở node khác.

Lịch sử RabbitMQ có hai lời giải cho bài toán nhân bản. Lời giải đầu là **classic mirrored queue**: một master và các mirror sao chép bằng một giao thức riêng. Mirrored queue bị công bố deprecated từ 21/08/2021 và **bị loại bỏ ở RabbitMQ 4.0**. Từ 4.0, classic queue *không có nhân bản*; policy mirroring cũ không còn tác dụng. Lời giải thay thế là **quorum queue**, dựa trên [Raft](./appendix-a-glossary.md#raft), thuật toán đồng thuận mà hành vi khi mất node hay mạng chia cắt đã được đặc tả rõ, khác với giao thức tự viết của mirroring.

Bài toán thứ hai khác hẳn: có những consumer cần *đọc lại* message, hoặc rất nhiều consumer cần cùng một luồng dữ liệu. Với mô hình queue, mỗi consumer độc lập cần một queue riêng và mỗi queue giữ bản riêng. Stream, có từ RabbitMQ 3.9, giải bằng mô hình log ([chương 1](./01-broker-model.md)): ghi một lần, nhiều consumer đọc theo offset của riêng mình.

## 3.2 Cơ chế hoạt động

### 3.2.1 Thuộc tính chung, argument và policy

Mọi queue có vài thuộc tính khai báo: `durable` (sống sót qua restart), `exclusive` (chỉ connection khai báo được dùng, xoá khi connection đóng), `auto-delete` (xoá khi consumer cuối cùng rời đi). Loại queue chọn bằng [argument](./appendix-a-glossary.md#queue-argument) `x-queue-type` = `classic` | `quorum` | `stream`.

Có hai cách cấu hình hành vi: argument (`x-...`, cố định lúc khai báo, muốn đổi phải xoá queue) và [policy](./appendix-a-glossary.md#policy) (áp theo pattern tên queue, đổi được lúc chạy). Operator policy là lớp thứ ba, do người vận hành đặt để giới hạn. Quan hệ giữa ba lớp theo docs policies: khi argument và policy cùng đặt một key, **argument thắng** (ví dụ `alternate-exchange`, chương 2). Operator policy đặt trần cho các giới hạn dạng số (max-length, message-ttl, delivery-limit…); khi xung đột, broker lấy giá trị **chặt hơn**. Hệ quả thực dụng: thuộc tính bạn có thể muốn đổi về sau (TTL, DLX, length limit) nên đặt bằng policy, vì một khi đã đặt bằng argument thì policy không đổi được nó nữa. Chỉ loại queue và những thuộc tính ứng dụng phụ thuộc vào (ví dụ `x-single-active-consumer`) mới nên là argument.

### 3.2.2 Classic queue (v2)

Classic queue lưu trên một node. RabbitMQ 4.0 bỏ phiên bản lưu trữ v1, nên chỉ còn CQv2 (CQv2 xuất hiện từ 3.10). CQv2 có hai chỗ lưu: message nhỏ hơn 4096 byte (tính cả header) được lưu ngay trong store của queue; message lớn hơn đi vào message store dùng chung của vhost, nơi một message được lưu một lần và các queue giữ tham chiếu. Chế độ `x-queue-mode=lazy` bị bỏ qua từ 3.12, vì từ đó classic queue đã tự động hoạt động theo kiểu đẩy ra đĩa sớm.

Hệ quả của việc không nhân bản: classic queue durable mất *khả dụng* khi node của nó chết, và mất *dữ liệu* nếu đĩa node đó mất. Đổi lại, nó rẻ nhất: không có vòng đồng thuận, latency ghi thấp, hỗ trợ đủ tính năng cũ (exclusive, non-durable, priority 255 mức).

### 3.2.3 Quorum queue

Mỗi quorum queue là một nhóm Raft riêng: một **leader** nhận mọi thao tác, các **follower** sao chép log. Mặc định nhóm có 3 thành viên (`x-quorum-initial-group-size`), mỗi thành viên trên một node khác nhau. Một thao tác (enqueue, ack…) được commit khi **đa số** thành viên đã ghi vào log. Với 3 replica, quorum queue chịu được mất 1 node; với 5 replica, chịu được mất 2.

```mermaid
sequenceDiagram
  participant P as publisher
  participant L as leader (node A)
  participant F1 as follower (node B)
  participant F2 as follower (node C)
  P->>L: basic.publish (confirm mode)
  L->>L: ghi WAL
  par sao chép
    L->>F1: append entry
    L->>F2: append entry
  end
  F1-->>L: ok (đã ghi)
  Note over L: đa số = 2/3 → commit
  L-->>P: basic.ack (confirm)
  F2-->>L: ok (muộn hơn, không chặn)
```

Lưu trữ gồm một WAL (write-ahead log) dùng chung cho mọi quorum queue trên node, sau đó được xả ra segment file riêng cho từng queue. Theo docs, WAL mặc định giới hạn 512 MiB và segment 64 MB. Docs 4.x nói quorum queue **không** giữ message trong bộ nhớ như kiểu cũ: message nằm trên log đĩa và được đọc lại khi giao.

Ba hệ quả đáng nhớ:

1. **Mọi message trong quorum queue đều được ghi đĩa và nhân bản**, kể cả message đánh dấu transient. Không có chế độ "nhanh nhưng không an toàn" trong quorum queue.
2. **Latency ghi = latency của replica chậm thứ hai** trong nhóm ba, vì commit cần đa số. Mạng giữa các node càng xa, latency càng cao. Đây là lý do cluster nên nằm trong một mạng LAN ([chương 8](./08-clustering-ha.md)).
3. **Thêm replica không tăng throughput.** Leader vẫn xử lý mọi thao tác, follower chỉ sao chép, nên replica nhiều hơn nghĩa là nhiều việc sao chép hơn. Docs cho biết hiệu năng giảm khi vượt 5 replica và không khuyến khích đặt quorum queue trên hơn 7 node.

**Poison message và delivery limit.** Một message làm consumer crash sẽ bị giao lại mãi, gọi là [poison message](./appendix-a-glossary.md#poison-message). Quorum queue đếm số lần giao qua header `x-delivery-count` (có từ 3.8). Từ 4.0, [delivery limit](./appendix-a-glossary.md#delivery-limit) mặc định là **20** (trước đó không giới hạn): vượt ngưỡng, message bị dead-letter (nếu có DLX) hoặc bỏ. RabbitMQ 4.3 đổi ngữ nghĩa: chỉ những lần giao được coi là *thất bại* mới tăng delivery count. Theo docs quorum queue 4.3: `basic.reject` tăng, client crash hoặc mất kết nối tăng, nhưng `basic.nack` (kể cả kèm requeue) không tăng. Header mới `x-acquired-count` đếm mọi lần message được giao. Hệ quả ngược cần chú ý: trên 4.3, consumer trả message bằng `basic.nack` + requeue có thể không bao giờ chạm delivery limit, nên limit không còn chặn được poison message theo cách đó; hãy kiểm tra client/framework của bạn trả lỗi bằng nack hay reject. Muốn có giới hạn, hãy reject *không* requeue để message đi vào DLX ([dead letter exchange](./appendix-a-glossary.md#dead-letter-exchange), chương 6), hoặc tự đếm theo `x-acquired-count` ở consumer. Chi tiết loại sự kiện nào được tính là thất bại: xem docs quorum queue của 4.3.

**Priority.** Quorum queue hỗ trợ priority từ 4.0, với hai mức (0–4 là thường, lớn hơn 4 là cao). RabbitMQ 4.3 đổi thành **32 mức strict** (0–31), luôn bật, mặc định 4, bỏ qua `x-max-priority`. Chi tiết và rủi ro starvation ở [chương 10](./10-usecase-task-queue.md).

**Những gì quorum queue không hỗ trợ** (docs 4.x): queue non-durable, exclusive queue, global QoS (prefetch theo channel), queue tên do server sinh, exclusive consumer (thay bằng [single active consumer](./appendix-a-glossary.md#single-active-consumer)). Quorum queue cũng không được thiết kế cho queue tạo/xoá liên tục với vòng đời ngắn: mỗi lần tạo là khởi tạo một nhóm Raft trên nhiều node và ghi metadata qua Khepri, đắt hơn nhiều so với một process classic.

### 3.2.4 Stream

Stream là log append-only, nhân bản sang các replica. Message được ghi vào **segment file**, mặc định 500 MB mỗi segment (`x-stream-max-segment-size-bytes`). Retention cấu hình bằng `x-max-age` (thời gian) hoặc `x-max-length-bytes` (kích thước); broker xoá *cả segment* cũ nhất khi vượt ngưỡng, nên retention có độ hạt bằng một segment.

Tiêu thụ stream **không phá huỷ**: consumer chỉ định offset bắt đầu (đầu, cuối, một offset cụ thể hoặc một thời điểm) và đọc tiếp. Nhiều consumer đọc độc lập mà không nhân bản dữ liệu. Có hai cách đọc stream:

- **Qua AMQP 0-9-1** như một queue: bắt buộc prefetch theo từng consumer, manual ack (ack đóng vai trò cấp thêm credit, không xoá gì), và argument `x-stream-offset`. Dễ dùng nhưng chậm hơn.
- **Qua stream protocol** (cổng 5552, TLS 5551) với client chuyên dụng (chính thức có Java, Go, .NET, Rust, Python). Docs khuyến nghị cách này cho throughput tốt nhất. Một số tính năng chỉ có qua protocol này: deduplication phía publisher, super stream, single active consumer cho stream, offset tracking phía server.

Điểm khác căn bản với queue: **stream không chia việc**. Hai consumer cùng đọc một stream đều nhận *mọi* message. Muốn nhiều worker chia tải thì phải dùng super stream + single active consumer (chương 14). Vì vậy thay một work queue bằng stream "cho nhanh" sẽ làm mọi worker xử lý trùng.

Stream không có log compaction và không có tiered storage, nên dung lượng bị giới hạn bởi đĩa cục bộ. So sánh đầy đủ với Kafka ở [chương 14](./14-usecase-ordering-streams.md).

## 3.3 Ví dụ thực tế

Bối cảnh: một ngân hàng số có ba luồng message trên cùng cluster 3 node.

1. **Lệnh chuyển tiền** (~150/giây, không được mất, mỗi lệnh xử lý đúng một lần ở mức nghiệp vụ).
2. **Thông báo realtime tới app đang mở** (~5.000/giây, mất vài message khi node chết là chấp nhận được, vô nghĩa sau 30 giây).
3. **Nhật ký giao dịch cho fraud detection và audit** (~150/giây, giữ 30 ngày, ba hệ thống cùng đọc, cần đọc lại khi model fraud thay đổi).

```java
@Configuration
class BankQueues {

    // (1) Không được mất → quorum. Delivery limit viết bằng argument để ví dụ tự chứa;
    // production nên đặt delivery-limit và DLX bằng policy (mục 3.5, chương 6),
    // vì argument đã đặt thì policy không đổi được nữa.
    @Bean
    Queue transferCommands() {
        return QueueBuilder.durable("transfer.commands")
            .quorum()
            .deliveryLimit(5)
            .build();
    }

    // (2) Tạm thời, mất được → classic, exclusive + auto-delete theo phiên của gateway.
    // Không durable vì sau restart message đã vô nghĩa.
    @Bean
    Queue pushNotifications() {
        return QueueBuilder.nonDurable("push.gateway-" + instanceId())
            .exclusive()
            .autoDelete()
            .ttl(30_000)
            .build();
    }

    // (3) Đọc lại, nhiều consumer → stream, giữ 30 ngày.
    @Bean
    Queue transactionLog() {
        return QueueBuilder.durable("transactions.log")
            .stream()
            .withArgument("x-max-age", "30D")
            .withArgument("x-stream-max-segment-size-bytes", 100_000_000)
            .build();
    }

    private static String instanceId() {
        return System.getenv().getOrDefault("HOSTNAME", "local");
    }
}
```

Lý do thiết kế:

- **Lệnh chuyển tiền** dùng quorum vì mất một lệnh là sự cố nghiệp vụ. Delivery limit 5 thay vì 20: một lệnh chuyển tiền lỗi 5 lần liên tiếp gần như chắc là lỗi dữ liệu, giữ nó quay vòng thêm 15 lần chỉ làm trễ các lệnh khác.
- **Thông báo** dùng classic non-durable vì quorum queue không cho non-durable và exclusive. Thêm vào đó, nhân bản 5.000 message/giây để rồi bỏ sau 30 giây là trả chi phí Raft cho dữ liệu không đáng giữ.
- **Nhật ký** dùng stream vì ba hệ thống đọc cùng dữ liệu. Ba quorum queue sẽ ghi 3 bản × 3 replica; một stream ghi 1 bản × 3 replica và mỗi hệ thống giữ offset riêng. Segment 100 MB thay vì 500 MB: với message cỡ 1 KB, 150 msg/s ≈ 13 GB/ngày, nên segment 500 MB đầy sau chưa tới một giờ và mặc định cũng đủ dùng. Giảm segment chỉ đáng khi stream ghi rất chậm, vì retention xoá theo cả segment, nên phần vượt retention có thể tới một segment × số replica.

## 3.4 Trade-off & so sánh

| Loại queue | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Classic (CQv2) | Một node, không nhân bản | Dữ liệu tạm, chấp nhận mất; queue exclusive/auto-delete theo phiên; latency thấp nhất | Node chết = queue không dùng được; đĩa mất = message mất | Thấp |
| Quorum | Raft, commit khi đa số đã ghi | Mọi dữ liệu không được mất; cần poison-message handling sẵn có | Throughput mỗi queue thấp hơn classic; không hỗ trợ exclusive/non-durable/global QoS; queue vòng đời ngắn | Trung bình: theo dõi replica, đĩa cho WAL |
| Stream | Log nhân bản, segment, đọc theo offset | Replay; nhiều consumer đọc cùng dữ liệu; backlog lớn | Không chia việc giữa consumer (mọi consumer nhận mọi message); không trạng thái per-message (không DLX, không requeue); không compaction | Trung bình: retention, đĩa |
| Classic mirrored (đã bỏ ở 4.0) | Master + mirror, giao thức riêng | — (chỉ còn ý nghĩa lịch sử) | Mất dữ liệu/treo khi mạng chập chờn | — |

**Khuyến nghị.** Đặt **quorum** làm mặc định cho mọi queue mang dữ liệu nghiệp vụ. Chỉ dùng **classic** khi queue vốn sống theo một phiên (exclusive, reply queue, cache invalidation tạm thời) hoặc dữ liệu thật sự vô giá trị sau khi node chết. Chỉ dùng **stream** khi có nhu cầu đọc lại hoặc fan-out tới nhiều nhóm đọc. Điều làm mình đổi ý: workload cần latency cực thấp và throughput rất cao trên dữ liệu tạm. Lúc đó classic thắng vì mỗi message chỉ ghi trên một node, không chờ follower xác nhận, nhưng phải ghi rõ trong thiết kế là chấp nhận mất message.

## 3.5 Best practices

- **Khai báo `x-queue-type` tường minh cho mọi queue.** Vì sao: mặc định của cluster có thể khác nhau (ví dụ Amazon MQ mặc định quorum trên 4.x), và khai báo lại một queue với loại khác gây lỗi `inequivalent arg`. Khi không áp dụng: không có, vì khai báo tường minh không tốn gì, còn bỏ trống thì loại queue phụ thuộc cấu hình của cluster đích.
- **Đặt TTL, DLX, length limit, delivery limit bằng policy, không bằng argument.** Vì sao: argument cố định suốt vòng đời queue và thắng policy khi cùng key, nên đặt bằng argument là tự khoá; policy đổi được lúc chạy. Khi không áp dụng: thuộc tính là một phần của hợp đồng mà ứng dụng phụ thuộc vào, ví dụ `x-single-active-consumer`.
- **Đặt delivery limit có chủ đích cho quorum queue.** Vì sao: mặc định 20 có thể quá cao (poison message quay vòng lâu) hoặc quá thấp với job hay lỗi tạm thời; lên 4.3 ngữ nghĩa đếm đổi. Khi không áp dụng: queue có retry topology riêng ở phía client ([chương 6](./06-failure-handling-dlx.md)).
- **Không dùng quorum queue cho queue vòng đời ngắn tạo/xoá liên tục.** Vì sao: mỗi quorum queue là một nhóm Raft phải được tạo và phân bổ trên nhiều node; docs nói rõ nó không thiết kế cho churn. Khi không áp dụng: queue tạo động nhưng sống lâu (ví dụ mỗi tenant một queue tồn tại nhiều tháng).

## 3.6 Lỗi thường gặp trong production

- **Triệu chứng**: sau khi nâng cấp lên 4.0+, một node chết làm nhiều queue "biến mất" khỏi khả năng dùng, dù trước đó vẫn chịu được. **Nguyên nhân**: các queue đó là classic mirrored; mirroring đã bị bỏ nên chúng thành classic một replica. **Phát hiện**: `rabbitmq-diagnostics list_deprecated_features` trước khi nâng cấp; liệt kê queue theo loại. **Khắc phục**: chuyển sang quorum queue (cần khai báo queue mới và di chuyển message, ví dụ bằng shovel).
- **Triệu chứng**: một số message bị bỏ hoặc vào DLQ dù consumer không báo lỗi gì đặc biệt. **Nguyên nhân**: chạm delivery limit mặc định 20 trên quorum queue ở 4.0–4.2, nơi mỗi lần requeue đều bị đếm; ví dụ consumer nack-requeue khi tạm quá tải. **Phát hiện**: header `x-delivery-count` cao; message trong DLQ có `x-death` reason `delivery_limit`. **Khắc phục**: không dùng requeue làm cơ chế backpressure; đặt delivery limit có chủ đích; xem xét nâng lên 4.3.
- **Triệu chứng**: latency publish p99 của quorum queue cao bất thường. **Nguyên nhân**: một replica nằm trên node có đĩa chậm hoặc mạng xa; commit chờ đa số. **Phát hiện**: so sánh `rabbitmq_raft_commit_index` và `rabbitmq_raft_last_written_index` giữa các node; latency đĩa. **Khắc phục**: đặt node trên cùng LAN, đĩa SSD; kiểm tra phân bố leader.
- **Triệu chứng**: đĩa node đầy dần dù đã đặt retention cho stream. **Nguyên nhân**: retention xoá theo segment; segment lớn với tốc độ ghi thấp nghĩa là segment cũ chưa "đầy" và chưa bị xoá. **Phát hiện**: dung lượng thư mục stream so với kích thước retention mong đợi. **Khắc phục**: giảm `x-stream-max-segment-size-bytes` cho stream ghi chậm.

## 3.7 Câu hỏi Senior/Architect

1. Vì sao thêm replica cho quorum queue không tăng throughput? *Ý chính*: leader xử lý mọi thao tác; commit cần đa số; nhiều replica hơn thì nhiều sao chép hơn.
2. Quorum queue với 3 replica, mất 2 node thì sao? Với 4 replica? *Ý chính*: mất đa số → không commit được; 4 replica chịu lỗi như 3 (đa số là 3).
3. Một đội muốn dùng classic queue "vì nhanh hơn". Hỏi họ những câu gì trước khi đồng ý? *Ý chính*: dữ liệu có được phép mất; queue có vòng đời theo phiên không; node chết thì hệ thống phản ứng ra sao.
4. Vì sao stream không hỗ trợ dead-lettering từng message? *Ý chính*: không có trạng thái per-message; consume không phá huỷ; lỗi xử lý là trách nhiệm của consumer (bỏ qua hoặc ghi sang chỗ khác).
5. Policy và argument xung đột thì giá trị nào thắng? Vì sao thiết kế như vậy hợp lý cho người vận hành? *Ý chính*: argument thắng policy; operator policy đặt trần, giá trị số lấy giá trị chặt hơn; người vận hành luôn đặt được trần mà ứng dụng không vượt qua được.
6. Nâng cấp từ 4.2 lên 4.3 ảnh hưởng gì tới logic xử lý poison message? *Ý chính*: delivery count chỉ đếm thất bại; `x-acquired-count`; consumer dùng nack-requeue sẽ không còn chạm limit.

## Nguồn tham khảo

- RabbitMQ docs — Classic Queues: https://www.rabbitmq.com/docs/classic-queues
- RabbitMQ docs — Quorum Queues: https://www.rabbitmq.com/docs/quorum-queues
- RabbitMQ blog — Quorum queues in 4.0 (2024-08-28): https://www.rabbitmq.com/blog/2024/08/28/quorum-queues-in-4.0
- RabbitMQ blog — 4.0 deprecation announcements (2021-08-21): https://www.rabbitmq.com/blog/2021/08/21/4.0-deprecation-announcements
- RabbitMQ blog — RabbitMQ 4.3 release (2026-04-23): https://www.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release
- RabbitMQ docs — Streams: https://www.rabbitmq.com/docs/streams
- RabbitMQ docs — Stream plugin: https://www.rabbitmq.com/docs/stream
- RabbitMQ docs — Stream core vs plugin comparison: https://www.rabbitmq.com/docs/stream-core-plugin-comparison
- RabbitMQ 3.9 streams release discussion #3228: https://github.com/rabbitmq/rabbitmq-server/discussions/3228
- RabbitMQ docs — Policies: https://www.rabbitmq.com/docs/policies
- RabbitMQ docs — Memory use: https://www.rabbitmq.com/docs/memory-use
