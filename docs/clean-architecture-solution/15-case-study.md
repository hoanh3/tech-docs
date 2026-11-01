---
title: "Case study: phòng khám từ layered đến modular monolith rồi tách một service"
chapter: 15
status: final
updated: 2026-10-11
---

# 15. Case study: phòng khám từ layered đến modular monolith rồi tách một service

> **Tóm tắt** — Chương này đi lại toàn bộ bộ tài liệu trên một hệ thống duy nhất qua bốn giai đoạn trong ba năm. Hệ thống bắt đầu là một ứng dụng CRUD layered, rồi được tách use case và port, sau đó chia thành modular monolith theo bounded context, và cuối cùng tách module thanh toán thành service riêng. Mỗi giai đoạn bắt đầu bằng một lực cụ thể, kết thúc bằng một ADR, và có những chỗ *cố ý không làm sạch*. Chương không giới thiệu khái niệm mới; mọi cơ chế đều link về chương gốc. Đọc xong, bạn thấy được kiến trúc *xuất hiện* dưới áp lực thay đổi có thật, thay vì được áp từ đầu.
>
> **Tiền đề** — Chương 1–14. Có thể đọc chương này trước như một bản đồ, rồi quay lại từng chương khi gặp link.
>
> **Câu hỏi chương này trả lời**
> - Lực nào đẩy hệ thống từ giai đoạn này sang giai đoạn kế tiếp?
> - Ở mỗi giai đoạn, quyết định nào được ra, và quyết định nào được cố ý trì hoãn?
> - Những chỗ nào không được làm sạch, và vì sao điều đó đúng?

**Luận điểm của chương**: kiến trúc *xuất hiện* dưới áp lực thay đổi có thật, không được áp từ đầu; mỗi bước tiến hóa phải trả lời được "lực nào?" và "bằng chứng nào?".

## 15.1 Khái niệm & bài toán gốc

Chuỗi phòng khám bắt đầu với 3 chi nhánh và 2 kỹ sư. Ba năm sau, họ có 40 chi nhánh, 3.000 lịch hẹn mỗi ngày, ba đội (Đặt lịch, Thanh toán, Nền tảng), và phải qua kiểm toán bảo mật cho dữ liệu thẻ. Yêu cầu nghiệp vụ thay đổi liên tục: rule VIP, đặt cọc, bảo hiểm, nhiều cổng thanh toán.

Bài toán của case study không phải "thiết kế kiến trúc đúng cho hệ thống phòng khám". Không có kiến trúc nào đúng cho mọi thời điểm của hệ thống này. Bài toán là: *ở mỗi thời điểm, đầu tư bao nhiêu vào kiến trúc là đủ, và làm sao để quyết định của hôm nay không chặn quyết định của ngày mai?* Đó là câu hỏi của [chương 13](./13-how-much-architecture.md), được trả lời bằng một chuỗi quyết định cụ thể.

## 15.2 Cơ chế hoạt động

### 15.2.1 Giai đoạn 1 (tháng 0–8): layered CRUD, có chủ đích

