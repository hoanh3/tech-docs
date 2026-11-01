---
title: "Dependency Rule từ cơ chế: compile-time, runtime và component principles"
chapter: 2
status: final
updated: 2026-10-11
---

# 2. Dependency Rule từ cơ chế: compile-time, runtime và component principles

> **Tóm tắt** — Chương 1 kết luận rằng policy phải là phần nhận nhiều mũi tên phụ thuộc nhất. Nhưng lúc runtime, policy lại phải *gọi* database và gửi email. Chương này giải thích vì sao hai điều đó không mâu thuẫn: [source-code dependency](./appendix-a-glossary.md#source-code-dependency) và [flow of control](./appendix-a-glossary.md#flow-of-control) là hai đồ thị khác nhau, và polymorphism cho phép chúng đi ngược chiều. Từ đó, [Dependency Rule](./appendix-a-glossary.md#dependency-rule) được phát biểu ở mức class, rồi mở rộng lên mức component bằng sáu [component principles](./appendix-a-glossary.md#component-principles) và ba metric đo được. Đọc xong, bạn có thể đặt interface đúng package, phát hiện chu trình phụ thuộc và đo xem một component đang nằm ở "vùng đau" hay không.
>
> **Tiền đề** — [Chương 1](./01-what-architecture-optimizes.md) (policy, detail, level). DIP ở mức class và DI container: [chương 3 bộ Design Pattern](../design-patterns-first-principles/03-dependency-direction.md).
>
> **Câu hỏi chương này trả lời**
> - Làm sao use case gọi database mà không phụ thuộc vào database?
> - Interface của boundary thuộc về phía nào, và đặt sai thì hậu quả là gì?
> - Dữ liệu nào được phép đi qua boundary?
> - Đo mức tuân thủ Dependency Rule ở mức component bằng gì?

**Luận điểm của chương**: Dependency Rule không phải quy ước vẽ vòng tròn mà là hệ quả trực tiếp của câu hỏi *ai phải sửa, build lại, deploy lại khi X đổi*; stability metrics biến nó thành thứ đo được.

## 2.1 Khái niệm & bài toán gốc

Use case "đặt lịch" phải lưu lịch hẹn vào PostgreSQL. Cách viết trực tiếp nhất là use case gọi `JpaAppointmentRepository`. Nhưng muốn gọi một class thì phải nhắc tên nó trong code, mà nhắc tên nghĩa là phụ thuộc: khi class đó đổi chữ ký hoặc đổi package, use case phải compile lại. Theo chương 1, kết quả là mũi tên chảy về detail, đúng điều cần tránh.

Bài toán vì vậy là: làm sao để luồng gọi đi từ policy xuống detail, trong khi mũi tên phụ thuộc trong code đi từ detail lên policy? Nếu không làm được, "policy ở trung tâm" chỉ là khẩu hiệu. Robert C. Martin phát biểu yêu cầu này thành Dependency Rule trong bài blog "The Clean Architecture" (2012-08-13): source-code dependency chỉ được hướng vào trong, và code ở vòng trong không được nhắc tên bất cứ thứ gì ở vòng ngoài. Cũng trong bài đó, ông nói rõ các vòng tròn chỉ là sơ đồ. Không có quy định phải đúng bốn vòng, có thể cần nhiều hơn, nhưng Dependency Rule thì luôn áp dụng. Bộ tài liệu này lấy quy tắc làm bất biến, còn các vòng tròn chỉ là một cách vẽ.

## 2.2 Cơ chế hoạt động

### 2.2.1 Hai đồ thị: ai gọi ai và ai biết ai

Mọi chương trình có hai đồ thị. *Flow of control* là thứ tự lời gọi lúc runtime: controller → use case → repository → database. *Source-code dependency* là quan hệ "A nhắc tên B", quyết định ai phải compile lại khi ai đổi. Khi chỉ dùng lời gọi trực tiếp, hai đồ thị trùng nhau: muốn gọi B thì phải biết B.

Polymorphism tách hai đồ thị ra. Use case gọi một interface `AppointmentRepository`; lúc runtime, lời gọi đi tới `JpaAppointmentRepository` qua dynamic dispatch. Nhưng trong code, use case chỉ nhắc tên interface, còn class JPA nhắc tên interface để implement nó. Mũi tên source-code từ JPA adapter trỏ *lên* interface, ngược chiều luồng gọi. Đây chính là cơ chế của DIP ở mức class, đã trình bày ở [chương 3 bộ Design Pattern](../design-patterns-first-principles/03-dependency-direction.md). Chương này chỉ dùng nó như một viên gạch.

```mermaid
flowchart LR
  subgraph runtime["Flow of control (runtime)"]
    direction LR
    UC1[BookAppointment] -->|gọi| JPA1[JpaAppointmentRepository] -->|SQL| DB1[(PostgreSQL)]
  end
  subgraph compile["Source-code dependency (compile-time)"]
    direction LR
    UC2[BookAppointment] -->|nhắc tên| PORT[AppointmentRepository]
    JPA2[JpaAppointmentRepository] -->|implements| PORT
  end
```

### 2.2.2 Ai sở hữu interface

Có interface chưa đủ. Mũi tên chỉ thật sự đảo chiều khi interface *thuộc về phía policy*: nằm trong package hoặc module của policy, được đặt tên và định hình theo nhu cầu của policy. Nếu `AppointmentRepository` nằm trong package `infrastructure.persistence` cùng với class JPA, use case vẫn phải import một package hạ tầng. Lúc đó mũi tên ở mức package vẫn chảy ra ngoài. Nếu package đó nằm trong một module build riêng (`infrastructure`), module chứa use case phải khai báo phụ thuộc vào module ấy. Hibernate và driver JDBC lọt vào classpath của use case, và mỗi lần `infrastructure` release đều buộc phía use case build và test lại.

Dấu hiệu thực tế của interface đặt sai chỗ là nó nói ngôn ngữ của detail: `findByDoctorIdAndStartAtBetween`, trả về `Page<AppointmentEntity>`, nhận `Specification<T>`. Interface do policy sở hữu nói ngôn ngữ nghiệp vụ, ví dụ `scheduleOf(DoctorId, LocalDate)` trả về `DoctorSchedule`. Quy tắc suy ra từ đây: *bên dùng định nghĩa interface, bên cung cấp implement nó*. Quy tắc này còn có tên là "required interface", phân biệt với "provided interface" của thư viện.

### 2.2.3 Dữ liệu nào được qua boundary

Lời gọi qua [boundary](./appendix-a-glossary.md#boundary) mang theo dữ liệu, và dữ liệu cũng tạo phụ thuộc. Nếu adapter truyền vào use case một JPA entity, use case phải biết kiểu đó, nghĩa là biết annotation JPA và lazy proxy của Hibernate. Nếu use case trả ra ngoài một domain entity rồi controller serialize nó thành JSON, thì mỗi lần đổi field trong domain sẽ làm đổi API công khai. Cả hai trường hợp đều vi phạm Dependency Rule theo đường dữ liệu, dù đường lời gọi vẫn đúng.

Từ đó suy ra quy tắc: dữ liệu qua boundary là cấu trúc đơn giản, thuộc về phía trong hoặc trung lập (record, kiểu nguyên thủy, value object của domain khi đi *vào* trong), không bao giờ là kiểu của vòng ngoài. Chiều ra cần cẩn thận hơn. Trả domain object cho adapter là được, vì adapter được phép biết domain. Nhưng adapter không nên để domain object đi tiếp ra ngoài hệ thống, ví dụ thẳng vào JSON response. Chi phí của quy tắc này là mapping, và chương 6 bàn khi nào chấp nhận nới lỏng.

### 2.2.4 Từ class lên component: sáu nguyên lý

Một hệ thống thật có hàng trăm class gom thành module, JAR hoặc package được enforce. Bộ tài liệu gọi chung các đơn vị này là [component](./appendix-a-glossary.md#component). Dependency Rule ở mức class không tự đảm bảo tính đúng ở mức component. Martin trình bày sáu nguyên lý cho tầng này từ giữa thập niên 1990 (thường được dẫn là loạt bài trên tạp chí *C++ Report*; nguồn gốc và mốc năm này chưa được xác minh), sau đó gom lại trong các cuốn sách của ông, gần nhất là phần IV của *Clean Architecture*.

Ba nguyên lý về cohesion, tức cái gì nên nằm chung một component:

- **REP — Reuse/Release Equivalence**: đơn vị được tái sử dụng cũng phải là đơn vị được release, có version.
- **CCP — Common Closure**: gom những class thay đổi cùng lúc, vì cùng lý do. Đây là SRP ở mức component.
- **CRP — Common Reuse**: đừng bắt người dùng phụ thuộc vào thứ họ không dùng. Class nào không dùng cùng nhau thì không nên nằm chung.

Ba nguyên lý này kéo nhau theo hình tam giác. Theo các bản tóm tắt sách *Clean Architecture* (chưa đối chiếu với bản in), REP và CCP có xu hướng làm component to ra, còn CRP làm nó nhỏ lại. Martin khuyên giai đoạn đầu dự án nên ưu tiên CCP, vì lúc đó dễ phát triển quan trọng hơn dễ tái sử dụng. Lý do có thể suy ra trực tiếp: đầu dự án, chi phí lớn nhất là thay đổi lan qua nhiều component, còn chưa có ai tái sử dụng component để mà bị ảnh hưởng.

Ba nguyên lý về coupling, tức các component nối với nhau thế nào:

- **ADP — Acyclic Dependencies**: đồ thị phụ thuộc giữa các component không được có chu trình. Nếu A → B → C → A, ba component này thực chất là một: không release, test hay hiểu riêng được cái nào.
- **SDP — Stable Dependencies**: phụ thuộc theo hướng ổn định hơn. Component dễ đổi nên phụ thuộc vào component khó đổi, không ngược lại.
- **SAP — Stable Abstractions**: component càng ổn định thì càng phải trừu tượng, để có thể mở rộng mà không phải sửa.

SDP trùng với Dependency Rule vì Dependency Rule buộc mọi vòng ngoài trỏ vào vòng trong, nên vòng trong có Ca cao và I thấp. Hai quy tắc chỉ tách nhau khi có một policy mà không ai phụ thuộc vào. SAP giải thích vì sao vòng trong phải chứa interface. ADP còn có hệ quả ở mức vận hành: hai component nằm chung một chu trình, hoặc phụ thuộc vào phần cụ thể của nhau, phải được deploy cùng phiên bản. Đây là vế "deploy lại" của câu hỏi ở đầu chương. Một component ổn định (nhiều thứ phụ thuộc vào nó) mà lại cụ thể thì không ai sửa được nó mà không làm vỡ người khác.

### 2.2.5 Ba metric: I, A, D

"Ổn định" ở đây không có nghĩa là ít bug. Nó có nghĩa là *khó đổi vì có nhiều người phụ thuộc*. Martin định lượng điều này bằng các công thức sau, được giải thích chi tiết ở [weblogs.asp.net](#nguồn-tham-khảo):

- **Ca** (afferent coupling, fan-in): số class bên ngoài phụ thuộc vào class trong component.
- **Ce** (efferent coupling, fan-out): số class trong component phụ thuộc vào class bên ngoài.
- **[Instability](./appendix-a-glossary.md#instability)** I = Ce / (Ca + Ce). I = 0 là rất ổn định, I = 1 là rất bất ổn định.
- **[Abstractness](./appendix-a-glossary.md#abstractness)** A = Na / Nc, tức tỷ lệ interface và abstract class trên tổng số class.
- **[Distance from the main sequence](./appendix-a-glossary.md#distance-from-the-main-sequence)** D = |A + I − 1|, trong khoảng 0..1.

Đường A + I = 1 là "main sequence". Một component nằm gần đường này thì hoặc ổn định và trừu tượng, hoặc bất ổn và cụ thể, cả hai đều lành mạnh. Góc (0, 0) là [zone of pain](./appendix-a-glossary.md#zone-of-pain): ổn định và cụ thể, nhiều thứ phụ thuộc vào nó nhưng không có abstraction để mở rộng, nên mỗi lần sửa đều đau. Góc (1, 1) là zone of uselessness: abstraction không ai dùng. Cần một lưu ý về ký hiệu. Sách *Clean Architecture* và JDepend gọi giá trị chuẩn hóa 0..1 là D, trong khi một số nguồn gọi giá trị này là D′ và dùng D cho bản chia thêm √2. Bộ tài liệu này luôn dùng D = |A + I − 1|.

## 2.3 Ví dụ thực tế

Module `scheduling` của hệ thống phòng khám, khoảng 60 class, chia bốn package. Đoạn code sau cho thấy interface nằm ở đâu. Đó là chi tiết quyết định hướng mũi tên.

```java
// com/clinic/scheduling/application/port/out/DoctorScheduleRepository.java
package com.clinic.scheduling.application.port.out;

import com.clinic.scheduling.domain.DoctorId;
import com.clinic.scheduling.domain.DoctorSchedule;
import java.time.LocalDate;

// Interface thuộc phía use case: nói ngôn ngữ nghiệp vụ, không có kiểu JPA nào
public interface DoctorScheduleRepository {
    DoctorSchedule scheduleOf(DoctorId doctor, LocalDate day);
    void save(DoctorSchedule schedule);
}
```

```java
// com/clinic/scheduling/adapter/out/persistence/JpaDoctorScheduleRepository.java
package com.clinic.scheduling.adapter.out.persistence;

import com.clinic.scheduling.application.port.out.DoctorScheduleRepository;  // mũi tên trỏ VÀO trong
import com.clinic.scheduling.domain.*;
import org.springframework.stereotype.Repository;
import java.time.LocalDate;

@Repository
class JpaDoctorScheduleRepository implements DoctorScheduleRepository {   // package-private
    private final AppointmentJpaRepository jpa;   // Spring Data interface, ở lại trong adapter
    JpaDoctorScheduleRepository(AppointmentJpaRepository jpa) { this.jpa = jpa; }

    @Override
    public DoctorSchedule scheduleOf(DoctorId doctor, LocalDate day) {
        var rows = jpa.findByDoctorIdAndDay(doctor.value(), day);
        return ScheduleMapper.toDomain(doctor, rows);    // dịch row → domain tại boundary
    }

    @Override
    public void save(DoctorSchedule schedule) { /* ... map ngược và lưu ... */ }
}
```

Hai chi tiết đáng chú ý. Thứ nhất, `AppointmentJpaRepository` (Spring Data) và `ScheduleMapper` không bao giờ xuất hiện ngoài package adapter, nên đổi ORM chỉ chạm package này. Thứ hai, class adapter là package-private. Spring vẫn tạo được bean, nhưng code ở package khác không thể vô tình gọi thẳng nó. Chương 8 dựa trên đúng cơ chế này.

Áp metric cho bốn package (số liệu minh họa, đếm theo class):

| Package | Ca | Ce | I | A | D | Nhận xét |
|---|---|---|---|---|---|---|
| `domain` | 18 | 0 | 0,00 | 0,15 | 0,85 | Rất ổn định nhưng cụ thể: gần zone of pain *về mặt công thức* |
| `application` (use case + port) | 9 | 6 | 0,40 | 0,45 | 0,15 | Gần main sequence |
| `adapter.in.web` | 0 | 11 | 1,00 | 0,00 | 0,00 | Bất ổn và cụ thể: đúng vai trò |
| `adapter.out.persistence` | 0 | 9 | 1,00 | 0,00 | 0,00 | Như trên |

Dòng `domain` cho thấy metric phải được đọc kèm ngữ cảnh. Domain entity và value object là class cụ thể, nên A thấp và D cao. Theo công thức, `domain` nằm gần zone of pain. Nhưng "đau" ở đây chỉ xảy ra nếu domain phải đổi vì lý do kỹ thuật. Nếu domain chỉ đổi khi nghiệp vụ đổi, thì sự ổn định đó là điều mong muốn. Zone of pain thật sự là thứ cụ thể, ổn định *và hay phải sửa*: schema database dùng chung, một module `common` chứa DTO của mọi team. Bài học rút ra là D là tín hiệu để điều tra, không phải điểm số để tối ưu.

Về công cụ, JDepend tính đủ Ca, Ce, A, I, D và phát hiện chu trình. Tuy vậy, bản release cuối của nó là 2.10 từ tháng 3/2020, nên nên coi đây là công cụ ổn định nhưng đã ngừng phát triển ([GitHub clarkware/jdepend](#nguồn-tham-khảo)). Structure101, một công cụ phân tích cấu trúc thương mại, đã được SonarSource mua lại năm 2024. ArchUnit vừa kiểm tra được chu trình và quy tắc layer (chương 8), vừa tính được Ca, Ce, I, A và D chuẩn hóa qua `ArchitectureMetrics.componentDependencyMetrics(...)` ([ArchUnit User Guide](#nguồn-tham-khảo)). Vì vậy một bộ test trong CI có thể vừa chặn vi phạm vừa xuất số liệu metric. Đây là lựa chọn được duy trì tốt hơn JDepend.

## 2.4 Trade-off & so sánh

Quyết định cụ thể nhất của chương là đặt interface của boundary ở đâu.

| Phương án | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Không interface, gọi trực tiếp | Use case import class hạ tầng | Detail chắc chắn không đổi và không cần test lõi tách rời | Mọi thay đổi hạ tầng lan vào policy; test lõi cần DB | Thấp nhất |
| Interface nằm cùng hạ tầng | `infra` chứa cả interface lẫn implementation | Muốn mock cho test nhưng chưa muốn tái cấu trúc package | Package policy vẫn phụ thuộc package hạ tầng; interface trôi về ngôn ngữ ORM | Thấp, nhưng tạo cảm giác an toàn giả |
| Interface thuộc phía policy | [Port](./appendix-a-glossary.md#port) (interface do lõi sở hữu) trong package application/domain, [adapter](./appendix-a-glossary.md#adapter) implement | Rule nhiều, cần test nhanh, có hoặc sẽ có nhiều adapter | Domain mỏng: thêm một lớp không mang ý nghĩa | Trung bình: thêm interface và mapping |
| Interface ở component API riêng | Tách `scheduling-api` thành JAR riêng, cả hai bên phụ thuộc vào | Nhiều team, release độc lập, plugin bên thứ ba | Một team, một repo: thêm build module và version mà không thu được gì | Cao: thêm artifact và quản lý version |

Khuyến nghị mặc định: đặt interface thuộc phía policy, trong cùng module với use case. Chỉ tách thành component API riêng khi thật sự có hai đơn vị release độc lập. Điều sẽ làm thay đổi khuyến nghị này là một hệ thống mà hạ tầng gần như là nghiệp vụ, ví dụ một công cụ ETL. Ở đó gọi trực tiếp thường trung thực hơn là bọc mọi thứ trong interface.

## 2.5 Best practices

**Đặt tên port theo nhu cầu của use case, không theo khả năng của công cụ.** Cơ chế: interface nói ngôn ngữ nghiệp vụ thì sẽ không phải đổi khi đổi ORM; interface lộ `Pageable` hay `Specification` thì đã kéo detail vào trong. Không áp dụng cho port mà phân trang là nghiệp vụ thật, ví dụ API "xem lịch theo trang". Khi đó hãy định nghĩa kiểu phân trang của riêng mình.

**Cấm chu trình giữa các package bằng kiểm tra tự động ngay từ đầu.** Cơ chế: chu trình biến nhiều component thành một khối, và nó tăng theo thời gian vì mỗi lần thêm một import ngược đều rẻ. Gỡ một chu trình đã cắm rễ đắt hơn nhiều so với chặn nó từ đầu. Không áp dụng nguyên văn cho codebase cũ đã có sẵn chu trình. Khi đó hãy đóng băng các vi phạm hiện có (`FreezingArchRule`, chương 8) và chỉ chặn chu trình mới, vì cấm ngay sẽ làm build đỏ vĩnh viễn. Ở mức class trong cùng package, chu trình thường chấp nhận được.

**Làm adapter package-private và chỉ public interface.** Cơ chế: compiler trở thành người kiểm tra Dependency Rule miễn phí; code bên ngoài không thể nhắc tên thứ nó không nhìn thấy. Không áp dụng được khi framework đòi class public. Spring không đòi điều đó với bean thông thường, nhưng một số thư viện dựa trên reflection có thể đòi.

**Đọc D như tín hiệu, không tối ưu nó như KPI.** Cơ chế: package domain gồm class cụ thể luôn có D cao, và ép thêm interface để "kéo D xuống" chỉ tạo ra abstraction rỗng. Không áp dụng cho module dùng chung giữa nhiều team. Ở đó D cao kèm tần suất sửa cao là cảnh báo thật.

## 2.6 Lỗi thường gặp trong production

**Truy vấn ẩn hoặc `LazyInitializationException` khi serialize response.** Triệu chứng: với `spring.jpa.open-in-view` ở giá trị mặc định (bật), endpoint chậm vì Jackson kích hoạt hàng loạt truy vấn lazy trong lúc serialize; khi đã tắt cấu hình đó, endpoint trả lỗi 500 với `LazyInitializationException`. Nguyên nhân gốc chung: JPA entity đi xuyên qua boundary ra tới controller, nên Jackson chạm vào quan hệ lazy. Đây là vi phạm Dependency Rule theo đường dữ liệu (mục 2.2.3). Phát hiện: tìm controller trả về kiểu có annotation `@Entity`; đếm số câu SQL mỗi request. Khắc phục: use case trả response model riêng; đặt `spring.jpa.open-in-view=false` để vi phạm lộ ra thành lỗi ngay thay vì thành truy vấn ẩn.

**Module `common` mà mọi team sợ sửa.** Triệu chứng: một thay đổi nhỏ trong `common` phải build lại toàn bộ hệ thống và có tranh cãi giữa các team. Nguyên nhân gốc: component cụ thể, rất ổn định (Ca lớn) và hay bị sửa, tức zone of pain thật. Phát hiện: Ca và tần suất commit của module trong 90 ngày. Khắc phục: tách theo CCP; thứ thuộc một bounded context thì trả về context đó (chương 10).

**Chu trình package làm không tách module được.** Triệu chứng: khi định tách `payment` ra thành module riêng, phát hiện `payment` import `scheduling` và ngược lại. Nguyên nhân gốc: thiếu kiểm tra chu trình, nên mỗi lần thêm một import ngược đều "tiện". Phát hiện: báo cáo chu trình của JDepend hoặc rule chu trình của ArchUnit (chương 8). Khắc phục: đảo một chiều bằng interface thuộc phía cần ổn định hơn, hoặc dùng event (chương 11).

## 2.7 Câu hỏi Senior/Architect

1. Vẽ flow of control và source-code dependency cho luồng "đặt lịch → lưu DB". Chỉ ra mũi tên nào bị đảo, và bằng cơ chế ngôn ngữ nào? *Ý chính: dynamic dispatch qua interface.*
2. Interface `AppointmentRepository` nằm trong package `infrastructure`. Dependency Rule có được tuân thủ không? *Ý chính: không, vì ownership quyết định hướng mũi tên ở mức package.*
3. Vì sao trả JPA entity từ use case ra controller là vi phạm kiến trúc, dù không có import ngược nào? *Ý chính: phụ thuộc theo đường dữ liệu.*
4. ADP nói gì? Chu trình giữa ba package gây ra hệ quả cụ thể nào cho release và test? *Ý chính: ba package thành một đơn vị.*
5. Tính I cho một package có Ca = 0, Ce = 7. Package đó nên là loại gì? *Ý chính: I = 1, nên là adapter cụ thể.*
6. Package domain có D = 0,85. Có nên thêm interface để giảm D không? *Ý chính: không; ổn định vì nghiệp vụ là mong muốn; D là tín hiệu, không phải KPI.*
7. Bạn enforce SDP và ADP trong CI bằng cách nào? *Ý chính: rule chu trình và rule hướng phụ thuộc của ArchUnit; `ArchitectureMetrics` để xuất I, A, D.*

## Nguồn tham khảo

- Robert C. Martin, "The Clean Architecture", 2012-08-13 — https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html (truy cập 2026-10-07)
- Robert C. Martin, *Clean Architecture*, Pearson, 2017, phần IV (Component Principles) — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- Giải thích metric Ca, Ce, I, A, D — https://weblogs.asp.net/spano/dependencies-metrics (truy cập 2026-10-07)
- ArchUnit User Guide (Software Architecture Metrics) — https://www.archunit.org/userguide/html/000_Index.html (truy cập 2026-10-09)
- JDepend (GitHub, release 2.10, 2020) — https://github.com/clarkware/jdepend (truy cập 2026-10-07)
- SonarSource mua lại Structure101 (2024) — https://www.matheson.com/experience-highlights/sonarsource-sa-on-its-acquisition-of-structure101/ (truy cập 2026-10-07)
