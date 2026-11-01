---
title: Thiết kế Domain Event — tên, độ hạt, payload và thời điểm dispatch
chapter: 5
status: final
updated: 2026-10-09
---

# 5. Thiết kế Domain Event — tên, độ hạt, payload và thời điểm dispatch

> **Tóm tắt** — Một domain event tồi không gây lỗi ngay; nó gây chi phí âm thầm cho mọi consumer trong nhiều năm. Chương này đi qua bốn quyết định khi định hình một domain event bên trong bounded context — tên, độ hạt, payload, metadata — rồi tới quyết định kỹ thuật dễ sai nhất: event được dispatch lúc nào so với commit. Luận điểm: domain event phải mang *ý định nghiệp vụ*, không chỉ *kết quả*; và thời điểm dispatch phải được chọn tường minh theo quan hệ với commit — trong transaction cho thay đổi phải nhất quán cùng database, sau commit cho mọi side effect ra ngoài — không bao giờ theo lúc gọi method. Phần đưa event ra khỏi context là việc của chương 6 và 7.
>
> **Tiền đề** — [Chương 1](./01-event-centric-thinking.md), [Chương 4](./04-aggregate-consistency-boundary.md)
>
> **Câu hỏi chương này trả lời**
> - Làm sao nhận ra một event là CRUD trá hình?
> - Event nên mang bao nhiêu dữ liệu, và metadata nào là bắt buộc?
> - Handler chạy trước hay sau commit, trong transaction nào, và vì sao điều đó quyết định tính đúng đắn?

## 5.1 Khái niệm & bài toán gốc

