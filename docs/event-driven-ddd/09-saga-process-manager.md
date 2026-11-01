---
title: Quy trình nghiệp vụ dài — Saga, Process Manager, choreography vs orchestration
chapter: 9
status: final
updated: 2026-10-09
---

# 9. Quy trình nghiệp vụ dài — Saga, Process Manager, choreography vs orchestration

> **Tóm tắt** — Một đơn ở *Ăn Liền* đi qua bốn context: đặt món, thanh toán, bếp, giao hàng. Không có transaction nào bao được cả bốn, và bất kỳ bước nào cũng có thể thất bại sau khi các bước trước đã commit. Chương này trả lời ba câu hỏi: ai giữ trạng thái của quy trình, ai quyết định bước tiếp theo, và thất bại được bù trừ thế nào. Luận điểm (là quan điểm, chương sẽ biện luận): choreography hợp với luồng ngắn; khi luồng có nhiều bước có bù trừ hoặc có deadline, cần một process manager giữ trạng thái tường minh, nếu không trạng thái quy trình chỉ tồn tại ngầm trong log của nhiều service.
>
> **Tiền đề** — [Chương 4](./04-aggregate-consistency-boundary.md), [Chương 7](./07-reliable-publishing-outbox.md), [Chương 8](./08-consumer-idempotency-ordering.md)
>
> **Câu hỏi chương này trả lời**
> - Saga là gì, và vì sao nó không phải "distributed transaction có rollback"?
> - Choreography hay orchestration — chọn theo tiêu chí nào?
> - Thiết kế bước bù trừ, deadline và cách nhận diện điểm không quay lại thế nào?

## 9.1 Khái niệm & bài toán gốc

[Chương 4](./04-aggregate-consistency-boundary.md) đặt ra quy tắc: mỗi transaction sửa một aggregate, và phối hợp giữa các aggregate bằng eventual consistency. Quy tắc đó đúng, nhưng nó đẩy một bài toán đi chỗ khác: khi nghiệp vụ cần nhiều aggregate ở nhiều context thay đổi theo một trình tự, và một bước giữa chừng thất bại, các bước đã commit trước đó phải được xử lý.

Cách cổ điển là distributed transaction (2PC/XA): một coordinator giữ khoá ở mọi participant cho tới khi tất cả đồng ý commit. Cách này bị loại trong kiến trúc này vì ba lý do cơ học: khoá giữ xuyên mạng làm availability của cả quy trình bằng tích availability của từng participant; coordinator chết giữa chừng để participant ở trạng thái "chưa biết" và giữ khoá; và các bên thứ ba như cổng thanh toán không tham gia 2PC của bạn.

