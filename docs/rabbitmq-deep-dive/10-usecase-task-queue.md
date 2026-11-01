---
title: Use case — task queue & xử lý job nền
chapter: 10
status: final
updated: 2026-10-09
---

# 10. Use case — task queue & xử lý job nền

> **Tóm tắt** — Task queue (gửi email, tạo báo cáo, xử lý ảnh, gọi API bên thứ ba) là use case kinh điển nhất của RabbitMQ. Luận điểm: từ khi Kafka 4.2 đưa [share group](./appendix-a-glossary.md#share-group-kafka) lên production-ready, khác biệt giữa hai bên không còn nằm ở việc ack từng message. RabbitMQ vẫn là lựa chọn mặc định đúng cho task queue nhờ bộ công cụ *xung quanh* queue mà Kafka chưa có hoặc mới có ở mức sơ khai: priority, DLX và topology retry, routing tới nhiều loại worker, và là broker "stable" của Celery, framework task queue phổ biến của Python. Kafka share group chỉ thắng khi job *vốn đã* nằm sẵn trên Kafka. Đọc xong, bạn chọn được công nghệ cho một hệ thống job nền và thiết kế được nó trên RabbitMQ.
>
> **Tiền đề** — [Chương 4](./04-delivery-guarantees.md), [Chương 5](./05-consumer-flow.md), [Chương 6](./06-failure-handling-dlx.md)
>
> **Câu hỏi chương này trả lời**
> - Workload task queue có đặc trưng gì khiến mô hình queue hợp hơn mô hình log?
> - Kafka share group thay đổi phép so sánh tới đâu?
> - Job queue trên Redis (Sidekiq, BullMQ) và SQS đặt ở đâu trên bản đồ?
> - Priority, job dài, scheduled job và autoscaling worker được thiết kế thế nào trên RabbitMQ?

## 10.1 Khái niệm & bài toán gốc

Một job nền có bốn đặc trưng mà luồng sự kiện thông thường không có:

1. **Thời gian xử lý biến động mạnh**: cùng một queue có job 50 ms và job 5 phút.
2. **Mỗi job là một đơn vị trách nhiệm**: phải biết job nào xong, job nào thất bại, job nào đang treo ở worker đã chết.
3. **Thứ tự hầu như không quan trọng**: hai email gửi lệch thứ tự không ai nhận ra.
4. **Số worker phải co giãn theo tải**: 3 worker lúc bình thường, 50 lúc chạy batch cuối tháng.

Mô hình log cổ điển (Kafka consumer group) xung đột với cả bốn. Một [partition](./appendix-a-glossary.md#partition-kafka) chỉ được một consumer trong group đọc, nên số worker hữu ích bị giới hạn bởi số partition, và worker thừa nằm không. Offset là con trỏ tuần tự nên một job 5 phút chặn mọi job phía sau trong cùng partition. Đây là [head-of-line blocking](./appendix-a-glossary.md#head-of-line-blocking), một hệ quả suy ra từ việc partition được xử lý tuần tự chứ không phải câu chữ trong tài liệu Kafka. Thứ tự trong partition, thứ Kafka bảo đảm rất tốt, lại là thứ task queue không cần.

Mô hình queue khớp tự nhiên: mỗi job có trạng thái ready/unacked riêng, worker rảnh nào cũng nhận được job ready nào, job chậm chỉ chiếm suất của một worker (chương 1, mục 1.2.1).

## 10.2 Cơ chế hoạt động

### 10.2.1 Thiết kế chuẩn trên RabbitMQ

Gần như mọi task queue tốt trên RabbitMQ đều dựng từ cùng một bộ, mỗi phần đã có ở chương trước:

| Thành phần | Vai trò | Chương |
|---|---|---|
| Quorum queue | Job không mất khi node chết; delivery limit chặn poison job | 3 |
| Publisher confirm + `message_id` | Không mất job khi gửi; dedup khi gửi lại | 4 |
| Manual ack sau khi xong + idempotent worker | Worker chết giữa chừng → job được giao lại; idempotency bảo đảm chạy lại không tạo tác dụng hai lần | 4 |
| Prefetch thấp (thường 1) | Job dài không giữ job khác trong buffer | 5 |
| Consumer timeout theo queue | Worker treo trả job về queue | 5 |
| Bậc thang retry + parking lot | Lỗi tạm thời được thử lại có backoff | 6 |
| Length limit + `reject-publish` | Bùng nổ job không kéo đổ cluster | 7 |

Chương này thêm bốn phần chỉ có lý do tồn tại trong task queue: priority, job dài, scheduled job và autoscaling.

### 10.2.2 Priority queue

Khi job "người dùng đang chờ" và job "batch đêm" dùng chung worker, cần ưu tiên. RabbitMQ có hai cách triển khai, và hành vi phụ thuộc loại queue:

- **Classic queue**: bật bằng `x-max-priority` (1–255). Docs khuyến nghị chỉ 2–4 mức vì mỗi mức tốn thêm tài nguyên. Classic queue luân phiên giữa các mức priority nên message priority thấp không bị bỏ đói hoàn toàn.
- **Quorum queue**: ở 4.0–4.2 chỉ có hai mức (0–4 là thường, lớn hơn 4 là cao). Ở **4.3**, priority luôn bật với **32 mức strict** (0–31), mặc định 4, bỏ qua `x-max-priority`. Strict nghĩa là message priority thấp *có thể bị bỏ đói* khi luồng priority cao không ngớt. Docs 4.3 khuyến nghị dùng queue riêng cho từng lớp nếu starvation là vấn đề, và giữ số mức priority ở mức một chữ số thấp.

Priority chỉ có tác dụng khi có message để chọn: nếu prefetch cao, message priority thấp đã nằm sẵn trong buffer của worker trước khi job priority cao tới. **Priority cần prefetch thấp và manual ack**: với automatic ack, prefetch không giới hạn gì, broker đẩy message đi ngay nên không còn gì để sắp theo priority. Priority cũng chỉ quyết định message nào được giao *tiếp theo*; nó không giành lại worker đang bận với một job dài.

Trong nhiều hệ thống, **queue riêng cho từng lớp** (`jobs.interactive`, `jobs.batch`) với số worker riêng dễ suy luận hơn priority trong một queue: capacity mỗi lớp được bảo đảm, không có starvation, và scale độc lập. Priority trong một queue hợp hơn khi lớp ưu tiên cao thưa thớt và không đáng giữ worker riêng.

### 10.2.3 Job dài

Job vài phút tới vài chục phút đòi hỏi ba điều. Prefetch = 1. Consumer timeout của queue lớn hơn thời gian job dài nhất (mặc định 30 phút; ở 4.3 timeout chỉ được thực thi trên quorum queue, chương 5). Và job phải idempotent hoặc có checkpoint, vì worker chết ở phút thứ 19 thì job làm lại từ đầu.

Khi job dài hơn khoảng 30 phút, có nhiều bước với trạng thái trung gian, hoặc cần chờ sự kiện bên ngoài, task queue không còn là công cụ đúng: worker chết ở phút 29 nghĩa là mất 29 phút công và chạy lại từ đầu, còn consumer timeout phải nới tới mức không còn phát hiện được worker treo. Lúc đó cần một workflow engine như Temporal hoặc Airflow, nơi trạng thái của từng bước được lưu bền. RabbitMQ vẫn có thể là nơi giao *từng bước*, nhưng không nên là nơi giữ *trạng thái của cả workflow*.

### 10.2.4 Scheduled và delayed job

"Gửi nhắc nhở sau 24 giờ" là một job có thời điểm. Tính tới 2026-10, bản open source không có publish-with-delay đóng gói sẵn (chương 6, mục 6.2.5): plugin delayed message exchange đã bị archive, delayed queue ở 4.2 chỉ có trong Tanzu, còn delay native cho quorum queue dự kiến ở 4.4. Các lựa chọn:

- **TTL + DLX theo mức trễ cố định**: hợp với vài mức trễ chuẩn (15 phút, 1 giờ, 24 giờ).
- **Lưu lịch trong DB + scheduler publish khi tới hạn**: hợp với thời điểm tuỳ ý và số lượng lớn; DB là nguồn sự thật, RabbitMQ chỉ giao việc khi tới giờ.

Với lịch hẹn tuỳ ý (mỗi job một thời điểm khác nhau), mình chọn cách thứ hai. Queue không phải là cấu trúc dữ liệu đúng cho "lấy các job có thời điểm ≤ bây giờ", còn một index trên cột thời gian thì đúng.

### 10.2.5 Autoscaling worker theo độ sâu queue

KEDA (Kubernetes Event-driven Autoscaling) điều chỉnh số replica của một Deployment theo số liệu bên ngoài như độ sâu queue. Scaler `rabbitmq` có năm mode: `QueueLength`, `MessageRate`, `DeliverGetRate`, `PublishedToDeliveredRatio`, `ExpectedQueueConsumptionTime`. **Chỉ `QueueLength` dùng được qua AMQP**; các mode khác, cùng tùy chọn regex tên queue (`useRegex`), cần HTTP API của management plugin (chương 9). `QueueLength` là mặc định hợp lý cho task queue: số job chờ chia cho số job mỗi worker nên giữ.

### 10.2.6 Kafka share group dưới góc nhìn task queue

Share group cho nhiều consumer cùng đọc một partition. Broker cho từng consumer *acquire* một lô record và khoá chúng trong một thời hạn; consumer trả lời Accept (xong), Release (trả lại để giao tiếp) hoặc Reject (bỏ, không giao lại) cho từng record, và từ 4.2 có Renew để gia hạn khoá cho job dài. Record không được trả lời trước khi hết hạn khoá thì được giao lại. Vì nhiều consumer xử lý xen kẽ trên cùng partition, thứ tự không còn được bảo đảm. Số lần giao chỉ được đếm xấp xỉ; quá giới hạn (mặc định 5) thì record bị archive, tức không còn được giao nữa.

Như vậy share group *đã có* hai cơ chế tương đương consumer timeout (khoá có hạn) và delivery limit (giới hạn số lần giao), nên đó không còn là khác biệt về bản chất. Khác biệt còn lại tính tới Kafka 4.3: record vượt giới hạn bị archive chứ không đi tới DLQ (KIP-1191 dự kiến ở 4.4, chưa phát hành); không có priority; không có routing ở broker để đưa từng loại job tới loại worker phù hợp; và hỗ trợ ở client ngoài Java còn sớm (librdkafka 2.15, phát hành 06/2026, có share consumer ở dạng preview).

## 10.3 Ví dụ thực tế

Bối cảnh: nền tảng SaaS tạo báo cáo PDF. Báo cáo "xem ngay" do người dùng bấm (khoảng 20/giây, 1–10 giây mỗi báo cáo, người dùng chờ trên màn hình) và báo cáo định kỳ hằng đêm (200.000 báo cáo trong cửa sổ 4 giờ, 5–60 giây mỗi báo cáo). Worker chạy trên Kubernetes.

Thiết kế: **hai queue, hai deployment worker**, thay vì priority trong một queue.

```java
@Configuration
class ReportQueues {

    @Bean
    Declarables reportTopology() {
        DirectExchange reports = new DirectExchange("reports");
        Queue interactive = QueueBuilder.durable("reports.interactive").quorum()
            .deliveryLimit(3)
            .deadLetterExchange("reports.dlx")              // không có DLX thì chạm limit = bị bỏ
            .withArgument("x-consumer-timeout", 120_000)   // ~10 lần job dài nhất (~10 s)
            .build();
        Queue nightly = QueueBuilder.durable("reports.nightly").quorum()
            .deliveryLimit(5)
            .deadLetterExchange("reports.dlx")
            .withArgument("x-consumer-timeout", 600_000)   // ~10 lần job dài nhất (~60 s)
            .build();
        DirectExchange dlx = new DirectExchange("reports.dlx");
        Queue interactiveDlq = QueueBuilder.durable("reports.interactive.dlq").quorum().build();
        Queue nightlyDlq = QueueBuilder.durable("reports.nightly.dlq").quorum().build();
        return new Declarables(reports, interactive, nightly, dlx, interactiveDlq, nightlyDlq,
            BindingBuilder.bind(interactive).to(reports).with("interactive"),
            BindingBuilder.bind(nightly).to(reports).with("nightly"),
            // DLX giữ routing key gốc → mỗi lớp có DLQ riêng
            BindingBuilder.bind(interactiveDlq).to(dlx).with("interactive"),
            BindingBuilder.bind(nightlyDlq).to(dlx).with("nightly"));
    }
}
```

```yaml
# application.yml của worker: prefetch 1 (job 1–60 s), 4 consumer mỗi pod
spring.rabbitmq.listener.simple:
  prefetch: 1
  concurrency: 4
  max-concurrency: 4
```

```yaml
# KEDA: worker interactive scale theo độ sâu queue qua AMQP (QueueLength không cần HTTP API).
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: { name: report-worker-interactive }
spec:
  scaleTargetRef: { name: report-worker-interactive }
  minReplicaCount: 3
  maxReplicaCount: 40
  triggers:
  - type: rabbitmq
    metadata:
      protocol: amqp
      mode: QueueLength
      value: "4"                 # ~4 job chờ mỗi pod = ~1 job mỗi consumer
      queueName: reports.interactive
    authenticationRef: { name: rabbitmq-auth }
```

Lý do thiết kế:

- **Hai queue thay vì priority**: luồng đêm có 200.000 job. Strict priority ở 4.3 bảo đảm job interactive được *chọn* trước, nhưng không giành lại worker đang chạy job đêm dài tới 60 giây, nên job interactive vẫn có thể chờ cả phút. Worker còn phải phục vụ hai loại job với hai hồ sơ tài nguyên khác nhau. Tách queue cho phép giữ tối thiểu 3 worker interactive để latency ổn định, và cho worker đêm scale lên rồi về 0.
- **Delivery limit thấp cho interactive (3)**: người dùng đang chờ; một báo cáo lỗi 3 lần nên trả lỗi cho người dùng ngay, không thử thêm.
- **Consumer timeout theo queue** khớp với thời gian job tối đa mỗi lớp (chương 5).
- **Prefetch 1** cho cả hai (cấu hình listener như chương 5): thời gian job biến động từ 1 tới 60 giây.
- **Capacity**: 20 job/giây × ~5 giây trung bình ≈ 100 job chạy đồng thời. Mỗi pod 4 consumer, nên cần khoảng 25 pod; `maxReplicaCount: 40` cho tối đa 160 consumer, dư cho đỉnh.
- **`value: "4"`**: 4 job chờ mỗi pod tức khoảng 1 job chờ mỗi consumer, nên job mới chờ thêm khoảng một lần xử lý (~5 giây) trước khi được nhận. Đây là núm vặn giữa chi phí và latency.
- **DLX + DLQ cho mỗi lớp**: không có DLX thì message chạm delivery limit bị bỏ lặng lẽ. Consumer của `reports.interactive.dlq` đánh dấu báo cáo thất bại để UI hiển thị lỗi cho người dùng.
- **Consumer timeout ~10 lần job dài nhất**: đủ xa để GC pause hay phụ thuộc chậm tạm thời không gây giao lại sai.
- **Worker đêm**: ScaledObject `report-worker-nightly` giống trên nhưng `minReplicaCount: 0`, `queueName: reports.nightly`.

## 10.4 Trade-off & so sánh

| Công nghệ | Cơ chế chia việc | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| RabbitMQ (quorum queue) | Queue, ack từng message, prefetch | Job thời gian biến động; cần priority, retry topology, DLQ, routing nhiều loại worker | Cần replay job cũ; throughput một queue rất cao (chia queue); không có delayed/scheduled job sẵn ở bản OSS (phải tự dựng TTL+DLX hoặc DB+scheduler); retry ladder phải tự khai báo topology, trong khi Sidekiq/BullMQ có retry và lịch hẹn ngay trong thư viện | Trung bình: tự vận hành broker |
| Kafka consumer group | Partition gán cho một consumer | Job đã là sự kiện trên Kafka, thời gian xử lý đều, cần thứ tự theo key | Head-of-line blocking; worker ≤ partition; không có retry/DLQ sẵn | Cao nếu chưa có Kafka |
| Kafka share group (production-ready từ 4.2) | Nhiều consumer đọc chung partition, ack từng record (Accept/Release/Reject; Renew từ 4.2) | Đã có Kafka, muốn job nằm cạnh dữ liệu sự kiện, không muốn thêm broker | Không bảo đảm thứ tự; delivery count xấp xỉ; mặc định 5 lần giao rồi archive; DLQ (KIP-1191) chưa có ở 4.2/4.3; client ngoài Java còn ở dạng preview (librdkafka 2.15) | Như Kafka |
| Sidekiq (OSS, trên Redis) | `BRPOP` lấy job khỏi list | Ruby, đơn giản, latency thấp | Basic fetch: worker crash giữa chừng = **mất job**; reliable fetch chỉ có ở bản Pro | Thấp nếu đã có Redis |
| BullMQ (trên Redis) | Lock có hạn (mặc định 30 s), phát hiện stalled job | Node.js, tính năng job phong phú | Độ bền phụ thuộc cấu hình persistence của Redis; stalled job quá `maxStalledCount` (mặc định 1) bị đánh failed | Thấp nếu đã có Redis |
| Celery | Thư viện; broker ổn định là RabbitMQ hoặc Redis (SQS, Kafka… là experimental) | Python; dùng *trên* RabbitMQ | — (là lớp trên, không phải đối thủ) | Theo broker bên dưới |
| AWS SQS | Pull + visibility timeout (tối đa 12 h); message tối đa 1 MiB; delay tối đa 15 phút | Không muốn vận hành gì; đã ở AWS | Không routing; delay tối đa 15 phút; FIFO giới hạn throughput; gắn với AWS | Rất thấp |

**Khuyến nghị.** Với task queue tự vận hành, chọn **RabbitMQ quorum queue** mặc định: mọi công cụ cần cho job (prefetch, priority, consumer timeout, DLX, delivery limit, routing tới nhiều loại worker) có sẵn và đã trưởng thành. Mình đổi sang **Kafka share group** khi tổ chức đã vận hành Kafka, job sinh ra từ sự kiện vốn nằm trên Kafka, và không cần retry topology hay DLQ phức tạp. Thêm một broker chỉ cho job là chi phí khó biện minh. Chọn **SQS** khi đã ở AWS và yêu cầu nằm trong giới hạn của nó, vì không phải vận hành là lợi thế lớn nhất. Tránh Sidekiq OSS cho job không được mất.

Một lưu ý về độ chắc chắn: share group mới production-ready từ tháng 2/2026. Tính tới 2026-10, DLQ cho share group dự kiến ở Kafka 4.4 và bản này chưa phát hành. Khi DLQ và client đa ngôn ngữ ổn định, khoảng cách giữa hai bên sẽ hẹp thêm. Mình sẽ xem lại khuyến nghị này sau Kafka 4.4.

## 10.5 Best practices

- **Tách queue theo lớp SLA trước khi nghĩ tới priority.** Vì sao: queue riêng cho capacity riêng, scale riêng, không starvation; priority trong một queue phụ thuộc prefetch và hành vi khác nhau giữa classic và quorum (4.3: strict 32 mức). Khi không áp dụng: lớp ưu tiên cao rất thưa, không đáng giữ worker riêng.
- **Prefetch 1 cho job có thời gian biến động lớn.** Vì sao: job giữ trong buffer là job không thể chạy ở worker rảnh (chương 5). Khi không áp dụng: job ngắn và đều, khi thời gian xử lý gần bằng round-trip mạng thì prefetch 1 làm throughput giảm mạnh (chương 5).
- **Consumer timeout theo queue khớp thời gian job tối đa.** Vì sao: worker treo trả job về queue sớm. Khi không áp dụng: classic queue trên 4.3 (timeout không được thực thi, cần heartbeat hoặc giám sát phía ứng dụng); job không có cận trên về thời gian (chuyển sang workflow engine, xem 10.2.3).
- **Lịch hẹn tuỳ ý: lưu ở DB, publish khi tới hạn.** Vì sao: queue không truy vấn được theo thời điểm, và message chỉ hết hạn khi tới đầu queue, nên message TTL dài đứng trước giữ chân message TTL ngắn phía sau. Khi không áp dụng: vài mức trễ cố định → TTL + DLX.
- **Scale worker theo `QueueLength` qua AMQP.** Vì sao: không phụ thuộc management HTTP API, phản ánh trực tiếp lượng việc chờ. Khi không áp dụng: job có thời gian xử lý quá khác nhau → cân nhắc mode thời gian tiêu thụ ước tính (cần HTTP API).

## 10.6 Lỗi thường gặp trong production

- **Triệu chứng**: job "xem ngay" chờ hàng phút trong giờ chạy batch. **Nguyên nhân**: chung queue không priority, hoặc priority nhưng prefetch cao nên job batch đã nằm sẵn trong buffer worker. **Phát hiện**: thời gian chờ của job interactive tương quan với độ sâu batch. **Khắc phục**: tách queue; hoặc priority + prefetch 1.
- **Triệu chứng**: ở quorum queue 4.3, job priority thấp không bao giờ được xử lý trong giờ cao điểm. **Nguyên nhân**: strict priority, luồng priority cao không ngớt. **Phát hiện**: tuổi message priority thấp tăng liên tục. **Khắc phục**: queue riêng cho lớp thấp với worker riêng.
- **Triệu chứng**: job dài bị chạy hai lần song song. **Nguyên nhân**: vượt consumer timeout; broker trả job về queue trong khi worker cũ vẫn chạy. **Phát hiện**: log cancel/đóng channel; `redelivered=true`. **Khắc phục**: tăng timeout cho queue đó; idempotency; tách job.
- **Triệu chứng**: Kubernetes scale worker lên tối đa nhưng backlog không giảm. **Nguyên nhân**: nút cổ chai ở phía sau (DB, API bên thứ ba), không ở số worker. **Phát hiện**: latency của phụ thuộc phía sau tăng theo số worker. **Khắc phục**: giới hạn `maxReplicaCount` theo năng lực phía sau; circuit breaker.
- **Triệu chứng**: sau khi một pod Sidekiq OSS bị kill, một số job không bao giờ chạy. **Nguyên nhân**: basic fetch lấy job khỏi Redis khi fetch; process chết = job mất. **Phát hiện**: đối soát job tạo và job hoàn thành. **Khắc phục**: reliable fetch (Pro) hoặc chuyển sang broker có ack.

## 10.7 Câu hỏi Senior/Architect

1. Giải thích head-of-line blocking trong Kafka consumer group từ cơ chế offset. Share group giải nó thế nào và trả giá gì? *Ý chính*: offset tuần tự; share group khoá từng record; mất thứ tự, delivery count xấp xỉ.
2. Khi nào bạn chọn Kafka share group thay vì thêm RabbitMQ cho job nền? *Ý chính*: Kafka đã có, job là sự kiện Kafka, nhu cầu retry/DLQ đơn giản, client Java.
3. Priority trong một queue hay nhiều queue theo lớp? Lập luận theo capacity và starvation. *Ý chính*: queue riêng bảo đảm capacity; priority strict có starvation; priority cần prefetch thấp.
4. Thiết kế "gửi nhắc nhở sau đúng N giờ" cho 10 triệu lịch hẹn với N tuỳ ý. *Ý chính*: DB + scheduler; không dùng TTL per-message; không dùng plugin đã archive.
5. Vì sao Sidekiq OSS có thể mất job còn RabbitMQ với manual ack thì không? *Ý chính*: lấy job ra trước khi xử lý so với giữ unacked tới khi ack.
6. Một job 45 phút. Bạn thay đổi gì trong thiết kế? *Ý chính*: consumer timeout; checkpoint; cân nhắc workflow engine; idempotency.

## Nguồn tham khảo

- RabbitMQ docs — Priority Queue Support: https://www.rabbitmq.com/docs/priority
- RabbitMQ docs — Consumers (consumer timeout): https://www.rabbitmq.com/docs/consumers
- RabbitMQ blog — RabbitMQ 4.3 release (2026-04-23): https://www.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release
- rabbitmq-delayed-message-exchange (archived): https://github.com/rabbitmq/rabbitmq-delayed-message-exchange
- Broadcom TechDocs — Tanzu RabbitMQ 4.2 Delayed queues: https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rabbitmq-oci/4-2/tanzu-rabbitmq-oci-image/site-delayed-queues.html
- KEDA — RabbitMQ Queue scaler: https://keda.sh/docs/latest/scalers/rabbitmq-queue/
- Confluent blog — Apache Kafka 4.2 release: https://www.confluent.io/blog/apache-kafka-4-2-release/
- Apache Kafka 4.3.0 release announcement (2026-05-22): https://kafka.apache.org/blog/2026/05/22/apache-kafka-4.3.0-release-announcement/
- KIP-932 — Queues for Kafka: https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka
- KIP-1191 — Dead-Letter Queues for Share Groups: https://cwiki.apache.org/confluence/display/KAFKA/KIP-1191:+Dead-Letter+Queues+for+Share+Groups
- Kafka Release Plan 4.4.0: https://cwiki.apache.org/confluence/spaces/KAFKA/pages/429064575/Release+Plan+4.4.0
- Aiven — Apache Kafka share groups are not true queues: https://aiven.io/blog/apache-kafka-share-groups-are-not-true-queues
- Confluent docs — Kafka consumer design: https://docs.confluent.io/kafka/design/consumer-design.html
- Celery — Backends and Brokers: https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/index.html
- Sidekiq wiki — Reliability: https://github.com/sidekiq/sidekiq/wiki/Reliability
- BullMQ — Stalled jobs: https://docs.bullmq.io/guide/jobs/stalled
- AWS — Amazon SQS message quotas: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html
- AWS — SQS increases maximum payload to 1 MiB (2025): https://www.amazonaws.cn/en/new/2025/amazon-sqs-increases-maximum-message-payload-size-to-1mib/
