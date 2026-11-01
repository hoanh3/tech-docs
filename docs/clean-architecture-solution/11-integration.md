---
title: "Tích hợp giữa các boundary: sync, async, event, saga"
chapter: 11
status: final
updated: 2026-10-11
---

# 11. Tích hợp giữa các boundary: sync, async, event, saga

> **Tóm tắt** — Khi hai context đã có ranh giới (chương 10), chúng vẫn phải nói chuyện với nhau. Cách chúng nói chuyện quyết định ai phụ thuộc ai, không chỉ về code mà cả về *thời gian* và *định dạng*. Chương này phân tích [coupling](./appendix-a-glossary.md#coupling) theo nhiều chiều, phân biệt command và event theo hướng phụ thuộc mà mỗi loại tạo ra, rồi giải hai bài toán kỹ thuật nhất của tích hợp bất đồng bộ: ghi dữ liệu và phát message nhất quán ([transactional outbox](./appendix-a-glossary.md#transactional-outbox) cộng [idempotent consumer](./appendix-a-glossary.md#idempotent-consumer)), và giao dịch trải qua nhiều boundary ([saga](./appendix-a-glossary.md#saga)). Đọc xong, bạn có thể chọn kiểu tích hợp cho từng cặp context và giải thích nó tạo ra coupling gì.
>
> **Tiền đề** — [Chương 9](./09-components-to-services.md) (mức boundary), [Chương 10](./10-bounded-context.md) (context map, upstream và downstream). Cơ chế giao nhận của broker: [bộ RabbitMQ chuyên sâu](../rabbitmq-deep-dive/README.md).
>
> **Câu hỏi chương này trả lời**
> - Coupling giữa hai boundary có những chiều nào?
> - Command và event tạo ra hướng phụ thuộc khác nhau ra sao?
> - Làm sao ghi DB và phát message mà không mất hoặc lệch dữ liệu?
> - Khi một nghiệp vụ trải qua nhiều boundary, làm sao đảm bảo nhất quán mà không cần transaction phân tán?

**Luận điểm của chương**: event là port ở tầng hệ thống; chọn sync hay async là chọn *ai phụ thuộc ai về thời gian*, và đó là quyết định kiến trúc chứ không phải chọn công nghệ.

## 11.1 Khái niệm & bài toán gốc

Sau khi `payment` tách thành service (chương 9), luồng "thanh toán xong thì xác nhận lịch" được viết thẳng: `payment` nhận webhook từ cổng thanh toán, rồi gọi `POST /appointments/{id}/confirm` sang `scheduling`. Mọi thứ chạy ổn cho đến lần `scheduling` deploy và ngừng 40 giây. Trong 40 giây đó, 30 bệnh nhân đã bị trừ tiền nhưng lịch không được xác nhận. Đến khi slot giữ chỗ hết hạn, các lịch bị nhả cho người khác.

Lỗi nằm ở hướng phụ thuộc, không nằm ở code. Theo context map ở chương 10, `payment` là downstream của `scheduling`. Nhưng lời gọi đồng bộ này khiến `payment` phải *biết* `scheduling` có endpoint xác nhận, phải biết nó đang chạy, và phải xử lý khi nó không chạy. Về thời gian, việc thanh toán thành công giờ phụ thuộc vào việc `scheduling` đang sống. Câu hỏi của chương: làm sao để mỗi bên chỉ phụ thuộc vào thứ ổn định hơn mình, cả trong code lẫn trong thời gian.

## 11.2 Cơ chế hoạt động

### 11.2.1 Coupling có nhiều chiều

Gregor Hohpe phân tích coupling thành tám chiều: technology, location, topology, data format & type, semantic, conversation, order, và temporal. ([Hohpe, 2024](#nguồn-tham-khảo)). Bộ ba thường được nhắc (thời gian, vị trí, định dạng) chỉ là một tập con. Chương này dùng bốn chiều dưới đây, vì đó là các chiều mà việc chọn kiểu tích hợp (sync hay async, command hay event) thay đổi trực tiếp; hai chiều order và conversation được nhắc lại ở mục 11.3 khi bàn thứ tự relay:

- **Temporal**: bên gọi có cần bên nhận đang sống không.
- **Location**: bên gọi có cần biết địa chỉ của bên nhận không.
- **Data format**: đổi cấu trúc dữ liệu thì bên nào phải đổi.
- **Semantic**: hai bên có phải hiểu cùng một ý nghĩa của khái niệm không. Đây là chiều mà anti-corruption layer (ACL, chương 10) xử lý.

Chuyển từ REST sang message broker giảm coupling thời gian và vị trí, nhưng *không* giảm coupling định dạng hay ngữ nghĩa. Nhiều đội chuyển sang event rồi ngạc nhiên vì vẫn phải phối hợp release: họ đã giảm chiều này nhưng giữ nguyên chiều kia.

### 11.2.2 Sync và async: phụ thuộc về thời gian

Với lời gọi đồng bộ, khả năng phục vụ của bên gọi bị giới hạn bởi tích khả năng phục vụ của mọi bên trong chuỗi. Đây là suy luận xác suất trực tiếp, khi các lần hỏng là độc lập. Ba service cùng 99,9% gọi nối tiếp nhau cho chuỗi khoảng 99,7%, tức gần 26 giờ gián đoạn mỗi năm thay vì gần 9 giờ. Lời gọi bất đồng bộ qua broker cắt chuỗi này: bên gửi chỉ cần broker sống (với outbox ở mục 11.2.5 thì chỉ cần DB của chính nó; relay mới cần broker), và bên nhận xử lý khi sẵn sàng.

Cái giá của async là [eventual consistency](./appendix-a-glossary.md#eventual-consistency): trong một khoảng trễ, hai bên thấy trạng thái khác nhau. Câu hỏi quyết định vì vậy là câu hỏi nghiệp vụ: *người dùng có cần thấy kết quả ngay trong cùng request không?* Kiểm tra slot trống lúc đặt lịch cần câu trả lời ngay. Xác nhận lịch sau khi thanh toán chấp nhận trễ vài giây, miễn là bệnh nhân thấy trạng thái "đang xử lý".

### 11.2.3 Command, event, document: ba hướng phụ thuộc

*Enterprise Integration Patterns* (Hohpe & Woolf, 2003) phân biệt ba loại message ([enterpriseintegrationpatterns.com](#nguồn-tham-khảo)). *Command message* yêu cầu bên nhận thực hiện một hành động. *Event message* thông báo một việc đã xảy ra. *Document message* chuyển một khối dữ liệu, còn bên nhận tự quyết làm gì với nó.

Đọc theo Dependency Rule, ba loại này tạo ra hướng phụ thuộc khác nhau. Gửi command `ConfirmAppointment` nghĩa là bên gửi biết bên nhận có khả năng xác nhận, tức *bên gửi phụ thuộc bên nhận*. Phát event `PaymentCompleted` nghĩa là bên phát chỉ công bố sự thật của chính nó, không biết ai nghe, tức *bên nghe phụ thuộc bên phát* (vào ngôn ngữ đã công bố). Như vậy, để đặt phụ thuộc đúng hướng của context map, ta chọn loại message tương ứng. Ở mục 11.1 có hai lựa chọn async đều cắt được coupling thời gian. Lựa chọn thứ nhất là async command `ConfirmAppointment` gửi qua outbox: giữ đúng hướng của context map ở chương 10 (`payment` phụ thuộc `scheduling`). Lựa chọn thứ hai là `payment` phát event `PaymentCompleted`, còn `scheduling` tự quyết định xác nhận lịch khi nghe được. Bộ tài liệu chọn event, vì sự thật "đã thanh toán" thuộc về `payment` và có nhiều bên cần nó (`scheduling`, `notification`, báo cáo); với command, `payment` phải biết và gửi riêng cho từng bên, và mỗi bên nghe mới lại là một thay đổi ở `payment`. Cái giá là với luồng này, `scheduling` phụ thuộc vào *ngôn ngữ event đã công bố* của `payment` (một Published Language), tức `payment` là upstream. Thay đổi đó phải được ghi lên context map, không được để ngầm.

### 11.2.4 Domain event và integration event

Chương 5 đã giới thiệu domain event: sự kiện trong process, trong một context. [Integration event](./appendix-a-glossary.md#integration-event) là loại vượt boundary. Theo tài liệu kiến trúc microservices của Microsoft, integration event phải luôn bất đồng bộ và chỉ nên được phát khi thay đổi đã được lưu thành công ([learn.microsoft.com](#nguồn-tham-khảo)). Thường thì một handler của domain event sẽ chuyển nó thành integration event. Hai loại này cần được thiết kế riêng: domain event có thể chứa kiểu dữ liệu của lõi và thay đổi tự do, còn integration event là hợp đồng công khai, phải có version và chỉ thay đổi theo hướng tương thích. Đây là lý do có thể gọi event là port ở tầng hệ thống: bên phát sở hữu hợp đồng event giống như lõi sở hữu interface của port, còn broker chỉ là adapter có thể thay, giống như JPA là detail phía sau repository port.

### 11.2.5 Dual write, outbox và idempotent consumer

Phát integration event "sau khi lưu thành công" nghe đơn giản, nhưng có một khe hở. Commit DB rồi mới gửi lên broker: process chết giữa hai bước thì event mất. Gửi trước rồi mới commit: commit thất bại thì event về một việc không xảy ra đã bay đi. Đây là bài toán *dual write*, ghi vào hai hệ thống không chung transaction. Transactional outbox giải bài toán này như sau ([microservices.io](#nguồn-tham-khảo)): ghi event vào một bảng `outbox` *trong cùng transaction* với thay đổi nghiệp vụ, rồi một relay riêng đọc bảng và publish lên broker. Relay có thể là *polling publisher* (định kỳ query bảng) hoặc *transaction log tailing* (đọc log của DB).

Outbox đổi "có thể mất" thành "có thể trùng": relay chết sau khi publish nhưng trước khi đánh dấu đã gửi, nên lần chạy sau sẽ gửi lại. Vì vậy outbox luôn đi kèm idempotent consumer ([microservices.io](#nguồn-tham-khảo)). Consumer ghi ID của message đã xử lý vào một bảng trong cùng transaction với thay đổi nghiệp vụ. Trên PostgreSQL không thể bắt lỗi trùng khóa rồi chạy tiếp, vì lỗi unique violation làm hỏng cả transaction. Cách đúng là `INSERT ... ON CONFLICT DO NOTHING` rồi kiểm tra số dòng bị ảnh hưởng: bằng 0 nghĩa là message đã được xử lý và có thể bỏ qua. Hai pattern này phải được dạy và triển khai *thành cặp*.

Trong giai đoạn modular monolith, Spring Modulith cung cấp một cơ chế tương đương ở mức module: event publication registry ghi lại các event phát giữa module cùng trạng thái xử lý của chúng, và có thể đưa event ra broker bên ngoài (event externalization). Khi đã tách service, registry chỉ thay được outbox ở phía bên phát (nó vẫn ghi event cùng transaction với thay đổi nghiệp vụ); phía bên nhận vẫn cần idempotent consumer. `@ApplicationModuleListener` là cách viết gọn cho một listener bất đồng bộ, chạy trong transaction mới, sau khi transaction phát event commit ([tài liệu Spring Modulith](#nguồn-tham-khảo)).

### 11.2.6 Saga: nhất quán qua nhiều boundary

Khi một nghiệp vụ cần thay đổi trong nhiều boundary, ví dụ "đặt lịch có cọc" gồm giữ slot ở `scheduling` và thu cọc ở `payment`, không có một transaction nào bao được cả hai. Saga là chuỗi các local transaction, trong đó mỗi bước có một *compensating transaction* để bù khi bước sau thất bại. Khái niệm này đến từ bài báo "Sagas" của Garcia-Molina và Salem (SIGMOD 1987), vốn viết cho long-lived transaction bên trong một DBMS. Microservices là một cách áp dụng về sau ([microservices.io](#nguồn-tham-khảo)).

Có hai cách điều phối saga. *Choreography*: mỗi bên phát event, các bên khác nghe và phản ứng, không có trung tâm. *Orchestration*: một bộ điều phối ra lệnh cho từng bên thực hiện bước của mình. Nhược điểm chung của saga cần nói thẳng: compensation phải tự thiết kế cho từng bước, và saga không có isolation như ACID. Trong lúc saga đang chạy, các bên khác có thể nhìn thấy trạng thái trung gian, nên nghiệp vụ phải được mô hình hóa để chịu được điều đó, ví dụ trạng thái "đang giữ chỗ" thay vì "đã đặt".

### 11.2.7 Hợp đồng và tiến hóa

Integration event và API giữa các service là hợp đồng. Consumer-driven contract (Ian Robinson, 2006) đảo cách nghĩ thông thường: provider suy ra hợp đồng từ kỳ vọng của các consumer, nhờ đó biết phần nào thật sự được dùng và phát hiện thay đổi phá vỡ trước khi release ([martinfowler.com](#nguồn-tham-khảo)). Pact là công cụ phổ biến cho cách làm này, và đặc tả của nó đã đến phiên bản 4 ([GitHub](#nguồn-tham-khảo)). Về nguyên tắc tiến hóa định dạng: chỉ thêm field (không xóa, không đổi nghĩa); consumer bỏ qua field không biết; thay đổi phá vỡ thì tạo phiên bản mới, chạy song song phiên bản cũ.

## 11.3 Ví dụ thực tế

Luồng "thanh toán xong thì xác nhận lịch" sau khi thiết kế lại. Khoảng 3.000 thanh toán mỗi ngày, đỉnh 5 thanh toán mỗi giây. Yêu cầu: không mất event, xử lý trùng không gây hậu quả, `scheduling` ngừng vài phút không làm mất thanh toán.

```java
// payment service — ghi thanh toán + outbox trong CÙNG transaction
package com.clinic.payment.application;

import java.util.UUID;

public final class CompletePaymentService {
    private final Payments payments;
    private final Outbox outbox;                  // port; adapter ghi vào bảng outbox cùng DB

    public CompletePaymentService(Payments payments, Outbox outbox) {
        this.payments = payments; this.outbox = outbox;
    }

    public void complete(ProviderWebhook hook) {  // được bọc transaction ở cấu hình (chương 7)
        Payment p = payments.byProviderRef(hook.providerRef());
        p.markCompleted(hook.amount(), hook.paidAt());      // invariant: số tiền khớp
        payments.save(p);
        outbox.add(new PaymentCompletedV1(                  // integration event, có version
                UUID.randomUUID(), p.appointmentId(), p.amount(), hook.paidAt()));
    }
}
```

```sql
-- Bảng outbox; relay polling: lấy lô chưa gửi, khóa để chạy được nhiều instance relay
CREATE TABLE outbox (
  id            uuid PRIMARY KEY,
  event_type    text        NOT NULL,
  payload       jsonb       NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now(),
  published_at  timestamptz
);
-- Relay:
-- SELECT * FROM outbox WHERE published_at IS NULL ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED;
-- publish từng event lên broker (chờ broker xác nhận) rồi UPDATE outbox SET published_at = now() WHERE id = ?
-- Lưu ý: nhiều relay song song với SKIP LOCKED KHÔNG giữ thứ tự, và created_at là thời điểm
-- transaction bắt đầu, không phải thứ tự commit. Nếu consumer cần thứ tự theo appointmentId,
-- chạy một relay duy nhất hoặc phân vùng relay theo key.
```

```java
// scheduling — consumer idempotent: ghi ID đã xử lý trong cùng transaction với việc xác nhận
package com.clinic.scheduling.adapter.in.messaging;

@Component
class PaymentCompletedListener {
    private final ConfirmAppointment confirmAppointment;    // input port của scheduling
    private final ProcessedMessages processed;              // bảng processed_messages
    private final TransactionTemplate tx;
    // constructor ... (lược bớt)

    @RabbitListener(queues = "scheduling.payment-completed")   // cơ chế nhận: bộ RabbitMQ chuyên sâu
    void on(PaymentCompletedV1 event) {
        tx.executeWithoutResult(status -> {
            // INSERT ... ON CONFLICT DO NOTHING; 0 dòng = đã xử lý
            if (!processed.markIfFirst("scheduling", event.eventId())) return;
            confirmAppointment.confirm(new ConfirmCommand(
                    event.appointmentId(), event.amount(), event.paidAt()));
        });
    }
}
```

Quyết định quan trọng nhất trong ví dụ là `scheduling` *tự quyết* việc xác nhận khi nghe event. Nếu slot giữ chỗ đã hết hạn lúc event tới (vì `scheduling` vừa ngừng 10 phút), use case `confirm` trả về kết quả "hết hạn giữ chỗ", và một bước bù được kích hoạt: phát event `DepositRefundRequested` để `payment` hoàn cọc. Đây là saga dạng choreography với hai bước và một compensation. Nó đủ đơn giản để không cần bộ điều phối riêng. Nếu luồng có từ bốn bước trở lên với nhiều nhánh bù, orchestration sẽ dễ theo dõi hơn, vì khi đó trạng thái saga không còn đọc được từ một chỗ mà phải ghép từ log của nhiều service.

## 11.4 Trade-off & so sánh

| Kiểu tích hợp | Hướng phụ thuộc | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Sync request/response (REST, gRPC) | Bên gọi phụ thuộc bên nhận, cả thời gian lẫn vị trí | Cần kết quả ngay trong request (kiểm tra slot, báo giá) | Chuỗi dài; bên nhận hay ngừng; luồng không cần kết quả ngay | Thấp; dễ debug |
| Async command | Bên gửi phụ thuộc khả năng của bên nhận; không phụ thuộc thời gian | Giao việc cho một bên cụ thể làm sau (gửi SMS, xuất báo cáo) | Nhiều bên cần phản ứng: bên gửi phải biết hết | Trung bình (broker, retry) |
| Event + choreography | Bên nghe phụ thuộc ngôn ngữ của bên phát | Nhiều bên phản ứng độc lập; saga ngắn, 2–3 bước | Luồng dài, nhiều nhánh: khó thấy toàn cảnh | Trung bình–cao (theo dõi luồng qua tracing) |
| Saga orchestration | Bộ điều phối phụ thuộc các bên tham gia | Luồng dài, nhiều bước bù, cần theo dõi trạng thái tập trung | Luồng ngắn: thêm một thành phần không cần thiết | Cao (bộ điều phối là một hệ thống riêng) |

Khuyến nghị: dùng sync cho truy vấn cần kết quả ngay. Dùng event kèm outbox và idempotent consumer cho mọi thông báo thay đổi trạng thái giữa các context. Dùng choreography cho saga đến ba bước, và chuyển sang orchestration khi luồng dài hơn hoặc nghiệp vụ cần một nơi trả lời "đơn này đang ở bước nào". Điều sẽ làm thay đổi khuyến nghị này là đội chưa có observability cho luồng bất đồng bộ (tracing, theo dõi độ trễ hàng đợi). Lúc đó async sẽ chuyển độ phức tạp từ code sang vận hành, nơi đội chưa có công cụ để xử lý.

## 11.5 Best practices

**Phát integration event qua outbox, không phát trực tiếp trong code nghiệp vụ.** Cơ chế: loại bỏ khe hở dual write (mục 11.2.5). Không áp dụng cho event mà mất đi cũng chấp nhận được (log phân tích, metric), nơi phát trực tiếp rẻ hơn.

**Mọi consumer phải idempotent.** Cơ chế: outbox và broker giao "ít nhất một lần", nên trùng là chuyện bình thường, không phải ngoại lệ. Không cần với consumer của event mà mất hoặc trùng đều chấp nhận được (metric, analytics), khớp với ngoại lệ của mục trên. Nếu thao tác tự nhiên đã idempotent (đặt trạng thái thành X), vẫn nên ghi ID để có audit.

**Thiết kế integration event là hợp đồng công khai có version, tách khỏi domain event.** Cơ chế: domain event đổi theo lõi, còn integration event có nhiều consumer ngoài tầm kiểm soát. Gộp hai loại thì mỗi refactor lõi đều thành thay đổi phá vỡ. Không áp dụng trong modular monolith giai đoạn đầu, khi mọi consumer cùng repo và cùng release. Lúc đó có thể dùng chung, nhưng hãy tách trước khi tách service.

**Mỗi bước saga có timeout và compensation được thiết kế từ đầu.** Cơ chế: saga thiếu timeout sẽ treo ở trạng thái trung gian mãi mãi khi một bên im lặng. Không áp dụng cho bước không thể thất bại về nghiệp vụ, ví dụ ghi log.

## 11.6 Lỗi thường gặp trong production

**Bị trừ tiền nhưng lịch không xác nhận.** Triệu chứng: đối soát cuối ngày thấy thanh toán thành công mà lịch vẫn ở trạng thái giữ chỗ. Nguyên nhân gốc: dual write, tức commit DB rồi mới gửi event, và process bị kill giữa hai bước khi deploy. Phát hiện: query đối soát giữa hai bên; metric số dòng outbox chưa gửi (nếu đã có outbox). Khắc phục: outbox; job đối soát định kỳ như lưới an toàn.

**Bệnh nhân nhận hai SMS, lịch bị xác nhận hai lần.** Triệu chứng: log có hai lần xử lý cùng `eventId`. Nguyên nhân gốc: relay gửi lại sau khi restart, còn consumer không idempotent. Phát hiện: đếm số `eventId` được xử lý hơn một lần. Khắc phục: bảng `processed_messages` với khóa (consumer, eventId), ghi trong cùng transaction.

**Saga treo: tiền đã thu, lịch đã nhả, không ai hoàn cọc.** Triệu chứng: khiếu nại từ bệnh nhân sau vài ngày. Nguyên nhân gốc: thiếu compensation cho nhánh "giữ chỗ hết hạn trước khi thanh toán về". Phát hiện: query các thanh toán hoàn tất mà lịch không ở trạng thái xác nhận sau N phút. Khắc phục: mô hình hóa đủ nhánh bù; thêm timeout và một job quét trạng thái treo.

## 11.7 Câu hỏi Senior/Architect

1. Chuyển REST sang message broker giảm được chiều coupling nào, giữ nguyên chiều nào? *Ý chính: giảm thời gian và vị trí; giữ định dạng và ngữ nghĩa.*
2. Tính khả năng phục vụ của chuỗi ba service đồng bộ, mỗi service 99,9%. Hệ quả kiến trúc là gì? *Ý chính: tích xác suất; cắt chuỗi bằng async.*
3. Command và event tạo hướng phụ thuộc khác nhau thế nào? Dùng điều đó để đặt phụ thuộc theo context map ra sao? *Ý chính: bên gửi phụ thuộc bên nhận, so với bên nghe phụ thuộc bên phát.*
4. Giải thích dual write. Outbox đổi loại lỗi nào thành loại lỗi nào? *Ý chính: mất thành trùng; cặp với idempotent consumer.*
5. Saga thiếu isolation gây vấn đề gì về nghiệp vụ? Mô hình hóa thế nào để chịu được? *Ý chính: trạng thái trung gian hiển thị; trạng thái "đang giữ".*
6. Khi nào chọn orchestration thay vì choreography? *Ý chính: độ dài luồng, nhánh bù, nhu cầu theo dõi tập trung.*
7. Vì sao không nên dùng domain event làm integration event khi đã tách service? *Ý chính: hợp đồng công khai, version, consumer ngoài tầm kiểm soát.*

## Nguồn tham khảo

- Gregor Hohpe, "The Many Facets of Coupling", 2024 — https://www.enterpriseintegrationpatterns.com/ramblings/coupling_facets.html (truy cập 2026-10-07)
- Hohpe & Woolf, Enterprise Integration Patterns — Command Message — https://www.enterpriseintegrationpatterns.com/patterns/messaging/CommandMessage.html (truy cập 2026-10-07)
- Hohpe & Woolf, Enterprise Integration Patterns — Event Message — https://www.enterpriseintegrationpatterns.com/patterns/messaging/EventMessage.html (truy cập 2026-10-07)
- Hohpe & Woolf, Enterprise Integration Patterns — Document Message — https://www.enterpriseintegrationpatterns.com/patterns/messaging/DocumentMessage.html (truy cập 2026-10-07)
- Microsoft, "Domain events: design and implementation" — https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation (truy cập 2026-10-07)
- Chris Richardson, "Pattern: Transactional outbox" — https://microservices.io/patterns/data/transactional-outbox.html (truy cập 2026-10-07)
- Chris Richardson, "Pattern: Idempotent Consumer" — https://microservices.io/patterns/communication-style/idempotent-consumer.html (truy cập 2026-10-07)
- Chris Richardson, "Pattern: Saga" — https://microservices.io/patterns/data/saga.html (truy cập 2026-10-07)
- Garcia-Molina & Salem, "Sagas", SIGMOD 1987 — https://www.cs.princeton.edu/research/techreps/598 (truy cập 2026-10-07)
- Spring Modulith Reference — Events — https://docs.spring.io/spring-modulith/reference/events.html (truy cập 2026-10-07)
- Ian Robinson, "Consumer-Driven Contracts", 2006 — https://martinfowler.com/articles/consumerDrivenContracts.html (truy cập 2026-10-07)
- Pact Specification — https://github.com/pact-foundation/pact-specification (truy cập 2026-10-07)
