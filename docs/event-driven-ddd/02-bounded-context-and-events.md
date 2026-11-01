---
title: Bounded Context, Context Map và sự kiện ở biên
chapter: 2
status: final
updated: 2026-10-09
---

# 2. Bounded Context, Context Map và sự kiện ở biên

> **Tóm tắt** — Event chỉ có nghĩa bên trong ngôn ngữ đã tạo ra nó. Khi một event vượt qua ranh giới, ai đó phải chịu chi phí dịch nghĩa: hoặc bên phát dịch sang một ngôn ngữ chung, hoặc bên nhận dịch sang ngôn ngữ của mình, hoặc bên nhận chấp nhận ngôn ngữ của bên phát. Chương này cho bạn công cụ để quyết định ai chịu chi phí đó — bounded context và context map — trước khi viết dòng schema đầu tiên. Luận điểm: ranh giới context quyết định hình dạng event, không phải ngược lại.
>
> **Tiền đề** — [Chương 1](./01-event-centric-thinking.md)
>
> **Câu hỏi chương này trả lời**
> - Vì sao cùng một từ "Order" lại cần nhiều model khác nhau?
> - Quan hệ giữa các context (ai upstream, ai downstream, ai có quyền lực) quyết định ai định nghĩa schema event ra sao?
> - Bounded context, microservice và module khác nhau thế nào?

## 2.1 Khái niệm & bài toán gốc

Ở *Ăn Liền*, từ "đơn hàng" xuất hiện khắp nơi nhưng không có nghĩa giống nhau. Với bộ phận đặt món, đơn hàng là danh sách món, giá tại thời điểm đặt, voucher áp dụng. Với bếp, đơn hàng là phiếu nấu: món gì, ghi chú dị ứng, thời gian phải xong — giá tiền không liên quan. Với điều phối, đơn hàng là một điểm lấy và một điểm giao, khối lượng, khung giờ. Nếu cố dồn tất cả vào một class `Order` dùng chung, class đó sẽ có hàng chục field mà mỗi phần hệ thống chỉ dùng một phần nhỏ, và mỗi thay đổi cho bếp đều có nguy cơ làm vỡ thanh toán.

