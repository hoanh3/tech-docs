---
title: CQRS và Read Model
chapter: 11
status: final
updated: 2026-10-09
---

# 11. CQRS và Read Model

> **Tóm tắt** — Aggregate được thiết kế để ra quyết định đúng, không phải để trả lời truy vấn nhanh. Khi màn hình cần dữ liệu ghép từ nhiều aggregate, nhiều context, theo những cách mà model ghi không được tối ưu, CQRS tách hai việc đó thành hai model. Chương này giải thích các mức tách, cơ chế projection có thể rebuild, và phần hay bị bỏ qua: eventual consistency của read model là bài toán UX phải được thiết kế. Luận điểm: CQRS là quyết định về *mô hình*, không bắt buộc Event Sourcing hay database riêng.
>
> **Tiền đề** — [Chương 5](./05-domain-event-design.md), [Chương 8](./08-consumer-idempotency-ordering.md), [Chương 10](./10-event-sourcing.md)
>
> **Câu hỏi chương này trả lời**
> - Tách model đọc khỏi model ghi giải bài toán gì, và khi nào nó là over-engineering?
> - Projection hoạt động thế nào để rebuild được, idempotent được?
> - Làm sao để người dùng không bối rối khi read model trễ hơn thao tác họ vừa làm?

## 11.1 Khái niệm & bài toán gốc

Màn hình "đơn của tôi" ở *Ăn Liền* cần: trạng thái đơn (Ordering), thời gian dự kiến nấu xong (Kitchen), vị trí và tên tài xế (Dispatch), trạng thái thanh toán (Payment). Với một model duy nhất, có hai cách tệ: gọi bốn API mỗi lần mở màn hình (độ trễ và availability nhân lên), hoặc nhồi field của bốn context vào aggregate `Order` (phá ranh giới ở [chương 2](./02-bounded-context-and-events.md) và làm aggregate phình ra như [chương 4](./04-aggregate-consistency-boundary.md) cảnh báo).

Gốc của mâu thuẫn: write model và read model tối ưu cho hai thứ khác nhau. Write model tối ưu cho *quyết định đúng*: nhỏ, chặt invariant, chỉ chứa dữ liệu cần để quyết định. Read model tối ưu cho *truy vấn nhanh*: phẳng, đã ghép sẵn, có thể trùng lặp dữ liệu, có index theo cách người dùng tìm.

