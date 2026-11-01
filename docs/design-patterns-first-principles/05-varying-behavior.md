---
title: "Hành vi thay đổi được: Strategy, Template Method, Command"
chapter: 5
status: final
updated: 2026-09-23
---

# 5. Hành vi thay đổi được: Strategy, Template Method, Command

> **Tóm tắt** — Khi một thuật toán có một phần thay đổi, có ba chỗ để đặt phần đó: trong subclass ([Template Method](./appendix-a-glossary.md#template-method)), trong một object riêng ([Strategy](./appendix-a-glossary.md#strategy)), hoặc trong một function. Chương này so sánh ba chỗ đó theo coupling, rồi phân tích [Command](./appendix-a-glossary.md#command), tức khi bản thân *hành động* phải trở thành dữ liệu để xếp hàng, lưu, retry. Sau chương này, bạn chọn được hình thức cho một điểm biến thiên dựa trên việc nó có cần trạng thái, danh tính hay metadata không.
>
> **Tiền đề** — [Chương 2](./02-language-mechanisms.md) (dynamic dispatch, inheritance, closure, sealed type).
>
> **Câu hỏi chương này trả lời**
> - Phần thay đổi của một thuật toán nên nằm ở subclass, object hay function?
> - Vì sao `JdbcTemplate` gần Strategy hơn Template Method?
> - Khi nào một lambda không đủ và cần một Command object thật?

**Luận điểm của chương**: trong Java hiện đại, mặc định đặt phần thay đổi vào function; chỉ nâng lên object khi hành vi cần danh tính, trạng thái hoặc metadata; Template Method là lựa chọn cuối cùng.

## 5.1 Khái niệm & bài toán gốc

Nhiều thuật toán có một khung ổn định và một phần thay đổi. Quy trình xuất báo cáo luôn là "lấy dữ liệu → định dạng → gửi đi", nhưng bước định dạng thay đổi theo CSV, Excel hay PDF. Tính giá luôn là "tổng tiền → khuyến mãi → làm tròn → thuế", nhưng quy tắc làm tròn thay đổi theo thị trường. Nếu phần thay đổi được viết bằng `if` bên trong khung, mỗi biến thể mới là một lần sửa khung, và khung là phần cần ổn định nhất.

Mục tiêu chung là tách phần thay đổi khỏi khung để thêm biến thể không chạm vào khung. Các pattern khác nhau ở **cơ chế** tách: inheritance, composition hay function. Theo chương 2, mỗi cơ chế mang một mức coupling khác nhau. Chương này cũng xét một bài toán gần kề: đôi khi thứ cần tách không phải *cách làm* mà là *việc cần làm*, như một lệnh hoàn tiền phải được lưu lại và thực hiện sau. Đó là lãnh thổ của Command.

## 5.2 Cơ chế hoạt động

### 5.2.1 Strategy: phần thay đổi là một object

Strategy đặt phần thay đổi sau một interface. Khung giữ một tham chiếu tới interface đó và gọi nó ở đúng bước. Implementation được chọn từ bên ngoài, lúc wiring hoặc theo từng lời gọi. Vì khung chỉ biết interface, coupling giữa khung và biến thể chỉ là hợp đồng công khai (2.2.3).

Trong Java 21, Strategy có ba hình thức, và chọn hình thức nào là quyết định thiết kế thật:

- **Lambda**: khi strategy chỉ có một thao tác và không có trạng thái riêng. Đây là Strategy trong trường hợp tối giản, như đã thấy ở 2.2.5.
- **Enum có method riêng cho từng hằng**: khi tập strategy đóng, cần lưu *lựa chọn* vào database hay cấu hình theo tên, và muốn liệt kê được mọi lựa chọn.
- **Class có tên**: khi strategy có nhiều method gắn với nhau, có trạng thái thay đổi, hoặc cần được nhận diện (tên trong log, bean có tên để chọn qua `Map<String, …>`). Chỉ có dependency thì chưa đủ lý do: một lambda tạo trong method `@Bean` bắt được dependency như mọi closure.

Lambda là mặc định vì nó mang ít cấu trúc nhất: không cần đặt tên kiểu, không cần class, và hợp đồng chỉ gồm một signature. Cái giá là lambda không có *danh tính* (không `toString` có nghĩa, không `equals` theo giá trị), không mang *metadata*, và không giữ *trạng thái* thay đổi được. Khi cần một trong ba thứ đó, hãy nâng lên enum hoặc class. Norvig (1996) cũng xếp Strategy, Command và Template Method vào nhóm pattern trở nên đơn giản hơn hẳn khi ngôn ngữ có first-class function (2.1).

### 5.2.2 Template Method: phần thay đổi nằm trong subclass

Template Method đặt khung trong một method `final` của class cha. Khung gọi các method trừu tượng hoặc các [hook method](./appendix-a-glossary.md#hook-method), và class con override chúng. Đây là một dạng [inversion of control](./appendix-a-glossary.md#inversion-of-control): code của class con không gọi khung, mà khung gọi code của class con.

Cái giá đi kèm là toàn bộ coupling của inheritance. Class con phụ thuộc vào *thứ tự* và *điều kiện* mà class cha gọi các hook. Nếu class cha đổi thứ tự, chẳng hạn gọi `format()` trước `validate()`, mọi class con giả định thứ tự cũ đều hỏng mà không có lỗi compile nào. *Effective Java* Item 19 yêu cầu class được thiết kế cho việc mở rộng phải tài liệu hóa chính xác cách nó dùng các method có thể override. Template Method chính là trường hợp cần tài liệu đó nhất, và tài liệu đó dễ bị bỏ qua vì thứ tự gọi hook trông như chi tiết cài đặt.

Template Method còn một giới hạn cứng: biến thể được chọn khi tạo object và không đổi được sau đó. Một object `CsvReportJob` sẽ luôn xuất CSV.

### 5.2.3 Strategy so với Template Method trên trục coupling

Một cách gọn để so sánh: **Template Method là Strategy mà interface bị gộp vào class cha.** Mọi Template Method có thể viết lại thành Strategy bằng cách chuyển các hook thành một interface và truyền interface đó vào constructor. Chiều ngược lại không phải lúc nào cũng làm được, vì một strategy có thể được đổi lúc runtime hoặc dùng chung giữa nhiều khung, trong khi subclass bị cố định lúc tạo object và chỉ thuộc một khung. Khi viết lại như vậy, bạn được ba thứ: đổi strategy lúc runtime, kết hợp nhiều strategy độc lập cho các bước khác nhau (hai bước, mỗi bước ba biến thể: chín subclass so với sáu strategy), và test strategy mà không cần khung. Bạn mất một thứ: với Template Method, hook là `protected` nên chỉ method `final` của khung gọi được chúng, đúng thứ tự; khi hook thành method public của một interface, bất kỳ ai giữ strategy đều gọi được từng bước riêng lẻ, sai thứ tự, và khung không ngăn được.

### 5.2.4 Spring `*Template`: tên là Template, cơ chế là callback

`JdbcTemplate` và `TransactionTemplate` của Spring mang chữ "Template", nhưng bạn không extends chúng. Bạn truyền vào một callback (`RowMapper`, `TransactionCallback`), và class template gọi callback ở đúng bước trong khung: với `JdbcTemplate` là mở connection, chạy, dịch exception, đóng; với `TransactionTemplate` là begin, chạy callback, commit hoặc rollback. Về cơ chế, đó là khung kiểu Template Method nhưng phần thay đổi được truyền vào như Strategy, và thường là một lambda. Spring Framework 6.1 thêm `JdbcClient`, một API fluent mới; `JdbcTemplate` vẫn được hỗ trợ, và chọn API nào không ảnh hưởng luận điểm của chương.

Spring dùng callback cho API mà *code ứng dụng* gọi (`JdbcTemplate`, `TransactionTemplate`), và giữ Template Method cho điểm mở rộng dành cho *người viết tích hợp*, ví dụ các abstract class quản lý transaction mà người viết driver phải extends. Sự phân chia đó trùng với khuyến nghị ở 5.4: Template Method chỉ dành cho framework mà người khác extends.

### 5.2.5 Command: hành động trở thành dữ liệu

Strategy trả lời câu hỏi "làm *thế nào*". Command trả lời câu hỏi "làm *việc gì*": nó biến một yêu cầu thành object mang đủ dữ liệu để thực hiện sau. Khi hành động là một object, bạn làm được những việc không làm được với một lời gọi method: xếp hàng, lưu vào database, log, retry, gửi sang process khác, undo.

Câu hỏi thực tế là khi nào một `Runnable` (một lambda) đủ và khi nào cần một Command thật. Lambda đủ khi hành động được tạo và chạy trong cùng một process, trong vòng đời ngắn, và không ai cần *đọc* nó. Lambda không đủ khi hành động phải:

- **sống sót qua restart**: lambda có thể serialize được, nhưng dạng serialize của nó gắn với class sinh tự động và thứ tự capture của bản build hiện tại, nên deploy phiên bản mới có thể không đọc lại được lệnh cũ; một record chỉ gồm dữ liệu thì không có vấn đề đó;
- **được đọc**: log, audit, hiển thị trong trang admin cần biết "đây là lệnh hoàn tiền 200.000 đồng cho đơn X", còn lambda chỉ có tên class sinh tự động;
- **được nhận dạng**: retry an toàn cần một id để phía nhận loại bỏ trùng lặp.

Trong Java 21, dạng Command thường gặp nhất tách *dữ liệu* khỏi *hành vi*. Mỗi lệnh là một record trong một sealed interface, và một handler dùng `switch` exhaustive để thực hiện. Dữ liệu lưu được và đọc được; hành vi có dependency được inject như mọi bean khác. Để lưu, record được serialize (thường thành JSON) kèm một cột `type` cho biết subtype, để đọc lại đúng record; khi thêm lệnh mới, phải khai báo subtype ở cả `permits` lẫn cấu hình serializer.

## 5.3 Ví dụ thực tế

Bối cảnh: service thanh toán xử lý khoảng 2.000 lệnh hoàn tiền mỗi ngày. Cổng thanh toán đối tác thỉnh thoảng timeout (khoảng 1% lời gọi). Yêu cầu: không mất lệnh nào khi service restart, không hoàn tiền hai lần, và bộ phận chăm sóc khách hàng xem được trạng thái từng lệnh.

**Strategy dạng enum** cho quy tắc làm tròn theo thị trường. Lựa chọn được lưu trong cấu hình thị trường theo tên:

```java
public enum RoundingRule {
    NONE {
        public long apply(long amount) { return amount; }
    },
    NEAREST_THOUSAND {                      // VND: làm tròn tới 1.000 đồng gần nhất
        public long apply(long amount) { return Math.round(amount / 1_000.0) * 1_000; }
    },
    FLOOR_TEN {
        public long apply(long amount) { return Math.floorDiv(amount, 10) * 10; }
    };

    public abstract long apply(long amount);
}
```

**Command** cho lệnh thanh toán. Lệnh là record, được lưu vào bảng outbox, tức một bảng trong cùng database nơi lệnh được ghi *cùng transaction* với thay đổi nghiệp vụ, nên hoặc cả hai được lưu, hoặc không cái nào. Một worker sau đó đọc lệnh ra và thực hiện:

```java
public sealed interface PaymentCommand permits RefundPayment, CapturePayment {
    UUID commandId();                        // dùng làm idempotency key phía cổng thanh toán
}
public record RefundPayment(UUID commandId, OrderId orderId, Money amount, String reason)
        implements PaymentCommand {}
public record CapturePayment(UUID commandId, OrderId orderId, Money amount)
        implements PaymentCommand {}

public final class PaymentCommandHandler {
    private final PaymentOperations payments;

    public PaymentCommandHandler(PaymentOperations payments) {
        this.payments = payments;
    }

    public void handle(PaymentCommand command) {
        String key = command.commandId().toString();
        switch (command) {                   // exhaustive: thêm loại lệnh mới -> lỗi compile ở đây
            case RefundPayment r  -> payments.refund(r.orderId(), r.amount(), key);
            case CapturePayment c -> payments.capture(c.orderId(), c.amount(), key);
        }
    }
}
```

**Khung kiểu Template với callback**: worker dùng `TransactionTemplate` để đánh dấu lệnh đã xong trong cùng transaction với việc cập nhật trạng thái đơn:

```java
public void processBatch(List<StoredCommand> batch) {
    for (StoredCommand stored : batch) {
        try {
            handler.handle(stored.command());            // gọi ra ngoài: không nằm trong transaction DB
        } catch (RuntimeException e) {
            outbox.recordFailure(stored.id(), e);        // lệnh này thử lại ở lượt sau; lệnh khác vẫn chạy
            continue;
        }
        transactionTemplate.execute(status -> {          // phần thay đổi truyền vào như callback
            outbox.markDone(stored.id());
            orders.recordPaymentEvent(stored.command());
            return null;
        });
    }
}
```

Có ba quyết định đáng chú ý. Quy tắc làm tròn là enum chứ không phải lambda, vì lựa chọn phải lưu được theo tên, và tập quy tắc đóng. Lệnh thanh toán là record chứ không phải `Runnable`, vì nó phải sống qua restart, mang `commandId` làm idempotency key, và hiển thị được cho bộ phận chăm sóc khách hàng. Và lời gọi cổng thanh toán nằm *ngoài* transaction database, vì giữ transaction mở trong lúc chờ một hệ thống bên ngoài timeout là cách nhanh nhất để cạn connection pool.

Thiết kế này là *at-least-once*: nếu process chết giữa lời gọi cổng thanh toán và `markDone`, lệnh sẽ được gửi lại sau restart. Yêu cầu "không hoàn tiền hai lần" đứng vững nhờ `commandId` được gửi làm idempotency key: lần gửi thứ hai bị cổng nhận ra và loại bỏ.

## 5.4 Trade-off & so sánh

| Hình thức | Cơ chế | Khi nào thắng | Khi nào thua | Coupling |
|---|---|---|---|---|
| Template Method | Class con override hook trong khung `final` | Framework cần khung bắt buộc và bảo vệ bất biến bằng `protected` | Cần đổi biến thể lúc runtime; nhiều bước biến thiên độc lập (N×M subclass) | Cao: phụ thuộc thứ tự gọi hook |
| Strategy dạng lambda | Functional interface | Một thao tác, không trạng thái, chọn lúc wiring | Cần tên trong log, nhiều method, lưu lựa chọn | Thấp |
| Strategy dạng enum | Mỗi hằng một cài đặt | Tập đóng; lưu lựa chọn theo tên; cần liệt kê | Strategy cần dependency inject hoặc do module khác thêm | Thấp; tập đóng |
| Strategy dạng class | Interface + class có tên | Nhiều method gắn nhau, có trạng thái, cần danh tính (tên trong log, bean có tên) | Chỉ một thao tác đơn giản: class thành boilerplate | Thấp |
| Command dạng record + handler | Dữ liệu tách hành vi, `switch` exhaustive | Cần lưu, retry, audit, idempotency | Hành động ngắn trong process, không ai cần đọc | Thấp; handler phụ thuộc mọi loại lệnh |
| Command dạng lambda (`Runnable`) | Closure | Việc chạy ngay trong executor, vòng đời ngắn | Phải sống qua restart hoặc được đọc | Thấp nhưng mù |

**Khuyến nghị (quan điểm cá nhân)**: tôi bắt đầu bằng lambda, chuyển sang enum khi lựa chọn phải lưu được, chuyển sang class khi strategy cần danh tính, trạng thái, hoặc có nhiều hơn một method. Tôi chỉ dùng Template Method khi viết framework cho người khác extends. Với Command, câu hỏi quyết định là "hành động này có phải sống lâu hơn lời gọi tạo ra nó không". Nếu có, nó là record; nếu không, một lambda là đủ.

## 5.5 Best practices

**Chuyển Template Method thành Strategy khi có từ hai bước biến thiên độc lập.** Hai bước, mỗi bước ba biến thể, cần chín subclass với Template Method nhưng chỉ cần sáu strategy nhỏ với composition (5.2.3). Ngoại lệ: khung framework bắt buộc bảo vệ bất biến mà caller không được phá.

**Lưu enum strategy bằng `name()`, không bằng `ordinal()`.** Ordinal là vị trí khai báo, nên thêm một hằng vào giữa sẽ đổi nghĩa mọi bản ghi cũ. Ngoại lệ: không có; nếu cần mã ngắn, thêm field mã tường minh.

**Tập trung việc chọn strategy vào một chỗ.** Một `Map<Key, Strategy>` nối ở composition root, hoặc một `switch` duy nhất, tốt hơn các chuỗi `if` chọn strategy lặp lại ở nhiều service. Ngoại lệ: khi mỗi service chọn theo một tiêu chí khác nhau (không cùng key), gộp vào một map chung chỉ tạo coupling giả.

**Cho mọi Command một id ổn định, tạo tại lúc sinh lệnh.** Id là idempotency key giúp retry an toàn, và là khóa để audit. Ngoại lệ: lệnh chỉ chạy trong bộ nhớ, không retry. Nếu phía nhận không hỗ trợ idempotency key, trước khi retry phải truy vấn trạng thái giao dịch theo id, và chỉ gửi lại khi phía nhận xác nhận chưa có giao dịch.

**Đặt lời gọi hệ thống bên ngoài ngoài transaction database.** Transaction mở trong lúc chờ mạng giữ connection và lock trong suốt thời gian timeout. Ngoại lệ: tài nguyên thật sự tham gia cùng transaction (cùng database). Với mọi hệ thống bên ngoài khác, ghi lệnh vào outbox trong transaction và gọi ra ngoài sau khi commit, như 5.3.

## 5.6 Lỗi thường gặp trong production

**Subclass hỏng khi khung đổi thứ tự bước.** *Triệu chứng*: sau một refactor ở class cha, một loại báo cáo xuất ra file rỗng, dù không có lỗi compile. *Nguyên nhân gốc*: class con giả định hook `prepare()` luôn được gọi trước `format()`, và giả định đó không được tài liệu hóa. *Phát hiện*: test cho từng subclass chạy qua khung thật, không mock khung. *Khắc phục*: chuyển sang Strategy với hợp đồng tường minh, hoặc tài liệu hóa thứ tự gọi theo Item 19.

**Mất việc cần làm khi restart.** *Triệu chứng*: sau deploy, một số lệnh hoàn tiền không bao giờ được thực hiện. *Nguyên nhân gốc*: lệnh được giữ dưới dạng `Runnable` trong hàng đợi bộ nhớ của executor; restart xóa hàng đợi. *Phát hiện*: đối soát số lệnh tạo và số lệnh hoàn tất; metric kích thước hàng đợi bị reset về 0 sau deploy. *Khắc phục*: biến lệnh thành record lưu trong outbox (5.3).

**Hoàn tiền hai lần sau timeout.** *Triệu chứng*: khách hàng nhận hai lần tiền hoàn cho một yêu cầu. *Nguyên nhân gốc*: retry sau timeout không mang idempotency key, và lần gọi đầu thực ra đã thành công. *Phát hiện*: đối soát giao dịch hoàn theo `orderId`; log retry kèm key. *Khắc phục*: dùng `commandId` làm idempotency key, như ở 5.3.

**Enum lưu bằng ordinal đổi nghĩa dữ liệu cũ.** *Triệu chứng*: sau khi thêm một quy tắc làm tròn, các thị trường cũ bỗng dùng quy tắc khác. *Nguyên nhân gốc*: cột database lưu `ordinal()`, và hằng mới được chèn vào giữa. *Phát hiện*: kiểm tra mapping của JPA (theo Jakarta Persistence, enum không có `@Enumerated` hoặc không chỉ định kiểu được map theo `ORDINAL`); test đọc lại dữ liệu cũ. *Khắc phục*: dùng `EnumType.STRING` hoặc một mã tường minh, rồi migrate dữ liệu.

## 5.7 Câu hỏi Senior/Architect

1. **Viết lại một Template Method thành Strategy. Bạn được gì, mất gì?** — Đổi runtime, kết hợp độc lập, test riêng; mất khả năng bảo vệ bất biến qua `protected`.
2. **Vì sao `JdbcTemplate` không phải Template Method theo nghĩa GoF?** — Không extends; truyền callback; khung + Strategy.
3. **Khi nào Strategy nên là enum thay vì lambda hay class?** — Tập đóng; lưu lựa chọn theo tên; liệt kê; không cần dependency.
4. **Một lambda `Runnable` có phải Command không? Khi nào nó không đủ?** — Có về ý tưởng; không đủ khi cần bền vững, đọc được, id, retry.
5. **Vì sao tách Command thành record dữ liệu và handler?** — Dữ liệu lưu/serialize được; handler có dependency; exhaustiveness khi thêm loại lệnh.
6. **Thiết kế retry an toàn cho một lệnh gọi hệ thống bên ngoài.** — Id tạo lúc sinh lệnh; idempotency phía nhận; outbox; gọi ngoài transaction.
7. **Strategy và State khác nhau thế nào?** — Ai chọn implementation, có transition hay không (xem chương 8).

## Nguồn tham khảo

- Gamma, Helm, Johnson, Vlissides — *Design Patterns*, 1994.
- Bloch — *Effective Java*, 3rd ed., 2018, Item 19.
- Jakarta Persistence 3.1 javadoc — `@Enumerated`. https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/enumerated (truy cập 2026-09-23)
- Baeldung — "A Guide to Spring 6 JdbcClient API" (về phiên bản giới thiệu `JdbcClient`). https://www.baeldung.com/spring-6-jdbcclient-api (truy cập 2026-09-23)
- Norvig — "Design Patterns in Dynamic Languages", 1996. https://norvig.com/design-patterns/ (truy cập 2026-09-23)
