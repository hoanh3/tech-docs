---
title: "Case study: để pattern tự xuất hiện"
chapter: 12
status: final
updated: 2026-09-23
---

# 12. Case study: để pattern tự xuất hiện

> **Tóm tắt** — Chương này đi theo một hệ thống tính giá và thông báo đơn hàng từ phiên bản đơn giản nhất qua bảy yêu cầu thay đổi, và tại mỗi bước hỏi cùng bốn câu: trục nào vừa thay đổi, trục đó đã có bao nhiêu implementation thật, cơ chế rẻ nhất để cô lập nó là gì, và cái giá là gì. Pattern chỉ xuất hiện khi bốn câu trả lời đòi hỏi nó. Ít nhất một bước kết luận rằng quyết định đúng là *không* dùng pattern. Chương không giới thiệu pattern mới và không giải thích lại cơ chế; mỗi bước link về chương sở hữu pattern đó. Sau chương này, bạn có một quy trình lặp lại được để tự suy ra pattern từ yêu cầu, thay vì chọn pattern từ trí nhớ.
>
> **Tiền đề** — [Chương 1](./01-forces-and-indirection.md) đến [Chương 11](./11-when-patterns-hurt.md).
>
> **Câu hỏi chương này trả lời**
> - Dưới áp lực yêu cầu thật, pattern xuất hiện ở bước nào và vì lực nào?
> - Làm sao nhận ra một yêu cầu *nghe như* cần pattern nhưng thực ra không?
> - Thứ tự các quyết định ảnh hưởng tới chi phí của các bước sau thế nào?

**Luận điểm của chương**: nếu thiết kế theo lực thay đổi thật, pattern xuất hiện muộn hơn và ít hơn người ta tưởng.

## 12.1 Khái niệm & bài toán gốc

Các chương 4–10 trình bày pattern theo từng cụm câu hỏi thiết kế. Cách trình bày đó có một rủi ro: người đọc nhớ được "Strategy dùng khi thuật toán thay đổi", nhưng trong code thật, không ai báo trước rằng thuật toán sẽ thay đổi. Yêu cầu đến từng cái một, mỗi cái trông như một thay đổi nhỏ, và thiết kế trôi dần qua hàng chục quyết định nhỏ.

Chương này mô phỏng đúng quá trình đó. Hệ thống là service tính giá và gửi thông báo của một sàn thương mại điện tử cỡ vừa, cùng bối cảnh với ví dụ ở chương 1: khoảng 40 nghìn đơn/ngày, team 6 người. Case study dựng lại cùng bối cảnh đó, nhưng áp quy trình sớm hơn so với lịch sử ở 1.3, nơi team để chuỗi `if` tới sáu nhánh. Yêu cầu được đưa ra theo thứ tự thời gian, và mỗi bước chỉ biết những gì đã xảy ra trước nó.

## 12.2 Cơ chế hoạt động

### 12.2.1 Bốn câu hỏi cho mỗi yêu cầu

Mỗi bước trong 12.3 áp dụng cùng một quy trình, rút ra từ các chương trước:

1. **Trục nào vừa thay đổi?** Gọi tên chiều thay đổi bằng ngôn ngữ domain ("loại khuyến mãi", "thị trường"), không bằng tên pattern (1.1.2).
2. **Trục đã có bao nhiêu implementation thật, và ai kiểm soát nó?** Một implementation thì viết thẳng. Hai implementation thật cho cùng một trục thì có hai điểm dữ liệu để suy ra hình dạng (1.4). Nếu trục do bên thứ ba kiểm soát, nó được coi là có thật ngay từ lần đầu (7.4).
3. **Cơ chế rẻ nhất nào cô lập được trục đó?** Theo thứ tự ở 2.4: lambda → sealed + switch → interface mở → inheritance.
4. **Cái giá là gì, và ai trả?** Chi phí đọc, chi phí debug, và coupling ẩn mới được tạo ra (1.2.1, 10.2.2).

### 12.2.2 Nhật ký quyết định

Mỗi bước kết thúc bằng một dòng nhật ký: *quyết định — vì — cái giá*. Nhật ký này cho phép kiểm tra lại một quyết định khi lực thay đổi, và chính nó là tài liệu mà chương 11 cần khi ai đó muốn gỡ một pattern sau này.

## 12.3 Ví dụ thực tế

### 12.3.1 Bước 0 — phiên bản đơn giản nhất

Yêu cầu ban đầu: giảm giá theo phần trăm, cộng VAT, gửi email xác nhận sau khi đặt hàng. `PricingService` là phiên bản v1 ở 1.3, tính thẳng; `PlaceOrderService` gọi thẳng mailer ở cuối method, như phương án đầu tiên ở 10.1.

