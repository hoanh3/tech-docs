---
title: Integration Event và hợp đồng giữa các context
chapter: 6
status: final
updated: 2026-10-09
---

# 6. Integration Event và hợp đồng giữa các context

> **Tóm tắt** — Khi một event rời bounded context, nó không còn là chi tiết cài đặt mà trở thành hợp đồng: có người khác phụ thuộc vào nó, và bạn mất quyền đổi nó tuỳ ý. Chương này phân biệt domain event (riêng tư) với integration event (công khai), so sánh Event Notification với Event-Carried State Transfer, và đi qua các quyết định cụ thể của hợp đồng: format, envelope, tài liệu hoá, cấu trúc topic. Luận điểm: không bao giờ nên xuất bản domain event thẳng ra ngoài; một lớp dịch là cái giá rẻ nhất để giữ quyền thay đổi mô hình nội bộ.
>
> **Tiền đề** — [Chương 2](./02-bounded-context-and-events.md), [Chương 5](./05-domain-event-design.md)
>
> **Câu hỏi chương này trả lời**
> - Vì sao phải tách domain event khỏi integration event, và tách ở đâu?
> - Khi nào event nên chỉ "báo tin", khi nào nên mang theo trạng thái?
> - Chọn format, envelope và cấu trúc topic thế nào?

## 6.1 Khái niệm & bài toán gốc

Ở [chương 5](./05-domain-event-design.md), `OrderPlaced` của Ordering mang danh sách món với cấu trúc nội bộ, mã voucher, metadata aggregate version. Giả sử bạn đưa nguyên class đó lên Kafka. Sáu tháng sau, Ordering muốn tách `lines` thành `items` và `addOns` vì thêm tính năng topping. Thay đổi đó, vốn chỉ là tái cấu trúc nội bộ, giờ làm vỡ Kitchen, Dispatch, Notification và báo cáo doanh thu — những thứ Ordering không sở hữu và có thể không biết là đang tồn tại.

