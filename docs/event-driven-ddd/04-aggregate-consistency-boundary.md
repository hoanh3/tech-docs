---
title: Aggregate và ranh giới nhất quán
chapter: 4
status: final
updated: 2026-10-09
---

# 4. Aggregate và ranh giới nhất quán

> **Tóm tắt** — Aggregate là quyết định quan trọng nhất trong một bounded context, vì nó đồng thời là đơn vị transaction, đơn vị concurrency và nguồn phát domain event. Vẽ aggregate quá to thì hệ thống nghẽn vì xung đột ghi; vẽ quá nhỏ mà không có cơ chế phối hợp thì invariant bị vi phạm. Chương này cho bạn cách tách invariant thật — thứ phải đúng tức thì — khỏi policy chịu được eventual consistency, và cách xử lý hai trường hợp khó: hot aggregate và set validation. Luận điểm: nhiều "quy tắc" mà team tưởng là invariant thực ra là policy, nếu hỏi domain expert về độ trễ chấp nhận được — và chính những quy tắc bị nhầm đó là thứ làm aggregate phình to.
>
> **Tiền đề** — [Chương 2](./02-bounded-context-and-events.md), [Chương 3](./03-eventstorming-discovery.md)
>
> **Câu hỏi chương này trả lời**
> - Quy tắc nào bắt buộc nằm trong một transaction, quy tắc nào được phép trễ?
> - Vì sao aggregate nhỏ, và nhỏ đến mức nào?
> - Làm sao đảm bảo tính duy nhất (voucher dùng một lần) khi không có aggregate nào bao được cả tập?

## 4.1 Khái niệm & bài toán gốc

Mọi hệ thống có dữ liệu dùng chung đều đối mặt với ghi đồng thời. Hai yêu cầu cùng đọc trạng thái, cùng quyết định dựa trên trạng thái đó, cùng ghi — và một trong hai quyết định dựa trên dữ liệu đã cũ. Cách phòng thủ hiển nhiên là gom mọi thứ liên quan vào một transaction lớn có lock. Cách đó đúng nhưng không mở rộng được: transaction càng bao nhiều dữ liệu, càng nhiều yêu cầu phải xếp hàng chờ nhau.

