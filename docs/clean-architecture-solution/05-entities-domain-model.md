---
title: "Entity và domain model: rule nghiệp vụ cốt lõi sống ở đâu"
chapter: 5
status: final
updated: 2026-10-11
---

# 5. Entity và domain model: rule nghiệp vụ cốt lõi sống ở đâu

> **Tóm tắt** — Use case điều phối luồng, nhưng rule "không chồng giờ" hay "đã thanh toán không vượt giá lịch hẹn" phải có một nơi duy nhất để sống, nếu không mỗi use case sẽ tự kiểm tra theo cách của mình. Chương này xác định thứ gì thuộc về lớp [entity](./appendix-a-glossary.md#entity): [invariant](./appendix-a-glossary.md#invariant), [value object](./appendix-a-glossary.md#value-object), [domain service](./appendix-a-glossary.md#domain-service) và [domain event](./appendix-a-glossary.md#domain-event). Chương cũng đánh giá cuộc tranh luận [rich domain model](./appendix-a-glossary.md#rich-domain-model) và [anemic domain model](./appendix-a-glossary.md#anemic-domain-model) như một trade-off chứ không phải chuyện đúng sai. Đọc xong, bạn biết khi nào đầu tư vào domain model và khi nào transaction script là đủ.
>
> **Tiền đề** — [Chương 4](./04-use-cases.md) (use case, application vs enterprise business rules).
>
> **Câu hỏi chương này trả lời**
> - Rule nào thuộc entity, rule nào thuộc use case?
> - Vì sao invariant phải được object tự bảo vệ?
> - Anemic domain model sai ở đâu, và khi nào nó vẫn là lựa chọn đúng?
> - [Persistence ignorance](./appendix-a-glossary.md#persistence-ignorance) tốn bao nhiêu, và có đáng không?

**Luận điểm của chương**: lớp entity chỉ đáng tồn tại khi nó chứa rule nghiệp vụ thật; khi module ít invariant, bỏ hẳn lớp entity và dùng transaction script có chủ đích là lựa chọn đúng, còn anemic "giả" (vẫn có entity, repository, mapping nhưng rule nằm ở service) thì không.

## 5.1 Khái niệm & bài toán gốc

Hệ thống phòng khám có ba use case cùng chạm vào lịch của bác sĩ: bệnh nhân đặt lịch, lễ tân đặt hộ qua điện thoại, và batch nhập lịch từ hệ thống bảo hiểm. Mỗi use case tự kiểm tra chồng giờ. Một năm sau, rule đổi thành "bác sĩ VIP được chồng một ca". Hai use case được sửa, use case batch bị quên. Hậu quả là lịch bị chồng ba ca, và chỉ phát hiện được khi bệnh nhân đến phòng khám.

Vấn đề không nằm ở use case mà ở chỗ enterprise business rule không có nơi ở riêng. Martin đặt rule loại này trong lớp entity, vòng trong cùng của Clean Architecture ([*Clean Architecture*, chương 20](#nguồn-tham-khảo)). Cần phân biệt ba nghĩa của chữ "entity" để tránh nhầm. Trong Clean Architecture, entity là object chứa rule cốt lõi. Trong JPA, `@Entity` là class ánh xạ vào bảng, tức một detail của persistence. Trong DDD, entity là object có identity theo thời gian. Bộ tài liệu này dùng nghĩa thứ nhất, và chương 6 bàn quan hệ của nó với JPA `@Entity`.

## 5.2 Cơ chế hoạt động

### 5.2.1 Invariant: object tự bảo vệ mình

Invariant là điều kiện phải luôn đúng sau mọi thao tác, ví dụ "trong một ngày, không slot nào của bác sĩ thường bị chồng". Có hai cách đảm bảo nó. Cách thứ nhất là mỗi bên gọi tự kiểm tra trước khi đổi dữ liệu: số nơi kiểm tra bằng số use case, và chỉ cần quên một nơi là invariant vỡ, như ở mục 5.1. Cách thứ hai là chỉ cho phép đổi dữ liệu qua method của chính object, và method đó kiểm tra: số nơi kiểm tra là một. Đây là lý do cơ học khiến invariant phải nằm trong entity. Không phải vì "OOP đẹp hơn", mà vì nó giảm số nơi phải đúng từ N xuống 1.

Hệ quả kỹ thuật là entity không có setter công khai cho các field tham gia invariant. Trạng thái chỉ đổi qua method mang tên nghiệp vụ (`hold`, `confirm`, `cancel`), và constructor hay factory từ chối tạo object ở trạng thái vi phạm.

### 5.2.2 Value object

Nhiều rule thật ra không thuộc về entity nào, mà thuộc về một *giá trị*: "slot phải bắt đầu trước khi kết thúc", "hai slot chồng nhau khi...", "tiền không âm và có đơn vị tiền tệ". Đặt các rule này trong một value object như `TimeSlot` hay `Money` có hai lợi ích. Rule được viết một lần và đi theo giá trị tới mọi nơi. Và kiểu dữ liệu tự ngăn lỗi: method nhận `TimeSlot` không thể nhận nhầm hai `Instant` bị đảo thứ tự. Value object là immutable và so sánh theo giá trị. Trong Java 21, `record` với compact constructor kiểm tra điều kiện là cách diễn đạt tự nhiên.

### 5.2.3 Domain service

Có những rule cần nhiều entity mà không thuộc tự nhiên về entity nào, ví dụ "lịch hẹn chỉ được xếp khi cả bác sĩ rảnh *và* phòng khám có phòng trống". Đặt rule này vào `DoctorSchedule` buộc nó biết về phòng. Đặt vào `Room` buộc phòng biết về bác sĩ. Domain service là một object trong lõi, không trạng thái, nhận các entity cần thiết làm tham số và chứa rule đó. Khác với interactor ở chương 4, domain service không gọi port, không mở transaction, không biết luồng ứng dụng. Nó vẫn là enterprise business rule.

### 5.2.4 Anemic vs rich: một trade-off

Martin Fowler gọi anemic domain model là anti-pattern (bliki, 2003-11-25): domain object chỉ là túi getter/setter, mọi logic dồn vào service, tức kiểu lập trình thủ tục nhưng vẫn phải trả chi phí ánh xạ của domain model mà không nhận được lợi ích hướng đối tượng nào ([martinfowler.com](#nguồn-tham-khảo)). Lập luận này đúng khi hệ thống *có* nhiều invariant: theo mục 5.2.1, logic nằm ở service nghĩa là số nơi phải kiểm tra lại là N.

Nhưng không phải hệ thống nào cũng có nhiều invariant. Một module quản lý danh mục thuốc chủ yếu là nhập, sửa và tra cứu với validation đơn giản, không có rule nào cần bảo vệ qua nhiều thao tác. Ở đó, rich domain model là thêm một lớp object không bảo vệ điều gì. Quan điểm của bộ tài liệu này: anemic là anti-pattern khi nó *giả vờ* là domain model, tức có lớp entity, có repository, có mapping, nhưng rule lại nằm rải trong service. Còn khi team chủ động chọn *transaction script* (Fowler mô tả pattern này trong *PoEAA*, 2002) cho một module ít rule, và không dựng lớp entity rỗng, thì đó là lựa chọn trung thực. Tiêu chí quyết định là số invariant cần bảo vệ qua nhiều thao tác, không phải sở thích.

### 5.2.5 Domain event trong process

Khi lịch hẹn được xác nhận, nhiều việc khác phải xảy ra: gửi thông báo, cập nhật thống kê. Entity không nên gọi trực tiếp các việc đó, vì như vậy entity phải biết port gửi thông báo và vi phạm vai trò lõi thuần. Cách làm phổ biến là entity *ghi nhận* sự kiện ("AppointmentConfirmed") vào một danh sách nội bộ. Sau khi transaction commit thành công (không phải ngay sau `save()`, vì lúc đó transaction vẫn có thể rollback), event được lấy ra và phát cho các handler. Theo tài liệu kiến trúc microservices của Microsoft, domain event được phát và xử lý trong process, trong phạm vi một [bounded context](./appendix-a-glossary.md#bounded-context) (phạm vi mà một mô hình nghiệp vụ nhất quán, xem chương 10) ([learn.microsoft.com](#nguồn-tham-khảo)). Sự kiện cần vượt sang module hay service khác là integration event, và có ràng buộc khác hẳn: bất đồng bộ, chỉ phát sau commit. Chương 11 bàn loại này.

### 5.2.6 Persistence ignorance và giá của nó

Persistence ignorance nghĩa là domain class không bị định hình bởi cách nó được lưu: không annotation ORM, không bắt buộc constructor rỗng, không field mutable chỉ để framework gán giá trị. Thuật ngữ này phổ biến trong cộng đồng DDD trên .NET, chẳng hạn được bàn kỹ trong sách của Jimmy Nilsson (2006). Nguồn gốc sớm nhất của nó chưa được xác minh ([DevIQ](#nguồn-tham-khảo)).

Giá của persistence ignorance là phải có hai mô hình (domain và persistence) cộng với mapping giữa chúng, hoặc chấp nhận một mô hình lai. Lợi ích là domain test được không cần ORM, đổi chiến lược lưu trữ không chạm domain, và các rule của ORM (lazy loading, dirty checking, proxy) không len vào logic nghiệp vụ. Chương 6 so sánh ba chiến lược cụ thể. Ở đây chỉ cần nhớ rằng persistence ignorance là một *điểm trên thang*, không phải công tắc bật tắt: một đầu là domain class dùng luôn làm JPA `@Entity`, đầu kia là hai mô hình tách hẳn cộng mapping, ở giữa là các cách như khai báo ánh xạ bằng XML (`orm.xml`) để giữ annotation ra khỏi domain.

## 5.3 Ví dụ thực tế

`DoctorSchedule` là [aggregate](./appendix-a-glossary.md#aggregate) gom lịch một ngày của một bác sĩ, tức ranh giới nhất quán của một lần lưu. Theo giả định của hệ thống ví dụ (ca 8 tiếng, slot 12 phút), mỗi ngày có khoảng 40 slot, nên nạp trọn vào bộ nhớ không phải vấn đề.

```java
// domain/TimeSlot.java — value object: rule về thời gian sống ở đây
package com.clinic.scheduling.domain;

import java.time.*;

public record TimeSlot(Instant start, Instant end) {
    public TimeSlot {
        if (!start.isBefore(end)) throw new IllegalArgumentException("start phải trước end");
        if (Duration.between(start, end).toMinutes() > 120)
            throw new IllegalArgumentException("một slot không quá 120 phút");
    }
    public boolean overlaps(TimeSlot other) {
        return start.isBefore(other.end) && other.start.isBefore(end);
    }
    public LocalDate day(ZoneId zone) { return LocalDate.ofInstant(start, zone); }
}
```

```java
// domain/DoctorSchedule.java — aggregate bảo vệ invariant "không chồng giờ"
package com.clinic.scheduling.domain;

import java.time.Instant;
import java.util.*;

public final class DoctorSchedule {
    private final DoctorId doctorId;
    private final boolean vip;
    private final List<Booking> bookings;            // không có setter
    private final List<DomainEvent> events = new ArrayList<>();
    private final long version;                      // phục vụ optimistic locking (mục 5.6)

    public DoctorSchedule(DoctorId doctorId, boolean vip, List<Booking> bookings, long version) {
        this.doctorId = doctorId; this.vip = vip;
        this.bookings = new ArrayList<>(bookings); this.version = version;
    }

    public boolean canAccept(TimeSlot slot) {
        long overlaps = bookings.stream().filter(b -> b.isActive() && b.slot().overlaps(slot)).count();
        return overlaps == 0 || (vip && overlaps == 1);
    }

    public AppointmentId hold(PatientId patient, TimeSlot slot, Instant holdUntil) {
        if (!canAccept(slot)) throw new SlotUnavailableException(doctorId, slot);  // tự bảo vệ
        var id = AppointmentId.newId();
        bookings.add(Booking.held(id, patient, slot, holdUntil));
        events.add(new AppointmentHeld(id, doctorId, slot, holdUntil));
        return id;
    }

    public void confirm(AppointmentId id, Instant now) {
        Booking b = find(id);
        bookings.set(bookings.indexOf(b), b.confirm(now));   // Booking.confirm kiểm tra hold còn hạn
        events.add(new AppointmentConfirmed(id, doctorId));
    }

    public List<DomainEvent> pullEvents() {
        var copy = List.copyOf(events); events.clear(); return copy;
    }
    // find(), getter chỉ đọc, isOff(), nearestFree() ...
}
```

Lưu ý `hold` vẫn kiểm tra `canAccept` dù use case ở chương 4 đã kiểm tra trước. Kiểm tra ở use case để chọn nhánh kết quả cho đẹp (trả về gợi ý slot khác). Kiểm tra ở entity là *bảo đảm*: batch nhập lịch hay một use case viết sau này có quên kiểm tra thì invariant vẫn đứng vững. Rule VIP giờ chỉ nằm ở một dòng.

```java
// Test domain: không Spring, không DB, không mock
@Test
void vip_doctor_accepts_exactly_one_overlap() {
    var nine = new TimeSlot(at("09:00"), at("09:30"));
    var schedule = new DoctorSchedule(DOCTOR, true, List.of(confirmedAt(nine)), 0);
    schedule.hold(PATIENT_A, nine, at("08:15"));                    // ca chồng thứ nhất: được
    assertThatThrownBy(() -> schedule.hold(PATIENT_B, nine, at("08:15")))
        .isInstanceOf(SlotUnavailableException.class);              // ca chồng thứ hai: không
}
```

## 5.4 Trade-off & so sánh

| Phương án | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Transaction script (chủ đích) | Logic tuần tự trong use case, dữ liệu là struct | Ít invariant, chủ yếu luồng dữ liệu; module danh mục, báo cáo | Rule bắt đầu dùng chung giữa use case: bị nhân bản | Thấp |
| Anemic "giả" domain model | Có lớp entity và repository nhưng rule nằm ở service | Gần như không bao giờ: trả phí domain model mà không thu lợi | Mọi trường hợp có rule dùng chung | Trung bình, lợi ích gần bằng không |
| Rich domain model | Entity và value object bảo vệ invariant, đổi trạng thái qua method nghiệp vụ | Nhiều invariant, nhiều use case chạm cùng dữ liệu | Domain mỏng; team chưa quen mô hình hóa nên dễ tạo method "setter đổi tên" | Trung bình–cao |
| Domain functional (immutable) | Entity bất biến; thao tác trả về trạng thái mới cùng event | Rule tính toán phức tạp, cần kiểm thử theo thuộc tính (property-based testing: sinh ngẫu nhiên nhiều input để kiểm một tính chất), FC/IS | Lưu trữ qua ORM khó (ORM giả định object mutable); nhiều object trung gian | Trung bình |

Khuyến nghị: dùng rich domain model cho module có ít nhất một invariant bị từ hai use case trở lên thay đổi (ở đây là `scheduling`, `payment`), vì từ lúc đó việc kiểm tra bắt đầu bị nhân bản (N ≥ 2, mục 5.2.1). Dùng transaction script có chủ đích cho module danh mục và báo cáo. Không bao giờ chọn hàng thứ hai. Điều sẽ làm thay đổi khuyến nghị này là một team mạnh về lập trình hàm và một module thiên về tính toán (tính phí, xếp lịch tối ưu), nơi domain immutable cho test đơn giản hơn.

## 5.5 Best practices

**Kiểm tra invariant trong entity, kể cả khi use case đã kiểm tra.** Cơ chế: kiểm tra ở use case để chọn phản hồi, còn kiểm tra ở entity là bảo đảm cho mọi đường gọi hiện tại và tương lai. Không áp dụng cho kiểm tra cần dữ liệu ngoài aggregate, ví dụ trùng email trên toàn hệ thống. Loại đó cần unique constraint ở DB, kèm use case truy vấn qua repository port trước khi gọi entity.

**Biến các cặp giá trị nguyên thủy hay đi cùng nhau thành value object.** Cơ chế: `(Instant start, Instant end)` hay `(BigDecimal amount, String currency)` đi cùng nhau ở khắp nơi, kéo theo rule hợp lệ của chúng bị lặp lại ở khắp nơi. Không áp dụng khi giá trị không có rule nào: bọc một `String` ghi chú thành `Note` chỉ thêm nghi thức.

**Ghi nhận event trong entity, phát sau khi commit.** Cơ chế: phát trước khi commit thì nếu transaction rollback, sự kiện về một việc chưa xảy ra đã bay đi mất. Không áp dụng cho event mà handler phải chạy trong cùng transaction (ví dụ cập nhật bảng thống kê cùng DB) và chấp nhận rollback chung.

**Chọn mức persistence ignorance theo tần suất đổi chiến lược lưu trữ và độ phức tạp của rule.** Cơ chế: tách hai mô hình tốn mapping cho mọi field; lợi ích chỉ thu được khi ORM thực sự cản trở rule hoặc test. Không áp dụng cứng nhắc: chương 6 có chiến lược lai.

## 5.6 Lỗi thường gặp trong production

**Đặt trùng giờ dù entity đã kiểm tra.** Triệu chứng: hai bệnh nhân cùng giữ một slot của bác sĩ thường vào giờ cao điểm. Nguyên nhân gốc: invariant trong bộ nhớ chỉ đúng trong một transaction. Hai request nạp cùng `DoctorSchedule`, mỗi bên thấy slot trống, cả hai cùng lưu. Phát hiện: query tìm cặp booking active chồng thời gian của cùng bác sĩ; cảnh báo khi kết quả lớn hơn 0. Khắc phục: [optimistic locking](./appendix-a-glossary.md#optimistic-locking) trên aggregate (cột version, lần lưu thứ hai thất bại và retry); thêm lớp bảo vệ ở DB, ví dụ exclusion constraint trên khoảng thời gian trong PostgreSQL. Cần lưu ý hai điều. Thứ nhất, thêm booking chỉ là insert một dòng con, không tự tăng version của aggregate, nên adapter phải tăng version của `DoctorSchedule` ở *mọi* lần lưu (với JPA: `LockModeType.OPTIMISTIC_FORCE_INCREMENT`, hoặc câu `UPDATE ... WHERE version = ?` như chương 6); nếu không, hai lần insert song song vẫn lọt. Thứ hai, exclusion constraint cấm *mọi* chồng giờ, nên chỉ áp được cho bác sĩ thường (partial constraint `WHERE NOT vip`); rule VIP "tối đa một ca chồng" không diễn đạt được bằng constraint này và chỉ dựa vào optimistic locking.

**Setter công khai phá invariant từ adapter.** Triệu chứng: lịch hẹn ở trạng thái "đã xác nhận" nhưng chưa thanh toán. Nguyên nhân gốc: entity có `setStatus` public, và một job đối soát gọi thẳng nó. Phát hiện: rule ArchUnit cấm gọi method `set*` của package domain từ bên ngoài domain (chương 8); audit log trạng thái. Khắc phục: xóa setter, thay bằng method nghiệp vụ có kiểm tra.

**Domain event phát nhưng dữ liệu không được lưu.** Triệu chứng: bệnh nhân nhận SMS "đã xác nhận" nhưng lịch không có trong hệ thống. Nguyên nhân gốc: event được phát ngay trong method của entity hoặc trước commit, sau đó transaction rollback. Phát hiện: đối chiếu log thông báo với bảng lịch hẹn. Khắc phục: phát sau commit; với event vượt boundary thì dùng outbox (chương 11).

## 5.7 Câu hỏi Senior/Architect

1. Phân biệt ba nghĩa của "entity" (Clean, JPA, DDD). Nhầm lẫn giữa chúng gây hậu quả gì? *Ý chính: rule cốt lõi; mapping bảng; identity.*
2. Vì sao invariant phải nằm trong object thay vì trong use case? Trả lời bằng cơ chế, không bằng nguyên tắc OOP. *Ý chính: từ N nơi xuống 1.*
3. Anemic domain model "giả" khác transaction script có chủ đích ở đâu? Khi nào chọn cái sau? *Ý chính: ít invariant; không dựng lớp entity rỗng.*
4. Một rule cần cả `DoctorSchedule` và `Room`. Đặt ở đâu, vì sao không đặt ở use case? *Ý chính: domain service; vẫn là enterprise rule.*
5. Entity đã kiểm tra chồng giờ, vì sao production vẫn bị đặt trùng? *Ý chính: invariant trong bộ nhớ so với transaction đồng thời; optimistic locking; ràng buộc DB.*
6. Domain event và integration event khác nhau ở những điểm nào? *Ý chính: trong process và trong context, so với vượt boundary, bất đồng bộ, sau commit.*
7. Persistence ignorance đầy đủ có đáng chi phí không? Nêu tiêu chí quyết định. *Ý chính: tần suất đổi lưu trữ, mức ORM cản trở rule, chi phí mapping.*

## Nguồn tham khảo

- Robert C. Martin, *Clean Architecture*, Pearson, 2017 (chương 20) — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- Martin Fowler, "AnemicDomainModel", 2003-11-25 — https://martinfowler.com/bliki/AnemicDomainModel.html (truy cập 2026-10-07)
- DevIQ, "Persistence Ignorance" — https://www.deviq.com/principles/persistence-ignorance/ (truy cập 2026-10-07)
- Jimmy Nilsson, *Applying Domain-Driven Design and Patterns*, 2006 — https://www.dddcommunity.org/book/nilsson_2006/ (truy cập 2026-10-07)
- Microsoft, "Domain events: design and implementation" — https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation (truy cập 2026-10-07)