Không có trục thay đổi nào được quan sát, nên không có indirection nào. Interface duy nhất là `OrderRepository`, vì nó nằm ở ranh giới với hạ tầng và cần thay được trong test (3.2.1).

*Nhật ký: viết thẳng — chưa có trục thay đổi — không có giá nào ngoài việc sẽ phải refactor sau.*

### 12.3.2 Bước 1 — loại khuyến mãi thứ hai, rồi thứ ba

Tháng thứ hai, marketing thêm "mua 2 tặng 1". Lúc này trục "loại khuyến mãi" có hai implementation thật, đủ theo quy tắc ở 1.4, và cả hai đều cho thấy khuyến mãi cần đọc danh sách sản phẩm ("mua 2" đếm sản phẩm), không chỉ tổng tiền. Tháng thứ ba, "giảm cố định cho đơn đầu tiên" đến và chỉ cần thêm một cài đặt, xác nhận rằng hình dạng đã chọn là đúng.

Cơ chế rẻ nhất là một functional interface `DiscountPolicy` với các cài đặt dạng lambda, nối bằng một `Map` ở composition root. Đây là Strategy dạng tối giản (5.2.1, 2.2.5). Interface nhận cả `Order` vì dữ liệu từ hai khuyến mãi đầu cho thấy khuyến mãi cần đọc danh sách sản phẩm.

*Nhật ký: Strategy (lambda) — trục "loại khuyến mãi" đã có hai implementation thật — thêm một tầng gọi; `PricingService` không còn cho thấy trực tiếp khuyến mãi nào đang chạy.*

### 12.3.3 Bước 2 — marketing tự cấu hình điều kiện

Tháng thứ sáu, marketing không muốn chờ deploy cho mỗi khuyến mãi. Họ muốn tự cấu hình: "đơn từ 500.000 đồng VÀ (có sách HOẶC có từ 3 sản phẩm)". Trục thay đổi dịch chuyển: không còn là "loại khuyến mãi mới trong code" mà là "tổ hợp điều kiện do người không lập trình tạo ra".

Lambda không còn đủ, vì điều kiện phải được lưu, đọc lại, giải thích cho khách và kiểm tra khi lưu. Điều kiện cần là *dữ liệu*. Cấu trúc tự nhiên là một cây Composite bằng sealed interface + record, với mỗi phép toán là một hàm switch exhaustive (9.3). Ngay từ yêu cầu này đã có ba phép toán (đánh giá, giải thích cho khách, kiểm tra khi lưu) trên chỉ năm loại điều kiện, nên dữ liệu có sẵn đã cho thấy trục phép toán là trục thay đổi chính, không phải dự đoán. Sealed + switch khiến thêm phép toán chỉ cần một hàm mới (2.4, 9.3).

```java
// Chỉ phần mới so với bước 1: DiscountPolicy giờ được dựng từ dữ liệu
public record ConfiguredPromotion(String code, Condition condition, DiscountRule rule) {}

DiscountPolicy fromConfig(ConfiguredPromotion p) {
    return order -> Conditions.matches(p.condition(), order.cart()) ? p.rule().discountCents(order) : 0;
}
```

Strategy của bước 1 không bị bỏ đi, mà trở thành *đầu ra* của cấu hình. Đây là lý do nên chọn cơ chế đơn giản trước: lambda nằm gọn bên trong cấu trúc mới mà không phải gỡ gì.

*Nhật ký: Composite (sealed + record) — điều kiện phải là dữ liệu lưu được, người không lập trình tạo ra — cần validate độ sâu và chu trình (9.6); thêm loại điều kiện phải sửa mọi phép toán.*

### 12.3.4 Bước 3 — thị trường thứ hai trên cùng deployment

Năm thứ hai, công ty mở thị trường Thái Lan, và quyết định vận hành chạy cả hai thị trường trên cùng một deployment. Thuế, cổng thanh toán và phí vận chuyển đều khác nhau theo thị trường, và phải *đi cùng nhau*: trộn thuế Thái với cổng thanh toán Việt là lỗi.

Nếu mỗi thị trường là một deployment riêng, profile của container là đủ và không cần pattern nào (4.2.3). Nhưng lựa chọn ở đây xảy ra theo từng request, nên Abstract Factory `MarketServices` có lý do tồn tại: nó biến "đi cùng nhau" thành một kiểu (4.3).

