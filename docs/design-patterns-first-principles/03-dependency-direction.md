---
title: "Hướng phụ thuộc: DIP, DI và Service Locator"
chapter: 3
status: final
updated: 2026-09-23
---

# 3. Hướng phụ thuộc: DIP, DI và Service Locator

> **Tóm tắt** — Mũi tên "A biết về B" trong code nguồn quyết định thay đổi lan theo hướng nào. Chương này tách hai thứ hay bị gộp làm một: [Dependency Inversion Principle](./appendix-a-glossary.md#dependency-inversion-principle), tức quyết định mũi tên chỉ hướng nào, và [dependency injection](./appendix-a-glossary.md#dependency-injection), tức kỹ thuật nối các object lại với nhau. Sau chương này, bạn có thể đặt abstraction đúng package, thiết kế một [composition root](./appendix-a-glossary.md#composition-root), và giải thích được vì sao việc gọi `getBean` trong code nghiệp vụ là một bước lùi.
>
> **Tiền đề** — [Chương 1](./01-forces-and-indirection.md) (coupling, information hiding), [Chương 2](./02-language-mechanisms.md) (dynamic dispatch, composition).
>
> **Câu hỏi chương này trả lời**
> - Ai được phụ thuộc vào ai, và abstraction nên nằm ở package nào?
> - DI container thực sự làm gì mà bạn không tự làm được?
> - Service Locator sai ở đâu, và khi nào nó vẫn là lựa chọn đúng?

**Luận điểm của chương**: hướng phụ thuộc quan trọng hơn cơ chế nối phụ thuộc: DIP là quyết định thiết kế, DI container chỉ là tiện ích thực thi nó.

## 3.1 Khái niệm & bài toán gốc

Xét một `OrderService` import trực tiếp `MySqlOrderRepository` và `SmtpMailer`. Luồng điều khiển là tự nhiên: nghiệp vụ gọi xuống hạ tầng. Nhưng [hướng phụ thuộc](./appendix-a-glossary.md#dependency-direction) trong code nguồn cũng đi cùng chiều đó, và theo định nghĩa coupling ở chương 1, điều này có nghĩa là mỗi thay đổi ở hạ tầng (đổi driver, đổi thư viện gửi mail) buộc code nghiệp vụ phải compile lại, test lại. Tệ hơn, muốn test quy tắc đặt hàng thì phải có database và SMTP server.

Vấn đề gốc không phải là nghiệp vụ ít thay đổi hơn hạ tầng; quy tắc nghiệp vụ thường đổi nhiều hơn driver database. Vấn đề là nghiệp vụ nên chỉ thay đổi *vì lý do nghiệp vụ*. Khi nó import hạ tầng, mỗi lần đổi driver hay thư viện mail cũng trở thành một lý do để code nghiệp vụ phải sửa và build lại. Robert C. Martin đặt tên cho lời giải trong một bài viết trên *C++ Report* năm 1996: Dependency Inversion Principle, gồm hai phát biểu. Module mức cao không phụ thuộc module mức thấp; cả hai phụ thuộc abstraction. Abstraction không phụ thuộc chi tiết; chi tiết phụ thuộc abstraction.

## 3.2 Cơ chế hoạt động

### 3.2.1 Đảo mũi tên mà không đảo luồng điều khiển

Chữ "inversion" trong DIP chỉ áp dụng cho mũi tên phụ thuộc, không áp dụng cho luồng điều khiển. Lúc runtime nghiệp vụ vẫn gọi hạ tầng. Chỉ có mũi tên trong code nguồn đổi chiều. Đừng nhầm điều này với [inversion of control](./appendix-a-glossary.md#inversion-of-control) (IoC), từ mà Spring dùng khi gọi `ApplicationContext` là "IoC container". IoC đảo *luồng điều khiển*: framework gọi code của bạn. DI là một dạng IoC áp cho việc nối dependency. Còn DIP đảo *mũi tên phụ thuộc* và giữ nguyên luồng điều khiển:

```mermaid
flowchart LR
  subgraph Before["Trước: nghiệp vụ phụ thuộc hạ tầng"]
    OS1[OrderService] --> MY1[MySqlOrderRepository]
  end
  subgraph After["Sau DIP: hạ tầng phụ thuộc nghiệp vụ"]
    OS2[PlaceOrder] --> IR["OrderRepository (interface, package ordering)"]
    MY2["JdbcOrderRepository (package infra)"] -.implements.-> IR
  end
```

Chi tiết quyết định mọi thứ là **interface nằm ở package nào**. Nếu `OrderRepository` nằm trong package hạ tầng cạnh `JdbcOrderRepository`, nghiệp vụ vẫn import package hạ tầng, nên mũi tên không đổi chiều dù đã có interface. DIP chỉ có hiệu lực khi abstraction thuộc về phía dùng nó: module mức cao định nghĩa hợp đồng nó cần, module mức thấp implement hợp đồng đó. Đây là lý do có interface chưa chắc đã có DIP.

### 3.2.2 Dependency injection: ai tạo, ai dùng

Khi `PlaceOrder` chỉ biết `OrderRepository`, phải có ai đó tạo `JdbcOrderRepository` và đưa nó cho `PlaceOrder`. Dependency injection nghĩa là object nhận collaborator từ bên ngoài thay vì tự tạo hay tự đi tìm. Có ba cách truyền: qua constructor, qua setter, và qua field (framework ghi thẳng vào field bằng reflection).

Tài liệu của Spring Framework nói team Spring "generally advocates" constructor injection cho các dependency bắt buộc, với lý do cơ chế: object có thể bất biến, dependency không bao giờ `null`, và object được trả về cho bên dùng ở trạng thái đã khởi tạo đầy đủ. Tài liệu cũng coi một constructor quá nhiều tham số là code smell, dấu hiệu class làm quá nhiều việc. Setter injection được dành cho dependency tùy chọn có giá trị mặc định hợp lý. Field injection không có lợi ích nào trong ba lợi ích trên (đây là suy luận của tôi từ ba lý do đó, tài liệu Spring không bàn riêng). Trong test, class vẫn `new` được, nhưng dependency là field `private` bị để `null`, nên phải gán bằng reflection hoặc khởi động container.

### 3.2.3 Composition root

Nếu mọi class nhận dependency từ bên ngoài, phải có một chỗ duy nhất biết mọi class cụ thể và nối chúng lại. Chỗ đó gọi là composition root, thường là hàm `main` hoặc cấu hình container. Composition root là nơi duy nhất được phép phụ thuộc vào mọi thứ, và đó là cái giá hợp lý, vì nó không chứa logic nghiệp vụ nào cần ổn định.

Hệ quả thực dụng: DI không cần container. Một ứng dụng nhỏ có thể nối tay trong `main`, và đó vẫn là DI hoàn chỉnh. Container chỉ tự động hóa phần nối.

### 3.2.4 DI container làm gì

[DI container](./appendix-a-glossary.md#di-container), trong Spring là `ApplicationContext`, làm bốn việc mà nối tay phải tự làm. Nó đọc khai báo bean (annotation, `@Bean` method). Nó tính thứ tự tạo dựa trên đồ thị dependency. Nó quản lý [scope](./appendix-a-glossary.md#scope): scope singleton giữ một instance mỗi container, prototype tạo mới mỗi lần được xin, request tạo mỗi HTTP request (chỉ có trong web application context). Và nó gọi lifecycle callback khi khởi tạo và đóng.

Hai điểm cần giữ ranh giới. Scope singleton của container khác Singleton pattern của GoF: container giữ một instance *trong một container*, còn class vẫn tạo được bằng `new` trong test. Chương 4 phân tích vì sao scope thay thế được pattern. Ngoài ra, container có thể trả về một proxy bọc bean thay vì chính bean, để áp transaction hay security. Cơ chế đó và các bẫy của nó thuộc chương 6.

### 3.2.5 Service Locator: hai phe

[Service Locator](./appendix-a-glossary.md#service-locator) là một object mà code gọi tới để xin dependency lúc runtime: `registry.get(PaymentGateway.class)`. Nó cũng tách class dùng khỏi class cụ thể, vậy vấn đề nằm ở đâu?

Martin Fowler, trong bài năm 2004 đặt tên cho dependency injection, coi cả hai là kỹ thuật hợp lệ. Theo ông, khác biệt nằm ở ai khởi xướng việc nối: với Service Locator, class chủ động hỏi; với DI, dependency được đưa vào từ bên ngoài. Ông thấy Service Locator đơn giản hơn cho code ứng dụng, nhưng khuyên dùng DI cho code tái sử dụng, vì code đó không nên áp một locator lên người dùng không biết trước.

Mark Seemann, năm 2010, gọi Service Locator là [anti-pattern](./appendix-a-glossary.md#anti-pattern) với một lập luận cơ chế: nó giấu dependency khỏi API công khai. Constructor của class không còn cho biết class cần gì, nên thiếu dependency trở thành lỗi runtime thay vì lỗi lúc wiring. Tôi đứng về phía Seemann cho code nghiệp vụ, vì lập luận của ông trực tiếp gắn với định nghĩa coupling đo được ở chương 1: một dependency không hiện trên signature thì không review được, không đếm được.

Vẫn có một chỗ Service Locator là lựa chọn đúng: **khám phá plugin tại composition root**. `java.util.ServiceLoader` tìm các implementation được khai báo qua `uses`/`provides … with` trong `module-info.java` hoặc qua `META-INF/services`. Nó là một locator, nhưng chỉ được gọi ở một chỗ, lúc khởi động, để lấy danh sách các implementation mà chính composition root cũng không biết trước.

### 3.2.6 SOLID như hệ quả, không như tiên đề

Martin tập hợp năm nguyên lý trong bài "Design Principles and Design Patterns" năm 2000. Cái tên viết tắt SOLID thường được cho là do Michael Feathers đặt khoảng năm 2004; điều này được nhắc lại rộng rãi nhưng tôi chưa tìm được nguồn gốc do chính Feathers viết. Thay vì học như năm quy tắc, có thể đọc chúng như hệ quả của các lực ở chương 1:

| Nguyên lý | Đọc lại theo lực thiết kế |
|---|---|
| Single Responsibility | Cohesion theo trục thay đổi: một module chỉ có một lý do để đổi |
| Open/Closed | Đặt indirection trên trục thay đổi đã biết, để thêm case không sửa code cũ |
| Liskov Substitution | Điều kiện để dynamic dispatch an toàn: mọi implementation phải giữ đúng hợp đồng |
| Interface Segregation | Interface có hình dạng do bên dùng quyết định, không do bên cài |
| Dependency Inversion | Nghiệp vụ chỉ đổi vì lý do nghiệp vụ: mũi tên phụ thuộc chỉ về phía nghiệp vụ (chương này) |

## 3.3 Ví dụ thực tế

Bối cảnh: service đặt hàng viết bằng Spring Boot 4.1 (Spring Framework 7.0). Yêu cầu: test quy tắc đặt hàng chạy dưới một giây, không cần database hay cổng thanh toán; đổi nhà cung cấp thanh toán mà không sửa package `ordering`.

Package nghiệp vụ định nghĩa abstraction mà nó cần và không import gì từ Spring:

```java
// Mỗi type một file trong package com.shop.ordering; lược bỏ import
package com.shop.ordering;

public interface OrderRepository {
    void save(Order order);
    Optional<Order> findById(OrderId id);
}

public interface PaymentGateway {
    PaymentResult charge(OrderId orderId, Money amount);
}

public final class PlaceOrder {
    private final OrderRepository orders;
    private final PaymentGateway payments;

    public PlaceOrder(OrderRepository orders, PaymentGateway payments) {
        this.orders = Objects.requireNonNull(orders);
        this.payments = Objects.requireNonNull(payments);
    }

    public OrderId handle(PlaceOrderRequest request) {
        Order order = Order.create(request.customerId(), request.lines());
        PaymentResult result = payments.charge(order.id(), order.total());
        if (!result.approved()) {
            throw new PaymentDeclinedException(order.id(), result.reason());
        }
        orders.save(order.markPaid(result.transactionId()));
        return order.id();
    }
}
```

Package hạ tầng implement các interface đó, và cấu hình Spring đóng vai composition root:

```java
package com.shop.infra;

@Configuration
class OrderingWiring {
    @Bean
    PlaceOrder placeOrder(OrderRepository orders, PaymentGateway payments) {
        return new PlaceOrder(orders, payments);   // nghiệp vụ không cần biết Spring tồn tại
    }

    @Bean
    PaymentGateway paymentGateway(AcmePayClient client) {
        return new AcmePayGateway(client);         // đổi nhà cung cấp: chỉ sửa ở đây
    }
}
```

Test nối tay mà không cần container, vì constructor injection cho phép tạo mọi object bằng `new`:

```java
@Test
void declined_payment_does_not_save_order() {
    var orders = new InMemoryOrderRepository();
    var payments = new FakePaymentGateway(PaymentResult.declined("insufficient_funds"));
    var placeOrder = new PlaceOrder(orders, payments);

    assertThrows(PaymentDeclinedException.class, () -> placeOrder.handle(sampleRequest()));
    assertTrue(orders.isEmpty());
}
```

Ba quyết định trong ví dụ này là thiết kế. Interface nằm trong `ordering`, nên `infra` phụ thuộc `ordering` chứ không ngược lại. `PlaceOrder` không có annotation Spring nào, nên nghiệp vụ có thể chuyển framework mà không phải sửa. Và `@Bean` method được dùng thay cho `@Component` trên class nghiệp vụ, để trong `ordering` không có dòng nào biết Spring. Spring chỉ xuất hiện trong `infra`, nơi `JdbcOrderRepository` cũng được đăng ký như một bean. `PlaceOrder` là `final` có chủ ý: bean này không cần proxy. Nếu sau này cần transaction quanh nó, hãy bọc ở tầng ngoài hoặc bỏ `final`, vì CGLIB không subclass được class `final` (chương 6).

Để thấy vì sao container chỉ là tiện ích, hãy xét biến thể sai. Nếu `PlaceOrder` nhận `JdbcOrderRepository` qua constructor, đó vẫn là constructor injection chuẩn, container vẫn nối đúng và app vẫn chạy. Nhưng `ordering` giờ import `infra`, nên đổi driver vẫn buộc build lại nghiệp vụ. Container không phát hiện được lỗi này, vì nó chỉ nối object; hướng phụ thuộc là quyết định của người thiết kế.

## 3.4 Trade-off & so sánh

| Cách lấy dependency | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| `new` trực tiếp | Class tự tạo collaborator | Collaborator là value object hoặc logic thuần, không có trục thay đổi | Collaborator là hạ tầng: không test được, không thay được | Thấp nhất |
| DI nối tay | Composition root trong `main` gọi constructor | App nhỏ, CLI, thư viện; muốn wiring hiển thị rõ | Hàng trăm bean, cần scope request/session, lifecycle phức tạp | Code wiring dài dần theo số class |
| DI container | Container đọc khai báo, tính đồ thị, quản lý scope | App server có nhiều bean, cần scope và proxy (transaction, security) | Lỗi wiring chỉ lộ lúc khởi động; wiring "ẩn" với người mới | Thời gian khởi động; phải học container |
| Service Locator trong code nghiệp vụ | Class tự gọi `locator.get(X.class)` | Code legacy chưa thể đổi constructor | Dependency ẩn khỏi API; thiếu bean là lỗi runtime ở nhánh ít chạy | Cao, và ẩn |
| `ServiceLoader` tại composition root | Tìm implementation khai báo qua module/META-INF | Plugin do bên thứ ba cung cấp, không biết trước lúc build | Dùng rải rác trong code nghiệp vụ, khi đó nó thành Service Locator | Thấp nếu chỉ gọi một chỗ |

**Khuyến nghị (quan điểm cá nhân)**: constructor injection ở mọi nơi, container ở composition root, và không gọi `ApplicationContext.getBean` trong code nghiệp vụ. Tôi chỉ nối tay khi toàn bộ ứng dụng có dưới khoảng vài chục object và không cần proxy của container. Tôi chỉ dùng `ServiceLoader` cho plugin, gọi ở một chỗ lúc khởi động.

## 3.5 Best practices

**Đặt interface trong package của bên dùng.** Mũi tên phụ thuộc chỉ đổi chiều khi abstraction thuộc về module mức cao (3.2.1). Ngoại lệ: interface dùng chung bởi nhiều bên dùng ngang hàng, khi đó đặt nó ở một module riêng mà cả hai cùng phụ thuộc.

**Dùng constructor injection cho mọi dependency bắt buộc.** Object bất biến, không `null`, và tạo được bằng `new` trong test (3.2.2). Ngoại lệ: dependency tùy chọn có mặc định hợp lý dùng setter; field của chính class test (mock, fixture) được phép inject qua field, vì không có client nào tạo class test bằng `new`.

**Coi constructor dài là tín hiệu cần kiểm tra, không phải ngưỡng cứng.** Tài liệu Spring gọi đây là code smell (3.2.2). Câu hỏi cần đặt ra là các tham số có được dùng bởi cùng một nhóm method không: nếu một nửa method dùng A, B và nửa kia dùng C, D, class đang chứa hai trách nhiệm, và theo 1.2.2 đó là cohesion thấp. Ngoại lệ: class điều phối ở composition root hoặc facade mỏng (chương 7), vốn có nhiệm vụ nối nhiều thứ.

**Không inject `ApplicationContext` vào code nghiệp vụ.** Làm vậy biến container thành Service Locator và giấu dependency. Khi cần tạo object có vòng đời ngắn, hãy inject một factory có kiểu cụ thể hoặc `ObjectProvider<T>`, interface của Spring cho phép xin bean lúc cần (`getObject()`) mà vẫn khai báo kiểu trên constructor. Ngoại lệ: code hạ tầng của chính framework.

**Không tạo interface cho mọi class chỉ để inject được.** Container inject được cả class cụ thể; interface chỉ cần ở ranh giới nơi có trục thay đổi hoặc nơi cần test double (chương 1, chương 11). Ngoại lệ: class phải là `final` (hoặc có method `final` cần advise) mà vẫn cần AOP. CGLIB không subclass được nó, nên cần interface để dùng JDK dynamic proxy, và trên Spring Boot còn phải đặt `spring.aop.proxy-target-class=false` (chương 6).

## 3.6 Lỗi thường gặp trong production

**Dependency ẩn nổ ở nhánh ít chạy.** *Triệu chứng*: ứng dụng khởi động bình thường, nhưng tác vụ đối soát chạy lúc 2 giờ sáng ném `NoSuchBeanDefinitionException`. *Nguyên nhân gốc*: code gọi `context.getBean(...)` bên trong method, nên container không kiểm tra dependency đó lúc khởi động. *Phát hiện*: grep `getBean(` ngoài package cấu hình; alert theo exception trong log job. *Khắc phục*: chuyển sang constructor injection để container báo lỗi ngay lúc start.

**Prototype bean bị "đóng băng" trong singleton.** *Triệu chứng*: object được khai báo scope prototype (mong mỗi lần một instance mới) nhưng trạng thái của nó bị chia sẻ giữa các request, gây rò dữ liệu giữa người dùng. *Nguyên nhân gốc*: injection chỉ xảy ra một lần khi singleton được tạo, nên singleton giữ mãi một instance prototype. *Phát hiện*: test đồng thời hai request kiểm tra trạng thái; log `hashCode` của instance. *Khắc phục*: inject `ObjectProvider<T>` và gọi `getObject()` mỗi lần cần.

**Vòng phụ thuộc lúc khởi động.** *Triệu chứng*: ứng dụng không start, stack trace có `BeanCurrentlyInCreationException`. *Nguyên nhân gốc*: A cần B trong constructor và B cần A, thường là dấu hiệu hai class đang chia một trách nhiệm. *Phát hiện*: lỗi lúc khởi động (constructor injection làm lỗi lộ sớm, đó là ưu điểm). *Khắc phục*: tách phần chung ra class thứ ba, hoặc cho một bên phát event thay vì gọi trực tiếp bên kia; cái giá của cách thứ hai (coupling qua thời gian và thứ tự) được phân tích ở chương 10. Đừng bật `spring.main.allow-circular-references=true` để né: từ Spring Boot 2.6, vòng phụ thuộc bị cấm mặc định, và bật lại cờ này chỉ giấu vấn đề trách nhiệm.

**Nghiệp vụ không test được nếu thiếu container.** *Triệu chứng*: test của quy tắc đặt hàng mất hàng chục giây vì phải khởi động toàn bộ context. *Nguyên nhân gốc*: field injection hoặc class nghiệp vụ phụ thuộc annotation/API của Spring. *Phát hiện*: thời gian chạy test unit; đếm test dùng `@SpringBootTest` cho logic thuần. *Khắc phục*: constructor injection, và đưa wiring ra `@Configuration` như ở 3.3.

## 3.7 Câu hỏi Senior/Architect

1. **DIP và DI khác nhau thế nào? Có DI mà không có DIP được không?** — DIP là hướng phụ thuộc, DI là cách nối; inject class hạ tầng cụ thể vẫn là DI nhưng không đảo mũi tên.
2. **Có interface rồi, vì sao code vẫn vi phạm DIP?** — Interface nằm ở package hạ tầng; nghiệp vụ vẫn import hạ tầng.
3. **Fowler và Seemann bất đồng gì về Service Locator? Bạn đứng về phía nào, trong bối cảnh nào?** — Ai khởi xướng việc nối và dependency có hiện trên API không; ngoại lệ plugin/`ServiceLoader`.
4. **Scope singleton của Spring khác Singleton pattern ở đâu?** — Một instance mỗi container hay mỗi classloader; ai ép; khả năng test.
5. **Vì sao constructor injection làm lỗi wiring lộ sớm hơn?** — Container phải thỏa mọi tham số trước khi tạo object; field injection bắt buộc cũng fail lúc start nhưng cho phép `new` object thiếu dependency; chỉ `getBean` trong method mới trì hoãn lỗi tới lúc nhánh đó chạy.
6. **Khi nào bạn nối tay thay vì dùng container?** — App nhỏ, thư viện, CLI; không cần proxy/scope; muốn wiring tường minh.
7. **Composition root nằm ở đâu trong một ứng dụng Spring Boot?** — Các class `@Configuration` và auto-configuration; nghiệp vụ không biết Spring.

## Nguồn tham khảo

- Martin — "The Dependency Inversion Principle", *C++ Report*, 1996. https://www.cs.utexas.edu/~downing/papers/DIP-1996.pdf (truy cập 2026-09-23)
- Martin — "Design Principles and Design Patterns", 2000. https://staff.cs.utu.fi/~jounsmed/doos_06/material/DesignPrinciplesAndPatterns.pdf (truy cập 2026-09-23)
- Wikipedia — SOLID (về nguồn gốc tên viết tắt). https://en.wikipedia.org/wiki/SOLID (truy cập 2026-09-23)
- Fowler — "Inversion of Control Containers and the Dependency Injection pattern", 2004. https://martinfowler.com/articles/injection.html (truy cập 2026-09-23)
- Seemann — "Service Locator is an Anti-Pattern", 2010. https://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern/ (truy cập 2026-09-23)
- Spring Framework reference — Dependency Injection. https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html (truy cập 2026-09-23)
- Javadoc `java.util.ServiceLoader`. https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html (truy cập 2026-09-23)
- Spring Boot 2.6 Release Notes (circular references). https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.6-Release-Notes (truy cập 2026-09-23)
- Spring blog — Spring Boot 4.1.1. https://spring.io/blog/2026/08/20/spring-boot-4-1-1-available-now/ (truy cập 2026-09-23)
