---
title: "Hành vi theo trạng thái: State và state machine"
chapter: 8
status: final
updated: 2026-09-23
---

# 8. Hành vi theo trạng thái: State và state machine

> **Tóm tắt** — Đơn hàng, thanh toán, tài khoản đều có trạng thái, và hành vi hợp lệ phụ thuộc vào trạng thái hiện tại. Không thể giao một đơn đã hủy, không thể hoàn tiền một khoản chưa thu. Chương này so sánh bốn cách mã hóa quy tắc đó: `if/switch` trên một enum, State pattern của GoF, sealed type + switch exhaustive của Java 21, và transition table. Sau cùng là cách lưu trạng thái an toàn khi có nhiều request đồng thời. Sau chương này, bạn chọn được cách mã hóa [state machine](./appendix-a-glossary.md#state-machine) sao cho compiler bắt được [transition](./appendix-a-glossary.md#transition) bị quên, và database chặn được transition bị chạy song song.
>
> **Tiền đề** — [Chương 2](./02-language-mechanisms.md) (sealed type, exhaustiveness), [Chương 5](./05-varying-behavior.md) (Strategy).
>
> **Câu hỏi chương này trả lời**
> - Vì sao `if (status == PAID)` rải khắp codebase là nguồn bug, không chỉ là code xấu?
> - State pattern khác Strategy ở điểm nào, khi sơ đồ class giống hệt nhau?
> - Với Java 21, khi nào State pattern kiểu GoF vẫn thắng sealed type?

**Luận điểm của chương**: với Java 21, sealed type + switch exhaustive nên là mặc định thay cho State pattern kiểu GoF; State pattern chỉ thắng khi mỗi trạng thái mang nhiều hành vi dài hoặc dữ liệu thay đổi được suốt vòng đời.

## 8.1 Khái niệm & bài toán gốc

Cách mã hóa trạng thái đơn giản nhất là một cột `status` kiểu enum cùng các câu `if`. Vấn đề không nằm ở từng câu `if`, mà ở chỗ **quy tắc chuyển trạng thái không nằm ở đâu cả**. Service giao hàng kiểm tra `status == PAID` trước khi tạo vận đơn. Service hủy đơn kiểm tra `status != SHIPPED`. Service hoàn tiền kiểm tra `status == CANCELLED && paymentId != null`. Toàn bộ state machine chỉ tồn tại ở dạng ngầm, rải trên mười hai service, và không ai nhìn thấy nó trọn vẹn.

Có hai bài toán lồng nhau. Thứ nhất, *hành vi phụ thuộc trạng thái*: cùng một yêu cầu "hủy đơn" cần hoàn tiền nếu đã thanh toán, và chỉ cần đánh dấu nếu chưa. Thứ hai, *transition có quy tắc*: chỉ một số cặp (trạng thái, sự kiện) là hợp lệ. Một lời giải tốt phải đặt cả hai vào một chỗ, và nếu được, để compiler kiểm tra rằng mọi trạng thái đã được xét.

## 8.2 Cơ chế hoạt động

### 8.2.1 State pattern của GoF

[State pattern](./appendix-a-glossary.md#state) biến mỗi trạng thái thành một object implement cùng một interface. Interface có một method cho mỗi sự kiện. Object context (ví dụ `Order`) giữ state hiện tại và chuyển mọi lời gọi cho nó. Mỗi class state tự quyết định phản ứng: thực hiện, từ chối, hoặc chuyển context sang state khác.

Câu hỏi thiết kế chính của State pattern là **ai sở hữu transition**. Nếu state tự gọi `context.setState(new Shipped(...))`, state phải biết về context và về các state khác, nên mọi class state coupled với nhau. Nếu method của state *trả về* state kế tiếp, còn context tự gán, thì state trở thành một hàm thuần: nhận sự kiện, trả về trạng thái mới. Cách thứ hai dễ test và dễ đọc hơn, và nó dẫn thẳng tới lời giải ở 8.2.3.

Để thấy cái giá cụ thể, đây là State pattern cho cùng bài toán ở dạng rút gọn:

```java
interface OrderStateBehavior {                   // một method cho mỗi sự kiện
    OrderStateBehavior pay(String paymentId);
    OrderStateBehavior ship(String trackingCode);
    OrderStateBehavior cancel(String reason);
}

final class ShippedState implements OrderStateBehavior {
    private final String paymentId;
    private final String trackingCode;
    ShippedState(String paymentId, String trackingCode) { this.paymentId = paymentId; this.trackingCode = trackingCode; }

    public OrderStateBehavior pay(String id)      { throw new IllegalStateException("đã thanh toán"); }
    public OrderStateBehavior ship(String code)   { throw new IllegalStateException("đã giao cho vận chuyển"); }
    public OrderStateBehavior cancel(String why)  { throw new IllegalStateException("không hủy được đơn đã giao"); }
}
```

Mỗi class state phải cài mọi sự kiện, kể cả những sự kiện nó chỉ từ chối. Khi phần lớn ô trong ma trận (trạng thái, sự kiện) là "từ chối", phần lớn code là các method ném exception.

### 8.2.2 State và Strategy: cùng sơ đồ, khác lực

State và Strategy có sơ đồ class giống hệt nhau: một context giữ tham chiếu tới một interface với nhiều implementation. Khác biệt nằm ở hai câu hỏi. **Ai chọn implementation?** Với Strategy, bên ngoài chọn lúc cấu hình (5.2.1). Với State, chính các state chọn, dưới tác động của sự kiện. **Implementation có tự thay đổi không?** Một strategy làm tròn tiền không bao giờ tự biến thành strategy khác, còn một đơn `Paid` sẽ trở thành `Shipped`. Nếu thiết kế của bạn không có transition, bạn đang dùng Strategy, dù class có tên là `XxxState`.

### 8.2.3 Sealed type: làm cho trạng thái sai không biểu diễn được

Java 21 cho phép một cách mã hóa khác. Mỗi trạng thái là một record trong một sealed interface, và mỗi record chỉ chứa dữ liệu có nghĩa ở trạng thái đó. `Paid` có `paymentId`; `Shipped` có `trackingCode`; `Pending` không có cả hai. Nhờ vậy, "một đơn `Pending` có `trackingCode`" không thể được tạo ra, vì không có field nào để chứa nó. Với enum + cột nullable, trạng thái sai đó chỉ cần một câu `UPDATE` sai.

Transition trở thành một hàm `(trạng thái, sự kiện) → trạng thái mới` dùng switch trên sealed type. Như đã phân tích ở 2.2.6, switch không có `default` trên sealed type phải phủ mọi subtype, nên khi thêm một trạng thái mới, compiler chỉ ra đúng những chỗ chưa xử lý nó. Hai cách cho exhaustiveness theo hai trục khác nhau. State pattern của GoF cho exhaustiveness theo trục *sự kiện*: thêm một method vào interface thì mọi class state phải cài nó. Sealed + switch cho exhaustiveness theo trục *trạng thái*: thêm một record thì mọi switch trên trạng thái phải xử lý nó, kể cả những chỗ đọc trạng thái nằm ngoài state machine như UI hay job đối soát. Không cách nào bắt được việc xử lý một sự kiện *sai*.

Cái giá đổi lấy exhaustiveness là hành vi không còn nằm cạnh dữ liệu của từng trạng thái. Nó nằm trong các hàm transition. Khi mỗi trạng thái có một hai hành vi, cách này gọn hơn nhiều. Khi mỗi trạng thái có mười hành vi với logic riêng dài, một class cho mỗi trạng thái lại dễ đọc hơn. Dữ liệu riêng cũng có thể đẩy về phía GoF, nhưng chỉ khi đó là dữ liệu *thay đổi được* suốt vòng đời của trạng thái (bộ đếm retry, timer, kết nối đang mở): record bất biến buộc tạo object mới ở mỗi thay đổi, còn class state có field mutable thì không. Đó là ranh giới của luận điểm chương.

Hai cách không loại trừ nhau. `sealed interface OrderState { OrderState on(OrderEvent e); }` với mỗi record tự cài `on` chính là State pattern trên sealed type: hành vi nằm cạnh dữ liệu, mà vẫn giữ được switch exhaustive ở những nơi *đọc* trạng thái. Đây là bước chuyển tự nhiên khi các nhánh trong hàm transition dài ra.

Chuyển từ enum + `if` sang cấu trúc này tương ứng với hai refactoring có tên trong catalog của Martin Fowler: *Replace Type Code with Subclasses* và *Replace Conditional with Polymorphism*. Điểm khác là ở đây các "subclass" là record permitted, và vai trò của polymorphism do switch exhaustive đảm nhận thay cho dynamic dispatch.

### 8.2.4 Transition table

Cách thứ tư là mô tả state machine như dữ liệu: một bảng `(trạng thái hiện tại, sự kiện) → (trạng thái mới, hành động)`. Bảng thắng khi số trạng thái lớn, quy tắc có cấu trúc đều, và cần hiển thị hoặc audit state machine (vẽ sơ đồ từ bảng, cho người vận hành xem). Nó thua khi mỗi trạng thái mang dữ liệu riêng, vì bảng thường dùng một kiểu chung cho mọi trạng thái, nên trạng thái sai lại biểu diễn được. Các thư viện state machine dựa trên ý tưởng này; bộ tài liệu không đi vào chúng.

### 8.2.5 Lưu trạng thái: pattern gặp database

Trạng thái trong bộ nhớ chỉ là một nửa. Nửa còn lại là hàng trong database, và ở đó hai request có thể cùng đọc `Paid` rồi cùng áp một transition khác nhau: một request tạo vận đơn, một request hủy đơn. Hàm transition thuần kiểm tra đúng quy tắc trên *dữ liệu đã đọc*, nhưng không ngăn được việc dữ liệu đó đã cũ.

Lời giải chuẩn là optimistic locking: mỗi hàng có một cột `version`, và câu `UPDATE` chỉ thành công nếu `version` chưa đổi kể từ lúc đọc. Nếu không có hàng nào được cập nhật, một request khác đã chuyển trạng thái trước. Khi đó request hiện tại đọc lại và áp lại transition, và lúc này transition có thể trở thành không hợp lệ, đúng như mong muốn. Repository chịu trách nhiệm dịch giữa hàng database (cột `status` + các cột có thể `null`) và sealed type. Hàng database và phần dịch trong repository là nơi trạng thái sai còn biểu diễn được, nên chặn ở database bằng constraint `CHECK` (8.6) và test riêng phần dịch.

Một quy tắc nữa quyết định tính đúng: hàm transition chỉ *trả về* trạng thái mới, không làm tác dụng phụ. Hoàn tiền, gửi email, tạo vận đơn chỉ được phát sau khi `UPDATE` trả về một hàng, và chỉ khi `!newState.equals(oldState)`. Record so sánh theo giá trị, nên nhánh webhook trùng trả về chính `p` sẽ không phát gì. Nếu gọi hoàn tiền trước rồi thua race optimistic lock, tiền đã hoàn dù transition bị hủy. Nếu tác dụng phụ phải bền vững, ghi nó vào bảng outbox trong cùng transaction (5.3, chương 10).

## 8.3 Ví dụ thực tế

Bối cảnh: vòng đời đơn hàng của một sàn thương mại điện tử, khoảng 40 nghìn đơn/ngày. Webhook thanh toán của đối tác có thể gửi trùng (retry phía họ), và yêu cầu hủy của khách có thể đến cùng lúc với việc kho tạo vận đơn. Quy tắc: đơn chưa thanh toán hủy thì không cần hoàn tiền; đơn đã thanh toán hủy thì phải hoàn tiền; đơn đã giao cho vận chuyển thì không hủy được. Và vì webhook có thể đến muộn, tiền có thể về sau khi khách đã hủy.

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Paid: PaymentConfirmed
  Pending --> CancelledBeforePayment: CancelRequested
  CancelledBeforePayment --> CancelledAfterPayment: PaymentConfirmed (tiền đến muộn)
  Paid --> Shipped: ShipmentCreated
  Paid --> CancelledAfterPayment: CancelRequested
  Shipped --> Delivered: DeliveryConfirmed
  Delivered --> [*]
  CancelledAfterPayment --> [*]
```

Mỗi trạng thái chỉ mang dữ liệu có nghĩa ở trạng thái đó:

```java
// Mỗi type public nằm ở file riêng, cùng package
public sealed interface OrderState
        permits Pending, Paid, Shipped, Delivered, CancelledBeforePayment, CancelledAfterPayment {}
public record Pending(Instant placedAt) implements OrderState {}
public record Paid(Instant placedAt, String paymentId) implements OrderState {}
public record Shipped(String paymentId, String trackingCode) implements OrderState {}
public record Delivered(String paymentId, Instant deliveredAt) implements OrderState {}
public record CancelledBeforePayment(String reason) implements OrderState {}
public record CancelledAfterPayment(String reason, String paymentId) implements OrderState {}  // cần hoàn tiền

public sealed interface OrderEvent
        permits PaymentConfirmed, ShipmentCreated, DeliveryConfirmed, CancelRequested {}
public record PaymentConfirmed(String paymentId) implements OrderEvent {}
public record ShipmentCreated(String trackingCode) implements OrderEvent {}
public record DeliveryConfirmed(Instant at) implements OrderEvent {}
public record CancelRequested(String reason) implements OrderEvent {}
```

Toàn bộ quy tắc transition nằm trong một hàm thuần. Cú pháp `case X e when <điều kiện>` là guarded pattern (JEP 441): nhánh chỉ khớp khi kiểu đúng *và* điều kiện đúng; nếu điều kiện sai, switch xét tiếp các nhánh sau.

```java
public final class IllegalTransitionException extends RuntimeException {
    public IllegalTransitionException(OrderState state, OrderEvent event) {
        super(state + " không nhận " + event);
    }
}

public final class OrderLifecycle {
    public static OrderState apply(OrderState state, OrderEvent event) {
        return switch (state) {                                  // exhaustive theo trạng thái: không default
            case Pending p -> switch (event) {
                case PaymentConfirmed e -> new Paid(p.placedAt(), e.paymentId());
                case CancelRequested e  -> new CancelledBeforePayment(e.reason());
                default -> throw new IllegalTransitionException(state, event);
            };
            case Paid p -> switch (event) {
                case PaymentConfirmed e when e.paymentId().equals(p.paymentId()) -> p;  // webhook trùng: không đổi gì
                case ShipmentCreated e  -> new Shipped(p.paymentId(), e.trackingCode());
                case CancelRequested e  -> new CancelledAfterPayment(e.reason(), p.paymentId());
                default -> throw new IllegalTransitionException(state, event);
            };
            case Shipped s -> switch (event) {
                case DeliveryConfirmed e -> new Delivered(s.paymentId(), e.at());
                default -> throw new IllegalTransitionException(state, event);
            };
            case CancelledBeforePayment c -> switch (event) {
                // tiền đã bị trừ sau khi khách hủy: không được từ chối, phải chuyển sang trạng thái cần hoàn tiền
                case PaymentConfirmed e -> new CancelledAfterPayment(c.reason(), e.paymentId());
                default -> throw new IllegalTransitionException(state, event);
            };
            case Delivered d             -> throw new IllegalTransitionException(state, event);
            case CancelledAfterPayment c -> throw new IllegalTransitionException(state, event);
        };
    }
}
```

Repository áp transition với optimistic locking:

```sql
-- chỉ thành công nếu không ai chuyển trạng thái kể từ lúc đọc (rút gọn: repository ghi đủ cột của trạng thái mới)
UPDATE orders
SET status = :newStatus, payment_id = :paymentId, tracking_code = :trackingCode,
    delivered_at = :deliveredAt, cancel_reason = :cancelReason,
    version = version + 1
WHERE id = :id AND version = :expectedVersion;
-- 0 hàng được cập nhật -> đọc lại, áp lại transition; có thể ném IllegalTransitionException
```

Hàm transition dùng hai loại switch với hai chính sách khác nhau, và sự khác nhau đó là có chủ đích. Switch ngoài theo *trạng thái* không có `default`, nên thêm một trạng thái mới là lỗi compile cho đến khi có người quyết định trạng thái đó phản ứng thế nào. Switch trong theo *sự kiện* thì có `default` ném exception. Điều này nghe như trái với khuyến nghị ở 2.5, nhưng ở đây `default` mang một nghĩa nghiệp vụ rõ ràng: sự kiện không được liệt kê thì bị cấm. Vì vậy một sự kiện mới được thêm vào sẽ bị từ chối ở mọi trạng thái cho đến khi được cho phép tường minh. Đây là mặc định an toàn: "cấm trừ khi cho phép". Mặc định này có một ngoại lệ, thấy rõ ở nhánh `CancelledBeforePayment`: với sự kiện *báo cáo một việc đã xảy ra bên ngoài* (tiền đã về), từ chối không làm việc đó biến mất, nên phải có transition bù trừ, ở đây là chuyển sang trạng thái cần hoàn tiền. Còn nhánh `when` xử lý webhook trùng lặp, làm cho transition idempotent với cùng một `paymentId`. Việc tách `Cancelled` thành hai record cũng có chủ đích: một cờ `refundRequired` là type code trá hình, còn hai record buộc mọi nơi xử lý đơn hủy phải quyết định có hoàn tiền hay không, và `CancelledAfterPayment` mang sẵn `paymentId` cần cho việc hoàn tiền.

## 8.4 Trade-off & so sánh

| Cách mã hóa | Cơ chế | Khi nào thắng | Khi nào thua | Compiler bắt được gì |
|---|---|---|---|---|
| Enum + `if` rải rác | Cột status, kiểm tra tại chỗ dùng | Hai–ba trạng thái, không có quy tắc chuyển | Quy tắc chuyển có thật: không ai thấy state machine | Không gì |
| State pattern (GoF) | Mỗi trạng thái một class, method theo sự kiện | Mỗi trạng thái có nhiều hành vi dài, hoặc dữ liệu thay đổi được suốt vòng đời | Ít hành vi mỗi trạng thái: nhiều method chỉ ném exception | Sự kiện mới chưa được cài ở mọi trạng thái |
| Sealed + record + switch | Hàm transition thuần, dữ liệu theo trạng thái | Quy tắc tập trung, cần idempotency, cần test đơn giản | Hàng chục trạng thái với logic riêng dài | Trạng thái mới chưa xử lý, kể cả ở nơi đọc trạng thái; trạng thái sai không biểu diễn được |
| Sealed + method trên từng record | Mỗi record tự cài `on(event)` | Nhánh transition dài ra nhưng vẫn muốn tập trạng thái đóng | Ít hành vi: một hàm thuần gọn hơn | Như dòng trên, cộng method thiếu trên record |
| Transition table | Bảng dữ liệu (trạng thái, sự kiện) → trạng thái | Nhiều trạng thái, quy tắc đều, cần vẽ/audit | Trạng thái mang dữ liệu riêng | Gần như không gì; kiểm tra lúc runtime |

**Khuyến nghị (quan điểm cá nhân)**: với trạng thái nghiệp vụ trong Java 21, tôi mặc định dùng sealed type + hàm transition thuần + optimistic locking. Tôi chuyển sang State pattern khi thấy các nhánh trong hàm transition bắt đầu dài hàng chục dòng logic riêng cho từng trạng thái. Lúc đó, gom hành vi về class của từng trạng thái dễ đọc hơn. Tôi dùng transition table khi người vận hành hoặc người làm nghiệp vụ cần đọc và sửa quy tắc mà không cần đọc code.

## 8.5 Best practices

**Đặt mọi quy tắc transition vào một hàm (hoặc một class) duy nhất.** Một chỗ duy nhất để đọc, để test, để review khi quy tắc đổi (8.1). Ngoại lệ: khi đã chuyển sang State pattern (8.4), quy tắc nằm trong các class state; khi đó giữ chúng cùng một package và viết một test dạng bảng (trạng thái, sự kiện) → kết quả, để vẫn có một chỗ đọc toàn bộ state machine.

**Cho mỗi trạng thái chỉ mang dữ liệu có nghĩa ở trạng thái đó.** Khi đó trạng thái sai không biểu diễn được trong bộ nhớ (8.2.3). Ngoại lệ: entity JPA ánh xạ trực tiếp một bảng; khi đó giữ entity phẳng và dịch sang sealed type ở repository.

**Áp transition với optimistic locking.** Hàm thuần chỉ đúng trên dữ liệu mới nhất, và cột `version` đảm bảo dữ liệu đã đọc chưa bị đổi (8.2.5). Ngoại lệ: trạng thái chỉ được một tiến trình duy nhất ghi.

**Làm transition idempotent với sự kiện có thể gửi trùng.** Webhook và message được gửi lại là chuyện bình thường, và áp một sự kiện hai lần không được đổi kết quả. Ngoại lệ: sự kiện có id duy nhất đã được lọc trùng ở tầng trước.

**Dùng "cấm trừ khi cho phép" cho cặp (trạng thái, sự kiện).** Sự kiện mới bị từ chối cho đến khi có người quyết định (8.3). Ngoại lệ: sự kiện thông báo một việc đã xảy ra ở hệ thống ngoài (tiền đã thu, hàng đã giao). Từ chối nó không làm việc đó biến mất, nên phải có transition bù trừ, như nhánh `CancelledBeforePayment` ở 8.3.

## 8.6 Lỗi thường gặp trong production

**Giao hàng cho đơn đã hủy.** *Triệu chứng*: kho tạo vận đơn cho một đơn mà khách đã hủy và đã được hoàn tiền. *Nguyên nhân gốc*: hai request cùng đọc `Paid`, một bên hủy và một bên tạo vận đơn, và cả hai `UPDATE` đều thành công vì không có kiểm tra version. *Phát hiện*: truy vấn đơn ở trạng thái hủy nhưng có `tracking_code`; log transition kèm version. *Khắc phục*: optimistic locking như ở 8.3.

**Webhook trùng tạo lỗi hoặc tác dụng phụ trùng.** *Triệu chứng*: log đầy `IllegalTransitionException` cho `PaymentConfirmed` trên đơn đã `Paid`, hoặc email xác nhận gửi hai lần. *Nguyên nhân gốc*: transition không idempotent. *Phát hiện*: đếm exception theo cặp (trạng thái, sự kiện); so số email với số đơn. *Khắc phục*: nhánh `when` so khớp `paymentId` như ở 8.3, và chỉ phát tác dụng phụ sau khi `UPDATE` thành công và `!newState.equals(oldState)` (8.2.5).

**Trạng thái mới bị bỏ sót.** *Triệu chứng*: sau khi thêm trạng thái `OnHold`, đơn ở trạng thái này hiển thị sai trên trang khách hàng hoặc bị job đối soát bỏ qua. *Nguyên nhân gốc*: một số chỗ dùng `if/else` hoặc `switch` có `default` trên trạng thái, nên compiler không báo. *Phát hiện*: grep `default` trong switch trên trạng thái; test tham số hóa chạy qua mọi trạng thái. *Khắc phục*: đưa các chỗ đó về switch không `default` trên sealed type.

**Hàng database ở trạng thái không nhất quán.** *Triệu chứng*: đơn `SHIPPED` nhưng `tracking_code` là `null`, và repository ném exception khi đọc. *Nguyên nhân gốc*: script sửa dữ liệu hoặc migration cập nhật cột `status` mà không cập nhật cột dữ liệu đi kèm. *Phát hiện*: constraint `CHECK` trong database (ví dụ `status <> 'SHIPPED' OR tracking_code IS NOT NULL`); job kiểm tra nhất quán định kỳ. *Khắc phục*: thêm constraint, và cho mọi thay đổi trạng thái đi qua hàm transition.

## 8.7 Câu hỏi Senior/Architect

1. **State và Strategy có cùng sơ đồ class. Làm sao phân biệt?** — Ai chọn implementation; có transition không; strategy không tự đổi.
2. **Trong State pattern, ai nên sở hữu transition, và vì sao?** — State trả về state mới thay vì gọi `setState`; hàm thuần, ít coupling giữa các state.
3. **"Làm cho trạng thái sai không biểu diễn được" nghĩa là gì trong Java 21?** — Record theo trạng thái trong sealed interface; không có field cho dữ liệu vô nghĩa.
4. **Hàm transition thuần có đủ để đảm bảo đúng khi có nhiều request đồng thời không?** — Không; cần optimistic locking; đọc lại và áp lại.
5. **Khi nào `default` trong switch trên sealed type là đúng?** — Khi nó mang nghĩa nghiệp vụ ("cấm trừ khi cho phép"), không phải để né compiler; phân biệt switch theo trạng thái và theo sự kiện.
6. **Khi nào bạn chọn transition table hoặc thư viện state machine?** — Nhiều trạng thái, quy tắc đều, cần hiển thị/audit; mất dữ liệu theo trạng thái.
7. **Làm transition idempotent thế nào khi webhook gửi trùng?** — So khớp id sự kiện; trả về trạng thái hiện tại; tác dụng phụ chỉ khi trạng thái đổi.

## Nguồn tham khảo

- Gamma, Helm, Johnson, Vlissides — *Design Patterns*, 1994 (State).
- JEP 409: Sealed Classes. https://openjdk.org/jeps/409 (truy cập 2026-09-23)
- JEP 441: Pattern Matching for switch. https://openjdk.org/jeps/441 (truy cập 2026-09-23)
- Project Amber — Exhaustiveness guide. https://openjdk.org/projects/amber/guides/exhaustiveness-guide (truy cập 2026-09-23)
- Fowler — Refactoring catalog (Replace Type Code with Subclasses, Replace Conditional with Polymorphism). https://refactoring.com/catalog/ (truy cập 2026-09-23)