*Nhật ký: Abstract Factory — họ object chọn lúc runtime theo request, phải nhất quán — một khái niệm mới; nếu sau này tách deployment theo thị trường thì gỡ về profile.*

### 12.3.5 Bước 4 — cổng thanh toán của đối tác

Cổng thanh toán Thái Lan đến kèm một SDK của đối tác, phát hành mỗi quý. Đây là trục do bên thứ ba kiểm soát, nên nó được coi là có thật ngay từ lần đầu (12.2.1, câu 2). Adapter được dựng ngay, dù mới có một đối tác cho thị trường này. Nó dịch kiểu, đơn vị và phân loại lỗi tạm thời với lỗi từ chối (7.3).

*Nhật ký: Adapter — trục do đối tác kiểm soát — một class mỗi tích hợp; contract test với sandbox.*

### 12.3.6 Bước 5 — nhiều phản ứng sau khi đặt hàng

Trong năm thứ hai, hai việc xảy ra song song. Loại thông báo tăng từ một lên bốn (xác nhận đơn, thanh toán thất bại, hoàn tiền, báo giao hàng), nên hàm gửi thông báo có bốn nhánh. Và lần lượt xuất hiện ba yêu cầu phản ứng khi đặt hàng: cộng điểm thành viên, báo kho giữ hàng, gửi dữ liệu cho analytics. `PlaceOrderService` bắt đầu import module loyalty, module kho và module analytics. Theo chương 10, import ngược chiều tự nó chưa đủ lý do để chuyển sang sự kiện, vì DIP gỡ được import đó; câu hỏi quyết định là người phát có cần biết *từng* phản ứng tồn tại hay không.

Phiên bản đầu tiên dùng `@EventListener` cho mọi phản ứng, và gặp đúng bug ở 10.6: email được gửi cho đơn bị rollback. Phiên bản sửa chọn cơ chế theo yêu cầu khi lỗi của từng phản ứng (10.3). Cộng điểm là bất biến "có đơn thì có điểm", nên lỗi của nó phải làm hỏng đơn; người phát cần biết phản ứng này, nên nó là lời gọi trực tiếp qua một port do `ordering` sở hữu (DIP), không phải listener. Email và analytics là tác dụng ra bên ngoài, không được chạy khi rollback, và mất khi process chết là chấp nhận được, nên chạy `AFTER_COMMIT` + `@Async`. Giữ hàng không được mất, nên sự kiện `OrderPlaced` được ghi vào outbox cùng transaction và worker phía kho tự đọc; sự kiện mang id giống Command ở 5.3.

*Nhật ký: Observer (event bus trong process) + outbox cho phản ứng người phát không cần biết; lời gọi trực tiếp qua port cho bất biến — thứ tự và thời điểm trở thành coupling ẩn; mỗi listener phải khai báo phase có chủ đích.*

### 12.3.7 Bước 6 — "sau này sẽ có nhiều kênh thông báo"

Một buổi họp kế hoạch đưa ra ý tưởng: "sau này có thể gửi thông báo qua SMS, Zalo, push, nên hãy dựng một lớp trừu tượng kênh gửi ngay bây giờ". Chưa có kênh thứ hai nào trong roadmap có ngày cụ thể.

Áp bốn câu hỏi. Trục "kênh gửi" mới có một implementation (email). Nó do chính team kiểm soát, không phải bên thứ ba. Cơ chế rẻ nhất để chuẩn bị cho nó là *không làm gì*: `Notifications` hiện dùng switch trên sealed type bốn loại thông báo (11.3) và gọi thẳng `EmailSender`. Cái giá của việc dựng trước là toàn bộ chi phí đọc và debug của một tầng mà không ai dùng, cộng rủi ro đoán sai hình dạng. SMS có giới hạn độ dài, push có deep link, nên một interface đoán từ email gần như chắc chắn sai (1.2.4).

Quyết định: không dựng. Những gì được làm là giữ test tích hợp cho module thông báo đầy đủ, để khi kênh thứ hai thật sự đến, việc tách interface là một refactoring rẻ (11.2.2).

*Nhật ký: không dùng pattern — trục chưa từng thay đổi, team tự kiểm soát — rủi ro phải refactor sau, được giảm bằng test.*

### 12.3.8 Bước 7 — kênh thứ hai đến thật

