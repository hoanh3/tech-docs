---
title: "Use case là đơn vị kiến trúc: interactor, port vào/ra, presenter"
chapter: 4
status: final
updated: 2026-10-11
---

# 4. Use case là đơn vị kiến trúc: interactor, port vào/ra, presenter

> **Tóm tắt** — Service class 3.000 dòng không do lười mà sinh ra: nó sinh ra vì layered không có chỗ riêng cho [application business rules](./appendix-a-glossary.md#application-business-rules). Chương này đặt [use case](./appendix-a-glossary.md#use-case) làm đơn vị kiến trúc: mỗi hành động của hệ thống là một [interactor](./appendix-a-glossary.md#interactor) với hợp đồng vào ra rõ ràng. Chương cũng phân tích có nên làm đủ hình thức input port, output port và [presenter](./appendix-a-glossary.md#presenter) của Clean Architecture không. Đọc xong, bạn có thể tách một service class phình to thành các use case, quyết định có cần presenter không, và viết test use case không cần Spring.
>
> **Tiền đề** — [Chương 2](./02-dependency-rule.md) (port, ownership của interface), [Chương 3](./03-architecture-family.md) (BCE, Hexagonal).
>
> **Câu hỏi chương này trả lời**
> - Application business rule khác enterprise business rule ở đâu, và mỗi loại nằm chỗ nào?
> - Vì sao một use case nên là một class?
> - Khi nào cần presenter, khi nào trả về giá trị là đủ?
> - Use case có được gọi use case khác không?

**Luận điểm của chương**: use case, không phải entity hay controller, là đơn vị mà kiến trúc nên "hét lên"; mỗi use case là một ranh giới giao dịch và một ranh giới test.

## 4.1 Khái niệm & bài toán gốc

Quay lại `AppointmentService` ở chương 1. Sau hai năm, nó có 22 public method: `book`, `cancel`, `reschedule`, `confirmArrival`, `markNoShow`, `exportDailyReport`, và nhiều method khác. Constructor nhận 11 dependency. Mỗi method chỉ dùng hai hoặc ba trong số đó, nhưng test của bất kỳ method nào cũng phải dựng đủ 11. Hai kỹ sư sửa `cancel` và `exportDailyReport` trong cùng tuần thì conflict ở cùng một file. Không ai làm gì sai. Service class đơn giản là nơi duy nhất trong layered để đặt logic điều phối.

Gốc rễ là layered có tầng cho dữ liệu (repository), tầng cho giao tiếp (controller), nhưng không có đơn vị nào tương ứng với *hành động của hệ thống*. Martin phân biệt hai loại rule nghiệp vụ ([*Clean Architecture*, chương 20](#nguồn-tham-khảo)). [Enterprise business rules](./appendix-a-glossary.md#enterprise-business-rules) như "bác sĩ không nhận hai ca chồng giờ" vẫn đúng nếu không có phần mềm. Application business rules như "đặt lịch qua app thì giữ chỗ 15 phút chờ thanh toán, hết hạn thì nhả" chỉ có nghĩa trong ứng dụng này. Theo định nghĩa level ở chương 1, use case gần I/O hơn entity nên có level thấp hơn. Nó đổi khi luồng ứng dụng đổi, còn entity đổi khi nghiệp vụ cốt lõi đổi.

## 4.2 Cơ chế hoạt động

### 4.2.1 Một use case, một class

Use case là một hành động mà hệ thống thực hiện cho một actor: "bệnh nhân đặt lịch", "lễ tân xác nhận đến khám". Trong code, mỗi use case là một interactor. Interactor nhận [request model](./appendix-a-glossary.md#request-model--response-model), nạp entity qua port, gọi rule trên entity, lưu lại, rồi trả kết quả.

Vì sao một class cho mỗi use case thay vì một service gom nhiều use case? Lý do là SRP ở mức class: một class chỉ nên có một nhóm người (actor) gây ra thay đổi. CCP (chương 2) áp dụng tiếp ở mức package khi gom các use case cùng thay đổi vào một chỗ. Hai use case `cancel` và `exportDailyReport` thay đổi vì những lý do khác nhau, do những người khác nhau yêu cầu (bộ phận chăm sóc khách hàng so với kế toán). Đặt chung một class nghĩa là mỗi thay đổi của một bên đều có rủi ro làm vỡ bên kia. Tách ra cho ba lợi ích có thể kiểm chứng. Constructor chỉ nhận dependency thật sự dùng. Test chỉ dựng đúng những gì cần. Danh sách class trong package `application` chính là mục lục chức năng của hệ thống. Lợi ích cuối là ý của Martin khi ông dẫn lại phụ đề "A Use Case Driven Approach" của Jacobson để lập luận rằng kiến trúc phải "hét lên" use case ([*Clean Architecture*, chương 21](#nguồn-tham-khảo)).

### 4.2.2 Input port: interface cho use case có cần không

Input port là interface mà interactor implement và controller gọi. Có interface này, controller phụ thuộc vào abstraction, nên test controller có thể thay use case bằng stub, và có thể bọc use case bằng decorator (log, metric, retry) mà controller không biết.

Tuy vậy, theo chương 2, interface chỉ bắt buộc ở nơi hướng phụ thuộc phải đảo. Controller nằm ở vòng ngoài và gọi vào trong, nên mũi tên vốn đã đúng chiều khi controller nhắc tên class interactor. Input port vì vậy là *tùy chọn*: giá trị của nó là testability của controller và khả năng thay hiện thực, không phải tính đúng đắn của Dependency Rule. Nhiều team bỏ input port và cho controller gọi thẳng class interactor. Đây là một dạng [partial boundary](./appendix-a-glossary.md#partial-boundary) hợp lệ (boundary làm một phần để giảm chi phí, xem chương 13).

### 4.2.3 Output port và presenter: hai cách trả kết quả

Ở hình thức đầy đủ của mô hình input/output port, use case không trả giá trị. Thay vào đó, use case gọi một *output port* (output boundary), và presenter implement port đó, chuyển response model thành view model. Lý do gốc: nếu use case trả về một object cho controller, controller phải biết cấu trúc kết quả *và* quyết định hiển thị thế nào. Khi kết quả có nhiều nhánh (thành công, hết chỗ, bác sĩ nghỉ), logic rẽ nhánh hiển thị dễ bị đặt vào controller. Với presenter, use case gọi `presenter.slotUnavailable(...)` hay `presenter.booked(...)`, còn presenter chịu trách nhiệm cho từng kênh.

Trong một ứng dụng web request/response, việc trả về một response model là tương đương về mặt phụ thuộc. Use case trả kiểu thuộc vòng trong, controller ở vòng ngoài đọc kiểu đó, mũi tên vẫn hướng vào. Cái mất đi là use case không còn điều khiển được việc *trình bày khi nào*. Mất mát này chỉ đáng kể khi kết quả được đẩy dần (streaming, server-sent events), khi một use case phục vụ nhiều kênh với hình dạng kết quả rất khác nhau, hoặc khi các nhánh kết quả nhiều tới mức controller thành nơi chứa logic. Với Java 21, một sealed interface cho kết quả cộng với `switch` pattern matching ở controller giải quyết phần lớn vấn đề "nhiều nhánh" mà không cần presenter.

### 4.2.4 Request và response model

Request model là record chứa đúng dữ liệu use case cần, dùng kiểu của lõi: `DoctorId`, `TimeSlot`, không dùng `String` thô từ JSON. Response model cũng là record, chỉ chứa dữ liệu kết quả. Cả hai không bao giờ chứa kiểu của framework (`HttpServletRequest`, `Pageable`) hay JPA entity, như đã lập luận ở chương 2. Chúng cũng không nên là domain entity: trả entity ra cho adapter là được phép theo Dependency Rule, nhưng nó mời adapter gọi method thay đổi trạng thái của entity bên ngoài transaction của use case.

### 4.2.5 Command và query ở mức use case

[CQS](./appendix-a-glossary.md#cqs), do Bertrand Meyer đặt tên trong *Object-Oriented Software Construction*, nói rằng một method hoặc thay đổi trạng thái, hoặc trả dữ liệu, không làm cả hai. Fowler ghi nhận Meyer khá nghiêm ngặt về điểm này, và cũng thừa nhận có ngoại lệ thực dụng như `pop` của stack ([martinfowler.com](#nguồn-tham-khảo)). Áp lên use case, CQS chia use case thành hai loại có nhu cầu khác nhau. Use case *command* (đặt, hủy, đổi lịch) cần entity, invariant và transaction ghi. Use case *query* (xem lịch trống, báo cáo ngày) không đổi trạng thái nên không cần đi qua entity. Nó có thể đọc thẳng một port trả về DTO tối ưu cho việc hiển thị.

Phân biệt này rẻ và có lợi ngay: query không phải nạp [aggregate](./appendix-a-glossary.md#aggregate) (cụm object lưu cùng nhau, chương 5) đầy đủ rồi map ngược ra DTO. Nó cũng là bước đầu của CQRS, nhưng CQRS thật sự (mô hình đọc và ghi tách riêng, có thể khác storage) là quyết định ở tầng hệ thống, xem chương 12.

### 4.2.6 Use case gọi use case

`RescheduleAppointment` gọi `CancelAppointment` rồi gọi `BookAppointment` nghe có vẻ tái sử dụng tốt, nhưng nó tạo ra ba vấn đề. Thứ nhất là transaction. Mỗi use case là một ranh giới transaction, vì use case là đơn vị nhỏ nhất phải hoàn tất trọn vẹn hoặc không gì cả (giữ chỗ *và* lưu lịch). Transaction mở khi lời gọi vào use case và commit khi use case trả về, thông qua một decorator bọc quanh input port (chương 7). Gọi lồng use case trong use case làm ranh giới này mờ đi. Thứ hai là side effect lặp: cả hai use case con đều gửi thông báo, nên bệnh nhân nhận hai email "đã hủy" và "đã đặt" thay vì một email "đã đổi lịch". Thứ ba là coupling: thay đổi luồng của `CancelAppointment` sẽ làm đổi hành vi của `Reschedule` mà không ai để ý.

Cách thay thế: phần dùng chung thật sự là rule nghiệp vụ, nên đưa nó xuống entity hoặc domain service (chương 5). Mỗi use case tự điều phối luồng của mình. Ngoại lệ hợp lý là một use case "điều phối" thuần túy gọi nhiều use case *độc lập* trong các transaction riêng, ví dụ một batch job. Nhưng khi đó nó đã là một adapter phía vào (driving adapter), không còn là use case nữa.

## 4.3 Ví dụ thực tế

Use case "bệnh nhân đặt lịch qua app": giữ chỗ 15 phút chờ thanh toán. Hệ thống xử lý khoảng 3.000 lượt đặt mỗi ngày, dồn vào khung 7–9 giờ sáng, nên hai bệnh nhân tranh cùng một slot là chuyện thường ngày; chương 5 xử lý điều này bằng optimistic locking. Kết quả có ba nhánh, nên dùng sealed interface thay cho presenter.

```java
// application/BookAppointment.java — input port (giữ lại để decorator/test controller)
package com.clinic.scheduling.application;

import com.clinic.scheduling.domain.*;
import java.time.Instant;
import java.time.LocalDate;
import java.util.List;

public interface BookAppointment {
    BookingResult book(BookAppointmentCommand command);

    static BookAppointment create(com.clinic.scheduling.application.port.out.DoctorScheduleRepository schedules,
                                  java.time.Clock clock) {
        return new BookAppointmentService(schedules, clock);    // factory cho cấu hình ở vòng ngoài
    }

    record BookAppointmentCommand(PatientId patient, DoctorId doctor, TimeSlot slot) { }

    sealed interface BookingResult {
        record Held(AppointmentId id, Instant holdUntil) implements BookingResult { }
        record SlotUnavailable(List<TimeSlot> alternatives) implements BookingResult { }
        record DoctorOff(LocalDate day) implements BookingResult { }
    }
}
```

```java
// application/BookAppointmentService.java — interactor
package com.clinic.scheduling.application;

import com.clinic.scheduling.application.port.out.*;
import com.clinic.scheduling.domain.*;
import java.time.*;

final class BookAppointmentService implements BookAppointment {
    private static final Duration HOLD = Duration.ofMinutes(15);   // application rule
    private final DoctorScheduleRepository schedules;
    private final Clock clock;

    BookAppointmentService(DoctorScheduleRepository schedules, Clock clock) {
        this.schedules = schedules; this.clock = clock;
    }

    @Override
    public BookingResult book(BookAppointmentCommand cmd) {
        DoctorSchedule schedule = schedules.scheduleOf(cmd.doctor(), cmd.slot().day());
        if (schedule.isOff()) return new BookingResult.DoctorOff(cmd.slot().day());
        if (!schedule.canAccept(cmd.slot()))                     // enterprise rule (chương 5)
            return new BookingResult.SlotUnavailable(schedule.nearestFree(cmd.slot(), 3));

        Instant holdUntil = clock.instant().plus(HOLD);
        AppointmentId id = schedule.hold(cmd.patient(), cmd.slot(), holdUntil);
        schedules.save(schedule);
        return new BookingResult.Held(id, holdUntil);
    }
}
```

Có ba quyết định thiết kế đáng giải thích. `Clock` được inject thay vì gọi `Instant.now()`, vì thời gian là một input của rule 15 phút và test cần cố định nó. Use case không gửi thông báo: thông báo xảy ra khi thanh toán xong, đó là use case khác, và chương 11 bàn cách nối hai bên bằng event. Class interactor là package-private, nên bên ngoài chỉ thấy interface `BookAppointment`. Việc khởi tạo do một class `@Configuration` ở package `config` (vòng ngoài) đảm nhận, gọi một factory method public trong `application` (ví dụ `BookAppointment.create(schedules, clock)`), nhờ vậy lõi không mang annotation Spring. Ở đây request model được đặt tên `...Command` vì đây là use case loại command (mục 4.2.5).

```java
// adapter/in/web/BookingController.java — controller rẽ nhánh hiển thị bằng pattern matching
@RestController
@RequestMapping("/appointments")
class BookingController {
    private final BookAppointment bookAppointment;
    BookingController(BookAppointment bookAppointment) { this.bookAppointment = bookAppointment; }

    @PostMapping
    ResponseEntity<?> book(@Valid @RequestBody BookRequestJson body) {
        var result = bookAppointment.book(body.toCommand());     // JSON → command tại adapter
        return switch (result) {
            case BookingResult.Held h -> ResponseEntity.status(201).body(HeldJson.from(h));
            case BookingResult.SlotUnavailable u -> ResponseEntity.status(409).body(AlternativesJson.from(u));
            case BookingResult.DoctorOff d -> ResponseEntity.status(422).body(new ErrorJson("DOCTOR_OFF"));
        };
    }
}
```

```java
// Test use case: JUnit thuần, fake in-memory, không Spring, chạy trong mili giây
// (cùng package com.clinic.scheduling.application để gọi được constructor package-private)
class BookAppointmentServiceTest {
    Clock fixed = Clock.fixed(Instant.parse("2026-10-07T01:00:00Z"), ZoneOffset.UTC);
    InMemoryDoctorScheduleRepository repo = new InMemoryDoctorScheduleRepository();
    BookAppointment useCase = new BookAppointmentService(repo, fixed);

    @Test
    void holds_slot_for_15_minutes() {
        repo.givenSchedule(DOCTOR, DAY, List.of());
        var result = useCase.book(new BookAppointmentCommand(PATIENT, DOCTOR, NINE_AM));
        assertThat(result).isInstanceOf(BookingResult.Held.class);
        assertThat(((BookingResult.Held) result).holdUntil())
            .isEqualTo(Instant.parse("2026-10-07T01:15:00Z"));
    }
}
```

`switch` trên sealed interface là exhaustive: thêm nhánh `BookingResult` mới mà quên xử lý ở controller sẽ làm compile thất bại. Đây là lợi ích chính của presenter (không bỏ sót nhánh), đạt được với ít code hơn.

## 4.4 Trade-off & so sánh

| Hình thức | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Service class gom nhiều use case | Một class, nhiều method | Ít use case, một người sở hữu | Nhiều actor yêu cầu thay đổi; constructor phình; conflict merge | Thấp lúc đầu |
| Interactor, không input port | Controller gọi thẳng class use case | Một kênh vào, ít nhu cầu decorator | Cần thay hiện thực theo môi trường hoặc tenant | Thấp |
| Interactor + input port + trả response model | Controller phụ thuộc interface; use case trả record hoặc sealed result | Web request/response, nhiều nhánh kết quả, cần decorator | Kết quả đẩy dần (streaming) | Trung bình |
| Interactor + output port + presenter (Clean đầy đủ) | Use case gọi presenter, không trả giá trị | Nhiều kênh hiển thị khác nhau, streaming, UI desktop hoặc mobile | API web đơn giản: thêm một class cho mỗi use case và luồng điều khiển khó đọc | Cao |

Khuyến nghị cho backend Java/Spring: interactor kèm input port, trả sealed result. Chỉ dùng presenter khi một use case thật sự đẩy kết quả theo nhiều bước hoặc phục vụ nhiều kênh khác hình dạng. Điều sẽ làm thay đổi khuyến nghị này là một codebase không có sealed type (Java cũ), nơi presenter (hoặc Visitor trên kiểu kết quả) là cách để compiler giúp không bỏ sót nhánh.

## 4.5 Best practices

**Đặt tên use case bằng động từ nghiệp vụ, không bằng CRUD.** Cơ chế: tên `BookAppointment`, `MarkNoShow` lộ ra application rule; tên `UpdateAppointment` che giấu hàng chục rule khác nhau sau một endpoint. Không áp dụng cho màn hình quản trị thật sự là CRUD (sửa thông tin bác sĩ), nơi đặt tên theo CRUD là trung thực.

**Inject `Clock` và mọi nguồn không tất định.** Cơ chế: thời gian, ID ngẫu nhiên và tỷ giá là input ẩn của rule; khi được inject, test cố định được và rule trở thành hàm của input. Không áp dụng cho timestamp chỉ dùng để log hoặc audit, không tham gia rule.

**Tách use case query khỏi use case command.** Cơ chế: query không cần invariant hay transaction ghi, nên đi đường ngắn và rẻ (CQS ở mục 4.2.5). Không áp dụng khi query phải phản ánh ngay kết quả của command trong cùng request và hai đường đọc khác nhau có thể cho kết quả lệch.

**Không để use case gọi use case.** Cơ chế: xem mục 4.2.6 về transaction, side effect lặp và coupling. Không áp dụng cho driving adapter kiểu batch, vốn gọi nhiều use case độc lập.

## 4.6 Lỗi thường gặp trong production

**Email gửi đôi khi đổi lịch.** Triệu chứng: bệnh nhân nhận cả email "đã hủy" lẫn "đã đặt". Nguyên nhân gốc: `Reschedule` gọi lồng `Cancel` và `Book`, mỗi cái tự gửi thông báo. Phát hiện: log của notification adapter có hai bản ghi cho cùng một bệnh nhân trong vài giây. Khắc phục: `Reschedule` là use case riêng, dùng rule chung ở entity và phát một sự kiện "đã đổi lịch".

**Giữ chỗ hết hạn sai giờ ở môi trường khác múi giờ.** Triệu chứng: ở một chi nhánh, slot giữ chỗ bị nhả sớm hoặc muộn 7 giờ. Nguyên nhân gốc: dùng `LocalDateTime.now()` trong use case, tức phụ thuộc múi giờ mặc định của JVM, một detail rò vào rule. Vì `LocalDateTime` không mang offset, giá trị do server chạy UTC+7 ghi xuống sẽ bị một server chạy UTC đọc như giờ UTC, lệch đúng 7 giờ. Phát hiện: so sánh `holdUntil` lưu trong DB với thời điểm tạo. Khắc phục: dùng `Instant` cộng với `Clock` được inject; chỉ chuyển sang giờ địa phương ở adapter hiển thị.

**Test use case chậm vì dựng Spring context.** Triệu chứng: bộ test 2.000 case chạy hết 12 phút; kỹ sư ngại chạy local. Nguyên nhân gốc: use case mang `@Service` và `@Transactional`, test dùng `@SpringBootTest` để có bean. Phát hiện: tỷ lệ test class trong package `application` có annotation khởi tạo Spring context. Khắc phục: khởi tạo use case bằng constructor trong test; transaction đặt ở decorator bọc input port (chương 7).

## 4.7 Câu hỏi Senior/Architect

1. Phân loại ba rule sau thành enterprise hay application business rule: không chồng giờ, giữ chỗ 15 phút, hủy trước 24 giờ hoàn 100%. Lập luận theo tiêu chí nào? *Ý chính: còn đúng không nếu không có ứng dụng; level.*
2. Vì sao một use case nên là một class? Dẫn nguyên lý cụ thể. *Ý chính: SRP theo actor; CCP khi gom package; test và constructor.*
3. Input port có bắt buộc theo Dependency Rule không? *Ý chính: không, controller đã ở ngoài; giá trị nằm ở test và decorator.*
4. Khi nào presenter đáng chi phí so với việc trả response model? *Ý chính: streaming, nhiều kênh, nhiều nhánh; sealed type giải phần lớn.*
5. Use case query có cần đi qua entity không? *Ý chính: CQS; query đọc thẳng read port; ranh giới với CQRS.*
6. `Reschedule` gọi `Cancel` rồi `Book`. Nêu ba vấn đề và cách thay thế. *Ý chính: transaction, side effect, coupling; rule chung xuống domain.*
7. Bạn sẽ review thế nào để phát hiện service class đang thành "god class"? *Ý chính: số public method, số dependency, số actor yêu cầu thay đổi.*

## Nguồn tham khảo

- Robert C. Martin, *Clean Architecture*, Pearson, 2017 (chương 20, 21) — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- Robert C. Martin, "The Clean Architecture", 2012-08-13 — https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html (truy cập 2026-10-07)
- Martin Fowler, "CommandQuerySeparation" — https://martinfowler.com/bliki/CommandQuerySeparation.html (truy cập 2026-10-07)
