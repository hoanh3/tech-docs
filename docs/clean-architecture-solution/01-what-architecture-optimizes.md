---
title: "Kiến trúc tối ưu cho cái gì: chi phí thay đổi, policy vs detail"
chapter: 1
status: final
updated: 2026-10-11
---

# 1. Kiến trúc tối ưu cho cái gì: chi phí thay đổi, policy vs detail

> **Tóm tắt** — Trước khi bàn vòng tròn hay lục giác, cần trả lời một câu hỏi: kiến trúc phần mềm tối ưu đại lượng nào? Chương này trả lời rằng đại lượng đó là chi phí thay đổi trong suốt vòng đời hệ thống. Cách giữ chi phí ấy thấp là tách [policy](./appendix-a-glossary.md#policy) khỏi [detail](./appendix-a-glossary.md#detail) và để detail ở trạng thái thay được. Đọc xong, bạn có thể chỉ ra vì sao một codebase "controller → service → repository" chuẩn chỉnh vẫn ngày càng khó sửa, và nói được kiến trúc nên trì hoãn quyết định nào.
>
> **Tiền đề** — Không bắt buộc. Nếu chưa quen khái niệm coupling và trục thay đổi, đọc [chương 1 của bộ Design Pattern](../design-patterns-first-principles/01-forces-and-indirection.md).
>
> **Câu hỏi chương này trả lời**
> - Kiến trúc tốt khác kiến trúc tồi ở đại lượng đo được nào?
> - Policy và detail là gì, và "level" của policy nghĩa là gì?
> - Vì sao layered architecture truyền thống làm nghiệp vụ phụ thuộc vào database?
> - "Giữ option mở" nghĩa là trì hoãn quyết định nào, và trì hoãn để được gì?

**Luận điểm của chương**: kiến trúc không phải cấu trúc thư mục mà là quyết định *trì hoãn được cái gì*; kiến trúc tốt giữ detail (database, framework, UI) ở trạng thái thay được với chi phí thấp.

## 1.1 Khái niệm & bài toán gốc

Hình dung một hệ thống đặt lịch khám cho chuỗi phòng khám, viết bằng Spring Boot theo kiểu quen thuộc: `AppointmentController` gọi `AppointmentService`, service gọi `AppointmentRepository` (Spring Data JPA), và class `Appointment` vừa là JPA `@Entity` vừa là chỗ đặt logic nghiệp vụ. Năm đầu mọi thứ trơn tru. Đến năm thứ hai, yêu cầu "bác sĩ VIP được nhận thêm một ca chồng giờ" khiến team sửa năm nơi (bảy file), phải dựng PostgreSQL bằng Testcontainers chỉ để test một quy tắc so sánh thời gian, và một lần nâng cấp framework làm vỡ cả test của quy tắc nghiệp vụ. Không có dòng code nào "sai", vậy mà mỗi thay đổi đều đắt hơn lần trước.

Robert C. Martin đặt mục tiêu của kiến trúc đúng vào chỗ đau này: giảm tối đa nhân lực cần để xây dựng và bảo trì hệ thống ([*Clean Architecture*, 2017, chương 1](#nguồn-tham-khảo)). Trong cùng chương, ông đưa ra đồ thị cho thấy một công ty tăng gấp nhiều lần số kỹ sư trong khi năng suất đi ngang. Cần đọc đồ thị đó đúng bản chất: Martin chỉ nói đó là dữ liệu thật của một công ty muốn giấu tên, không kèm nghiên cứu hay phương pháp đo nào. Nó là một case study giai thoại để minh họa, không phải bằng chứng thực nghiệm. Luận điểm của chương này cũng không dựa vào đồ thị ấy. Nó dựa vào cơ chế ở mục 1.2.

Vậy [kiến trúc](./appendix-a-glossary.md#architecture) là gì? Ralph Johnson, theo lời Martin Fowler kể trong bài "Who Needs an Architect?" (IEEE Software, 2003), gọi kiến trúc là "the important stuff (whatever that is)": những quyết định mà ta ước gì làm đúng ngay từ sớm. Fowler diễn giải thêm thành "những thứ khó thay đổi". Cần lưu ý rằng cách nói "khó thay đổi" là diễn giải của Fowler, không chắc là nguyên văn của Johnson. Bộ tài liệu này dùng một định nghĩa vận hành được: kiến trúc là hình dạng của hệ thống (chia component thế nào, chúng phụ thuộc nhau ra sao) được chọn sao cho chi phí thay đổi luôn thấp trong suốt vòng đời. Định nghĩa này có ích vì nó đo được: đếm số file và số module phải sửa, phải build lại, phải test lại cho mỗi yêu cầu.

## 1.2 Cơ chế hoạt động

### 1.2.1 Chi phí thay đổi đến từ đâu

Một yêu cầu thay đổi tốn kém theo ba thành phần cộng dồn. Thứ nhất là *phạm vi sửa*: bao nhiêu nơi trong code phải đổi. Thứ hai là *phạm vi kiểm chứng*: bao nhiêu thứ phải build, test và deploy lại vì chúng phụ thuộc vào nơi bị sửa. Thứ ba là *chi phí phối hợp*: bao nhiêu người hay team phải đồng ý. Phạm vi kiểm chứng tăng theo số mũi tên [coupling](./appendix-a-glossary.md#coupling) trỏ vào phần bị sửa *khi thay đổi chạm vào interface của nó*: nếu B import A, mọi thay đổi chữ ký của A buộc B phải xem lại. Nếu thay đổi nằm gọn sau interface (chỉ sửa thân hàm), nơi phụ thuộc không phải xem lại. Chi phí phối hợp đi theo cùng hướng, vì người sở hữu B là người phải đồng ý khi chữ ký của A đổi.

Từ đó suy ra một hệ quả quan trọng. Phần code nhận nhiều mũi tên trỏ vào nhất nên là phần *ít có lý do thay đổi vì kỹ thuật nhất*. Nếu phần nhận nhiều mũi tên lại là lớp truy cập database, mỗi lần đổi ORM, đổi schema hay nâng cấp framework sẽ lan ra toàn hệ thống. Kiến trúc là việc sắp xếp sao cho mũi tên trỏ vào những thứ ổn định. Chương 2 biến nhận định này thành quy tắc có thể đo.

### 1.2.2 Policy, detail và level

Martin chia phần mềm thành hai loại thứ ([*Clean Architecture*, chương 15 và 19](#nguồn-tham-khảo)). *Policy* là quy tắc và thủ tục nghiệp vụ: "một bác sĩ không nhận hai lịch hẹn chồng giờ", "hủy trong vòng 24 giờ thì mất 30% phí". Policy là lý do hệ thống tồn tại; nó vẫn đúng nếu phòng khám quay về sổ giấy. *Detail* là những thứ cần để con người hoặc máy khác giao tiếp với policy: PostgreSQL, REST, Kafka, Spring, giao diện web. Detail quan trọng về vận hành nhưng không quyết định hành vi nghiệp vụ.

Policy cũng không đồng đều. Martin định nghĩa [level](./appendix-a-glossary.md#level) của một policy là khoảng cách của nó tới input và output. Quy tắc "không chồng giờ" nằm xa I/O nhất, nên level cao nhất. Quy tắc "khi đặt lịch qua app thì giữ chỗ 15 phút chờ thanh toán" phụ thuộc vào kênh vào cụ thể (app, cổng thanh toán), tức nằm gần I/O hơn, nên level thấp hơn. Code định dạng JSON trả về cho app nằm sát output, nên level thấp nhất. Policy level càng cao thì càng ít thay đổi vì lý do kỹ thuật. Đó chính là ứng viên cho chỗ "nhận nhiều mũi tên trỏ vào" ở mục 1.2.1. Policy vẫn thay đổi vì nghiệp vụ, đôi khi rất thường xuyên. Nhưng phần thay đổi thường là *thân* rule (điều kiện bên trong `canAccept`), không phải interface mà adapter phụ thuộc vào, nên thay đổi đó không lan ra ngoài.

### 1.2.3 Giữ option mở

Martin phát biểu chiến lược của kiến trúc là giữ càng nhiều option mở càng lâu càng tốt, và các option đó là detail ([*Clean Architecture*, chương 15](#nguồn-tham-khảo)). Lý do là thông tin tăng theo thời gian. Ở tuần thứ hai của dự án, team chưa biết tải thật, chưa biết báo cáo nào sẽ được dùng, chưa biết có cần đẩy event cho hệ thống bảo hiểm hay không. Chọn database hay message broker lúc đó là đặt cược khi ít thông tin nhất. Nếu policy không phụ thuộc vào lựa chọn ấy, ta có thể chọn muộn, hoặc chọn sai rồi đổi với chi phí khu trú trong một [adapter](./appendix-a-glossary.md#adapter) (code chuyển đổi giữa lõi và một công nghệ cụ thể, xem chương 3).

"Giữ option mở" không có nghĩa là không chọn. Hệ thống vẫn phải chạy trên một database cụ thể từ ngày đầu. Ý nghĩa thực sự là lựa chọn ấy *không được lan vào policy*. Chi phí của chiến lược là thêm interface và thêm mapping. Chương 6 và chương 13 bàn khi nào chi phí đó đáng.

### 1.2.4 Vì sao layered truyền thống đi ngược hướng

Kiến trúc ba tầng kinh điển (presentation → business → data access) có mũi tên phụ thuộc trùng với luồng gọi: tầng nghiệp vụ gọi xuống tầng dữ liệu nên import tầng dữ liệu. Trong Spring, điều này thường còn tệ hơn vì domain object *chính là* JPA entity. Vậy là policy level cao nhất mang annotation của detail level thấp nhất.

```mermaid
flowchart LR
  subgraph L["Layered truyền thống"]
    C1[Controller] --> S1[Service] --> R1[Repository JPA] --> DB1[(PostgreSQL)]
    S1 --> E1["Appointment @Entity"]
    R1 --> E1
  end
  subgraph P["Hướng phụ thuộc vào policy"]
    C2[Controller] --> U2[Use case]
    U2 --> D2[Domain: Appointment]
    U2 --> PORT["AppointmentRepository (interface)"]
    JPA2[JPA adapter] -.implements.-> PORT
    JPA2 --> DB2[(PostgreSQL)]
  end
```

Ở hình bên trái, mọi mũi tên cuối cùng đều chảy về database, nên database và ORM là phần "nhận nhiều mũi tên nhất". Theo mục 1.2.1, mỗi thay đổi của chúng lan ra toàn hệ thống. Ở hình bên phải, adapter JPA trỏ *vào* interface do phía nghiệp vụ sở hữu, nên mũi tên chảy về domain. Bên phải chỉ có thêm một interface và một adapter. Khác biệt then chốt là hướng mũi tên giữa nghiệp vụ và persistence, và chương 2 giải thích vì sao đảo được mũi tên đó mà không đổi luồng gọi lúc runtime.

### 1.2.5 Screaming Architecture

Một hệ quả khác của layered truyền thống là cấu trúc thư mục nói về framework thay vì nghiệp vụ: `controller/`, `service/`, `repository/`, `entity/`. Martin gọi yêu cầu ngược lại là [Screaming Architecture](./appendix-a-glossary.md#screaming-architecture) (blog Clean Coder, 2011-09-30): nhìn cấu trúc cấp cao nhất phải thấy ngay "đặt lịch", "thanh toán", "thông báo", giống như bản vẽ nhà thấy ngay phòng ngủ và bếp. Đây không chỉ là chuyện thẩm mỹ. Khi cấu trúc theo nghiệp vụ, một thay đổi nghiệp vụ có xu hướng nằm gọn trong một thư mục, tức phạm vi sửa ở mục 1.2.1 nhỏ lại. Nhưng thư mục chỉ *phản ánh* kiến trúc, không tạo ra nó: đổi tên `service/` thành `scheduling/` mà rule vẫn nằm trong `@Entity` và trong tên query Spring Data thì chi phí thay đổi giữ nguyên. Chương 8 bàn các cách đóng gói cụ thể.

## 1.3 Ví dụ thực tế

Bối cảnh: hệ thống đặt lịch cho 40 phòng khám, khoảng 3.000 lịch hẹn mỗi ngày, team 6 kỹ sư, Spring Boot 4.1 với PostgreSQL. Dưới đây là cách code thường trông ở năm thứ hai. Phần quan trọng là quy tắc nghiệp vụ nằm ở đâu và phụ thuộc vào gì.

```java
// com/clinic/entity/Appointment.java — vừa là JPA entity vừa chứa rule
package com.clinic.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "appointments")
public class Appointment {
    @Id @GeneratedValue private Long id;
    @ManyToOne(fetch = FetchType.LAZY) private DoctorEntity doctor;
    private LocalDateTime startAt;
    private LocalDateTime endAt;
    @Enumerated(EnumType.STRING) private AppointmentStatus status;

    protected Appointment() { }             // JPA bắt buộc constructor rỗng

    public static Appointment book(DoctorEntity doctor, LocalDateTime start, LocalDateTime end) {
        var a = new Appointment();
        a.doctor = doctor; a.startAt = start; a.endAt = end; a.status = AppointmentStatus.BOOKED;
        return a;
    }
    // getter/setter cho mọi field ...
}
```

```java
// com/clinic/service/AppointmentService.java
package com.clinic.service;

import com.clinic.entity.*;
import com.clinic.repository.AppointmentRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.time.LocalDateTime;

@Service
public class AppointmentService {
    private final AppointmentRepository repo;
    public AppointmentService(AppointmentRepository repo) { this.repo = repo; }

    @Transactional
    public Appointment book(Long doctorId, LocalDateTime start, LocalDateTime end) {
        // Rule nghiệp vụ "không chồng giờ" được diễn đạt bằng tên một derived query của Spring Data
        boolean overlap = repo.existsByDoctorIdAndStartAtLessThanAndEndAtGreaterThan(
                doctorId, end, start);
        if (overlap) throw new IllegalStateException("Bác sĩ đã có lịch");
        var a = Appointment.book(repo.getDoctorReference(doctorId), start, end); // factory public; getDoctorReference tự viết
        return repo.save(a);
    }
}
```

Rule "không chồng giờ", tức policy level cao nhất của hệ thống, đang được diễn đạt bằng *tên một method Spring Data*. Muốn đọc rule, phải hiểu quy ước đặt tên query của Spring Data. Muốn test rule, phải có database. Khi yêu cầu "bác sĩ VIP được chồng một ca" xuất hiện, thay đổi lan sang repository (query mới), service (rẽ nhánh), entity `DoctorEntity` (cờ VIP), migration schema và test tích hợp. Năm nơi (bảy file) phải sửa cho một quy tắc chỉ dài hai dòng.

Cùng rule đó, khi đặt ở vị trí không phụ thuộc detail, trông như sau:

```java
// com/clinic/scheduling/domain/DoctorSchedule.java — Java thuần, không import framework
package com.clinic.scheduling.domain;

import java.util.List;

public final class DoctorSchedule {
    private final DoctorId doctorId;
    private final boolean vip;
    private final List<TimeSlot> booked;

    public DoctorSchedule(DoctorId doctorId, boolean vip, List<TimeSlot> booked) {
        this.doctorId = doctorId; this.vip = vip; this.booked = List.copyOf(booked);
    }

    public boolean canAccept(TimeSlot requested) {
        long overlaps = booked.stream().filter(requested::overlaps).count();
        return overlaps == 0 || (vip && overlaps == 1);   // rule VIP: đúng một ca chồng
    }
}
```

Bây giờ rule là một biểu thức boolean, test được bằng JUnit thuần trong vài mili giây. Việc lấy `booked` từ đâu (một query, một cache, một service khác) là chuyện của adapter. Phạm vi sửa không biến mất: vẫn phải thêm migration cho cờ VIP, thêm việc nạp `vip` trong adapter, và sửa `DoctorSchedule`. Khác biệt là rule chỉ còn ở một nơi, test được không cần database, còn phần sửa ở adapter chỉ là ánh xạ cơ học. `TimeSlot` và `DoctorId` là value object được định nghĩa ở chương 5. Cái giá là phải có một chỗ nạp `DoctorSchedule` từ database và chuyển dữ liệu qua lại. Chương 4 và 6 xây phần đó. Với 3.000 lịch mỗi ngày, mỗi bác sĩ chỉ có vài chục slot trong một ngày, nên nạp danh sách slot vào bộ nhớ không phải vấn đề hiệu năng. Ở quy mô hàng triệu slot cho mỗi query, cách này phải được thiết kế lại, chẳng hạn chỉ nạp cửa sổ thời gian liên quan.

## 1.4 Trade-off & so sánh

Câu hỏi thực tế không phải là "layered hay Clean", mà là đầu tư bao nhiêu vào việc tách policy khỏi detail.

| Mức đầu tư | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Không tách (transaction script, CRUD trực tiếp) | Logic viết thẳng trong controller hoặc handler, gọi DB trực tiếp | Ứng dụng ít rule, chủ yếu đọc/ghi form; prototype sống dưới 6 tháng | Rule nghiệp vụ tăng, nhiều kênh vào (web, app, batch) cùng dùng một rule | Thấp lúc đầu, tăng nhanh theo số rule |
| Layered truyền thống | Tầng nghiệp vụ gọi và phụ thuộc tầng dữ liệu; domain thường là ORM entity | Team quen, CRUD vừa phải, DB chắc chắn không đổi, framework ổn định | Rule phức tạp cần test nhanh; nâng cấp framework; đổi hoặc thêm kho lưu trữ | Trung bình, nhưng chi phí thay đổi tăng theo tuổi codebase |
| Policy ở trung tâm (Clean/Hexagonal/Onion, chương 3) | Detail phụ thuộc vào interface do policy sở hữu (chương 2) | Rule nhiều và thay đổi thường xuyên; vòng đời nhiều năm; nhiều adapter | Domain mỏng (gần như CRUD): trả phí mapping mà không thu được gì | Cao lúc đầu (interface, mapping), thấp và ổn định về sau |

Khuyến nghị: với một hệ thống nghiệp vụ dự kiến sống trên hai năm và có rule thay đổi theo yêu cầu kinh doanh, nên đặt policy ở trung tâm *ngay cho những rule đó*. Không cần áp ngay cho mọi màn hình CRUD. Điều có thể làm thay đổi khuyến nghị này là domain thực sự mỏng (hệ thống quản trị danh mục, công cụ nội bộ). Khi đó layered, hoặc thậm chí transaction script, rẻ hơn trên toàn vòng đời. Chương 13 lượng hóa quyết định này bằng quality attribute và partial boundary.

## 1.5 Best practices

**Phân loại mỗi đoạn logic theo level trước khi quyết định đặt nó ở đâu.** Cơ chế: policy level cao ít đổi vì kỹ thuật nên an toàn khi để nhiều thứ phụ thuộc vào nó; đặt nhầm logic level thấp (định dạng, mapping) vào trung tâm sẽ kéo theo các lý do thay đổi kỹ thuật. Không áp dụng khi hệ thống thực sự không có policy đáng kể, vì khi đó mọi thứ đều là detail.

**Viết rule nghiệp vụ quan trọng nhất sao cho test được không cần Spring context và không cần database.** Cơ chế: test chạy trong mili giây cho phép kiểm thử nhiều kịch bản biên, còn test cần container thì team sẽ viết ít đi. Không áp dụng cho rule mà bản chất là ràng buộc dữ liệu cần DB đảm bảo, ví dụ unique constraint chống race condition. Rule loại đó phải được test ở tầng tích hợp, kể cả khi đã có bản kiểm tra trong bộ nhớ.

**Đo phạm vi sửa của các thay đổi gần đây.** Cơ chế: định nghĩa ở mục 1.1 nói kiến trúc tối ưu chi phí thay đổi, vậy hãy đo nó. Số file và số package bị chạm trong mỗi pull request của các yêu cầu nghiệp vụ là proxy rẻ và lấy được ngay từ `git log`. Không dùng con số này để so sánh giữa hai team hay hai codebase khác nhau, vì kích thước PR phụ thuộc thói quen làm việc nhiều hơn kiến trúc.

**Trì hoãn quyết định detail khi việc trì hoãn rẻ, chốt sớm khi trì hoãn đắt.** Cơ chế: option chỉ có giá trị khi giữ nó rẻ hơn thông tin nó mua được. Không áp dụng khi lựa chọn detail ảnh hưởng trực tiếp đến policy. Ví dụ, chọn event sourcing thay đổi cách mô hình hóa domain, nên đó không phải detail và phải quyết định sớm (chương 12).

## 1.6 Lỗi thường gặp trong production

**Nâng cấp framework làm đỏ test nghiệp vụ.** Triệu chứng: nâng Spring Boot một major version, hàng trăm test của quy tắc nghiệp vụ không compile được. Boot 4 chẳng hạn đã dời package của các test slice như `@WebMvcTest` và `@DataJpaTest`, và bỏ `@MockBean` để thay bằng `@MockitoBean` ([Spring Boot 4.0 Migration Guide](#nguồn-tham-khảo)). Nguyên nhân gốc: test của rule đi qua Spring context nên phụ thuộc framework. Phát hiện: đếm tỷ lệ test của package domain có dùng annotation Spring. Khắc phục: tách rule ra khỏi object được Spring quản lý; test rule bằng JUnit thuần, chỉ giữ test slice cho adapter.

**Mỗi yêu cầu nghiệp vụ nhỏ chạm năm tầng.** Triệu chứng: PR cho một thay đổi rule đụng controller, service, repository, entity và migration. Nguyên nhân gốc: rule được diễn đạt bằng query hoặc cấu trúc bảng thay vì bằng code domain (mục 1.3). Phát hiện: thống kê số package bị chạm mỗi PR có nhãn "business rule"; dấu hiệu là con số tăng dần theo quý. Khắc phục: kéo rule về một object domain thuần và để repository chỉ làm việc nạp và lưu.

**Không ai trả lời được hệ thống "làm gì" khi nhìn codebase.** Triệu chứng: onboarding kỹ sư mới mất hàng tuần chỉ để tìm nơi xử lý "hủy lịch". Nguyên nhân gốc: cấu trúc theo tầng kỹ thuật, nên logic một nghiệp vụ rải trên nhiều thư mục. Phát hiện: hỏi "luồng hủy lịch nằm ở đâu" rồi đếm số package trong câu trả lời. Khắc phục: đóng gói theo nghiệp vụ, xem Screaming Architecture ở mục 1.2.5 và chương 8.

## 1.7 Câu hỏi Senior/Architect

1. Kiến trúc tối ưu cho đại lượng nào? Làm sao đo đại lượng đó trên một codebase có sẵn? *Ý chính: chi phí thay đổi; ba thành phần phạm vi sửa, phạm vi kiểm chứng, phối hợp; proxy đo từ git.*
2. Phân biệt policy và detail cho ba ví dụ: quy tắc hoàn tiền, định dạng JSON, lựa chọn PostgreSQL. Cái nào có level cao nhất, vì sao? *Ý chính: level là khoảng cách tới I/O.*
3. "Giữ option mở" có nghĩa là không chọn database không? *Ý chính: vẫn chọn, nhưng lựa chọn không lan vào policy; option có giá trị khi giữ nó rẻ.*
4. Vì sao domain object kiêm JPA entity là vấn đề kiến trúc chứ không chỉ là chuyện style? *Ý chính: policy mang phụ thuộc của detail, nên mũi tên chảy về DB và thay đổi lan rộng.*
5. Đồ thị năng suất trong chương 1 của *Clean Architecture* có phải bằng chứng thực nghiệm không? Nếu không thì lập luận dựa vào đâu? *Ý chính: giai thoại; lập luận đứng được nhờ cơ chế coupling.*
6. Khi nào layered truyền thống là lựa chọn đúng? *Ý chính: domain mỏng, vòng đời ngắn; nói rõ điều kiện làm nó thua.*
7. Lấy một quyết định trong dự án hiện tại mà bạn cho là "kiến trúc". Nó khó đổi vì bản chất, hay vì cách code đã được viết? *Ý chính: phân biệt quyết định khó đổi tự nhiên với quyết định bị làm cho khó đổi.*

## Nguồn tham khảo

- Robert C. Martin, *Clean Architecture: A Craftsman's Guide to Software Structure and Design*, Pearson, 2017 (chương 1, 15, 19) — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- Robert C. Martin, "Screaming Architecture", 2011-09-30 — https://blog.cleancoder.com/uncle-bob/2011/09/30/Screaming-Architecture.html (truy cập 2026-10-07)
- Martin Fowler, "Who Needs an Architect?", IEEE Software, 2003 — https://martinfowler.com/ieeeSoftware/whoNeedsArchitect.pdf (truy cập 2026-10-07)
- Martin Fowler, Software Architecture Guide — https://martinfowler.com/architecture/ (truy cập 2026-10-07)
- Spring Boot 4.0 Migration Guide — https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide (truy cập 2026-10-07)