Đó là bài toán gốc: domain event được thiết kế để phục vụ *model của context*, nên nó phải được tự do thay đổi theo model. Consumer bên ngoài cần điều ngược lại: một thứ ổn định. Hai nhu cầu này mâu thuẫn. Khi producer và consumer thuộc các team release độc lập, cách giải rẻ nhất là tách thành hai thứ; các lựa chọn còn lại (Shared Kernel, consumer làm Conformist — chương 2) đều đổi quyền refactor lấy phối hợp giữa các team. Hướng dẫn kiến trúc microservices .NET của Microsoft phổ biến cách phân biệt này: domain event được dispatch trong process (đồng bộ hoặc bất đồng bộ) trong một domain, còn [integration event](./appendix-a-glossary.md#integration-event) bất đồng bộ, chỉ được phát sau khi transaction commit, và gửi tới các bounded context khác; handler của domain event có thể tạo ra integration event [Microsoft .NET].

Trong ngôn ngữ của [chương 2](./02-bounded-context-and-events.md), tập integration event của một context là [Published Language](./appendix-a-glossary.md#published-language) mà context đó cung cấp như một Open Host Service (giao thức công khai mà context cung cấp cho mọi bên).

## 6.2 Cơ chế hoạt động

### 6.2.1 Lớp dịch ở biên

Lớp dịch nhận domain event in-process, *trong* transaction gốc, và ghi integration event vào outbox; việc *phát* ra broker xảy ra sau commit ([chương 7](./07-reliable-publishing-outbox.md)), nên vẫn khớp yêu cầu "chỉ phát sau commit". Nó làm ba việc. **Chọn**: không phải domain event nào cũng có integration event tương ứng; `OrderLineAdded` lúc đơn còn nháp không ai bên ngoài cần biết. **Gộp hoặc tách**: một integration event có thể tổng hợp nhiều domain event, hoặc ngược lại. **Định hình**: đổi cấu trúc dữ liệu nội bộ sang cấu trúc công khai ổn định, bỏ những gì không thuộc hợp đồng.

Ba việc này đều là quyết định về hợp đồng, nên chúng nên sống trong một chỗ rõ ràng (một module `published` hoặc `api.events` của context), không rải trong code nghiệp vụ. Khi lớp dịch tồn tại, thay đổi nội bộ chỉ cần sửa lớp dịch, còn hợp đồng giữ nguyên.

Phía consumer cần lớp dịch đối xứng — [Anticorruption Layer](./appendix-a-glossary.md#anticorruption-layer): Kitchen map `OrderPlacedV1` sang command `OpenTicket` của mình ngay ở listener, để model công khai của Ordering không lan vào code nghiệp vụ của Kitchen. Thiếu ACL, hợp đồng công khai lại trở thành model nội bộ của consumer, và mỗi lần hợp đồng tiến hoá, code nghiệp vụ của consumer phải sửa theo.

### 6.2.2 Event Notification vs Event-Carried State Transfer

Fowler phân biệt hai pattern tích hợp bằng event [Fowler 2017]. Với [Event Notification](./appendix-a-glossary.md#event-notification), event chỉ báo "đơn 42 đã được đặt" kèm id; consumer cần thêm dữ liệu thì gọi API của Ordering. Với [Event-Carried State Transfer](./appendix-a-glossary.md#event-carried-state-transfer) (ECST), event mang đủ dữ liệu để consumer không phải gọi lại — địa chỉ giao, danh sách món, tổng tiền.

Cơ chế đánh đổi nằm ở hai phụ thuộc khác nhau. Notification tạo **phụ thuộc runtime**: consumer chỉ xử lý được khi Ordering đang chạy và trả lời nhanh. Nếu mười consumer cùng gọi lại cho mỗi event, Ordering phải chịu tải gấp mười — hiện tượng thường gọi là callback storm. Nó còn có race: khi consumer gọi lại, dữ liệu có thể đã đổi sau event, nên consumer thấy trạng thái tương lai so với event đang xử lý. ECST loại phụ thuộc runtime nhưng tạo **phụ thuộc schema**: mọi field trong event là một phần hợp đồng, và consumer giữ bản sao dữ liệu với [eventual consistency](./appendix-a-glossary.md#eventual-consistency).

Chiều thứ ba hay bị quên là **dữ liệu cá nhân**. ECST lan dữ liệu ra mọi consumer và mọi bản lưu của topic. Quy tắc tối thiểu: không đưa PII vào integration event nếu consumer không thật sự cần nó. Bài toán xoá dữ liệu cá nhân khỏi một log bất biến được bàn đầy đủ ở [chương 10](./10-event-sourcing.md).

### 6.2.3 Schema là hợp đồng

Một hợp đồng chỉ có giá trị nếu nó được kiểm tra bằng máy, vì hợp đồng chỉ nằm trên wiki sẽ bị vi phạm lần đầu tiên ở production; registry chặn thay đổi không tương thích ngay ở CI. Ba format phổ biến với Kafka là Avro, Protobuf và JSON Schema, đều được Confluent Schema Registry hỗ trợ. Chương này bàn quyết định chọn format; cách tiến hoá schema đã chọn là việc của [chương 13](./13-event-versioning.md).

Schema registry gắn schema với một *subject*. Chiến lược đặt tên subject mặc định là `TopicNameStrategy` (subject = `<topic>-value`), nghĩa là mỗi topic có một schema; `RecordNameStrategy` và `TopicRecordNameStrategy` cho phép nhiều loại event trong một topic [Confluent SerDes]. Lựa chọn này ràng buộc trực tiếp cấu trúc topic ở 6.2.6.

### 6.2.4 Envelope: CloudEvents

Metadata của event (id, loại, nguồn, thời điểm) cần một cấu trúc chung để hạ tầng xử lý mà không đọc payload. CloudEvents là spec chuẩn cho việc này, đã tốt nghiệp CNCF vào tháng 01/2024; bản phát hành mới nhất là 1.0.2 [CloudEvents spec; CNCF]. Bốn attribute bắt buộc là `id`, `source`, `specversion` và `type`; tổ hợp `source` + `id` phải duy nhất cho mỗi event; các attribute tuỳ chọn hay dùng là `subject`, `time`, `datacontenttype`, `dataschema` [CloudEvents spec].

Kafka binding có hai chế độ. *Binary mode* đặt dữ liệu nguyên trong record value và đưa attribute vào header có tiền tố `ce_` (`ce_id`, `ce_type`...). *Structured mode* đặt toàn bộ event, cả attribute lẫn data, vào value theo một format như JSON [CloudEvents Kafka]. Extension `partitionkey` có thể được ánh xạ sang record key, nhưng spec chỉ khuyến nghị đây là cơ chế opt-in [CloudEvents Kafka].

Binary mode hợp với schema registry, vì value vẫn là bản ghi Avro/Protobuf thuần và header mang metadata. Structured mode hợp khi event đi qua nhiều giao thức (HTTP webhook, Kafka) và bạn muốn một biểu diễn duy nhất.

### 6.2.5 Tài liệu hoá: AsyncAPI

Schema mô tả *một* message; consumer còn cần biết message nằm ở channel nào, ai gửi, ai nhận. AsyncAPI là spec cho việc này, tương tự OpenAPI cho HTTP. Bản 3.0.0 (12/2023) tách operation khỏi channel và thay `publish`/`subscribe` bằng `action: send|receive` nhìn từ góc của chính ứng dụng; bản mới nhất là 3.1.0 (01/2026) [AsyncAPI migration; AsyncAPI releases].

### 6.2.6 Cấu trúc topic

Câu hỏi "một topic cho mỗi loại event hay một topic cho nhiều loại" có câu trả lời cơ học: Kafka chỉ giữ thứ tự trong một partition. Kleppmann đưa ra quy tắc chính: những event cần giữ thứ tự với nhau — thường là các event về cùng một entity — phải nằm cùng topic, cùng partition, cùng key [Kleppmann 2018]. Nếu `OrderPlaced` và `OrderCancelledByCustomer` nằm ở hai topic, consumer có thể nhận event huỷ trước event đặt đơn.

Vì vậy cấu trúc hợp lý cho integration event thường là **một topic cho mỗi loại aggregate công khai** (`ordering.order.v1`), chứa mọi loại event của aggregate đó, key là id aggregate, dùng `TopicRecordNameStrategy` để registry quản lý nhiều schema trong một topic. Cách chọn partition key và hệ quả ordering ở phía consumer là chủ đề của [chương 8](./08-consumer-idempotency-ordering.md).

### 6.2.7 Consumer-driven contract

Registry kiểm tra *cú pháp* tương thích; nó không biết consumer dùng field nào. [Contract test](./appendix-a-glossary.md#contract-test) dạng consumer-driven đảo hướng: mỗi consumer ghi lại kỳ vọng của mình về message, và pipeline của producer chạy các kỳ vọng đó trước khi release. Pact hỗ trợ message contract và bản cài cho JVM vẫn đang được duy trì [Pact JVM]. Về quyền sở hữu khi có nhiều consumer: producer sở hữu schema, nhưng consumer sở hữu kỳ vọng của mình; hợp đồng là giao của hai thứ. Quan hệ này là Customer/Supplier ([chương 2](./02-bounded-context-and-events.md)): producer quyết định, nhưng phải đưa yêu cầu của consumer vào kế hoạch. Muốn bỏ một field hay một event, producer thông báo deprecation, chạy song song có thời hạn, và chỉ xoá khi contract test của mọi consumer không còn dùng tới ([chương 13](./13-event-versioning.md)). Cách viết test thuộc [chương 14](./14-testing-observability.md).

## 6.3 Ví dụ thực tế

Bối cảnh: Ordering của *Ăn Liền* có bốn context consumer. Kitchen cần danh sách món và ghi chú; Dispatch cần địa chỉ lấy và giao; Notification cần id khách; báo cáo cần tổng tiền. Chọn ECST vì Dispatch xử lý vài trăm đơn/giây giờ cao điểm và không được phụ thuộc vào việc Ordering trả lời API.

Lớp dịch tách khỏi domain:

```java
// Module published của Ordering: nơi duy nhất biết hình dạng hợp đồng công khai.
@Component
class OrderIntegrationEventTranslator {

    private final IntegrationEventPublisher publisher;   // ghi vào outbox, xem chương 7

    @EventListener                                       // chạy trong transaction gốc: outbox
    void on(OrderPlaced e) {                             // phải được ghi cùng transaction
        var v1 = OrderPlacedV1.newBuilder()              // class sinh từ Avro schema
            .setOrderId(e.meta().aggregateId().toString())
            .setRestaurantId(e.restaurantId().toString())
            .setTotalVnd(e.totalVnd())
            .setItems(e.lines().stream().map(this::toPublicItem).toList())
            .setDeliveryAddress(toPublicAddress(e.deliveryAddress())) // Dispatch cần
            // KHÔNG đưa voucherCode: chi tiết định giá nội bộ, không consumer nào cần
            // KHÔNG đưa số điện thoại khách: Notification tra theo customerId
            .setCustomerId(e.customerId().toString())
            .build();

        publisher.publish(CloudEvent.of(               // helper nội bộ dựng envelope CloudEvents
            /* id      */ e.meta().eventId(),
            /* source  */ URI.create("/anlien/ordering"),
            /* type    */ "vn.anlien.ordering.OrderPlaced.v1",
            /* subject */ e.meta().aggregateId().toString(),   // helper cũng đặt record key = aggregateId;
                                                         // cách chuẩn của CloudEvents là extension partitionkey
            /* time    */ e.meta().occurredAt(),
            v1));
    }
}
```

Hai quyết định đáng chú ý. Thứ nhất, listener chạy *trong* transaction gốc bằng `@EventListener` đồng bộ, khác với khuyến nghị cho side effect ở chương 5, vì nó không gửi gì ra ngoài: nó chỉ ghi vào bảng outbox, và việc ghi đó *phải* commit cùng đơn hàng. Thứ hai, các field bị bỏ có chủ đích và có lý do ghi trong comment — người sửa lớp dịch sau này cần biết đó là quyết định, không phải sơ suất.

Phần AsyncAPI tương ứng (rút gọn):

```yaml
asyncapi: 3.0.0
info:
  title: Ordering published events
  version: 1.0.0
channels:
  orderEvents:
    address: ordering.order.v1
    messages:
      OrderPlaced:
        $ref: '#/components/messages/OrderPlaced'
operations:
  publishOrderEvents:
    action: send
    channel:
      $ref: '#/channels/orderEvents'
components:
  messages:
    OrderPlaced:
      contentType: avro/binary
      payload:
        schemaFormat: application/vnd.apache.avro;version=1.9.0
        schema:
          $ref: './schemas/OrderPlacedV1.avsc'
```

## 6.4 Trade-off & so sánh

Trục đánh đổi: **coupling runtime** (availability) với **coupling schema** (maintainability), và **chi phí hạ tầng** với **độ an toàn khi thay đổi**.

| Pattern | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Event Notification (thin) | Event mang id, consumer gọi lại | Ít consumer; dữ liệu nhạy cảm hoặc lớn; consumer cần dữ liệu mới nhất chứ không phải dữ liệu lúc xảy ra | Nhiều consumer: callback storm; nguồn chết thì consumer kẹt; race giữa event và dữ liệu đọc lại | Thấp về schema, cao về tải API nguồn |
| ECST (fat) | Event mang đủ trạng thái | Nhiều consumer, cần chạy khi nguồn chết, thông lượng cao | Dữ liệu cá nhân lan rộng; schema lớn khó tiến hoá; bản sao cũ | Trung bình–cao: registry, versioning |
| Xuất bản thẳng domain event | Không có lớp dịch | Hai context cùng team, cùng release (thực chất là một context) | Mọi refactor nội bộ thành breaking change công khai | Thấp lúc đầu, rất cao về sau |

| Format | Khi nào thắng | Khi nào thua |
|---|---|---|
| Avro | Hệ sinh thái Kafka/Confluent, quy tắc compatibility rõ, schema đi riêng khỏi dữ liệu nên payload gọn | Consumer ngoài JVM cần thư viện; khó đọc bằng mắt khi debug |
| Protobuf | Đa ngôn ngữ, đã dùng gRPC; định danh field bằng số giúp đổi tên an toàn | proto3 không phân biệt "không gửi" với giá trị mặc định (0, chuỗi rỗng) nếu không dùng `optional`; dễ lạm dụng `oneof` |
| JSON Schema | Consumer đa dạng, cần đọc bằng mắt, đã có HTTP webhook | Compatibility phụ thuộc content model mở hay đóng (`additionalProperties`), nhiều thay đổi tưởng an toàn bị registry coi là không tương thích [Confluent schema evolution]; payload lớn |

**Khuyến nghị**: mặc định ECST cho integration event, có lớp dịch, Avro + schema registry, CloudEvents binary mode, một topic cho mỗi loại aggregate công khai. Chuyển sang Notification cho từng event khi dữ liệu nhạy cảm hoặc quá lớn, hoặc khi consumer cần dữ liệu mới nhất chứ không phải dữ liệu tại thời điểm xảy ra. Điều sẽ làm tôi đổi ý về format: nếu tổ chức đã chuẩn hoá Protobuf cho gRPC, dùng chung một ngôn ngữ schema có giá trị hơn ưu điểm riêng của Avro.

## 6.5 Best practices

- **Luôn có lớp dịch giữa domain event và integration event, kể cả khi lúc đầu chúng giống hệt** → vì lúc đầu lớp dịch chỉ là một schema và một hàm map vài chục dòng; chi phí duy trì là mỗi field công khai mới phải thêm ở hai nơi; còn tách sau khi đã có năm consumer nghĩa là chạy song song v1/v2 và chờ từng team chuyển → không áp dụng khi "hai context" thực chất là một (cùng team, cùng release).
- **Ghi lý do cho mỗi field bị bỏ khỏi integration event** → vì người sửa sau sẽ thấy field thiếu và thêm vào "cho đủ", phá vỡ quyết định về PII hoặc coupling → không áp dụng cho field kỹ thuật hiển nhiên.
- **Đặt các event cần giữ thứ tự với nhau vào cùng topic, cùng key** → vì Kafka chỉ đảm bảo thứ tự trong một partition → không áp dụng cho event độc lập về thứ tự (ví dụ event thống kê), có thể tách topic để consumer chỉ đọc thứ mình cần.
- **Đưa version vào tên topic hoặc tên type công khai (`.v1`)** → vì khi buộc phải breaking change, bạn cần một chỗ cho v2 chạy song song → không cần với event nội bộ trong context.
- **Không đưa PII vào integration event nếu consumer không cần đúng dữ liệu đó** → vì topic có retention, bản sao, backup; xoá về sau rất đắt → không áp dụng khi consumer có nghĩa vụ pháp lý phải giữ dữ liệu, lúc đó ghi rõ vào hợp đồng.

## 6.6 Lỗi thường gặp trong production

**Refactor nội bộ làm vỡ consumer.** Triệu chứng: sau release của Ordering, consumer ném lỗi deserialize hoặc xử lý sai. Nguyên nhân gốc: domain event được xuất bản thẳng. Phát hiện: compatibility check của registry fail ở CI (nếu có); nếu không, lỗi deserialize tăng đột biến sau deploy. Khắc phục: thêm lớp dịch, đóng băng hình dạng hiện tại thành `v1`.

**Callback storm.** Triệu chứng: Ordering API quá tải mỗi khi có đợt đơn lớn, dù traffic người dùng không đổi. Nguyên nhân gốc: Event Notification với nhiều consumer cùng gọi lại cho mỗi event. Phát hiện: tương quan giữa throughput topic và RPS vào API theo nguồn gọi. Khắc phục: chuyển các field được gọi lại nhiều nhất vào event (ECST một phần), hoặc consumer cache có hạn.

**Thứ tự sai giữa các loại event.** Triệu chứng: Kitchen nhận `OrderCancelledByCustomer` trước `OrderPlaced`, tạo phiếu nấu cho đơn đã huỷ. Nguyên nhân gốc: mỗi loại event một topic. Phát hiện: consumer ghi nhận event cho aggregate chưa biết; so `occurredAt`. Khắc phục: gộp các event của một aggregate về một topic, key = aggregate id.

**Dữ liệu cá nhân không xoá được.** Triệu chứng: yêu cầu xoá dữ liệu của khách không thực hiện được vì số điện thoại nằm trong event đã lưu 7 ngày ở năm topic và trong bản sao của ba consumer. Nguyên nhân gốc: ECST không lọc PII. Phát hiện: quét schema tìm field PII. Khắc phục: bỏ PII khỏi event, thay bằng id; xem chương 10 cho dữ liệu đã nằm trong log.

## 6.7 Câu hỏi Senior/Architect

1. Vì sao lớp dịch nên tồn tại ngay cả khi domain event và integration event giống hệt nhau? — *Ý chính: chi phí bây giờ vs sau; quyền refactor; điểm đặt quyết định hợp đồng.*
2. Chọn Notification hay ECST cho event địa chỉ giao hàng thay đổi? Lập luận theo những trục nào? — *Ý chính: dữ liệu nhạy cảm; số consumer; cần dữ liệu lúc xảy ra hay mới nhất; tải API nguồn.*
3. Vì sao `OrderPlaced` và `OrderCancelled` nên cùng topic? Hệ quả với schema registry là gì? — *Ý chính: ordering theo partition; subject strategy; nhiều schema một topic.*
4. CloudEvents binary mode và structured mode, chọn cái nào khi dùng Avro + registry? — *Ý chính: binary giữ value là Avro thuần; header cho metadata; structured khi đa giao thức.*
5. Schema registry và consumer-driven contract test bắt được những loại lỗi khác nhau nào? — *Ý chính: cú pháp vs field consumer thật sự dùng; semantic change.*
6. Ai sở hữu hợp đồng của một integration event có năm consumer? Consumer có quyền gì? — *Ý chính: producer sở hữu schema; consumer sở hữu kỳ vọng; Customer/Supplier; deprecation.*
7. Khi nào bạn chấp nhận xuất bản domain event thẳng? — *Ý chính: thực chất cùng một context; cùng team, cùng release.*

## Nguồn tham khảo

- [Microsoft .NET] Microsoft, ".NET Microservices: Domain events: design and implementation". https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation — truy cập 2026-10-08.
- [Fowler 2017] Martin Fowler, "What do you mean by 'Event-Driven'?", 2017. https://martinfowler.com/articles/201701-event-driven.html — truy cập 2026-10-08.
- [Confluent SerDes] Confluent, "Formats, Serializers, and Deserializers" (subject name strategy). https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html — truy cập 2026-10-08.
- [CloudEvents spec] CloudEvents Specification. https://github.com/cloudevents/spec/blob/main/cloudevents/spec.md — truy cập 2026-10-08.
- [CloudEvents Kafka] CloudEvents Kafka Protocol Binding. https://github.com/cloudevents/spec/blob/main/cloudevents/bindings/kafka-protocol-binding.md — truy cập 2026-10-08.
- [CNCF] CNCF, CloudEvents project page. https://www.cncf.io/projects/cloudevents/ — truy cập 2026-10-08.
- [AsyncAPI migration] AsyncAPI, "Migrating to v3". https://www.asyncapi.com/docs/migration/migrating-to-v3 — truy cập 2026-10-08.
- [AsyncAPI releases] AsyncAPI spec releases. https://github.com/AsyncAPI/spec/releases — truy cập 2026-10-08.
- [Kleppmann 2018] Martin Kleppmann, "Should You Put Several Event Types in the Same Kafka Topic?", Confluent blog, 18/01/2018. https://www.confluent.io/blog/put-several-event-types-kafka-topic/ — truy cập 2026-10-08.
- [Confluent schema evolution] Confluent, "Schema Evolution and Compatibility". https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html — truy cập 2026-10-08.
- [Pact JVM] Pact JVM. https://github.com/pact-foundation/pact-jvm — truy cập 2026-10-08.
