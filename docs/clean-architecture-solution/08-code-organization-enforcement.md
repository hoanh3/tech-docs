---
title: "Tổ chức code, enforce và test: biến quy tắc thành thứ máy kiểm tra"
chapter: 8
status: final
updated: 2026-10-11
---

# 8. Tổ chức code, enforce và test: biến quy tắc thành thứ máy kiểm tra

> **Tóm tắt** — Mọi quy tắc ở chương 2 đến 7 đều sẽ bị vi phạm. Không phải vì team cẩu thả, mà vì mỗi lần vi phạm đều rẻ hơn lần tuân thủ đúng vào thời điểm viết code. Chương này biến quy tắc thành thứ compiler và test tự động kiểm tra. Nội dung gồm: chọn một trong bốn cách đóng gói của Simon Brown (theo layer, theo feature, ports & adapters, theo component; xem [phụ lục A](./appendix-a-glossary.md#package-by-layer--package-by-feature--package-by-component)), dùng visibility của Java, viết rule ArchUnit, khai báo module với Spring Modulith, và xây chiến lược test theo tầng. Đọc xong, bạn có thể dựng một module mà vi phạm Dependency Rule sẽ làm build đỏ, và test lõi chạy không cần Spring.
>
> **Tiền đề** — [Chương 2](./02-dependency-rule.md) (Dependency Rule, ADP), [Chương 6](./06-adapters-frameworks.md), [Chương 7](./07-crossing-boundaries.md).
>
> **Câu hỏi chương này trả lời**
> - Bốn cách đóng gói khác nhau ở đâu, và vì sao không cái nào tự đứng được nếu thiếu enforce?
> - Java cung cấp những công cụ visibility nào, và giới hạn của chúng là gì?
> - ArchUnit và Spring Modulith kiểm tra những gì, và chúng bổ sung cho nhau thế nào?
> - Test từng tầng ra sao để vừa nhanh vừa bắt được lỗi thật?

**Luận điểm của chương**: kiến trúc không được máy enforce sẽ mục trong vài sprint; package-by-component cộng `package-private` cộng kiểm tra tự động đáng tin hơn mọi tài liệu kiến trúc.

## 8.1 Khái niệm & bài toán gốc

Một team viết tài liệu kiến trúc đẹp: domain không import Spring, adapter không gọi nhau, module `payment` không đọc bảng của `scheduling`. Sáu tháng sau, một script đếm import tìm thấy vài chục vi phạm. Không có cái nào là cố ý. Mỗi cái là một lúc gấp: "chỉ import tạm entity này để lấy tên bác sĩ", "chỉ gọi thẳng repository của module kia một lần thôi". Từng vi phạm đều nhỏ, nhưng tổng cộng lại, chúng xóa sổ toàn bộ lợi ích của chương 2.

Cơ chế ở đây đơn giản: chi phí tuân thủ trả *ngay*, còn chi phí vi phạm trả *sau* và do người khác trả. Mọi hệ thống mà quy tắc chỉ được bảo vệ bằng kỷ luật đều trôi theo cùng một hướng. Lời giải duy nhất có hiệu quả bền vững là đổi chiều chi phí: vi phạm phải làm build thất bại *ngay lúc viết*. Simon Brown, trong chương "The Missing Chapter" của sách *Clean Architecture*, nêu đúng luận điểm này: tên của các kiểu kiến trúc không có ý nghĩa gì nếu không được enforce, và nếu mọi kiểu dữ liệu đều `public` thì mọi cách đóng gói đều sụp về cùng một thứ ([*Clean Architecture*, chương 34](#nguồn-tham-khảo)).

## 8.2 Cơ chế hoạt động

### 8.2.1 Bốn cách đóng gói

Brown so sánh bốn cách. *Package by layer*: `controller`, `service`, `repository`. *Package by feature*: `booking`, `payment`, mỗi package chứa mọi tầng của tính năng đó. *Ports & adapters*: `domain`, `application`, `adapter.in`, `adapter.out`. *Package by component*: mỗi component là một package với một interface public, còn phần hiện thực (gồm cả truy cập dữ liệu) là package-private. Khác biệt then chốt của cách thứ tư là controller bên ngoài *không thể* gọi thẳng repository, vì repository không nhìn thấy được. Ranh giới được compiler kiểm tra.

Trong thực tế, cách hiệu quả nhất cho backend Java là kết hợp hai trục. Cấp ngoài chia theo nghiệp vụ (Screaming Architecture, chương 1), cũng là cách Spring Modulith hiểu module. Cấp trong chia theo vai trò port/adapter, và được enforce bằng rule. Kết hợp này xử lý được cả hai loại vi phạm: giữa các module nghiệp vụ, và giữa lõi với adapter trong một module. Cần nói rõ đây là package-by-component ở *cấp module*: API public nằm ở package gốc của module, phần còn lại được Modulith coi là nội bộ. Bên trong module, vì sub-package buộc nhiều class phải `public` (mục 8.2.2), ranh giới được giữ bằng test chứ không bằng compiler. Không áp dụng cách chia trong cho module chủ yếu là CRUD, vì khi đó tầng port/adapter chỉ thêm gián tiếp (mục 8.5).

### 8.2.2 Visibility của Java và giới hạn của nó

`package-private` là công cụ enforce rẻ nhất: không cần thư viện, compiler tự kiểm tra. Giới hạn của nó nằm ở chỗ package trong Java *phẳng*. `com.clinic.scheduling.domain` và `com.clinic.scheduling` là hai package không liên quan về visibility, nên một class package-private trong sub-package không thể được package cha nhìn thấy. Hệ quả: muốn chia module thành nhiều sub-package, ta buộc phải để nhiều class `public`, và lúc đó package-private không còn bảo vệ ranh giới giữa các module nữa.

Có ba cách vượt qua giới hạn này. *Multi-module build* (Gradle hoặc Maven): mỗi module là một artifact, và module A không khai báo phụ thuộc B thì không thể import B. Đây là ranh giới cứng nhất, nhưng chi phí là cấu hình build, thời gian build và quản lý phụ thuộc. *JPMS* (`module-info.java`): `exports` chỉ những package được phép dùng. Cách này mạnh nhưng ít được dùng trong ứng dụng Spring vì ma sát với reflection và classpath. *Kiểm tra bằng test* (ArchUnit, Spring Modulith): không chặn ở compile, nhưng chặn ở build. Chi phí thấp nhất, và là lựa chọn mặc định của chương này.

### 8.2.3 ArchUnit: rule kiến trúc như unit test

ArchUnit phân tích bytecode và cho phép viết rule kiến trúc như một test JUnit. Bản phát hành hiện tại là 1.5.1 ([Maven Central](#nguồn-tham-khảo)). Thư viện có sẵn các mẫu rule cho kiến trúc phân tầng. `onionArchitecture()` khai báo `domainModels`, `domainServices`, `applicationServices` và các `adapter`, rồi kiểm tra hướng phụ thuộc giữa chúng. `layeredArchitecture()` khai báo các layer và quy tắc ai được truy cập ai ([ArchUnit User Guide](#nguồn-tham-khảo)). Ngoài các mẫu này, có thể viết rule tùy ý dạng `noClasses().that()...should()...`. Với codebase cũ đang có nhiều vi phạm, `FreezingArchRule.freeze(rule)` ghi lại các vi phạm hiện có và chỉ báo lỗi cho vi phạm *mới*. Đây là cách bật enforce mà không phải sửa hết mọi thứ trong một lần, chương 14 sẽ dùng lại nó.

ArchUnit còn tính được các metric Ca, Ce, I, A, D của chương 2 qua `ArchitectureMetrics.componentDependencyMetrics(...)` ([ArchUnit User Guide](#nguồn-tham-khảo)). Bộ rule ArchUnit của một module trên thực tế là một [fitness function](./appendix-a-glossary.md#fitness-function) cho đặc tính "tuân thủ Dependency Rule". Chương 13 bàn khái niệm này ở tầng tiến hóa kiến trúc.

### 8.2.4 Spring Modulith: module nghiệp vụ như đơn vị hạng nhất

Spring Modulith (bản phát hành hiện tại 2.1.1) coi mỗi *sub-package trực tiếp* của package chứa class ứng dụng là một module. Kiểu dữ liệu public ở package gốc của module là API của nó; các sub-package bên trong là phần nội bộ và không được truy cập từ module khác ([tài liệu Spring Modulith](#nguồn-tham-khảo)). `ApplicationModules.of(App.class).verify()` kiểm tra không có chu trình giữa module, không có truy cập vào phần nội bộ, và các phụ thuộc khớp với khai báo. Khai báo được viết bằng `@ApplicationModule(allowedDependencies = ...)` trong `package-info.java`. Module có thể mở thêm một phần nội bộ có tên bằng `@NamedInterface`, và module khác tham chiếu tới nó bằng cú pháp `"payment :: spi"`.

Điểm cần hiểu đúng là mô hình module của Modulith là *theo nghiệp vụ*, không theo tầng. Nó trả lời "module `payment` có được dùng `scheduling` không", nhưng không trả lời "trong `scheduling`, domain có import adapter không". Vì vậy Modulith và ArchUnit bổ sung cho nhau: Modulith giữ ranh giới giữa module, còn rule ArchUnit giữ Dependency Rule bên trong module. Modulith còn có `@ApplicationModuleTest` để khởi động chỉ một module trong test, với các chế độ `STANDALONE`, `DIRECT_DEPENDENCIES` và `ALL_DEPENDENCIES`. Ngoài phần test, Modulith có một tính năng chạy ở production là event publication registry, lưu event giữa các module vào DB; chương 11 dùng nó. jMolecules là một lựa chọn khác: nó cung cấp annotation để đánh dấu vai trò kiến trúc (ví dụ layer qua `@DomainLayer`, `@ApplicationLayer`, `@InfrastructureLayer`) kèm rule ArchUnit tương ứng trong artifact `jmolecules-archunit` ([GitHub](#nguồn-tham-khảo)). Lợi thế là vai trò được khai báo ngay trong code thay vì suy từ tên package.

### 8.2.5 Chiến lược test theo tầng

Kiến trúc đúng làm cho test rẻ. Test là nơi lợi ích của các chương trước hiện ra rõ nhất.

- **Domain**: JUnit thuần, không mock, không Spring. Chạy trong mili giây, phủ mọi nhánh của rule (chương 5).
- **Use case**: JUnit thuần với *fake* in-memory cho port (chương 4). Fake tốt hơn mock vì nó có hành vi nhất quán, nên test kiểm tra kết quả chứ không kiểm tra thứ tự lời gọi.
- **Adapter persistence**: test tích hợp với DB thật (Testcontainers). Với Boot 4, `@DataJpaTest` đã chuyển sang package `org.springframework.boot.data.jpa.test.autoconfigure` ([Boot 4.0 Migration Guide](#nguồn-tham-khảo)).
- **Adapter web**: `@WebMvcTest` (nay ở `org.springframework.boot.webmvc.test.autoconfigure`) với use case được thay bằng `@MockitoBean`, vì `@MockBean` đã bị bỏ ở Boot 4.
- **Contract giữa fake và adapter thật**: một bộ test trừu tượng chạy trên cả `InMemoryDoctorScheduleRepository` lẫn `JpaDoctorScheduleRepository`. Bộ test này bảo đảm fake không nói dối, đúng điểm yếu mà phe Vertical Slice phê phán (chương 3).
- **End-to-end**: số ít, cho các luồng sống còn.

## 8.3 Ví dụ thực tế

Cấu trúc module của hệ thống phòng khám: ba module nghiệp vụ, và mỗi module tách lõi khỏi adapter.

```text
com.clinic
├── ClinicApplication.java
├── scheduling/                         ← module (Spring Modulith)
│   ├── package-info.java               ← @ApplicationModule(allowedDependencies = "shared")
│   ├── SchedulingApi.java              ← API public của module
│   ├── domain/                         ← nội bộ: DoctorSchedule, TimeSlot...
│   ├── application/                    ← nội bộ: use case + port
│   └── adapter/{in/web, out/persistence}
├── payment/
│   ├── package-info.java               ← @ApplicationModule(allowedDependencies = {"shared", "scheduling"})
│   └── ...
├── notification/
└── shared/                             ← kiểu dùng chung tối thiểu: Money, ClinicId
```

```java
// src/test/java/com/clinic/ArchitectureTest.java
package com.clinic;

import com.tngtech.archunit.junit.*;
import com.tngtech.archunit.lang.ArchRule;
import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;
import static com.tngtech.archunit.library.Architectures.onionArchitecture;

@AnalyzeClasses(packages = "com.clinic")
class ArchitectureTest {

    @Test   // ranh giới GIỮA module: Spring Modulith
    void modules_respect_boundaries() {
        ApplicationModules.of(ClinicApplication.class).verify();
    }

    @ArchTest  // Dependency Rule TRONG module: ArchUnit
    static final ArchRule onion = onionArchitecture()
            .domainModels("com.clinic.*.domain..")
            .domainServices("com.clinic.*.domain.service..")
            .withOptionalLayers(true)   // mặc định mọi layer phải có ít nhất một class; module chưa có domain service
            .applicationServices("com.clinic.*.application..")
            .adapter("web", "com.clinic.*.adapter.in.web..")
            .adapter("persistence", "com.clinic.*.adapter.out.persistence..");

    @ArchTest  // lõi không biết Spring và JPA
    static final ArchRule core_is_framework_free = noClasses()
            .that().resideInAnyPackage("..domain..", "..application..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("org.springframework..", "jakarta.persistence..");
}
```

Rule thứ ba tương ứng với lựa chọn "lõi thuần" của chương 6 và 7. Nếu một module chọn chiến lược gộp JPA, rule này phải loại trừ module đó *một cách tường minh* (bằng một `.and().resideOutsideOfPackage(...)`). Ngoại lệ phải hiện ra trong code, không được nằm trong trí nhớ của ai đó.

```java
// Test adapter web — Boot 4: package mới của test slice, @MockitoBean thay @MockBean
package com.clinic.scheduling.adapter.in.web;

import com.clinic.scheduling.application.BookAppointment;
import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.BDDMockito.given;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(BookingController.class)
class BookingControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean BookAppointment bookAppointment;   // use case là port: thay bằng mock ở test web

    @Test
    void slot_unavailable_maps_to_409() throws Exception {
        given(bookAppointment.book(any()))
            .willReturn(new BookAppointment.BookingResult.SlotUnavailable(List.of()));
        mvc.perform(post("/appointments").contentType("application/json")
                .content("""
                    {"doctorId":"6f1c...","patientId":"a2b3...","start":"2026-10-08T02:00:00Z","end":"2026-10-08T02:30:00Z"}
                    """))
           .andExpect(status().isConflict());
    }
}
```

Test web chỉ kiểm tra việc *dịch*: JSON sang command, kết quả sang mã HTTP. Rule nghiệp vụ đã được test ở tầng domain trong vài mili giây. Mỗi tầng test đúng trách nhiệm của tầng đó. Vì phần lớn test không khởi động Spring context, thời gian chạy tăng theo số test chứ không theo số context, và chỉ phần test tích hợp persistence là chậm.

## 8.4 Trade-off & so sánh

| Cơ chế enforce | Bắt lỗi khi nào | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Tài liệu + code review | Khi reviewer để ý | Team rất nhỏ, codebase còn non | Quá vài người hoặc vài tháng: trôi dần | Thấp, nhưng không bền |
| `package-private` | Compile | Ranh giới trong một package phẳng | Module nhiều sub-package: buộc phải mở `public` | Gần như bằng 0 |
| ArchUnit | Build (test) | Rule hướng phụ thuộc trong module; cấm framework trong lõi; freeze vi phạm cũ | Rule quá chi tiết làm team phải "chiều" tool | Thấp |
| Spring Modulith `verify()` | Build (test) | Ranh giới giữa module nghiệp vụ | Không kiểm tra Dependency Rule trong module | Thấp |
| Multi-module build / JPMS | Compile | Nhiều team; cần ranh giới cứng; chuẩn bị tách service | Một team: build chậm và cấu hình nặng | Trung bình–cao |

Khuyến nghị: dùng Modulith `verify()` cho ranh giới giữa module, ArchUnit cho Dependency Rule trong module, và `package-private` cho adapter. Chỉ chuyển sang multi-module build khi có team thứ hai sở hữu một module, hoặc khi chuẩn bị tách service (chương 9). Điều sẽ làm thay đổi khuyến nghị này là khi thời gian build đã là vấn đề. Lúc đó multi-module build còn có thêm lợi ích build tăng dần, và chi phí của nó tự hoàn vốn.

## 8.5 Best practices

**Bật kiểm tra kiến trúc từ commit đầu tiên của module.** Cơ chế: vi phạm đầu tiên rẻ nhất để chặn; bật enforce muộn thì phải trả nợ hoặc freeze. Không áp dụng cho prototype dự kiến vứt bỏ, nhưng hãy ghi rõ điều đó trong ADR (chương 13).

**Mỗi ngoại lệ của rule phải tường minh trong code của test.** Cơ chế: ngoại lệ chỉ được nhớ trong đầu sẽ được mở rộng dần cho đến khi rule mất ý nghĩa. Không áp dụng cho trường hợp tạm thời đang được freeze, vì `FreezingArchRule` đã lưu danh sách tường minh.

**Fake cho port phải qua cùng bộ contract test với adapter thật.** Cơ chế: fake lệch hành vi thì test use case xanh trong khi production đỏ. Không áp dụng cho port quá đơn giản (một method trả về giá trị cấu hình).

**Đừng ép mọi module theo cùng số tầng.** Cơ chế: rule ArchUnit nên mô tả bất biến (lõi không biết hạ tầng), không mô tả hình thức (phải có đủ bốn package). Module CRUD có thể chỉ có `adapter` và một use case mỏng. Không áp dụng khi tool sinh code của team đòi cấu trúc cố định. Khi đó, giữ cấu trúc đồng nhất có thể rẻ hơn.

## 8.6 Lỗi thường gặp trong production

**Rule ArchUnit "xanh mãi mãi" ở một số module.** Triệu chứng: rule không báo vi phạm, nhưng script đếm import vẫn tìm thấy lõi của một module import Spring. Nguyên nhân gốc: pattern `..domain..` chỉ khớp một phần module; module đặt tên khác (ví dụ `model`) bị bỏ qua mà rule vẫn xanh. ArchUnit mặc định báo lỗi khi tập kiểm tra *hoàn toàn* rỗng (`failOnEmptyShould`), nhưng không phát hiện được trường hợp khớp một phần. Phát hiện: mỗi module có một test "canary" cố ý vi phạm (một class trong `src/test` import Spring từ package lõi) và chắc chắn rule đỏ. Khắc phục: chuẩn hóa tên package bằng một rule riêng, hoặc liệt kê pattern tường minh cho từng module.

**Module `shared` phình thành module của mọi thứ.** Triệu chứng: `shared` có 200 class, mọi module phụ thuộc vào nó, và mỗi thay đổi build lại toàn hệ thống. Nguyên nhân gốc: mỗi khi hai module cần chung một kiểu, kiểu đó bị chuyển vào `shared` thay vì xác định module sở hữu nó. Đây là zone of pain ở chương 2. Phát hiện: số class và tần suất commit vào `shared`. Khắc phục: `shared` chỉ chứa value object thật sự xuyên suốt (`Money`); còn lại trả về module sở hữu và dùng `@NamedInterface`.

**Test chậm dần vì mỗi test tự tạo Spring context.** Triệu chứng: CI chậm dần từ vài phút lên hơn hai mươi phút. Nguyên nhân gốc: test domain và use case dùng `@SpringBootTest`, và mỗi cấu hình mock khác nhau làm vô hiệu cache context. Phát hiện: log khởi tạo context trong CI; đếm số context khác nhau. Khắc phục: domain và use case dùng JUnit thuần; chỉ adapter dùng test slice; giảm số biến thể `@MockitoBean`.

## 8.7 Câu hỏi Senior/Architect

1. Vì sao Simon Brown nói mọi cách đóng gói đều sụp về một nếu thiếu access modifier? *Ý chính: mọi thứ public thì ai cũng gọi được ai.*
2. Java package phẳng gây khó gì cho package-by-component có sub-package? Ba cách vượt qua? *Ý chính: multi-module, JPMS, kiểm tra bằng test.*
3. Spring Modulith và ArchUnit kiểm tra hai loại ranh giới khác nhau như thế nào? *Ý chính: giữa module nghiệp vụ và trong module theo tầng.*
4. Codebase cũ có 300 vi phạm. Bật enforce thế nào mà không chặn team? *Ý chính: `FreezingArchRule`, chặn vi phạm mới.*
5. Vì sao fake tốt hơn mock cho test use case, và rủi ro của fake là gì? *Ý chính: hành vi nhất quán; contract test với adapter thật.*
6. Làm sao biết rule kiến trúc của bạn thật sự kiểm tra được điều gì đó? *Ý chính: canary test; cấm tập rỗng.*
7. Khi nào đáng chuyển sang multi-module build (Gradle/Maven)? *Ý chính: nhiều team, chuẩn bị tách service, build tăng dần.*

## Nguồn tham khảo

- Simon Brown, "The Missing Chapter", trong Robert C. Martin, *Clean Architecture*, Pearson, 2017 (chương 34) — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- ArchUnit User Guide — https://www.archunit.org/userguide/html/000_Index.html (truy cập 2026-10-07)
- ArchUnit — Maven Central metadata — https://repo1.maven.org/maven2/com/tngtech/archunit/archunit/maven-metadata.xml (truy cập 2026-10-07)
- Spring Modulith Reference — Fundamentals — https://docs.spring.io/spring-modulith/reference/fundamentals.html (truy cập 2026-10-07)
- Spring Modulith Reference — Testing — https://docs.spring.io/spring-modulith/reference/testing.html (truy cập 2026-10-07)
- Spring Modulith project page — https://spring.io/projects/spring-modulith (truy cập 2026-10-07)
- jMolecules (GitHub) — https://github.com/xmolecules/jmolecules (truy cập 2026-10-07)
- Spring Boot 4.0 Migration Guide — https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide (truy cập 2026-10-07)
