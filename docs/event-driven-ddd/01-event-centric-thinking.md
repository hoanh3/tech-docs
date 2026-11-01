---
title: Tư duy hướng sự kiện — event, command và bốn nghĩa của "event-driven"
chapter: 1
status: final
updated: 2026-10-09
---

# 1. Tư duy hướng sự kiện — event, command và bốn nghĩa của "event-driven"

> **Tóm tắt** — "Event-driven" là một trong những từ bị dùng lỏng nhất trong kiến trúc phần mềm: cùng một từ chỉ bốn pattern có hệ quả rất khác nhau. Chương này dựng nền: phân biệt event với command, chỉ ra rằng giá trị của tư duy hướng sự kiện nằm ở việc mô hình hoá *điều đã xảy ra* chứ không ở việc có message broker, và đưa ra tiêu chí để *từ chối* event-driven khi nó không đáng. Sau chương này bạn có thể nhìn một message và nói nó là event hay command trá hình, và biết hệ thống của mình đang cần nghĩa nào của "event-driven".
>
> **Tiền đề** — không có. Giả định đã biết DDD tactical cơ bản và đã dùng một message broker.
>
> **Câu hỏi chương này trả lời**
> - Event khác command ở đâu, và vì sao sự khác biệt đó quyết định coupling?
> - Bốn nghĩa của "event-driven" là gì, và mỗi nghĩa giải bài toán nào?
> - Khi nào *không* nên đi theo event-driven?

## 1.1 Khái niệm & bài toán gốc

Hầu hết hệ thống backend được thiết kế quanh **trạng thái hiện tại**: bảng `orders` có cột `status`, mỗi thao tác là một lệnh `UPDATE` ghi đè giá trị cũ. Mô hình này đơn giản và đúng cho rất nhiều bài toán, nhưng nó vứt bỏ một loại thông tin: *vì sao* trạng thái đổi và *chuyện gì đã xảy ra* trên đường đi. Khi `status` chuyển từ `CONFIRMED` sang `CANCELLED`, bảng không biết khách huỷ hay nhà hàng huỷ, huỷ trước hay sau khi bếp đã nấu — trong khi đó chính là những câu nghiệp vụ hỏi: hoàn tiền bao nhiêu, ai chịu phí, có phạt nhà hàng không. Bạn có thể thêm cột `cancelled_by`, nhưng mỗi câu hỏi nghiệp vụ mới lại đòi một cột mới, và cột chỉ giữ lần thay đổi *cuối cùng*: đơn bị nhà hàng huỷ, khách đặt lại, rồi khách huỷ thì chỉ còn dấu vết của lần huỷ sau. Một chuỗi event giữ được toàn bộ đường đi mà không cần đoán trước câu hỏi.

