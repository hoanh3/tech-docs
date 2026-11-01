---
title: "Adapter và framework là detail: persistence, web, messaging"
chapter: 6
status: final
updated: 2026-10-11
---

# 6. Adapter và framework là detail: persistence, web, messaging

> **Tóm tắt** — "Framework là detail" là câu nổi tiếng nhất và cũng hay bị hiểu sai nhất của Clean Architecture. Chương này cụ thể hóa nó cho ba loại [adapter](./appendix-a-glossary.md#adapter) gặp hằng ngày: persistence (JPA, JDBC), web (REST controller) và messaging/dịch vụ ngoài (listener, payment gateway). Trọng tâm là [mapping](./appendix-a-glossary.md#mapping): khoản phí thật mà mỗi boundary bắt phải trả. Chương so sánh ba chiến lược quan hệ giữa JPA `@Entity` và domain entity, và vạch rõ chỗ nào có thể để framework "rò" vào trong mà không trả giá đắt. Đọc xong, bạn có thể chọn chiến lược persistence cho từng module và giải thích chi phí của lựa chọn đó.
>
> **Tiền đề** — [Chương 2](./02-dependency-rule.md) (ownership của interface, dữ liệu qua boundary), [Chương 4](./04-use-cases.md), [Chương 5](./05-entities-domain-model.md).
>
> **Câu hỏi chương này trả lời**
> - [Repository](./appendix-a-glossary.md#repository) port khác Spring Data repository ở đâu?
> - Domain entity và JPA entity nên tách hay gộp?
> - Adapter cho dịch vụ ngoài nên chịu trách nhiệm những gì?
> - Annotation nào được phép xuất hiện trong lõi?

**Luận điểm của chương**: "framework là detail" đúng về hướng phụ thuộc nhưng sai nếu hiểu thành "viết như không có framework"; chi phí mapping là khoản trả thật và phải được chọn có ý thức.

## 6.1 Khái niệm & bài toán gốc

Sau khi đọc chương 1 đến 5, một team quyết định "lõi không được biết Spring". Họ tạo `AppointmentDomain`, `AppointmentJpaEntity`, `AppointmentDto`, `AppointmentResponse`, cùng bốn mapper. Mỗi lần thêm field "ghi chú của bác sĩ", họ phải sửa tám file. Ba tháng sau, team thứ hai trong công ty xem đó là bằng chứng rằng Clean Architecture là over-engineering và quay về gộp tất cả vào một `@Entity`.

Cả hai team đều bỏ sót cùng một điều: Dependency Rule chỉ quy định *hướng* phụ thuộc, không quy định *số lượng* mô hình. Câu hỏi đúng không phải là "lõi có được biết Spring không" mà là "khi detail này đổi, lõi có phải đổi theo không, và tần suất đổi ấy có đáng chi phí tách ra không". Martin xếp database, web và framework vào nhóm detail ([*Clean Architecture*, phần VI](#nguồn-tham-khảo)). Nhưng xếp vào nhóm detail chỉ có nghĩa là lõi không được *phụ thuộc* vào chúng. Nó không có nghĩa là mọi kiểu dữ liệu đều phải nhân bốn.

## 6.2 Cơ chế hoạt động

### 6.2.1 Repository port và Spring Data

Spring Data JPA sinh hiện thực cho các interface kế thừa `JpaRepository<T, ID>`. Đây là công cụ cực kỳ năng suất, nhưng nó là công cụ của *adapter*. Nếu port của lõi kế thừa `JpaRepository`, lõi phải import Spring Data, nhận về `Page`, `Sort`, `Example`, và mọi use case có thể gọi `findAll()` trên toàn bảng. Port lúc đó không còn nói ngôn ngữ nghiệp vụ (chương 2, mục 2.2.2).

Cách tách chuẩn có hai interface. Port `DoctorScheduleRepository` thuộc lõi và có đúng các method use case cần. Interface `AppointmentJpaRepository extends JpaRepository` nằm trong package adapter, package-private, và chỉ class adapter dùng nó. Chi phí là một class adapter mỏng. Lợi ích là lõi không thấy bất kỳ kiểu nào của Spring Data. Ngoài ra, tập method có thể gọi trên dữ liệu được *giới hạn* đúng bằng những gì nghiệp vụ cho phép.

### 6.2.2 Ba chiến lược cho JPA entity và domain entity

**(a) Gộp: domain entity mang annotation JPA.** Một class duy nhất, có `@Entity`, `@Id`, `@Version`. Annotation JPA là metadata: bản thân chúng không chạy logic, Hibernate đọc chúng qua reflection. Domain vẫn compile-time phụ thuộc `jakarta.persistence`, nhưng phần phụ thuộc này nhỏ và ổn định. Cái giá thật nằm ở *ràng buộc hành vi* mà JPA đặt lên class: phải có constructor không tham số, field không `final`, collection có thể là proxy lazy, và equality bị ảnh hưởng bởi proxy. Những ràng buộc này xung đột trực tiếp với value object bất biến và invariant ở chương 5.

**(b) Tách: persistence model riêng cộng mapper.** Domain là Java thuần như ở chương 5. Adapter có `AppointmentJpaEntity` và một mapper hai chiều. Ưu điểm là domain hoàn toàn tự do về thiết kế. Nhược điểm là mỗi field tồn tại hai lần, và tính năng dirty checking của JPA không còn tự nhiên, nếu mỗi lần lưu ta map ra một object mới. Hệ quả là adapter phải tự xử lý version (optimistic locking) và tự quyết định cập nhật hay chèn mới cho các phần tử collection. Có một biến thể: adapter nạp entity đang được JPA quản lý rồi chép thay đổi từ domain vào. Khi đó dirty checking và `@Version` vẫn hoạt động, đổi lại mỗi lần ghi tốn thêm một SELECT và vẫn phải viết code đồng bộ collection.

**(c) Không ORM: adapter dùng SQL trực tiếp.** Adapter đọc ghi bằng `JdbcClient` hoặc một thư viện query builder, dựng domain object từ result set. Không có mô hình persistence trung gian, chỉ có SQL và code dựng object. Phù hợp khi aggregate nhỏ, query cần kiểm soát chặt (khóa, cửa sổ thời gian), hoặc khi team muốn tránh hành vi ngầm của ORM. Bất lợi là mất các tiện ích ORM như cascade, lazy loading và cache cấp hai, và phải viết SQL cho mọi thao tác.

Spring Boot 4.1 hiện quản lý Hibernate ORM 7.4 ([tài liệu Spring Boot](#nguồn-tham-khảo)). Cả ba chiến lược đều chạy được trên stack này. Lựa chọn giữa chúng là quyết định kiến trúc, không phải giới hạn công nghệ.

### 6.2.3 Web adapter

Controller có ba việc: chuyển HTTP thành request model (parse, validate *cú pháp*), gọi use case, và chuyển kết quả thành HTTP. Validation cú pháp (field bắt buộc, định dạng email, độ dài chuỗi) thuộc adapter, vì nó gắn với hình dạng của JSON. Validation nghiệp vụ ("không đặt lịch quá 60 ngày tới") thuộc lõi, vì cùng rule đó phải áp dụng cho cả REST lẫn batch import và message listener. Bean Validation (`@Valid`, `@NotNull`) là công cụ đúng cho loại thứ nhất và là công cụ sai cho loại thứ hai. Đặt `@NotNull` lên domain entity khiến rule nghiệp vụ phụ thuộc vào việc framework có gọi validator hay không.

### 6.2.4 Messaging adapter và adapter dịch vụ ngoài

Listener của message broker là một driving adapter, giống hệt controller: nhận message, chuyển thành command, gọi use case, quyết định ack hay nack dựa vào kết quả. Ngữ nghĩa giao nhận của từng broker là chuyện của adapter. Bộ [RabbitMQ chuyên sâu](../rabbitmq-deep-dive/README.md) trình bày chi tiết phần này.

Cổng thanh toán là một driven adapter với đặc thù riêng: SDK của bên thứ ba có mô hình dữ liệu, mã lỗi và quy tắc retry riêng. Port do lõi định nghĩa phải nói ngôn ngữ của lõi, ví dụ `PaymentGateway.authorize(Money amount, PaymentToken token, IdempotencyKey key)` trả về `AuthorizationResult` với ba nhánh `Authorized | Declined | Unavailable`. Lõi sinh idempotency key, vì chỉ lõi biết hai lần gọi có thuộc cùng một ý định thanh toán hay không. Adapter chịu toàn bộ phần còn lại: gọi SDK, dịch mã lỗi của nhà cung cấp, đặt timeout, và retry với key do lõi đưa vào. Khi bên kia là hẳn một hệ thống có mô hình nghiệp vụ riêng, lớp dịch này phình thành [anti-corruption layer](./appendix-a-glossary.md#anti-corruption-layer). Đó là khái niệm ở tầng quan hệ giữa các bounded context, xem chương 10.

### 6.2.5 Mapping: tay hay sinh code

Mapping viết tay dễ đọc, dễ debug, và compiler bắt được field thiếu khi constructor đầy đủ tham số. MapStruct sinh mapper lúc compile từ interface có annotation, không dùng reflection lúc runtime. Bản ổn định hiện tại là 1.6.3, nhánh 1.7 đang ở giai đoạn beta, và thư viện hỗ trợ record ([Maven Central](#nguồn-tham-khảo)). Điểm mạnh của MapStruct thể hiện khi số field lớn và hình dạng hai mô hình gần nhau. Điểm yếu là logic chuyển đổi không tầm thường (gộp field, tạo value object có kiểm tra) bị đẩy vào các method `default` hoặc expression dạng chuỗi, khó đọc hơn code tay. Thực tế hay gặp: một module dùng MapStruct cho mapping web ↔ request model (phẳng, nhiều field), và viết tay cho mapping persistence ↔ domain (ít field nhưng nhiều rule dựng object).

### 6.2.6 Annotation nào được phép vào lõi

Có thể xếp annotation theo mức độ nguy hiểm khi nằm trong lõi. *Annotation metadata thuần* (`@Entity`, `@Column`) tạo phụ thuộc compile-time nhỏ nhưng kéo theo ràng buộc thiết kế ở mục 6.2.2(a). *Annotation kích hoạt hành vi qua proxy* (`@Transactional`, `@Async`, `@Cacheable`) nguy hiểm hơn hẳn. Hành vi của method phụ thuộc vào việc object có được Spring tạo ra không và lời gọi có đi qua proxy không. Gọi nội bộ trong cùng class sẽ bỏ qua proxy (với chế độ proxy mặc định; dùng AspectJ weaving thì không). Test bằng `new` cho hành vi khác production. *Annotation đăng ký bean* (`@Service`, `@Component`) tạo phụ thuộc vào Spring nhưng không đổi hành vi. Có thể thay toàn bộ nhóm này bằng một class `@Configuration` nằm ngoài lõi.

Quan điểm của bộ tài liệu này: lõi không chứa annotation kích hoạt hành vi. Annotation đăng ký bean nên đưa ra cấu hình. Annotation metadata JPA chấp nhận được khi chọn chiến lược (a) *có chủ đích* cho module ít invariant.

## 6.3 Ví dụ thực tế

Module `scheduling` dùng chiến lược (b), vì `DoctorSchedule` có invariant và dùng `List<Booking>` bất biến. Module `catalog` (danh mục dịch vụ khám) dùng chiến lược (a), vì nó gần như CRUD. Cả hai chạy trên Spring Boot 4.1 với PostgreSQL. Tải đỉnh là khoảng 300 request/giây vào khung 7 giờ sáng, nên query nạp lịch phải chỉ lấy đúng cửa sổ một ngày thay vì toàn bộ lịch sử của bác sĩ.

```java
// adapter/out/persistence/AppointmentJpaEntity.java — mô hình persistence, chỉ adapter thấy
package com.clinic.scheduling.adapter.out.persistence;

import com.clinic.scheduling.domain.BookingStatus;
import jakarta.persistence.*;
import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "appointments")
class AppointmentJpaEntity {
    @Id UUID id;
    UUID doctorId;
    UUID patientId;
    Instant startAt;
    Instant endAt;
    @Enumerated(EnumType.STRING) BookingStatus status;
    Instant holdUntil;
    protected AppointmentJpaEntity() { }       // ràng buộc của JPA ở lại trong adapter
}
```

```java
// adapter/out/persistence/JpaDoctorScheduleRepository.java
package com.clinic.scheduling.adapter.out.persistence;

import com.clinic.scheduling.application.port.out.DoctorScheduleRepository;
import com.clinic.scheduling.domain.*;
import org.springframework.stereotype.Repository;
import java.time.*;
import java.util.List;

@Repository
class JpaDoctorScheduleRepository implements DoctorScheduleRepository {
    private final AppointmentJpaRepository appointments;    // Spring Data, package-private
    private final DoctorJpaRepository doctors;
    private final ZoneId clinicZone;

    // constructor ...

    @Override
    public DoctorSchedule scheduleOf(DoctorId doctor, LocalDate day) {
        Instant from = day.atStartOfDay(clinicZone).toInstant();
        Instant to = day.plusDays(1).atStartOfDay(clinicZone).toInstant();
        var d = doctors.findById(doctor.value()).orElseThrow(() -> new UnknownDoctorException(doctor));
        List<Booking> bookings = appointments.findActiveInWindow(doctor.value(), from, to).stream()
                .map(ScheduleMapper::toBooking)          // map tay: dựng TimeSlot có kiểm tra
                .toList();
        return new DoctorSchedule(doctor, d.vip, bookings, d.scheduleVersion);
    }

    @Override
    public void save(DoctorSchedule schedule) {
        // Ghi các booking mới/đổi trạng thái; tăng scheduleVersion có điều kiện:
        // UPDATE doctors SET schedule_version = :v + 1 WHERE id = :id AND schedule_version = :v
        // 0 dòng bị ảnh hưởng => ném ConcurrentScheduleChangeException để use case retry
    }
}
```

Ba điểm thiết kế đáng chú ý. Thứ nhất, query lấy *cửa sổ một ngày*, không lấy toàn bộ lịch sử của bác sĩ. Đây là quyết định hiệu năng nằm trọn trong adapter, lõi không biết. Thứ hai, việc chuyển `LocalDate` theo múi giờ phòng khám sang `Instant` cũng nằm ở adapter, vì múi giờ là cấu hình triển khai. Thứ ba, optimistic locking được làm bằng một câu `UPDATE ... WHERE version = ?` trên dòng của bác sĩ. Chiến lược (b) mất dirty checking tự động nên phải làm tường minh, và đó là khoản phí cụ thể của nó.

```java
// adapter/out/gateway/ProviderPaymentGateway.java — driven adapter cho dịch vụ ngoài
package com.clinic.payment.adapter.out.gateway;

final class ProviderPaymentGateway implements PaymentGateway {    // PaymentGateway: port của lõi
    private final ProviderClient client;     // SDK của nhà cung cấp, không lọt ra ngoài adapter

    @Override
    public AuthorizationResult authorize(Money amount, PaymentToken token, IdempotencyKey key) {
        try {
            var resp = client.charge(amount.minorUnits(), amount.currency().code(),
                                     token.value(), key.value());       // key chống trừ tiền đôi
            return new AuthorizationResult.Authorized(new ProviderRef(resp.id()));
        } catch (ProviderDeclinedException e) {
            return new AuthorizationResult.Declined(DeclineReason.from(e.code()));  // dịch mã lỗi
        } catch (ProviderTimeoutException e) {
            // Timeout = kết quả KHÔNG XÁC ĐỊNH: nhà cung cấp có thể đã trừ tiền.
            // Lõi chỉ được nhả chỗ sau khi gọi lại cùng key hoặc tra trạng thái giao dịch.
            return new AuthorizationResult.Unavailable();
        } catch (ProviderException e) {                     // 5xx và lỗi khác của SDK
            return new AuthorizationResult.Unavailable();
        }
        // timeout đọc 2 giây và retry được cấu hình trên ProviderClient khi khởi tạo
    }
}
```

## 6.4 Trade-off & so sánh

| Chiến lược | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| (a) Gộp domain + JPA | Một class mang `@Entity`, rule nằm trong class | Ít invariant, mô hình gần bảng, team mạnh JPA | Value object bất biến, collection có invariant, cần test domain hoàn toàn tách JPA | Thấp; rủi ro: lazy proxy và constructor rỗng len vào thiết kế |
| (b) Tách hai mô hình + mapper | Domain Java thuần; adapter có entity JPA và mapping | Domain phong phú; schema DB lệch nhiều so với mô hình nghiệp vụ | Domain mỏng: mapping chiếm phần lớn code | Trung bình; phải tự xử lý version và đồng bộ collection |
| (c) SQL trực tiếp | Adapter dựng domain từ result set bằng `JdbcClient` hoặc query builder | Aggregate nhỏ; cần kiểm soát query và khóa; tránh hành vi ngầm của ORM | Đồ thị object lớn, nhiều quan hệ, nhiều thao tác CRUD | Trung bình; SQL tường minh, dễ tối ưu |

Khuyến nghị: chọn theo từng module, không chọn một lần cho cả hệ thống. Mặc định (a) cho module danh mục và quản trị, (b) cho module có rule dùng chung giữa nhiều use case. Cân nhắc (c) khi aggregate nhỏ và query là phần quan trọng nhất về hiệu năng. Áp vào ví dụ ở mục 6.1: thêm "ghi chú của bác sĩ" vào module chiến lược (b) chạm domain, JPA entity, mapper và DTO web, tức bốn file chứ không phải tám, nếu request model và DTO web được gộp khi chúng có cùng hình dạng. Module `catalog` theo chiến lược (a) không có port riêng: use case gọi thẳng interface Spring Data, vì không có invariant nào cần được bảo vệ khỏi framework. Điều sẽ làm thay đổi khuyến nghị này là khi team chỉ có kinh nghiệm JPA và thời hạn giao hàng gấp. Lúc đó (a) cho mọi module, kèm rule cấm annotation kích hoạt hành vi trong domain, là điểm khởi đầu an toàn. Các kỹ thuật dịch chuyển từng bước ở chương 14 (characterization test, branch by abstraction) áp dụng được cho việc chuyển dần một module từ (a) sang (b).

## 6.5 Best practices

**Port không kế thừa interface của framework.** Cơ chế: kế thừa `JpaRepository` đưa cả API của Spring Data vào lõi và mở quyền truy cập dữ liệu vượt quá nhu cầu nghiệp vụ. Không áp dụng cho module chọn chiến lược (a) mà không có port, như `catalog`. Ở đó không có port nào để giữ sạch. Khi đã có port, hãy để adapter kế thừa interface framework.

**Cấu hình mapper sinh code ở chế độ báo lỗi khi có field chưa được map.** Cơ chế: thêm field vào mô hình đích mà quên map sẽ cho giá trị `null` một cách âm thầm. Với MapStruct, đặt `unmappedTargetPolicy = ReportingPolicy.ERROR` biến lỗi này thành lỗi compile. Không áp dụng cho mô hình đích cố ý chỉ lấy một phần field. Khi đó hãy dùng `@Mapping(target = ..., ignore = true)` tường minh.

**Dịch mọi lỗi của SDK bên ngoài thành kết quả hoặc exception của lõi ngay tại adapter.** Cơ chế: nếu exception của nhà cung cấp lọt vào use case, lõi phụ thuộc vào SDK, và đổi nhà cung cấp phải sửa logic nghiệp vụ. Không áp dụng cho lỗi lập trình (null, cấu hình sai), loại lỗi này nên để nổ lên.

**Đặt quyết định hiệu năng của query trong adapter, không đẩy lên port.** Cơ chế: port nói "lịch một ngày", còn adapter chọn index, cửa sổ thời gian, fetch join. Thay đổi hiệu năng nhờ vậy không chạm lõi. Không áp dụng khi nghiệp vụ thật sự cần nói về phân trang hay giới hạn. Khi đó hãy mô hình hóa nó thành khái niệm của lõi.

## 6.6 Lỗi thường gặp trong production

**N+1 query sau khi tách mô hình.** Triệu chứng: endpoint xem lịch tuần từ 40 ms tăng lên 900 ms; log SQL có hàng trăm câu `select` giống nhau. Nguyên nhân gốc: mapper duyệt quan hệ lazy của JPA entity để dựng domain, mỗi lần duyệt kích hoạt một query. Phát hiện: đếm số statement mỗi request bằng thống kê của Hibernate hoặc datasource proxy; cảnh báo khi vượt ngưỡng. Khắc phục: query của adapter nạp đúng dữ liệu cần (fetch join, projection) trước khi map; mapper không bao giờ chạm quan hệ lazy.

**Field mới luôn null trong DB.** Triệu chứng: "ghi chú của bác sĩ" lưu xong đọc lại thì mất. Nguyên nhân gốc: thêm field vào domain và JPA entity nhưng quên mapper chiều ghi. Phát hiện: test round-trip cho mỗi adapter (lưu, đọc lại, so sánh bằng nhau). Khắc phục: test round-trip bắt buộc; cấu hình mapper báo lỗi khi thiếu field.

**Mất cập nhật khi hai lễ tân sửa cùng lịch.** Triệu chứng: thay đổi của một người biến mất không có lỗi nào. Nguyên nhân gốc: domain không mang version, nên entity dựng lại từ domain mất giá trị version đã đọc, và câu `UPDATE` không còn điều kiện nào để phát hiện ghi đè. Phát hiện: audit log cho thấy hai lần sửa liên tiếp mà lần sau không chứa thay đổi của lần trước. Khắc phục: version tường minh trong domain và adapter như ở mục 6.3; use case retry khi gặp xung đột.

## 6.7 Câu hỏi Senior/Architect

1. Port `AppointmentRepository extends JpaRepository<...>` vi phạm điều gì cụ thể? *Ý chính: API framework vào lõi; quyền truy cập vượt nhu cầu nghiệp vụ.*
2. So sánh ba chiến lược JPA và domain. Chiến lược nào mất dirty checking, và phải bù bằng gì? *Ý chính: (b); version tường minh.*
3. `@Entity` và `@Transactional` trong domain có nguy hiểm như nhau không? *Ý chính: metadata khác hành vi qua proxy; self-invocation; test bằng `new`.*
4. Validation "email đúng định dạng" và "không đặt lịch quá 60 ngày" đặt ở đâu, vì sao? *Ý chính: cú pháp ở adapter, nghiệp vụ ở lõi.*
5. Adapter cổng thanh toán nên chịu trách nhiệm gì, và lõi nên quyết định gì? *Ý chính: dịch lỗi, timeout, idempotency key; lõi quyết định nghiệp vụ khi Unavailable.*
6. Khi nào bạn chọn mapping tay thay vì MapStruct? *Ý chính: logic dựng object có kiểm tra; số field ít.*
7. Tách mô hình xong, hệ thống chậm gấp 20 lần. Bạn điều tra thế nào? *Ý chính: đếm statement, N+1 do mapper chạm lazy.*

## Nguồn tham khảo

- Robert C. Martin, *Clean Architecture*, Pearson, 2017 (phần VI — Details) — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- Spring Boot — Dependency Versions — https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html (truy cập 2026-10-07)
- Spring Boot — System Requirements — https://docs.spring.io/spring-boot/system-requirements.html (truy cập 2026-10-07)
- MapStruct — Maven Central metadata — https://repo1.maven.org/maven2/org/mapstruct/mapstruct/maven-metadata.xml (truy cập 2026-10-07)