[CQRS](./appendix-a-glossary.md#cqrs) thừa nhận mâu thuẫn đó và tách hai model. Thuật ngữ do Greg Young phổ biến khoảng năm 2010, và Fowler chỉ ra nó xây trên nguyên lý Command-Query Separation của Bertrand Meyer — tách method thay đổi trạng thái khỏi method trả lời truy vấn — nhưng áp ở mức model thay vì mức method [Fowler CQRS; Young 2010]. Fowler cũng cảnh báo mạnh: với phần lớn hệ thống, CQRS thêm độ phức tạp đáng kể, nên rất thận trọng; nó hợp với domain phức tạp có logic ghi và đọc khác biệt rõ, và nên áp cho một bounded context cụ thể chứ không cho cả hệ thống [Fowler CQRS].

## 11.2 Cơ chế hoạt động

### 11.2.1 Các mức tách

CQRS không phải một kiến trúc cố định mà một dải lựa chọn:

| Mức | Mô tả | Đồng bộ hoá |
|---|---|---|
| 1. Cùng DB, khác model | Command dùng aggregate; query dùng SQL/view trực tiếp, không qua aggregate | Không cần — cùng bảng |
| 2. Cùng DB, bảng read riêng | Bảng read model được cập nhật trong cùng transaction hoặc bởi handler sau commit | Đồng bộ hoặc gần đồng bộ |
| 3. Store riêng | Read model ở Elasticsearch, Redis, DB khác | Bất đồng bộ qua event |
| 4. Read model ghép nhiều context | Một context dựng view từ integration event của nhiều context | Bất đồng bộ, eventual consistency giữa các nguồn |

Mức 1 rẻ đến mức nhiều team đang làm mà không gọi nó là CQRS. Mức 3–4 mới là nơi chi phí thật sự xuất hiện: hai store, một đường đồng bộ, và [eventual consistency](./appendix-a-glossary.md#eventual-consistency) mà người dùng thấy được. Không mức nào đòi Event Sourcing; ES chỉ làm projection tự nhiên hơn vì event đã là nguồn sự thật.

### 11.2.2 Projection

[Projection](./appendix-a-glossary.md#projection) là quá trình biến chuỗi event thành read model. Chương này bàn khái niệm projection chung; projection bằng stream processor (Kafka Streams, Flink) là chủ đề của [chương 12](./12-stream-processing-domain.md).

Một projection đúng cần ba tính chất. **Idempotent**: nó là một consumer, nhận trùng như mọi consumer, nên áp dụng các kỹ thuật ở [chương 8](./08-consumer-idempotency-ordering.md) — thường là version check theo aggregate. **Có checkpoint**: lưu vị trí đã xử lý (offset Kafka, global position của event store), và lý tưởng là lưu cùng transaction với cập nhật read model, để checkpoint và dữ liệu không lệch nhau. **Rebuild được**: xoá read model và chạy lại từ đầu phải cho ra cùng kết quả.

Tính chất thứ ba quyết định mọi thứ khác. Nếu rebuild được, read model trở thành *dữ liệu dẫn xuất có thể vứt bỏ*: thay schema read model, sửa bug projection, thêm read model mới cho tính năng mới — tất cả đều là "viết projection mới, chạy lại từ đầu". Rebuild được đòi hỏi nguồn event còn đủ từ đầu: event store (ES) giữ mãi mãi; topic Kafka chỉ đủ nếu retention đủ dài, hoặc là compacted topic mang trạng thái cuối của mỗi key — nhưng compacted topic chỉ đủ cho read model cần trạng thái cuối, còn read model hiển thị lịch sử vẫn cần retention đầy đủ.

### 11.2.3 Rebuild không downtime

Rebuild projection trên dữ liệu lớn có thể mất hàng giờ. Kỹ thuật **blue-green projection**: dựng read model mới song song (bảng hoặc index mới, consumer group mới, đọc từ đầu), chờ nó đuổi kịp hiện tại — consumer lag của group mới về gần 0 trên mọi partition của mọi topic nguồn — rồi chuyển truy vấn sang (bằng feature flag hoặc đổi tên view, để có thể quay lại) và xoá bản cũ. Read model cũ phục vụ bình thường trong suốt thời gian rebuild.

### 11.2.4 Read-your-own-writes

Khách bấm "huỷ đơn", hệ thống trả về thành công, màn hình tải lại — và đơn vẫn hiện "đang nấu", vì projection chưa xử lý event huỷ. Đây là vi phạm [read-your-own-writes](./appendix-a-glossary.md#read-your-own-writes), và nó là chi phí UX trực tiếp của CQRS bất đồng bộ. Có bốn chiến lược, theo thứ tự tăng dần độ phức tạp:

1. **Optimistic UI**: client tự cập nhật hiển thị ngay theo kết quả command, không chờ read model. Thắng khi thao tác do chính người dùng tạo ra và hiếm khi bị bù trừ. Thua khi command bị bù trừ sau đó, và khi người dùng *tải lại trang*: trạng thái chờ chỉ nằm trong bộ nhớ client, nên phải lưu thao tác đang chờ ở client (kèm version) hoặc chuyển sang chiến lược 2.
2. **Trả version cho client, chờ theo version**: command trả về version của aggregate sau khi ghi; client gửi version đó kèm truy vấn; read model chờ (có timeout) tới khi đã xử lý version đó rồi mới trả lời. Thắng khi cần đúng tuyệt đối sau tải lại; thua khi projection trễ lâu, vì truy vấn phải chờ hoặc timeout.
3. **Đọc từ write model cho chính người vừa ghi**: trong vài giây sau command, truy vấn của chính người dùng đó đi vào nguồn ghi. Chỉ khả thi khi read model và write model cùng context (mức 1–3); với read model ghép nhiều context, nguồn ghi nằm ở context khác nên phải dùng chiến lược 1 hoặc 2.
4. **Cập nhật read model trong cùng transaction ghi** (biến thể đồng bộ của mức 2 ở 11.2.1): bỏ eventual consistency cho read model đó, đổi lại transaction ghi dài hơn và coupling chặt hơn; chỉ làm được khi cùng database.

### 11.2.5 Read model ghép nhiều context

Màn hình "đơn của tôi" ở 11.1 là read model mức 4: một context (thường gọi là BFF — Backend for Frontend, service dựng API riêng cho một loại client — hoặc "customer experience") nghe integration event của Ordering, Kitchen, Dispatch, Payment theo kiểu [Event-Carried State Transfer](./appendix-a-glossary.md#event-carried-state-transfer) ([chương 6](./06-integration-events-contracts.md)) và dựng một bảng phẳng. Mỗi nguồn có thứ tự riêng và độ trễ riêng, nên read model có thể ở trạng thái mà không nguồn nào từng ở: "tài xế đã lấy món" trong khi "nhà hàng chưa xác nhận" — vì event của Dispatch đến trước event của Kitchen. Projection phải xử lý điều đó một cách có chủ đích, thường bằng cách lưu trạng thái từng nguồn riêng rẽ và suy ra trạng thái hiển thị theo quy tắc ưu tiên.

## 11.3 Ví dụ thực tế

Bối cảnh: context "Customer Experience" của *Ăn Liền* phục vụ màn hình theo dõi đơn, khoảng 3.000 lượt đọc/giây giờ cao điểm, p99 mục tiêu 50 ms. Nguồn: integration event của bốn context. Read model ở PostgreSQL riêng của context này.

```sql
CREATE TABLE order_tracking (
    order_id            uuid PRIMARY KEY,
    customer_id         uuid,          -- NULL tới khi event mang customerId tới (xem dưới)
    ordering_status     varchar(24),  ordering_version  bigint NOT NULL DEFAULT 0,
    kitchen_status      varchar(24),  kitchen_version   bigint NOT NULL DEFAULT 0,
    courier_name        varchar(64),  dispatch_version  bigint NOT NULL DEFAULT 0,
    ready_by            timestamptz,
    updated_at          timestamptz NOT NULL
);
CREATE INDEX order_tracking_customer ON order_tracking (customer_id, updated_at DESC);
```

Mỗi nguồn có cột version riêng, vì version của `Order` và version của `KitchenTicket` là hai chuỗi độc lập và không so sánh được với nhau.

```java
@Component
class OrderTrackingProjection {

    // groupId VÀ tên bảng đổi cùng nhau khi rebuild: chỉ đổi groupId mà giữ bảng là rebuild tại chỗ.
    @KafkaListener(topics = "kitchen.ticket.v1", groupId = "cx-order-tracking-${cx.tracking.version}")
    @Transactional
    public void on(KitchenTicketEventEnvelope env) {
        // :table = order_tracking_${cx.tracking.version}, ví dụ order_tracking_v3
        // UPSERT có điều kiện version: idempotent, chịu được trùng và sai thứ tự trong cùng nguồn.
        jdbc.update("""
            INSERT INTO order_tracking_v3 (order_id, customer_id, kitchen_status, ready_by,
                                           kitchen_version, updated_at)
            VALUES (:orderId, :customerId, :status, :readyBy, :version, :occurredAt)
            ON CONFLICT (order_id) DO UPDATE
               SET kitchen_status  = EXCLUDED.kitchen_status,
                   ready_by        = EXCLUDED.ready_by,
                   kitchen_version = EXCLUDED.kitchen_version,
                   updated_at      = EXCLUDED.updated_at
             WHERE order_tracking_v3.kitchen_version < EXCLUDED.kitchen_version
            """, env.toParams());
    }
}
```

Các lựa chọn thiết kế. Thứ nhất, idempotency bằng `WHERE ... version <` ngay trong câu UPSERT: không cần bảng inbox riêng, vì version check vừa chống trùng vừa chống event cũ. Cách này chỉ đúng vì mỗi event Kitchen mang toàn bộ trạng thái ticket (ECST, [chương 6](./06-integration-events-contracts.md)); nếu event chỉ mang phần thay đổi, bỏ event cũ hơn là mất dữ liệu. Nó cũng là lý do ví dụ không lưu offset cùng transaction DB: theo ngoại lệ ở 11.5, áp lại event sau restart là vô hại. `updated_at` lấy từ `occurredAt` của event chứ không từ `now()`, để rebuild cho ra đúng cùng thứ tự danh sách. Vì nguồn nào cũng có thể tạo dòng trước, `customer_id` được phép NULL và dòng bị ẩn khỏi truy vấn "đơn của tôi" tới khi event Ordering mang `customerId` tới — thay vì buộc Kitchen và Dispatch thêm `customerId` vào hợp đồng của họ. Thứ hai, rebuild bằng cách tăng `cx.tracking.version`: group mới và bảng mới cùng lúc, consumer group mới bắt đầu từ offset sớm nhất, đuổi kịp, rồi API chuyển sang đọc bảng mới. Mặc định của Kafka là `auto.offset.reset=latest`, nên phải cấu hình tường minh, nếu không group mới bắt đầu từ cuối topic và bảng mới trống:

```yaml
spring:
  kafka:
    consumer:
      auto-offset-reset: earliest
```

Điều kiện để cách này đúng: retention của các topic nguồn phải đủ dài, hoặc topic là compacted và chứa trạng thái cuối của mỗi đơn.

Phía API, chiến lược read-your-own-writes là optimistic UI cho thao tác của chính khách (huỷ đơn), và hiển thị trạng thái thật từ read model cho các thay đổi do bên khác gây ra (nhà hàng xác nhận, tài xế tới).

## 11.4 Trade-off & so sánh

Trục đánh đổi: **khả năng mở rộng và tối ưu đọc** với **độ tươi của dữ liệu** (consistency) và **độ phức tạp vận hành**.

| Mức CQRS | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Không tách | Một model đọc và ghi | Domain CRUD, ít màn hình ghép | Truy vấn ghép nhiều aggregate; tải đọc lớn hơn tải ghi nhiều bậc | Thấp |
| Cùng DB, query không qua aggregate | SQL/view cho đọc | Hầu hết hệ thống: rẻ, không có độ trễ | Dữ liệu cần ghép từ context khác | Thấp |
| Bảng read cập nhật đồng bộ | Cùng transaction | Cần read-your-own-writes tuyệt đối, cùng DB | Transaction ghi dài hơn; coupling read–write | Thấp–trung bình |
| Store riêng, bất đồng bộ | Projection qua event | Tải đọc lớn, cần search/aggregate đặc thù | UX phải xử lý dữ liệu trễ; thêm hạ tầng | Trung bình–cao |
| Ghép nhiều context | Projection từ integration event | Màn hình xuyên context, nguồn phải độc lập | Trạng thái "chưa từng tồn tại"; nhiều nguồn trễ khác nhau | Cao |

**Khuyến nghị**: bắt đầu ở mức "cùng DB, query không qua aggregate"; chỉ lên store riêng bất đồng bộ khi đo được tải đọc hoặc nhu cầu truy vấn mà DB ghi không phục vụ được. Với màn hình xuyên context, read model ghép là lựa chọn đúng, nhưng chỉ khi bạn chấp nhận thiết kế UX cho dữ liệu trễ. Điều sẽ làm tôi đổi ý: khi tải đọc rất lớn ngay từ đầu (catalog sản phẩm, feed), đi thẳng tới store riêng tránh được một lần migration.

## 11.5 Best practices

- **Thiết kế mọi projection để rebuild được từ đầu** → vì đó là điều biến read model thành dữ liệu có thể vứt bỏ, làm mọi thay đổi schema đọc trở nên rẻ → không áp dụng khi nguồn event không còn đủ (retention ngắn); lúc đó phải ghi nhận rõ read model là không rebuild được.
- **Lưu checkpoint cùng transaction với cập nhật read model** → vì lệch giữa hai thứ gây mất hoặc áp trùng event sau restart → không áp dụng khi cập nhật read model là idempotent tuyệt đối và checkpoint chỉ để tối ưu.
- **Một cột version cho mỗi nguồn trong read model ghép** → vì version của các aggregate khác nhau không so sánh được → không áp dụng cho read model chỉ có một nguồn.
- **Chọn chiến lược read-your-own-writes theo từng thao tác** → vì thao tác của chính người dùng cần phản hồi tức thì, còn thay đổi do bên khác chấp nhận trễ → không áp dụng cho hệ thống nội bộ nơi người dùng hiểu và chấp nhận độ trễ.
- **Rebuild bằng blue-green, không xoá rồi chạy lại tại chỗ** → vì rebuild tại chỗ để màn hình trống hoặc sai trong hàng giờ → không áp dụng cho read model nhỏ, rebuild trong vài giây.

## 11.6 Lỗi thường gặp trong production

**"Tôi vừa huỷ mà vẫn thấy đơn".** Triệu chứng: ticket hỗ trợ về trạng thái không cập nhật, thường tự hết sau vài giây. Nguyên nhân gốc: read model bất đồng bộ, UI không có chiến lược read-your-own-writes. Phát hiện: metric độ trễ projection (thời điểm event xảy ra tới thời điểm read model cập nhật) theo p99. Khắc phục: optimistic UI cho thao tác của chính người dùng; giảm độ trễ projection.

**Rebuild không cho cùng kết quả.** Triệu chứng: read model mới sau rebuild khác read model cũ. Nguyên nhân gốc: projection phụ thuộc vào thứ gì đó ngoài event (gọi API lúc xử lý, dùng `now()` thay vì `occurredAt`), hoặc topic nguồn đã mất event cũ do retention. Phát hiện: so sánh ngẫu nhiên giữa hai bản trong giai đoạn blue-green. Khắc phục: projection chỉ dùng dữ liệu trong event; đảm bảo nguồn còn đủ dữ liệu từ đầu.

**Trạng thái hiển thị "không thể xảy ra".** Triệu chứng: màn hình hiện "tài xế đã lấy món" khi "nhà hàng chưa xác nhận". Nguyên nhân gốc: read model ghép nhiều nguồn có độ trễ khác nhau, projection ghi đè một trạng thái chung. Phát hiện: query tìm tổ hợp trạng thái vô lý. Khắc phục: lưu trạng thái từng nguồn riêng, suy ra trạng thái hiển thị theo quy tắc ưu tiên.

**Projection tụt lại ngày càng xa.** Triệu chứng: consumer lag của projection tăng đều giờ cao điểm, không về 0. Nguyên nhân gốc: mỗi event một transaction với một round-trip DB; thông lượng projection thấp hơn thông lượng event. Phát hiện: consumer lag theo group (chương 14). Khắc phục: xử lý theo batch trong một transaction; tăng partition nếu cần song song — nhưng tăng partition đổi ánh xạ key sang partition và tạm phá thứ tự theo key ([chương 8](./08-consumer-idempotency-ordering.md)); projection có version check như 11.3 chịu được, projection áp delta thì phải drain consumer trước khi đổi.

## 11.7 Câu hỏi Senior/Architect

1. CQRS có đòi hỏi Event Sourcing không? Có đòi hỏi database riêng không? — *Ý chính: không và không; các mức tách; ES làm projection tự nhiên hơn.*
2. Vì sao Fowler cảnh báo thận trọng với CQRS? Bạn đồng ý tới đâu? — *Ý chính: thêm độ phức tạp đáng kể; áp theo context; mức 1 gần như miễn phí.*
3. Điều kiện để một projection rebuild được là gì? — *Ý chính: chỉ phụ thuộc event; nguồn đủ từ đầu; idempotent; checkpoint.*
4. Thiết kế read-your-own-writes cho thao tác huỷ đơn. — *Ý chính: optimistic UI; trả version và chờ; đọc từ nguồn ghi trong thời gian ngắn.*
5. Read model ghép bốn context có thể hiển thị trạng thái không bao giờ tồn tại. Vì sao, và xử lý thế nào? — *Ý chính: nguồn trễ khác nhau; version riêng mỗi nguồn; quy tắc suy ra trạng thái hiển thị.*
6. Bạn rebuild một projection 500 triệu event mà không downtime thế nào? — *Ý chính: blue-green; consumer group mới; batch; chuyển đọc khi đuổi kịp.*

## Nguồn tham khảo

- [Fowler CQRS] Martin Fowler, "CQRS", 14/07/2011. https://martinfowler.com/bliki/CQRS.html — truy cập 2026-10-08.
- [Young 2010] Greg Young, *CQRS Documents*, 11/2010. https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf — truy cập 2026-10-08.
