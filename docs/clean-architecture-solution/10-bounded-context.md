---
title: "Tìm ranh giới: bounded context, context map và Conway's Law"
chapter: 10
status: final
updated: 2026-10-11
---

# 10. Tìm ranh giới: bounded context, context map và Conway's Law

> **Tóm tắt** — Chương 9 cho biết *khi nào* nên nâng một ranh giới lên mức service, nhưng chưa nói *ranh giới nằm ở đâu*. Chương này trả lời câu hỏi đó bằng công cụ của DDD ở tầng chiến lược: [bounded context](./appendix-a-glossary.md#bounded-context) để tìm ranh giới từ ngôn ngữ nghiệp vụ, [context map](./appendix-a-glossary.md#context-map) để mô tả quan hệ và hướng phụ thuộc giữa các ranh giới, và [Conway's Law](./appendix-a-glossary.md#conways-law) để nhìn ranh giới qua cấu trúc đội. Luận điểm trung tâm: Dependency Rule ở tầng hệ thống chính là hướng của context map, và [anti-corruption layer](./appendix-a-glossary.md#anti-corruption-layer) là adapter ở tầng này. Đọc xong, bạn có thể vẽ context map cho hệ thống của mình và chọn kiểu quan hệ cho từng cặp context.
>
> **Tiền đề** — [Chương 5](./05-entities-domain-model.md) (domain model), [Chương 9](./09-components-to-services.md) (mức hiện thực boundary).
>
> **Câu hỏi chương này trả lời**
> - Vì sao ranh giới module không nên vẽ theo bảng dữ liệu hay danh từ?
> - Các kiểu quan hệ trên context map nói gì về hướng phụ thuộc?
> - Khi nào cần anti-corruption layer?
> - Cấu trúc đội ảnh hưởng đến ranh giới ra sao, và có nên chủ động sắp xếp đội theo kiến trúc không?

**Luận điểm của chương**: ranh giới module và service đúng đến từ ngôn ngữ nghiệp vụ và cấu trúc đội, không đến từ danh từ trong database; Dependency Rule ở tầng này chính là hướng của context map.

## 10.1 Khái niệm & bài toán gốc

Hệ thống phòng khám có một class `Patient` với 80 field. Bộ phận đặt lịch cần tên, số điện thoại và giờ khám ưa thích. Bộ phận thanh toán cần người trả tiền (có thể là bố mẹ của bệnh nhân), mã số thuế, gói bảo hiểm. Bộ phận chuyên môn cần tiền sử dị ứng và chẩn đoán. Ba nhóm sửa cùng một class, cùng một bảng. Mỗi lần thêm field bảo hiểm, team đặt lịch phải review migration. Tệ hơn, chữ "bệnh nhân" mang ba nghĩa khác nhau: với thanh toán, "bệnh nhân đã hoàn tất" nghĩa là đã trả đủ tiền, còn với chuyên môn, nó nghĩa là đã kết thúc đợt điều trị.

Chia module theo danh từ (`patient`, `appointment`, `invoice`) tạo đúng vấn đề này. Danh từ được nhiều bối cảnh nghiệp vụ dùng chung, nên module theo danh từ trở thành điểm hội tụ của mọi lý do thay đổi. Martin Fowler tóm tắt quan sát của DDD: trong một tổ chức lớn, việc thống nhất một mô hình duy nhất cho toàn bộ domain là không khả thi. Thay vào đó, hãy chia thành các bounded context, mỗi context có mô hình nhất quán riêng, và ánh xạ tường minh giữa chúng ([Fowler, "BoundedContext", 2014](#nguồn-tham-khảo)).

## 10.2 Cơ chế hoạt động

### 10.2.1 Bounded context và ubiquitous language

Bounded context là phạm vi trong đó một mô hình và ngôn ngữ của nó nhất quán. Trong context `Scheduling`, `Patient` là người có lịch hẹn, với giờ ưa thích và kênh liên lạc. Trong context `Payment`, khái niệm tương ứng là `Payer`, và có thể không trùng người với bệnh nhân. [Ubiquitous language](./appendix-a-glossary.md#ubiquitous-language) là ngôn ngữ chung giữa người làm nghiệp vụ và kỹ sư *bên trong một context*, được dùng nguyên văn trong code. Nó không phải một bảng thuật ngữ cho toàn công ty, vì mỗi context cần mỗi từ mang đúng một nghĩa, trong khi chữ "hoàn tất" ở mục 10.1 đã mang hai nghĩa ở hai bộ phận.

Các khái niệm này có nguồn gốc từ cuốn *Domain-Driven Design* của Eric Evans (2003). Tầng chiến lược của DDD (bounded context, context map) là phần mà bộ tài liệu này cần. Tầng chiến thuật (thiết kế aggregate chi tiết) nằm ngoài phạm vi, như đã nói ở chương 5.

### 10.2.2 Tìm ranh giới: các tín hiệu

Không có thuật toán nào tìm bounded context, nhưng có những tín hiệu đáng tin. *Ngôn ngữ phân kỳ*: cùng một từ mang nghĩa khác nhau ở hai nhóm người, như "hoàn tất" ở mục 10.1. *Nhịp thay đổi khác nhau*: rule hoàn tiền đổi theo quý, rule đặt lịch đổi theo tuần. *Nhu cầu nhất quán khác nhau*: đặt lịch cần nhất quán tức thời (không chồng giờ), còn thống kê chấp nhận trễ vài phút. *Người ra quyết định khác nhau*: ai là người chấp thuận một thay đổi rule. Mỗi tín hiệu là một dấu hiệu rằng hai phần đang thay đổi vì những lý do khác nhau. Đây chính là CCP ở chương 2, nhưng áp ở tầng nghiệp vụ.

Event Storming là một kỹ thuật workshop phổ biến để làm lộ ra các tín hiệu này. Alberto Brandolini đưa ra kỹ thuật này năm 2013 trong cộng đồng DDD ([Wikipedia](#nguồn-tham-khảo)). Người nghiệp vụ và kỹ sư cùng dán các sự kiện nghiệp vụ lên một dòng thời gian, và ranh giới context thường lộ ra ở chỗ ngôn ngữ đổi hoặc trách nhiệm chuyển tay. Hướng dẫn chạy workshop nằm ngoài phạm vi bộ tài liệu này.

### 10.2.3 Context map: quan hệ và hướng phụ thuộc

Context map mô tả các context và kiểu quan hệ giữa chúng. Danh sách pattern được cộng đồng ddd-crew tổng hợp từ tài liệu của Evans gồm chín kiểu ([ddd-crew](#nguồn-tham-khảo)): Partnership, Shared Kernel, Customer/Supplier, Conformist, anti-corruption layer, Open Host Service, Published Language, Separate Ways, và Big Ball of Mud.

Điểm cốt lõi khi đọc context map bằng con mắt Clean Architecture: mỗi quan hệ có *upstream* (bên cung cấp, quyết định mô hình) và *downstream* (bên dùng). Downstream phụ thuộc upstream. Cần nói chính xác quan hệ giữa hướng này và Dependency Rule. Context map mô tả hướng *ảnh hưởng của mô hình*: ai phải thích nghi khi bên kia đổi. Khi upstream là policy ổn định hơn (một context lõi), hướng này trùng với Dependency Rule. Khi upstream là hệ thống ngoài hoặc kém ổn định, downstream vẫn chịu ảnh hưởng, nhưng nó dựng ACL để đảo source-code dependency: lõi downstream chỉ nhắc tên port của chính mình, còn adapter mới biết mô hình upstream. Hướng của context map được giữ nguyên, còn Dependency Rule được khôi phục ngay tại ranh giới. Vì vậy câu hỏi kiến trúc ở mỗi quan hệ là *downstream bảo vệ mô hình của mình đến mức nào*:

- **Conformist**: downstream chấp nhận nguyên mô hình của upstream. Rẻ, nhưng mô hình bên ngoài lan vào lõi.
- **Customer/Supplier**: upstream có cam kết đáp ứng nhu cầu của downstream. Phụ thuộc vẫn một chiều nhưng có thương lượng.
- **Anti-corruption layer (ACL)**: downstream dịch mô hình upstream sang mô hình của mình tại ranh giới. Đây là *adapter* ở tầng hệ thống.
- **Open Host Service + Published Language**: upstream công bố một giao thức và ngôn ngữ ổn định cho nhiều downstream, giống SAP ở chương 2: thứ ổn định thì phải trừu tượng.
- **Shared Kernel**: hai context dùng chung một phần mô hình. Coupling chặt, cần phối hợp mọi thay đổi.
- **Partnership**: hai team cùng thành công hoặc cùng thất bại, phối hợp chặt.
- **Separate Ways**: không tích hợp, mỗi bên tự làm.
- **Big Ball of Mud**: đánh dấu một vùng không có ranh giới rõ ràng, để cô lập nó.

### 10.2.4 Anti-corruption layer: adapter ở tầng hệ thống

ACL là lớp dịch giữa mô hình của mình và mô hình của hệ thống khác, để mô hình bên ngoài không lan vào trong. Về cơ chế, nó không khác adapter ở chương 6: port do lõi sở hữu, nói ngôn ngữ của lõi, còn adapter dịch. Khác biệt nằm ở quy mô và lý do. Adapter ở chương 6 dịch giữa lõi và *công nghệ* (JPA, HTTP). ACL dịch giữa lõi và *một mô hình nghiệp vụ khác*: mã trạng thái, khái niệm, quy tắc của hệ thống ngoài. Vì vậy ACL thường phải chứa logic. Ví dụ, ghép ba trạng thái của hệ thống bảo hiểm thành một khái niệm `Coverage` của mình, hoặc tính lại số tiền theo quy ước khác.

ACL đáng chi phí khi mô hình upstream xa lạ, kém ổn định, hoặc thuộc một hệ thống legacy mà mình không kiểm soát. Conformist hợp lý hơn khi mô hình upstream tốt, ổn định, và chính là chuẩn của ngành.

### 10.2.5 Conway's Law và cấu trúc đội

Melvin Conway, trong bài "How Do Committees Invent?" (1968), quan sát rằng tổ chức thiết kế hệ thống sẽ tạo ra thiết kế sao chép cấu trúc giao tiếp của chính tổ chức đó. Cơ chế rất trực tiếp: ranh giới giữa hai phần của hệ thống là nơi hai nhóm người phải thương lượng. Nếu hai nhóm ít giao tiếp, giao diện giữa hai phần do họ làm sẽ hẹp và cứng. Nếu một nhóm làm hai phần, ranh giới giữa hai phần đó sẽ mờ dần.

Hệ quả thực hành có tên "Inverse Conway Maneuver": chủ động sắp xếp đội theo kiến trúc mong muốn. ThoughtWorks Technology Radar đưa kỹ thuật này vào mục "Trial", lần cập nhật cuối vào tháng 1/2015 ([ThoughtWorks](#nguồn-tham-khảo)). Cuốn *Team Topologies* của Matthew Skelton và Manuel Pais (2019) hệ thống hóa cách làm: bốn kiểu đội (stream-aligned, enabling, complicated-subsystem, platform) và ba kiểu tương tác (collaboration, X-as-a-Service, facilitating), và nhấn mạnh cognitive load của đội (lượng thông tin một đội phải nắm để làm việc hiệu quả) như ràng buộc khi vạch phạm vi đội ([IT Revolution](#nguồn-tham-khảo)). Phần cognitive load được tóm theo hiểu biết chung về cuốn sách, chưa đối chiếu nguyên văn. Kết nối với chương này: một bounded context nên thuộc về một đội. Một đội có thể sở hữu nhiều context, nhưng một context bị nhiều đội cùng sửa sẽ mất tính nhất quán của ngôn ngữ.

### 10.2.6 Bounded context, module và service

Ba khái niệm này ở ba tầng khác nhau và nên được căn chỉnh theo thứ tự. Bounded context là ranh giới *mô hình*. Module (chương 8) là ranh giới *code* được enforce. Service (chương 9) là ranh giới *triển khai*. Quy tắc căn chỉnh hợp lý: mỗi context ứng với một module; một service chứa một hoặc vài context; *không bao giờ chia một context ra nhiều service*. Lý do của vế cuối là invariant của một context cần nhất quán tức thời. Chia nó qua mạng biến mỗi invariant thành một bài toán giao dịch phân tán (chương 11 và 12).

## 10.3 Ví dụ thực tế

Context map của hệ thống phòng khám sau khi tách lại `Patient` theo context. Hệ thống bảo hiểm và hệ thống bệnh án điện tử (EMR) là hệ thống bên ngoài, mình không kiểm soát được.

```mermaid
flowchart LR
  SCH["Scheduling<br/>(đội Đặt lịch)"]
  BIL["Payment<br/>(đội Thanh toán)"]
  NOT["Notification<br/>(đội Nền tảng)"]
  INS["Hệ thống bảo hiểm<br/>(bên ngoài)"]
  EMR["EMR bệnh án<br/>(legacy, bên ngoài)"]
  BIL -- "Customer/Supplier<br/>Payment là downstream" --> SCH
  NOT -- "Open Host Service<br/>+ Published Language (event)" --> SCH
  BIL -- "ACL" --> INS
  SCH -- "ACL" --> EMR
```

Mũi tên ở đây trỏ từ downstream đến upstream, tức theo hướng phụ thuộc. `Payment` phụ thuộc `Scheduling`: nó cần biết lịch nào đã giữ chỗ để thu tiền đặt cọc. `Scheduling` không gọi `Payment` và không phụ thuộc vào việc `Payment` đang chạy. Riêng luồng "đã thanh toán thì xác nhận lịch", `Scheduling` nghe event do `Payment` công bố, nên ở luồng đó quan hệ đảo lại: `Payment` là upstream với một Published Language. Chương 11 (mục 11.2.3) phân tích vì sao chấp nhận điều này. `Notification` là dịch vụ nền tảng: nó lắng nghe các event đã công bố bằng một ngôn ngữ chung, không tham gia vào mô hình của ai. Hai hệ thống bên ngoài đều được bọc bằng ACL vì mô hình của chúng xa lạ và mình không kiểm soát được.

ACL với hệ thống bảo hiểm, nơi mô hình bên ngoài có tới bảy mã trạng thái cho "được chi trả", được dịch thành một value object của `Payment`:

```java
// payment/adapter/out/insurance/InsuranceAcl.java — ACL: dịch mô hình bên ngoài sang Coverage
package com.clinic.payment.adapter.out.insurance;

final class InsuranceAcl implements CoverageChecker {        // CoverageChecker: port của Payment
    private final InsurerClient client;                       // mô hình bên ngoài dừng ở đây
    InsuranceAcl(InsurerClient client) { this.client = client; }

    @Override
    public Coverage coverageFor(PolicyNumber policy, ServiceCode service, Money price) {
        EligibilityResponse r = client.eligibility(policy.value(), service.insurerCode());
        return switch (r.statusCode()) {
            case "E1", "E2", "E5" -> Coverage.withCopay(price.percent(r.copayPercent())); // phần bệnh nhân tự trả
            case "E3"             -> Coverage.full();
            case "E4", "E6"       -> Coverage.pendingApproval(r.referenceNo());
            case "N0"             -> Coverage.none(CoverageReason.NOT_COVERED);
            default               -> Coverage.none(CoverageReason.UNKNOWN_RESPONSE);     // không đoán
        };
    }
}
```

Bảy mã trạng thái của nhà bảo hiểm không bao giờ xuất hiện trong `Payment`. Khi nhà bảo hiểm thêm mã mới, chỉ ACL phải đổi. Nhánh `default` cố ý trả về "không chi trả, lý do không rõ" thay vì đoán, để lõi đưa ra quyết định nghiệp vụ an toàn (thu tiền mặt rồi hoàn sau).

## 10.4 Trade-off & so sánh

| Quan hệ | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Shared Kernel | Hai context dùng chung một phần mô hình hoặc code | Hai team rất gần nhau, phần chung nhỏ và ổn định | Phần chung lớn dần; hai team có nhịp khác nhau | Thấp lúc đầu, phối hợp cao về sau |
| Customer/Supplier | Upstream cam kết với nhu cầu của downstream | Cùng tổ chức, có kênh ưu tiên rõ | Upstream không có động lực đáp ứng | Trung bình (thương lượng) |
| Conformist | Downstream dùng nguyên mô hình upstream | Mô hình upstream tốt, ổn định, là chuẩn ngành | Mô hình upstream xa lạ hoặc kém ổn định: lan vào lõi | Thấp |
| Anti-corruption layer (ACL) | Downstream dịch mô hình tại ranh giới | Hệ thống ngoài, legacy, nhà cung cấp hay đổi | Upstream đã dùng ngôn ngữ của mình: dịch thừa | Trung bình–cao (code dịch có logic) |
| Open Host Service + Published Language | Upstream công bố giao thức ổn định cho nhiều bên | Nhiều downstream; upstream ổn định | Chỉ một downstream: thiết kế giao thức tốn công | Trung bình, đầu tư một lần |
| Separate Ways | Không tích hợp | Lợi ích tích hợp nhỏ hơn chi phí | Nghiệp vụ thật sự cần dữ liệu của bên kia | Không có (nhưng có thể trùng việc) |

Khuyến nghị: mặc định dùng ACL cho mọi hệ thống bên ngoài và legacy. Dùng Customer/Supplier giữa các context nội bộ, và dùng event được công bố kiểu Open Host Service khi một context có nhiều bên lắng nghe. Tránh Shared Kernel trừ khi phần chung là value object nhỏ như `Money`. Điều sẽ làm thay đổi khuyến nghị này là khi upstream là một chuẩn ngành ổn định (ví dụ một chuẩn trao đổi dữ liệu y tế). Lúc đó Conformist rẻ hơn và ít rủi ro hơn tự dịch.

## 10.5 Best practices

**Vẽ ranh giới theo ngôn ngữ và lý do thay đổi, không theo bảng.** Cơ chế: module theo danh từ hội tụ mọi lý do thay đổi (mục 10.1); module theo context gom những gì đổi cùng nhau (CCP). Không áp dụng cho dữ liệu tham chiếu thật sự dùng chung và hầu như không đổi (danh mục tỉnh thành), loại có thể là một module tham chiếu.

**Ghi kiểu quan hệ lên từng mũi tên của context map.** Cơ chế: kiểu quan hệ nói ai thương lượng với ai và ai chịu rủi ro khi đổi; thiếu nó, mũi tên chỉ là "có gọi nhau". Không áp dụng cho bản phác thảo đầu tiên trong workshop.

**Một context thuộc về một đội.** Cơ chế: ngôn ngữ nhất quán cần một nhóm người thống nhất; Conway's Law sẽ làm ranh giới mờ dần nếu nhiều đội cùng sửa. Không áp dụng cho giai đoạn khám phá ban đầu, khi một đội nhỏ sở hữu toàn bộ.

**Không chia một bounded context qua nhiều service.** Cơ chế: invariant trong context cần nhất quán tức thời; chia qua mạng biến nó thành giao dịch phân tán. Không có ngoại lệ đáng kể. Nếu thấy cần chia, có lẽ đó là hai context.

## 10.6 Lỗi thường gặp trong production

**Bảng `patients` 80 cột mà mọi đội sợ sửa.** Triệu chứng: mỗi migration cần review của ba đội, và có lỗi do một đội đổi ý nghĩa của một cột. Nguyên nhân gốc: mô hình duy nhất cho nhiều context. Phát hiện: số đội commit vào cùng một bảng hoặc class trong 90 ngày; nhiều hơn một đội commit thường xuyên là tín hiệu cần tách. Khắc phục: tách theo context, mỗi context giữ bản dữ liệu của riêng nó (chương 12); đồng bộ bằng event.

**Mã trạng thái của nhà cung cấp lan khắp codebase.** Triệu chứng: `if (status.equals("E4"))` xuất hiện ở hàng chục nơi; khi nhà cung cấp đổi mã thì phải sửa cả hệ thống. Nguyên nhân gốc: quan hệ Conformist ngầm, không có ACL. Phát hiện: grep các hằng số hoặc kiểu dữ liệu của SDK bên ngoài nằm ngoài package adapter. Khắc phục: ACL tập trung việc dịch; rule ArchUnit cấm kiểu dữ liệu của SDK nằm ngoài adapter.

**Ranh giới service đúng trên giấy nhưng sai trong thực tế.** Triệu chứng: mọi tính năng đều cần hai đội cùng sửa hai service. Nguyên nhân gốc: ranh giới được vẽ không khớp với cấu trúc đội, nên Conway's Law kéo thiết kế về hướng khác. Phát hiện: tỷ lệ PR chạm nhiều repo hoặc nhiều đội cho một tính năng. Khắc phục: sắp xếp lại đội theo context (Inverse Conway), hoặc vẽ lại ranh giới theo đội nếu đội không thể đổi.

## 10.7 Câu hỏi Senior/Architect

1. Vì sao module chia theo danh từ (`patient`, `invoice`) dễ thành điểm nghẽn? *Ý chính: nhiều context dùng chung danh từ; mọi lý do thay đổi hội tụ.*
2. Liệt kê bốn tín hiệu cho thấy có ranh giới context. *Ý chính: ngôn ngữ, nhịp thay đổi, nhu cầu nhất quán, người ra quyết định.*
3. Đọc context map theo Dependency Rule: upstream và downstream tương ứng với gì? *Ý chính: downstream phụ thuộc upstream; mức độ bảo vệ mô hình.*
4. ACL khác adapter ở chương 6 ở điểm nào? Khi nào chọn Conformist thay vì ACL? *Ý chính: dịch mô hình nghiệp vụ, không chỉ công nghệ; upstream là chuẩn ổn định.*
5. Giải thích Conway's Law bằng cơ chế, không bằng trích dẫn. *Ý chính: ranh giới là nơi thương lượng.*
6. Vì sao không nên chia một bounded context qua nhiều service? *Ý chính: invariant tức thời trở thành giao dịch phân tán.*
7. Hai đội cùng sửa một context. Bạn đề xuất gì, và cân nhắc gì trước khi đề xuất? *Ý chính: Inverse Conway hoặc vẽ lại ranh giới; cognitive load.*

## Nguồn tham khảo

- Martin Fowler, "BoundedContext", 2014-01-15 — https://martinfowler.com/bliki/BoundedContext.html (truy cập 2026-10-07)
- ddd-crew, Context Mapping — https://github.com/ddd-crew/context-mapping (truy cập 2026-10-07)
- Event Storming — https://en.wikipedia.org/wiki/Event_storming (truy cập 2026-10-07)
- ThoughtWorks Technology Radar, "Inverse Conway Maneuver" — https://thoughtworks.com/radar/techniques/inverse-conway-maneuver (truy cập 2026-10-07)
- IT Revolution công bố sách *Team Topologies* (2019) — https://devops.com/it-revolution-announces-new-book-team-topologies-organizing-business-and-technology-teams-for-fast-flow/ (truy cập 2026-10-07)