[Aggregate](./appendix-a-glossary.md#aggregate) là câu trả lời của DDD cho câu hỏi "khoá cái gì, khoá bao nhiêu". Nó là cụm đối tượng được coi như một đơn vị nhất quán: mọi thay đổi đi qua aggregate root, mọi [invariant](./appendix-a-glossary.md#invariant) bên trong được kiểm tra và commit trong một transaction. Vernon định nghĩa invariant là quy tắc nghiệp vụ phải luôn nhất quán, và phân biệt nhất quán transactional (tức thì, atomic) với eventual consistency [Vernon 2011a]. Ranh giới aggregate vì thế chính là [consistency boundary](./appendix-a-glossary.md#consistency-boundary): bên trong nhất quán tức thì, bên ngoài nhất quán sau.

Pat Helland đi tới cùng kết luận từ phía hệ phân tán: trong hệ thống cần mở rộng gần như vô hạn, đơn vị atomicity phải là một "entity" có định danh duy nhất, nằm gọn trên một máy tại mỗi thời điểm, và transaction không bao giờ vượt qua entity; phối hợp giữa các entity diễn ra qua message [Helland 2016]. Aggregate trong DDD và entity của Helland là cùng một ý tưởng nhìn từ hai phía — mô hình và hạ tầng.

Bài toán gốc của chương, vì vậy: vẽ ranh giới aggregate sao cho mọi invariant thật nằm trong một aggregate, còn mọi thứ khác được phối hợp bằng [domain event](./appendix-a-glossary.md#domain-event) với độ trễ mà nghiệp vụ chấp nhận được.

## 4.2 Cơ chế hoạt động

### 4.2.1 Bốn quy tắc của Vernon

Trong loạt bài *Effective Aggregate Design* (2011), Vernon nêu bốn quy tắc [Vernon 2011a; Vernon 2011b]:

1. **Model True Invariants In Consistency Boundaries** — chỉ gom vào một aggregate những gì cần cho invariant thật.
2. **Design Small Aggregates** — aggregate lớn tải nhiều dữ liệu, tăng xung đột và giảm khả năng mở rộng.
3. **Reference Other Aggregates By Identity** — giữ id thay vì tham chiếu object, để không có đường tắt sửa aggregate khác trong cùng transaction.
4. **Use Eventual Consistency Outside the Boundary** — thay đổi ở aggregate khác diễn ra trong transaction riêng, thường được kích hoạt bởi domain event.

Mỗi quy tắc có lý do cơ học. Quy tắc 2 và 4 xuất phát từ concurrency: hai yêu cầu chạm cùng một aggregate instance sẽ xung đột, nên aggregate càng lớn thì xác suất hai yêu cầu không liên quan về nghiệp vụ vẫn xung đột càng cao. Quy tắc 3 xuất phát từ ranh giới transaction: nếu `Order` giữ tham chiếu object tới `Restaurant`, code trong `Order` có thể vô tình sửa `Restaurant`, và ORM sẽ lặng lẽ commit cả hai.

### 4.2.2 Invariant hay policy — câu hỏi về độ trễ

"Business rule" là từ chung; invariant và policy là hai cách cài đặt nó, phân biệt bằng độ trễ chấp nhận được. Cách thực dụng nhất để phân loại một quy tắc là hỏi domain expert: **"nếu quy tắc này bị vi phạm trong N giây rồi được sửa, chuyện gì xảy ra?"** Nếu câu trả lời là "không sao" hoặc "có thể bù trừ", đó là policy và có thể nằm ngoài aggregate. Nếu câu trả lời là "mất tiền không lấy lại được" hoặc "vi phạm pháp lý", đó là invariant.

Áp vào *Ăn Liền*:

| Quy tắc | Vi phạm tạm thời thì sao | Phân loại | Hệ quả thiết kế |
|---|---|---|---|
| Tổng tiền đơn = tổng giá món − giảm giá | Khách thấy và trả sai số tiền | Invariant | Trong aggregate `Order` |
| Không thêm món sau khi bếp đã xác nhận | Bếp nấu thiếu món, khiếu nại | Invariant, nhưng của hai aggregate | `Order` chỉ cho sửa ở trạng thái DRAFT; sau `OrderPlaced`, mọi thay đổi là command mới tới `KitchenTicket`, và `KitchenTicket` từ chối nếu đã xác nhận |
| Nhà hàng không nhận quá 30 đơn đang nấu | Bếp quá tải vài phút, chậm hơn | Policy (có ngưỡng mềm) | Kiểm tra trên read model (bản dữ liệu tổng hợp cho truy vấn, có thể trễ — chương 11), chấp nhận vượt nhẹ |
| Giá món phải khớp menu hiện tại | Khách trả theo giá cũ vài giây sau khi nhà hàng đổi giá | Policy | Snapshot giá lúc đặt vào `Order`; menu đổi sau không ảnh hưởng đơn đã tạo |
| Tài xế phải trong bán kính 3 km khi được gán | Gán tài xế ở 3,2 km, đến chậm hơn vài phút | Policy | Kiểm tra trên vị trí gần đúng; không khoá vị trí tài xế |
| Voucher chỉ dùng một lần | Một voucher bị dùng hai lần, mất vài chục nghìn | Tuỳ giá trị voucher | Xem 4.2.4 |
| Tài xế chỉ nhận một đơn tại một thời điểm | Hai đơn gán cùng tài xế, một đơn trễ | Invariant của `Courier` | Trong aggregate `Courier`, không phải `Order` |

Ba dòng policy trong bảng là ví dụ cho luận điểm; dòng ngưỡng 30 đơn là điển hình nhất. Nhìn qua, "không quá 30 đơn" giống invariant, và cách cài ngây thơ là đưa mọi đơn của nhà hàng vào một aggregate `Restaurant` để đếm — tạo ra một aggregate khổng lồ mà mọi đơn đặt đều phải khoá. Hỏi chủ nhà hàng thì hoá ra ngưỡng 30 là ước lượng, vượt lên 32 trong vài giây không gây hại. Quy tắc đó là policy kiểm tra trên dữ liệu gần đúng, và aggregate giữ nhỏ.

### 4.2.3 Optimistic concurrency và hot aggregate

Aggregate nhỏ thường dùng [optimistic concurrency](./appendix-a-glossary.md#optimistic-concurrency): mỗi aggregate có cột `version`; khi ghi, câu `UPDATE ... WHERE id = ? AND version = ?` chỉ thành công nếu không ai ghi chen vào. Cơ chế này rẻ khi xung đột hiếm, vì không giữ lock trong lúc xử lý; nó đắt khi xung đột thường xuyên, vì mỗi lần thua phải đọc lại và chạy lại toàn bộ logic.

[Hot aggregate](./appendix-a-glossary.md#hot-aggregate) là instance nhận ghi đồng thời cao — ví dụ `KitchenTicketQueue` của một nhà hàng nổi tiếng giờ cao điểm. Ví dụ: nếu bạn mô hình hàng đợi bếp của một nhà hàng thành một aggregate `KitchenTicketQueue`, mọi đơn của nhà hàng đó tranh cùng một version. Ba cách xử lý, theo thứ tự ưu tiên: (1) xem lại ranh giới — thường hot aggregate là dấu hiệu aggregate đang bao một policy chứ không phải invariant; (2) tách theo thời gian hoặc theo phần, ví dụ mỗi đơn một `KitchenTicket` thay vì một hàng đợi chung; (3) tuần tự hoá có chủ đích, đưa mọi command cho instance đó qua một partition hoặc một actor (một tiến trình xử lý tuần tự duy nhất cho instance đó) để không còn xung đột mà chỉ còn xếp hàng.

### 4.2.4 Set validation

Tính duy nhất trên một tập ("voucher `TET2027` chỉ dùng một lần", "email đăng ký không trùng") không thuộc về aggregate nào, vì aggregate chỉ thấy chính nó. Có bốn cách, khác nhau ở chỗ đặt consistency boundary:

1. **Unique constraint trong database**, cùng transaction với aggregate. Rẻ và đúng tuyệt đối, nhưng chỉ khi dữ liệu nằm cùng một database và bạn chấp nhận rằng ràng buộc nằm ngoài model.
2. **Aggregate cho chính giá trị cần duy nhất**: mỗi mã voucher là một aggregate `VoucherRedemption` có id = mã voucher. Việc dùng voucher thành command lên aggregate đó, và optimistic concurrency làm phần còn lại.
3. **[Reservation pattern](./appendix-a-glossary.md#reservation-pattern)**: ghi một bản giữ chỗ có thời hạn cho giá trị trước khi thực hiện thao tác chính, rồi xác nhận hoặc để hết hạn. Đây là kỹ thuật phổ biến trong cộng đồng event sourcing (AxonIQ và Oskar Dudycz mô tả nó), không phải một pattern có nguồn chính thống [AxonIQ 2020; Dudycz, Uniqueness].
4. **Chấp nhận vi phạm rồi bù trừ**: cho phép dùng, phát hiện trùng bất đồng bộ, rồi phát compensating action (thao tác nghiệp vụ ngược để vô hiệu hoá bước đã commit — chương 9). Hợp khi giá trị thấp và trùng hiếm.

Cách thứ năm, sửa tận gốc ý tưởng "một aggregate một stream", là [Dynamic Consistency Boundary](./appendix-a-glossary.md#dynamic-consistency-boundary) — consistency boundary được xác định theo từng quyết định bằng query trên event. Nó chỉ có nghĩa khi dùng Event Sourcing nên được trình bày ở [chương 10](./10-event-sourcing.md).

### 4.2.5 Khi nào được phá quy tắc

Vernon dành hẳn một phần cho lý do phá quy tắc "một transaction một aggregate", và nêu bốn lý do: tiện lợi cho UI (tạo nhiều thứ cùng lúc), thiếu cơ chế kỹ thuật (không có messaging để làm eventual consistency), transaction toàn cục bị bắt buộc, và hiệu năng truy vấn [Vernon 2011b]. Điều đáng chú ý là cả bốn đều là ràng buộc *bên ngoài* mô hình. Không có lý do nào kiểu "vì nghiệp vụ cần" — nếu nghiệp vụ thật sự cần nhất quán tức thì giữa hai aggregate, đó là dấu hiệu ranh giới đã vẽ sai.

## 4.3 Ví dụ thực tế

Bối cảnh: *Ăn Liền* giờ cao điểm khoảng 200 đơn/giây toàn hệ thống; một nhà hàng lớn có thể nhận vài đơn mỗi giây. Ngân sách p99 cho thao tác đặt đơn là 300 ms. Aggregate `Order` giữ invariant về tổng tiền và trạng thái, tham chiếu nhà hàng và voucher bằng id.

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id private UUID id;
    @Version private long version;                 // optimistic concurrency
    private UUID restaurantId;                      // tham chiếu bằng id, không phải object
    private String voucherCode;                     // chỉ ghi lại mã; tính duy nhất không kiểm tra ở đây
    @Enumerated(EnumType.STRING) private OrderStatus status;
    @ElementCollection private List<OrderLine> lines = new ArrayList<>();
    private long discountVnd;

    @Transient private final List<OrderEvent> pendingEvents = new ArrayList<>();

    public void addLine(MenuItemSnapshot item, int qty) {
        if (status != OrderStatus.DRAFT) {
            throw new OrderNotEditable(id, status);   // invariant: chỉ sửa khi còn nháp
        }
        lines.add(new OrderLine(item.id(), item.priceVnd(), qty));   // snapshot giá lúc đặt
    }

    public void applyDiscount(String code, long amountVnd) {
        if (status != OrderStatus.DRAFT) throw new OrderNotEditable(id, status);
        voucherCode = code;
        discountVnd = amountVnd;
        assertTotalNonNegative();                     // invariant: tổng >= 0 sau giảm giá
    }

    public void place(Clock clock) {
        if (status != OrderStatus.DRAFT) throw new OrderNotEditable(id, status);  // không đặt hai lần
        if (lines.isEmpty()) throw new EmptyOrder(id);
        status = OrderStatus.PLACED;
        pendingEvents.add(new OrderPlaced(id, restaurantId, totalVnd(), voucherCode, clock.instant()));
    }

    long totalVnd() {
        return lines.stream().mapToLong(OrderLine::subtotalVnd).sum() - discountVnd;
    }

    private void assertTotalNonNegative() {
        if (totalVnd() < 0) throw new NegativeTotal(id);
    }
}
```

Tính duy nhất của voucher dùng cách 2: một aggregate riêng có id là mã voucher, nằm trong Promotion context.

```java
@Entity
@Table(name = "voucher_redemptions")
public class VoucherRedemption {
    @Id private String code;                        // id = giá trị cần duy nhất
    @Version private long version;
    private int maxUses;
    private int used;
    @ElementCollection private Set<UUID> redeemedBy = new HashSet<>();

    public Optional<VoucherRedeemed> redeem(UUID orderId, Clock clock) {
        if (redeemedBy.contains(orderId)) return Optional.empty();  // OrderPlaced giao lại: idempotent (chương 8)
        if (used >= maxUses) throw new VoucherExhausted(code);
        used++;
        redeemedBy.add(orderId);
        return Optional.of(new VoucherRedeemed(code, orderId, clock.instant()));
    }
}
```

Lý do thiết kế: `Order` và `VoucherRedemption` không cùng transaction, và không dùng unique constraint vì Promotion có database riêng, tách khỏi Ordering. Luồng là: đặt đơn phát `OrderPlaced`; Promotion nghe, gọi `redeem`; nếu voucher đã hết, Promotion phát `VoucherRedemptionRejected` và Ordering bù trừ bằng cách tính lại giá hoặc huỷ đơn. Đây là eventual consistency có hạn mức: domain expert đồng ý rằng trong khoảng trễ của luồng event (bình thường dưới một giây, nhưng có thể vài phút khi consumer lag — cần cảnh báo cho lag của consumer Promotion, [chương 8](./08-consumer-idempotency-ordering.md)) một đơn có thể được hiển thị giá giảm rồi bị điều chỉnh, vì voucher thông thường giá trị thấp và hiếm khi bị nhiều người tranh cùng lúc. Với voucher giá trị lớn (flash sale), quyết định đảo ngược: kiểm tra `redeem` *trước* khi đặt đơn, chấp nhận thêm một round-trip. Cách phối hợp nhiều bước này là chủ đề của [chương 9](./09-saga-process-manager.md).

Ví dụ voucher vượt ranh giới context. Cùng cơ chế áp dụng *bên trong* một context: ở Dispatch, `DeliveryJob` phát `CourierAssigned`; một handler trong cùng context gọi `Courier.accept(jobId)` trong transaction riêng. Nếu tài xế vừa nhận đơn khác, invariant "một đơn tại một thời điểm" của `Courier` từ chối, handler phát `CourierDeclined`, và `DeliveryJob` tìm tài xế khác. Hai aggregate, hai transaction, nhưng không cần broker — event in-process là đủ ([chương 5](./05-domain-event-design.md)).

## 4.4 Trade-off & so sánh

Trục đánh đổi: **tính nhất quán tức thì** (consistency) với **khả năng ghi đồng thời** (scalability) và **độ phức tạp phối hợp** (maintainability).

| Phương án ranh giới | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Aggregate lớn (gom nhiều thứ liên quan) | Một transaction, một version | Ít ghi đồng thời; invariant thật sự bao trùm nhiều phần | Nhiều người ghi cùng instance: xung đột, retry, tải dữ liệu thừa | Thấp về code, cao khi tải lên |
| Aggregate nhỏ + domain event | Mỗi aggregate một transaction, phối hợp eventual | Ghi đồng thời cao; nghiệp vụ chấp nhận độ trễ | Invariant thật bị cắt đôi: vi phạm không bù trừ được | Trung bình: event, handler, bù trừ |
| Unique constraint DB | Ràng buộc trong DB, cùng transaction | Một database, giá trị duy nhất tuyệt đối | Dữ liệu phân tán nhiều DB; ràng buộc ẩn khỏi model | Thấp |
| Aggregate cho giá trị duy nhất | Id aggregate = giá trị | Tập lớn, mỗi giá trị độc lập | Ràng buộc liên quan nhiều giá trị cùng lúc; một mã dùng chung bị tranh đồng thời (flash sale) thành hot aggregate — chia quota thành N bucket hoặc dùng reservation | Thấp–trung bình |
| Reservation | Giữ chỗ có hạn, xác nhận sau | Quy trình nhiều bước, giá trị khan hiếm (vé, tồn kho) | Giữ chỗ hết hạn sai thời điểm; cần dọn dẹp | Trung bình: TTL, job dọn |
| Chấp nhận rồi bù trừ | Phát hiện trùng bất đồng bộ | Giá trị thấp, trùng hiếm | Tác động không đảo ngược được | Thấp về runtime, cần quy trình nghiệp vụ |

**Khuyến nghị**: mặc định aggregate nhỏ, mỗi command chạm một aggregate. Với set validation, ưu tiên unique constraint nếu dữ liệu cùng database; nếu không, dùng aggregate cho giá trị duy nhất. Chỉ dùng reservation khi giá trị khan hiếm và quy trình có nhiều bước. Điều sẽ làm tôi đổi ý: khi tỉ lệ xung đột version đo được thấp — tức số retry không làm p99 vượt ngân sách 300 ms ở 4.3 — và team gặp khó với eventual consistency ở UI, gộp hai aggregate thường rẻ hơn dựng cơ chế bù trừ.

## 4.5 Best practices

- **Hỏi độ trễ chấp nhận được cho từng quy tắc trước khi vẽ aggregate** → vì câu trả lời phân loại quy tắc thành invariant hay policy, và chỉ invariant mới cần nằm trong transaction → không áp dụng cho quy tắc pháp lý hoặc tài chính đã có quy định rõ, nơi không có chỗ đàm phán.
- **Tham chiếu aggregate khác bằng id** → vì tham chiếu object mở đường cho việc sửa nhiều aggregate trong một transaction mà không ai nhận ra → không áp dụng cho entity *bên trong* cùng aggregate.
- **Đo tỉ lệ xung đột optimistic lock theo loại aggregate** → vì đó là tín hiệu định lượng trực tiếp nhất cho biết aggregate quá to hay có hot instance → không áp dụng khi lưu lượng quá thấp để có số liệu có nghĩa.
- **Mô hình hoá giá trị cần duy nhất thành aggregate riêng thay vì "check rồi insert"** → vì check-rồi-insert có race giữa hai bước, còn aggregate biến tính duy nhất thành xung đột version → không áp dụng khi unique constraint của DB làm được việc đó trong cùng transaction.

## 4.6 Lỗi thường gặp trong production

**Retry storm do optimistic lock.** Triệu chứng: p99 tăng vọt giờ cao điểm, log đầy `OptimisticLockException`, CPU DB cao dù lưu lượng không tăng tương ứng. Nguyên nhân gốc: hot aggregate hoặc aggregate bao một policy (ví dụ đếm đơn của nhà hàng). Phát hiện: metric số lần retry trên mỗi command theo loại aggregate; phân bố xung đột theo aggregate id (vài id chiếm phần lớn là hot instance). Khắc phục: tách ranh giới; nếu không tách được, tuần tự hoá command cho instance nóng qua một partition.

**Invariant bị cắt đôi.** Triệu chứng: dữ liệu vi phạm quy tắc "không bao giờ được xảy ra" — tài xế có hai đơn đang giao. Nguyên nhân gốc: invariant thuộc `Courier` nhưng được kiểm tra trong `Order`, hai đơn kiểm tra song song đều thấy tài xế rảnh. Phát hiện: query định kỳ tìm vi phạm (reconciliation job) và đếm. Khắc phục: chuyển invariant về đúng aggregate sở hữu dữ liệu quyết định.

**Transaction "vô tình" sửa nhiều aggregate.** Triệu chứng: deadlock giữa hai luồng không liên quan; thay đổi ở một aggregate xuất hiện mà không có event tương ứng. Nguyên nhân gốc: tham chiếu object qua ORM, dirty checking commit cả object được tải kèm. Phát hiện: log SQL cho thấy `UPDATE` trên bảng không thuộc aggregate của command. Khắc phục: tham chiếu bằng id; kiểm tra kiến trúc bằng test (ArchUnit, jMolecules) rằng aggregate không giữ tham chiếu tới aggregate root khác.

## 4.7 Câu hỏi Senior/Architect

1. Làm sao bạn quyết định một quy tắc là invariant hay policy? Đưa một ví dụ mà trực giác sai. — *Ý chính: câu hỏi độ trễ và chi phí vi phạm; ví dụ ngưỡng đơn của nhà hàng; hỏi domain expert.*
2. Hot aggregate cho thấy điều gì về mô hình, và bạn xử lý theo thứ tự nào? — *Ý chính: thường là policy bị nhầm thành invariant; tách theo thời gian/phần; tuần tự hoá có chủ đích.*
3. So sánh unique constraint, aggregate-per-value và reservation cho bài toán voucher. — *Ý chính: cùng DB hay không; số bước của quy trình; khan hiếm; chi phí dọn dẹp.*
4. Vernon đưa ra lý do nào để phá quy tắc "một transaction một aggregate"? Có lý do nào thuộc về nghiệp vụ không? — *Ý chính: bốn lý do đều là ràng buộc ngoài mô hình; nhu cầu nghiệp vụ là dấu hiệu ranh giới sai.*
5. Entity của Helland và aggregate của DDD giống nhau ở đâu? — *Ý chính: đơn vị atomicity; không transaction vượt entity; phối hợp bằng message.*
6. Aggregate nhỏ đẩy độ phức tạp đi đâu? Bạn chấp nhận cái giá đó khi nào? — *Ý chính: sang phối hợp eventual và bù trừ; khi xung đột cao hoặc team khác nhau sở hữu dữ liệu.*
7. Khi nào bạn chọn gộp hai aggregate thay vì phối hợp bằng event? — *Ý chính: xung đột đo được thấp; UX không chịu được trễ; cùng team, cùng vòng đời.*

## Nguồn tham khảo

- [Vernon 2011a] Vaughn Vernon, "Effective Aggregate Design, Part I", 2011. https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_1.pdf — truy cập 2026-10-08.
- [Vernon 2011b] Vaughn Vernon, "Effective Aggregate Design, Part II", 2011. https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_2.pdf — truy cập 2026-10-08.
- [Helland 2016] Pat Helland, "Life beyond Distributed Transactions: An Apostate's Opinion", ACM Queue, 2016 (bản gốc CIDR 2007). https://queue.acm.org/detail.cfm?id=3025012 — truy cập 2026-10-08.
- [AxonIQ 2020] AxonIQ, "Set Based Consistency Validation", 2020. https://www.axoniq.io/blog/2020set-based-consistency-validation — truy cập 2026-10-08.
- [Dudycz, Uniqueness] Oskar Dudycz, "How to ensure uniqueness in Event Sourcing". https://event-driven.io/en/uniqueness-in-event-sourcing/ — truy cập 2026-10-08.
