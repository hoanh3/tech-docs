---
title: Kiểm thử và quan sát hệ thống hướng sự kiện
chapter: 14
status: final
updated: 2026-10-09
---

# 14. Kiểm thử và quan sát hệ thống hướng sự kiện

> **Tóm tắt** — Trong hệ thống đồng bộ, một lỗi thường hiện ra ngay dưới dạng exception trả về cho người gọi. Trong hệ thống event-driven, lỗi thường là *sự vắng mặt*: một event không được phát, một consumer không phản ứng, một quy trình dừng giữa chừng — và không ai nhận được exception nào. Chương này đi qua hai nửa của cùng một vấn đề: kiểm thử nhiều tầng trước khi deploy, và quan sát luồng nghiệp vụ bất đồng bộ khi chạy. Luận điểm: hệ thống event-driven không quan sát được nếu correlation id, causation id và trace context không nằm trong contract của event ngay từ đầu.
>
> **Tiền đề** — [Chương 5](./05-domain-event-design.md), [Chương 8](./08-consumer-idempotency-ordering.md), [Chương 9](./09-saga-process-manager.md), [Chương 11](./11-cqrs-read-models.md)
>
> **Câu hỏi chương này trả lời**
> - Kiểm thử từng tầng — aggregate, projection, process manager, contract, tích hợp — thế nào cho rẻ và đáng tin?
> - Làm sao nối một luồng nghiệp vụ đi qua nhiều consumer bất đồng bộ thành một trace?
> - Metric nào cho biết hệ thống *đúng*, không chỉ đang *chạy*?

## 14.1 Khái niệm & bài toán gốc

Hai thuộc tính của hệ thống event-driven làm kiểm thử và vận hành khó hơn. Thứ nhất, **nhân quả bị cắt đứt về mặt kỹ thuật**: request HTTP của khách kết thúc khi `OrderPlaced` được ghi vào outbox; mọi thứ sau đó — Kitchen tạo phiếu, Dispatch tìm tài xế — xảy ra trong các process khác, ở các thời điểm khác, không có call stack chung. Trace phân tán thông thường dựa vào việc truyền context theo lời gọi; ở đây không có lời gọi nào để truyền.

Thứ hai, **lỗi là sự vắng mặt**. Consumer không chạy thì không ném lỗi; event không được phát thì không ai biết đã thiếu. Hệ thống có thể "khoẻ" theo mọi metric kỹ thuật — CPU thấp, không exception, lag bằng không — trong khi một nửa số đơn treo ở trạng thái chờ.

Bài toán gốc vì vậy: thiết kế test để phát hiện sai sót trước deploy ở tầng rẻ nhất có thể, và thiết kế quan sát để phát hiện sự vắng mặt sau deploy.

## 14.2 Cơ chế hoạt động

### 14.2.1 Test aggregate: Given–When–Then trên event

Vì aggregate nhận command và phát event ([chương 4](./04-aggregate-consistency-boundary.md), [chương 5](./05-domain-event-design.md)), test tự nhiên nhất có dạng: *given* các event đã xảy ra (hoặc trạng thái ban đầu), *when* một command, *then* các event được phát hoặc một lỗi. Đây đúng là hình dạng kịch bản rút ra từ EventStorming ở [chương 3](./03-eventstorming-discovery.md). Test loại này chạy trong bộ nhớ, không cần database hay broker, và kiểm tra trực tiếp quyết định nghiệp vụ — tầng có tỉ lệ giá trị/chi phí cao nhất.

### 14.2.2 Test projection và process manager

Projection ([chương 11](./11-cqrs-read-models.md)) là hàm từ chuỗi event sang read model. Test: cho một chuỗi event (kể cả trùng và sai thứ tự), kiểm tra read model. Hai kịch bản bắt buộc là áp cùng event hai lần và áp event version thấp sau event version cao — chúng kiểm tra idempotency và xử lý sai thứ tự ở [chương 8](./08-consumer-idempotency-ordering.md).

Process manager ([chương 9](./09-saga-process-manager.md)) có thêm chiều thời gian. Test cần đồng hồ giả lập để có thể "tua" qua deadline mà không chờ thật — `Clock.fixed` không tua được, nên dùng một `MutableClock` tự viết (lớp con của `Clock` có `advance(Duration)`), hoặc inject lại `Clock.offset(base, Duration.ofMinutes(5))` trước khi chạy job quét deadline: given `PaymentAuthorized`, advance 5 phút, when job quét deadline chạy, then command bù trừ được phát.

