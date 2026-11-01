---
title: Versioning và tiến hoá schema sự kiện
chapter: 13
status: final
updated: 2026-10-09
---

# 13. Versioning và tiến hoá schema sự kiện

> **Tóm tắt** — Code có thể deploy lại; event đã phát thì không. Mỗi event nằm trong topic, trong event store, trong bản sao của consumer, và sẽ được đọc lại bởi những phiên bản code chưa được viết. Chương này phân loại các kiểu thay đổi, giải thích compatibility mode của schema registry gắn với thứ tự deploy, và các kỹ thuật cho event đã lưu: tolerant reader, versioned type, upcasting, copy-and-transform. Luận điểm: tương thích về schema không có nghĩa là tương thích về ngữ nghĩa; versioning an toàn đòi hỏi quy tắc về ý nghĩa và thứ tự deploy, không chỉ compatibility check của registry.
>
> **Tiền đề** — [Chương 6](./06-integration-events-contracts.md), [Chương 10](./10-event-sourcing.md)
>
> **Câu hỏi chương này trả lời**
> - Thay đổi nào là breaking, kể cả khi registry nói là compatible?
> - Compatibility mode quyết định thứ tự deploy producer và consumer thế nào?
> - Với event đã lưu trong event store, upcast khi đọc hay migrate dữ liệu?

## 13.1 Khái niệm & bài toán gốc

Với API HTTP, producer và consumer gặp nhau tại thời điểm gọi: nếu cả hai đã nâng cấp, chuyện cũ không còn quan trọng. Với event, producer và consumer gặp nhau qua *dữ liệu đã lưu*. Một consumer mới có thể đọc event phát ra từ hai năm trước (replay, rebuild projection — [chương 11](./11-cqrs-read-models.md)); một consumer cũ chưa nâng cấp có thể đọc event phát ra từ producer mới. Event store trong ES ([chương 10](./10-event-sourcing.md)) giữ event mãi mãi, nên code của aggregate phải đọc được mọi phiên bản event từng tồn tại.

Bài toán gốc vì vậy có hai chiều. **Chiều không gian**: nhiều consumer ở nhiều phiên bản đọc cùng một topic tại cùng thời điểm. **Chiều thời gian**: một phiên bản code đọc event ở nhiều phiên bản được ghi qua nhiều năm. Một kế hoạch versioning phải trả lời cả hai.