Tám tháng sau, SMS được đưa vào để báo giao hàng. Lúc này có hai kênh thật với hai hình dạng thật. Điểm chung thật của email và SMS là "gửi một nội dung đã render cho một người nhận"; phần khác nhau (tiêu đề, giới hạn độ dài của SMS) được đẩy vào bước render theo từng kênh. Vì vậy `Channel` nhận một `RenderedMessage` do renderer của chính kênh đó tạo ra, chứ không nhận `subject`/`body` như một interface đoán từ email, và cũng khác bản rút gọn ở 7.3. Vì trục "loại thông báo" đã tăng từ một lên bốn ở bước 5, cả hai trục đều đã thay đổi, nên cấu trúc cuối cùng là Bridge như 7.2.4: hai trục, nối bằng composition. Việc tách mất một PR, vì module đã có test và không có tầng thừa nào phải gỡ trước.

*Nhật ký: Bridge — hai trục đều đã thay đổi, có hai implementation thật cho trục kênh — thêm một khái niệm; hình dạng interface suy ra từ hai kênh thật, nên phần khác nhau nằm trong renderer của từng kênh chứ không nằm trong interface.*

## 12.4 Trade-off & so sánh

Bảng tổng kết các quyết định, cùng phương án đã bị loại ở mỗi bước và lý do:

| Bước | Quyết định | Phương án bị loại | Vì sao loại |
|---|---|---|---|
| 0 | Viết thẳng | Interface `DiscountPolicy` từ đầu | Chưa có trục; hình dạng sẽ phải đoán |
| 1 | Strategy dạng lambda | Class Strategy + Factory | Mỗi khuyến mãi là một thao tác, không trạng thái |
| 2 | Composite (sealed + record) | Visitor | Cây do team sở hữu; switch exhaustive cho cùng bảo đảm với ít cấu trúc hơn |
| 3 | Abstract Factory | Profile của container | Lựa chọn theo request, không theo deployment |
| 4 | Adapter ngay lần đầu | Gọi thẳng SDK, chờ đối tác thứ hai | Trục do đối tác kiểm soát, chắc chắn có thật |
| 5 | Lời gọi qua port cho bất biến; event bus + outbox cho phần còn lại | `@EventListener` cho mọi thứ | Bất biến cần người phát biết; tác dụng bên ngoài chạy cả khi rollback; giữ hàng không được mất |
| 6 | Không dựng tầng kênh | Bridge/Strategy cho kênh gửi | Trục chưa từng đổi; hình dạng đoán từ email sẽ sai |
| 7 | Bridge | Giữ switch và thêm `if` cho SMS | Hai trục cùng thay đổi, N×M bắt đầu xuất hiện |

Có ba quan sát từ bảng. **Pattern xuất hiện muộn, và ít hơn phương án dựng trước**: bảy yêu cầu dẫn tới sáu pattern GoF (Strategy, Composite, Abstract Factory, Adapter, Observer, Bridge; lệnh và sự kiện trong outbox chỉ mượn hình dạng record của Command), nhưng không pattern nào được dựng trước khi trục của nó xuất hiện, trừ Adapter, nơi trục được đảm bảo từ bên ngoài. Một thiết kế dựng từ đầu theo kiểu "sẽ có nhiều khuyến mãi, nhiều thị trường, nhiều kênh" sẽ có thêm ít nhất tầng kênh từ ngày đầu và một Factory cho khuyến mãi, hai thứ mà bảng này đã loại. **Cơ chế đơn giản không bị bỏ đi mà được bọc lại**: lambda của bước 1 nằm bên trong cấu trúc của bước 2. **Quyết định "không" có giá trị cụ thể**: so với 11.3, nơi một tầng kênh dựng trước tồn tại năm năm với đúng một implementation và mỗi loại email mới chạm sáu file, bước 6 giữ cho việc thêm loại thông báo chỉ chạm vài chỗ, và bước 7 tách interface trong một PR.

**Khuyến nghị (quan điểm cá nhân)**: hãy giữ nhật ký quyết định ở dạng một dòng trong mô tả PR hoặc một ADR (Architecture Decision Record, một file ngắn ghi quyết định kiến trúc kèm bối cảnh). Nó chỉ là một dòng cho mỗi quyết định, và là thứ duy nhất cho phép người sau phân biệt một pattern đang phục vụ trục thật với một pattern còn sót lại từ một dự đoán sai.

## 12.5 Best practices

**Hỏi bốn câu ở 12.2.1 cho mọi yêu cầu có vẻ cần pattern.** Bốn câu buộc quyết định dựa trên trục thay đổi đã quan sát, không dựa trên hình dạng pattern đã học. Ngoại lệ: ở ranh giới public, câu 2 đổi đáp án; chi phí đổi sau do client trả, nên thiết kế trước là hợp lý (11.2.5).