### 14.2.3 Contract test cho message

Chương này bàn cách viết [contract test](./appendix-a-glossary.md#contract-test); quyền sở hữu hợp đồng đã được bàn ở [chương 6](./06-integration-events-contracts.md). Với consumer-driven contract, consumer viết test mô tả message nó mong đợi (field nào, kiểu gì, giá trị mẫu); công cụ như Pact sinh ra một file contract; pipeline của producer chạy contract đó, gọi code tạo message thật và kiểm tra khớp. Pact JVM vẫn được duy trì và hỗ trợ message contract [Pact JVM].

Contract test bắt được thứ mà schema registry không bắt được: registry kiểm tra *mọi* thay đổi theo quy tắc chung, còn contract test kiểm tra đúng những field mà từng consumer cụ thể đang dùng. Nó cũng là chỗ *sớm nhất* — trước deploy — có thể bắt được một phần thay đổi ngữ nghĩa ([chương 13](./13-event-versioning.md)), nếu contract chứa giá trị mẫu có ý nghĩa ("đơn 2 món giá 50.000 thì `totalVnd` = 100.000").

### 14.2.4 Test tích hợp với broker thật

Test tích hợp chạy Kafka thật bằng Testcontainers. Module Kafka của Testcontainers cung cấp `KafkaContainer` (image `apache/kafka`) và `ConfluentKafkaContainer` (image `cp-kafka` từ 7.4.0); class Kafka cũ thời ZooKeeper đã deprecated [Testcontainers Kafka]. Spring Boot hỗ trợ `@ServiceConnection` cho các container này từ Boot 3.1, tự cấu hình bootstrap servers cho ứng dụng trong test [Spring Boot Testcontainers].

Vì xử lý bất đồng bộ, assertion phải *chờ có giới hạn*: "trong vòng 10 giây, bảng `kitchen_tickets` có dòng cho đơn 42". Awaitility là thư viện phổ biến cho kiểu assertion này và vẫn đang được duy trì [Awaitility]. Không bao giờ dùng `Thread.sleep` cố định: quá ngắn thì test chập chờn, quá dài thì test chậm.

### 14.2.5 Correlation, causation và trace context

Metadata `correlationId` và `causationId` định nghĩa ở [chương 5](./05-domain-event-design.md) là xương sống của quan sát. Mỗi message mới được tạo ra khi xử lý một message cũ phải: giữ nguyên `correlationId` của message gốc, và đặt `causationId` bằng `eventId` của message gây ra nó. Khi đó, chỉ với dữ liệu log, bạn dựng được cả cây nhân quả của một đơn hàng qua mọi context.

Trace phân tán chuẩn hoá điều này. W3C Trace Context (Recommendation, 2021) định nghĩa header `traceparent` (version, trace-id, parent-id, flags) và `tracestate` cho dữ liệu riêng của vendor [W3C Trace Context]. Với messaging, trace context đi trong header của message. OpenTelemetry có semantic conventions cho messaging, nhưng tính đến 10/2026 chúng vẫn ở trạng thái **Development**, chưa stable; chúng định nghĩa các loại operation (`create`, `send`, `receive`, `process`, `settle`), attribute như `messaging.system`, `messaging.destination.name`, `messaging.consumer.group.name`, và khuyến nghị dùng **span link** làm cơ chế mặc định để nối producer với consumer [OTel messaging spans]. Span link thay vì quan hệ cha–con có lý do: một consumer xử lý batch nhận message từ nhiều trace khác nhau, và một span không thể có nhiều cha.

Spring Kafka hỗ trợ observation qua Micrometer, nhưng **mặc định tắt** — cả ở `KafkaTemplate` (`setObservationEnabled`) lẫn ở listener container (`observationEnabled`); khi bật, trace context được ghi vào header của record [Spring Kafka observation]. Với batch listener, cần thêm cấu hình để có observation cho từng record [Spring Kafka observation]. Mặc định có thể khác giữa các phiên bản Boot; hãy luôn đặt tường minh `observation-enabled: true` như ví dụ ở 14.3 thay vì dựa vào default.

Luận điểm của chương nằm ở đây: correlation id và trace context phải được *mọi* producer ghi và *mọi* consumer truyền tiếp. Thêm vào sau vẫn làm được từng service một, vì đó chỉ là field tuỳ chọn ([chương 13](./13-event-versioning.md)). Nhưng cây nhân quả đứt ở mọi hop chưa nâng cấp, nên bạn trả chi phí sửa từng service mà chỉ nhận được giá trị khi service cuối cùng xong; còn mọi event đã lưu trước đó — kể cả event dùng để replay — vĩnh viễn không có chúng.

### 14.2.6 Metric nghiệp vụ và metric kỹ thuật

| Loại | Metric | Phát hiện được gì |
|---|---|---|
| Kỹ thuật | Consumer lag theo group *và theo partition* | Consumer chậm; poison message chặn một partition (chương 8) |
| Kỹ thuật | Kích thước DLQ, tốc độ vào DLQ | Lỗi vĩnh viễn, contract vỡ |
| Kỹ thuật | Tuổi dòng outbox cũ nhất chưa gửi | Relay kẹt, `xmin` bị giữ (chương 7) |
| Kỹ thuật | Độ trễ projection (`now − occurredAt` tại lúc áp) | Read model trễ (chương 11) |
| Nghiệp vụ | Số instance ở mỗi bước quy trình quá thời hạn | Quy trình treo — *sự vắng mặt* (chương 9) |
| Nghiệp vụ | Tỉ lệ saga kết thúc bằng bù trừ | Nhà hàng từ chối nhiều, thanh toán lỗi |
| Nghiệp vụ | Đối soát: số `OrderPlaced` vs số `KitchenTicketCreated` theo khung giờ | Event bị mất giữa hai context |

Metric nghiệp vụ là thứ duy nhất phát hiện được sự vắng mặt *khi mọi thành phần kỹ thuật đều đang chạy* (consumer bỏ qua event vì schema lạ, deadline không được lên lịch), vì chúng đo *kết quả kỳ vọng*, không đo hoạt động.

### 14.2.7 Event catalog

Câu hỏi "event này ai phát, ai nghe" trở nên khó trả lời khi có vài chục topic. Event catalog trả lời bằng tài liệu sinh từ nguồn thật: AsyncAPI ([chương 6](./06-integration-events-contracts.md)), schema registry, và danh sách consumer group thực tế. EventCatalog là một công cụ mã nguồn mở, tự host, cho việc này; phần lớn mã dùng license MIT, một số tính năng có license thương mại [EventCatalog]. Giá trị của catalog nằm ở việc so sánh với [context map](./appendix-a-glossary.md#context-map) ([chương 2](./02-bounded-context-and-events.md)): consumer có trong catalog mà không có trong map là consumer ẩn.

## 14.3 Ví dụ thực tế

Test aggregate dạng Given–When–Then, chạy trong bộ nhớ:

```java
class OrderTest {
    private final Clock clock = Clock.fixed(Instant.parse("2026-10-08T12:00:00Z"), ZoneOffset.UTC);

    @Test
    void placing_an_order_emits_OrderPlaced_with_the_total_the_customer_saw() {
        // given
        Order order = Order.draft(ORDER_ID, RESTAURANT_ID, CUSTOMER_ID);
        order.addLine(menuItem("Phở bò", 50_000), 2);

        // when
        order.place(clock, CommandContext.root());

        // then
        assertThat(order.domainEvents())
            .singleElement()
            .isInstanceOfSatisfying(OrderPlaced.class, e -> {
                assertThat(e.totalVnd()).isEqualTo(100_000);
                assertThat(e.meta().occurredAt()).isEqualTo(clock.instant());
            });
    }

    @Test
    void cannot_add_lines_after_placing() {
        Order order = placedOrder();
        assertThatThrownBy(() -> order.addLine(menuItem("Trà đá", 5_000), 1))
            .isInstanceOf(OrderNotEditable.class);
    }
}
```

(`domainEvents()` là accessor tự thêm để test đọc danh sách event đã register; `AbstractAggregateRoot` để method tương ứng ở mức protected.)

Test tích hợp end-to-end giữa Ordering (producer qua outbox) và Kitchen (consumer), với Kafka thật:

```java
@SpringBootTest
@Testcontainers
class OrderToKitchenIntegrationTest {

    @Autowired KitchenTicketRepository kitchenTickets;
    @Autowired TestOutboxRelay outboxRelay;          // resendLastBatch() là hook chỉ có trong test

    // org.testcontainers.kafka.KafkaContainer (không phải class cũ thời ZooKeeper).
    // Testcontainers 2.x đổi tên artifact/package của một số module — kiểm tra theo phiên bản bạn dùng.
    @Container @ServiceConnection
    static KafkaContainer kafka = new KafkaContainer("apache/kafka:4.3.1");

    @Container @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17");  // org.testcontainers.postgresql (2.x)

    @Test
    void placed_order_creates_exactly_one_kitchen_ticket_even_if_event_is_redelivered() {
        UUID orderId = placeOrderViaApi();

        await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
            assertThat(kitchenTickets.findByOrderId(orderId)).isPresent());

        outboxRelay.resendLastBatch();                      // mô phỏng relay gửi lại sau sự cố

        await().during(Duration.ofSeconds(2)).atMost(Duration.ofSeconds(5)).untilAsserted(() ->
            assertThat(kitchenTickets.countByOrderId(orderId)).isEqualTo(1));
    }
}
```

Test tích hợp này kiểm tra đúng thứ chương 7 và 8 hứa: at-least-once ở producer, idempotent ở consumer. `await().during(...)` khẳng định điều kiện *giữ đúng* trong một khoảng thời gian, không chỉ đúng tại một thời điểm — cần thiết khi kiểm tra rằng một thứ *không* xảy ra.

Contract test cho message với Pact. Phía consumer (Kitchen) ghi lại kỳ vọng; phía producer (Ordering) chứng minh code thật sinh ra đúng message đó:

```java
// Kitchen — consumer test: sinh file contract
@ExtendWith(PactConsumerTestExt.class)
@PactTestFor(providerName = "ordering", providerType = ProviderType.ASYNCH)
class OrderPlacedContractTest {

    @Pact(consumer = "kitchen")
    MessagePact orderPlaced(MessagePactBuilder builder) {
        return builder.expectsToReceive("an order placed with two items")
            .withContent(new PactDslJsonBody()
                .stringType("orderId")
                .integerType("totalVnd", 100_000)          // 2 × 50.000: giá trị mẫu có nghĩa
                .minArrayLike("items", 1)
                    .stringType("name").integerType("quantity").closeObject().closeArray())
            .toPact();
    }

    @Test
    void kitchen_can_handle_it(List<Message> messages) {
        handler.on(parse(messages.get(0).contentsAsBytes()));   // chạy đúng code consumer thật
    }
}

// Ordering — provider verification: chạy trong pipeline của producer
@Provider("ordering")
@PactFolder("pacts")
class OrderingPactVerificationTest {
    @PactVerifyProvider("an order placed with two items")
    String orderPlaced() {
        return translator.toJson(sampleOrderPlaced(2, 50_000));    // payload do lớp dịch thật sinh ra
    }
}
```

Test projection, chạy trong bộ nhớ, kiểm tra trùng và sai thứ tự:

```java
@Test
void projection_is_idempotent_and_ignores_stale_events() {
    projection.on(kitchenEvent(ORDER_ID, version(3), "READY"));
    projection.on(kitchenEvent(ORDER_ID, version(3), "READY"));   // trùng
    projection.on(kitchenEvent(ORDER_ID, version(2), "COOKING")); // đến muộn
    assertThat(readModel.get(ORDER_ID).kitchenStatus()).isEqualTo("READY");
}
```

Bật observation cho Spring Kafka để trace đi qua header. Chỉ bật observation thì chưa có span: cần thêm Micrometer Tracing bridge (ví dụ `micrometer-tracing-bridge-otel`) và một exporter (ví dụ OTLP); không có bridge, observation chỉ sinh metric.

```yaml
spring:
  kafka:
    template:
      observation-enabled: true      # mặc định tắt — phải bật ở cả producer...
    listener:
      observation-enabled: true      # ...và consumer
management:
  tracing:
    sampling:
      probability: 0.1   # lấy mẫu 10% để giới hạn chi phí; đơn lỗi hiếm vẫn tra được qua correlationId trong log
```

Truy vấn đối soát chạy mỗi 5 phút trong kho dữ liệu vận hành (không trong code của Kitchen). `ordering_replica` là bản sao CDC/analytics của bảng `orders`, đọc trực tiếp từ database Ordering chứ không qua topic sự kiện — nguồn đối soát phải độc lập với đường ống event, nếu không event mất ở cả hai phía và truy vấn luôn trống:

```sql
-- Đơn đã đặt hơn 2 phút mà Kitchen chưa có phiếu: event mất, consumer chết, hoặc lag lớn.
SELECT o.order_id, o.placed_at
  FROM ordering_replica.orders o
  LEFT JOIN kitchen_tickets k ON k.order_id = o.order_id
 WHERE o.status = 'PLACED'
   AND o.placed_at < now() - interval '2 minutes'
   AND k.order_id IS NULL;
```

## 14.4 Trade-off & so sánh

Trục đánh đổi: **tốc độ và độ ổn định của test** với **độ trung thực so với production**, và **chi phí thu thập dữ liệu quan sát** với **khả năng chẩn đoán**.

| Tầng test | Cơ chế | Bắt được | Bỏ sót | Chi phí |
|---|---|---|---|---|
| Aggregate (Given–When–Then) | Trong bộ nhớ | Quyết định nghiệp vụ, invariant | Dispatch, transaction, serialize | Rất thấp |
| Projection / process manager | Trong bộ nhớ, đồng hồ giả | Idempotency, sai thứ tự, deadline | Hành vi broker thật | Thấp |
| Contract test | Producer chạy kỳ vọng của consumer | Field consumer dùng bị đổi, một phần thay đổi ngữ nghĩa | Hành vi runtime | Thấp–trung bình |
| Tích hợp (Testcontainers) | Broker và DB thật | Cấu hình, serialize, outbox, retry | Tải, mạng thật | Trung bình |
| End-to-end nhiều service | Môi trường đầy đủ | Luồng thật | Ít khi xác định được nguyên nhân; chập chờn | Cao |

| Cơ chế quan sát | Khi nào thắng | Khi nào thua |
|---|---|---|
| Correlation/causation id trong log | Luôn: rẻ, không phụ thuộc vendor | Cần tìm kiếm log tốt để dựng cây |
| Distributed tracing (OTel, span link) | Phân tích độ trễ từng bước, trực quan | Semconv messaging chưa stable; sampling làm mất trace hiếm |
| Metric nghiệp vụ và đối soát | Phát hiện sự vắng mặt | Phải được thiết kế cho từng quy trình |

**Khuyến nghị**: đầu tư nhiều nhất vào test aggregate và projection; một số ít test tích hợp cho các đường then chốt (outbox → consumer, retry → DLQ); contract test cho mọi integration event có nhiều consumer; hạn chế end-to-end nhiều service. Về quan sát: correlation/causation id là bắt buộc từ ngày đầu, tracing là bổ sung, và mỗi quy trình nghiệp vụ quan trọng phải có ít nhất một metric "quá thời hạn". Điều sẽ làm tôi đổi ý về tracing: khi OTel messaging semconv đạt stable và framework hỗ trợ đầy đủ, chi phí bật tracing giảm đáng kể.

## 14.5 Best practices

- **Viết test aggregate bằng event, không bằng trạng thái nội bộ** → vì event là hợp đồng của aggregate, còn trạng thái nội bộ có thể refactor tự do → không áp dụng khi cần kiểm tra một invariant không lộ ra qua event.
- **Mỗi projection có test cho trùng và sai thứ tự** → vì đó là điều kiện thường ngày, không phải trường hợp biên → không cần khi projection chỉ được dựng lại toàn bộ (truncate + replay) từ một nguồn đã khử trùng.
- **Không dùng `Thread.sleep` trong test bất đồng bộ** → vì thời gian cố định vừa chập chờn vừa chậm; dùng chờ có giới hạn → không có ngoại lệ.
- **Đưa `correlationId`, `causationId` và trace context vào contract của mọi event từ ngày đầu** → vì thêm sau chỉ có giá trị khi hop cuối cùng được sửa, và event cũ không bao giờ có chúng → có thể bỏ qua cho event chỉ dùng nội bộ trong một module, không bao giờ rời process.
- **Bật observation ở cả producer lẫn consumer** → vì Spring Kafka tắt mặc định, bật một đầu thì trace vẫn đứt → không cần nếu bạn chỉ dựa vào correlationId trong log, không dùng distributed tracing.
- **Mỗi quy trình nghiệp vụ có ít nhất một metric "quá thời hạn" và một truy vấn đối soát** → vì chỉ chúng phát hiện được sự vắng mặt → không áp dụng cho luồng không có kỳ vọng thời gian.

## 14.6 Lỗi thường gặp trong production

**Trace đứt ở ranh giới Kafka.** Triệu chứng: trace của request đặt món dừng ở producer; trace của Kitchen là một trace riêng không nối được. Nguyên nhân gốc: observation chỉ bật ở một đầu, hoặc relay outbox tạo message mà không mang trace context từ request gốc. Phát hiện: tỉ lệ span consumer có link tới span producer. Khắc phục: lưu trace context vào cột metadata của outbox cùng event; relay đặt lại header; bật observation hai đầu.

**Test tích hợp chập chờn.** Triệu chứng: test lúc pass lúc fail trên CI. Nguyên nhân gốc: `Thread.sleep` cố định; hoặc consumer group dùng chung giữa các test và đọc message của test khác. Phát hiện: lịch sử CI của từng test. Khắc phục: chờ có giới hạn; group id và topic riêng cho mỗi test.

**Mọi dashboard xanh, khách vẫn phàn nàn.** Triệu chứng: không alert nào, nhưng ticket hỗ trợ về đơn treo tăng. Nguyên nhân gốc: chỉ có metric kỹ thuật; sự vắng mặt (consumer bỏ qua event vì schema lạ, process manager không lên lịch deadline) không làm metric kỹ thuật nào đổi. Phát hiện: metric "quá thời hạn" và đối soát. Khắc phục: bổ sung metric nghiệp vụ cho mỗi quy trình.

**Không ai biết một consumer tồn tại.** Triệu chứng: deprecate một event, một hệ thống báo cáo ở bộ phận khác ngừng chạy. Nguyên nhân gốc: consumer không được tài liệu hoá. Phát hiện: liệt kê consumer group trên cluster và so với event catalog. Khắc phục: catalog sinh từ cluster thật; yêu cầu đăng ký consumer.

## 14.7 Câu hỏi Senior/Architect

1. Vì sao test Given–When–Then trên event có tỉ lệ giá trị/chi phí cao nhất? — *Ý chính: kiểm tra quyết định nghiệp vụ; trong bộ nhớ; ánh xạ thẳng từ EventStorming.*
2. Contract test bắt được gì mà schema registry không bắt được? — *Ý chính: field cụ thể consumer dùng; giá trị mẫu có nghĩa; một phần thay đổi ngữ nghĩa.*
3. Vì sao OTel khuyến nghị span link thay vì quan hệ cha–con giữa producer và consumer? — *Ý chính: batch nhận từ nhiều trace; một span không thể nhiều cha.*
4. Phát hiện "sự vắng mặt" bằng cách nào? — *Ý chính: metric quá thời hạn; đối soát giữa hai context; kỳ vọng nghiệp vụ.*
5. Correlation id và causation id khác nhau thế nào, và mỗi cái trả lời câu hỏi gì? — *Ý chính: cùng luồng gốc vs nguyên nhân trực tiếp; dựng cây nhân quả.*
6. Trace context đi qua outbox thế nào? — *Ý chính: lưu cùng event trong outbox; relay đặt lại header; nếu không trace đứt.*

## Nguồn tham khảo

- [Pact JVM] Pact JVM. https://github.com/pact-foundation/pact-jvm — truy cập 2026-10-08.
- [Testcontainers Kafka] Testcontainers for Java, Kafka module. https://java.testcontainers.org/modules/kafka/ — truy cập 2026-10-08.
- [Spring Boot Testcontainers] Spring Boot Reference, "Testcontainers". https://docs.spring.io/spring-boot/reference/testing/testcontainers.html — truy cập 2026-10-08.
- [Awaitility] Awaitility. https://github.com/awaitility/awaitility — truy cập 2026-10-08.
- [W3C Trace Context] W3C Recommendation, "Trace Context", 23/11/2021. https://www.w3.org/TR/trace-context/ — truy cập 2026-10-08.
- [OTel messaging spans] OpenTelemetry, "Semantic conventions for messaging spans". https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/ — truy cập 2026-10-08.
- [Spring Kafka observation] Spring for Apache Kafka Reference, "Monitoring / Micrometer Observation". https://docs.spring.io/spring-kafka/reference/kafka/micrometer.html — truy cập 2026-10-08.
- [EventCatalog] EventCatalog. https://github.com/event-catalog/eventcatalog — truy cập 2026-10-08.