Có hai loại event với yêu cầu khác nhau. Event *riêng tư* trong event store chỉ được đọc bởi chính context, nên bạn kiểm soát cả hai đầu và có thể dùng kỹ thuật như upcasting hoặc migrate dữ liệu. [Integration event](./appendix-a-glossary.md#integration-event) *công khai* được đọc bởi consumer bạn không kiểm soát, nên mọi thay đổi phải đi qua hợp đồng và thời gian chuyển tiếp.

## 13.2 Cơ chế hoạt động

### 13.2.1 Phân loại thay đổi

| Thay đổi | Ví dụ | Schema compatible? | Ngữ nghĩa compatible? |
|---|---|---|---|
| Thêm field tuỳ chọn có default | `OrderPlaced` thêm `promoCampaignId` | Có (với Avro: cần default) | Thường có |
| Xoá field tuỳ chọn | Bỏ `voucherCode` | BACKWARD: có (người đọc mới bỏ qua field). FORWARD: chỉ khi field bị xoá có default, vì người đọc cũ cần điền giá trị cho nó | Chỉ khi không consumer nào dùng |
| Đổi tên field | `totalVnd` → `totalAmount` | Avro: không, trừ khi schema mới khai báo `aliases` với tên cũ; Protobuf: có (định danh là số), nhưng vỡ nếu dùng JSON encoding của Protobuf | Có, nếu nghĩa giữ nguyên |
| Đổi kiểu | `amount` từ int sang decimal | Thường không | Tuỳ |
| **Đổi nghĩa, giữ schema** | `totalVnd` từ "trước phí giao" thành "sau phí giao" | **Có** | **Không** |
| Tách event | `OrderCancelled` → `...ByCustomer` + `...ByRestaurant` | Event mới | Consumer cũ không thấy event mới |
| Gộp event | Hai event thành một | Event mới | Như trên |

Dòng in đậm là luận điểm của chương. Registry chỉ so sánh cấu trúc; nó không biết `totalVnd` có nghĩa gì. Một thay đổi ngữ nghĩa giữ nguyên schema đi qua mọi compatibility check và làm sai báo cáo doanh thu một cách lặng lẽ. Quy tắc duy nhất an toàn: **đổi nghĩa thì đổi tên** — thêm field mới với tên mới cho nghĩa mới, giữ field cũ với nghĩa cũ trong thời gian chuyển tiếp.

### 13.2.2 Compatibility mode và thứ tự deploy

Confluent Schema Registry hỗ trợ các mode BACKWARD, BACKWARD_TRANSITIVE, FORWARD, FORWARD_TRANSITIVE, FULL, FULL_TRANSITIVE và NONE; mặc định là BACKWARD [Confluent schema evolution]. Mỗi mode gắn với một thứ tự nâng cấp:

| Mode | Đảm bảo | Ai nâng cấp trước | Mode "transitive" khác gì |
|---|---|---|---|
| [BACKWARD](./appendix-a-glossary.md#backward-compatibility) | Consumer dùng schema mới đọc được dữ liệu ghi bằng schema cũ | Consumer trước, producer sau | Kiểm tra với *mọi* phiên bản cũ, không chỉ bản liền trước |
| FORWARD | Consumer dùng schema cũ đọc được dữ liệu ghi bằng schema mới | Producer trước, consumer sau | Như trên |
| FULL | Cả hai chiều | Thứ tự bất kỳ | Như trên |
| NONE | Không kiểm tra | Phối hợp thủ công | — |

Confluent giải thích BACKWARD là mặc định vì nó cho phép consumer tua lại từ đầu topic [Confluent schema evolution]. Nhưng chế độ không-transitive chỉ so với phiên bản liền trước: chuỗi v1 → v2 → v3 có thể mỗi bước đều hợp lệ trong khi v3 không đọc được v1. Với topic có retention dài, compacted topic, hoặc event store — tức là mọi nơi có thể replay từ rất xa — hệ quả suy ra trực tiếp từ định nghĩa: nên dùng biến thể transitive.

### 13.2.3 Quy tắc theo format

Avro so khớp field theo tên giữa schema người ghi và schema người đọc; thêm field có default là backward-compatible vì người đọc mới điền default khi đọc dữ liệu cũ, còn thêm field không có default thì phá backward. Protobuf định danh field bằng số chứ không bằng tên, nên đổi tên an toàn nhưng tái sử dụng số đã xoá là thảm hoạ; số và tên đã xoá nên được đánh dấu `reserved`. Với JSON Schema, compatibility phụ thuộc content model mở hay đóng (`additionalProperties`); với content model đóng, thêm property là thay đổi không tương thích [Confluent schema evolution].

### 13.2.4 Tolerant reader

Phía consumer, [tolerant reader](./appendix-a-glossary.md#tolerant-reader) giảm số thay đổi trở thành breaking. Fowler mô tả: chỉ đọc những gì bạn cần, không ràng buộc chặt vào toàn bộ schema, cô lập phần code đọc payload, và lấy cảm hứng từ nguyên lý Postel — bảo thủ trong cái gửi đi, rộng rãi trong cái nhận vào [Fowler TolerantReader]. Một consumer chỉ đọc ba field sẽ không vỡ khi producer thêm field thứ mười.

### 13.2.5 Phát song song và sunset integration event

Khi buộc phải breaking change với integration event, producer phát song song hai phiên bản trên hai topic (`.v1`, `.v2`) trong một giai đoạn có hạn. Hai cách: ghi hai dòng outbox (v1 và v2) trong cùng transaction, hoặc chỉ ghi v2 rồi một translator đọc v2 phát lại v1. Mỗi consumer chỉ nên đọc một trong hai topic, vì giữa hai topic không có thứ tự. Quy trình sunset: công bố ngày tắt v1, theo dõi consumer group còn đọc v1, liên hệ từng team, tắt v1 đúng lịch.

### 13.2.6 Event đã lưu: bốn kỹ thuật

Greg Young dành cả một cuốn sách (Leanpub, cập nhật lần cuối 2017) cho versioning trong hệ thống event sourced; mục lục của nó gồm versioned types, weak schema, negotiation, và các chủ đề như ranh giới stream và model nội bộ/bên ngoài [Young, esversioning]. Bốn kỹ thuật phổ biến:

1. **Weak schema**: event được lưu dưới dạng cấu trúc không ràng buộc chặt (ví dụ JSON), deserialization map theo tên, bỏ qua field lạ và điền default cho field thiếu. Rẻ nhất, xử lý được thêm/bớt field. Khác với tolerant reader (13.2.4) — một kỷ luật phía code đọc, áp dụng được cả trên schema chặt.
2. **Versioned type**: thêm loại event mới (`OrderPlacedV2`) và giữ handler cho loại cũ. Rõ ràng, nhưng số handler tăng theo thời gian.
3. **[Upcasting](./appendix-a-glossary.md#upcasting)**: khi đọc, một hàm chuyển event dạng cũ thành dạng mới trước khi tới code nghiệp vụ. Code nghiệp vụ chỉ biết phiên bản mới nhất; dữ liệu đã lưu không đổi. Chuỗi upcaster v1→v2→v3 có thể ghép.
4. **Copy-and-transform**: đọc toàn bộ stream cũ, biến đổi, ghi vào store mới, chuyển đổi đọc sang store mới. Xoá được nợ kỹ thuật và là cách duy nhất để thật sự loại bỏ dữ liệu (ví dụ PII ở [chương 10](./10-event-sourcing.md)), nhưng là một chiến dịch migration với mọi rủi ro của nó.

## 13.3 Ví dụ thực tế

Bối cảnh: Ordering của *Ăn Liền* cần thêm phí giao hàng vào tổng tiền. Hiện `OrderPlacedV1.totalVnd` là tổng tiền món sau giảm giá, không gồm phí giao. Báo cáo doanh thu, Payment và Customer Experience đọc field này.

Cách sai: đổi cách tính `totalVnd` để gồm phí giao. Schema không đổi, registry không phản đối, và báo cáo doanh thu tăng vọt sau deploy vì cộng cả phí giao vào doanh thu món.

Cách đúng — thêm field mới có tên mới cho nghĩa mới, giữ field cũ:

```json
{
  "type": "record",
  "name": "OrderPlaced",
  "namespace": "vn.anlien.ordering",
  "fields": [
    { "name": "orderId",      "type": "string" },
    { "name": "totalVnd",     "type": "long",
      "doc": "Tổng tiền món sau giảm giá, KHÔNG gồm phí giao. Giữ nguyên nghĩa này." },
    { "name": "deliveryFeeVnd", "type": ["null", "long"], "default": null,
      "doc": "Thêm 2026-10. null = không có dữ liệu (event trước 2026-10), KHÔNG có nghĩa là miễn phí giao." },
    { "name": "grandTotalVnd",  "type": ["null", "long"], "default": null,
      "doc": "Thêm 2026-10. Tổng khách trả = totalVnd + deliveryFeeVnd. null với dữ liệu cũ." }
  ]
}
```

Tên record không chứa version; version do registry quản lý. Default phải có nghĩa là "không biết", không phải một giá trị nghiệp vụ hợp lệ: `deliveryFeeVnd` mặc định `0` sẽ khiến consumer hiểu đơn cũ là "miễn phí giao" — tức chính default đã là một thay đổi ngữ nghĩa.

Quy trình deploy với subject ở mode FULL_TRANSITIVE (lý do chọn ở 13.4): đăng ký schema mới (registry kiểm tra cả hai chiều với mọi phiên bản cũ); nâng cấp producer bất kỳ lúc nào; consumer muốn dùng field mới nâng cấp khi sẵn sàng và đọc dữ liệu cũ với default `null`. Consumer *không* nâng cấp vẫn an toàn vì Avro bỏ qua field mà schema của người đọc không có — điều FULL kiểm tra nhưng BACKWARD thì không.

Phía event store (Payment dùng ES cho ví, [chương 10](./10-event-sourcing.md)), upcaster cho event riêng tư đã đổi cấu trúc:

```java
interface Upcaster {
    boolean canUpcast(StoredEvent e);
    StoredEvent upcast(StoredEvent e);
}

// payload() trả về ObjectNode (Jackson 3, tools.jackson.databind.node — mặc định của Spring Boot 4).
// Upcaster: WalletDebited v1 lưu số tiền là int "amount" (đơn vị nghìn đồng);
// v2 lưu "amountVnd" kiểu long (đồng). Code nghiệp vụ chỉ biết v2.
final class WalletDebitedV1ToV2 implements Upcaster {

    @Override public boolean canUpcast(StoredEvent e) {
        return e.type().equals("WalletDebited") && e.schemaVersion() == 1;
    }

    @Override public StoredEvent upcast(StoredEvent e) {
        ObjectNode p = e.payload().deepCopy();
        long thousands = p.path("amount").asLong();
        p.remove("amount");
        p.put("amountVnd", thousands * 1_000L);
        return e.withPayload(p).withSchemaVersion(2);
    }
}
```

Upcaster là code thuần, dễ test bằng cặp (input v1, output v2 kỳ vọng), và phải được giữ mãi chừng nào còn event v1 trong store — hoặc cho tới khi một đợt copy-and-transform loại bỏ v1.

## 13.4 Trade-off & so sánh

Trục đánh đổi: **chi phí thay đổi hôm nay** với **nợ kỹ thuật tích luỹ** (maintainability), và **an toàn** với **tốc độ deploy**.

| Kỹ thuật | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Thêm field tuỳ chọn + tolerant reader | Mở rộng schema, consumer bỏ qua field lạ | Thêm thông tin, nghĩa cũ giữ nguyên | Đổi nghĩa; đổi kiểu | Thấp |
| Versioned type (V2 song song) | Loại event mới, chạy song song | Breaking change với integration event công khai | Nhiều phiên bản sống lâu: consumer phải xử lý cả hai | Trung bình, kéo dài |
| Upcasting | Biến đổi khi đọc | Event riêng tư trong event store, nhiều thay đổi nhỏ | Chuỗi upcaster dài; chi phí CPU khi rehydrate | Trung bình, tích luỹ |
| Copy-and-transform | Migrate toàn bộ dữ liệu | Dọn nợ tích luỹ; bắt buộc xoá dữ liệu | Store lớn; phải chuyển đổi khi hệ thống đang chạy | Cao, một lần |
| Topic mới (`.v2`) | Producer phát cả v1 và v2 trong giai đoạn chuyển | Thay đổi cấu trúc lớn của integration event | Giai đoạn chuyển tiếp dài nếu consumer chậm nâng cấp | Trung bình–cao |

**Khuyến nghị**: với integration event có consumer ngoài tầm kiểm soát, mặc định FULL_TRANSITIVE: vì không ép được consumer nâng cấp trước, registry phải đảm bảo cả consumer cũ đọc được dữ liệu mới. BACKWARD_TRANSITIVE chỉ phù hợp khi mọi consumer do bạn deploy (event riêng tư, hoặc consumer cùng tổ chức có lịch deploy phối hợp). Chỉ thêm field tuỳ chọn có default mang nghĩa "không biết", và "đổi nghĩa thì đổi tên". Khi buộc phải breaking change, phát song song topic `.v2` với một ngày sunset công bố trước. Với event riêng tư trong event store, dùng upcasting cho thay đổi nhỏ và lên kế hoạch copy-and-transform định kỳ khi chuỗi upcaster quá dài. Điều sẽ làm tôi đổi ý về mode: nếu FULL quá chặt cho tốc độ thay đổi của team (mọi field mới đều phải có default), và mọi consumer thuộc cùng tổ chức, BACKWARD_TRANSITIVE với quy trình nâng consumer trước là đủ.

## 13.5 Best practices

- **Đổi nghĩa thì đổi tên** → vì registry không phát hiện được thay đổi ngữ nghĩa, và field giữ tên với nghĩa mới làm sai mọi consumer cũ một cách im lặng → ngoại lệ duy nhất: event riêng tư mà bạn copy-and-transform toàn bộ store trong cùng đợt deploy.
- **Viết nghĩa của mỗi field vào `doc` của schema** → vì nghĩa không nằm trong kiểu dữ liệu, và người sửa sau cần biết điều gì phải giữ → không áp dụng cho field hiển nhiên như id.
- **Dùng biến thể transitive cho topic có thể replay xa và cho event store** → vì không-transitive chỉ đảm bảo với phiên bản liền trước → không áp dụng cho topic retention rất ngắn, không ai replay.
- **Gắn compatibility mode với thứ tự deploy trong runbook** → vì BACKWARD đòi consumer trước, FORWARD đòi producer trước; deploy ngược thứ tự là breaking dù schema hợp lệ → không cần ràng buộc thứ tự khi subject ở FULL/FULL_TRANSITIVE.
- **Công bố ngày sunset cho mọi integration event bị deprecate** → vì thiếu hạn chót thì phiên bản cũ sống mãi → không áp dụng với event riêng tư.
- **Test upcaster bằng event thật đã lưu, không chỉ dữ liệu tự tạo** → vì dữ liệu cũ có những biến thể mà không ai nhớ → không dùng nguyên bản khi event chứa PII; khi đó lấy mẫu từ production rồi ẩn danh hoá trước khi đưa vào test fixture.

## 13.6 Lỗi thường gặp trong production

**Báo cáo sai sau một thay đổi "không breaking".** Triệu chứng: số liệu nghiệp vụ nhảy bậc đúng thời điểm deploy producer; không lỗi kỹ thuật. Nguyên nhân gốc: đổi nghĩa field giữ nguyên schema. Phát hiện: dashboard nghiệp vụ có đánh dấu thời điểm deploy; contract test với dữ liệu mẫu có giá trị kỳ vọng. Khắc phục: khôi phục nghĩa cũ, thêm field mới.

**Consumer lỗi deserialize sau deploy producer.** Triệu chứng: lỗi deserialize đột biến ở consumer cũ. Nguyên nhân gốc: subject ở BACKWARD nhưng producer được deploy trước consumer. Phát hiện: tương quan lỗi với thời điểm deploy; consumer dùng schema id nào. Khắc phục: rollback producer; tuân thủ thứ tự deploy theo mode.

**Rebuild projection fail ở dữ liệu cũ.** Triệu chứng: projection mới chạy tốt với dữ liệu gần đây, chết khi replay tới event năm ngoái. Nguyên nhân gốc: mode không-transitive; v1 và v3 không tương thích. Phát hiện: chạy thử rebuild trên toàn bộ lịch sử trước khi chuyển blue-green. Khắc phục: chuyển subject sang transitive; viết upcaster hoặc xử lý riêng cho v1.

**Phiên bản cũ không bao giờ chết.** Triệu chứng: producer vẫn phát song song v1 và v2 sau hai năm. Nguyên nhân gốc: không có ngày sunset, không biết ai còn đọc v1. Phát hiện: consumer group còn đọc topic v1 (event catalog, [chương 14](./14-testing-observability.md)). Khắc phục: công bố sunset; liên hệ từng consumer; tắt v1 theo lịch.

## 13.7 Câu hỏi Senior/Architect

1. Cho ví dụ một thay đổi đi qua compatibility check nhưng vẫn là breaking. — *Ý chính: đổi nghĩa giữ schema; registry chỉ so cấu trúc.*
2. BACKWARD và FORWARD quy định thứ tự deploy thế nào? Vì sao mặc định là BACKWARD? — *Ý chính: consumer trước vs producer trước; tua lại từ đầu topic.*
3. Khi nào cần biến thể transitive? — *Ý chính: replay xa; event store; chuỗi phiên bản.*
4. Upcasting hay copy-and-transform cho event store của bạn? — *Ý chính: thay đổi nhỏ vs nợ tích luỹ; yêu cầu xoá dữ liệu; rủi ro migration.*
5. Vì sao Protobuf cho phép đổi tên field an toàn còn Avro cần thêm bước? — *Ý chính: định danh theo số vs theo tên; Avro cần alias; Protobuf cần reserved.*
6. Bạn deprecate một integration event có sáu consumer thế nào? — *Ý chính: phát song song; event catalog; ngày sunset; theo dõi consumer group.*

## Nguồn tham khảo

- [Confluent schema evolution] Confluent, "Schema Evolution and Compatibility". https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html — truy cập 2026-10-08.
- [Fowler TolerantReader] Martin Fowler, "TolerantReader", 09/05/2011. https://martinfowler.com/bliki/TolerantReader.html — truy cập 2026-10-08.
- [Young, esversioning] Greg Young, *Versioning in an Event Sourced System*, Leanpub (cập nhật 2017). https://leanpub.com/esversioning — truy cập 2026-10-08.