**Chọn cơ chế đơn giản nhất đủ dùng ở mỗi bước.** Cơ chế đơn giản dễ được bọc lại bởi cơ chế phức tạp hơn ở bước sau, còn điều ngược lại thì hiếm khi đúng (12.4). Ngoại lệ: ranh giới với bên thứ ba và API public, nơi chi phí đổi sau do người khác trả (bước 4, 11.2.5); và khi case do module khác thêm vào, lúc đó interface mở thắng sealed (2.4).

**Ghi nhật ký quyết định kèm cái giá.** Cái giá được ghi lại là tiêu chí để gỡ pattern khi lực thay đổi (chương 11). Ngoại lệ: quyết định không tạo indirection mới (viết thẳng) không cần nhật ký riêng.

**Khi nói "không" với một pattern, đầu tư vào test thay thế.** Test là thứ giữ cho việc thêm pattern sau này rẻ (11.2.2). Ngoại lệ: code sắp bị gỡ hoặc thay thế, nơi không có "sau này" để giữ rẻ.

## 12.6 Lỗi thường gặp trong production

Đây là những lỗi đã thực sự xuất hiện trong quá trình tiến hóa ở 12.3, hoặc sẽ xuất hiện nếu một quyết định bị đảo ngược.

**Email gửi cho đơn bị rollback (bước 5, phiên bản đầu).** *Triệu chứng*: khách nhận email xác nhận cho đơn không tồn tại. *Nguyên nhân gốc*: listener đồng bộ chạy trước commit. *Phát hiện*: đối soát log email với bảng đơn. *Khắc phục*: `AFTER_COMMIT` (10.6).

**Cây điều kiện làm tràn stack (bước 2).** *Triệu chứng*: checkout lỗi cho một số giỏ hàng sau khi marketing nhập bộ điều kiện mới. *Nguyên nhân gốc*: cây lồng quá sâu, đánh giá đệ quy. *Phát hiện*: alert `StackOverflowError`. *Khắc phục*: validate độ sâu khi lưu (9.6).

**Trộn thuế giữa hai thị trường (nếu bỏ qua bước 3).** *Triệu chứng*: đơn Thái Lan tính VAT Việt Nam. *Nguyên nhân gốc*: các service theo thị trường được chọn riêng rẽ ở nhiều chỗ. *Phát hiện*: test end-to-end theo từng thị trường. *Khắc phục*: Abstract Factory (4.6).

**Interface kênh đoán sai (nếu bước 6 dựng trước).** *Triệu chứng*: khi SMS đến, interface `Channel` dựng từ email không có chỗ cho giới hạn độ dài và phải sửa cùng mọi implementation. *Nguyên nhân gốc*: hình dạng interface suy ra từ một implementation duy nhất. *Phát hiện*: commit sửa interface kéo theo sửa mọi implementation (1.6). *Khắc phục*: suy ra interface từ hai kênh thật, như bước 7.

## 12.7 Câu hỏi Senior/Architect

1. **Trong case study, vì sao Adapter được dựng ngay lần đầu, còn tầng kênh gửi thì không?** — Ai kiểm soát trục; bên thứ ba so với chính team; chi phí đoán sai.
2. **Vì sao lambda ở bước 1 không phải gỡ khi chuyển sang cấu hình ở bước 2?** — Cơ chế đơn giản được bọc bởi cơ chế mới; Strategy thành đầu ra của cấu hình.
3. **Nếu công ty tách deployment theo thị trường, quyết định nào đổi, và đổi thế nào?** — Abstract Factory → profile container; nhật ký cho biết lý do ban đầu.
4. **Bốn câu hỏi ở 12.2.1: câu nào hay bị bỏ qua nhất, và hậu quả là gì?** — Thường là câu 2 (số lần đã đổi) hoặc câu 4 (ai trả giá); hậu quả là indirection đoán trước.
5. **Viết nhật ký quyết định cho một pattern trong codebase của bạn. Nó có còn đúng không?** — Trục, số lần đổi, cái giá; tiêu chí gỡ theo chương 11.
6. **Khi nào quy trình "chờ lần thứ hai" là sai?** — API public, schema dữ liệu, trục do bên thứ ba kiểm soát.

## Nguồn tham khảo

Chương này không đưa thêm khẳng định cần nguồn mới. Hai nguồn dưới đây (đã dẫn ở 11.2.2 và 11.2.4) định hướng cách tiếp cận của chương:

- Kerievsky — *Refactoring to Patterns*, Addison-Wesley, 2004. https://www.industriallogic.com/papers/rtp015.pdf (truy cập 2026-09-23)
- Fowler — "Yagni", 2015. https://martinfowler.com/bliki/Yagni.html (truy cập 2026-09-23)
