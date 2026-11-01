---
title: Flow control & giới hạn tài nguyên
chapter: 7
status: final
updated: 2026-10-09
---

# 7. Flow control & giới hạn tài nguyên

> **Tóm tắt** — Khi producer nhanh hơn consumer, RabbitMQ phản ứng ở nhiều tầng: [credit-based flow control](./appendix-a-glossary.md#flow-control) bên trong node, [resource alarm](./appendix-a-glossary.md#resource-alarm) chặn publish toàn cluster, và các giới hạn do bạn đặt cho từng queue. Luận điểm: RabbitMQ không phải nơi giữ backlog dài hạn. Backlog càng lớn thì hệ thống càng tốn (đĩa, thời gian khôi phục, và với classic queue là cả bộ nhớ), cho tới khi broker chặn publisher. Muốn tránh, [backpressure](./appendix-a-glossary.md#backpressure) phải được thiết kế từ đầu. Đọc xong, bạn biết khi nào broker sẽ chặn ứng dụng của mình, và cách để hệ thống chậm lại có kiểm soát thay vì đứng hình.
>
> **Tiền đề** — [Chương 3](./03-queue-types.md), [Chương 5](./05-consumer-flow.md), [Chương 6](./06-failure-handling-dlx.md)
>
> **Câu hỏi chương này trả lời**
> - Trạng thái `flow` của một connection nghĩa là gì?
> - Vì sao một node đầy đĩa có thể chặn publisher trên mọi node?
> - Connection, channel, queue tốn tài nguyên ra sao, và message lớn gây hại thế nào?
> - Publisher nên phản ứng thế nào khi bị chặn?

## 7.1 Khái niệm & bài toán gốc

Hệ thống có ba tốc độ: tốc độ publish, tốc độ broker ghi/nhân bản, và tốc độ consume. Khi publish vượt consume trong thời gian dài, chênh lệch phải nằm ở đâu đó. Nếu broker nhận vô điều kiện, nó cạn bộ nhớ hoặc đĩa rồi bị hệ điều hành dừng: message không persistent mất, và node không phục vụ được cho tới khi khôi phục xong backlog trên đĩa. Nếu broker từ chối, publisher phải quyết định làm gì với dữ liệu.

Queue tồn tại để hấp thụ *đỉnh tải* ngắn hạn ([load leveling](./appendix-a-glossary.md#load-leveling), chương 1). Nó không được thiết kế để hấp thụ *chênh lệch tốc độ kéo dài*. Với mô hình queue, chi phí tăng theo backlog (chương 1, mục 1.2.1): message ready phải được lưu, đánh chỉ mục, và đọc lại khi node khởi động. Backlog hàng chục triệu message nghĩa là đĩa lớn, nhân bản chậm, và mỗi lần node khởi động phải khôi phục toàn bộ chỉ mục của backlog. Tổng chi phí tăng theo backlog; đó là lý do backlog phải có trần. Khi consumer rốt cuộc theo kịp, họ còn phải xử lý dữ liệu đã cũ.

## 7.2 Cơ chế hoạt động

### 7.2.1 Credit-based flow control

Một message publish đi qua một chuỗi Erlang process: process đọc socket của connection → process channel → process queue (với classic queue, message lớn còn đi qua message store của vhost, chương 3). Mỗi process chỉ được gửi cho process phía sau khi còn **credit**. Phía sau xử lý xong một số message thì cấp thêm credit cho phía trước. Nếu một queue chậm, nó ngừng cấp credit, channel phía trước dừng, process đọc socket dừng đọc, và TCP buffer đầy làm publisher chậm lại một cách tự nhiên.

Connection ở trạng thái này hiện là **`flow`** trong management UI. Với publisher, nó trông như mạng chậm đi chứ không có lỗi nào. Trạng thái `flow` lúc bật lúc tắt là bình thường khi tải cao; `flow` kéo dài nghĩa là có một queue hoặc đĩa là nút cổ chai. Bài blog 2015 của RabbitMQ (bản 3.5.5) mô tả tham số `credit_flow_default_credit` điều khiển lượng credit này; giá trị mặc định ở 4.x không được công bố rõ, và trong vận hành thông thường không có lý do để chỉnh.

Hệ quả thiết kế: **flow control chặn cả connection**. Nếu cùng một connection vừa publish vừa consume, consume cũng bị ảnh hưởng: ack của consumer là frame đi từ client lên qua cùng socket, nên khi process đọc socket dừng đọc, ack nằm chờ trong TCP buffer, message unacked không được giải phóng và prefetch không được nạp lại. Vì vậy docs khuyến nghị tách connection publish và consume. Tệ nhất là consumer không ack kịp đúng lúc chính consumer đó là thứ giải toả tải.

### 7.2.2 Memory alarm và disk alarm

Flow control xử lý nút cổ chai cục bộ. Khi *cả node* cạn tài nguyên, RabbitMQ dùng alarm:

- **Memory alarm**: bộ nhớ dùng vượt [memory high watermark](./appendix-a-glossary.md#memory-high-watermark). Mặc định `vm_memory_high_watermark.relative = 0.6`, tức 60% RAM phát hiện được. Docs khuyến nghị dạng tuyệt đối (`vm_memory_high_watermark.absolute`) trong container/Kubernetes, vì RAM "phát hiện được" trong container có thể không phản ánh giới hạn cgroup. Checklist production gợi ý khoảng 0.4–0.7 và chừa ít nhất 256 MiB cho hệ điều hành.
- **Disk alarm**: dung lượng trống dưới `disk_free_limit`. Mặc định **50 MB**, chỉ đủ cho môi trường phát triển. Docs khuyến nghị đặt xấp xỉ mức memory watermark hoặc bằng RAM, ví dụ `disk_free_limit.absolute = 4G` cho máy 4 GB. Lý do: khi bộ nhớ căng, message bị đẩy xuống đĩa, nên đĩa phải đủ chỗ cho lượng dữ liệu đang nằm trong RAM.

Điều quan trọng nhất: **alarm có hiệu lực toàn cluster**. Một node vượt ngưỡng thì *mọi* node chặn các connection đang publish. Broker ngừng đọc socket của chúng, còn connection chỉ consume không bị ảnh hưởng. Lý do thiết kế: publisher ở node A có thể đang ghi vào queue có replica ở node B đang đầy; chặn cục bộ ở B không đủ để bảo vệ B. Hệ quả: một node cấu hình sai đĩa có thể làm đứng toàn bộ publisher của cluster.

Client hỗ trợ extension `connection.blocked` sẽ được thông báo khi bị chặn và khi được gỡ (`connection.unblocked`). Java client đăng ký bằng `Connection.addBlockedListener`. Management UI phân biệt `blocking` (connection chưa publish nhưng sẽ bị chặn nếu publish) và `blocked` (đã bị dừng).

```mermaid
flowchart TB
  N1[node 1: disk free < limit] -->|disk alarm| CL{{cluster}}
  CL -->|chặn đọc socket| PA[publisher trên node 1]
  CL -->|chặn đọc socket| PB[publisher trên node 2]
  CL -->|chặn đọc socket| PC[publisher trên node 3]
  CL -.không ảnh hưởng.-> CO[connection chỉ consume]
```

### 7.2.3 Chi phí tài nguyên của connection, channel, queue

Mỗi connection tốn file descriptor, TCP buffer và vài Erlang process; mỗi channel và mỗi queue là thêm process. Docs không công bố con số byte chính thức cho mỗi đối tượng, và mình không đưa ra con số nào. Hãy đo trên tải của bạn. Hai điều docs có nói: buffer TCP lớn hơn làm mỗi connection tốn nhiều RAM hơn, và từ 4.1 buffer tự điều chỉnh theo tải nên việc tinh chỉnh tay bớt quan trọng. Với số connection rất lớn (IoT, [chương 13](./13-usecase-iot-multiprotocol.md)), chi phí mỗi connection mới là yếu tố quyết định capacity.

**Connection churn** (mở/đóng liên tục) tốn hơn số connection ổn định: mỗi lần mở là bắt tay TCP/TLS/AMQP, xác thực và tạo process. Ứng dụng serverless hoặc script mở connection cho mỗi request là nguồn churn điển hình. Chương 2 có ngưỡng cho *channel* churn: liên tục trên khoảng 100/giây là bất thường. Docs không đưa ngưỡng riêng cho connection churn, nhưng mỗi connection mở ra còn tốn thêm bắt tay TCP/TLS và xác thực, nên đắt hơn một channel.

### 7.2.4 Message lớn

`max_message_size` mặc định 16 MiB, tối đa cho phép 512 MiB; message lớn hơn gây channel exception. Tổng byte ghi đĩa và nhân bản của một message lớn bằng của nhiều message nhỏ cùng tổng dung lượng, nên khác biệt không nằm ở đó. Khác biệt là message phải được lắp lại trọn vẹn trong bộ nhớ trước khi vào queue: một message 5 MB là một khối bộ nhớ 5 MB không chia nhỏ được. Vài chục message như vậy đến cùng lúc làm bộ nhớ nhảy bậc lớn và khó dự đoán, đủ để chạm watermark đột ngột. Với quorum queue, khối đó còn đi qua WAL (write-ahead log, chương 3) trên mọi replica. Lời giải chuẩn là [claim-check](./appendix-a-glossary.md#claim-check): lưu payload ở object storage, message chỉ mang tham chiếu và metadata.

### 7.2.5 Backpressure chủ động bằng length limit

Alarm là cơ chế tự vệ cuối cùng và chặn *toàn cluster*. Một công cụ chính xác hơn là đặt giới hạn cho *từng queue* với overflow `reject-publish` (ngữ nghĩa ở chương 6, mục 6.2.3). Khi queue đầy, chỉ publisher của queue đó nhận `basic.nack`, còn các luồng khác vẫn chạy. Muốn vậy publisher phải bật confirm (chương 4) để thấy nack. Nhờ đó áp lực được đẩy về đúng nguồn gây ra nó.

Lưu ý: length limit chỉ đếm message *ready*. Message đã giao nhưng chưa ack (tối đa prefetch × số consumer) nằm ngoài giới hạn, nên phải cộng phần này khi tính dung lượng.

Các lựa chọn còn lại: `reject-publish-dlx` giống `reject-publish` nhưng message bị từ chối được dead-letter (chương 6); `drop-head` bỏ message cũ nhất (chỉ hợp với dữ liệu mà bản mới làm bản cũ vô nghĩa, như vị trí GPS mới nhất), và không giới hạn (để alarm xử lý, kéo cả cluster xuống).

## 7.3 Ví dụ thực tế

Bối cảnh: hệ thống thu thập sự kiện click từ ứng dụng di động, bình thường 3.000 sự kiện/giây, đỉnh khuyến mãi 20.000 sự kiện/giây trong khoảng 15 phút. Consumer ghi vào kho dữ liệu với tốc độ tối đa khoảng 8.000/giây. Cluster 3 node, mỗi node 16 GB RAM, đĩa 200 GB. Yêu cầu: luồng đơn hàng chạy chung cluster tuyệt đối không bị ảnh hưởng.

Tính toán: trong 15 phút đỉnh, chênh lệch (20.000 − 8.000) × 900 ≈ 10,8 triệu sự kiện. Với khoảng 1 KB mỗi sự kiện, khoảng 11 GB. Mức này đĩa hấp thụ được, nhưng nếu đỉnh kéo dài hơn hoặc consumer chậm hơn, queue click sẽ ăn hết đĩa, kích hoạt disk alarm, và **luồng đơn hàng cũng bị chặn** theo mục 7.2.2.

```ini
# rabbitmq.conf — giới hạn node: tường minh thay vì mặc định
vm_memory_high_watermark.absolute = 9GB
disk_free_limit.absolute = 16GB
```

```bash
# Giới hạn riêng cho queue click: ~12 GB (≈ 10,8 triệu sự kiện của một đỉnh 15 phút + biên),
# giới hạn theo byte vì thứ khan hiếm là đĩa. Mỗi queue chỉ nhận MỘT policy: nếu queue đã có
# policy DLX/delivery-limit (chương 6) thì gộp các key vào cùng definition này.
rabbitmqctl set_policy click-limit '^events\.click$' \
  '{"max-length-bytes": 12000000000, "overflow": "reject-publish"}' \
  --apply-to queues --priority 10
```

```java
// Publisher click (Spring AMQP, publisher-confirm-type: correlated).
// Đơn hàng dùng CachingConnectionFactory riêng → không chịu flow control của luồng click.
@Component
class ClickPublisher {
    private final RabbitTemplate rabbit;
    private final Semaphore inFlight = new Semaphore(5_000);   // trần message chờ confirm
    private final AtomicLong dropped = new AtomicLong();

    ClickPublisher(RabbitTemplate clickTemplate) { this.rabbit = clickTemplate; }

    void publish(ClickEvent e) {
        if (!inFlight.tryAcquire()) {        // broker chậm/bị chặn → bỏ mẫu thay vì phình bộ nhớ
            dropped.incrementAndGet();
            return;
        }
        CorrelationData cd = new CorrelationData();
        cd.getFuture().whenComplete((confirm, ex) -> {
            inFlight.release();
            if (ex != null || !confirm.ack()) {
                dropped.incrementAndGet();   // nack do reject-publish: queue click đã đầy
            }
        });
        rabbit.convertAndSend("events", "click", e, cd);
    }

    @EventListener
    void onBlocked(ConnectionBlockedEvent ev) { /* metric: broker đang chặn publish */ }

    @EventListener
    void onUnblocked(ConnectionUnblockedEvent ev) { /* metric: đã gỡ chặn */ }
}
```

Lý do thiết kế:

- **Disk limit 16 GB thay vì 50 MB**: theo docs, đặt xấp xỉ RAM; còn có lý do riêng: đủ chỗ để node tiếp tục xả bộ nhớ xuống đĩa khi alarm sắp xảy ra.
- **Length limit ~12 GB + `reject-publish` cho riêng queue click**: chặn ở queue click trước khi chạm alarm toàn cluster. Queue click là quorum queue 3 replica, nên ~11 GB backlog nằm trên cả 3 node; mỗi node vẫn còn khoảng 180 GB trên ngưỡng 16 GB. Rủi ro còn lại: alarm do nguồn khác (queue khác, đĩa hỏng) vẫn chặn đơn hàng, nên publisher đơn hàng vẫn phải xử lý trạng thái bị chặn (mục 7.5).
- **Semaphore giới hạn in-flight**: khi broker chậm hoặc chặn, confirm không về và semaphore cạn, nên publisher bỏ mẫu ngay thay vì xếp hàng vô hạn trong bộ nhớ ứng dụng.
- **Publisher click chấp nhận bỏ mẫu** khi bị nack kéo dài: dữ liệu click dùng cho thống kê, mất một phần trong đỉnh tải chấp nhận được. Quyết định này phải ghi rõ trong thiết kế.
- **Connection riêng cho mỗi luồng**: flow control chặn theo connection; trộn hai luồng trên một connection nghĩa là click chậm kéo đơn hàng chậm. Tách connection *không* bảo vệ khỏi alarm, vì alarm chặn mọi connection publish.

Cũng cần tự hỏi: nếu click là luồng log thuần tuý, cần replay, tốc độ cao, thì có nên nằm trên RabbitMQ không? Một stream ([chương 3](./03-queue-types.md)) hoặc Kafka ([chương 15](./15-decision-matrix.md)) hợp hơn với backlog lớn kéo dài.

## 7.4 Trade-off & so sánh

| Cơ chế | Phạm vi | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Credit flow (tự động) | Một connection | Nút cổ chai ngắn hạn; không cần cấu hình | Không phân biệt luồng trên cùng connection; không báo lỗi rõ | Không |
| Memory/disk alarm | Toàn cluster | Lưới an toàn cuối cùng, bảo vệ node khỏi chết | Một luồng xấu chặn mọi publisher | Phải đặt ngưỡng đúng |
| Length limit + `reject-publish` | Một queue | Cô lập luồng gây tải; publisher nhận tín hiệu rõ | Publisher phải xử lý nack; cần confirm | Trung bình |
| Length limit + `reject-publish-dlx` | Một queue | Như `reject-publish` nhưng muốn giữ lại message bị từ chối để xử lý sau | Publisher vẫn phải xử lý nack; DLQ có thể phình | Trung bình |
| Length limit + `drop-head` | Một queue | Dữ liệu mà bản mới thay bản cũ | Mất dữ liệu cũ âm thầm (trừ khi có DLX) | Thấp |
| Không giới hạn queue | — | Backlog được bảo đảm là nhỏ | Mọi kịch bản consumer chậm kéo dài | Rủi ro cao |
| Claim-check cho payload lớn | Từng message | Payload khoảng 100 KB trở lên (ngưỡng kinh nghiệm, hãy đo) | Thêm một hệ thống (object storage), thêm độ trễ | Trung bình |

**Khuyến nghị.** Với mọi queue có thể phình lớn, hãy đặt **length limit + `reject-publish` bằng policy**, kèm publisher có confirm, để áp lực được đẩy về đúng nguồn trước khi chạm alarm toàn cluster. Đặt `disk_free_limit` và watermark tường minh, dạng tuyệt đối khi chạy trong container. Điều làm mình đổi ý: những queue mà mất message là không chấp nhận được và publisher không thể lùi lại (ví dụ lệnh thanh toán đã nhận từ người dùng). Với các queue này, length limit chỉ chuyển vấn đề sang publisher; lời giải đúng là tăng năng lực consumer, và alarm là chỗ dừng cuối.

## 7.5 Best practices

- **Đặt `disk_free_limit` ≈ RAM và watermark bộ nhớ tường minh.** Vì sao: mặc định 50 MB đĩa không đủ để node tự cứu khi phải xả bộ nhớ xuống đĩa. Khi không áp dụng: môi trường phát triển.
- **Tách connection publish và consume, và tách connection theo luồng có độ quan trọng khác nhau.** Vì sao: flow control chặn theo từng connection, nên tách ra giúp luồng chậm không kéo luồng quan trọng; alarm chặn mọi connection publish, nên tách connection không cứu được khỏi alarm (chỉ length limit giữ cluster tránh xa alarm), nhưng connection chỉ consume thì không bị alarm chặn. Khi không áp dụng: ứng dụng rất nhỏ, một luồng.
- **Publisher phải xử lý được trạng thái bị chặn và nack.** Vì sao: khi bị chặn, publish có thể treo hoặc timeout; nếu không có giới hạn in-flight, ứng dụng OOM. Khi không áp dụng: job batch offline mà việc publish bị treo tới khi broker gỡ chặn là chấp nhận được và không có người dùng chờ.
- **Giữ message nhỏ; dùng claim-check cho payload lớn.** Vì sao: message lớn chiếm credit, bộ nhớ và WAL nhân bản. Khi không áp dụng: payload dưới khoảng 100 KB, tần suất thấp.
- **Theo dõi backlog như một chỉ số SLO, không phải trạng thái bình thường.** Vì sao: backlog kéo dài là chênh lệch tốc độ chưa được giải quyết, không phải "queue đang làm đúng việc". Khi không áp dụng: queue batch có chủ đích, dung lượng đã tính trước.

## 7.6 Lỗi thường gặp trong production

- **Triệu chứng**: mọi service đều không publish được cùng lúc, kể cả service không liên quan; consumer vẫn chạy. **Nguyên nhân**: disk hoặc memory alarm trên một node, có hiệu lực toàn cluster. **Phát hiện**: `rabbitmq-diagnostics check_local_alarms` trên từng node; `rabbitmq_disk_space_available_bytes` so với ngưỡng; connection ở trạng thái `blocked`. **Khắc phục**: giải phóng tài nguyên trên node đó (tăng tốc consumer, xoá queue rác); về lâu dài đặt length limit cho queue gây tải.
- **Triệu chứng**: publisher chậm dần, không có lỗi; connection hiện `flow` liên tục. **Nguyên nhân**: một queue hoặc đĩa là nút cổ chai; credit flow đang làm đúng việc. **Phát hiện**: trạng thái connection; queue có tốc độ ghi đứng ở trần. **Khắc phục**: tìm queue nóng (chương 1: một queue = một process); chia queue; đĩa nhanh hơn.
- **Triệu chứng**: node bị OOM-kill trong Kubernetes dù chưa thấy memory alarm. **Nguyên nhân**: watermark tương đối được tính trên lượng RAM mà RabbitMQ phát hiện, và con số này có thể là RAM của host thay vì limit của container. **Phát hiện**: sự kiện OOMKilled; so sánh limit của pod và watermark thực tế. **Khắc phục**: `vm_memory_high_watermark.absolute` nhỏ hơn rõ rệt so với limit của container.
- **Triệu chứng**: hàng nghìn connection mở/đóng mỗi phút, CPU broker cao dù lượng message thấp. **Nguyên nhân**: connection churn từ ứng dụng mở connection cho mỗi request. **Phát hiện**: tốc độ mở/đóng connection trên management UI hoặc Prometheus. **Khắc phục**: pool connection sống lâu; với serverless, publish qua một service trung gian giữ connection sống lâu (ví dụ một HTTP endpoint nội bộ) thay vì mở connection AMQP trong mỗi lần gọi hàm.

## 7.7 Câu hỏi Senior/Architect

1. Vì sao alarm có hiệu lực toàn cluster chứ không chỉ trên node bị đầy? *Ý chính*: publisher ở node khác có thể ghi vào queue/replica trên node đầy; bảo vệ node phải chặn mọi nguồn ghi.
2. Phân biệt trạng thái `flow` và `blocked`. Mỗi trạng thái gợi ý nguyên nhân gì? *Ý chính*: credit flow cục bộ (một nút cổ chai) so với alarm tài nguyên.
3. Vì sao đặt `disk_free_limit` ≈ RAM lại hợp lý? *Ý chính*: bộ nhớ phải xả được xuống đĩa khi căng.
4. Khi nào `reject-publish` tốt hơn để alarm xử lý, và khi nào nó chỉ đẩy vấn đề sang chỗ khác? *Ý chính*: cô lập luồng; publisher phải có chiến lược lùi lại; với dữ liệu không mất được thì tăng consumer mới là lời giải.
5. Thiết kế publisher khi broker chặn: đệm, bỏ, hay chặn người dùng? *Ý chính*: phụ thuộc giá trị dữ liệu; giới hạn in-flight; quan sát được.
6. Tổng byte như nhau, vì sao 1.000 message 5 MB khó vận hành hơn 5 triệu message 1 KB? *Ý chính*: mỗi message phải lắp trọn trong bộ nhớ, tạo đỉnh bộ nhớ lớn không chia nhỏ được; chạm watermark đột ngột; claim-check.

## Nguồn tham khảo

- RabbitMQ docs — Flow Control: https://www.rabbitmq.com/docs/flow-control
- RabbitMQ blog — New Credit Flow Settings on RabbitMQ 3.5.5 (2015): https://www.rabbitmq.com/blog/2015/10/06/new-credit-flow-settings-on-rabbitmq-3-5-5
- RabbitMQ docs — Memory Threshold and Limit: https://www.rabbitmq.com/docs/memory
- RabbitMQ docs — Free Disk Space Alarms: https://www.rabbitmq.com/docs/disk-alarms
- RabbitMQ docs — Memory and Disk Alarms: https://www.rabbitmq.com/docs/alarms
- RabbitMQ docs — Blocked Connection Notifications: https://www.rabbitmq.com/docs/connection-blocked
- RabbitMQ docs — Networking: https://www.rabbitmq.com/docs/networking
- RabbitMQ docs — Configuration (`max_message_size`): https://www.rabbitmq.com/docs/configure
- RabbitMQ docs — Production Checklist: https://www.rabbitmq.com/docs/production-checklist
- RabbitMQ docs — Queue Length Limit: https://www.rabbitmq.com/docs/maxlength
- RabbitMQ docs — Channels: https://www.rabbitmq.com/docs/channels