Ở [chương 4](./04-aggregate-consistency-boundary.md), aggregate quyết định và phát [domain event](./appendix-a-glossary.md#domain-event). Chương này hỏi: event đó trông như thế nào, và nó đi từ aggregate tới handler bằng con đường nào. Hai câu hỏi tưởng tách rời nhưng cùng một gốc: event là *bản ghi của một quyết định đã xong*. Hình dạng của nó phải ghi lại quyết định đủ rõ để người đọc không phải đoán; thời điểm dispatch phải đảm bảo quyết định thật sự đã xong.

Evans mô tả domain event là một phần đầy đủ của domain model, thường bất biến vì là bản ghi về quá khứ, thường chứa timestamp lúc xảy ra và định danh các entity liên quan, và thường có thêm timestamp lúc được ghi nhận vào hệ thống cùng định danh người ghi [Evans 2015]. Đó là điểm xuất phát cho phần metadata ở dưới.

Hai cách hỏng phổ biến nhất tương ứng với hai nửa của chương. Về hình dạng: event phản chiếu thao tác lưu trữ (`OrderUpdated`) thay vì quyết định nghiệp vụ. Về thời điểm: handler gửi email "đặt món thành công" trong khi transaction đặt món sau đó rollback, hoặc handler ghi dữ liệu mà không bao giờ được commit.

## 5.2 Cơ chế hoạt động

### 5.2.1 Tên và độ hạt: event ghi lại một quyết định

Tên event là động từ ở thì quá khứ trong ubiquitous language của context: `OrderPlaced`, `OrderConfirmedByRestaurant`, `CourierAssigned`. Thì quá khứ vì event là sự thật đã xảy ra mà consumer không thể từ chối; tên dạng mệnh lệnh (`PlaceOrder`) là command. Quy tắc này có lý do cơ học: tên là trường duy nhất mà *mọi* consumer đều đọc, và thường là thứ duy nhất được dùng để route, lọc và đếm. Một tên chung chung đẩy việc diễn giải xuống payload, nơi mỗi consumer tự diễn giải theo cách riêng.

**CRUD events** — `OrderCreated`, `OrderUpdated`, `OrderDeleted` — là anti-pattern phổ biến nhất của chương. Phần giải thích đầy đủ nằm ở đây; [chương 15](./15-adoption-antipatterns.md) chỉ liệt kê và trỏ về. Cơ chế gây hại như sau: `OrderUpdated` có thể do khách thêm món, nhà hàng xác nhận, hệ thống huỷ vì quá hạn hay admin sửa địa chỉ. Consumer muốn biết "nhà hàng đã xác nhận chưa" phải so field trước và sau, tức là phải biết model nội bộ của Ordering. Đó chính là coupling mà event được cho là loại bỏ. Thêm vào đó, nếu event chỉ mang trạng thái mới, consumer không có "trước", nên phải tự lưu bản sao để diff.

Phép thử độ hạt: **mỗi event nên tương ứng với một quyết định mà domain expert có tên gọi riêng.** Nếu hai tình huống dẫn tới phản ứng khác nhau ở consumer (khách huỷ → hoàn tiền đầy đủ; nhà hàng huỷ → hoàn tiền + phạt nhà hàng), chúng là hai event. Nếu chỉ khác nhau ở một giá trị mà consumer xử lý giống nhau, một event có field là đủ.

### 5.2.2 Payload: đủ để hiểu bên trong context

Bên trong một context, domain event nên mang **dữ liệu của quyết định**: những giá trị đã được dùng để quyết định và những giá trị mà quyết định tạo ra. `OrderPlaced` mang tổng tiền đã tính và voucher đã áp, vì consumer cần đúng con số mà khách đã thấy, không phải con số tính lại sau khi giá món thay đổi. Giới hạn trên: không đưa trạng thái aggregate không tham gia vào quyết định (ví dụ toàn bộ lịch sử đơn), vì mỗi field thêm vào là một thứ handler nội bộ có thể bắt đầu phụ thuộc, và khi đó refactor aggregate phải sửa cả handler. Quy tắc này khác với câu hỏi "integration event nên mỏng hay dày", vốn là quyết định về hợp đồng giữa các context và thuộc [chương 6](./06-integration-events-contracts.md).

### 5.2.3 Metadata: những gì mọi event đều cần

Tách metadata khỏi payload nghiệp vụ, vì metadata có cấu trúc giống nhau cho mọi event và được dùng bởi hạ tầng (dedup, ordering, tracing), còn payload chỉ có nghĩa với consumer nghiệp vụ.

| Trường | Ý nghĩa | Ai dùng | Vì sao cần |
|---|---|---|---|
| `eventId` | Định danh duy nhất của event | Consumer dedup (chương 8) | Không có nó thì không phân biệt được bản trùng với hai event giống hệt |
| `eventType` | Tên event | Router, deserializer | Chọn handler và schema |
| `occurredAt` | Thời điểm sự việc xảy ra trong domain | Logic nghiệp vụ, stream processing (chương 12) | Thứ tự nghiệp vụ, deadline |
| `recordedAt` | Thời điểm hệ thống ghi nhận | Audit, debug độ trễ | Phân biệt "xảy ra lúc nào" với "biết lúc nào" |
| `aggregateId`, `aggregateVersion` | Aggregate phát event và version sau thay đổi | Consumer kiểm tra thứ tự (chương 8), partition key (chương 6) | Phát hiện event đến sai thứ tự hoặc bị thiếu |
| [`correlationId`](./appendix-a-glossary.md#correlation-id) | Id chung của cả luồng nghiệp vụ gốc | Tracing, process manager (thành phần điều phối quy trình nhiều bước, chương 9) | Gom mọi event của một đơn hàng qua nhiều context |
| [`causationId`](./appendix-a-glossary.md#causation-id) | Id của message trực tiếp gây ra event này | Debug chuỗi nhân quả | Dựng lại cây "cái gì gây ra cái gì" (chương 14) |

Tách `occurredAt` và `recordedAt` có giá trị thực tế khi dữ liệu đến trễ: tài xế mất sóng, bấm "đã giao" lúc 12:00 nhưng app chỉ gửi được lúc 12:07. Logic tính thời gian giao phải dùng 12:00; điều tra độ trễ hệ thống phải dùng 12:07.

### 5.2.4 Raise: collect-then-dispatch

Có hai cách để aggregate "phát" event. Cách thứ nhất là **static publisher**: aggregate gọi `DomainEvents.raise(event)` và một registry toàn cục dispatch ngay. Cách thứ hai là **collect-then-dispatch**: aggregate chỉ ghi event vào một danh sách nội bộ; tầng ứng dụng lấy danh sách đó và dispatch sau khi lưu.

Collect-then-dispatch thắng vì hai lý do. Aggregate vẫn là code thuần, test được mà không cần mock hạ tầng: test gọi method rồi kiểm tra danh sách event. Và dispatch được dời tới một điểm do tầng ứng dụng kiểm soát (lúc lưu), nơi hạ tầng biết transaction đang mở. Bản thân điều này *chưa* đảm bảo chạy sau commit, nhưng nó cho phép `@TransactionalEventListener` (5.2.5) hoãn handler tới đúng phase; static publisher dispatch ngay bên trong method của aggregate nên không có điểm móc này. Spring Data hỗ trợ cách này: method đánh dấu `@DomainEvents` trên aggregate được repository gọi khi `save(..)`, `saveAll(..)`, `delete(..)`, `deleteAll(..)` và các biến thể batch, và `@AfterDomainEventPublication` dùng để xoá danh sách sau khi phát [Spring Data]. Một cái bẫy: `deleteById(..)` **không** phát event, vì repository không tải aggregate nên không có gì để hỏi danh sách event [Spring Data].

### 5.2.5 Dispatch: trước hay sau commit

Spring publish domain event qua `ApplicationEventPublisher` trong lúc gọi repository, tức là *bên trong* transaction đang mở [Spring Data]. Một `@EventListener` thường sẽ chạy ngay lập tức, đồng bộ, trong cùng transaction. Hệ quả có hai mặt: nếu handler ném lỗi, cả transaction rollback (có thể là điều bạn muốn, có thể không); nếu handler làm side effect ra ngoài (gửi email, gọi API) và sau đó transaction rollback, side effect không rút lại được.

`@TransactionalEventListener` giải quyết điều này bằng cách hoãn handler tới một phase của transaction: `BEFORE_COMMIT`, `AFTER_COMMIT` (mặc định), `AFTER_ROLLBACK`, `AFTER_COMPLETION` [Spring TEL]. Hai chi tiết quyết định tính đúng đắn:

1. **`fallbackExecution` mặc định là `false`**: nếu event được publish khi không có transaction nào đang chạy, listener *không chạy* và event bị bỏ [Spring TEL]. Trường hợp này xảy ra khi bạn gọi `ApplicationEventPublisher.publishEvent` trực tiếp từ code không có transaction. Với event publish qua `save()` của Spring Data thì khác: phần publish chạy bên trong transaction của chính repository method, nên listener vẫn chạy — nhưng sau commit của *riêng* lời gọi `save()` đó, không phải sau commit của cả use case [Spring Data source]. Nếu use case gọi hai `save()` mà thiếu `@Transactional` bao ngoài, listener của lần đầu có thể chạy trước khi lần thứ hai thất bại.
2. **Ở các phase sau commit, transaction đã kết thúc nhưng resource của nó có thể vẫn gắn với thread**, nên code truy cập dữ liệu trong listener vẫn tham gia vào transaction đã xong và thay đổi của nó *không được commit* [Spring TEL]. Muốn ghi trong listener, bạn phải mở transaction mới (`Propagation.REQUIRES_NEW`). Spring Modulith — bộ thư viện cho modular monolith trên Spring Boot — đóng gói đúng tổ hợp này thành `@ApplicationModuleListener` = `@Async` + `@Transactional(REQUIRES_NEW)` + `@TransactionalEventListener` [Spring Modulith].

Có một khoảng trống còn lại mà không annotation nào lấp được: nếu process chết *giữa* commit và lúc listener `AFTER_COMMIT` chạy xong, event mất. In-process dispatch không có độ bền. Lấp khoảng trống đó — bằng cách ghi event vào database cùng transaction — là nội dung của [chương 7](./07-reliable-publishing-outbox.md).

## 5.3 Ví dụ thực tế

Bối cảnh: Ordering context của *Ăn Liền*, Spring Boot 4.1 [Spring Boot 4.0], Java 25. Event hierarchy dùng sealed interface để compiler biết tập con đã đóng; từ Java 21, `switch` theo pattern trên `OrderEvent` báo lỗi biên dịch nếu thiếu nhánh.

```java
// Metadata tách khỏi payload, dùng chung cho mọi event của context.
public record EventMetadata(UUID eventId, Instant occurredAt, Instant recordedAt,
                            UUID aggregateId, long aggregateVersion,
                            UUID correlationId, UUID causationId) {}

public sealed interface OrderEvent permits OrderPlaced, OrderCancelledByCustomer,
                                           OrderCancelledByRestaurant {
    EventMetadata meta();
}

public record OrderPlaced(EventMetadata meta, UUID restaurantId, UUID customerId, long totalVnd,
                          String voucherCode, List<PlacedLine> lines,
                          DeliveryAddress deliveryAddress) implements OrderEvent {}

public record OrderCancelledByCustomer(EventMetadata meta, boolean kitchenStarted)
        implements OrderEvent {}

public record OrderCancelledByRestaurant(EventMetadata meta, RestaurantCancelReason reason)
        implements OrderEvent {}
```

Aggregate dùng collect-then-dispatch qua `AbstractAggregateRoot` của Spring Data, lớp cài sẵn `@DomainEvents` / `@AfterDomainEventPublication`:

```java
@Entity
public class Order extends AbstractAggregateRoot<Order> {
    // ... field như chương 4

    public void place(Clock clock, CommandContext ctx) {
        if (lines.isEmpty()) throw new EmptyOrder(id);
        status = OrderStatus.PLACED;
        // version + 1 vì JPA tăng @Version khi flush entity đã bị sửa; đúng khi mỗi command
        // phát một event — nhiều event trong một command thì tự đánh số trong aggregate
        var meta = new EventMetadata(UUID.randomUUID(), clock.instant(), clock.instant(),
                id, version + 1, ctx.correlationId(), ctx.commandId());
        registerEvent(new OrderPlaced(meta, restaurantId, customerId, totalVnd(), voucherCode,
                snapshotLines(), deliveryAddress));
    }
}

@Service
class PlaceOrderHandler {
    private final OrderRepository orders;
    private final Clock clock;                       // inject qua constructor (lược bỏ)

    @Transactional                                   // bắt buộc: không có transaction thì
    public void handle(PlaceOrder cmd, CommandContext ctx) {  // @TransactionalEventListener bỏ event
        Order order = orders.findById(cmd.orderId()).orElseThrow();
        order.place(clock, ctx);
        orders.save(order);                          // save() kích hoạt publish các event đã register
    }
}
```

Handler trong cùng context. Hai handler dưới đây minh hoạ hai lựa chọn khác nhau có chủ đích:

```java
@Component
class OrderPlacedHandlers {
    // counters, push: inject qua constructor (lược bỏ)

    // (1) Cập nhật thống kê nội bộ phải nhất quán với đơn: chạy TRONG transaction gốc.
    // Nếu ghi thống kê lỗi, đặt đơn rollback — chấp nhận được vì cùng database, cùng context.
    @EventListener
    void updateDailyCounter(OrderPlaced e) {
        counters.increment(e.restaurantId(), e.meta().occurredAt());
    }

    // (2) Gửi thông báo đẩy: chỉ khi đơn đã commit, transaction riêng, bất đồng bộ.
    // Mất thông báo khi process chết ngay sau commit là chấp nhận được với domain này;
    // nếu không chấp nhận được, dùng event publication registry (chương 7).
    @ApplicationModuleListener
    void notifyCustomer(OrderPlaced e) {
        push.send(e.meta().aggregateId(), "Đơn của bạn đã được gửi tới nhà hàng");
    }
}
```

Câu hỏi thiết kế quan trọng ở đây không phải chọn annotation nào, mà là với từng handler, **hỏng ở đâu thì chấp nhận được**: handler (1) chọn "hỏng thì cả đơn hỏng"; handler (2) chọn "đơn không bao giờ hỏng vì thông báo, nhưng thông báo có thể mất".

## 5.4 Trade-off & so sánh

Hai bảng: một cho hình dạng event, một cho thời điểm dispatch. Trục đánh đổi là **độ chính xác ngữ nghĩa và tính độc lập của consumer** với **số lượng loại event phải duy trì**, và **tính đúng đắn của side effect** với **độ trễ và độ phức tạp**.

| Độ hạt | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí duy trì |
|---|---|---|---|---|
| CRUD event (`OrderUpdated`) | Một event cho mỗi thao tác lưu trữ | Đồng bộ dữ liệu thô sang hệ khác không cần ngữ nghĩa (data lake) | Consumer cần biết *vì sao*: phải diff, phải biết model nội bộ | Thấp lúc đầu, cao về sau |
| Event theo quyết định nghiệp vụ | Một event cho mỗi quyết định có tên | Consumer phản ứng khác nhau theo tình huống | Domain chưa ổn định: nhiều event bị đổi tên | Trung bình |
| Event quá vụn (mỗi field một event) | Event cho từng thay đổi nhỏ | Hiếm khi | Consumer phải ghép nhiều event để hiểu một quyết định; thứ tự trở nên quan trọng | Cao |

| Thời điểm dispatch | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| `@EventListener` đồng bộ | Cùng transaction, cùng thread | Thay đổi phụ phải nhất quán với thay đổi chính, cùng database | Side effect ra ngoài; handler chậm kéo dài transaction | Thấp |
| `@TransactionalEventListener(AFTER_COMMIT)` | Sau commit, cùng thread | Side effect chỉ nên xảy ra khi đã commit | Process chết sau commit: mất event; ghi DB cần `REQUIRES_NEW` | Thấp |
| `@ApplicationModuleListener` | Sau commit, transaction mới, async | Handler độc lập, không được làm chậm request | Vẫn mất event nếu không bật publication registry | Trung bình |
| Event publication registry / outbox | Ghi event vào DB cùng transaction, xử lý lại khi lỗi | Không được mất event | Thêm bảng, job dọn, at-least-once nên handler phải idempotent | Trung bình–cao (chương 7) |

**Khuyến nghị**: event theo quyết định nghiệp vụ là mặc định duy nhất hợp lý bên trong một context. Về dispatch, mặc định `@ApplicationModuleListener` cho handler có side effect, `@EventListener` đồng bộ chỉ cho cập nhật bắt buộc nhất quán trong cùng database, và bật publication registry ngay khi có handler mà việc mất event là không chấp nhận được. Điều sẽ làm tôi đổi ý: hệ thống rất nhỏ, một database, không có side effect ra ngoài — khi đó `@EventListener` đồng bộ đơn giản và đủ.

## 5.5 Best practices

- **Mỗi event ứng với một quyết định domain expert gọi được tên** → vì consumer phản ứng theo quyết định, và một tên chung buộc họ phải hiểu model nội bộ → không áp dụng cho luồng đồng bộ dữ liệu thô có chủ đích (change data capture — CDC, chương 7 — sang kho dữ liệu), nơi không ai cần ngữ nghĩa.
- **Mang dữ liệu đã dùng để quyết định, không tính lại ở consumer** → vì giá và trạng thái có thể đổi sau thời điểm quyết định, consumer tính lại sẽ cho kết quả khác điều khách đã thấy → không áp dụng cho dữ liệu nhạy cảm không được phép lan rộng (xem chương 6 và 10 về PII).
- **Tách `occurredAt` khỏi `recordedAt`** → vì dữ liệu đến trễ là bình thường với thiết bị di động, và trộn hai mốc làm sai cả nghiệp vụ lẫn số liệu độ trễ → không áp dụng khi event chỉ do server tạo ra tức thời, hai mốc trùng nhau.
- **Đặt `@Transactional` ở command handler và kiểm tra bằng test** → vì event publish trực tiếp ngoài transaction bị bỏ mà không có log, còn event publish qua `save()` thì gắn với commit của riêng lời gọi đó thay vì của cả use case → không áp dụng nếu bạn chủ động bật `fallbackExecution`, nhưng khi đó phải chấp nhận handler chạy ngay khi chưa có gì được commit.
- **Không dùng `deleteById` với aggregate phát event khi xoá** → vì Spring Data không tải aggregate nên không phát event; dùng `findById` + `delete` → không áp dụng với aggregate không đăng ký event nào khi xoá, khi đó `deleteById` tránh được một lần SELECT.

## 5.6 Lỗi thường gặp trong production

**Event biến mất không dấu vết.** Triệu chứng: handler `@TransactionalEventListener` thỉnh thoảng không chạy; không exception. Nguyên nhân gốc: event được publish trực tiếp qua `ApplicationEventPublisher` ngoài transaction (thiếu `@Transactional`, hoặc gọi nội bộ qua `this.` khiến proxy không áp dụng), và `fallbackExecution=false` bỏ event. Phát hiện: đếm số event được publish so với số lần handler chạy (metric hai đầu); test tích hợp gọi command handler không có transaction. Khắc phục: đặt transaction ở đúng biên; với event không được mất, chuyển sang publication registry.

**Listener ghi DB nhưng dữ liệu không xuất hiện.** Triệu chứng: log báo listener chạy xong, nhưng bảng không có dòng mới. Nguyên nhân gốc: ghi trong phase `AFTER_COMMIT` mà không mở transaction mới, nên ghi vào transaction đã kết thúc. Phát hiện: với JPA thường *không có* `INSERT` nào trong SQL log (persistence context không được flush nữa); với JDBC có thể có `INSERT` mà không có `COMMIT`. Test tích hợp đọc lại bảng sau khi listener chạy. Khắc phục: `@Transactional(propagation = REQUIRES_NEW)` hoặc `@ApplicationModuleListener`.

**Email "đặt thành công" cho đơn không tồn tại.** Triệu chứng: khách nhận thông báo nhưng không thấy đơn. Nguyên nhân gốc: `@EventListener` đồng bộ gửi email trước khi transaction commit, rồi transaction rollback. Phát hiện: đối soát log gửi email với bảng đơn. Khắc phục: chuyển side effect ra ngoài sang phase sau commit.

**Consumer suy diễn sai từ `OrderUpdated`.** Triệu chứng: phạt nhà hàng cho những đơn mà chính khách huỷ. Nguyên nhân gốc: CRUD event không phân biệt người huỷ, consumer đoán từ trạng thái. Phát hiện: đối soát khiếu nại. Khắc phục: tách event theo quyết định, deprecate event cũ theo quy trình ở chương 13.

## 5.7 Câu hỏi Senior/Architect

1. Một đồng nghiệp lập luận `OrderUpdated` với toàn bộ trạng thái là linh hoạt nhất cho consumer. Bạn phản biện thế nào? — *Ý chính: consumer phải diff và biết model nội bộ; mất ý định; coupling ẩn; khi nào nó chấp nhận được (CDC sang data lake).*
2. Vì sao collect-then-dispatch tốt hơn static publisher? — *Ý chính: aggregate thuần, test được; gắn dispatch với lưu và transaction.*
3. Giải thích chính xác vì sao listener `AFTER_COMMIT` ghi DB có thể không được commit. — *Ý chính: resource transaction vẫn bound với thread; cần `REQUIRES_NEW`.*
4. Khi nào handler nên chạy trong cùng transaction với aggregate? — *Ý chính: cùng database, cùng context, phải nhất quán; chấp nhận lỗi handler làm rollback.*
5. Metadata nào bạn coi là bắt buộc, và thiếu từng cái thì hỏng gì? — *Ý chính: eventId → dedup; aggregateVersion → ordering; correlation/causation → tracing; occurredAt vs recordedAt.*
6. `@TransactionalEventListener` có làm event bền vững không? Nếu không, cần thêm gì? — *Ý chính: không; process chết sau commit thì mất; outbox/publication registry.*

## Nguồn tham khảo

- [Evans 2015] Eric Evans, *Domain-Driven Design Reference*, 2015. https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf — truy cập 2026-10-08.
- [Spring Data] Spring Data Commons, "Publishing Events from Aggregate Roots". https://docs.spring.io/spring-data/commons/reference/repositories/core-domain-events.html — truy cập 2026-10-08.
- [Spring Data source] Spring Data Commons, `EventPublishingRepositoryProxyPostProcessor` (mã nguồn; publish sau `proceed()` của repository method, bên trong transaction interceptor). https://github.com/spring-projects/spring-data-commons — truy cập 2026-10-09.
- [Spring TEL] Spring Framework Javadoc, `TransactionalEventListener`. https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html — truy cập 2026-10-08.
- [Spring Modulith] Spring Modulith Reference, "Working with Application Events". https://docs.spring.io/spring-modulith/reference/events.html — truy cập 2026-10-08.
- [Spring Boot 4.0] Spring Boot 4.0 release announcement, 20/11/2025. https://spring.io/blog/2025/11/20/spring-boot-4-0-0-available-now — truy cập 2026-10-08.
