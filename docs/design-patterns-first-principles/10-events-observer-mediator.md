---
title: "Phản ứng với sự kiện: Observer, Mediator, event bus"
chapter: 10
status: final
updated: 2026-09-23
---

# 10. Phản ứng với sự kiện: Observer, Mediator, event bus

> **Tóm tắt** — Khi một đơn hàng được đặt, nhiều việc phải xảy ra: gửi email, cộng điểm thành viên, báo kho. [Observer](./appendix-a-glossary.md#observer) cho phép bên phát sự kiện không biết ai đang lắng nghe, còn [Mediator](./appendix-a-glossary.md#mediator) gom các tương tác chằng chịt về một chỗ. Chương này phân tích cái giá ẩn của việc tách người phát khỏi người nhận: thứ tự, thời điểm so với transaction, lỗi, và vòng đời listener. Chương dùng [event bus](./appendix-a-glossary.md#event-bus) trong process của Spring làm ví dụ cụ thể. Sau chương này, bạn quyết định được một phản ứng nên là lời gọi trực tiếp, listener đồng bộ, listener sau commit hay một bản ghi outbox, và biết mỗi lựa chọn mất gì khi có lỗi.
>
> **Tiền đề** — [Chương 3](./03-dependency-direction.md) (hướng phụ thuộc, DI container), [Chương 5](./05-varying-behavior.md) (Command, outbox).
>
> **Câu hỏi chương này trả lời**
> - Observer xóa coupling nào, và tạo ra coupling nào?
> - Listener của Spring chạy lúc nào so với commit của transaction, và điều đó gây ra bug gì?
> - Khi nào một Mediator tốt hơn một event bus?

**Luận điểm của chương**: Observer đổi coupling tĩnh (dễ thấy) lấy coupling động (khó thấy); chỉ dùng khi người phát thật sự không được biết người nhận.

## 10.1 Khái niệm & bài toán gốc

Cách thẳng nhất là để `PlaceOrderService` gọi lần lượt `mailer.sendConfirmation`, `loyalty.award`, `warehouse.reserve`, `analytics.track`. Cách này có hai vấn đề. Mỗi phản ứng mới là một lần sửa service đặt hàng. Và service đặt hàng phụ thuộc vào bốn module mà nghiệp vụ đặt hàng không cần biết. Theo hướng phụ thuộc ở chương 3, module lõi đang phụ thuộc vào các module ngoại vi.

Nhưng lời gọi trực tiếp cũng có những ưu điểm mà thường chỉ được nhận ra sau khi đã bỏ nó đi. Thứ tự thực hiện hiển thị ngay trong code. Lỗi của từng bước được xử lý tại chỗ. Mọi thao tác trên cùng database nằm trong cùng một transaction. Và đọc một method là biết hết mọi hậu quả của việc đặt hàng. Bài toán của chương này là tách người phát khỏi người nhận *mà vẫn giữ được những gì cần giữ trong danh sách đó*.

## 10.2 Cơ chế hoạt động

### 10.2.1 Observer: người phát giữ danh sách, không biết nội dung

Trong Observer, subject giữ một danh sách listener và gọi từng listener khi có sự kiện. Subject chỉ biết interface của listener, nên thêm listener không sửa subject. Có hai lựa chọn thiết kế. *Push* gửi kèm dữ liệu trong sự kiện; *pull* chỉ báo "có thay đổi" và để listener tự đọc. *Đồng bộ* gọi listener trên cùng thread và trong cùng lời gọi; *bất đồng bộ* đưa việc gọi sang thread khác.

### 10.2.2 Cái giá của decoupling

Quay lại bảng coupling ở 1.2.1. Observer xóa coupling *qua kiểu cụ thể*: subject không import class listener, hai bên chỉ còn chung kiểu sự kiện. Nhưng nó không xóa được sự phụ thuộc thật giữa hai bên, mà chuyển sự phụ thuộc đó sang các dạng compiler không thấy:

- **Thứ tự**: nếu listener cộng điểm phải chạy trước listener gửi email có nội dung "bạn vừa được cộng X điểm", thì thứ tự là một hợp đồng. Hợp đồng đó không nằm trong kiểu nào.
- **Thời gian**: listener giả định dữ liệu đã được commit, trong khi nó có thể chạy trước commit (10.2.4).
- **Lỗi**: với listener đồng bộ, exception của listener lan về người phát. Người phát có thể thất bại vì một việc phụ mà nó không hề biết đang tồn tại.
- **Vòng đời**: listener đăng ký mà không bao giờ gỡ sẽ giữ object sống mãi (2.6).
- **Khả năng đọc**: để trả lời câu "đặt hàng thì những gì xảy ra", bạn phải tìm mọi listener của sự kiện trên toàn codebase.

Chính JDK đã đưa ra phán quyết về cài đặt Observer của mình. `java.util.Observable` và `Observer` bị deprecated từ Java 9. Javadoc nêu lý do: mô hình sự kiện quá hạn chế, thứ tự thông báo không được xác định, và thay đổi trạng thái không tương ứng một–một với thông báo. Thứ tự không xác định là coupling về *thứ tự*. Thông báo không khớp một–một với thay đổi là coupling về *thời gian*: listener không biết thông báo nó nhận phản ánh trạng thái nào.

### 10.2.3 Mediator: gom tương tác N×N về một chỗ

Khi nhiều object cần phối hợp với nhau (thanh toán thành công thì kho giữ hàng, kho hết hàng thì hoàn tiền, hoàn tiền xong thì báo khách), để chúng gọi hoặc lắng nghe lẫn nhau tạo ra một mạng N×N mà không ai nắm hết. Mediator đặt một object trung tâm biết quy trình. Các bên chỉ nói chuyện với Mediator, và số đường phụ thuộc giảm từ tối đa N×(N−1) xuống N, tất cả đi qua Mediator.

```java
@Component
public class OrderFulfillmentMediator {             // chỗ duy nhất biết bước kế tiếp
    private final PaymentService payments;
    private final StockService stock;
    private final CustomerNotifier notifier;
    // constructor lược bỏ

    public void onPaymentSucceeded(OrderId id) { stock.reserve(id); }
    public void onStockUnavailable(OrderId id) { payments.refund(id); }
    public void onRefundCompleted(OrderId id)  { notifier.sendRefundNotice(id); }
}
```

Khác với `PlaceOrderService` ở 10.1, các bên (kho, thanh toán) gọi *ngược lại* Mediator thay vì gọi nhau. Mediator là chỗ duy nhất biết bước kế tiếp; service ở 10.1 chỉ là một bên phát gọi theo một chiều.

Khác biệt với event bus nằm ở chỗ **Mediator có logic điều phối**, còn bus chỉ chuyển sự kiện. Với event bus, quy trình "thanh toán → giữ hàng → nếu hết hàng thì hoàn tiền" chỉ tồn tại ngầm trong tổng các listener. Với Mediator, quy trình được viết ra ở một chỗ đọc được. Cái giá là Mediator dễ phình thành [god object](./appendix-a-glossary.md#god-object), giống Facade ở 7.2.3. Khác biệt với Facade là Facade che một subsystem theo một chiều (bên dùng → subsystem), còn Mediator điều phối nhiều bên nói chuyện với nhau theo nhiều chiều.

### 10.2.4 Event bus trong process của Spring

Spring cung cấp event bus trong process qua `ApplicationEventPublisher`. Service gọi `publishEvent(event)`, và mọi method `@EventListener` nhận kiểu sự kiện đó được gọi. Hai sự thật cơ chế quyết định mọi thứ còn lại.

Thứ nhất, **`@EventListener` mặc định chạy đồng bộ, trên cùng thread với người phát**, như một phần của lời gọi `publishEvent`. Nếu người phát đang ở trong transaction, listener chạy bên trong transaction đó, *trước khi* biết transaction commit hay rollback. Hệ quả suy ra trực tiếp: nếu transaction rollback sau đó, listener đã chạy rồi, và những gì nó làm ra bên ngoài (gửi email, gọi API) không thể rút lại. Muốn chạy bất đồng bộ, đánh dấu listener bằng `@Async` và bật `@EnableAsync`. Nhưng `@Async` trên một `@EventListener` thường chỉ đổi *thread*, không đổi *thời điểm*: listener vẫn được kích hoạt ngay lúc publish, trước commit, nên vẫn chạy cả khi rollback và có thể không thấy dữ liệu chưa commit.

Thứ hai, **`@TransactionalEventListener` gắn listener vào một phase của transaction**. Phase mặc định là `AFTER_COMMIT`, nên listener chỉ chạy nếu transaction thực sự commit. Các phase khác là `BEFORE_COMMIT`, `AFTER_ROLLBACK`, `AFTER_COMPLETION`. Hai hệ quả suy ra từ javadoc của `TransactionSynchronization`. Ở `BEFORE_COMMIT`, exception lan về người commit và gây rollback. Ở `AFTER_COMMIT`, exception cũng lan về bên gọi, nên client có thể nhận lỗi dù đơn đã được lưu. Dùng `BEFORE_COMMIT` khi listener cần thấy trạng thái cuối của transaction và chỉ được chạy nếu transaction tới được bước commit. Dùng `@EventListener` thường khi người phát cũng có thể được gọi ngoài transaction và listener vẫn phải chạy. Có một mặc định ẩn: nếu sự kiện được phát khi *không có* transaction nào, listener không được gọi, trừ khi đặt `fallbackExecution = true` (mặc định là `false`). Một listener có thể im lặng không bao giờ chạy chỉ vì người phát được gọi từ một chỗ không có `@Transactional`.

Ranh giới của event bus trong process là chính process. Nếu process chết sau commit nhưng trước khi listener `AFTER_COMMIT` chạy xong, việc đó mất. Với phản ứng không được phép mất, sự kiện phải được lưu bền vững trong cùng transaction với dữ liệu nghiệp vụ (outbox, 5.3), rồi được chuyển đi bởi một cơ chế riêng. Message broker nằm ngoài phạm vi bộ tài liệu này.

## 10.3 Ví dụ thực tế

Bối cảnh: một service đặt hàng với bốn phản ứng khi có đơn mới, và mỗi phản ứng có một yêu cầu khác nhau khi có lỗi. **Cộng điểm thành viên** nằm cùng database và là bất biến nghiệp vụ: có đơn thì có điểm, nên lỗi cộng điểm phải làm hỏng đơn. **Email xác nhận** là tác dụng ra bên ngoài: không được gửi cho đơn đã rollback, được phép trễ vài giây, và thỉnh thoảng mất một email khi process chết là chấp nhận được, vì khách vẫn xem được đơn trong tài khoản. **Analytics** có yêu cầu như email. **Giữ hàng ở kho** là việc của hệ thống khác và không được mất, kể cả khi service restart.

```java
public record OrderPlaced(UUID eventId, OrderId orderId, CustomerId customerId, Money total) {}

@Service
public class PlaceOrderService {
    private final OrderRepository orders;
    private final LoyaltyPort loyalty;                 // interface do module ordering sở hữu (DIP, chương 3)
    private final OutboxRepository outbox;
    private final ApplicationEventPublisher events;

    public PlaceOrderService(OrderRepository orders, LoyaltyPort loyalty,
                             OutboxRepository outbox, ApplicationEventPublisher events) {
        this.orders = orders;
        this.loyalty = loyalty;
        this.outbox = outbox;
        this.events = events;
    }

    @Transactional
    public OrderId place(PlaceOrderRequest request) {
        Order order = Order.create(request.customerId(), request.lines());
        orders.save(order);
        loyalty.award(order.customerId(), order.total());           // bất biến: gọi trực tiếp, cùng transaction
        var event = new OrderPlaced(UUID.randomUUID(), order.id(), order.customerId(), order.total());
        outbox.append(event);                                       // không được mất: lưu sự kiện cùng transaction
        events.publishEvent(event);                                 // được phép mất: bus trong process
        return order.id();
    }
}

@Component
class OrderConfirmationEmailListener {
    private final Mailer mailer;
    OrderConfirmationEmailListener(Mailer mailer) { this.mailer = mailer; }

    @Async
    @TransactionalEventListener                                     // mặc định AFTER_COMMIT
    void on(OrderPlaced event) {
        mailer.sendOrderConfirmation(event.orderId());              // chỉ dùng id, tự đọc dữ liệu đã commit
    }
}
```

Bốn phản ứng dùng bốn cơ chế, và mỗi lựa chọn suy ra từ yêu cầu khi có lỗi. **Cộng điểm không dùng sự kiện.** Vì lỗi cộng điểm phải làm hỏng đơn, người phát cần biết phản ứng này tồn tại, nên theo luận điểm của chương đây là một lời gọi trực tiếp. Import ngược chiều được gỡ bằng DIP: `LoyaltyPort` thuộc module `ordering`, còn module loyalty implement nó. **Email và analytics chạy `AFTER_COMMIT` + `@Async`**, nên không bao giờ chạy cho đơn đã rollback và không làm chậm request. `@Async` có hiệu lực ở đây vì listener được gọi qua proxy của bean (chương 6), nên lời gọi ở phase `AFTER_COMMIT` được chuyển sang executor. Chạy trên thread khác còn tránh được một bẫy: listener `AFTER_COMMIT` đồng bộ vẫn gắn với transaction vừa commit, nên thao tác ghi database trong đó không được commit, trừ khi chạy trong `REQUIRES_NEW` (theo javadoc của `TransactionSynchronization.afterCommit`). Listener email chỉ nhận `orderId` và tự đọc lại dữ liệu, vì trên thread async nó không còn ngữ cảnh transaction của người phát. **Giữ hàng dùng outbox**, vì đó là phản ứng duy nhất không được mất. Outbox lưu *sự kiện* `OrderPlaced` chứ không lưu lệnh `ReserveStock`: nếu lưu lệnh, người phát phải biết kho và việc kho cần làm; lưu sự kiện thì worker phía kho tự quyết định.

## 10.4 Trade-off & so sánh

| Cơ chế | Người phát biết người nhận? | Chạy lúc nào | Khi nào thắng | Khi nào thua |
|---|---|---|---|---|
| Lời gọi trực tiếp (qua port nếu cần DIP) | Có | Ngay, cùng transaction | Phản ứng là bất biến nghiệp vụ; thứ tự quan trọng; ít phản ứng | Phản ứng thêm liên tục bởi team khác; tác dụng ra bên ngoài gọi trong transaction cũng chạy cả khi rollback |
| `@EventListener` đồng bộ | Không | Ngay, trong transaction, trước khi biết kết quả | Phản ứng trong cùng database cần cùng transaction | Tác dụng ra bên ngoài: chạy cả khi rollback |
| `@TransactionalEventListener` `AFTER_COMMIT` | Không | Sau commit, mặc định cùng thread | Tác dụng ra bên ngoài được phép mất khi process chết | Không có transaction: im lặng không chạy; ghi database cần `REQUIRES_NEW`; exception làm client tưởng đặt hàng thất bại |
| Listener `@Async` | Không | Trên thread khác | Phản ứng chậm không được làm chậm request | Gắn lên `@EventListener` thường thì vẫn chạy trước commit; mất ngữ cảnh transaction; lỗi chỉ thấy trong log |
| Outbox | Không nếu lưu sự kiện; có nếu lưu lệnh cho một bên nhận cụ thể | Sau commit, do worker, có retry | Phản ứng không được mất; sang hệ thống khác | Phức tạp hơn; cần worker, idempotency (xử lý lại cùng bản ghi không gây tác dụng hai lần) |
| Mediator | Mediator biết mọi bên | Theo quy trình Mediator viết | Quy trình nhiều bước, nhiều bên, cần đọc được ở một chỗ | Mediator hút logic của các bên, thành god object |

**Khuyến nghị (quan điểm cá nhân)**: tôi bắt đầu bằng lời gọi trực tiếp. Import ngược chiều tự nó chưa đủ lý do để chuyển sang sự kiện, vì một interface do module lõi sở hữu (DIP, chương 3) gỡ được import đó mà vẫn giữ lời gọi tường minh. Tôi chỉ chuyển sang event bus khi người phát không nên biết cả *số lượng* lẫn *sự tồn tại* của người nhận, ví dụ khi module do team khác thêm vào. Khi đã dùng sự kiện, tôi chọn cơ chế theo câu hỏi "phản ứng này được phép mất không, và được phép chạy khi rollback không", chứ không theo sự tiện tay. Tôi dùng Mediator khi quy trình có bước bù trừ (bước sau thất bại thì phải hoàn tác bước trước), vì từ lúc đó, muốn dựng lại quy trình phải đọc mọi listener.

## 10.5 Best practices

**Chọn phase theo tính chất của tác dụng.** Tác dụng trong cùng database dùng `BEFORE_COMMIT` hoặc listener đồng bộ (10.2.4 nói khi nào chọn cái nào); tác dụng ra bên ngoài dùng `AFTER_COMMIT`, tốt nhất kèm `@Async`; tác dụng không được mất dùng outbox (10.3). Ngoại lệ: sự kiện không bao giờ được phát trong transaction (sự kiện vòng đời ứng dụng, job không có transaction); với chúng, `@EventListener` thường là đủ.

**Sự kiện mang id, listener tự đọc dữ liệu mới.** Listener chạy sau hoặc trên thread khác có thể thấy dữ liệu đã đổi, và object entity truyền qua sự kiện có thể đã tách khỏi transaction. Ngoại lệ: dữ liệu bất biến như tổng tiền tại thời điểm đặt, có thể truyền trong record sự kiện.

**Kiểm tra mọi chỗ phát sự kiện có transaction khi listener là `@TransactionalEventListener`.** Không có transaction thì listener im lặng không chạy (10.2.4). Ngoại lệ: đặt `fallbackExecution = true` khi thật sự muốn chạy cả khi không có transaction.

**Không để listener phụ thuộc thứ tự lẫn nhau.** Thứ tự là coupling ẩn (10.2.2). `@Order` trên listener sắp được thứ tự, nhưng hợp đồng đó nằm rải trên các class không tham chiếu nhau: xóa hay đổi số ở một class làm hỏng class khác mà compiler không báo. Nếu hai phản ứng có thứ tự, chúng là một quy trình, và thuộc về một Mediator hoặc một lời gọi trực tiếp. Ngoại lệ: không có với listener do nhiều team viết.

**Gỡ listener theo vòng đời của object lắng nghe.** Với Observer tự viết hoặc listener đăng ký thủ công, gỡ trong `close()` hoặc `@PreDestroy`, vì listener không gỡ giữ object sống mãi. Ngoại lệ: listener khai báo bằng `@EventListener` do container quản lý, sống theo vòng đời của container.

## 10.6 Lỗi thường gặp trong production

**Email xác nhận cho đơn không tồn tại.** *Triệu chứng*: khách nhận email "đặt hàng thành công" nhưng không thấy đơn. *Nguyên nhân gốc*: listener gửi email dùng `@EventListener` thường, chạy trước commit, rồi transaction rollback. *Phát hiện*: so id đơn trong log email với bảng đơn hàng. *Khắc phục*: chuyển sang `@TransactionalEventListener` với phase `AFTER_COMMIT`.

**Listener không bao giờ chạy.** *Triệu chứng*: điểm thành viên không được cộng cho đơn đặt qua một kênh mới (import hàng loạt, job), dù kênh web vẫn đúng. *Nguyên nhân gốc*: kênh mới gọi code phát sự kiện ngoài transaction (ví dụ job gọi một method nội bộ không có `@Transactional`, hoặc gọi `place()` qua self-invocation nên bỏ qua proxy, chương 6), và `@TransactionalEventListener` mặc định không chạy khi không có transaction. *Phát hiện*: đếm số sự kiện phát và số lần listener chạy theo từng kênh. *Khắc phục*: bọc kênh mới trong transaction, hoặc đặt `fallbackExecution = true` có chủ đích.

**Việc phụ làm hỏng việc chính.** *Triệu chứng*: đặt hàng thất bại với lỗi từ module analytics. *Nguyên nhân gốc*: listener đồng bộ ném exception, exception lan về `publishEvent` và làm rollback transaction đặt hàng. *Phát hiện*: stack trace của lỗi đặt hàng chứa class listener. *Khắc phục*: đưa listener không thiết yếu sang `AFTER_COMMIT` + `@Async`, hoặc bắt lỗi trong listener.

**Request chậm vì listener chậm.** *Triệu chứng*: p99 của API đặt hàng tăng khi dịch vụ email chậm. *Nguyên nhân gốc*: listener gọi mạng chạy đồng bộ trên thread của request. *Phát hiện*: trace cho thấy thời gian nằm trong `publishEvent`. *Khắc phục*: chuyển sang `@TransactionalEventListener` + `@Async` với executor có giới hạn, kèm metric độ dài hàng đợi. Khi hàng đợi đầy, executor từ chối task và exception lan về người phát, nên hãy chọn rõ rejection policy (ví dụ ghi log rồi bỏ task với email) và cảnh báo khi hàng đợi vượt ngưỡng.

**Mất việc giữ hàng khi deploy.** *Triệu chứng*: vài đơn mỗi lần deploy không được kho giữ hàng. *Nguyên nhân gốc*: giữ hàng chạy trong listener `AFTER_COMMIT`, process bị dừng giữa commit và lúc listener chạy xong. Ở khoảng 40 nghìn đơn/ngày, vài đơn mỗi lần deploy là vài khách hàng mỗi tuần. *Phát hiện*: đối soát đơn đã thanh toán với lệnh giữ hàng. *Khắc phục*: outbox như ở 10.3.

## 10.7 Câu hỏi Senior/Architect

1. **Observer xóa coupling nào và tạo ra coupling nào?** — Xóa coupling qua kiểu; tạo coupling qua thứ tự, thời gian, lỗi, vòng đời.
2. **Vì sao JDK deprecated `Observable`?** — Mô hình hạn chế; thứ tự không xác định; thông báo không tương ứng một–một với thay đổi trạng thái.
3. **`@EventListener` và `@TransactionalEventListener` khác nhau ở điểm nào? Mỗi cái gây ra bug gì?** — Chạy trước commit vs theo phase; rollback sau khi đã gửi email; im lặng khi không có transaction.
4. **Phản ứng nào nên dùng outbox thay vì event bus trong process?** — Không được mất; sang hệ thống khác; cần retry và idempotency.
5. **Mediator khác event bus và Facade thế nào?** — Có logic điều phối; nhiều chiều; rủi ro god object.
6. **Hai listener cần chạy theo thứ tự. Bạn làm gì?** — Đó là một quy trình; gộp vào Mediator hoặc lời gọi trực tiếp; không dựa vào `@Order` rải trên các class.
7. **Khi nào bạn giữ lời gọi trực tiếp thay vì chuyển sang sự kiện?** — Phản ứng là bất biến nghiệp vụ, hoặc thứ tự và transaction quan trọng; import ngược chiều gỡ bằng DIP; chỉ dùng sự kiện khi người phát không nên biết người nhận tồn tại.

## Nguồn tham khảo

- Gamma, Helm, Johnson, Vlissides — *Design Patterns*, 1994 (Observer, Mediator).
- Javadoc `java.util.Observable`. https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Observable.html (truy cập 2026-09-23)
- Spring Framework javadoc — `TransactionSynchronization`. https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html (truy cập 2026-09-23)
- Spring Framework reference — Transaction-bound Events. https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html (truy cập 2026-09-23)
- Spring Framework javadoc — `@EventListener`. https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/event/EventListener.html (truy cập 2026-09-23)