Tư duy hướng sự kiện đặt câu hỏi ngược lại: thay vì "trạng thái bây giờ là gì", hỏi "điều gì đã xảy ra". Một [domain event](./appendix-a-glossary.md#domain-event) như `OrderCancelledByRestaurant` mang theo ý nghĩa nghiệp vụ mà `status = CANCELLED` không có. Evans đưa Domain Events vào *DDD Reference* (2015) như một thuật ngữ mới so với cuốn sách gốc, và mô tả nó là cách mô hình hoá hoạt động trong domain thành chuỗi sự kiện rời rạc, mỗi sự kiện là một domain object đầy đủ, khác với system event phản ánh hoạt động kỹ thuật của phần mềm [Evans 2015]. Fowler đã viết về "Domain Event" từ 2005 như cách "ghi nhớ" những điều đáng quan tâm ảnh hưởng tới domain [Fowler 2005].

Bài toán gốc mà chương này xử lý, vì vậy, có hai tầng. Tầng mô hình: làm sao để hệ thống ghi lại *ý nghĩa* của thay đổi, không chỉ kết quả. Tầng tích hợp: khi nhiều phần của hệ thống cần phản ứng với cùng một thay đổi, làm sao để bên tạo ra thay đổi không phải biết hết các bên phản ứng. Hai tầng này thường bị trộn lẫn, và sự trộn lẫn đó là gốc của phần lớn thiết kế event-driven tồi.

Case study xuyên suốt bộ tài liệu là *Ăn Liền*, một nền tảng giao đồ ăn hư cấu: khách đặt món, nhà hàng xác nhận và nấu, hệ thống ghép tài xế, tài xế lấy món và giao, thanh toán qua cổng bên thứ ba. Domain này quen thuộc nên bạn có thể dồn sức vào pattern thay vì nghiệp vụ, nhưng nó có đủ tình huống khó: deadline (nhà hàng phải xác nhận trong vài phút), tranh chấp tài nguyên (tài xế), side effect không đảo ngược được (trừ tiền), và luồng dữ liệu khối lượng lớn (GPS).

## 1.2 Cơ chế hoạt động

### 1.2.1 Event và command: hai hướng của thời gian

Một [event](./appendix-a-glossary.md#event) khẳng định một sự thật đã xảy ra; một [command](./appendix-a-glossary.md#command) bày tỏ ý định muốn điều gì đó xảy ra. Greg Young diễn đạt sự khác biệt này trong *CQRS Documents* (2010): command là yêu cầu và có thể bị từ chối, còn event là sự thật về quá khứ [Young 2010]. Từ một khác biệt về thì của động từ, ta suy ra được ba khác biệt kỹ thuật.

Thứ nhất, **hướng phụ thuộc**. Command có địa chỉ nhận cụ thể: bên gửi phải biết ai xử lý `ConfirmOrder`, nên bên gửi phụ thuộc vào bên nhận. Event không có địa chỉ: `OrderPlaced` được phát ra mà không cần biết ai nghe, nên chính bên nghe phụ thuộc vào bên phát. Đảo hướng phụ thuộc này là lý do event giảm coupling — nhưng chỉ khi bên phát *thật sự* không quan tâm ai phản ứng.

Thứ hai, **quyền từ chối**. Bên nhận command có quyền và nghĩa vụ kiểm tra invariant rồi chấp nhận hoặc từ chối. Bên nhận event không thể "từ chối" điều đã xảy ra; nó chỉ có thể chọn phản ứng hoặc bỏ qua. Hệ quả: validation thuộc về nơi xử lý command, không thuộc về consumer của event. Một consumer ném lỗi khi gặp event "không hợp lệ" theo góc nhìn của nó sẽ hoặc chặn partition (nếu retry vô hạn), hoặc lặng lẽ bỏ event sau N lần retry (nếu error handler có giới hạn mà không có DLQ); đằng nào cũng hỏng, vì event không bao giờ trở nên hợp lệ hơn khi retry.

Thứ ba, **tính bất biến**. Vì event mô tả quá khứ, sửa một event đã phát là sửa lịch sử. Muốn "sửa", bạn phát một event mới bù trừ (`PaymentRefunded` thay vì xoá `PaymentCaptured`). Tính chất này là nền của [Event Sourcing](./appendix-a-glossary.md#event-sourcing) và của khả năng audit.

Hai loại message còn lại hay bị nhầm với event. *Query* hỏi trạng thái hiện tại và chờ câu trả lời, nên không nên đi qua event. *Document* chỉ chở dữ liệu mà không khẳng định điều gì đã xảy ra: một "event" chỉ chứa snapshot của entity, không có động từ quá khứ, thực chất là document — và consumer phải tự đoán điều gì đã xảy ra.

### 1.2.2 Temporal decoupling không phải logical decoupling

Đặt một message broker giữa hai service cho bạn **temporal decoupling**: bên phát không cần bên nhận đang chạy. Nó *không* tự động cho bạn **logical decoupling**: nếu `Ordering` phát `OrderPlaced` và mong `Kitchen` phải bắt đầu nấu trong 5 phút, hai context vẫn gắn chặt về logic — chỉ là sự gắn chặt đó giờ vô hình trong code. Fowler gọi trường hợp này là *passive-aggressive command*: bên phát kỳ vọng bên nhận làm một việc cụ thể nhưng gói nó dưới dạng event [Fowler 2017]. Hệ quả quan sát được: khi `Kitchen` không phản ứng, không có lỗi nào ở `Ordering`; đơn hàng chỉ đơn giản là "treo".

Phép thử đơn giản: nếu ngày mai không còn ai nghe event này, bên phát có coi đó là sự cố không? Nếu có, đó là command đội lốt event, và nên được mô hình hoá thành command tường minh hoặc thành một bước trong [process manager](./appendix-a-glossary.md#process-manager) (chương 9).

### 1.2.3 Bốn nghĩa của "event-driven"

Fowler (2017) tách từ "event-driven" thành bốn pattern khác nhau mà người ta hay gộp chung [Fowler 2017]. Bảng dưới đây dùng chúng làm bản đồ cho phần còn lại của bộ tài liệu.

| Pattern | Câu hỏi nó trả lời | Cái giá chính | Chương |
|---|---|---|---|
| [Event Notification](./appendix-a-glossary.md#event-notification) | Làm sao báo cho bên khác "có gì đó thay đổi" mà không gọi trực tiếp? | Luồng nghiệp vụ không còn đọc được từ một chỗ; consumer có thể phải gọi ngược lại | 6 |
| [Event-Carried State Transfer](./appendix-a-glossary.md#event-carried-state-transfer) (ECST) | Làm sao để consumer có dữ liệu cần thiết mà không phụ thuộc runtime vào nguồn? | Dữ liệu nhân bản, eventual consistency, schema thành hợp đồng | 6 |
| Event Sourcing | Làm sao giữ toàn bộ lịch sử thay đổi làm nguồn sự thật? | Versioning event, xoá dữ liệu cá nhân, trạng thái hiện tại phải được tính lại bằng cách áp lần lượt mọi event | 10 |
| [CQRS](./appendix-a-glossary.md#cqrs) | Làm sao tối ưu riêng cho ghi và cho đọc? | Hai model phải đồng bộ; read model trễ so với ghi | 11 |

Bốn pattern này độc lập với nhau. Bạn có thể dùng Event Notification mà không có Event Sourcing; có thể làm CQRS không có event nào qua broker. Câu hỏi thiết kế đúng không phải "có làm event-driven không" mà "cần pattern nào, cho context nào".

## 1.3 Ví dụ thực tế

Xét luồng huỷ đơn ở *Ăn Liền*. Phiên bản state-centric thường trông như sau: service huỷ đơn cập nhật trạng thái rồi gọi lần lượt các service liên quan.

```java
// Phiên bản state-centric: Ordering biết và gọi mọi bên liên quan.
@Transactional
public void cancel(OrderId id, CancelReason reason) {
    Order order = orders.findById(id).orElseThrow();
    order.setStatus(OrderStatus.CANCELLED);          // mất thông tin "ai huỷ, vì sao"
    paymentClient.refund(order.paymentId());         // gọi đồng bộ, Payment phải đang chạy
    kitchenClient.stopCooking(order.id());           // thêm bên mới = sửa code ở đây
    notificationClient.notifyCustomer(order.customerId(), "Đơn đã huỷ");
}
```

(Tham số `reason` bị bỏ qua — đó chính là vấn đề.) Ba vấn đề lộ ra khi hệ thống lớn lên. `Ordering` phải biết mọi bên quan tâm tới việc huỷ, nên mỗi tính năng mới (chương trình loyalty, báo cáo gian lận) đều sửa đúng method này. Lời gọi đồng bộ khiến việc huỷ đơn thất bại khi `Notification` chậm, dù khách không quan tâm thông báo bằng việc đơn đã huỷ. Và `status = CANCELLED` không phân biệt khách huỷ với nhà hàng huỷ, nên `Payment` không biết có phải hoàn phí giao hàng không.

Phiên bản event-centric tách hai việc: aggregate ghi nhận *điều đã xảy ra* với đầy đủ ý nghĩa, còn các bên phản ứng tự đăng ký.

```java
// Phiên bản event-centric: aggregate ghi nhận sự thật, không biết ai nghe.
public sealed interface OrderEvent permits OrderCancelledByCustomer, OrderCancelledByRestaurant {}

public record OrderCancelledByCustomer(OrderId orderId, Instant occurredAt,
                                       boolean kitchenStarted) implements OrderEvent {}

public record OrderCancelledByRestaurant(OrderId orderId, Instant occurredAt,
                                         RestaurantCancelReason reason) implements OrderEvent {}

public class Order {
    public OrderEvent cancelByCustomer(Clock clock) {
        if (status == OrderStatus.DELIVERED) {
            throw new OrderAlreadyDelivered(id);      // command có thể bị từ chối
        }
        status = OrderStatus.CANCELLED;
        return new OrderCancelledByCustomer(id, clock.instant(), kitchenStarted);
    }
}
```

Điểm thiết kế đáng chú ý không nằm ở cú pháp mà ở chỗ: việc *từ chối* (đơn đã giao thì không huỷ được) xảy ra ở command, trước khi event tồn tại. Event chỉ được tạo ra khi quyết định đã xong, nên consumer không bao giờ phải tự hỏi "event này có hợp lệ không". `Payment` đọc `kitchenStarted` để quyết định mức hoàn tiền mà không phải gọi ngược lại `Ordering`.

Có một phiên bản thứ ba hay gặp, nằm giữa hai phiên bản trên: `Ordering` phát `OrderStatusChanged(orderId, CANCELLED)` qua Kafka. Lời gọi đồng bộ biến mất, nhưng `Payment` vẫn không biết ai huỷ nên vẫn phải gọi `GET /orders/{id}` — coupling runtime quay lại, cộng thêm broker, retry và eventual consistency. Đó là chi phí của event-driven mà không có giá trị của nó, và là lý do luận điểm của chương đặt giá trị ở ngữ nghĩa của event chứ không ở broker. Cách event được phát an toàn ra ngoài transaction là chủ đề của [chương 5](./05-domain-event-design.md) và [chương 7](./07-reliable-publishing-outbox.md).

## 1.4 Trade-off & so sánh

Bảng sau so sánh ba cách tổ chức tương tác giữa các phần của hệ thống. Trục bị đánh đổi chính là **khả năng đọc hiểu luồng** (maintainability) với **khả năng mở rộng độc lập** (scalability của tổ chức và của hệ thống).

| Cách tiếp cận | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Gọi đồng bộ (REST/gRPC) | Bên gọi chờ kết quả | Cần câu trả lời ngay để tiếp tục (kiểm tra tồn kho trước khi nhận đơn); ít bên tham gia | Chuỗi gọi dài: availability của chuỗi bằng tích availability từng bên nên giảm theo số bên; một bên chậm kéo cả chuỗi chậm | Thấp: không cần broker |
| Command bất đồng bộ qua broker | Gửi yêu cầu tới một bên xác định, không chờ | Việc nặng hoặc chậm, bên gửi chấp nhận kết quả về sau | Bên gửi vẫn phải biết bên nhận; dễ thành RPC chậm hơn | Trung bình: broker, retry, dead letter queue (DLQ) |
| Event (pub/sub) | Phát sự thật, bên quan tâm tự đăng ký | Nhiều bên phản ứng độc lập; bên phát không cần biết kết quả | Luồng nghiệp vụ dài và có thứ tự bắt buộc: logic phân tán, khó trả lời "đơn đang ở đâu" | Cao: broker, schema, idempotency, observability |

**Khuyến nghị**: mặc định dùng lời gọi trực tiếp (method call trong process, hoặc REST/gRPC nếu context đã tách service) cho truy vấn cần trả lời ngay; dùng event cho thông báo "điều đã xảy ra" vượt ranh giới context khi có nhiều bên phản ứng độc lập; dùng command bất đồng bộ khi bạn biết chính xác ai phải làm việc. Điều sẽ làm tôi đổi ý: nếu team tách nhau về mặt tổ chức đến mức không thể phối hợp release, event trở thành lựa chọn mặc định ngay cả khi chỉ có một consumer, vì nó giảm phối hợp về *thời điểm release* — dù hợp đồng schema vẫn phải được quản lý (chương 13).

### 1.4.1 Khi nào KHÔNG nên đi event-driven

Event-driven có chi phí cố định cao: broker, schema, [idempotent consumer](./appendix-a-glossary.md#idempotent-consumer), tracing bất đồng bộ, và quan trọng nhất là [eventual consistency](./appendix-a-glossary.md#eventual-consistency) mà người dùng nhìn thấy. Chi phí đó chỉ đáng khi lợi ích lớn hơn. Bốn tín hiệu cho thấy nó *không* đáng:

| Tín hiệu | Vì sao event-driven thua |
|---|---|
| Ứng dụng CRUD, một team, một database | Không có coupling giữa team để giảm; mọi lợi ích decoupling đều là lý thuyết, còn chi phí vận hành là thật |
| Mọi thao tác cần kết quả nhất quán ngay cho người dùng | Eventual consistency buộc bạn thiết kế UX cho trạng thái "đang xử lý" ở khắp nơi (xem [chương 11](./11-cqrs-read-models.md)) |
| Domain chưa được hiểu rõ | Event là hợp đồng khó thay đổi (chương 13); đóng băng một mô hình sai thành schema công khai đắt hơn sửa một bảng |
| Team chưa có năng lực vận hành async (tracing, DLQ, replay) | Lỗi trong hệ async thường im lặng; không quan sát được thì không sửa được (chương 14) |

Đây là quan điểm của tôi, không phải đồng thuận ngành: phần lớn hệ thống vừa và nhỏ nên bắt đầu với domain event *in-process* trong một [modular monolith](./appendix-a-glossary.md#modular-monolith) và chỉ đưa broker vào khi ranh giới context đã ổn định. Lộ trình này được bàn kỹ ở [chương 15](./15-adoption-antipatterns.md).

## 1.5 Best practices

- **Đặt tên event theo điều đã xảy ra trong ngôn ngữ nghiệp vụ** → vì tên là thứ đầu tiên mọi consumer dùng để quyết định có xử lý event hay không, và một tên mang ý định (`OrderCancelledByRestaurant`) cho phép consumer quyết định mà không cần gọi ngược lại → không áp dụng cho event kỹ thuật thuần (heartbeat, metric), nơi không có ngôn ngữ nghiệp vụ.
- **Đặt validation ở nơi xử lý command, không ở consumer của event** → vì event là sự thật đã xảy ra, consumer từ chối nó chỉ làm message kẹt mà không thay đổi được quá khứ → ngoại lệ: consumer *nên* kiểm tra tính toàn vẹn kỹ thuật (schema, chữ ký) để phát hiện lỗi producer, nhưng xử lý bằng cách cách ly chứ không retry.
- **Áp phép thử "nếu không ai nghe thì có sao không"** cho mọi event mới → vì câu trả lời "có" cho thấy đây là command trá hình, sẽ tạo coupling vô hình → không áp dụng cho event bắt buộc có consumer vì lý do pháp lý (audit log), nơi đã có hợp đồng rõ ràng ngoài code.
- **Chọn nghĩa "event-driven" theo từng context, không cho cả hệ thống** → vì bốn pattern có chi phí khác nhau, và một context chỉ cần lưu lịch sử để audit có thể cần ES mà không cần ECST → không áp dụng khi hai context dùng chung một luồng dữ liệu bắt buộc (ví dụ cùng một event store), vì chọn khác nhau buộc bạn duy trì hai cơ chế cho cùng dữ liệu.

## 1.6 Lỗi thường gặp trong production

**Đơn hàng "treo" không có lỗi nào.** Triệu chứng: đơn ở trạng thái `PLACED` hàng giờ, log không có exception. Nguyên nhân gốc: luồng phụ thuộc vào một consumer phản ứng với event (passive-aggressive event), và consumer đó chết, bị rebalance liên tục, hoặc bỏ qua event vì version schema lạ. Phát hiện: metric nghiệp vụ "số đơn ở trạng thái X quá N phút" và consumer lag theo group (chương 14). Khắc phục: biến kỳ vọng thành tường minh — deadline trong process manager (chương 9) — thay vì chỉ thêm alert.

**Consumer từ chối event và kẹt vĩnh viễn.** Triệu chứng: một partition không tiến, lag tăng tuyến tính, log lặp lại cùng exception validation. Nguyên nhân gốc: consumer coi event như command và ném lỗi khi dữ liệu "không hợp lệ" theo góc nhìn của nó. Phát hiện: lag của một partition tăng trong khi các partition khác bình thường; cùng offset xuất hiện lặp lại trong log. Khắc phục: xử lý event không phù hợp bằng cách ghi nhận và bỏ qua hoặc chuyển [dead letter queue](./appendix-a-glossary.md#dead-letter-queue) (chương 8), và sửa lỗi ở producer.

**Thay đổi ở một service làm vỡ ba service khác dù "đã decoupled".** Triệu chứng: đổi nghĩa một field trong event, release xong thì báo cáo doanh thu sai. Nguyên nhân gốc: event là hợp đồng công khai nhưng được đối xử như chi tiết nội bộ. Phát hiện: contract test (chương 14) và schema registry với compatibility check (chương 13). Khắc phục: tách domain event nội bộ khỏi integration event công khai (chương 6).

## 1.7 Câu hỏi Senior/Architect

1. Một team đề xuất thay mọi lời gọi REST giữa các service bằng event "để giảm coupling". Bạn đánh giá thế nào? — *Ý chính: temporal vs logical decoupling; truy vấn cần trả lời ngay không thể thành event; nguy cơ passive-aggressive event; chi phí vận hành.*
2. Làm sao phân biệt một message là event hay command khi tên của nó đã ở thì quá khứ? — *Ý chính: phép thử "không ai nghe thì có sao"; bên phát có kỳ vọng hành động cụ thể không; ai sở hữu quyết định.*
3. Vì sao consumer không nên validate event theo nghiệp vụ của mình rồi từ chối? — *Ý chính: event là sự thật; retry không làm event hợp lệ hơn; validation thuộc command handler; xử lý bằng bỏ qua có ghi nhận hoặc cách ly.*
4. Event Sourcing và event-driven architecture có cần đi cùng nhau không? Cho ví dụ dùng cái này không cần cái kia. — *Ý chính: bốn nghĩa độc lập; ES là persistence, EDA là tích hợp; ES trong một context không phát gì ra ngoài; EDA với state-based storage + outbox.*
5. Khi nào bạn khuyên một startup *không* dùng event-driven? — *Ý chính: domain chưa ổn định, một team, CRUD; chi phí cố định; bắt đầu với in-process event.*
6. `status = CANCELLED` và `OrderCancelledByRestaurant` khác nhau về thông tin như thế nào, và hệ quả đối với các consumer là gì? — *Ý chính: ý định nghiệp vụ; consumer quyết định mà không gọi ngược; giảm coupling runtime.*

## Nguồn tham khảo

- [Evans 2015] Eric Evans, *Domain-Driven Design Reference: Definitions and Pattern Summaries*, Domain Language, 2015 (CC BY 4.0). https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf — truy cập 2026-10-08.
- [Fowler 2005] Martin Fowler, "Domain Event", 2005. https://martinfowler.com/eaaDev/DomainEvent.html — truy cập 2026-10-08.
- [Fowler 2017] Martin Fowler, "What do you mean by 'Event-Driven'?", 07/02/2017. https://martinfowler.com/articles/201701-event-driven.html — truy cập 2026-10-08.
- [Young 2010] Greg Young, *CQRS Documents*, 11/2010. https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf — truy cập 2026-10-08.