Evans gọi lời giải là [bounded context](./appendix-a-glossary.md#bounded-context). Trong *DDD Reference*, ông lập luận rằng nhiều model là điều không tránh khỏi trong dự án lớn, rằng trộn code dựa trên các model khác nhau làm phần mềm lỗi và khó hiểu, và rằng biểu thức của model, như mọi cụm từ, chỉ có nghĩa trong ngữ cảnh. Vì vậy cần xác định tường minh ngữ cảnh mà một model áp dụng, đặt ranh giới theo tổ chức team, theo phần ứng dụng sử dụng nó, và theo biểu hiện vật lý như codebase và database schema [Evans 2015].

Bên trong một bounded context, [ubiquitous language](./appendix-a-glossary.md#ubiquitous-language) nhất quán: "đơn hàng" chỉ có một nghĩa. Giữa các context, ngôn ngữ khác nhau là bình thường và cần thiết. Bài toán của chương này nảy sinh đúng ở chỗ đó: một [domain event](./appendix-a-glossary.md#domain-event) được viết bằng ngôn ngữ của context phát ra nó. Khi nó vượt ranh giới, ngôn ngữ không đi theo. Nếu không ai thiết kế điểm vượt biên, model của context này sẽ rò rỉ vào context khác qua chính các field của event, và bạn quay lại vấn đề class `Order` dùng chung — chỉ là phân tán trên nhiều service.

## 2.2 Cơ chế hoạt động

### 2.2.1 Subdomain quyết định mức đầu tư

Trước khi vẽ ranh giới, cần biết vùng nào đáng đầu tư mô hình hoá kỹ. [Subdomain](./appendix-a-glossary.md#subdomain) thường được phân làm ba loại: core (tạo lợi thế cạnh tranh), supporting (cần thiết nhưng không tạo khác biệt, vẫn đặc thù cho doanh nghiệp), và generic (bài toán mà nhiều doanh nghiệp giải giống nhau) [Khononov 2021]. Ở *Ăn Liền*, ghép tài xế (Dispatch) là core; quản lý thực đơn nhà hàng là supporting; thanh toán và gửi thông báo là generic — nên mua hoặc dùng dịch vụ sẵn có.

Phân loại này ảnh hưởng trực tiếp tới thiết kế event. Context core xứng đáng có domain event giàu ý nghĩa và mô hình riêng; context generic thường bị buộc phải theo model của nhà cung cấp, nên event của nó chỉ cần được dịch ở biên. Đầu tư một bộ domain event tinh xảo cho Notification là lãng phí, vì domain đó không phải nơi doanh nghiệp cạnh tranh.

### 2.2.2 Bounded context không phải microservice

Bounded context là ranh giới **ngôn ngữ và model**; microservice là ranh giới **deploy**; module là ranh giới **code**. Ba ranh giới này thường trùng nhau trong ví dụ trên giấy nhưng không bắt buộc. Một bounded context có thể gồm vài service (ví dụ Dispatch tách service ghép tài xế khỏi service tính ETA nhưng dùng chung ngôn ngữ). Ngược lại, một deploy unit có thể chứa nhiều bounded context dưới dạng module — đó chính là [modular monolith](./appendix-a-glossary.md#modular-monolith) mà chương 15 khuyến nghị làm điểm xuất phát.

Hệ quả cho event: ranh giới cần lớp dịch là ranh giới *context*, không phải ranh giới *service*. Hai service cùng một context có thể chia sẻ domain event nội bộ mà không cần lớp dịch — nhưng nếu chúng deploy độc lập, schema của event đó vẫn phải tương thích giữa các version ([chương 13](./13-event-versioning.md)): không cần dịch nghĩa không có nghĩa là không cần quản lý version. Hai module cùng process nhưng khác context vẫn nên trao đổi qua event đã dịch, dù không có broker nào ở giữa.

### 2.2.3 Context map: ai chịu chi phí dịch nghĩa

[Context map](./appendix-a-glossary.md#context-map) mô tả quan hệ giữa các context. DDD Crew liệt kê chín pattern quan hệ [DDD Crew]. *DDD Reference* của Evans có đủ chín, trong đó Partnership và Big Ball of Mud được đánh dấu là thuật ngữ mới so với cuốn sách gốc [Evans 2015]; bản thân khái niệm Big Ball of Mud có gốc từ Brian Foote và Joseph Yoder [DDD Crew]. Thuật ngữ cần nắm trước: context *upstream* là context mà thay đổi của nó ảnh hưởng tới context khác (*downstream*); chiều ảnh hưởng không nhất thiết trùng chiều dữ liệu. Với giao tiếp bằng event, mỗi pattern trả lời một câu hỏi: **ai định nghĩa schema, và ai phải dịch**.

| Pattern | Ai định nghĩa schema event | Ai dịch | Hệ quả cho event |
|---|---|---|---|
| Partnership | Hai team cùng thống nhất | Không ai — cùng tiến hoá | Thay đổi schema phải release phối hợp; chỉ bền khi hai team thật sự gắn bó |
| Shared Kernel | Phần model dùng chung (thường là thư viện) | Không ai | Coupling qua code; mọi thay đổi kernel ảnh hưởng mọi bên |
| Customer/Supplier | Upstream (supplier), có cân nhắc nhu cầu downstream | Downstream nếu cần | Downstream có tiếng nói khi upstream thay đổi schema |
| Conformist | Upstream | Không ai — downstream dùng nguyên model upstream | Rẻ lúc đầu; model upstream rò rỉ vào downstream |
| [Anticorruption Layer](./appendix-a-glossary.md#anticorruption-layer) | Upstream | Downstream, trong một lớp dịch riêng | Downstream bảo vệ được model; tốn công viết và duy trì lớp dịch |
| Open Host Service | Upstream, dưới dạng giao thức công khai cho nhiều bên | Upstream đã chuẩn hoá đầu ra | Một API/stream ổn định cho nhiều consumer |
| [Published Language](./appendix-a-glossary.md#published-language) | Một ngôn ngữ trao đổi được tài liệu hoá | Cả hai bên dịch về/từ ngôn ngữ chung | Schema integration event có version, có registry |
| Separate Ways | — | — | Không trao đổi event; nhân bản logic nếu cần |
| Big Ball of Mud | Không rõ | Không rõ | Đặt ACL quanh nó, không để ngôn ngữ của nó lan ra |

Với event, tôi khuyến nghị cặp Open Host Service + Published Language làm cấu hình mặc định ở biên của context upstream, vì nó cho nhiều consumer một hợp đồng duy nhất thay vì mỗi consumer đàm phán riêng: context công bố một tập [integration event](./appendix-a-glossary.md#integration-event) có schema được quản lý (chương 6), và các consumer khác nhau tự dịch về model của mình bằng ACL khi cần.

### 2.2.4 Conway và ranh giới

Định luật Conway nói cấu trúc hệ thống có xu hướng sao chép cấu trúc giao tiếp của tổ chức. Hệ quả cho ranh giới: ranh giới context khó giữ nếu nó cắt ngang một team, vì một team tự nhiên dùng một ngôn ngữ — Evans đưa tổ chức team vào chính định nghĩa ranh giới [Evans 2015]. Hệ quả cho event: schema của event chỉ đổi khi team sở hữu nó đồng ý, nên team nào quyết định được lịch release của bên kia thì team đó quyết định ai phải dịch. Vì vậy context map phản ánh *quan hệ quyền lực* giữa các team chứ không chỉ luồng dữ liệu. Một team downstream không có quyền ảnh hưởng upstream có ba lựa chọn: Conformist (chấp nhận model upstream), ACL (trả chi phí dịch), hoặc Separate Ways (ngừng phụ thuộc và tự làm phần cần thiết). Một nhóm có quyền ngang nhau có thể chọn Partnership hoặc Published Language.

## 2.3 Ví dụ thực tế

Context map giả thuyết của *Ăn Liền* (sẽ được kiểm chứng bằng EventStorming ở [chương 3](./03-eventstorming-discovery.md)):

```mermaid
flowchart LR
  ORD[Ordering<br/>core]
  KIT[Restaurant / Kitchen<br/>supporting]
  DIS[Dispatch<br/>core]
  PAY[Payment<br/>generic]
  PSP[(Cổng thanh toán<br/>bên thứ ba)]
  TRK[Courier Tracking<br/>supporting]
  NOT[Notification<br/>generic]

  ORD -- "OHS + PL: OrderPlaced, OrderCancelled" --> KIT
  ORD -- "OHS + PL" --> DIS
  ORD -- "Customer/Supplier" --> PAY
  PSP -- "ACL (phía Payment)" --> PAY
  TRK -- "OHS: CourierArrivedAtRestaurant" --> DIS
  ORD -- "PL" --> NOT
  DIS -- "PL: CourierAssigned" --> NOT
```

Lý do chọn từng cạnh: Ordering → Payment là Customer/Supplier vì chỉ có một consumer và Payment cần có tiếng nói về các field liên quan tới hoàn tiền; Ordering → Kitchen/Dispatch/Notification là OHS + PL vì từ ba consumer trở lên đọc cùng một luồng; Courier Tracking → Dispatch là OHS vì Tracking công bố một event đã chuẩn hoá cho bất kỳ ai cần.

Cùng một sự việc "khách đặt món" đi ra ba hình dạng ở ba biên — đây là ý nghĩa cụ thể của luận điểm "ranh giới quyết định hình dạng event". `OrderPlaced` công khai của Ordering mang món, ghi chú và địa chỉ, không có chi tiết voucher. Kitchen dịch nó thành command `OpenTicket` và event nội bộ `KitchenTicketOpened(món, ghi chú dị ứng, hạn xong)`. Dispatch dịch thành `DeliveryRequested(điểm lấy, điểm giao, khung giờ)`. Không field nào về giá đi vào Kitchen hay Dispatch, vì ngôn ngữ của hai context đó không có khái niệm giá.

Cổng thanh toán bên thứ ba là ví dụ rõ nhất cho ACL. Webhook của nhà cung cấp gửi các trạng thái như `AUTHORIZED`, `CAPTURED`, `SETTLED` với ngữ nghĩa riêng của họ. Nếu Payment dùng nguyên các trạng thái này (Conformist), mỗi lần đổi nhà cung cấp là sửa toàn bộ Payment. Payment là generic, nên lý do dựng ACL ở đây không phải để bảo vệ một model tinh xảo, mà vì upstream nằm ngoài tầm kiểm soát và có khả năng bị thay thế — đúng cột "khi nào thua" của Conformist ở bảng 2.4. Lớp ACL dịch webhook sang domain event của Payment:

```java
// ACL trong Payment context: dịch ngôn ngữ của nhà cung cấp sang ngôn ngữ của mình.
@Component
class PspWebhookTranslator {

    Optional<PaymentEvent> translate(PspWebhook hook) {
        return switch (hook.status()) {
            case "AUTHORIZED" -> Optional.of(new PaymentAuthorized(
                    PaymentId.of(hook.merchantReference()), Money.of(hook.amount(), hook.currency()), hook.receivedAt()));
            case "CAPTURED"   -> Optional.of(new PaymentCaptured(
                    PaymentId.of(hook.merchantReference()), Money.of(hook.amount(), hook.currency()), hook.receivedAt()));
            // SETTLED là khái niệm đối soát của nhà cung cấp, không có nghĩa trong
            // model Payment của Ăn Liền → bỏ qua có chủ đích, không rò rỉ vào domain.
            case "SETTLED"    -> Optional.empty();
            default -> throw new UnknownPspStatus(hook.status());
        };
    }
}
```

Quyết định đáng chú ý là dòng `SETTLED`: ACL không chỉ đổi tên, nó *lọc* những khái niệm không thuộc model của mình. Một lớp dịch chỉ đổi tên field mà giữ nguyên mọi khái niệm của upstream là Conformist đội lốt ACL.

Nhánh `default` ném lỗi là có chủ đích và không mâu thuẫn với chương 1: webhook đi qua HTTP, lỗi trả về 5xx nên nhà cung cấp sẽ gửi lại sau khi ta bổ sung mapping. Đây là kênh có retry phía nguồn, khác với một partition Kafka bị chặn.

## 2.4 Trade-off & so sánh

Trục đánh đổi chính khi chọn quan hệ ở biên là **chi phí dịch ban đầu** với **chi phí thay đổi về sau** (maintainability) và **mức phối hợp giữa team** (scalability của tổ chức).

| Quan hệ ở biên | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Conformist | Downstream dùng nguyên schema upstream | Upstream ổn định, generic, downstream không có model riêng đáng bảo vệ | Upstream thay đổi thường xuyên hoặc model upstream lạ với downstream | Thấp lúc đầu, cao dần theo số thay đổi upstream |
| ACL phía downstream | Lớp dịch riêng ở consumer | Downstream là core, cần bảo vệ model; upstream ngoài tầm kiểm soát | Nhiều consumer cùng viết lại một lớp dịch giống nhau | Trung bình: mỗi consumer một lớp dịch |
| Open Host Service + Published Language | Upstream công bố integration event chuẩn hoá | Nhiều consumer, upstream có team đủ lực duy trì hợp đồng | Chỉ có một consumer: chi phí chuẩn hoá không đáng | Trung bình–cao: registry, versioning, deprecation |
| Shared Kernel | Chia sẻ thư viện model/event | Hai context do cùng một team sở hữu, release cùng nhau | Team khác nhau: mọi thay đổi thành đàm phán; coupling qua code | Thấp về hạ tầng, cao về phối hợp |
| Partnership | Hai team cùng tiến hoá schema | Hai team cùng mục tiêu ngắn hạn, giao tiếp chặt | Mục tiêu tách nhau: quan hệ thoái hoá thành Conformist ngầm | Phụ thuộc vào văn hoá team |

**Khuyến nghị**: với event, mặc định là Open Host Service + Published Language ở upstream, kết hợp ACL ở downstream là core, hoặc ở downstream phụ thuộc vào một upstream có thể bị thay thế. Tránh Shared Kernel cho schema event giữa các team khác nhau, vì một thư viện event dùng chung biến mỗi thay đổi schema thành thay đổi dependency đồng bộ cho mọi service — chương 15 bàn về anti-pattern "shared event library". Điều sẽ làm tôi đổi ý: nếu chỉ có một consumer và hai team ngồi cạnh nhau, Partnership với schema đơn giản rẻ hơn nhiều so với dựng registry.

## 2.5 Best practices

- **Vẽ context map trước khi định nghĩa schema event đầu tiên** → vì quan hệ giữa các context quyết định ai sở hữu schema và ai phải dịch; định nghĩa schema trước sẽ ngầm chọn Conformist cho mọi consumer → không áp dụng cho prototype vứt đi, nơi chi phí sai thấp.
- **Đặt ranh giới context theo ngôn ngữ trước, theo deploy sau** → vì ngôn ngữ chỉ đổi khi nghiệp vụ đổi, còn quyết định tách service đổi theo tải, cơ cấu team và chi phí hạ tầng — những thứ biến động nhanh hơn nhiều; đặt sai ranh giới ngôn ngữ thì mọi event vượt biên đều mang nghĩa lẫn lộn → không áp dụng khi ràng buộc vật lý là bắt buộc (dữ liệu phải nằm ở vùng pháp lý riêng), khi đó ranh giới deploy đi trước.
- **ACL phải lọc khái niệm, không chỉ đổi tên** → vì giá trị của ACL nằm ở việc ngăn khái niệm lạ vào model; đổi tên mà giữ nguyên khái niệm chỉ tạo thêm code → không áp dụng khi upstream là Published Language đã được thiết kế khớp với downstream.
- **Đầu tư domain event giàu ý nghĩa cho core subdomain, giữ event tối giản cho generic** → vì mô hình hoá tinh xảo chỉ hoàn vốn ở nơi doanh nghiệp cạnh tranh → không áp dụng khi một context generic là nguồn của event pháp lý (hoá đơn), nơi độ chính xác ngữ nghĩa là bắt buộc.

## 2.6 Lỗi thường gặp trong production

**Đổi model ở upstream làm vỡ consumer không ai biết tới.** Triệu chứng: sau một release của Ordering, Notification gửi sai nội dung, báo cáo doanh thu lệch. Nguyên nhân gốc: các consumer là Conformist ngầm — đọc thẳng domain event nội bộ của Ordering. Phát hiện: liệt kê consumer group đang đọc mỗi topic (chương 14, event catalog) và so với context map; consumer không có trong map là dấu hiệu. Khắc phục: tách integration event công khai khỏi domain event nội bộ (chương 6), và đưa consumer ẩn vào context map.

**Một "context" có hai ngôn ngữ.** Triệu chứng: cùng một service có hai field `status` và `kitchenStatus`, các event có tiền tố khác nhau, hai nhóm dev cãi nhau về nghĩa của "confirmed". Nguyên nhân gốc: ranh giới vẽ theo service chứ không theo ngôn ngữ. Phát hiện: trong EventStorming (chương 3), cùng một sticky note có hai nghĩa tuỳ người đọc. Khắc phục: tách context; nếu chưa tách được service thì tách module trước.

**ACL phình thành "context thứ ba".** Triệu chứng: lớp dịch có business rule riêng, state riêng, và trở thành nơi ai cũng sợ sửa. Nguyên nhân gốc: dồn logic nghiệp vụ của downstream vào lớp dịch thay vì vào model. Phát hiện: lớp ACL có repository hoặc gọi ra ngoài. Khắc phục: giữ ACL thuần dịch nghĩa (stateless khi có thể); logic nghiệp vụ trả về model của context.

## 2.7 Câu hỏi Senior/Architect

1. Hai team đề xuất dùng chung thư viện `common-events` chứa mọi class event. Bạn phản biện thế nào? — *Ý chính: Shared Kernel giữa team khác nhau; release đồng bộ; coupling qua code; Published Language + schema thay vì class.*
2. Bounded context và microservice có phải luôn 1-1? Cho ví dụ cả hai chiều. — *Ý chính: ranh giới ngôn ngữ vs deploy; một context nhiều service; nhiều context trong một modular monolith.*
3. Khi tích hợp một nhà cung cấp thanh toán, bạn chọn Conformist hay ACL? Điều gì làm bạn đổi lựa chọn? — *Ý chính: generic subdomain; tần suất đổi nhà cung cấp; ACL lọc khái niệm; chi phí.*
4. Ai nên sở hữu schema của event mà năm context khác đọc? — *Ý chính: upstream với OHS + PL; consumer có tiếng nói qua Customer/Supplier hoặc contract test; registry.*
5. Làm sao biết ranh giới context hiện tại đã sai? — *Ý chính: một thuật ngữ hai nghĩa trong context; thay đổi luôn chạm nhiều context cùng lúc; event phải mang field của context khác.*
6. Context map phản ánh luồng dữ liệu hay quan hệ team? Vì sao điều đó quan trọng với thiết kế event? — *Ý chính: quyền lực upstream/downstream; Conway; ai có quyền đòi schema thay đổi.*

## Nguồn tham khảo

- [Evans 2015] Eric Evans, *Domain-Driven Design Reference*, 2015 (CC BY 4.0). https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf — truy cập 2026-10-08.
- [DDD Crew] DDD Crew, "Context Mapping". https://github.com/ddd-crew/context-mapping — truy cập 2026-10-08.
- [Khononov 2021] Vlad Khononov, *Learning Domain-Driven Design*, O'Reilly, 10/2021. https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ — truy cập 2026-10-08.