[Saga](./appendix-a-glossary.md#saga) xuất phát từ bài báo năm 1987 của Garcia-Molina và Salem về giao dịch chạy lâu trong database: chia một giao dịch chạy lâu thành chuỗi giao dịch con, mỗi giao dịch con có một giao dịch bù trừ, và nếu chuỗi không hoàn thành thì chạy các giao dịch bù trừ cho những bước đã xong [Garcia-Molina & Salem 1987]. Trong kiến trúc microservices, ý tưởng được dùng lại ở quy mô lớn hơn: mỗi bước là local transaction trong một service, và bước bù trừ là một thao tác nghiệp vụ mới.

Điểm cần nắm ngay: saga **không có isolation**. Giữa lúc bước 1 commit và lúc bước 3 thất bại, thế giới bên ngoài đã thấy kết quả của bước 1. Bù trừ không phải rollback — nó là một sự việc mới đè lên sự việc cũ, và người khác có thể đã phản ứng với sự việc cũ.

## 9.2 Cơ chế hoạt động

### 9.2.1 Compensating action không phải rollback

Rollback huỷ thay đổi chưa commit, nên không ai thấy nó. [Compensating action](./appendix-a-glossary.md#compensating-action) là thao tác nghiệp vụ ngược nghĩa trên thay đổi đã commit: hoàn tiền sau khi đã trừ tiền, huỷ phiếu nấu sau khi đã tạo. Hai hệ quả thiết kế. Thứ nhất, bù trừ phải có nghĩa trong ngôn ngữ nghiệp vụ, nên domain expert phải định nghĩa nó — "hoàn tiền" có thể kèm phí, "huỷ phiếu nấu" sau khi bếp đã nấu có thể không trả lại được nguyên liệu. Thứ hai, bù trừ có thể thất bại, nên bản thân nó phải retry được và idempotent ([chương 8](./08-consumer-idempotency-ordering.md)).

### 9.2.2 Phân loại bước: compensatable, pivot, retriable

Richardson phân loại các bước của saga thành ba loại, và Microsoft dùng cùng phân loại trong hướng dẫn kiến trúc Azure [Richardson 2018; Microsoft Saga]:

| Loại bước | Ý nghĩa | Ví dụ ở *Ăn Liền* |
|---|---|---|
| Compensatable | Có thể bù trừ nếu bước sau thất bại | Giữ chỗ tiền (authorize), tạo đơn |
| [Pivot](./appendix-a-glossary.md#pivot-transaction) | Điểm không quay lại: sau khi nó commit, saga phải đi tới cùng | Transaction ở Kitchen *chấp nhận* xác nhận của nhà hàng; nó thất bại nếu đơn không còn ở trạng thái chờ, và app nhà hàng chỉ hiển thị "bắt đầu nấu" sau khi được chấp nhận |
| Retriable | Sau pivot; không bù trừ, chỉ retry tới khi thành công | Capture tiền, ghép tài xế, gửi thông báo |

Phân loại này biến thiết kế saga thành một câu hỏi có cấu trúc: **bước nào là pivot?** Mọi bước trước pivot phải có bù trừ; mọi bước sau pivot phải được thiết kế để chắc chắn thành công sau đủ lần retry. Đặt bước rủi ro (có thể bị từ chối) *trước* pivot, và bước chắc chắn *sau* pivot. Ở *Ăn Liền*, chỉ authorize tiền trước khi nhà hàng xác nhận, và chỉ capture sau khi món đã giao — vì capture rồi phải hoàn tốn phí và chậm hơn nhiều so với huỷ authorize.

Một bước sau pivot có thể thất bại vĩnh viễn vì lý do nghiệp vụ, như không tìm được tài xế sau 30 phút. "Retry tới khi thành công" không áp được; saga khi đó không quay lui mà chuyển sang một luồng nghiệp vụ *tiến tới* khác (hoàn tiền cho khách kèm trả phí nấu cho nhà hàng), với deadline riêng do domain expert định nghĩa.

### 9.2.3 Thiếu isolation và countermeasures

Vì kết quả trung gian lộ ra ngoài, saga gặp các bất thường mà transaction ACID không có: lost update, dirty read, nonrepeatable read. Richardson liệt kê các countermeasure, và hướng dẫn Saga của Microsoft liệt kê cùng tập: semantic lock, commutative updates, pessimistic view, reread value, version file, và quyết định theo giá trị rủi ro (by value) [Richardson 2018; Microsoft Saga]. Chương này chỉ dùng countermeasure hay gặp nhất là **semantic lock**; các countermeasure còn lại xem Richardson chương 4. **Semantic lock**: đánh dấu bản ghi bằng một trạng thái trung gian (`PENDING_PAYMENT`) để các thao tác khác biết bản ghi đang nằm trong một saga dở dang và xử lý tương ứng — từ chối, chờ, hoặc cho qua có điều kiện.

### 9.2.4 Choreography và orchestration

Có hai cách điều phối các bước. Với [choreography](./appendix-a-glossary.md#choreography), không ai giữ toàn cảnh: Payment nghe `OrderPlaced` rồi authorize và phát `PaymentAuthorized`; Kitchen nghe `PaymentAuthorized` rồi gửi yêu cầu cho nhà hàng; và cứ thế. Với [orchestration](./appendix-a-glossary.md#orchestration), một thành phần điều phối gửi command tới từng participant và quyết định bước tiếp theo dựa trên kết quả.

[Process manager](./appendix-a-glossary.md#process-manager) trong *Enterprise Integration Patterns* là đúng thành phần điều phối đó: một đơn vị trung tâm giữ trạng thái của chuỗi xử lý và quyết định bước tiếp theo dựa trên kết quả trung gian, đổi lại nó có thể trở thành điểm nghẽn [Hohpe & Woolf]. Process manager chính là một [policy](./appendix-a-glossary.md#policy) ([chương 3](./03-eventstorming-discovery.md)) có trạng thái: policy thuần "khi X thì Y" đủ cho choreography, còn khi cần nhớ đã qua bước nào thì phải lưu trạng thái. Trong thực tế, "saga orchestrator" và "process manager" thường được dùng như đồng nghĩa; bộ tài liệu này dùng "process manager" cho thành phần và "saga" cho quy trình có bù trừ mà nó điều phối.

Khác biệt cơ học giữa hai cách nằm ở **trạng thái quy trình được lưu ở đâu**. Với choreography, trạng thái "đơn 42 đang ở bước nào" không nằm ở đâu cả — nó là tổng hợp ngầm của trạng thái từng service, và muốn biết phải đi hỏi từng nơi hoặc dựng read model từ event của tất cả. Với orchestration, trạng thái là một bản ghi cụ thể trong database của process manager. Điều này quyết định khả năng trả lời câu hỏi vận hành phổ biến nhất: "đơn này đang kẹt ở đâu?".

Nơi lưu trạng thái còn quyết định chi phí bù trừ. Với choreography, mỗi participant đã commit phải tự nghe event thất bại của *mọi* bước phía sau để biết khi nào bù trừ; thêm một bước là sửa listener của mọi participant đứng trước nó, nên số cặp phụ thuộc tăng theo bình phương số bước. Process manager gom tri thức "thất bại ở bước k thì bù trừ bước 1..k−1" về một chỗ.

Bernd Ruecker dùng hình ảnh "pinball machine" cho hệ thống thuần choreography mà sự kiện nảy qua lại giữa các service tới mức không ai giải thích được chuyện gì vừa xảy ra; anti-pattern này được bàn ở [chương 15](./15-adoption-antipatterns.md).

### 9.2.5 Deadline nghiệp vụ

"Nhà hàng phải xác nhận trong 5 phút, nếu không đơn tự huỷ và hoàn tiền" là một quy tắc về **sự vắng mặt của event**. Trong choreography, participant đang chờ có thể tự giữ timer bền vững và phát event hết hạn (`RestaurantConfirmationTimedOut`) — nhưng khi đó nó đã ôm trạng thái quy trình cho bước ấy, thực chất là một process manager cục bộ. Khi có từ hai deadline trở lên ở các context khác nhau, logic thời gian bị rải ra nhiều nơi, và đó là lúc nên gom về một process manager. Process manager biểu diễn nó trực tiếp: khi vào trạng thái chờ xác nhận, nó lên lịch một deadline; nếu `OrderConfirmedByRestaurant` đến trước, deadline bị huỷ; nếu deadline đến trước, nó phát command huỷ.

Cài deadline cần một lịch hẹn bền vững — bảng `deadlines` có thời điểm hết hạn và một job quét, hoặc tính năng timer của workflow engine. Timer trong bộ nhớ (`ScheduledExecutorService`) mất khi process restart, và đơn sẽ treo mãi.

### 9.2.6 Khi nào dùng workflow engine

Workflow engine như Temporal hoặc Camunda đóng gói phần khó của process manager: lưu trạng thái, timer bền vững, retry, xem lịch sử từng instance. Đổi lại là một hệ thống phải vận hành và một mô hình lập trình riêng — Temporal yêu cầu code workflow phải deterministic để có thể replay [Temporal determinism]. Về license, điều ảnh hưởng tới khuyến nghị: Temporal Server dùng MIT và Java SDK dùng Apache-2.0 [Temporal server; Temporal Java SDK]; từ Camunda 8.6 (10/2024), bản self-managed miễn phí cho dev/test nhưng cần license cho production, có chương trình license miễn phí cho một số đối tượng phi thương mại [Camunda licensing]. So sánh chi tiết các engine nằm ở [phụ lục C](./appendix-c-tooling-landscape.md).

## 9.3 Ví dụ thực tế

Bối cảnh: saga "giao đơn" của *Ăn Liền*. Quy mô khoảng 200 đơn mới/giây giờ cao điểm, mỗi saga sống 20–60 phút. Pivot là lúc nhà hàng xác nhận.

```mermaid
stateDiagram-v2
  [*] --> AuthorizingPayment: OrderPlaced
  AuthorizingPayment --> AwaitingRestaurant: PaymentAuthorized
  AuthorizingPayment --> Cancelled: PaymentDeclined
  AwaitingRestaurant --> Cooking: OrderConfirmedByRestaurant (pivot)
  AwaitingRestaurant --> Compensating: OrderRejectedByRestaurant / deadline 5 phút
  Compensating --> Cancelled: PaymentAuthorizationVoided
  Cooking --> Delivering: CourierAssigned + OrderPickedUp
  Delivering --> CapturingPayment: OrderDelivered
  CapturingPayment --> Completed: PaymentCaptured (retry tới khi thành công)
```

Process manager lưu trạng thái trong database của chính nó, phản ứng với event và phát command qua outbox:

```java
@Entity
@Table(name = "order_fulfillment")
class OrderFulfillment {                                   // một instance cho mỗi đơn
    @Id UUID orderId;
    @Version long version;
    @Enumerated(EnumType.STRING) Step step;
    UUID paymentAuthorizationId;

    List<Command> on(PaymentAuthorized e, Instant now, Deadlines deadlines) {
        if (step != Step.AUTHORIZING_PAYMENT) return List.of();   // trùng hoặc đến muộn: bỏ qua
        step = Step.AWAITING_RESTAURANT;
        paymentAuthorizationId = e.authorizationId();
        deadlines.schedule(orderId, "restaurant-confirmation", now.plus(Duration.ofMinutes(5)));
        return List.of(new RequestRestaurantConfirmation(orderId));
    }

    List<Command> on(OrderConfirmedByRestaurant e, Deadlines deadlines) {
        if (step == Step.COMPENSATING || step == Step.CANCELLED) {
            return List.of(new NotifyRestaurantOrderCancelled(orderId));   // xác nhận đến muộn
        }
        if (step != Step.AWAITING_RESTAURANT) return List.of();             // bản trùng: bỏ qua
        step = Step.COOKING;                                       // đã qua pivot
        deadlines.cancel(orderId, "restaurant-confirmation");
        return List.of(new FindCourier(orderId));
    }

    List<Command> onDeadline(String name) {
        if (!name.equals("restaurant-confirmation") || step != Step.AWAITING_RESTAURANT) {
            return List.of();                                      // deadline đến sau khi đã xác nhận
        }
        step = Step.COMPENSATING;
        return List.of(new VoidPaymentAuthorization(paymentAuthorizationId),
                       new CancelOrder(orderId, CancelReason.RESTAURANT_TIMEOUT));
    }
}
```

Bốn quyết định thiết kế. Thứ nhất, mỗi handler kiểm tra `step` trước khi làm gì: event trùng khi đã qua bước này thì bỏ qua; còn `OrderConfirmedByRestaurant` đến *sau* khi deadline đã kích hoạt bù trừ thì sinh command báo nhà hàng dừng. Kết hợp với pivot được định nghĩa là transaction chấp nhận xác nhận (9.2.2), xác nhận muộn bị từ chối trước khi bếp kịp nấu. Thứ hai, handler *trả về* command chứ không tự gửi; tầng ứng dụng lưu trạng thái và ghi command vào outbox trong cùng transaction ([chương 7](./07-reliable-publishing-outbox.md)), nên trạng thái và command không bao giờ lệch nhau. Thứ ba, deadline được lưu trong database chứ không trong bộ nhớ. Thứ tư, `@Version` đảm bảo khi job deadline và handler xác nhận cùng sửa một instance, một bên nhận xung đột, đọc lại và thấy `step` đã đổi — đây là cơ chế tuần tự hoá race ở 9.6.

Bảng deadline và job quét, dùng `SKIP LOCKED` để nhiều instance quét song song mà không xử lý trùng. Ở 200 đơn/giây, một sự cố phía nhà hàng làm khoảng 200 deadline/giây hết hạn, nên chu kỳ quét, `LIMIT` và số instance phải đủ để theo kịp tốc độ đó:

```sql
CREATE TABLE deadlines (
    process_id uuid        NOT NULL,
    name       varchar(64) NOT NULL,
    due_at     timestamptz NOT NULL,
    PRIMARY KEY (process_id, name)
);
CREATE INDEX deadlines_due ON deadlines (due_at);

-- Job quét mỗi vài giây: lấy batch, rồi xử lý MỖI deadline trong một transaction riêng
-- (onDeadline + lưu trạng thái + ghi outbox); xung đột version thì đưa deadline trở lại bảng.
DELETE FROM deadlines
 WHERE (process_id, name) IN (
       SELECT process_id, name FROM deadlines
        WHERE due_at <= now()
        ORDER BY due_at
        LIMIT 100
        FOR UPDATE SKIP LOCKED)
RETURNING process_id, name;
```

## 9.4 Trade-off & so sánh

Trục đánh đổi: **coupling giữa participant** với **khả năng quan sát và thay đổi luồng** (maintainability, operability), và **chi phí hạ tầng**.

| Cách điều phối | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Choreography | Mỗi participant phản ứng với event của bên khác | 2–3 bước, ít nhánh, không deadline; participant thật sự độc lập | Nhiều bước có bù trừ; deadline; cần trả lời "đơn đang ở đâu"; thay đổi thứ tự bước | Thấp về hạ tầng; cao về debug |
| Process manager tự viết | Bản ghi trạng thái + handler + bảng deadline | Luồng core, team hiểu domain, đã có outbox | Hàng chục loại quy trình khác nhau: lặp lại hạ tầng | Trung bình |
| Workflow engine (Temporal, Camunda) | Engine lưu trạng thái, timer, retry, lịch sử | Nhiều quy trình dài, cần UI theo dõi từng instance, timer phức tạp | Luồng đơn giản; team không đủ lực vận hành thêm một hệ thống; ràng buộc license/mô hình lập trình | Cao |
| 2PC / XA | Coordinator khoá mọi participant | Hầu như không bao giờ trong kiến trúc này | Bên thứ ba; availability; khoá xuyên mạng | Cao |

**Khuyến nghị** (quan điểm): bắt đầu bằng choreography cho luồng 2–3 bước không có deadline; chuyển sang process manager ngay khi luồng có deadline nghiệp vụ hoặc có hơn một bước cần bù trừ. Workflow engine đáng khi bạn có nhiều loại quy trình dài và cần nhìn lịch sử từng instance. Phía ngược lại có lập luận đáng nghe: orchestration tập trung tri thức vào một chỗ và có thể trở thành "god service" biết quá nhiều về mọi context. Cách giảm rủi ro đó là để process manager chỉ biết *trình tự và thời gian*, còn quyết định nghiệp vụ của mỗi bước vẫn nằm trong aggregate của từng context. Điều sẽ làm tôi đổi ý: nếu các bước thuộc về các team không muốn bị điều phối (mỗi team tự quyết khi nào phản ứng), choreography với một read model theo dõi tiến trình có thể là thoả hiệp tốt hơn.

## 9.5 Best practices

- **Xác định pivot trước, rồi sắp bước rủi ro trước pivot và bước chắc chắn sau pivot** → vì mọi bước trước pivot cần bù trừ còn mọi bước sau pivot phải retry tới khi thành công → không áp dụng cho saga không có điểm không quay lại rõ ràng; khi đó mọi bước đều phải có bù trừ.
- **Để domain expert định nghĩa compensating action** → vì bù trừ là thao tác nghiệp vụ có phí và ngoại lệ, không phải undo kỹ thuật → không áp dụng cho bù trừ thuần kỹ thuật mà không ai bên ngoài quan sát được (xoá bản ghi tạm của chính process manager).
- **Lưu deadline bền vững, không dùng timer trong bộ nhớ** → vì restart làm mất timer và quy trình treo vĩnh viễn → không áp dụng nếu dùng workflow engine có timer bền vững.
- **Kiểm tra trạng thái hiện tại ở đầu mỗi handler của process manager** → vì event trùng và event đến muộn là bình thường, và trạng thái là cách duy nhất để phân biệt → không áp dụng khi dùng workflow engine, vì engine tự lưu trạng thái và dedup.
- **Ghi trạng thái process manager và command đi ra trong cùng transaction (outbox)** → vì lệch giữa hai thứ này tạo command ma hoặc quy trình kẹt → không áp dụng khi dùng workflow engine, vì engine đảm bảo điều này.
- **Dùng semantic lock cho dữ liệu đang nằm trong saga dở dang** → vì thiếu isolation cho phép thao tác khác đọc trạng thái trung gian như trạng thái cuối → không áp dụng khi trạng thái trung gian vô hại với mọi bên đọc.

## 9.6 Lỗi thường gặp trong production

**Đơn treo ở "chờ nhà hàng".** Triệu chứng: số đơn ở trạng thái chờ quá 5 phút tăng dần. Nguyên nhân gốc: deadline dùng timer trong bộ nhớ, mất sau deploy; hoặc job quét deadline chết. Phát hiện: metric đếm instance quá hạn ở mỗi bước (tuổi deadline cũ nhất chưa xử lý). Khắc phục: bảng deadline bền vững; alert theo tuổi deadline quá hạn.

**Hoàn tiền cho đơn đã nấu.** Triệu chứng: nhà hàng nấu xong nhưng khách được hoàn tiền. Nguyên nhân gốc: race giữa deadline và xác nhận — xác nhận đến ngay sau khi deadline kích hoạt bù trừ, và Kitchen vẫn xử lý xác nhận. Phát hiện: đối soát đơn `CANCELLED` có phiếu nấu `COOKING`. Khắc phục: process manager là nguồn sự thật về trạng thái quy trình; xác nhận đến muộn dẫn tới command báo nhà hàng dừng, và Kitchen kiểm tra trạng thái đơn trước khi bắt đầu nấu (semantic lock).

**Bù trừ thất bại vĩnh viễn.** Triệu chứng: `VoidPaymentAuthorization` nằm trong DLQ; tiền khách bị giữ. Nguyên nhân gốc: bù trừ không được thiết kế để retry (gọi API không có idempotency key, hoặc authorization đã hết hạn ở phía cổng thanh toán). Phát hiện: DLQ của luồng bù trừ phải có alert riêng, mức ưu tiên cao. Khắc phục: idempotency key; xử lý "đã hết hạn" như thành công; runbook xử lý tay.

**Không ai trả lời được "đơn này đang ở đâu".** Triệu chứng: chăm sóc khách hàng phải hỏi bốn team. Nguyên nhân gốc: choreography dài, trạng thái quy trình chỉ tồn tại ngầm. Phát hiện: thời gian xử lý ticket hỗ trợ. Khắc phục: process manager, hoặc tối thiểu một read model theo dõi tiến trình dựng từ event của mọi context, theo `correlationId` ([chương 14](./14-testing-observability.md)).

## 9.7 Câu hỏi Senior/Architect

1. Vì sao compensating action không phải rollback? Hệ quả cho người thiết kế là gì? — *Ý chính: thay đổi đã lộ ra ngoài; thao tác nghiệp vụ mới; domain expert định nghĩa; có thể thất bại.*
2. Bạn chọn pivot transaction cho luồng đặt món thế nào, và vì sao chỉ authorize chứ không capture tiền trước pivot? — *Ý chính: bước rủi ro trước pivot; chi phí bù trừ; capture sau giao.*
3. Choreography và orchestration khác nhau ở đâu về nơi lưu trạng thái quy trình? — *Ý chính: ngầm vs tường minh; câu hỏi "đơn ở đâu"; deadline.*
4. Làm sao biểu diễn "nếu không có event X trong 5 phút thì..." trong choreography? — *Ý chính: không có event để phản ứng; cần timer bền vững; process manager.*
5. Saga thiếu isolation gây những bất thường nào, và semantic lock xử lý ra sao? — *Ý chính: lost update, dirty read; trạng thái trung gian `PENDING`; bên đọc tôn trọng nó.*
6. Khi nào đáng đưa workflow engine vào? Bạn cân nhắc license thế nào? — *Ý chính: nhiều quy trình, timer phức tạp, cần lịch sử; chi phí vận hành; Camunda 8.6+ cần license production; Temporal MIT/Apache-2.0.*
7. Làm sao tránh process manager trở thành "god service"? — *Ý chính: chỉ biết trình tự và thời gian; quyết định nghiệp vụ ở aggregate của từng context.*

## Nguồn tham khảo

- [Garcia-Molina & Salem 1987] Hector Garcia-Molina, Kenneth Salem, "Sagas", Proc. ACM SIGMOD 1987, tr. 249–259. https://doi.org/10.1145/38713.38742 — truy cập 2026-10-08.
- [Richardson 2018] Chris Richardson, *Microservices Patterns*, Manning, 2018, chương 4; tóm tắt pattern tại https://microservices.io/patterns/data/saga.html — truy cập 2026-10-08.
- [Microsoft Saga] Microsoft Azure Architecture Center, "Saga distributed transactions pattern". https://learn.microsoft.com/en-us/azure/architecture/patterns/saga — truy cập 2026-10-08.
- [Hohpe & Woolf] Gregor Hohpe, Bobby Woolf, *Enterprise Integration Patterns*, 2003, "Process Manager". https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html — truy cập 2026-10-08.
- [Temporal determinism] Temporal Docs, workflow determinism. https://docs.temporal.io/workflow-definition — truy cập 2026-10-09.
- [Temporal server] Temporal (MIT). https://github.com/temporalio/temporal — truy cập 2026-10-08.
- [Temporal Java SDK] Temporal Java SDK (Apache-2.0). https://github.com/temporalio/sdk-java — truy cập 2026-10-08.
- [Camunda licensing] Camunda, "Licensing update for Camunda 8 Self-Managed", 04/2024. https://camunda.com/blog/2024/04/licensing-update-camunda-8-self-managed/ — truy cập 2026-10-08.
- Bernd Ruecker, về "pinball machine architecture" (ghi công Neal Ford và Phil Calcado). https://twitter.com/berndruecker/status/1252225715035975682 — truy cập 2026-10-08.
