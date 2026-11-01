---
title: "Tạo object: Factory, Builder, Singleton"
chapter: 4
status: final
updated: 2026-09-23
---

# 4. Tạo object: Factory, Builder, Singleton

> **Tóm tắt** — `new` gắn bên gọi với ba quyết định cùng lúc: class cụ thể, signature của constructor, và chính sách "mỗi lần một instance mới". Chương này đi qua các cách tách việc khởi tạo: [static factory method](./appendix-a-glossary.md#static-factory-method), [Factory Method](./appendix-a-glossary.md#factory-method), [Abstract Factory](./appendix-a-glossary.md#abstract-factory), [Builder](./appendix-a-glossary.md#builder), [Singleton](./appendix-a-glossary.md#singleton). Chương cũng chỉ ra cái nào vẫn còn giá trị khi đã có DI container, cái nào không. Sau chương này, bạn chọn được cách tạo object dựa trên thứ thực sự cần giấu: class cụ thể, quy trình dựng, hay số lượng instance.
>
> **Tiền đề** — [Chương 2](./02-language-mechanisms.md) (inheritance, closure), [Chương 3](./03-dependency-direction.md) (DI, scope, composition root).
>
> **Câu hỏi chương này trả lời**
> - Khi nào `new` trở thành coupling có hại?
> - Factory Method, Abstract Factory và static factory khác nhau ở cơ chế nào?
> - Vì sao Singleton tự viết gần như luôn thua scope của container?

**Luận điểm của chương**: trong ứng dụng có DI container, Singleton tự viết hầu như luôn là dấu hiệu thiết kế sai, Abstract Factory chỉ đáng viết khi họ object được chọn theo dữ liệu của từng request; static factory và Builder thì vẫn đáng dùng.

## 4.1 Khái niệm & bài toán gốc

Lời gọi `new JdbcOrderRepository(dataSource)` chứa ba quyết định. Thứ nhất, *class nào* được dùng. Thứ hai, *cần gì để dựng nó*, tức signature của constructor. Thứ ba, *chính sách instance*: mỗi lần gọi là một object mới. Bên gọi `new` bị coupled với cả ba. Khi một trong ba quyết định có trục thay đổi riêng, `new` trở thành chỗ thay đổi lan ra.

Mỗi pattern tạo object giấu một trong ba quyết định đó. Factory Method và Abstract Factory giấu class cụ thể. Builder giấu quy trình dựng khi quy trình đó phức tạp. Singleton giấu chính sách instance. Static factory method giấu một phần của cả ba. Câu hỏi đúng trước khi chọn pattern là: quyết định nào trong ba cái đang thay đổi?

Chương 3 đã chuyển phần lớn quyết định thứ nhất về composition root: container quyết định class nào được inject. Vì vậy trong một ứng dụng có container, phạm vi còn lại của các pattern tạo object hẹp hơn nhiều so với lúc GoF viết sách. Nhưng container chỉ tạo *bean*: object sống lâu, số lượng ít, dựng từ cấu hình lúc khởi động. Value object và request như `Money` hay `PaymentRequest` được tạo mỗi lần gọi từ dữ liệu runtime, nên container không thay được static factory và Builder. Đó là lý do hai cách này vẫn đứng vững.

## 4.2 Cơ chế hoạt động

### 4.2.1 Static factory method

*Effective Java* Item 1 khuyên cân nhắc static factory method thay cho constructor. Bloch nêu năm lợi thế; ba lợi thế quan trọng nhất ở đây là những khả năng mà constructor không có. Nó **có tên**, nên `Money.ofMinorUnits(...)` và `Money.parse(...)` không phải phân biệt nhau bằng thứ tự tham số. Nó **không bắt buộc tạo object mới**, nên có thể trả về instance đã cache. Và nó **có thể trả về subtype**, như `List.of(...)` (từ Java 9): bên gọi chỉ biết `List`, còn class cài đặt thật là chi tiết mà spec không cam kết.

Static factory method không phải là pattern Factory Method của GoF. Nó không dùng inheritance và không có điểm mở rộng: class cụ thể vẫn được chọn cố định bên trong method. Nó giấu *quyết định*, không tạo *trục thay đổi*.

### 4.2.2 Factory Method: tạo object qua subclass

Factory Method của GoF là một method trong class cha, class con override để quyết định tạo loại object nào. Về cơ chế, đây là [Template Method](./appendix-a-glossary.md#template-method) (chương 5) với bước bị override là bước tạo object. Vì dựa trên inheritance, nó mang theo toàn bộ coupling đã phân tích ở 2.2.3: class con phụ thuộc vào thời điểm và cách class cha gọi method tạo.

Trong Java hiện đại, phần lớn trường hợp dùng Factory Method có thể thay bằng một `Supplier<T>` hoặc một function truyền vào constructor. Ý tưởng "để bên ngoài quyết định tạo gì" vẫn giữ, nhưng không cần subclass. Factory Method còn đáng dùng khi bạn *viết framework*, nơi class cha là khung mà người dùng buộc phải extends, và các abstract class của framework cần tạo ra object theo loại của subclass.

### 4.2.3 Abstract Factory: đảm bảo một họ object đi cùng nhau

Abstract Factory là interface tạo ra *nhiều* loại object liên quan. Giá trị của nó không nằm ở việc giấu class cụ thể (DI đã làm việc đó), mà ở **tính nhất quán của họ**: nếu hệ thống chạy cho thị trường Việt Nam, cổng thanh toán, cách tính thuế và bảng phí vận chuyển phải cùng là của Việt Nam. Trộn cổng thanh toán Việt Nam với thuế Thái Lan là lỗi không compiler nào bắt được. Abstract Factory biến "đi cùng nhau" thành một kiểu: bạn không thể lấy thuế mà không lấy qua cùng factory với cổng thanh toán.

Khi họ object được chọn một lần lúc khởi động (một deployment cho một thị trường), cấu hình container theo profile làm việc này tốt hơn, với điều kiện cả họ nằm trong một `@Configuration` gắn một profile duy nhất: cả họ bật hoặc tắt cùng nhau, và vì context chỉ chứa một họ nên không có họ nào khác để inject nhầm. Khi đó Abstract Factory tự viết là thừa. Nó chỉ còn cần thiết khi họ object được chọn **lúc runtime, theo từng request**, ví dụ một deployment phục vụ nhiều thị trường. Một factory có kiểu cụ thể như vậy cũng khác Service Locator (3.2.5) ở hai điểm: nó chỉ trả về được đúng những kiểu nó khai báo, và nó hiện trên constructor của bên dùng, nên dependency không bị giấu.

### 4.2.4 Builder: khi quy trình dựng là thứ cần giấu

Một class có hai tham số bắt buộc và năm tham số tùy chọn dẫn tới "telescoping constructor": sáu constructor overload chồng lên nhau, và lời gọi `new PaymentRequest(id, amount, null, null, 5, true, null)` không ai đọc được. *Effective Java* Item 2 khuyên dùng Builder trong trường hợp này. Builder tích lũy tham số qua các method có tên, rồi kiểm tra ràng buộc và tạo object bất biến trong một lần gọi `build()`.

Điểm cơ chế quan trọng là **Builder chỉ cho object ra đời sau khi `build()` kiểm tra xong ràng buộc**. So với JavaBeans pattern (constructor rỗng + setter), nơi object đã tồn tại và bị dùng được trước khi set đủ field, đây là khác biệt thật. So với constructor dài, Builder kiểm tra được y hệt, nhưng tham số có tên, nên lời gọi đọc được. `HttpClient.newBuilder()` (Java 11) là một ví dụ trong JDK: các tùy chọn được set từng cái, và `build()` trả về một client bất biến.

Khi object ít tham số và tất cả đều bắt buộc, [record](./appendix-a-glossary.md#record) với compact constructor là đủ: validation nằm trong compact constructor, và không cần Builder. OpenJDK có JEP 468 (derived record creation, tạo bản sao record với vài field thay đổi). Tôi chưa xác nhận được JEP này đã vào bản JDK nào, kể cả dạng preview, nên không dùng trong ví dụ; hãy kiểm tra trang JEP trước khi dựa vào.

### 4.2.5 Singleton: một instance, và cái giá của "toàn cục"

Singleton của GoF gồm hai lời hứa: class chỉ có một instance, và có một điểm truy cập toàn cục tới instance đó. Hai lời hứa này có giá trị rất khác nhau. Lời hứa thứ nhất đôi khi cần thật (một connection pool, một cache dùng chung). Lời hứa thứ hai chính là Service Locator (3.2.5) dưới dạng khác: code gọi `Registry.getInstance()` từ bất cứ đâu, nên dependency không hiện trên constructor, và test không thay được instance đó.

Có ba cách cài thường gặp trong Java; cách thứ ba được đưa vào để nhận ra và tránh:

```java
// 1. Enum — Effective Java Item 3; an toàn với serialization và reflection
public enum SkuNormalizer {                 // không trạng thái, không bao giờ cần thay trong test
    INSTANCE;
    public String normalize(String raw) { return raw.strip().toUpperCase(Locale.ROOT); }
}

// 2. Holder idiom — lazy, thread-safe: JVM chỉ khởi tạo Holder khi get() chạm tới nó, và việc khởi tạo class được JVM khóa sẵn
public final class Config {
    private Config() {}
    private static final class Holder { static final Config INSTANCE = Config.load(); }
    public static Config get() { return Holder.INSTANCE; }
    private static Config load() { /* đọc file cấu hình */ return new Config(); }
}

// 3. Double-checked locking — chỉ đúng khi field là volatile (memory model JSR-133, Java 5+)
public final class Registry {
    private static volatile Registry instance;
    private Registry() {}
    public static Registry get() {
        Registry r = instance;
        if (r == null) {
            synchronized (Registry.class) {
                r = instance;
                if (r == null) instance = r = new Registry();
            }
        }
        return r;
    }
}
```

FAQ của JSR-133 giải thích vì sao phải có `volatile`: nếu thiếu nó, không có quan hệ happens-before (đảm bảo của memory model rằng các lần ghi trước đó được thread đọc sau nhìn thấy) giữa việc ghi các field trong constructor và việc thread khác đọc tham chiếu, nên thread đó có thể thấy một object chưa khởi tạo xong. Cũng FAQ đó chỉ ra rằng khi đã thêm `volatile`, lợi ích hiệu năng mà double-checked locking nhắm tới phần lớn mất đi. Vì vậy holder idiom thường là lựa chọn tốt hơn khi thực sự cần lazy.

Singleton tự viết còn là một instance *mỗi classloader*: trong app server hoặc test chạy nhiều classloader, "duy nhất" không còn đúng. Scope singleton của container (3.2.4) giữ lời hứa thứ nhất và bỏ lời hứa thứ hai. Có một instance mỗi container, nhưng bên dùng nhận nó qua constructor, và test vẫn tạo được instance riêng. Đây là cơ sở của luận điểm chương: khi có container, Singleton tự viết chỉ còn lại phần có hại. (Prototype, pattern clone object mẫu, hiếm khi cần trong Java và không được phân tích ở đây; xem phụ lục C.)

## 4.3 Ví dụ thực tế

Bối cảnh: một nền tảng bán hàng phục vụ hai thị trường (Việt Nam, Thái Lan) từ cùng một deployment. Mỗi request mang mã thị trường. Khoảng 300 request/giây, SLA p99 là 300 ms cho bước thanh toán, và cổng thanh toán của mỗi thị trường yêu cầu idempotency key để retry an toàn.

Họ object theo thị trường được chọn lúc runtime theo từng request, nên đây là một trong số ít chỗ Abstract Factory có lý do tồn tại:

```java
public interface MarketServices {              // Abstract Factory: một họ đi cùng nhau
    PaymentGateway payments();
    TaxCalculator tax();
    ShippingRates shipping();
}

public final class MarketServicesRegistry {
    private final Map<MarketCode, MarketServices> byMarket;

    public MarketServicesRegistry(Map<MarketCode, MarketServices> byMarket) {
        this.byMarket = Map.copyOf(byMarket);
    }

    public MarketServices forMarket(MarketCode market) {
        MarketServices services = byMarket.get(market);
        if (services == null) throw new UnsupportedMarketException(market);
        return services;
    }
}
```

Ở đây các "sản phẩm" là bean singleton đã dựng sẵn, nên factory trả về instance có sẵn thay vì gọi `new`. Phần của Abstract Factory còn lại là tính nhất quán của họ: bên gọi không thể lấy `tax()` của thị trường này cùng `payments()` của thị trường khác. Map được dựng ở composition root, vì Spring chỉ tự inject `Map` có key `String` (tên bean):

```java
@Bean
MarketServicesRegistry marketServicesRegistry(VietnamMarketServices vn, ThailandMarketServices th) {
    return new MarketServicesRegistry(Map.of(MarketCode.VN, vn, MarketCode.TH, th));
}
```

Request gửi cổng thanh toán có nhiều tham số tùy chọn, và có một ràng buộc giữa các tham số: đã bật retry thì phải có idempotency key. Builder kiểm tra ràng buộc đó trước khi object tồn tại:

```java
public final class PaymentRequest {
    private final OrderId orderId;
    private final Money amount;
    private final String idempotencyKey;
    private final Duration timeout;
    private final int maxRetries;

    private PaymentRequest(Builder b) {
        this.orderId = b.orderId;
        this.amount = b.amount;
        this.idempotencyKey = b.idempotencyKey;
        this.timeout = b.timeout;
        this.maxRetries = b.maxRetries;
    }

    public static Builder builder(OrderId orderId, Money amount) {  // tham số bắt buộc nằm ở đây
        return new Builder(orderId, amount);
    }

    public static final class Builder {
        private final OrderId orderId;
        private final Money amount;
        private String idempotencyKey;
        private Duration timeout = Duration.ofSeconds(5);
        private int maxRetries = 0;

        private Builder(OrderId orderId, Money amount) {
            this.orderId = Objects.requireNonNull(orderId);
            this.amount = Objects.requireNonNull(amount);
        }
        public Builder idempotencyKey(String key) { this.idempotencyKey = key; return this; }
        public Builder timeout(Duration t)        { this.timeout = t; return this; }
        public Builder maxRetries(int n)          { this.maxRetries = n; return this; }

        public PaymentRequest build() {
            Objects.requireNonNull(timeout, "timeout");
            if (maxRetries < 0) throw new IllegalArgumentException("maxRetries < 0");
            if (maxRetries > 0 && idempotencyKey == null) {
                throw new IllegalStateException("retry without idempotency key may charge twice");
            }
            return new PaymentRequest(this);
        }
    }
}
```

HTTP client dùng chung được tạo một lần bằng builder của JDK và đăng ký làm bean scope singleton, không dùng Singleton pattern:

```java
@Bean
HttpClient paymentHttpClient() {
    return HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(2))
            .version(HttpClient.Version.HTTP_2)
            .build();
}
```

Có hai quyết định đáng chú ý. Tham số bắt buộc đi qua `builder(orderId, amount)` chứ không qua setter, nên không thể quên chúng. Và `HttpClient` là "một instance duy nhất" nhờ scope của container, nên test có thể tạo gateway với một `HttpClient` riêng và base URL của mock server, không phải đụng tới trạng thái toàn cục.

## 4.4 Trade-off & so sánh

| Cách tạo | Giấu quyết định nào | Khi nào thắng | Khi nào thua | Ghi chú với DI container |
|---|---|---|---|---|
| `new` | Không giấu gì | Value object, record, logic thuần | Class cụ thể có trục thay đổi; dựng phức tạp | Vẫn là mặc định cho value object |
| Static factory method | Tên, cache, subtype trả về | Nhiều cách tạo cần tên riêng; cache instance bất biến | Cần cho bên ngoài mở rộng, vì không có điểm mở rộng | Không bị ảnh hưởng |
| Factory Method (subclass) | Class cụ thể, qua inheritance | Framework buộc người dùng extends class khung | Code ứng dụng: `Supplier<T>` gọn hơn và ít coupling hơn | Hầu như thừa |
| Abstract Factory | Class cụ thể của cả họ, và tính nhất quán của họ | Họ object chọn lúc runtime theo request/tenant | Họ chọn một lần lúc khởi động: profile của container đủ | Chỉ giữ cho lựa chọn lúc runtime |
| Builder | Quy trình dựng và ràng buộc giữa tham số | Nhiều tham số tùy chọn; ràng buộc chéo | Ít tham số, đều bắt buộc: record đủ | Không bị ảnh hưởng |
| Singleton tự viết | Chính sách một instance + truy cập toàn cục | Code không có container (thư viện, agent, tool nhỏ) | Có container: dependency ẩn, không test được | Thay bằng scope singleton |

**Khuyến nghị (quan điểm cá nhân)**: trong ứng dụng Spring, tôi dùng static factory cho value object, Builder khi có từ khoảng bốn tham số tùy chọn trở lên hoặc có ràng buộc chéo, và để mọi quyết định "class nào" cho container. Tôi chỉ viết Abstract Factory khi lựa chọn phụ thuộc dữ liệu của request. Tôi không viết Singleton trong code ứng dụng. Ngoại lệ duy nhất tôi chấp nhận là enum singleton cho thứ thực sự không có trạng thái và không bao giờ cần thay trong test (như `SkuNormalizer`); thứ gì liên quan tới thời gian, cấu hình hay I/O thì inject, ví dụ `java.time.Clock` thay vì gọi `Instant.now()`.

## 4.5 Best practices

**Đặt tham số bắt buộc vào factory của Builder, không vào setter.** Tham số qua setter có thể bị quên, còn tham số qua constructor/factory thì compiler bắt buộc truyền. Ngoại lệ: builder sinh bởi công cụ (Lombok, generator) không hỗ trợ tách tham số bắt buộc; khi đó kiểm tra trong `build()`.

**Kiểm tra mọi ràng buộc suy ra được từ tham số trong `build()` hoặc compact constructor.** Object đã tồn tại thì phải hợp lệ, vì mọi bên dùng sau đó đều giả định như vậy. Ngoại lệ: ràng buộc cần I/O hoặc trạng thái bên ngoài (idempotency key đã dùng chưa, tồn kho còn không) thuộc về service, không thuộc về `build()`.

**Thay Factory Method bằng `Supplier<T>` trong code ứng dụng.** Function truyền vào tách "tạo gì" khỏi "khi nào tạo" mà không cần subclass (2.2.5). Ngoại lệ: framework cần subclass cho lý do khác và method tạo chỉ là một trong nhiều hook.

**Dùng scope singleton thay cho Singleton pattern.** Scope giữ "một instance" mà bỏ "truy cập toàn cục" (4.2.5). Ngoại lệ: thư viện hoặc tool không có container; khi đó dùng enum hoặc holder idiom, không dùng double-checked locking.

**Chỉ cache instance trong static factory khi object bất biến.** Instance cache được chia sẻ giữa mọi bên gọi; nếu nó thay đổi được, một bên sửa thì mọi bên thấy. Ngoại lệ: không có trong code ứng dụng thông thường.

## 4.6 Lỗi thường gặp trong production

**Test chập chờn vì Singleton giữ trạng thái.** *Triệu chứng*: test pass khi chạy riêng, fail khi chạy cả suite hoặc chạy song song. *Nguyên nhân gốc*: Singleton giữ trạng thái thay đổi được (cache, cấu hình, bộ đếm) sống qua nhiều test. *Phát hiện*: chạy test theo thứ tự ngẫu nhiên; grep `getInstance()` và `static` field thay đổi được. *Khắc phục*: chuyển sang bean scope singleton inject qua constructor, mỗi test tạo instance riêng.

**Object khởi tạo dở dang dưới tải cao.** *Triệu chứng*: `NullPointerException` hiếm gặp ở field lẽ ra đã được set trong constructor, chỉ xuất hiện dưới tải cao trên máy nhiều core. *Nguyên nhân gốc*: double-checked locking thiếu `volatile`, nên thread khác đọc được tham chiếu trước khi constructor ghi xong các field không-`final`. *Phát hiện*: gần như không tái hiện được bằng test thường; phải review code (grep `synchronized` quanh lazy init) hoặc dùng công cụ kiểm tra concurrency. *Khắc phục*: dùng holder idiom hoặc eager init.

**Builder tạo object sai ràng buộc.** *Triệu chứng*: khách hàng bị trừ tiền hai lần sau khi retry do timeout. *Nguyên nhân gốc*: request được retry mà không có idempotency key, vì `build()` không kiểm tra ràng buộc chéo. *Phát hiện*: đối soát giao dịch trùng `orderId`; metric số lần retry theo request không có key. *Khắc phục*: kiểm tra ràng buộc trong `build()` như ở 4.3.

**Trộn họ object giữa hai thị trường.** *Triệu chứng*: đơn hàng Thái Lan tính thuế theo quy tắc Việt Nam. *Nguyên nhân gốc*: các service thuế, thanh toán, vận chuyển được inject và chọn riêng rẽ theo mã thị trường ở nhiều chỗ, và một chỗ chọn sai. *Phát hiện*: test theo từng thị trường cho toàn bộ luồng; log mã thị trường cùng tên implementation được dùng. *Khắc phục*: gom thành Abstract Factory để cả họ được chọn một lần.

## 4.7 Câu hỏi Senior/Architect

1. **Static factory method và Factory Method của GoF khác nhau thế nào?** — Có hay không có điểm mở rộng qua subclass; giấu quyết định hay tạo trục thay đổi.
2. **Khi đã có DI container, Abstract Factory còn chỗ nào?** — Họ object chọn theo dữ liệu runtime; tính nhất quán của họ; profile container cho lựa chọn lúc khởi động.
3. **Vì sao double-checked locking cần `volatile`, và có nên dùng nó không?** — Happens-before theo JSR-133; object khởi tạo dở; lợi ích hiệu năng mất; holder idiom tốt hơn.
4. **Singleton khác scope singleton ở đâu? Phần nào của Singleton gây hại?** — "Truy cập toàn cục" là Service Locator; test; phạm vi classloader so với container.
5. **Khi nào chọn record với compact constructor thay vì Builder?** — Ít tham số, đều bắt buộc; không có tham số tùy chọn hay ràng buộc chéo phức tạp.
6. **Builder nên kiểm tra ràng buộc ở đâu, và vì sao?** — Trong `build()`, trước khi object tồn tại; bất biến "object tồn tại thì hợp lệ".
7. **Enum singleton có nhược điểm gì?** — Lazy ở mức class nhưng không tách được như holder nếu enum có static member khác; không extends được class khác; vẫn là truy cập toàn cục; khó thay trong test.

## Nguồn tham khảo

- Bloch — *Effective Java*, 3rd ed., 2018, Item 1, Item 2, Item 3.
- Manson, Pugh — JSR-133 (Java Memory Model) FAQ. https://www.cs.umd.edu/~pugh/java/memoryModel/jsr-133-faq.html (truy cập 2026-09-23)
- Seemann — "Service Locator is an Anti-Pattern", 2010. https://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern/ (truy cập 2026-09-23)
- JEP 468: Derived Record Creation (Preview). https://openjdk.org/jeps/468 (truy cập 2026-09-23)
- Javadoc `java.net.http.HttpClient`. https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.html (truy cập 2026-09-23)
- Gamma, Helm, Johnson, Vlissides — *Design Patterns*, 1994.