**Lực**: chưa biết sản phẩm có ai dùng; 2 kỹ sư; cần ra mắt trong 10 tuần. **Quyết định**: Spring Boot layered, JPA entity kiêm domain, không port. Đây là lựa chọn đúng theo [chương 1, mục 1.4](./01-what-architecture-optimizes.md#14-trade-off--so-sánh): domain lúc đó mỏng (đặt, hủy, xem lịch), còn vòng đời có thể chỉ kéo dài vài tháng nếu sản phẩm thất bại.

**Hai việc rẻ được làm ngay từ đầu**, vì chi phí gần bằng 0 và giữ được option cho sau này: đóng gói theo nghiệp vụ (`booking`, `catalog`) thay vì theo tầng ([Screaming Architecture](./01-what-architecture-optimizes.md#125-screaming-architecture)), và một rule ArchUnit cấm chu trình giữa package ([chương 2, ADP](./02-dependency-rule.md#224-từ-class-lên-component-sáu-nguyên-lý)). ADR-001 ghi rõ: "Chúng tôi chấp nhận layered vì domain mỏng và thời gian gấp; xem lại khi số rule nghiệp vụ dùng chung vượt 3".

### 15.2.2 Giai đoạn 2 (tháng 9–16): use case, port, domain cho `scheduling`

**Lực**: sản phẩm thành công; rule VIP xuất hiện; batch nhập lịch từ đối tác bảo hiểm thành kênh vào thứ ba; một sự cố đặt trùng giờ. Lúc này có bốn rule dùng chung giữa ba kênh vào (chồng giờ, VIP, giữ chỗ có hạn, giới hạn ngày lễ), vượt ngưỡng 3 mà ADR-001 đã đặt ra. **Quyết định (ADR-003)**: module `scheduling` chuyển sang Clean đầy đủ. Use case thành class riêng ([chương 4](./04-use-cases.md)). `DoctorSchedule` thành aggregate bảo vệ invariant, kèm optimistic locking ([chương 5](./05-entities-domain-model.md)). Persistence tách hai mô hình theo chiến lược (b) ([chương 6](./06-adapters-frameworks.md#622-ba-chiến-lược-cho-jpa-entity-và-domain-entity)). Transaction đặt ở decorator ngoài lõi ([chương 7](./07-crossing-boundaries.md)).

**Cách làm**: migrate tại chỗ bằng characterization test, branch by abstraction và parallel run ([chương 14](./14-legacy-migration.md)). Parallel run phát hiện rule "ngày lễ chỉ nhận đến 11 giờ" mà không ai ghi lại. **Cố ý không làm**: module `catalog` giữ nguyên layered với JPA gộp. ADR-004 ghi lý do: CRUD, không có invariant, không có kênh vào thứ hai.

### 15.2.3 Giai đoạn 3 (tháng 17–26): modular monolith theo bounded context

**Lực**: đội tăng lên 9 người, chia hai đội sản phẩm cộng đội Nền tảng; tính năng đặt cọc và bảo hiểm làm class `Patient` phình lên 80 field; mỗi migration cần cả ba đội review ([chương 10, mục 10.1](./10-bounded-context.md#101-khái-niệm--bài-toán-gốc)). **Quyết định (ADR-006)**: chia theo bounded context thành `scheduling`, `payment`, `notification`, cộng `catalog` và `reporting` ngoại vi. Mỗi context là một module Spring Modulith có `allowedDependencies` ([chương 8](./08-code-organization-enforcement.md#824-spring-modulith-module-nghiệp-vụ-như-đơn-vị-hạng-nhất)). Mỗi module có schema PostgreSQL riêng và DB user riêng ([chương 12, mục 12.2.2](./12-data-ownership.md#1222-ba-mức-tách-dữ-liệu)).

```mermaid
flowchart LR
  subgraph APP["Một đơn vị triển khai (modular monolith)"]
    SCH["scheduling<br/>Clean đầy đủ"]
    PAY["payment<br/>Clean đầy đủ"]
    NOT["notification<br/>one-dimensional boundary"]
    CAT["catalog<br/>vertical slice (ADR-010)"]
    REP["reporting<br/>đọc kho báo cáo"]
    PAY -->|"API public của scheduling"| SCH
    SCH -. "event qua registry Modulith" .-> NOT
    PAY -. "event" .-> NOT
  end
  PAY -->|ACL| INS["Hệ thống bảo hiểm"]
  SCH -->|ACL| EMR["EMR legacy"]
```

Tích hợp giữa các module được chuyển sang event qua event publication registry của Spring Modulith ([chương 11, mục 11.2.5](./11-integration.md#1125-dual-write-outbox-và-idempotent-consumer)). `scheduling` không còn biết `notification` tồn tại. `notification` đã được dựng Clean đầy đủ theo ADR-002 ở giai đoạn 2; nay được hạ xuống one-dimensional boundary bằng ADR-007 ([chương 13, mục 13.3](./13-how-much-architecture.md#133-ví-dụ-thực-tế)), vì nó chỉ có một trục thay đổi thật là nhà cung cấp SMS. Cũng ở giai đoạn này, ADR-009 freeze các phụ thuộc cũ từ `catalog` vào domain của `scheduling` thay vì sửa ngay, để không chặn việc chia module. Khi tách module, `catalog` cũng chuyển từ layered sang vertical slice (ADR-010): các tính năng danh mục độc lập với nhau, không có rule dùng chung, nên mỗi slice gọi thẳng Spring Data là đủ.

**Cố ý không làm**: không tách service nào. Lực "đội chặn nhau" đã được Modulith giải quyết, vì mỗi đội sở hữu module riêng và ranh giới được kiểm tra trong CI. Không có lực nào ở [chương 9, mục 9.2.4](./09-components-to-services.md#924-lực-tách-thật-và-lực-tách-giả) đòi hỏi mức service.

### 15.2.4 Giai đoạn 4 (tháng 27–36): tách `payment` thành service

**Lực**: hai lực thật xuất hiện cùng lúc. Kiểm toán bảo mật dữ liệu thẻ yêu cầu cô lập phạm vi hệ thống xử lý thẻ. Đội Thanh toán cần release theo lịch của các nhà cung cấp, khác nhịp với đội Đặt lịch. **Quyết định (ADR-011)**: tách `payment` bằng strangler fig ([chương 14](./14-legacy-migration.md#1425-strangler-fig-thay-cả-hệ-thống)). Lõi của `scheduling` không đổi, vì nó đã dùng `payment` qua port do chính nó sở hữu ([chương 9, mục 9.3](./09-components-to-services.md#93-ví-dụ-thực-tế)). Event giữa hai bên chuyển từ registry trong process sang outbox cộng broker cộng idempotent consumer ([chương 11](./11-integration.md#113-ví-dụ-thực-tế)). `payment` giữ read model sao chép của lịch hẹn để in biên lai ([chương 12, mục 12.3](./12-data-ownership.md#123-ví-dụ-thực-tế)). Schema `payment` được chuyển sang instance DB riêng, và việc này không cần tách dữ liệu vì schema đã tách sẵn từ giai đoạn 3.

**Cố ý không làm**: `scheduling`, `notification`, `catalog` và `reporting` vẫn ở trong monolith. Hệ thống có *một* service tách riêng, không phải sáu.

## 15.3 Ví dụ thực tế

Ba đoạn trích cho thấy cấu hình kiến trúc ở cuối giai đoạn 4. Đây không phải code mới; mỗi đoạn tương ứng với một chương gốc.

```java
// scheduling/package-info.java — ranh giới module (chương 8)
@org.springframework.modulith.ApplicationModule(allowedDependencies = { "shared" })
package com.clinic.scheduling;
```

```java
// Cấu hình kiến trúc tổng thể: một test, mỗi rule gắn với một ADR (chương 8, 13)
@AnalyzeClasses(packages = "com.clinic")
class ClinicArchitectureTest {

    @Test void modules() { ApplicationModules.of(ClinicApplication.class).verify(); }       // ADR-006

    @ArchTest static final ArchRule scheduling_core_pure = noClasses()
        .that().resideInAnyPackage("com.clinic.scheduling.domain..", "com.clinic.scheduling.application..")
        .should().dependOnClassesThat().resideInAnyPackage("org.springframework..", "jakarta.persistence..")
        .because("ADR-003: lõi scheduling không phụ thuộc framework");

    @ArchTest static final ArchRule sms_sdk_in_adapter = noClasses()
        .that().resideInAPackage("com.clinic.notification..")
        .and().resideOutsideOfPackage("com.clinic.notification.adapter.out.sms..")
        .should().dependOnClassesThat().resideInAPackage("com.smsprovider.sdk..")
        .because("ADR-007: SDK SMS chỉ nằm trong adapter");

    @ArchTest static final ArchRule legacy_frozen = FreezingArchRule.freeze(        // ADR-009: nợ cũ
        noClasses().that().resideInAPackage("com.clinic.catalog..")
            .should().dependOnClassesThat().resideInAPackage("com.clinic.scheduling..domain.."));
}
```

```markdown
# ADR-011: Tách payment thành service riêng

## Status
Accepted (tháng 27). Liên quan ADR-006 (modular monolith), ADR-008 (outbox).

## Context
- Kiểm toán bảo mật dữ liệu thẻ: phạm vi kiểm toán hiện bao gồm toàn bộ ứng dụng vì payment chạy chung process.
- Đội Thanh toán release theo lịch nhà cung cấp (2 lần/tuần), đội Đặt lịch release hằng ngày; đang phải đóng băng lẫn nhau.
- Module payment đã có schema riêng, API public và giao tiếp với scheduling qua port + event (ADR-006).

## Decision
Chúng tôi sẽ tách payment thành service riêng bằng strangler fig: định tuyến endpoint /payments/** sang service mới; event qua outbox + broker; scheduling chỉ thay adapter PaymentRequests.

## Consequences
- Phạm vi kiểm toán thu về service payment và DB của nó.
- Thêm chi phí vận hành: một service, một DB instance, broker, tracing xuyên service.
- Luồng "thanh toán → xác nhận lịch" thành eventual consistency (độ trễ mục tiêu < 5 giây); UI hiển thị trạng thái "đang xác nhận".
- Fitness function: contract test (Pact) cho PaymentCompletedV1; alert khi độ trễ outbox > 30 giây.
```

## 15.4 Trade-off & so sánh

Bảng tổng kết: mỗi giai đoạn trả gì để được gì, và nếu đi tắt thì sẽ mất gì.

| Giai đoạn | Đầu tư kiến trúc | Lực biện hộ | Nếu làm sớm hơn | Nếu làm muộn hơn |
|---|---|---|---|---|
| 1. Layered có chủ đích | Đóng gói theo nghiệp vụ + cấm chu trình | Chưa biết sản phẩm có ai dùng; 2 kỹ sư | — (đây là điểm xuất phát) | Chu trình package hình thành mà không ai thấy; đến giai đoạn 3 phải gỡ từng chu trình trước khi vẽ được ranh giới module (chương 2, ADP) |
| 2. Clean cho `scheduling` | Use case, domain, port, tách persistence | 4 rule dùng chung giữa 3 kênh, vượt ngưỡng ADR-001; sự cố đặt trùng | Trả phí mapping cho domain còn mỏng; đoán sai trục thay đổi | Rule nhân bản thêm; sự cố đặt trùng lặp lại |
| 3. Modular monolith | Module theo context, schema riêng, event trong process | 2 đội; mô hình `Patient` xung đột | Ranh giới context vẽ khi chưa hiểu domain dễ sai | Coupling qua bảng chung tăng; tách sau đắt hơn |
| 4. Tách `payment` | Service, outbox, broker, read model | Kiểm toán bảo mật; nhịp release khác nhau | Gánh chi phí phân tán khi chưa có lực | Phạm vi kiểm toán rộng; đóng băng release lẫn nhau |

Khuyến nghị rút ra từ case study: ở mỗi giai đoạn, làm *những việc rẻ giữ option* (đóng gói theo nghiệp vụ, cấm chu trình, port do lõi sở hữu, schema riêng), và trì hoãn *những việc đắt cần bằng chứng* (Clean đầy đủ, tách service, CQRS mức 3). Điều sẽ làm thay đổi trình tự này: nếu ngay từ đầu đã biết chắc phải qua kiểm toán bảo mật, thì `payment` nên là service riêng từ giai đoạn 1, chấp nhận chi phí vận hành phân tán ngay từ ngày đầu với 2 kỹ sư, vì chi phí đó rẻ hơn việc kéo cả ứng dụng vào phạm vi kiểm toán. Đó là một ràng buộc đã biết, tức bằng chứng, không phải dự đoán ([chương 13, mục 13.5](./13-how-much-architecture.md#135-best-practices)).

## 15.5 Best practices

**Mỗi ADR đặt sẵn tín hiệu để xem lại.** Cơ chế: ADR-001 ghi "xem lại khi số rule dùng chung vượt 3", nên quyết định giai đoạn 2 được kích hoạt bởi tín hiệu đã định trước, không phải bởi cảm giác. Không áp dụng cho quyết định một chiều (chọn DB, tách dữ liệu), vì khi tín hiệu xuất hiện thì chi phí đảo ngược đã phải trả; những quyết định này cần bằng chứng *trước* khi làm.

**Làm việc rẻ giữ option ngay từ đầu, kể cả khi chọn layered.** Cơ chế: đóng gói theo nghiệp vụ và cấm chu trình gần như không tốn gì, nhưng khiến mọi bước sau rẻ hơn nhiều. Không áp dụng cho code chắc chắn vứt bỏ, như prototype có ngày xóa.

**Tách service từ một module đã sạch, không tách từ mớ rối.** Cơ chế: port do lõi sở hữu và schema riêng biến việc tách service thành thay adapter cộng chuyển DB ([chương 9](./09-components-to-services.md)). Không áp dụng khi lực tách là khẩn cấp, như nền tảng hết hỗ trợ bảo mật. Khi đó strangler fig bắt đầu ngay, và việc làm sạch đi song song.

## 15.6 Lỗi thường gặp trong production

Mỗi giai đoạn của case study có một sự cố tiêu biểu, đã được phân tích ở chương gốc:

- **Giai đoạn 2: đặt trùng giờ dù entity đã kiểm tra.** Hai transaction đồng thời cùng thấy slot trống; optimistic locking chặn được ([chương 5, mục 5.6](./05-entities-domain-model.md#56-lỗi-thường-gặp-trong-production)).
- **Giai đoạn 2: transaction nửa vời.** Checked exception không rollback trong lúc chuyển sang decorator ([chương 7, mục 7.6](./07-crossing-boundaries.md#76-lỗi-thường-gặp-trong-production)).
- **Giai đoạn 3: báo cáo sai âm thầm.** `reporting` query thẳng bảng của `scheduling` trước khi có phân quyền schema ([chương 12, mục 12.6](./12-data-ownership.md#126-lỗi-thường-gặp-trong-production)).
- **Giai đoạn 4: trừ tiền mà lịch không xác nhận.** Dual write trong tuần đầu trước khi bật outbox ([chương 11, mục 11.6](./11-integration.md#116-lỗi-thường-gặp-trong-production)).

Mẫu số chung của cả bốn: sự cố xảy ra *ở ranh giới vừa được thay đổi*, trong giai đoạn chuyển tiếp. Bài học vận hành: mỗi lần dịch chuyển kiến trúc cần một job đối soát tạm thời giữa trạng thái cũ và mới, chạy cho đến khi chỉ số sai lệch về 0.

## 15.7 Câu hỏi Senior/Architect

1. Vì sao layered ở giai đoạn 1 là quyết định đúng, không phải nợ kỹ thuật? Hai việc rẻ nào được làm kèm, vì sao? *Ý chính: domain mỏng, vòng đời chưa rõ; đóng gói theo nghiệp vụ và cấm chu trình.*
2. Tín hiệu nào kích hoạt giai đoạn 2? Vì sao `catalog` không được chuyển theo? *Ý chính: rule dùng chung giữa nhiều kênh; CRUD không có invariant.*
3. Ở giai đoạn 3, vì sao không tách service dù đã có hai đội? *Ý chính: Modulith giải quyết lực "chặn nhau"; không có lực mức service.*
4. Việc gì ở giai đoạn 3 khiến giai đoạn 4 rẻ? *Ý chính: port do scheduling sở hữu, schema riêng, event.*
5. Nếu biết trước có kiểm toán bảo mật, trình tự thay đổi thế nào? *Ý chính: ràng buộc đã biết là bằng chứng; tách payment sớm.*
6. Mẫu số chung của các sự cố là gì, và biện pháp vận hành nào đi kèm mỗi lần dịch chuyển? *Ý chính: ranh giới vừa đổi; job đối soát tạm thời.*
7. Vẽ lại kiến trúc cuối giai đoạn 4 và chỉ ra ba chỗ *cố ý không sạch*. Bảo vệ từng chỗ. *Ý chính: `catalog` vertical slice với JPA gộp (ADR-004, ADR-010); `notification` một chiều; bốn module còn trong monolith.*

## Nguồn tham khảo

Chương này không dẫn nguồn mới; mọi khẳng định có nguồn đã được dẫn ở chương gốc tương ứng. Danh sách đầy đủ: [Phụ lục B](./appendix-b-references.md).
