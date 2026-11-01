---
title: "Bao nhiêu kiến trúc là đủ: quality attribute, partial boundary, ADR, fitness function"
chapter: 13
status: final
updated: 2026-10-11
---

# 13. Bao nhiêu kiến trúc là đủ: quality attribute, partial boundary, ADR, fitness function

> **Tóm tắt** — Mười hai chương trước dạy cách dựng boundary. Chương này dạy cách *không* dựng boundary khi không cần, và làm thế nào để quyết định đó vẫn kiểm chứng được về sau. Nội dung gồm bốn công cụ: [quality attribute](./appendix-a-glossary.md#quality-attribute) để xác định lực nào đang tác động, [partial boundary](./appendix-a-glossary.md#partial-boundary) để trả một phần chi phí khi chưa chắc, [ADR](./appendix-a-glossary.md#adr) để ghi lại lý do, và [fitness function](./appendix-a-glossary.md#fitness-function) để phát hiện khi kiến trúc bắt đầu mục. Đọc xong, bạn có thể chọn mức đầu tư kiến trúc cho từng module, bảo vệ lựa chọn đó bằng lập luận, và biết khi nào phải xem lại.
>
> **Tiền đề** — [Chương 3](./03-architecture-family.md) (Vertical Slice), [Chương 8](./08-code-organization-enforcement.md) (ArchUnit), [Chương 9](./09-components-to-services.md) (mức boundary).
>
> **Câu hỏi chương này trả lời**
> - Áp Clean Architecture đến mức nào là đủ cho một module cụ thể?
> - Partial boundary là gì, và chọn chiến lược nào khi nào?
> - Khi nào Clean Architecture là lựa chọn sai?
> - Ghi lại và kiểm tra quyết định kiến trúc thế nào để nó không mục theo thời gian?

**Luận điểm của chương**: áp đủ mọi vòng của Clean Architecture cho mọi service là over-engineering; mức boundary phải tỷ lệ với lực thay đổi đo được, và quyết định đó phải được ghi lại và kiểm tra liên tục.

## 13.1 Khái niệm & bài toán gốc

Sau khi học Clean Architecture, một đội áp đủ hình thức cho mọi thứ: service gửi thông báo 400 dòng có bốn package, input port, output port, presenter, ba mô hình và hai mapper. Năm sau, đội mới vào nhìn thấy chi phí mà không thấy lợi ích, và gọi đó là kiến trúc "trên mây": đẹp trên sơ đồ, đắt khi sửa. Ở một công ty khác, đội từ chối mọi boundary vì "YAGNI", và ba năm sau phải viết lại module thanh toán vì không thể thêm nhà cung cấp thứ hai.

Cả hai đều mắc cùng một lỗi: coi kiến trúc là lựa chọn nhị phân (có hoặc không). Theo chương 1, kiến trúc tối ưu chi phí thay đổi *trên toàn vòng đời*. Mỗi boundary là một khoản đầu tư: trả trước bằng interface, mapping, indirection, và thu về khi thay đổi xảy ra đúng theo trục mà boundary bảo vệ. Câu hỏi đúng là: với từng module, thay đổi nào có khả năng xảy ra, và boundary nào có lợi ích kỳ vọng lớn hơn chi phí?

## 13.2 Cơ chế hoạt động

### 13.2.1 Quality attribute là lực

Quality attribute là các đặc tính phi chức năng: maintainability, testability, performance, availability, security, và các đặc tính khác. ISO/IEC 25010 là một bảng phân loại chuẩn. Phiên bản 2023 của chuẩn này đã đổi tên một số đặc tính so với bản 2011, chẳng hạn "Usability" nay là "Interaction capability" ([iso25000.com](#nguồn-tham-khảo)). Bộ tài liệu chưa xác minh được danh sách đầy đủ của bản 2023, nên chỉ dùng các đặc tính liên quan trực tiếp.

Clean Architecture chủ yếu phục vụ *maintainability* (theo nghĩa modifiability, testability) và khả năng thay thế thành phần. Cái giá là chút ít performance (một lớp indirection, thường không đáng kể so với I/O) và đáng kể hơn là *tốc độ giao hàng ban đầu*. Vì vậy, bước đầu tiên khi quyết định mức kiến trúc cho một module là hỏi: module này cần tối ưu đặc tính nào? Một module tính phí bảo hiểm sống 10 năm, rule đổi theo quý, cần maintainability và testability. Một script chuyển dữ liệu chạy một lần thì không cần cả hai.

### 13.2.2 Mô hình chi phí của một boundary

Một mô hình đủ dùng để lập luận: *lợi ích kỳ vọng của boundary ≈ xác suất thay đổi theo trục đó × chi phí tiết kiệm được mỗi lần thay đổi*, so với *chi phí dựng và duy trì boundary*. Mô hình này không cho ra con số chính xác, nhưng nó buộc người ra quyết định phải trả lời hai câu hỏi cụ thể. Trục thay đổi nào là thật? Có bằng chứng nào cho thấy nó sẽ xảy ra?

Bằng chứng tốt nhất là *lịch sử*: các thay đổi đã xảy ra theo trục đó (ví dụ đã đổi nhà cung cấp SMS hai lần), yêu cầu đã có trong lộ trình sản phẩm, hoặc ràng buộc pháp lý. Bằng chứng yếu nhất là "lỡ sau này cần". Thước đo rẻ nhất cho một trục thay đổi là lịch sử git: trong 12 tháng gần nhất, có bao nhiêu commit chạm vào phần sẽ nằm sau boundary (ví dụ package tích hợp nhà cung cấp), và mỗi commit đó còn chạm bao nhiêu file ở ngoài phần ấy. Trục có nhiều commit, mà mỗi commit lại lan rộng, là trục đáng dựng boundary. Một hệ quả quan trọng: boundary tạo ra từ dự đoán sai không chỉ tốn chi phí. Nó còn *cản trở* thay đổi theo trục thật, vì người ta phải đi vòng qua abstraction không đúng chỗ.

### 13.2.3 Partial boundary

Martin đưa ra ba cách dựng "nửa boundary" khi chi phí boundary đầy đủ chưa đáng ([*Clean Architecture*, chương 24](#nguồn-tham-khảo)):

- **Skip the Last Step**: thiết kế đầy đủ interface và cấu trúc dữ liệu của boundary, nhưng giữ cả hai phía trong cùng một component và một đơn vị release. Tiết kiệm chi phí quản lý version và release riêng. Rủi ro: theo thời gian, phụ thuộc có thể vượt boundary theo chiều sai vì không có gì ngăn cản.
- **One-Dimensional Boundary**: chỉ đảo phụ thuộc theo một chiều bằng một interface kiểu Strategy (phía cấp cao định nghĩa interface, phía cấp thấp implement), không làm boundary đối xứng hai chiều. Rẻ hơn, nhưng dựa vào kỷ luật để không ai gọi ngược.
- **Facade**: một class facade chuyển tiếp lời gọi tới các class dịch vụ ẩn phía sau. Không có đảo phụ thuộc: phía gọi phụ thuộc bắc cầu vào mọi thứ facade phụ thuộc. Rẻ nhất, và cũng dễ bị gọi lách vào phía sau nhất.

Một rule ArchUnit (chương 8) cấm phụ thuộc theo chiều sai sẽ biến phần "dựa vào kỷ luật" thành lỗi build. Điều này áp dụng cho cả Facade: rule có thể cấm mọi class bên ngoài gọi thẳng các class nằm sau facade. Nhờ vậy, rủi ro chính của cả ba chiến lược được kiểm tra tự động thay vì chỉ dựa vào review.

### 13.2.4 Khi nào Clean Architecture là sai

Clean Architecture đầy đủ là lựa chọn sai khi điều kiện để nó có lợi không tồn tại. *Domain mỏng*: CRUD, quản trị danh mục, nơi không có invariant đáng bảo vệ (chương 5). *Vòng đời ngắn*: prototype, script, thử nghiệm có ngày hết hạn. *Service rất nhỏ*: vài trăm dòng làm một việc, với chi phí viết lại nhỏ hơn chi phí duy trì các lớp. *Code mà detail chính là nghiệp vụ*: công cụ ETL, proxy, adapter thuần, nơi không có policy nào tách được khỏi I/O.

Với những trường hợp này, Vertical Slice Architecture (chương 3) thường rẻ hơn, vì không phải dựng port hay mapping cho thứ không có policy để bảo vệ. Mỗi tính năng là một slice viết theo transaction script (một hàm thủ tục làm trọn một request, theo cách gọi của Fowler trong *PoEAA*), và chỉ refactor khi xuất hiện rule dùng chung. Quan điểm của bộ tài liệu này: một codebase có thể và nên dùng *nhiều mức*, với Clean đầy đủ cho module lõi và vertical slice cho module ngoại vi, miễn là mức của từng module được ghi lại và được kiểm tra tự động.

### 13.2.5 ADR: ghi lại *vì sao*

Architecture Decision Record là bản ghi ngắn cho một quyết định kiến trúc. Michael Nygard đề xuất định dạng này trong bài viết ngày 2011-11-15 ([cognitect.com](#nguồn-tham-khảo)), gồm Title, Status, Context, Decision, Consequences. Các khuyến nghị đi kèm: mỗi ADR dài một đến hai trang, đánh số tuần tự trong repo, không tái sử dụng số. Quyết định bị đảo ngược thì đánh dấu *superseded* thay vì xóa. Nếu ADR mới chỉ thay một phần ADR cũ, hãy ghi rõ phạm vi bị thay trong phần Status của cả hai. Phần Decision viết ở thể chủ động ("Chúng tôi sẽ...").

Giá trị lớn nhất của ADR không nằm ở phần Decision mà ở phần *Context* và *Consequences*. Context ghi lại lực tác động *tại thời điểm đó*. Khi lực đổi, ví dụ đội thanh toán tách riêng, người đọc biết quyết định cũ dựa trên giả định nào và giả định nào đã không còn đúng. Thiếu Context, quyết định cũ hoặc bị giữ mù quáng, hoặc bị đảo ngược mà không hiểu vì sao nó từng đúng.

### 13.2.6 Fitness function: kiểm tra liên tục

Cuốn *Building Evolutionary Architectures* (Neal Ford và các đồng tác giả) định nghĩa architectural fitness function là cơ chế đánh giá khách quan tính toàn vẹn của một hoặc vài đặc tính kiến trúc ([ThoughtWorks](#nguồn-tham-khảo)). Ví dụ đã gặp ở các chương trước: rule ArchUnit về Dependency Rule, kiểm tra không có chu trình, Spring Modulith `verify()`. Còn nhiều loại khác: test bảo đảm latency p99 của một use case dưới ngưỡng, kiểm tra không có schema nào bị truy cập chéo, giới hạn số kiểu public của một module.

Liên kết với ADR: mỗi ADR quan trọng nên có ít nhất một fitness function bảo vệ hệ quả của nó. ADR nói "module `catalog` dùng vertical slice, không có lớp domain". Fitness function tương ứng là rule cấm mọi module khác phụ thuộc vào class bên trong `catalog`, để kiểu JPA của nó không rò ra ngoài. Khi fitness function đỏ, đó là tín hiệu phải quyết định: sửa code, hoặc viết ADR mới thay thế ADR cũ. Kiến trúc tiến hóa *có chủ đích* thay vì mục dần.

Với các quyết định lớn ở tầng hệ thống có nhiều bên liên quan, có những phương pháp đánh giá chính thức hơn, như ATAM của Software Engineering Institute: đánh giá kiến trúc theo kịch bản, làm lộ ra các trade-off, điểm nhạy và rủi ro giữa các quality attribute ([Wikipedia](#nguồn-tham-khảo)). Bộ tài liệu này chỉ nhắc ATAM để người đọc biết nó tồn tại.

## 13.3 Ví dụ thực tế

Bảng quyết định cho năm module của hệ thống phòng khám. Mỗi dòng ứng với một ADR.

| Module | Lực chính | Mức kiến trúc | Bằng chứng (số liệu minh họa) |
|---|---|---|---|
| `scheduling` | Rule nhiều, đổi theo tuần; nhiều kênh vào | Clean đầy đủ; domain và mô hình JPA tách riêng có mapper ([chiến lược (b), chương 6](./06-adapters-frameworks.md#622-ba-chiến-lược-cho-jpa-entity-và-domain-entity)) | 5 use case cùng thay đổi một invariant; khoảng 40% commit năm qua chạm rule đặt lịch |
| `payment` | Tuân thủ, nhiều nhà cung cấp, đội riêng | Clean đầy đủ + service riêng | Yêu cầu kiểm toán (ràng buộc đã biết); đã đổi nhà cung cấp một lần |
| `notification` | Đã đổi nhà cung cấp SMS hai lần | One-dimensional boundary: port `SmsSender`, không input port, không presenter | Đổi nhà cung cấp 2 lần, mỗi lần sửa 14 file; không có rule nghiệp vụ đáng kể |
| `catalog` | CRUD danh mục dịch vụ | Vertical slice; domain kiêm JPA `@Entity` (chiến lược (a), chương 6) | Không invariant nào bị hai use case cùng thay đổi |
| `reporting` | Đọc, tổng hợp | Không có domain; đọc từ kho báo cáo (chương 12) | Không có thao tác ghi; mọi thay đổi năm qua là query mới |

```markdown
# ADR-007: Module notification dùng one-dimensional boundary

## Status
Accepted (2026-09-15). Thay thế một phần ADR-002.

## Context
- Nhà cung cấp SMS đã đổi 2 lần trong 18 tháng (A → B → C); mỗi lần sửa 14 file vì SDK lan vào service.
- Module có 3 use case, không có rule nghiệp vụ ngoài "chọn template theo loại sự kiện".
- Clean đầy đủ (ADR-002) tạo 4 package và 2 mapper cho 400 dòng logic; đội mới khó đọc.

## Decision
Chúng tôi sẽ giữ một port `SmsSender` (lõi định nghĩa, adapter theo nhà cung cấp) và bỏ input port, presenter, mô hình persistence riêng. Use case gọi `SmsSender` trực tiếp.

## Consequences
- Đổi nhà cung cấp: chỉ thêm adapter mới (ước lượng 1 file + test).
- Không còn test controller độc lập với use case; chấp nhận vì controller chỉ có 2 endpoint nội bộ.
- Fitness function: rule ArchUnit cấm package `com.clinic.notification` (ngoài `adapter.out.sms`) import SDK của nhà cung cấp.
```

```java
// Fitness function bảo vệ hệ quả của ADR-007, chạy trong CI cùng các test kiến trúc khác
@ArchTest
static final ArchRule adr_007_sms_sdk_only_in_adapter = noClasses()
        .that().resideInAPackage("com.clinic.notification..")
        .and().resideOutsideOfPackage("com.clinic.notification.adapter.out.sms..")
        .should().dependOnClassesThat().resideInAPackage("com.smsprovider.sdk..")
        .because("ADR-007: nhà cung cấp SMS là trục thay đổi thật, SDK chỉ được nằm trong adapter");
```

`.because(...)` gắn rule với ADR. Khi rule đỏ, thông báo lỗi chỉ thẳng tới tài liệu giải thích vì sao rule tồn tại, nên người sửa không phải đoán.

## 13.4 Trade-off & so sánh

| Mức đầu tư boundary | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Không boundary | Gọi trực tiếp, transaction script | Prototype, script, CRUD; vòng đời ngắn | Rule tăng; detail đổi | Gần bằng 0, nợ tăng theo thời gian |
| Facade | Một class gom lời gọi, không đảo phụ thuộc | Muốn giấu độ phức tạp, chưa cần thay hiện thực | Cần thay hiện thực hoặc test tách rời | Rất thấp |
| One-dimensional | Một interface kiểu Strategy, đảo một chiều | Một trục thay đổi rõ (nhà cung cấp) | Nhiều trục; cần bảo vệ cả chiều trả kết quả | Thấp |
| Skip the Last Step | Đủ interface và cấu trúc dữ liệu, cùng component | Boundary có thể cần tách sau; chưa cần release riêng | Không enforce: phụ thuộc trôi theo chiều sai | Trung bình |
| Đầy đủ | Port vào/ra, mô hình tách, enforce bằng rule | Rule nhiều, nhiều kênh, vòng đời dài | Domain mỏng: mapping chiếm phần lớn code | Cao |

Khuyến nghị: bắt đầu mỗi module ở mức thấp nhất mà các lực *đã có bằng chứng* biện hộ được, và tăng mức khi bằng chứng mới xuất hiện. Mỗi lần thay đổi mức đều đi kèm một ADR và một fitness function. Điều sẽ làm thay đổi khuyến nghị này là khi chi phí *nâng mức sau này* rất cao, ví dụ một module sẽ có SDK bên thứ ba lan khắp nơi ngay từ ngày đầu. Khi đó trả trước một port tối thiểu là rẻ hơn.

## 13.5 Best practices

**Ghi lực bằng bằng chứng, không bằng dự đoán.** Cơ chế: boundary từ dự đoán sai vừa tốn chi phí vừa cản trục thay đổi thật (mục 13.2.2). Không áp dụng cho ràng buộc đã biết chắc (pháp lý, hợp đồng với đối tác), vốn là bằng chứng dù chưa xảy ra.

**Mỗi ADR quan trọng có một fitness function.** Cơ chế: quyết định không được kiểm tra sẽ bị vi phạm âm thầm; rule có `.because("ADR-...")` nối code với lý do. Không áp dụng cho quyết định không kiểm tra tự động được, như chọn nhà cung cấp cloud. Loại này cần review định kỳ thay vì test.

**Cho phép các module có mức kiến trúc khác nhau, nhưng phải tường minh.** Cơ chế: đồng phục hóa làm module ngoại vi trả phí của module lõi. Ngoại lệ tường minh trong rule (chương 8) ngăn sự khác biệt trở thành hỗn loạn. Không áp dụng khi đội không có ai sở hữu và duy trì bộ rule kiến trúc. Lúc đó, một quy ước chung cho mọi module rẻ hơn.

**Theo dõi số vi phạm đang freeze như một chỉ số nợ kiến trúc.** Cơ chế: `FreezingArchRule` (chương 8) lưu danh sách vi phạm; số lượng giảm dần cho biết nợ đang được trả. Không dùng con số này làm KPI so sánh giữa các đội, vì nó phụ thuộc lịch sử codebase nhiều hơn chất lượng làm việc.

## 13.6 Lỗi thường gặp trong production

**Over-engineering: thêm một field mất một ngày.** Triệu chứng: PR thêm field chạm 8 file; đội mới than phiền về số lớp. Nguyên nhân gốc: Clean đầy đủ áp cho module không có lực tương ứng. Phát hiện: tỷ lệ dòng code mapping trên dòng code rule; số file mỗi PR thêm field. Khắc phục: hạ mức xuống partial boundary bằng ADR mới (như ADR-007).

**Nghĩa địa ADR.** Triệu chứng: thư mục `adr/` có 40 file, không ai đọc, nhiều quyết định đã bị code vi phạm. Nguyên nhân gốc: ADR được viết như thủ tục, không có cơ chế kiểm tra hệ quả. Phát hiện: chọn ngẫu nhiên 5 ADR "Accepted" rồi kiểm tra code còn tuân thủ không. Khắc phục: fitness function cho ADR quan trọng; review ADR khi lực thay đổi (đổi đội, đổi nhà cung cấp).

**Under-engineering: viết lại module vì không thêm được nhà cung cấp thứ hai.** Triệu chứng: ước lượng "thêm cổng thanh toán B" lên tới 3 tháng. Nguyên nhân gốc: SDK của nhà cung cấp A lan vào lõi; không có boundary dù trục thay đổi đã nằm trong lộ trình. Phát hiện: grep kiểu dữ liệu của SDK ngoài package adapter. Khắc phục: chèn port bằng branch by abstraction (chương 14), không viết lại toàn bộ.

## 13.7 Câu hỏi Senior/Architect

1. Clean Architecture phục vụ quality attribute nào, và đánh đổi quality attribute nào? *Ý chính: maintainability, testability; đánh đổi tốc độ giao hàng ban đầu.*
2. Trình bày mô hình chi phí của một boundary. Bằng chứng nào mạnh, bằng chứng nào yếu? *Ý chính: lịch sử, lộ trình, pháp lý; "lỡ sau này".*
3. So sánh ba chiến lược partial boundary của Martin. Công cụ hiện đại thay đổi rủi ro của chúng ra sao? *Ý chính: rule ArchUnit bù phần kỷ luật.*
4. Nêu bốn trường hợp Clean Architecture đầy đủ là sai. *Ý chính: domain mỏng, vòng đời ngắn, service rất nhỏ, detail là nghiệp vụ.*
5. Phần nào của ADR có giá trị nhất về lâu dài, vì sao? *Ý chính: Context; giả định tại thời điểm ra quyết định.*
6. Fitness function khác unit test ở đâu? Cho ba ví dụ. *Ý chính: kiểm tra đặc tính kiến trúc, không kiểm tra hành vi.*
7. Một đội muốn mọi module cùng một cấu trúc "cho dễ". Bạn phản hồi thế nào? *Ý chính: chi phí đồng phục; ngoại lệ tường minh; đội nhỏ thì có thể chấp nhận.*

## Nguồn tham khảo

- Robert C. Martin, *Clean Architecture*, Pearson, 2017 (chương 24) — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- ISO/IEC 25010 — https://iso25000.com/index.php/en/iso-25000-standards/iso-25010 (truy cập 2026-10-07)
- Michael Nygard, "Documenting Architecture Decisions", 2011-11-15 — https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions (truy cập 2026-10-07)
- ThoughtWorks, *Building Evolutionary Architectures*, 2nd edition — https://www.thoughtworks.com/en-br/insights/books/building-evolutionaryarchitectures-second-edition (truy cập 2026-10-07)
- Architecture tradeoff analysis method — https://en.wikipedia.org/wiki/Architecture_tradeoff_analysis_method (truy cập 2026-10-07)
- Jimmy Bogard, "Vertical Slice Architecture", 2018 — https://www.jimmybogard.com/vertical-slice-architecture/ (truy cập 2026-10-07)
