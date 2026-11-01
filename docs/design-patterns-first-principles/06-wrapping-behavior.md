---
title: "Bọc thêm hành vi: Decorator, Proxy, Chain of Responsibility"
chapter: 6
status: final
updated: 2026-09-23
---

# 6. Bọc thêm hành vi: Decorator, Proxy, Chain of Responsibility

> **Tóm tắt** — Log, cache, transaction, kiểm quyền là những hành vi cần có quanh rất nhiều method, nhưng không thuộc về method nào. Chương này phân tích ba cách bọc hành vi quanh một object mà không sửa nó: [Decorator](./appendix-a-glossary.md#decorator), [Proxy](./appendix-a-glossary.md#proxy) và [Chain of Responsibility](./appendix-a-glossary.md#chain-of-responsibility). Chương cũng mổ xẻ cách Spring sinh proxy lúc runtime, vì đó là nơi các bug khó chẩn đoán nhất của nhóm pattern này xảy ra. Sau chương này, bạn chọn được cách bọc, đoán trước được lời gọi nào đi qua lớp bọc và lời gọi nào không, và chẩn đoán được khi `@Transactional` "không chạy".
>
> **Tiền đề** — [Chương 2](./02-language-mechanisms.md) (composition, dynamic dispatch), [Chương 3](./03-dependency-direction.md) (DI container).
>
> **Câu hỏi chương này trả lời**
> - Decorator và Proxy khác nhau ở cấu trúc hay ở ý định?
> - Spring tạo proxy bằng cơ chế nào, và khi nào nó dùng JDK proxy hay CGLIB?
> - Vì sao một method `@Transactional` được gọi từ chính class của nó lại không có transaction?

**Luận điểm của chương**: Decorator và Proxy là cùng một cấu trúc; khác biệt đáng quan tâm là proxy do framework sinh ra, và loại bug khó chẩn đoán nhất nằm ở chỗ người viết quên rằng lời gọi có thể không đi qua proxy.

## 6.1 Khái niệm & bài toán gốc

Một service có ba mươi method public, và mỗi method cần: đo thời gian, kiểm quyền, mở transaction. Nếu viết thẳng ba việc đó vào từng method, chúng bị rải ra ba mươi chỗ. Mỗi lần đổi cách đo thời gian là ba mươi lần sửa, và logic nghiệp vụ chìm giữa code hạ tầng. Các hành vi này được gọi là cross-cutting concern: chúng cắt ngang qua trục phân rã theo nghiệp vụ.

Cách xử lý chung là **bọc**: đặt một object có cùng interface đứng trước object thật. Object bọc làm phần việc của nó trước và sau, rồi chuyển lời gọi vào trong. Bên gọi không biết có lớp bọc, vì nó chỉ thấy interface. Đây là composition (2.2.3) áp dụng cho hành vi thay vì cho dữ liệu. Ba pattern trong chương là ba biến thể của ý tưởng này. Decorator và Proxy khác nhau ở ý định và ở chỗ ai viết lớp bọc, bạn hay framework. Chain of Responsibility khác cả hai ở cơ chế: lớp bọc có quyền không gọi vào trong.

## 6.2 Cơ chế hoạt động

### 6.2.1 Decorator: cùng interface, xếp chồng được

Decorator implement cùng interface với object nó bọc, giữ một tham chiếu tới object đó, và thêm hành vi trước hoặc sau khi forward lời gọi. Vì decorator cũng là một instance của interface, nó có thể bọc một decorator khác. Ví dụ kinh điển trong JDK là `java.io`: `new BufferedInputStream(new FileInputStream(path))` xếp một lớp đệm lên một stream đọc file, và cả hai đều là `InputStream`.

Hệ quả cơ chế đầu tiên của việc xếp chồng là **thứ tự có nghĩa**. Cache đặt ngoài lớp kiểm quyền, với key không chứa danh tính người gọi, sẽ trả kết quả đã cache cho người không có quyền. Cache đặt trong lớp kiểm quyền thì an toàn. Thứ tự này không nằm trong kiểu dữ liệu nào; nó nằm ở chỗ nối ([composition root](./appendix-a-glossary.md#composition-root)), và compiler không kiểm tra được.

### 6.2.2 Proxy: cùng cấu trúc, khác ý định

Proxy cũng implement cùng interface và cũng forward lời gọi. Theo GoF, nó khác Decorator ở *ý định*: Proxy kiểm soát truy cập tới object thật (trì hoãn tạo object tốn kém, gọi object ở máy khác, kiểm quyền), trong khi Decorator thêm trách nhiệm. Về sơ đồ class, hai pattern gần như trùng nhau. Khác biệt cấu trúc duy nhất trên sơ đồ GoF là Proxy thường biết và có thể tự tạo object thật (virtual proxy), còn Decorator luôn nhận object được bọc từ bên ngoài qua interface. Với proxy do framework sinh ra, khác biệt này biến mất.

`Collections.unmodifiableList` là ví dụ cho thấy ranh giới mờ tới đâu. Nó bọc một `List`, forward các thao tác đọc, và ném exception cho các thao tác ghi. Một số tác giả gọi nó là Decorator, vì nó bọc và trả về cùng interface. Một số khác gọi nó là protection Proxy, vì mục đích của nó là *hạn chế* truy cập chứ không thêm hành vi. Tôi không tìm được nguồn có thẩm quyền nào phân xử. Điều này chính là luận điểm của mục: tranh luận không có lời giải vì về cấu trúc hai cách gọi không phân biệt được, và cái tên chỉ mô tả ý định của người viết.

Khác biệt đáng quan tâm hơn nhiều là **ai viết lớp bọc**. Decorator thường được viết tay và nối tường minh. Proxy trong Java hiện đại thường được *sinh* bởi framework, không ai nhìn thấy trong code nguồn. Toàn bộ phần còn lại của 6.2 nói về hệ quả của điều đó.

### 6.2.3 Dynamic proxy: hai cách sinh lớp bọc lúc runtime

Java có hai cơ chế để sinh proxy mà không phải viết class tay.

**JDK dynamic proxy** (`java.lang.reflect.Proxy`) tạo lúc runtime một class implement một danh sách interface, và chuyển mọi lời gọi method vào một `InvocationHandler`. `Proxy.newProxyInstance` nhận vào một mảng *interface*, nên cơ chế này không proxy được class cụ thể: bên dùng phải phụ thuộc vào interface.

**Subclass proxy** (CGLIB, và các thư viện sinh bytecode tương tự) tạo lúc runtime một class *con* của class đích và override các method để chèn hành vi. Vì dựa trên subclass, nó mang theo mọi giới hạn của inheritance trong Java. Class `final` không subclass được. Method `final` và method `private` không override được, nên không có hành vi nào được chèn vào chúng.

```mermaid
flowchart LR
  C[Bên gọi] -->|"gọi qua interface / class"| P["Proxy (sinh lúc runtime)"]
  P -->|"trước: mở transaction"| P
  P -->|forward| T[Object thật]
  T -->|"this.otherMethod() — KHÔNG qua proxy"| T
```

Mũi tên cuối cùng trong sơ đồ là điểm mấu chốt. Proxy chỉ chặn được lời gọi *đi vào qua proxy*. Khi object thật gọi một method khác trên `this`, lời gọi đó đi thẳng tới object thật, và proxy không biết nó xảy ra.

### 6.2.4 Spring AOP: proxy mà bạn không viết

Mô tả dưới đây áp dụng cho Spring Framework 7.0 / Spring Boot 4.1. Spring hiện thực [AOP](./appendix-a-glossary.md#aop) (transaction, cache, security, `@Async`) bằng dynamic proxy. Phần hành vi được chèn vào (mở transaction, kiểm cache) gọi là *advice*; method có advice chạy quanh nó được gọi là được *advise*. Container tạo bean thật, rồi đăng ký một proxy bọc bean đó, và *proxy* mới là thứ được inject vào các bean khác. Theo tài liệu Spring Framework, cơ chế mặc định của core là: nếu bean implement ít nhất một interface thì dùng JDK dynamic proxy cho các interface đó, nếu không thì dùng CGLIB. Spring Boot đổi mặc định này: property `spring.aop.proxy-target-class` mặc định là `true`, nên trong ứng dụng Boot, proxy class-based (CGLIB) được dùng cho mọi bean trừ khi bạn tắt nó. Spring đóng gói lại một bản CGLIB dưới package `org.springframework.cglib` để dùng nội bộ. Hệ quả thực tế của lựa chọn này: với JDK proxy, inject theo kiểu class cụ thể sẽ fail lúc khởi động, vì proxy chỉ là instance của interface; với CGLIB, lỗi đó không xảy ra, nhưng method `final`/`private` bị bỏ qua mà không có lỗi nào.

Hệ quả nghiêm trọng nhất là **[self-invocation](./appendix-a-glossary.md#self-invocation)**. Tài liệu về `@Transactional` của Spring nói rõ rằng một method gọi method khác trên cùng object không dẫn tới transaction thật lúc runtime, dù method được gọi có đánh dấu `@Transactional`, vì lời gọi không đi qua proxy. Tài liệu đưa ra các lựa chọn: tái cấu trúc để không tự gọi (tách method ra một bean khác), chuyển sang chế độ AspectJ (sửa bytecode của chính class nên không cần proxy), và cuối cùng là tự inject chính mình, hoặc gọi `AopContext.currentProxy()`. Tài liệu không khuyến khích hai cách cuối; riêng cách thứ hai buộc code gọi API của Spring AOP và phải bật tùy chọn expose proxy.

Vì vậy, mỗi lần đặt `@Transactional` hay `@Cacheable`, câu hỏi đúng không phải "method này có annotation chưa", mà là "lời gọi tới method này có đi qua proxy không".

### 6.2.5 Chain of Responsibility: lớp bọc có quyền dừng

Chain of Responsibility là một chuỗi handler. Mỗi handler xử lý request rồi quyết định có chuyển cho handler kế tiếp hay không. Khác biệt cơ chế với Decorator xếp chồng là quyền dừng: decorator luôn forward, còn handler trong chain có thể trả lời ngay (từ chối request chưa xác thực) mà không gọi phần còn lại.

Servlet Filter là dạng phổ biến nhất trong Java. Mỗi filter nhận `FilterChain` và tự quyết định có gọi `chain.doFilter(...)` không. Spring Security xây trên chính cơ chế này. `DelegatingFilterProxy` là một filter được đăng ký với servlet container, nó chuyển việc sang bean `springSecurityFilterChain` kiểu `FilterChainProxy`. Bean này lại chọn một trong các `SecurityFilterChain` theo request matcher, và mỗi `SecurityFilterChain` là một danh sách filter có thứ tự. Thứ tự của chuỗi là một dạng coupling ẩn giống thứ tự decorator: filter xác thực phải chạy trước filter phân quyền. Điều đó được đảm bảo bởi cấu hình, không bởi kiểu dữ liệu.

## 6.3 Ví dụ thực tế

Bối cảnh: trang sản phẩm gọi service giá khoảng 1.500 lần/giây. Service giá bên dưới có p99 khoảng 80 ms, và giá được phép cũ tối đa 30 giây. Yêu cầu: giảm tải cho service giá, đo latency từng method của client, và import đơn hàng theo lô với mỗi đơn một transaction riêng.

**Decorator viết tay** cho cache, vì thứ tự và chính sách cache cần hiển thị rõ:

```java
public interface PriceClient {
    Price priceOf(Sku sku);
}

public final class CachingPriceClient implements PriceClient {
    private record Entry(Price price, Instant expiresAt) {}

    private final PriceClient delegate;
    private final Clock clock;
    private final Duration ttl;
    private final ConcurrentHashMap<Sku, Entry> cache = new ConcurrentHashMap<>();

    public CachingPriceClient(PriceClient delegate, Clock clock, Duration ttl) {
        this.delegate = delegate;
        this.clock = clock;
        this.ttl = ttl;
    }

    @Override
    public Price priceOf(Sku sku) {
        Instant now = clock.instant();
        Entry cached = cache.get(sku);
        if (cached != null && cached.expiresAt().isAfter(now)) {
            return cached.price();
        }
        Price fresh = delegate.priceOf(sku);
        cache.put(sku, new Entry(fresh, now.plus(ttl)));   // map không giới hạn; hai thread cùng miss sẽ cùng gọi xuống: xem 6.6
        return fresh;
    }
}
```

**JDK dynamic proxy** cho việc đo thời gian, vì nó áp cho mọi method của mọi interface mà không phải viết decorator cho từng interface:

```java
public static <T> T timed(T target, Class<T> iface, LatencySink sink) {
    InvocationHandler handler = (proxy, method, args) -> {
        long start = System.nanoTime();
        try {
            return method.invoke(target, args);
        } catch (InvocationTargetException e) {
            throw e.getCause();              // trả lại exception gốc, không phải lớp bọc reflection
        } finally {
            sink.record(iface.getSimpleName() + "." + method.getName(), System.nanoTime() - start);
        }
    };
    return iface.cast(Proxy.newProxyInstance(iface.getClassLoader(), new Class<?>[] {iface}, handler));
}

// nối ở composition root: đo latency bên ngoài cache -> đo cả cache hit
PriceClient client = timed(new CachingPriceClient(httpPriceClient, clock, Duration.ofSeconds(30)),
                           PriceClient.class, sink);
```

**Bẫy self-invocation** khi import đơn hàng, và cách sửa:

```java
// SAI: saveOne được gọi qua this, không qua proxy -> không có transaction nào
@Service
public class OrderImportService {
    public void importAll(List<OrderDto> dtos) {
        for (OrderDto dto : dtos) {
            saveOne(dto);
        }
    }

    @Transactional
    public void saveOne(OrderDto dto) { /* ghi order + order_lines */ }
}

// ĐÚNG: tách ra bean khác, lời gọi đi qua proxy của OrderWriter
@Service
public class OrderImportService {
    private final OrderWriter writer;
    public OrderImportService(OrderWriter writer) { this.writer = writer; }

    public void importAll(List<OrderDto> dtos) {
        List<ImportFailure> failures = new ArrayList<>();
        for (OrderDto dto : dtos) {
            try {
                writer.saveOne(dto);         // mỗi đơn một transaction; đơn lỗi chỉ rollback phần của nó
            } catch (RuntimeException e) {
                failures.add(new ImportFailure(dto, e));   // ghi nhận rồi làm tiếp
            }
        }
        report(failures);
    }
}

@Service
public class OrderWriter {
    @Transactional
    public void saveOne(OrderDto dto) { /* ghi order + order_lines */ }
}
```

Cách sửa này chỉ đúng khi `importAll` không nằm trong transaction nào. Nếu bên gọi đã có transaction, propagation mặc định `REQUIRED` khiến `saveOne` nhập vào transaction đó, và "mỗi đơn một transaction" không còn đúng; muốn tách hẳn thì dùng `@Transactional(propagation = Propagation.REQUIRES_NEW)`.

Thứ tự bọc ở ví dụ thứ hai là một quyết định có chủ đích: lớp đo thời gian nằm ngoài cache, nên metric phản ánh latency mà trang sản phẩm thực sự thấy, gồm cả cache hit. Đặt ngược lại thì metric chỉ đo các lần gọi xuống service giá.

## 6.4 Trade-off & so sánh

| Cách bọc | Cơ chế | Khi nào thắng | Khi nào thua | Rủi ro ẩn |
|---|---|---|---|---|
| Decorator viết tay | Class cùng interface, forward tường minh | Hành vi đặc thù cho một interface; thứ tự cần hiển thị rõ | Áp cho hàng chục interface: boilerplate forward (Kotlin `by` giảm được) | Thấp: mọi thứ nằm trong code nguồn |
| JDK dynamic proxy | `InvocationHandler` cho mọi method của interface | Hành vi chung cho nhiều interface (đo, log) | Bên dùng cần class cụ thể; mọi lời gọi đi qua reflection | `equals`/`hashCode`/`toString` cũng đi qua handler |
| Subclass proxy (CGLIB; mặc định của Spring Boot) | Sinh class con, override method | Bean không có interface; khai báo bằng annotation | Class/method `final` hoặc `private`: không được advise | Self-invocation bỏ qua proxy mà không báo lỗi |
| AspectJ weaving | Sửa bytecode của chính class | Cần advise cả self-invocation, method `private` | Cần thêm bước build hoặc agent; khó debug hơn nữa | Hành vi không nhìn thấy trong code lẫn trong object graph |
| Chain of Responsibility | Handler quyết định có gọi tiếp | Pipeline request mà bước sớm có thể từ chối (auth, rate limit) | Chuỗi dài, thứ tự phụ thuộc lẫn nhau | Thứ tự sai không gây lỗi compile |

**Khuyến nghị (quan điểm cá nhân)**: tôi viết Decorator tay cho mọi hành vi mà thứ tự có ý nghĩa nghiệp vụ (cache, kiểm quyền mức domain), và để Spring AOP lo transaction, vì transaction gần như luôn nằm ở ranh giới service, nên lời gọi tới nó hầu như luôn đến từ một bean khác (controller, listener) và do đó đi qua proxy. Tôi không dùng AspectJ weaving chỉ để né self-invocation. Tách bean rẻ hơn, và nó thường cho ra thiết kế tốt hơn: method cần transaction riêng thường là một trách nhiệm riêng.

## 6.5 Best practices

**Tách method cần advise riêng ra một bean khác thay vì tự gọi.** Lời gọi qua tham chiếu được inject tới bean khác đi qua proxy của bean đó (6.2.4), miễn là method không `final`/`private`. Ngoại lệ: dự án đã dùng AspectJ mode cho lý do khác.

**Không đặt `@Transactional` hay `@Cacheable` trên method `private` hoặc `final`.** Proxy không override được các method này, nên annotation bị bỏ qua mà không có exception hay lỗi khởi động nào (6.2.3). Ngoại lệ: AspectJ weaving.

**Nối thứ tự decorator tại một chỗ và viết test cho thứ tự đó.** Thứ tự bọc là coupling ẩn mà compiler không kiểm tra (6.2.1). Ngoại lệ: decorator độc lập nhau, đổi chỗ không đổi kết quả (ví dụ hai lớp log).

**Cache trong decorator phải có giới hạn kích thước, TTL, và load đồng bộ theo key.** Map không giới hạn tăng theo số key khác nhau, không theo tải; và nếu không đồng bộ theo key, khi một key nóng hết hạn, mọi request trong khoảng thời gian gọi xuống đều cùng gọi xuống service bên dưới. Ngoại lệ: tập key nhỏ và đóng (danh sách thị trường).

**Unwrap `InvocationTargetException` trong `InvocationHandler`.** Không unwrap thì proxy bọc exception checked không khai báo này thành `UndeclaredThrowableException`, bên gọi nhận nó thay vì exception nghiệp vụ, và các khối `catch` của họ không bắt được. Ngoại lệ: không có, vì target chỉ ném được exception mà interface đã khai báo, nên unwrap luôn an toàn.

## 6.6 Lỗi thường gặp trong production

**`@Transactional` "không chạy".** *Triệu chứng*: lỗi giữa chừng khi import, nhưng dữ liệu của đơn dở dang không bị rollback. *Nguyên nhân gốc*: self-invocation, lời gọi đi qua `this` chứ không qua proxy. *Phát hiện*: bật log mức DEBUG cho package transaction của Spring để xem transaction có được mở không; trong test, kiểm tra `TransactionSynchronizationManager.isActualTransactionActive()` bên trong method. *Khắc phục*: tách bean như ở 6.3.

**Advice bị bỏ qua trên method `final`.** *Triệu chứng*: method có `@Transactional` hoặc `@Cacheable` nhưng hoạt động như không có annotation; đôi khi xuất hiện `NullPointerException` khó hiểu bên trong method. *Nguyên nhân gốc*: subclass proxy không override được method `final`. Lời gọi chạy thẳng trên object proxy, và các field của object proxy có thể chưa được khởi tạo. *Phát hiện*: kiểm tra class bean trong debugger (tên có hậu tố của CGLIB); tìm method `final` trên bean có annotation AOP. *Khắc phục*: bỏ `final` khỏi các method đó. Chỉ chuyển sang JDK proxy (đặt `spring.aop.proxy-target-class=false`) khi mọi chỗ inject bean này đều dùng kiểu interface, vì JDK proxy không phải là instance của class cụ thể.

**Cache trả dữ liệu cho người không có quyền.** *Triệu chứng*: người dùng thấy giá hoặc dữ liệu dành cho nhóm khách hàng khác. *Nguyên nhân gốc*: decorator cache nằm ngoài lớp kiểm quyền, hoặc key cache thiếu thông tin người dùng/nhóm. *Phát hiện*: test theo nhiều vai trò trên cùng một key; review thứ tự nối decorator. *Khắc phục*: đưa kiểm quyền ra ngoài cache, hoặc đưa nhóm khách hàng vào key.

**Service bên dưới bị dồn tải khi key nóng hết hạn.** *Triệu chứng*: cứ mỗi 30 giây, latency của service giá nhảy vọt trong chốc lát. *Nguyên nhân gốc*: decorator ở 6.3 kiểm tra rồi mới `put`, nên khi một SKU nóng hết hạn, mọi request trong khoảng thời gian một lần gọi (khoảng 80 ms, tức cỡ hàng trăm request ở 1.500 request/giây) đều cùng gọi xuống. *Phát hiện*: metric số lời gọi xuống theo SKU trong mỗi giây. *Khắc phục*: dùng cache có load đồng bộ theo key, để chỉ một request gọi xuống và các request khác chờ kết quả.

**Bộ nhớ tăng dần do cache.** *Triệu chứng*: heap tăng đều trong nhiều ngày rồi `OutOfMemoryError`. *Nguyên nhân gốc*: map cache không giới hạn, và số SKU khác nhau được truy vấn tăng liên tục (bot, crawler). *Phát hiện*: heap dump cho thấy `ConcurrentHashMap` của decorator là dominator; metric kích thước cache. *Khắc phục*: dùng cache có giới hạn kích thước và TTL.

**Filter chạy sai thứ tự.** *Triệu chứng*: request chưa xác thực vẫn đi qua được rate limiter theo user, hoặc log không có user id. *Nguyên nhân gốc*: filter được đăng ký với thứ tự mặc định hoặc thứ tự sai. *Phát hiện*: bật log mức DEBUG của Spring Security để in danh sách filter theo thứ tự lúc khởi động. *Khắc phục*: khai báo thứ tự tường minh khi thêm filter vào chuỗi.

## 6.7 Câu hỏi Senior/Architect

1. **Decorator và Proxy khác nhau thế nào? `Collections.unmodifiableList` là cái nào?** — Cùng cấu trúc, khác ý định; ví dụ không có câu trả lời có thẩm quyền; tên chỉ là ý định.
2. **Spring chọn JDK proxy hay CGLIB thế nào, và Spring Boot đổi gì?** — Có interface thì JDK, không thì CGLIB; Boot mặc định `proxy-target-class=true`.
3. **Giải thích self-invocation từ cơ chế proxy. Ba cách sửa là gì, bạn chọn cách nào?** — Lời gọi qua `this`; tách bean, AspectJ, self-inject/`AopContext`; ưu tiên tách bean.
4. **Vì sao `@Transactional` trên method `private` không có tác dụng?** — Proxy không override được; JDK proxy chỉ thấy method của interface.
5. **Decorator xếp chồng và Chain of Responsibility khác nhau ở điểm nào?** — Quyền dừng chuỗi; ví dụ Servlet Filter.
6. **Thứ tự decorator là coupling ẩn. Bạn bảo vệ nó thế nào?** — Nối một chỗ; test thứ tự; không dựa vào thứ tự đăng ký mặc định.
7. **Khi nào bạn chấp nhận AspectJ weaving?** — Cần advise mọi lời gọi kể cả nội bộ; chi phí build và debug; hiếm khi đáng.

## Nguồn tham khảo

- Gamma, Helm, Johnson, Vlissides — *Design Patterns*, 1994 (Decorator, Proxy, Chain of Responsibility).
- Javadoc `java.lang.reflect.Proxy`. https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/reflect/Proxy.html (truy cập 2026-09-23)
- Spring Framework reference — Proxying Mechanisms. https://docs.spring.io/spring-framework/reference/core/aop/proxying.html (truy cập 2026-09-23)
- Spring Boot reference — AOP. https://docs.spring.io/spring-boot/reference/features/aop.html (truy cập 2026-09-23)
- Spring Framework javadoc — `org.springframework.cglib`. https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/cglib/core/package-summary.html (truy cập 2026-09-23)
- Spring Framework reference — Using `@Transactional`. https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html (truy cập 2026-09-23)
- Spring Security reference — Servlet Architecture. https://docs.spring.io/spring-security/reference/servlet/architecture.html (truy cập 2026-09-23)
- Kotlin docs — Delegation. https://kotlinlang.org/docs/delegation.html (truy cập 2026-09-23)
