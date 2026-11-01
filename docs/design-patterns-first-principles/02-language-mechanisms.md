---
title: "Nguyên liệu ngôn ngữ: dispatch, composition, closure, sum type"
chapter: 2
status: final
updated: 2026-09-23
---

# 2. Nguyên liệu ngôn ngữ: dispatch, composition, closure, sum type

> **Tóm tắt** — Pattern GoF được lắp từ một số ít cơ chế ngôn ngữ: [dynamic dispatch](./appendix-a-glossary.md#dynamic-dispatch), [composition](./appendix-a-glossary.md#composition), [inheritance](./appendix-a-glossary.md#inheritance), và ở Java hiện đại thêm [closure](./appendix-a-glossary.md#closure) và [sum type](./appendix-a-glossary.md#sum-type). Hiểu các cơ chế này thì thấy được vì sao một pattern có hình dạng như sách vẽ, và khi nào ngôn ngữ đã làm thay phần lớn công việc. Sau chương này, bạn chọn được cơ chế nền cho một điểm biến thiên (subclass, lambda hay sealed type) dựa trên thứ sẽ thay đổi, thay vì dựa trên pattern mình nhớ.
>
> **Tiền đề** — [Chương 1](./01-forces-and-indirection.md): lực thiết kế, trục thay đổi, indirection.
>
> **Câu hỏi chương này trả lời**
> - Java chọn method nào để chạy, và bẫy nào nằm ở đó?
> - Vì sao inheritance là dạng coupling mạnh nhất trong các cách dùng lại code qua API?
> - Khi ngôn ngữ có lambda và sealed type, pattern nào co lại, và cái gì còn lại?

**Luận điểm của chương**: phần lớn *hình dạng class* của pattern GoF là hệ quả giới hạn của C++ thời 1994; với lambda và sealed type, cái còn lại của nhiều pattern là ý tưởng, không phải cấu trúc.

## 2.1 Khái niệm & bài toán gốc

Sách GoF phát hành năm 1994, với ví dụ viết chủ yếu bằng C++ và một phần bằng Smalltalk. C++ lúc đó chưa có lambda: function pointer không mang theo trạng thái, còn function object thì phải khai báo thành một class có tên. Vì vậy cách phổ biến nhất để truyền "một hành vi có trạng thái" là truyền một object có virtual method, và trong sách, Strategy, Command và Template Method đều được trình bày dưới dạng class, dù ý tưởng của chúng chỉ là "truyền một đoạn code". Smalltalk thì đã có block (closure), nên với nó giới hạn này không tồn tại; điều đó càng cho thấy hình dạng class là hệ quả của ngôn ngữ, không phải của ý tưởng.

Năm 1996, Peter Norvig trình bày "Design Patterns in Dynamic Languages" và lập luận rằng 16 trong 23 pattern GoF có cách hiện thực đơn giản hơn về chất trong Lisp hoặc Dylan, ít nhất với một số cách dùng. Ông nhóm chúng theo cơ chế giúp đơn giản hóa; ba nhóm lớn nhất là first-class type (Abstract Factory, Factory Method, State, Proxy, Chain of Responsibility, Flyweight), [first-class function](./appendix-a-glossary.md#first-class-function) (Command, Strategy, Template Method, Visitor), macro (Interpreter, Iterator). Con số này được trích lại rộng rãi; ở đây nó được dẫn theo slide gốc trên norvig.com, nhưng chưa đối chiếu từng chữ.

Vấn đề mà chương này giải quyết: nếu bạn chỉ biết hình dạng pattern, bạn sẽ viết lại bằng tay những thứ ngôn ngữ đã có. Nếu bạn biết cơ chế bên dưới, bạn thấy được pattern nào chỉ còn là một dòng lambda, và pattern nào vẫn cần cấu trúc thật.

## 2.2 Cơ chế hoạt động

### 2.2.1 Dynamic dispatch và mô hình vtable

Khi viết `policy.discountCents(order)`, Java phải quyết định chạy code nào. Với method instance không `private`, không `static`, không `final`, quyết định được đưa ra lúc runtime dựa trên kiểu thật của object mà `policy` trỏ tới, gọi là *receiver* của lời gọi. Đó là dynamic dispatch, nền tảng của [polymorphism](./appendix-a-glossary.md#polymorphism).

Một mô hình khái niệm đủ dùng là [vtable](./appendix-a-glossary.md#vtable): mỗi class có một bảng ánh xạ từ method tới cài đặt; class con sao chép bảng của class cha rồi ghi đè các ô nó override. Lời gọi method tra bảng của kiểu runtime. JIT của HotSpot tối ưu phần lớn các lời gọi này (nằm ngoài phạm vi bộ tài liệu), nhưng mô hình vtable vẫn dự đoán đúng *hành vi*: method nào chạy phụ thuộc vào kiểu runtime của receiver, và **chỉ receiver**.

### 2.2.2 Single dispatch và bẫy overloading

Chữ "chỉ receiver" là nguồn gốc của một bẫy phổ biến. Overloading (nhiều method cùng tên, khác kiểu tham số) được chọn lúc compile theo kiểu *khai báo* của tham số. Đây là [static dispatch](./appendix-a-glossary.md#static-dispatch):

```java
sealed interface Shape permits Circle, Square {}
record Circle(double radius) implements Shape {}
record Square(double side) implements Shape {}

class Renderer {
    void draw(Shape s)  { System.out.println("generic shape"); }
    void draw(Circle c) { System.out.println("circle"); }
}

Shape s = new Circle(1.0);
new Renderer().draw(s); // in "generic shape": overload được chọn theo kiểu khai báo Shape
```

Java là ngôn ngữ single dispatch: chọn cài đặt theo kiểu runtime của một object (receiver), còn tham số chỉ tham gia qua kiểu compile-time. Khi bài toán cần chọn theo kiểu runtime của *hai* object, gọi là [double dispatch](./appendix-a-glossary.md#double-dispatch), Java không có sẵn. Visitor (chương 9) là cách giả lập nó bằng hai lời gọi dynamic dispatch nối tiếp nhau. Pattern matching (2.2.6) là cách thứ hai, và từ Java 21 thường là cách gọn hơn: `switch` trên một record ghép cả hai giá trị, ví dụ `case Pair(Circle c, Square s)`, chọn nhánh theo kiểu runtime của cả hai.

### 2.2.3 Inheritance và composition: hai cách dùng lại code

GoF nêu hai nguyên tắc ngay trong chương đầu: "Program to an interface, not an implementation" và "Favor object composition over class inheritance". Lý do đứng sau nguyên tắc thứ hai là cơ chế, không phải khẩu vị.

Khi class con extends class cha, nó nhận cả interface lẫn *cài đặt* của cha, và các method của cha gọi nhau qua dynamic dispatch, nên có thể gọi vào code của con. Vì vậy class con phụ thuộc không chỉ vào những gì cha hứa, mà vào cách cha được viết bên trong. Joshua Bloch minh họa điều này trong *Effective Java* (Item 18) bằng một `HashSet` đếm số phần tử được thêm vào:

```java
public class InstrumentedHashSet<E> extends HashSet<E> {
    private int addCount = 0;

    @Override public boolean add(E e) { addCount++; return super.add(e); }

    @Override public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);  // cài đặt của cha lại gọi add() cho từng phần tử
    }

    public int getAddCount() { return addCount; }
}
// s.addAll(List.of("a", "b", "c")); s.getAddCount() == 6, không phải 3
```

`addAll` mà `HashSet` nhận lại từ `AbstractCollection` gọi `add` cho từng phần tử, và vì `add` đã bị override, mỗi phần tử bị đếm hai lần. `HashSet` không hứa giữ hành vi này: nó chỉ tình cờ nhận cài đặt của `AbstractCollection`, và một phiên bản sau có thể override `addAll` mà không đổi signature nào. Việc method của class cha gọi method khác của chính nó như vậy gọi là *self-use*, và đó chính là kênh để thay đổi bên trong cha lan xuống con. Vấn đề chung có tên là [fragile base class](./appendix-a-glossary.md#fragile-base-class), được Mikhajlov và Sekerinski nghiên cứu hệ thống ở ECOOP 1998: class cha đổi cài đặt nội bộ, không đổi signature nào, vẫn làm hỏng class con.

Từ đó suy ra: inheritance là dạng coupling mạnh nhất trong số các cách dùng lại code qua API, vì class con coupled với cả hợp đồng lẫn cài đặt của cha, và coupling qua cài đặt thì compiler không kiểm tra. Composition cắt phần coupling thứ hai bằng một cơ chế cụ thể: khi `addAll` của object bên trong gọi `add`, lời gọi đó đi tới `this` của chính object bên trong, không quay về object bọc. Self-use của object được bọc vì vậy không bao giờ chạy vào code của bạn, và mỗi phần tử chỉ được đếm một lần. Cái giá là phải viết các method forward. Kotlin giảm cái giá này ở mức cú pháp bằng [delegation](./appendix-a-glossary.md#delegation): `class CountingSet<E>(inner: MutableSet<E>) : MutableSet<E> by inner` để compiler sinh sẵn mọi method forward, và bạn chỉ override những method cần đếm.

### 2.2.4 Nominal và structural typing

Java dùng [nominal typing](./appendix-a-glossary.md#nominal-typing): một class chỉ là `DiscountPolicy` nếu nó khai báo `implements DiscountPolicy`. Hệ quả: muốn dùng một class của thư viện bên thứ ba ở chỗ cần interface của bạn, bạn phải viết một lớp bọc. Đó chính là Adapter (chương 7). Chỉ khi interface đích có đúng một method, Java mới cho bạn bỏ qua lớp bọc có tên bằng một method reference, như `DiscountPolicy p = vendorCalc::computeDiscount;`.

Go và TypeScript dùng cách khác. Go cho phép một type thỏa mãn interface một cách ngầm, chỉ cần có đủ method, không cần từ khóa `implements`. TypeScript xét tương thích kiểu theo cấu trúc ([structural typing](./appendix-a-glossary.md#structural-typing)). Trong hai ngôn ngữ này, *bên dùng* có thể định nghĩa interface hẹp mà nó cần, và các type đã có tự động thỏa mãn, nên nhiều Adapter trở thành không cần thiết. Điều này chỉ đúng khi type có sẵn đã có method trùng tên và trùng signature; nếu thư viện gọi là `Compute(amount)` còn bạn cần `Discount(order)`, Go và TypeScript vẫn cần một Adapter. Đây là ví dụ rõ về luận điểm của chương: ý tưởng "bên dùng phụ thuộc vào hợp đồng nó cần" vẫn giữ nguyên, nhưng cấu trúc class thì biến mất.

### 2.2.5 Closure: object có đúng một method

Một lambda trong Java là một object implement một functional interface. Khi nó bắt biến từ scope bên ngoài, nó là một closure, về bản chất tương đương một object có một method và vài field `final` (Java yêu cầu biến được bắt là effectively final). Tham chiếu không đổi, nhưng object mà nó trỏ tới, kể cả `this`, vẫn có thể thay đổi:

```java
int threshold = 500_000;                       // được bắt vào closure
DiscountPolicy bigOrder = order ->
        order.subtotalCents() >= threshold ? order.subtotalCents() / 10 : 0;
```

Đoạn này là một Strategy hoàn chỉnh, không cần class có tên. Những pattern mà Norvig xếp vào nhóm first-class function (Strategy, Command, Template Method; Visitor để chương 9) thu nhỏ lại như vậy khi hành vi không có trạng thái riêng và chỉ có một thao tác. Chúng cần quay lại dạng class khi hành vi cần nhiều method, cần danh tính, hoặc cần mang metadata; chương 5 phân tích ranh giới này.

### 2.2.6 Sum type: sealed interface + record + pattern matching

Công cụ thứ hai của Java hiện đại là sum type: một kiểu mà mọi giá trị thuộc đúng một trong một tập case đóng. Java lắp nó từ ba nhóm tính năng: record, sealed type và pattern matching:

| Tính năng | JEP | GA |
|---|---|---|
| [Record](./appendix-a-glossary.md#record) | JEP 395 | JDK 16 |
| [Sealed](./appendix-a-glossary.md#sealed-type) class/interface | JEP 409 | JDK 17 |
| Pattern matching cho `instanceof` | JEP 394 | JDK 16 |
| Record pattern | JEP 440 | JDK 21 |
| [Pattern matching](./appendix-a-glossary.md#pattern-matching) cho `switch` | JEP 441 | JDK 21 |

Điểm quan trọng là [exhaustiveness](./appendix-a-glossary.md#exhaustiveness). Theo JEP 441, `switch` dùng pattern (dù là expression hay statement) phải phủ hết mọi giá trị có thể. Với sealed type, compiler biết danh sách subtype từ `permits`, nên khi bạn thêm một subtype mới, mọi `switch` không có `default` sẽ ngừng compile cho đến khi được cập nhật. Hướng dẫn exhaustiveness của Project Amber mô tả đây là hành vi có chủ đích. Để phòng trường hợp code được compile riêng rẽ và gặp subtype mới lúc runtime, compiler sinh thêm một nhánh ngầm ném `MatchException`.

Đây là thay đổi lớn cho thiết kế. Trước Java 21, compiler chỉ ép được exhaustiveness trên enum: từ JDK 14 (JEP 361), switch expression trên enum không có `default` phải phủ mọi hằng. Nhưng mọi hằng của một enum có chung một bộ field. Khi mỗi case mang dữ liệu có hình dạng riêng, Visitor là cách duy nhất để compiler chỉ ra mọi chỗ cần sửa khi thêm case. Giờ việc đó có sẵn trong ngôn ngữ.

## 2.3 Ví dụ thực tế

Bối cảnh: tính phí vận chuyển cho ba phương thức giao hàng ở trang checkout. Cả ba phương thức do team checkout sở hữu; không module nào bên ngoài thêm phương thức. Có hai loại thay đổi dự kiến: (a) thêm phương thức giao hàng mới, khoảng một lần mỗi năm; (b) thêm phép tính mới trên phương thức giao hàng (ước tính ngày giao, kiểm tra khả dụng theo vùng), khoảng một lần mỗi quý.

**Cách 1 — dynamic dispatch trên hierarchy mở:**

```java
public interface ShippingMethod {
    long feeCents(Parcel p);
}
public record Standard() implements ShippingMethod {
    public long feeCents(Parcel p) { return 15_000 + p.weightGrams() * 2; }
}
public record Express(boolean sameDay) implements ShippingMethod {
    public long feeCents(Parcel p) { return (sameDay ? 60_000 : 35_000) + p.weightGrams() * 4; }
}
public record PickUp(String storeId) implements ShippingMethod {
    public long feeCents(Parcel p) { return 0; }
}
```

**Cách 2 — sealed type + switch exhaustive:**

```java
public sealed interface ShippingMethod permits Standard, Express, PickUp {}
public record Standard() implements ShippingMethod {}
public record Express(boolean sameDay) implements ShippingMethod {}
public record PickUp(String storeId) implements ShippingMethod {}

public final class ShippingFees {
    public static long feeCents(ShippingMethod m, Parcel p) {
        return switch (m) {
            case Standard s             -> 15_000 + p.weightGrams() * 2;
            case Express(boolean sameDay) -> (sameDay ? 60_000 : 35_000) + p.weightGrams() * 4;
            case PickUp pu              -> 0;
            // không có default: thêm subtype mới -> lỗi compile ở đây, có chủ đích
        };
    }
}
```

Với thay đổi (b), thêm phép tính mới, cách 1 buộc bạn thêm method vào interface và sửa cả ba record, còn cách 2 chỉ cần viết thêm một hàm `estimatedDays(ShippingMethod)` với một `switch` mới, không chạm vào record nào. Với thay đổi (a), thêm phương thức mới, cách 1 chỉ cần thêm một class, còn cách 2 buộc sửa mọi `switch`, nhưng compiler chỉ ra từng chỗ phải sửa. Dữ liệu ở đây cho thấy (b) xảy ra thường gấp bốn lần (a), và tập phương thức do team sở hữu, nên cách 2 hợp với trục thay đổi thật hơn. Nếu đối tác vận chuyển có thể tự cắm phương thức mới qua plugin, kết luận sẽ đảo ngược, vì sealed buộc mọi subtype nằm trong code của bạn. Đây là một phiên bản thu nhỏ của [expression problem](./appendix-a-glossary.md#expression-problem), được phân tích đầy đủ ở chương 9.

## 2.4 Trade-off & so sánh

| Cơ chế nền | Dễ thêm | Khó thêm | Khi nào thắng | Khi nào thua |
|---|---|---|---|---|
| Dynamic dispatch, hierarchy mở | Case mới (class mới), kể cả từ module khác | Operation mới (phải sửa mọi class) | Plugin, thư viện cho bên ngoài mở rộng; tập case không do bạn kiểm soát | Operation mới đến thường xuyên; logic rải trong nhiều class |
| Sealed type + switch | Operation mới (hàm mới) | Case mới (sửa mọi switch, compiler chỉ chỗ) | Tập case đóng, do bạn sở hữu; nhiều phép tính trên cùng dữ liệu | Bên ngoài cần thêm case; hàng chục switch cần sửa mỗi lần |
| Lambda / closure | Hành vi mới tại chỗ dùng | Hành vi nhiều method, có trạng thái | Hành vi một thao tác, không trạng thái, cấu hình lúc wiring | Cần tên, metadata, serialize, debug theo tên class |
| Inheritance cài đặt | Tái dùng code của cha nhanh | Đổi cài đặt cha an toàn | Class cha được thiết kế và tài liệu hóa cho việc mở rộng (Item 19) | Class cha của thư viện khác, không hứa gì về self-use |

**Khuyến nghị (quan điểm cá nhân)**: trong Java 21 tôi đi theo thứ tự lambda → sealed + switch → interface mở → inheritance cài đặt, vì mỗi bước sau thêm một tầng cấu trúc: một class có tên, rồi một hierarchy, rồi coupling vào cài đặt. Tôi chỉ trả phần cấu trúc đó khi trục thay đổi đòi hỏi. Cụ thể, nếu thứ thay đổi là *một hành vi* thì bắt đầu từ lambda; nếu thứ thay đổi là *tập case của dữ liệu* thì so sánh sealed + switch với interface mở theo bảng trên. Hai điều có thể khiến tôi đổi thứ tự. Nếu case do module khác hoặc team khác thêm vào, interface mở thắng sealed, vì sealed buộc mọi subtype nằm cùng module (hoặc cùng package, nếu dự án không dùng JPMS như phần lớn ứng dụng Spring Boot). Nếu hành vi cần nhiều method gắn chặt với nhau, một class có tên dễ đọc hơn một nhóm lambda.

Norvig đúng khi nói nhiều pattern "biến mất", nhưng chỉ phần cấu trúc biến mất. Câu hỏi thiết kế vẫn còn nguyên: điểm biến thiên đặt ở đâu, ai được thêm case, cái gì phải ổn định. Một lambda đặt sai trục thay đổi gây hại không kém một class Strategy đặt sai trục.

## 2.5 Best practices

**Mặc định dùng composition, chỉ extends class được thiết kế để mở rộng.** Composition chỉ phụ thuộc vào hợp đồng công khai, còn inheritance phụ thuộc cả vào cài đặt (2.2.3). Ngoại lệ: framework cung cấp class cha có tài liệu rõ về hook, ví dụ các abstract class trong JDK được thiết kế cho việc này.

**Khai báo class `final` (hoặc sealed) mặc định.** *Effective Java* Item 19 khuyên thiết kế và tài liệu hóa cho việc mở rộng, hoặc cấm nó. `final` biến quyết định đó thành tường minh, và bỏ `final` sau này không làm hỏng client nào. Ngoại lệ: class cần subclass proxy của framework (CGLIB không subclass được class `final`, xem chương 6).

**Không overload method theo các kiểu trong cùng một hierarchy.** Overload được chọn theo kiểu khai báo (2.2.2), nên kết quả phụ thuộc vào kiểu biến tại chỗ gọi chứ không phải vào object. Hãy dùng tên khác nhau hoặc một `switch` trên sealed type. Ngoại lệ: overload theo các kiểu không liên quan nhau (`write(String)` và `write(byte[])`).

**Không thêm `default` vào `switch` trên sealed type do bạn sở hữu.** `default` nuốt mọi case mới và tắt cảnh báo mà exhaustiveness mang lại. Ngoại lệ: sealed type của thư viện khác mà bạn không muốn build bị gãy khi thư viện nâng cấp.

## 2.6 Lỗi thường gặp trong production

**Overload chọn nhầm handler.** *Triệu chứng*: event loại `RefundEvent` được xử lý bởi handler chung cho `OrderEvent`, dù có method `handle(RefundEvent)`. *Nguyên nhân gốc*: biến được khai báo kiểu `OrderEvent`, nên overload chọn lúc compile. *Phát hiện*: log hoặc metric theo tên handler cho thấy handler chung nhận cả loại event cụ thể. *Khắc phục*: chuyển sang `switch` pattern trên sealed type hoặc dispatch qua method của chính event.

**Fragile base class sau khi nâng cấp thư viện.** *Triệu chứng*: sau khi nâng phiên bản thư viện, không có lỗi compile nào nhưng số đếm hay cache của class con sai. *Nguyên nhân gốc*: class con override method của class thư viện và phụ thuộc vào cách các method của cha gọi nhau. *Phát hiện*: test so sánh hành vi trước/sau khi nâng cấp; trong code, tìm các class extends class không thuộc codebase của bạn. *Khắc phục*: chuyển sang composition + forwarding.

**`default` nuốt case mới.** *Triệu chứng*: phương thức giao hàng mới bị tính phí 0 hoặc ném lỗi chung chung ở production. *Nguyên nhân gốc*: `switch` có `default`, nên thêm subtype không gây lỗi compile. *Phát hiện*: grep `default ->` trong các switch trên sealed type; review khi thêm subtype. *Khắc phục*: bỏ `default`, để compiler liệt kê các chỗ phải sửa.

**Lambda giữ object sống lâu hơn dự kiến.** *Triệu chứng*: heap tăng dần, heap dump cho thấy các object `Session`/`Request` bị giữ lại. *Nguyên nhân gốc*: lambda đăng ký làm listener đã bắt `this` hoặc một object lớn, và listener không bao giờ được gỡ. *Phát hiện*: dominator tree trong heap dump trỏ về danh sách listener. *Khắc phục*: chỉ bắt dữ liệu cần thiết; gỡ listener theo lifecycle (chương 10).

## 2.7 Câu hỏi Senior/Architect

1. **Java là single dispatch nghĩa là gì, và nó ảnh hưởng thế nào tới thiết kế?** — Chỉ kiểu runtime của receiver quyết định; overload theo kiểu compile-time; double dispatch cần Visitor hoặc pattern matching.
2. **Chứng minh inheritance là coupling mạnh hơn composition.** — Phụ thuộc cài đặt qua self-use, ví dụ InstrumentedHashSet; compiler không bắt được; với composition, self-use của object bên trong không quay về object bọc.
3. **Norvig nói 16/23 pattern đơn giản hơn trong ngôn ngữ động. Điều đó có nghĩa pattern vô dụng không?** — Cấu trúc biến mất, câu hỏi thiết kế còn; phân loại theo cơ chế (first-class function, type, macro).
4. **Khi nào chọn sealed + switch thay vì interface có method?** — Tập case đóng và do mình sở hữu; operation mới đến thường hơn case mới; exhaustiveness là lợi ích.
5. **Go không cần `implements`. Điều đó thay đổi gì về Adapter và DIP?** — Bên dùng định nghĩa interface hẹp; không cần lớp bọc; hướng phụ thuộc vẫn cần thiết kế.
6. **Lambda và class Strategy khác nhau những gì ngoài cú pháp?** — Danh tính, tên trong stack trace, số method, trạng thái, khả năng serialize/metadata.
7. **Vì sao compiler sinh nhánh ném `MatchException` dù switch đã exhaustive?** — Separate compilation; subtype mới xuất hiện lúc runtime; lưới an toàn, không thay cho kiểm tra compile-time.

## Nguồn tham khảo

- Gamma, Helm, Johnson, Vlissides — *Design Patterns*, 1994, chương 1. https://www.cs.virginia.edu/~horton/cs494/info/gof-chap1.pdf (truy cập 2026-09-23)
- Norvig — "Design Patterns in Dynamic Languages", 1996. https://norvig.com/design-patterns/ (truy cập 2026-09-23)
- Mikhajlov, Sekerinski — "A Study of the Fragile Base Class Problem", ECOOP'98. https://link.springer.com/chapter/10.1007/BFb0054099 (truy cập 2026-09-23)
- Bloch — *Effective Java*, 3rd ed., 2018, Item 18, Item 19.
- JEP 394, 395, 409, 440, 441. https://openjdk.org/jeps/441 (truy cập 2026-09-23)
- Project Amber — Exhaustiveness guide. https://openjdk.org/projects/amber/guides/exhaustiveness-guide (truy cập 2026-09-23)
- Kotlin docs — Delegation. https://kotlinlang.org/docs/delegation.html (truy cập 2026-09-23)
- A Tour of Go — Interfaces are implemented implicitly. https://go.dev/tour/methods/10 (truy cập 2026-09-23)
- TypeScript Handbook — Type Compatibility. https://www.typescriptlang.org/docs/handbook/type-compatibility.html (truy cập 2026-09-23)
