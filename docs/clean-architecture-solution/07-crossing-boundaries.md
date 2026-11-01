---
title: "Xuyên boundary: transaction, lỗi, validation và cross-cutting concern"
chapter: 7
status: final
updated: 2026-10-11
---

# 7. Xuyên boundary: transaction, lỗi, validation và cross-cutting concern

> **Tóm tắt** — Có ranh giới rõ cho use case, entity và adapter mới chỉ xong phần dễ. Phần khó là những thứ đi xuyên qua mọi ranh giới: [transaction boundary](./appendix-a-glossary.md#transaction-boundary), lỗi, validation, phân quyền, logging. Phần lớn ý kiến "Clean Architecture khó làm trong Spring" thực chất là khó đặt các [cross-cutting concern](./appendix-a-glossary.md#cross-cutting-concern) này. Chương này đặt từng concern vào đúng vị trí và giải thích bằng cơ chế. Đọc xong, bạn có thể quyết định mở transaction ở đâu, dịch lỗi ở đâu, phân quyền ở đâu, và biết bẫy nào của `@Transactional` đang chờ sẵn.
>
> **Tiền đề** — [Chương 4](./04-use-cases.md), [Chương 5](./05-entities-domain-model.md), [Chương 6](./06-adapters-frameworks.md).
>
> **Câu hỏi chương này trả lời**
> - Vì sao transaction thuộc về use case, và làm sao áp nó mà lõi không biết Spring?
> - Lỗi nên là exception hay giá trị trả về, và dịch sang HTTP ở đâu?
> - Phân quyền là chuyện của adapter hay của nghiệp vụ?
> - Logging và metrics có được nằm trong lõi không?

**Luận điểm của chương**: transaction thuộc về use case, không thuộc repository hay controller; phần lớn sự "khó" của Clean Architecture thực ra là khó đặt các concern xuyên tầng.

## 7.1 Khái niệm & bài toán gốc

Use case "xác nhận thanh toán" phải làm ba việc: đánh dấu lịch hẹn là đã xác nhận, ghi một bản ghi thanh toán, và gửi SMS cho bệnh nhân. Ở codebase cũ, mỗi repository method mang `@Transactional` riêng. Một sự cố mạng xảy ra giữa bước một và bước hai: lịch hẹn đã "xác nhận" nhưng không có bản ghi thanh toán. Bộ phận kế toán phát hiện chênh lệch sau hai tuần.

Đây là bài toán ranh giới nhất quán. Thay đổi nào phải cùng thành công hoặc cùng thất bại? Câu trả lời đến từ nghiệp vụ: "xác nhận" và "ghi thanh toán" là một hành động duy nhất của hệ thống, tức một use case. Gửi SMS lại không thuộc cùng ranh giới, vì SMS không thể rollback, và không ai muốn hủy xác nhận thanh toán chỉ vì nhà mạng chậm. Ba concern này đi xuyên qua các tầng theo ba cách khác nhau. Đó là lý do chúng cần được đặt chỗ có chủ đích. Cũng vì vậy mà phần lớn tranh cãi "Clean Architecture khó làm trong Spring" tập trung ở đây: sơ đồ vòng tròn cho biết dependency đi về đâu, nhưng không nói transaction, quyền hay lỗi đặt ở đâu. Mỗi concern này chạm cả adapter lẫn lõi, nên mọi đội đều phải tự quyết vị trí cho chúng.

## 7.2 Cơ chế hoạt động

### 7.2.1 Transaction ở mức use case

Có ba chỗ có thể mở transaction, và mỗi chỗ tạo ra một ranh giới nhất quán khác nhau. Mở ở *repository method*: mỗi lần lưu là một transaction ([unit of work](./appendix-a-glossary.md#unit-of-work) thu nhỏ về từng lệnh ghi), nên một use case ghi hai aggregate có thể dừng giữa chừng như ở mục 7.1. Mở ở *controller*: transaction bao cả việc parse JSON, gọi dịch vụ ngoài và serialize response, nên giữ connection DB lâu hơn cần thiết, và cùng một use case gọi từ batch sẽ không có transaction. Mở ở *use case*: ranh giới nhất quán trùng với ranh giới của hành động nghiệp vụ, và mọi driving adapter (web, batch, listener) đều nhận cùng bảo đảm.

Kết luận này còn có một hệ quả: use case không nên gọi dịch vụ ngoài chậm bên trong transaction. Một lời gọi cổng thanh toán mất 2 giây sẽ giữ một connection DB suốt 2 giây đó. Với 15 request mỗi giây và mỗi request giữ connection 2 giây, hệ thống cần khoảng 30 connection cùng lúc. Pool 20 connection sẽ cạn, và request thứ 21 phải chờ. Cách tách: gọi dịch vụ ngoài *trước* (với idempotency key), rồi mở transaction ngắn để ghi kết quả; hoặc ghi ý định vào outbox trong transaction rồi xử lý bất đồng bộ (chương 11).

### 7.2.2 Ba cách áp transaction mà không để Spring vào lõi

**(a) `@Transactional` trên class interactor.** Đơn giản nhất. Lõi phụ thuộc một annotation của Spring, và hành vi phụ thuộc proxy (chương 6, mục 6.2.6). Chấp nhận được nếu team hiểu các bẫy ở mục 7.2.3.

**(b) Decorator ở tầng cấu hình.** Interactor là Java thuần. Một class trong package cấu hình (ngoài lõi) bọc nó bằng `TransactionTemplate` của Spring. Lõi không biết transaction tồn tại, còn test lõi dùng thẳng interactor. Chi phí là thêm một class decorator cho mỗi use case, hoặc một decorator generic nếu các use case có chung input port.

**(c) Port do lõi định nghĩa.** Lõi khai báo `interface TransactionRunner { <T> T inTransaction(Supplier<T> work); }`, và adapter implement nó bằng `TransactionTemplate`. Use case gọi `tx.inTransaction(...)` tường minh. Cách này cho use case quyền chọn *phần nào* nằm trong transaction, ví dụ gọi cổng thanh toán ngoài transaction rồi mới ghi. Cái giá là chuyện hạ tầng hiện diện tường minh trong code của use case.

### 7.2.3 Hai bẫy của `@Transactional`

**Checked exception không rollback.** Theo tài liệu Spring Framework, mặc định chỉ `RuntimeException` và `Error` mới kích hoạt rollback. Checked exception thì không, và hành vi này không đổi ở Spring 7. Từ Spring 6.2 có thể đổi mặc định cho toàn ứng dụng bằng `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)` ([docs.spring.io](#nguồn-tham-khảo)). Nếu domain dùng checked exception cho lỗi nghiệp vụ (ví dụ `SlotUnavailableException extends Exception`), một use case ném lỗi giữa chừng sẽ *commit* phần đã ghi. Lúc đó bạn sẽ thấy một trạng thái nửa vời mà không có log lỗi nào gợi ý về transaction.

**Self-invocation bỏ qua proxy.** `@Transactional` hoạt động qua proxy do Spring tạo bao quanh bean. Một method gọi method khác trong *cùng* object thì gọi thẳng trên `this`, không qua proxy, nên annotation trên method được gọi không có tác dụng. Cơ chế proxy được trình bày ở [chương 6 bộ Design Pattern](../design-patterns-first-principles/06-wrapping-behavior.md). Ở đây chỉ cần hệ quả: đừng tách một use case thành hai method public rồi mong method thứ hai có transaction riêng.

### 7.2.4 Lỗi: exception hay giá trị

Lỗi nghiệp vụ *dự kiến được* ("slot đã có người", "thẻ bị từ chối") là một phần của hợp đồng use case. Biểu diễn chúng bằng sealed result như ở chương 4 khiến compiler buộc adapter xử lý mọi nhánh. Vi phạm invariant (entity bị gọi sai) là lỗi lập trình hoặc lỗi race condition, nên dùng unchecked exception. Lỗi hạ tầng (DB mất kết nối) không phải chuyện của lõi: adapter để chúng nổi lên tới tầng ngoài cùng.

Việc dịch sang HTTP thuộc adapter web. Một `@RestControllerAdvice` ánh xạ exception của lõi sang mã HTTP và body `ProblemDetail` (định dạng lỗi chuẩn mà Spring hỗ trợ sẵn), còn sealed result được dịch ngay trong controller bằng `switch`. Lõi không bao giờ biết mã 409 hay 422 là gì: "slot bị chiếm" có thể là 409 trên REST, là một mã lỗi gRPC trên kênh khác, và là một dòng log trong batch.

### 7.2.5 Validation nhiều lớp

Validation có ba lớp, mỗi lớp trả lời một câu hỏi khác nhau. *Cú pháp* (adapter): JSON có đúng hình dạng không, chuỗi có phải UUID không. *Ngữ nghĩa giá trị* (value object): khoảng thời gian có hợp lệ không, số tiền có âm không. *Rule nghiệp vụ* (entity, use case): bác sĩ có nhận thêm được không, có quá hạn đặt không. Gộp ba lớp vào một chỗ sinh ra hai lỗi điển hình: rule nghiệp vụ nằm trong annotation của DTO nên batch bỏ qua được, hoặc lõi phải kiểm tra lại định dạng chuỗi mà adapter đã kiểm tra rồi.

### 7.2.6 Xác thực, phân quyền và cross-cutting còn lại

*Authentication* (bạn là ai) là chuyện của adapter. Token, session và OAuth là detail. Kết quả của nó được đưa vào lõi dưới dạng một giá trị đơn giản, ví dụ `Actor(userId, roles)` nằm trong request model. *Authorization* chia làm hai loại. Phân quyền thô theo endpoint ("chỉ nhân viên được gọi API quản trị") thuộc adapter. Phân quyền theo dữ liệu ("bác sĩ chỉ xem hồ sơ bệnh nhân của mình", "lễ tân chỉ hủy lịch ở chi nhánh mình") là *rule nghiệp vụ*. Nó phải nằm trong use case hoặc domain, vì nó phải đúng cho mọi kênh vào. Để rule loại này trong annotation của controller nghĩa là một batch hoặc một listener mới có thể vô tình bỏ qua nó.

Với logging, metrics và tracing, quan điểm của bộ tài liệu này là thực dụng. Ghi log bằng SLF4J trong lõi được chấp nhận, vì đó là một API facade ổn định, gần như không bao giờ đổi, nên phụ thuộc vào nó không tạo chi phí thay đổi (chương 1). Metrics và tracing thì nên đặt ở decorator hoặc adapter. Chúng gắn với hạ tầng giám sát cụ thể, và vị trí tự nhiên của chúng là quanh lời gọi use case, nơi đo được thời gian và kết quả của cả hành động nghiệp vụ.

## 7.3 Ví dụ thực tế

Use case "xác nhận thanh toán" chạy khi cổng thanh toán gọi webhook về, khoảng 3.000 lần mỗi ngày. Yêu cầu: lịch hẹn và bản ghi thanh toán cùng commit; SMS gửi sau commit; xung đột đồng thời thì retry tối đa 3 lần.

```java
// config/SchedulingTransactionConfig.java — decorator ngoài lõi, lõi không biết Spring TX
package com.clinic.scheduling.config;

import com.clinic.scheduling.application.*;
import org.springframework.context.annotation.*;
import org.springframework.transaction.support.TransactionTemplate;

@Configuration
class SchedulingTransactionConfig {

    @Bean
    ConfirmPaymentService confirmPaymentService(DoctorScheduleRepository schedules, PaymentRecords payments,
                                                DomainEventPublisher events, Clock clock) {
        return new ConfirmPaymentService(schedules, payments, events, clock);
    }

    @Bean
    ConfirmPayment confirmPayment(ConfirmPaymentService core, TransactionTemplate tx) {
        return command -> {
            for (int attempt = 1; ; attempt++) {
                try {
                    return tx.execute(status -> core.confirm(command));   // 1 use case = 1 TX
                } catch (ConcurrentScheduleChangeException e) {   // adapter dùng saveAndFlush và dịch
                    if (attempt == 3) throw e;                    // OptimisticLockingFailureException; retry có giới hạn
                }
            }
        };
    }
}
```

```java
// application/ConfirmPaymentService.java — Java thuần, test bằng new
package com.clinic.scheduling.application;

public final class ConfirmPaymentService {   // public để cấu hình ngoài lõi khởi tạo được
    private final DoctorScheduleRepository schedules;
    private final PaymentRecords payments;
    private final DomainEventPublisher events;     // port; adapter phát SAU commit
    private final Clock clock;

    // constructor public nhận 4 port ...

    public Result confirm(ConfirmPaymentCommand cmd) {
        if (!cmd.actor().canConfirmPaymentsFor(cmd.clinicId()))          // authZ theo dữ liệu
            return new Result.Forbidden();
        DoctorSchedule schedule = schedules.scheduleContaining(cmd.appointmentId());
        schedule.confirm(cmd.appointmentId(), clock.instant());          // invariant: hold còn hạn
        payments.record(cmd.appointmentId(), cmd.amount(), cmd.providerRef());
        schedules.save(schedule);
        events.publishAfterCommit(schedule.pullEvents());                // SMS không nằm trong TX
        return new Result.Confirmed();
    }
    // sealed interface Result { Confirmed, Forbidden, ... }
}
```

```java
// adapter/in/web/ProblemMapping.java — dịch lỗi của lõi sang HTTP tại adapter.
// HoldExpiredException do entity ném trong confirm(): xác nhận một hold đã hết hạn là vi phạm invariant.
// Muốn coi đây là lỗi dự kiến, use case kiểm tra trước và trả Result.HoldExpired (mục 7.2.4).
@RestControllerAdvice
class ProblemMapping {
    @ExceptionHandler(HoldExpiredException.class)
    ProblemDetail holdExpired(HoldExpiredException e) {
        var p = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, "Hết thời gian giữ chỗ");
        p.setProperty("appointmentId", e.appointmentId().toString());
        return p;
    }
}
```

`publishAfterCommit` được hiện thực ở adapter: nó đăng ký phát event khi transaction commit thành công, ví dụ qua cơ chế transaction event listener của Spring. Nếu SMS phải được bảo đảm gửi kể cả khi process chết ngay sau commit, cần outbox thay vì phát trong bộ nhớ. Đó là nội dung chương 11.

## 7.4 Trade-off & so sánh

| Nơi đặt transaction | Cơ chế | Khi nào thắng | Khi nào thua | Rủi ro vận hành |
|---|---|---|---|---|
| Repository method | Mỗi lần lưu một TX | Use case chỉ ghi một aggregate | Use case ghi nhiều thứ: trạng thái nửa vời | Dữ liệu không nhất quán, khó phát hiện |
| Controller | TX bao toàn bộ request | Ứng dụng chỉ có một kênh web, request ngắn, không gọi dịch vụ ngoài | Batch hoặc listener không có TX; TX giữ connection khi serialize hoặc gọi ngoài | Cạn connection pool |
| `@Transactional` trên interactor | Proxy Spring quanh use case | Team hiểu bẫy proxy; muốn ít code | Checked exception; self-invocation; test bằng `new` không có TX | Trung bình: commit nửa vời khi ném checked exception, không có log báo hiệu |
| Decorator ngoài lõi (`TransactionTemplate`) | Bọc input port ở cấu hình | Lõi thuần; cần retry hoặc metrics quanh use case | Nhiều use case có chữ ký khác nhau: nhiều decorator | Thấp: lõi test được bằng `new`, TX tường minh ở cấu hình |
| Port `TransactionRunner` trong lõi | Use case tự chọn phần nằm trong TX | Use case phải gọi dịch vụ ngoài trước rồi mới ghi | Concern hạ tầng lộ trong code use case | Thấp, nhưng phải kỷ luật |

Khuyến nghị: mặc định dùng decorator ngoài lõi. Chuyển sang port `TransactionRunner` cho những use case phải gọi dịch vụ ngoài chậm. Chỉ dùng `@Transactional` trên interactor khi team chấp nhận phụ thuộc Spring trong lõi, và trong trường hợp đó bật `rollbackOn = ALL_EXCEPTIONS`. Điều sẽ làm thay đổi khuyến nghị này là một codebase lớn đã dùng `@Transactional` khắp nơi. Chuyển sang decorator không đáng nếu không có vấn đề cụ thể. Chỉ cần thêm rule kiểm tra bẫy checked exception.

## 7.5 Best practices

**Một use case, một transaction.** Cơ chế: ranh giới nhất quán trùng ranh giới hành động nghiệp vụ, nên mọi kênh vào nhận cùng bảo đảm. Không áp dụng cho use case xử lý lô lớn (nhập 10.000 lịch). Loại đó cần chia thành nhiều transaction nhỏ có điểm khôi phục, vì một transaction khổng lồ khóa lâu và rollback đắt.

**Không gọi dịch vụ ngoài chậm bên trong transaction DB.** Cơ chế: mỗi giây chờ mạng là một giây giữ connection; pool cạn thì mọi request khác bị chặn. Không áp dụng cho lời gọi nội bộ nhanh và có SLA chặt (dưới vài mili giây), nơi lợi ích của sự đơn giản vượt rủi ro.

**Phân quyền theo dữ liệu là rule nghiệp vụ.** Cơ chế: rule nằm ở controller thì mỗi kênh mới phải nhớ lặp lại nó; nằm ở use case thì đúng cho mọi kênh. Không áp dụng cho phân quyền thô theo vai trò ở cổng vào, thứ có thể để ở adapter hoặc gateway.

**Nếu dùng `@Transactional`, đổi mặc định rollback cho mọi exception.** Cơ chế: loại bỏ bẫy checked exception commit dữ liệu nửa vời. Không áp dụng nếu hệ thống *cố ý* commit khi gặp một lỗi nghiệp vụ nào đó (kiểu EJB). Trường hợp hiếm này nên được ghi thành ADR.

## 7.6 Lỗi thường gặp trong production

**Dữ liệu nửa vời sau lỗi nghiệp vụ.** Triệu chứng: lịch hẹn ở trạng thái "đã xác nhận" nhưng thiếu bản ghi thanh toán, và log có `PaymentMismatchException`. Nguyên nhân gốc: exception là checked, nên `@Transactional` commit thay vì rollback. Phát hiện: query đối soát giữa hai bảng; grep các class exception kế thừa `Exception` mà không kế thừa `RuntimeException` trong lõi. Khắc phục: đổi sang unchecked exception hoặc bật `rollbackOn = ALL_EXCEPTIONS`; thêm test tích hợp chứng minh rollback.

**Cạn connection pool vào giờ cao điểm.** Triệu chứng: p99 tăng vọt, log báo timeout khi lấy connection, trong khi CPU của DB thấp. Nguyên nhân gốc: use case gọi cổng thanh toán trong transaction, connection bị giữ trong lúc chờ mạng. Phát hiện: metric số luồng đang chờ connection của pool (HikariCP xuất metric này qua Micrometer), đối chiếu với latency của cổng thanh toán. Khắc phục: tách lời gọi ngoài khỏi transaction (mục 7.2.1), đặt timeout cho client.

**Transaction "biến mất" sau khi refactor.** Triệu chứng: sau khi tách một method thành hai, lỗi giữa chừng không còn rollback nữa. Nguyên nhân gốc: khi refactor, `@Transactional` bị chuyển từ method public được gọi từ bên ngoài xuống method được gọi qua `this` (self-invocation), nên không còn proxy nào mở transaction. Phát hiện: test tích hợp ném lỗi giữa use case rồi kiểm tra DB. Khắc phục: transaction đặt ở decorator hoặc port, không dựa vào annotation trên method nội bộ.

## 7.7 Câu hỏi Senior/Architect

1. So sánh ba vị trí mở transaction: repository, controller, use case. Vị trí nào cho ranh giới nhất quán đúng, vì sao? *Ý chính: trùng ranh giới hành động nghiệp vụ; mọi kênh vào.*
2. Vì sao checked exception có thể làm hỏng dữ liệu trong ứng dụng Spring? Có cách sửa toàn cục không? *Ý chính: mặc định rollback; `rollbackOn` từ 6.2.*
3. Use case cần gọi cổng thanh toán rồi ghi DB. Thiết kế transaction thế nào để không cạn pool? *Ý chính: gọi ngoài TX với idempotency key; hoặc outbox.*
4. "Bác sĩ chỉ xem bệnh nhân của mình" đặt ở `@PreAuthorize` của controller có đủ không? *Ý chính: không; rule theo dữ liệu thuộc use case.*
5. Lỗi nào nên là sealed result, lỗi nào nên là exception? *Ý chính: dự kiến được thì là result; vi phạm invariant hoặc hạ tầng thì là exception.*
6. SLF4J trong lõi có vi phạm Dependency Rule không? Lập luận theo chi phí thay đổi. *Ý chính: facade ổn định; metrics và tracing thì ở decorator.*
7. Vì sao SMS không nằm trong transaction của "xác nhận thanh toán"? Nếu bắt buộc phải gửi được thì sao? *Ý chính: không rollback được; phát sau commit; outbox.*

## Nguồn tham khảo

- Spring Framework Reference — Using `@Transactional` — https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html (truy cập 2026-10-07)
- Martin Fowler, *Patterns of Enterprise Application Architecture*, Addison-Wesley, 2002 (Unit of Work, Service Layer) — https://martinfowler.com/books/eaa.html (truy cập 2026-10-07)
