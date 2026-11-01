---
title: "Khi pattern gây hại"
chapter: 11
status: final
updated: 2026-09-23
---

# 11. Khi pattern gây hại

> **Tóm tắt** — Các chương trước phân tích khi nào mỗi pattern đáng giá. Chương này đi theo chiều ngược lại: làm sao nhận ra một pattern đang gây hại, và gỡ nó ra thế nào mà không phá hệ thống. Chương phân biệt [over-engineering](./appendix-a-glossary.md#over-engineering) với thiết kế hợp lý cho thay đổi, đọc lại [YAGNI](./appendix-a-glossary.md#yagni) theo đúng phạm vi của nó, và đi qua các bước [refactoring](./appendix-a-glossary.md#refactoring) để gỡ indirection thừa. Sau chương này, bạn có tiêu chí cụ thể để đề xuất xóa một lớp trừu tượng, và một quy trình để làm việc đó an toàn.
>
> **Tiền đề** — [Chương 1](./01-forces-and-indirection.md) (lực, trục thay đổi, cái giá của indirection); các chương 2–10 cho từng pattern cụ thể.
>
> **Câu hỏi chương này trả lời**
> - Những dấu hiệu cụ thể nào cho thấy một pattern không trả được nợ indirection của nó?
> - YAGNI phản đối cái gì, và không phản đối cái gì?
> - Gỡ một lớp trừu tượng đã tồn tại nhiều năm thế nào cho an toàn?

**Luận điểm của chương**: pattern thừa gây hại lâu dài hơn pattern thiếu: thiếu thì refactor thêm vào được, thừa thì hiếm ai dám gỡ.

## 11.1 Khái niệm & bài toán gốc

Luận điểm của chương dựa trên một sự bất đối xứng. Khi *thiếu* một pattern, cơn đau hiện ra rõ ràng và lặp lại: mỗi lần thêm khuyến mãi lại phải sửa cùng một chuỗi `if`. Cơn đau đó có một điểm kích hoạt để người ta refactor. Khi *thừa* một pattern, cơn đau bị rải mỏng: mỗi người đọc code mất thêm vài phút, mỗi lần debug phải nhảy thêm vài tầng, và không lúc nào cơn đau đủ lớn để ai đó đứng ra xử lý. Sự bất đối xứng này đúng với code nằm trong quyền sửa của team và có test. Ở API public hay schema dữ liệu, việc thêm pattern sau buộc người khác đổi theo, nên chiều bất đối xứng đảo lại (11.2.5).

Việc gỡ bỏ còn khó hơn vì chính bản chất của indirection. Indirection giấu việc ai phụ thuộc vào ai (1.2.4). Muốn xóa một interface, bạn phải chứng minh không có implementation nào ẩn ở đâu đó, không có cấu hình nào nối nó bằng tên, không có module nào khác dùng nó qua reflection. Chi phí chứng minh cao, trong khi lợi ích mỗi ngày thì nhỏ và khó đo. Kết quả là indirection thừa có xu hướng tồn tại mãi. Chương này đưa ra tiêu chí để phát hiện nó, và quy trình để giảm chi phí chứng minh khi gỡ.

## 11.2 Cơ chế hoạt động

### 11.2.1 Dấu hiệu indirection không trả được nợ

Theo chương 1, một indirection trả được nợ khi có một trục thay đổi thật mà nó cô lập. Các dấu hiệu dưới đây đều là những cách khác nhau cho thấy trục đó không tồn tại:

| Dấu hiệu | Vì sao là dấu hiệu | Cách kiểm |
|---|---|---|
| Interface có đúng một implementation trong nhiều năm, không dùng làm test double, không phải ranh giới module | Trục thay đổi được dự đoán chưa bao giờ xuất hiện | Đếm implementation; xem lịch sử tạo file |
| Factory chỉ trả về một class duy nhất | Không có quyết định "tạo cái gì" nào để giấu | Đọc thân factory |
| Hierarchy nhiều tầng trừu tượng (`AbstractBaseXxxHandler<T>`) mà mỗi tầng chỉ có một subclass | Inheritance dùng để "tái dùng" thay vì mô hình hóa biến thể | Vẽ cây class |
| Một feature nhỏ phải chạm vào năm–sáu tầng | Mỗi tầng là một lần dịch không mang thông tin | Đếm file trong PR cho feature đơn giản |
| Tên class ghép từ tên pattern (`StrategyFactoryProvider`) | Cấu trúc được đặt tên theo hình dạng, không theo vai trò domain | Đọc tên |
| Cấu hình cho thứ chưa từng được cấu hình khác đi | Tính linh hoạt không ai dùng, nhưng vẫn phải test và tài liệu hóa | Lịch sử thay đổi của file cấu hình |

Không dấu hiệu nào tự nó là bằng chứng. Một interface một implementation ở ranh giới module (chương 3) hay ở ranh giới với bên thứ ba (chương 7) là đúng. Dấu hiệu chỉ là lý do để đặt câu hỏi "trục thay đổi ở đây là gì".

### 11.2.2 YAGNI: đúng phạm vi

YAGNI ("You Aren't Gonna Need It") là một nguyên tắc của cộng đồng Extreme Programming. Martin Fowler kể rằng câu này xuất phát từ Kent Beck trong dự án C3 (hệ thống tính lương của Chrysler, dự án XP đầu tiên). Wikipedia gắn nó với nhóm sáng lập XP rộng hơn, trong đó có Ron Jeffries, nên không nên gán nó cho riêng một người. Điều quan trọng hơn là phạm vi của nó. Trong bài viết năm 2015, Fowler phân biệt *presumptive feature*, tức tính năng dựng trước cho một nhu cầu giả định, với các *enabling practice* giữ cho code dễ thay đổi, như refactoring, test tự động, continuous delivery. YAGNI phản đối loại thứ nhất. Nó không phản đối loại thứ hai, và thực ra chính loại thứ hai làm cho YAGNI an toàn để áp dụng.

Đọc theo ngôn ngữ của bộ tài liệu này: dựng một interface cho trục thay đổi chưa xuất hiện là presumptive feature. Giữ code đủ test để khi trục đó xuất hiện thì tách interface trong một buổi chiều là enabling practice. YAGNI không nói "đừng thiết kế", mà nói "đừng trả trước cho linh hoạt, hãy giữ cho việc trả sau luôn rẻ".

### 11.2.3 Các anti-pattern sinh ra từ pattern

Nhiều anti-pattern phổ biến là pattern hợp lệ bị đẩy quá ranh giới của nó:

- **God object**: Facade (7.2.3) hoặc Mediator (10.2.3) hút dần quy tắc nghiệp vụ của các module mà nó điều phối, cho đến khi mọi thay đổi đều đi qua nó.
- **Singleton như biến toàn cục**: lời hứa "truy cập toàn cục" của Singleton (4.2.5) biến thành cách để mọi class lấy mọi thứ mà không khai báo dependency.
- **Abstraction thiếu máu** (anemic abstraction): interface sao chép nguyên danh sách method public của class duy nhất implement nó. Nó không giấu quyết định nào (1.5), chỉ nhân đôi số file, trừ khi interface nằm ở ranh giới module và thuộc về phía gọi (DIP, chương 3): khi đó thứ nó giấu là hướng phụ thuộc, không phải danh sách method.
- **Inheritance để tái dùng**: `BaseController`, `BaseService` gom tiện ích chung vào class cha. Mọi class con coupled với mọi thay đổi của class cha (2.2.3), dù chỉ dùng một phần nhỏ.

### 11.2.4 Refactor về phía pattern, và ra khỏi pattern

Joshua Kerievsky, trong *Refactoring to Patterns* (2004), lập luận rằng pattern nên đạt được dần qua chuỗi refactoring nhỏ và an toàn trên code đang chạy, thay vì được thiết kế trước. Ông cũng coi chiều ngược lại là hợp lệ: refactor *ra khỏi* một pattern khi nó hóa ra là chi phí không cần thiết. Pattern trong cách nhìn này không phải đích đến, mà là một trạng thái code có thể đi vào rồi đi ra theo lực thay đổi.

Catalog refactoring đi kèm ấn bản thứ hai của cuốn *Refactoring* của Fowler có tên cho các bước gỡ thường dùng:

| Refactoring | Gỡ cái gì |
|---|---|
| Inline Class | Class trung gian không có trách nhiệm riêng |
| Collapse Hierarchy | Class cha và class con không còn khác nhau đủ để tách |
| Replace Superclass with Delegate | Inheritance dùng để tái dùng code, thay bằng composition |
| Replace Subclass with Delegate | Biến thể qua subclass, thay bằng object được truyền vào (hướng tới Strategy) |
| Replace Conditional with Polymorphism | (chiều ngược lại) chuỗi điều kiện thành dispatch khi trục thay đổi đã rõ |

Hai refactoring "with Delegate" là bổ sung của ấn bản thứ hai, nên cả hai hướng thay inheritance bằng composition đều có tên chính thức trong catalog.

### 11.2.5 Hai phe

Có hai phe thật sự bất đồng. Phe **thiết kế trước** lập luận rằng một số quyết định cấu trúc rất đắt để đổi sau: API public, định dạng dữ liệu lưu trữ, ranh giới giữa các team. Những quyết định đó nên được thiết kế với pattern từ đầu. Phe **refactor dần** (Kerievsky, cộng đồng XP) lập luận rằng dự đoán thay đổi thường sai, và chi phí của indirection đoán sai (1.2.4) lớn hơn chi phí refactor muộn, *nếu* có test tốt.

Quan điểm của tôi là hai phe đúng ở hai vùng khác nhau, và ranh giới giữa hai vùng là **chi phí đổi sau**. Ở những chỗ đổi sau buộc người khác đổi theo (API public, schema dữ liệu, giao tiếp giữa các service), tôi thiết kế trước. Ở mọi chỗ khác, code nằm trong quyền sửa của team và có test, tôi refactor dần. Phần lớn over-engineering tôi gặp đến từ việc áp tư duy "thiết kế trước" của vùng thứ nhất vào code nội bộ của vùng thứ hai.

## 11.3 Ví dụ thực tế

Bối cảnh: module gửi thông báo trong một hệ thống năm tuổi. Nó được dựng từ ngày đầu với ý định "sau này sẽ có nhiều kênh". Sau năm năm, chỉ có một kênh là email. Thêm một loại email mới mất trung bình hai ngày vì phải chạm vào sáu file. Người mới cần gần một tuần để hiểu luồng. Module có test tích hợp phủ các loại email đang dùng.

Cấu trúc trước khi gỡ (rút gọn):

```java
public interface NotificationHandler<T extends NotificationPayload> {
    boolean supports(Class<?> payloadType);
    void handle(T payload);
}

public abstract class AbstractNotificationHandler<T extends NotificationPayload>
        implements NotificationHandler<T> {
    protected final NotificationTemplateResolver templates;
    protected final NotificationChannelProvider channels;
    // ... 120 dòng tiện ích dùng chung, gọi các hook bên dưới
    protected abstract String templateName();
    protected abstract Map<String, Object> model(T payload);
}

public final class NotificationHandlerRegistry {           // Service Locator nội bộ
    private final List<NotificationHandler<?>> handlers;
    // tìm handler bằng supports(), ép kiểu, gọi handle()
}

public interface NotificationChannelProvider {             // một implementation duy nhất: email
    NotificationChannel channelFor(NotificationPayload payload);
}
```

Quy trình gỡ, mỗi bước là một PR riêng, test chạy xanh sau mỗi bước:

1. **Xác nhận không có trục thay đổi.** Lịch sử 5 năm: `NotificationChannelProvider` có đúng một implementation và chưa từng đổi; mọi thay đổi là thêm loại email.
2. **Inline Class** cho `NotificationChannelProvider`: gọi thẳng `EmailSender`.
3. **Replace Superclass with Delegate** cho `AbstractNotificationHandler`: phần tiện ích chung thành một class `EmailRenderer` được inject.
4. **Thay registry bằng switch exhaustive** trên sealed interface các loại thông báo (2.2.6). Sau bước 3, mỗi subclass handler chỉ còn `templateName()` và `model()`; hai method này trở thành một nhánh switch, rồi các subclass và `NotificationHandlerRegistry` bị xóa cùng nhau. Thêm loại mới giờ là lỗi compile ở đúng một chỗ.

Cấu trúc sau khi gỡ:

```java
// Mỗi type public nằm ở file riêng, cùng package
public sealed interface Notification permits OrderConfirmed, PasswordReset, InvoiceIssued {}
public record OrderConfirmed(OrderId orderId, String customerEmail) implements Notification {}
public record PasswordReset(String email, String resetLink) implements Notification {}
public record InvoiceIssued(InvoiceId invoiceId, String customerEmail) implements Notification {}

public final class Notifications {                 // final ổn: bean này không có advice AOP (chương 6)
    private final EmailRenderer renderer;
    private final EmailSender sender;

    public Notifications(EmailRenderer renderer, EmailSender sender) {
        this.renderer = renderer;
        this.sender = sender;
    }

    public void send(Notification notification) {
        Email email = switch (notification) {
            case OrderConfirmed n -> renderer.render("order-confirmed", n.customerEmail(), Map.of("orderId", n.orderId()));
            case PasswordReset n  -> renderer.render("password-reset", n.email(), Map.of("link", n.resetLink()));
            case InvoiceIssued n  -> renderer.render("invoice-issued", n.customerEmail(), Map.of("invoiceId", n.invoiceId()));
        };
        sender.send(email);
    }
}
```

Kết quả đo được sau khi gỡ: thêm một loại email chạm vào ba chỗ trong code (record mới, mệnh đề `permits` của `Notification`, và một nhánh switch), cộng file template như trước, thay vì sáu file. Compiler chỉ ra nhánh còn thiếu. Nếu một ngày kênh SMS thực sự xuất hiện, cấu trúc Bridge ở 7.3 có thể được dựng lại từ đây trong một PR, với hình dạng suy ra từ hai kênh thật thay vì một kênh tưởng tượng.

## 11.4 Trade-off & so sánh

| Hành động | Khi nào thắng | Khi nào thua | Rủi ro | Điều kiện tiên quyết |
|---|---|---|---|---|
| Giữ nguyên pattern | Trục thay đổi thật đang được dùng; ranh giới public hoặc bên thứ ba | Không có trục; chi phí đọc tích lũy mỗi ngày | Không có rủi ro trước mắt; chi phí ngầm tăng dần | — |
| Inline (xóa tầng trung gian) | Tầng không mang quyết định nào; một implementation | Tầng là ranh giới module hoặc được module khác dùng | Implementation ẩn (cấu hình, reflection) bị vỡ | Test tích hợp; tìm mọi chỗ tham chiếu kể cả theo tên |
| Replace Superclass/Subclass with Delegate | Inheritance dùng để tái dùng; biến thể cần đổi lúc runtime | Class cha là khung framework bắt buộc | Thay đổi thứ tự gọi hook làm đổi hành vi | Test cho từng subclass qua khung thật |
| Thay registry/locator bằng switch trên sealed type | Tập case đóng, do team sở hữu | Case do module khác đóng góp (plugin) | Mất khả năng mở rộng từ bên ngoài | Xác nhận không có module ngoài nào đăng ký |
| Viết lại toàn bộ | Module nhỏ, hành vi đã được đặc tả đầy đủ bằng test, và không còn ai hiểu code cũ | Hầu hết mọi trường hợp còn lại | Mất hành vi ngầm mà không test nào phủ | — |

**Khuyến nghị (quan điểm cá nhân)**: gỡ từng tầng một, mỗi tầng một PR, bắt đầu từ tầng ít bị tham chiếu nhất, vì tầng đó có chi phí chứng minh an toàn thấp nhất và phạm vi ảnh hưởng nhỏ nhất. PR đầu tiên vì thế cũng là lần kiểm tra xem bộ test tích hợp có thật sự bắt được hồi quy hay không, trước khi động vào tầng lớn. Tôi không gỡ indirection trong code không có test tích hợp. Trong trường hợp đó, việc đầu tiên là viết test cho hành vi hiện tại, kể cả hành vi trông như bug, rồi mới gỡ. Tôi không bao giờ chọn "viết lại toàn bộ" cho một module đang chạy production, vì hành vi ngầm mà indirection giấu đi chính là thứ bản viết lại sẽ đánh mất.

## 11.5 Best practices

**Đòi hỏi mỗi indirection mới phải nêu được trục thay đổi nó phục vụ.** Một dòng trong mô tả PR ("interface này tồn tại vì có hai cổng thanh toán và sắp có cái thứ ba") đủ để reviewer đánh giá (1.1.2). Ngoại lệ: ranh giới với bên thứ ba (chương 7). Ở đó trục thay đổi là "nhà cung cấp và API của họ đổi ngoài ý muốn của ta", luôn có sẵn nên không cần chứng minh riêng.

**Viết test cho hành vi hiện tại trước khi gỡ bất kỳ tầng nào.** Gỡ indirection là refactoring, nghĩa là không đổi hành vi, và chỉ test mới chứng minh được điều đó. Ngoại lệ: không có, vì chỉ test mới phát hiện được hành vi ngầm mà indirection giấu đi (11.6), và IDE không thấy được hành vi đó.

**Tìm tham chiếu theo tên, không chỉ theo kiểu.** Container, file cấu hình, reflection và serialization có thể tham chiếu class bằng chuỗi, và IDE không thấy các tham chiếu đó. Ngoại lệ: thư viện thuần Java không dùng DI container, reflection hay serialization theo tên; ở đó tìm theo kiểu bằng IDE là đủ. Với ứng dụng Spring thì không có ngoại lệ.

**Giữ cho việc thêm pattern sau này luôn rẻ.** Test tốt và module có cohesion cao là những enabling practice làm cho YAGNI an toàn (11.2.2). Ngoại lệ: code spike hoặc prototype có hạn sử dụng rõ ràng, vì code đó sẽ bị xóa chứ không bị refactor.

**Thiết kế trước ở nơi đổi sau buộc người khác đổi theo.** API public, schema dữ liệu và giao tiếp giữa các service là vùng mà chi phí đổi sau vượt chi phí đoán sai (11.2.5). Ngoại lệ: API nội bộ mà mọi client do cùng team sở hữu và deploy cùng nhau.

## 11.6 Lỗi thường gặp trong production

**Bug trong abstraction chung lan ra mọi nơi.** *Triệu chứng*: một thay đổi nhỏ trong `AbstractNotificationHandler` làm hỏng hàng chục loại thông báo cùng lúc. *Nguyên nhân gốc*: inheritance để tái dùng, nên mọi class con coupled với cài đặt của class cha. *Phát hiện*: số class con của các class `Abstract*`/`Base*`; sự cố có phạm vi ảnh hưởng (blast radius) lớn bất thường so với thay đổi. *Khắc phục*: Replace Superclass with Delegate.

**Người mới mất nhiều ngày để hiểu một luồng đơn giản.** *Triệu chứng*: thời gian onboarding kéo dài; câu hỏi "code thực sự chạy ở đâu" lặp lại. *Nguyên nhân gốc*: luồng đi qua nhiều tầng không mang quyết định, và các tầng được nối bằng registry hoặc cấu hình. *Phát hiện*: số frame trong stack trace của một request đơn giản; số file phải mở để theo một luồng. *Khắc phục*: inline các tầng không mang quyết định (11.3).

**Gỡ indirection làm vỡ thứ không ai biết.** *Triệu chứng*: sau khi xóa một interface "không dùng", một job chạy hàng tháng thất bại vì không tìm thấy bean. *Nguyên nhân gốc*: job tham chiếu bean qua tên trong cấu hình, và IDE không thấy tham chiếu đó. *Phát hiện*: tìm chuỗi tên class và tên bean trong cấu hình, script, template; chạy toàn bộ test tích hợp và smoke test của job theo lịch. *Khắc phục*: khôi phục, thêm test cho job đó, rồi gỡ lại.

**God object chặn cả team.** *Triệu chứng*: conflict merge liên tục ở một class; PR nào cũng cần review của cùng một người. *Nguyên nhân gốc*: Facade hoặc Mediator đã hút quy tắc của nhiều module. *Phát hiện*: file thay đổi nhiều nhất trong `git log` (1.5); số dependency trong constructor. *Khắc phục*: chuyển từng quy tắc về module sở hữu nó, để lại một lớp điều phối mỏng.

## 11.7 Câu hỏi Senior/Architect

1. **Vì sao pattern thừa khó gỡ hơn pattern thiếu?** — Bất đối xứng của cơn đau; indirection giấu dependency; chi phí chứng minh an toàn khi xóa.
2. **YAGNI phản đối gì và không phản đối gì?** — Presumptive feature vs enabling practice; test và refactoring là điều kiện để YAGNI an toàn.
3. **Nêu ba dấu hiệu over-engineering, và một trường hợp mỗi dấu hiệu là sai.** — Interface một implementation (trừ ranh giới), factory một sản phẩm, hierarchy mỗi tầng một con.
4. **Bạn gỡ một lớp trừu tượng 5 năm tuổi thế nào?** — Xác nhận không có trục; test trước; từng tầng một PR; tìm tham chiếu theo tên; các refactoring có tên.
5. **"Thiết kế trước" và "refactor dần": bạn đứng ở đâu?** — Theo chi phí đổi sau; API public/schema so với code nội bộ có test.
6. **Kerievsky nói gì về việc refactor ra khỏi pattern?** — Hai chiều đều hợp lệ; pattern là trạng thái, không phải đích đến.
7. **Làm sao ngăn over-engineering ngay từ review?** — Mỗi indirection nêu trục thay đổi; ngoại lệ ranh giới bên thứ ba.

## Nguồn tham khảo

- Kerievsky — *Refactoring to Patterns*, Addison-Wesley, 2004. https://www.industriallogic.com/papers/rtp015.pdf (truy cập 2026-09-23)
- Fowler — Refactoring catalog (2nd ed.). https://refactoring.com/catalog/ (truy cập 2026-09-23)
- Fowler — "Yagni", 2015. https://martinfowler.com/bliki/Yagni.html (truy cập 2026-09-23)
- Wikipedia — You aren't gonna need it. https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it (truy cập 2026-09-23)
