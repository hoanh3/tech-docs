---
title: Stream processing gặp domain — từ luồng thô đến domain event
chapter: 12
status: final
updated: 2026-10-09
---

# 12. Stream processing gặp domain — từ luồng thô đến domain event

> **Tóm tắt** — Không phải mọi thứ chảy qua Kafka đều là domain event. Vị trí GPS của tài xế gửi mỗi vài giây là dữ liệu đo đạc: khối lượng lớn, ý nghĩa nghiệp vụ thấp từng bản ghi, và chỉ trở nên có nghĩa khi được tổng hợp theo thời gian. Chương này trả lời hai câu hỏi: làm sao biến một luồng thô như vậy thành domain event có nghĩa (`CourierArrivedAtRestaurant`), và khi nào nên dùng stream processor thay vì consumer thường cộng database. Luận điểm: stream processor là nơi đúng để *phát hiện* sự kiện nghiệp vụ từ luồng thô, nhưng *quyết định* nghiệp vụ vẫn thuộc về aggregate.
>
> **Tiền đề** — [Chương 6](./06-integration-events-contracts.md), [Chương 8](./08-consumer-idempotency-ordering.md), [Chương 11](./11-cqrs-read-models.md)
>
> **Câu hỏi chương này trả lời**
> - Domain event khác luồng đo đạc ở đâu, và vì sao không nên trộn chúng?
> - Event time, watermark và dữ liệu đến muộn ảnh hưởng thế nào tới tính đúng đắn?
> - Logic nghiệp vụ nên nằm trong stream processor đến mức nào?

## 12.1 Khái niệm & bài toán gốc

Courier Tracking của *Ăn Liền* nhận vị trí từ app tài xế khoảng mỗi 3–5 giây. Với vài chục nghìn tài xế đang chạy giờ cao điểm, đó là hàng nghìn bản ghi mỗi giây. Một bản ghi vị trí riêng lẻ gần như không có ý nghĩa nghiệp vụ: không ai ra quyết định vì tài xế đang ở toạ độ X lúc 12:03:07. Nhưng *chuỗi* bản ghi có ý nghĩa: "tài xế đã tới nhà hàng" là thứ Dispatch cần để báo bếp chuẩn bị giao món, và "tài xế đứng yên 10 phút giữa đường" là thứ vận hành cần để can thiệp.

Bài toán gốc có hai mặt. Mặt mô hình: luồng vị trí không phải [domain event](./appendix-a-glossary.md#domain-event) theo nghĩa ở [chương 5](./05-domain-event-design.md) — nó không ghi lại một quyết định, không có aggregate phát ra nó, và tần suất của nó do thiết bị quyết định chứ không do nghiệp vụ. Nếu đưa từng bản ghi vị trí vào cùng topic và cùng xử lý như domain event, consumer nghiệp vụ bị ngập trong dữ liệu mà phần lớn không cần. Mặt tính toán: phát hiện "đã tới nơi" đòi hỏi giữ trạng thái qua nhiều bản ghi (vị trí trước đó, đã báo tới chưa) và lý luận về thời gian (bản ghi đến muộn vì mất sóng).

[Stream processing](./appendix-a-glossary.md#stream-processing) là lớp công cụ được thiết kế cho đúng mặt thứ hai: xử lý liên tục luồng không giới hạn, có trạng thái, có khái niệm thời gian.

## 12.2 Cơ chế hoạt động

### 12.2.1 Stream–table duality

Nền khái niệm của stream processing là quan hệ hai chiều giữa stream và table. Tài liệu Kafka Streams diễn đạt: một stream có thể xem như changelog của một table — phát lại changelog từ đầu sẽ dựng lại table; và một table có thể xem như snapshot giá trị mới nhất theo từng key của một stream [Kafka Streams concepts]. Jay Kreps trình bày ý tưởng này ở mức kiến trúc trong bài "The Log" (2013): log là cấu trúc dữ liệu thống nhất mà từ đó mọi bản sao trạng thái có thể được dựng lại [Kreps 2013]. Kleppmann phát triển nó trong *Designing Data-Intensive Applications*, nay đã có bản thứ hai (O'Reilly, 03/2026) [Kleppmann 2026].

Với bộ tài liệu này, duality có một hệ quả thực dụng: [projection](./appendix-a-glossary.md#projection) ở [chương 11](./11-cqrs-read-models.md) chính là "stream → table", và Event-Carried State Transfer ở [chương 6](./06-integration-events-contracts.md) chính là "table → stream → table ở nơi khác". Stream processor là công cụ làm hai phép biến đổi đó ở quy mô lớn và có trạng thái.

### 12.2.2 Event time, processing time và watermark

Bản ghi vị trí lúc 12:00:00 có thể đến hệ thống lúc 12:00:02 (bình thường) hoặc 12:06:00 (tài xế đi qua hầm). [Event time](./appendix-a-glossary.md#event-time) là thời điểm sự việc xảy ra tại nguồn; processing time là thời điểm hệ thống xử lý nó. Đây là cùng ý tưởng với `occurredAt` và `recordedAt` ở [chương 5](./05-domain-event-design.md), chỉ là ở quy mô luồng.

Nếu tính "tài xế đứng yên trong cửa sổ 10 phút" theo processing time, một đợt dữ liệu đến muộn dồn lại sẽ làm tài xế trông như dịch chuyển tức thời. Tính theo event time thì đúng, nhưng sinh ra câu hỏi: cửa sổ 12:00–12:10 được coi là "đã đủ dữ liệu" khi nào? [Watermark](./appendix-a-glossary.md#watermark) là câu trả lời. Trong Flink, một watermark với timestamp t khẳng định rằng event time của luồng đã tới t, tức là không nên còn phần tử nào có timestamp ≤ t đến nữa [Flink time]. Khi watermark vượt cuối cửa sổ, cửa sổ được đóng và kết quả được phát. Phần tử đến sau watermark là *late event*: hoặc bị bỏ, hoặc được xử lý theo một cấu hình độ trễ cho phép, đổi lại kết quả đã phát có thể phải được sửa.

Watermark là một đánh đổi chứ không phải một sự thật: đặt chặt thì kết quả nhanh nhưng bỏ nhiều late event; đặt lỏng thì đúng hơn nhưng chậm hơn.

Kafka Streams không có watermark tường minh. Nó theo dõi *stream time* (timestamp lớn nhất đã thấy) và cho mỗi cửa sổ một *grace period* (`TimeWindows.ofSizeAndGrace`): record đến sau khi stream time vượt quá cuối cửa sổ cộng grace bị coi là đến muộn và bị bỏ [Kafka TimeWindows]. Đánh đổi chặt/lỏng ở trên áp dụng y nguyên cho grace period.

### 12.2.3 Phát hiện, không quyết định

Đây là ranh giới chương này khẳng định. Stream processor biết "tài xế cách nhà hàng dưới 50 m trong 30 giây liên tục" — đó là *phát hiện* một sự việc từ dữ liệu đo đạc. Nó không nên quyết định "vậy thì chuyển đơn sang trạng thái sẵn sàng giao và tính phí chờ cho nhà hàng" — đó là quyết định nghiệp vụ có invariant, thuộc về aggregate `DeliveryJob` của Dispatch ([chương 4](./04-aggregate-consistency-boundary.md)).

Lý do cơ học: aggregate có optimistic concurrency, có kiểm tra trạng thái, có lịch sử thay đổi; stream processor có state store tối ưu cho thông lượng và được phục hồi từ changelog, không được thiết kế để làm nguồn sự thật cho invariant nghiệp vụ. Nếu đơn đã bị huỷ, aggregate từ chối command; stream processor không biết điều đó trừ khi bạn nhân bản cả trạng thái đơn vào nó — và khi đó bạn có hai nguồn sự thật.

Hình dạng đúng vì vậy là: stream processor phát một event dạng phát hiện (`CourierArrivedAtRestaurant`), và Dispatch có một policy dịch event đó thành command `MarkCourierArrived` lên aggregate `DeliveryJob`, với mọi kiểm tra của aggregate. Phát event thay vì command vì processor không biết và không cần biết ai phản ứng (Dispatch, read model của Customer Experience, analytics). Chỉ phát command trực tiếp khi Dispatch là bên nhận duy nhất và processor thuộc về chính Dispatch.

### 12.2.4 Exactly-once của stream processor

Kafka Streams có `processing.guarantee` mặc định là `at_least_once`, và có thể đặt `exactly_once_v2` [Kafka Streams config]. Với EOS bật, commit offset đầu vào, cập nhật state store và ghi topic đầu ra được thực hiện nguyên tử [Kafka Streams concepts]. Như [chương 7](./07-reliable-publishing-outbox.md) đã nhấn mạnh, phạm vi đó là bên trong Kafka: nếu processor gọi API hoặc ghi database bên ngoài, phần đó không được bảo vệ. Hệ quả cho thiết kế: giữ stream processor thuần Kafka-to-Kafka, và để side effect bên ngoài cho consumer idempotent phía sau ([chương 8](./08-consumer-idempotency-ordering.md)).

### 12.2.5 Stream processor làm read model

[Chương 11](./11-cqrs-read-models.md) bàn khái niệm projection; ở đây là câu hỏi dùng stream processor làm projection engine. Có hai hình dạng. Thứ nhất, giữ read model ngay trong state store của Kafka Streams (một KTable — view trạng thái mới nhất theo key của một topic) và truy vấn qua interactive queries; rebuild là phát lại changelog. Cái giá: state store chỉ truy vấn được qua instance đang giữ partition đó, nên cần một lớp định tuyến truy vấn tới đúng instance. Thứ hai, processor ghi kết quả ra một topic rồi sink vào database: truy vấn bằng SQL quen thuộc, nhưng thêm một hop và mất exactly-once ở bước ghi database. Với read model cần truy vấn linh hoạt (lọc, sắp xếp, phân trang) như 11.3, sink vào database thắng; với tra cứu theo key ở thông lượng cao, state store thắng.

### 12.2.6 Kafka Streams hay Flink

Kafka Streams là thư viện chạy trong ứng dụng Java của bạn, cùng version với Kafka (bản mới nhất tại thời điểm viết, 08/10/2026, là 4.3.1; hành vi trích dẫn trong chương lấy từ docs 4.2 và không đổi ở các điểm được dùng) [Kafka downloads]. Flink là một cluster xử lý riêng; bản ổn định mới nhất là 2.3.0, và Flink 2.0 (03/2025) đưa state management tách rời (disaggregated state) vào và gỡ bỏ DataSet API cùng các API source/sink cũ [Flink 2.0; Flink downloads]. Khác biệt quyết định không nằm ở tính năng mà ở mô hình vận hành: Kafka Streams deploy như mọi service Spring, còn Flink cần đội vận hành một hệ thống phân tán thêm.

## 12.3 Ví dụ thực tế

Bối cảnh: topic `tracking.courier-position.v1` (key = `courierId`, khoảng 5.000 bản ghi/giây giờ cao điểm), topic compacted `dispatch.assignment.v1` (key = `courierId`, giá trị = nhà hàng đang được gán và toạ độ của nó). Mục tiêu: phát `CourierArrivedAtRestaurant` đúng một lần cho mỗi lượt gán, khi tài xế ở trong bán kính 50 m liên tục ít nhất 30 giây theo event time — một điểm GPS nhiễu không đủ. Join stream–table đòi hai topic co-partitioned: cùng key (`courierId`) và cùng số partition; nếu Dispatch tạo `dispatch.assignment.v1` với số partition khác, Kafka Streams báo lỗi khi gán partition [Confluent Streams DSL].

```java
@Bean
KStream<String, CourierArrivedAtRestaurantV1> arrivalDetection(StreamsBuilder builder) {
    // Class cấu hình có @EnableKafkaStreams; assignmentSerde/positionSerde/arrivalSerde là serde Avro
    // khai báo cùng chỗ (lược bỏ). Table materialize bằng versioned store để join theo event time.
    KTable<String, AssignmentV1> assignments = builder.table("dispatch.assignment.v1",
        Consumed.with(Serdes.String(), assignmentSerde),
        Materialized.as(Stores.persistentVersionedKeyValueStore("assignments", Duration.ofHours(2))));

    KStream<String, CourierPositionV1> positions = builder.stream("tracking.courier-position.v1",
        Consumed.with(Serdes.String(), positionSerde));              // luồng đo đạc

    KStream<String, CourierArrivedAtRestaurantV1> arrivals = positions
        .join(assignments, PositionWithAssignment::new)              // stream-table join theo courierId
        // Processor lưu event time của điểm đầu tiên vào vùng 50 m; chỉ phát khi các điểm liên tiếp
        // trong vùng kéo dài >= 30 s, và chỉ phát lần đầu cho mỗi assignmentId. State store được Kafka Streams
        // backup bằng changelog topic, nên sống qua restart; với exactly_once_v2, cập nhật
        // store và ghi output là nguyên tử. (Store được đăng ký bằng builder.addStateStore(...),
        // DwellDetector là Processor tự viết — lược bớt.)
        .process(() -> new DwellDetector(Duration.ofSeconds(30), 50, "arrival-store"),
                 "arrival-store");

    arrivals.to("tracking.courier-arrival.v1",
        Produced.with(Serdes.String(), arrivalSerde));               // event đã có nghĩa nghiệp vụ
    return arrivals;
}
```

```yaml
spring:
  kafka:
    streams:
      application-id: courier-arrival-detector
      properties:
        processing.guarantee: exactly_once_v2     # nguyên tử trong phạm vi Kafka
```

Các quyết định thiết kế. Thứ nhất, luồng vị trí và luồng arrival là hai topic khác nhau: Dispatch chỉ đọc `tracking.courier-arrival.v1`, vài event cho mỗi đơn, thay vì hàng nghìn bản ghi/giây. Thứ hai, assignment là một table (compacted topic), không phải event riêng lẻ: processor chỉ cần "đang gán cho nhà hàng nào" tại mỗi thời điểm — đúng nghĩa stream–table duality. Thứ ba, processor không biết gì về trạng thái đơn: nếu đơn đã huỷ, `DeliveryJob` của Dispatch sẽ từ chối command arrival, và đó là đúng chỗ. Thứ tư, với table thường, join stream–table dùng giá trị đang có trong table khi bản ghi stream được xử lý, nên bản ghi vị trí đến muộn sau khi assignment đã đổi sẽ bị so với assignment mới. Ví dụ materialize table bằng versioned state store (Kafka 3.5+): khi đó join lấy giá trị assignment *tại timestamp của bản ghi vị trí* [KIP-914; Kafka Stores], đổi lại phải giữ lịch sử table trong khoảng `historyRetention` (2 giờ ở đây).

## 12.4 Trade-off & so sánh

Trục đánh đổi: **thông lượng và khả năng xử lý thời gian** với **độ phức tạp vận hành**, và **tính đúng theo event time** với **độ trễ kết quả**.

| Phương án | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Consumer thường + DB | Mỗi bản ghi đọc/ghi DB | Thông lượng vừa; logic không cần cửa sổ thời gian; đã có DB | Hàng nghìn bản ghi/giây cần trạng thái: mỗi bản ghi một round-trip đọc và ghi trạng thái tới DB dùng chung, trong khi Kafka Streams giữ state cục bộ (RocksDB) trên đúng instance sở hữu partition; cửa sổ theo event time | Thấp |
| Kafka Streams | Thư viện, state store cục bộ + changelog | Kafka-to-Kafka, team Java/Spring, không muốn cluster riêng | Cửa sổ và join rất phức tạp; nhiều nguồn ngoài Kafka | Trung bình: state store, rebalance mang state |
| Flink | Cluster riêng, state tách rời (2.x) | State rất lớn, nhiều nguồn, SQL streaming, xử lý thời gian tinh vi | Team nhỏ, chưa có người vận hành cluster | Cao |
| Đưa luồng đo đạc thẳng vào aggregate | Mỗi bản ghi vị trí là command | Hầu như không bao giờ | Contention trên aggregate; ngập event; aggregate không phải chỗ cho tổng hợp thời gian | Cao và sai |

**Khuyến nghị**: với stack Java/Spring/Kafka của bộ tài liệu, Kafka Streams là mặc định cho việc phát hiện sự kiện từ luồng đo đạc và cho projection có trạng thái; Flink đáng khi state vượt khả năng của state store cục bộ, khi có nhiều nguồn ngoài Kafka, hoặc khi tổ chức đã có đội vận hành Flink. Tiêu chí chuyển từ consumer thường sang Kafka Streams đo được: khi consumer + DB không giữ được consumer lag ổn định giờ cao điểm ([chương 14](./14-testing-observability.md)), hoặc khi logic cần cửa sổ theo event time. Điều sẽ làm tôi đổi ý: nếu lượng dữ liệu đo đạc nhỏ, một consumer thường với bảng trạng thái đơn giản dễ hiểu và dễ debug hơn nhiều.

## 12.5 Best practices

- **Tách luồng đo đạc và domain event vào các topic khác nhau** → vì consumer nghiệp vụ chỉ cần vài event có nghĩa, không cần hàng nghìn bản ghi thô → không áp dụng khi luồng thô chính là nghiệp vụ (ví dụ giao dịch tài chính, mỗi bản ghi đều là quyết định).
- **Để stream processor phát hiện, để aggregate quyết định** → vì aggregate giữ invariant và trạng thái nghiệp vụ, còn state store của processor là trạng thái phục vụ tính toán → không áp dụng cho logic thuần thống kê không có invariant (đếm, trung bình), có thể nằm trọn trong processor.
- **Tính theo event time và chọn watermark có chủ đích** → vì dữ liệu từ thiết bị di động đến muộn là bình thường → không áp dụng khi nguồn là server, độ trễ không đáng kể.
- **Giữ processor thuần Kafka-to-Kafka khi cần exactly-once** → vì EOS không bao phủ hệ thống ngoài → không áp dụng nếu side effect bên ngoài tự idempotent.
- **Ghi lại hành vi của join khi dữ liệu đến muộn** → vì với table thường, stream–table join dùng giá trị table tại thời điểm xử lý, có thể khác thời điểm sự việc → không áp dụng khi table được materialize bằng versioned store và join đã theo event time.

## 12.6 Lỗi thường gặp trong production

**Arrival phát nhiều lần cho một lượt gán.** Triệu chứng: Dispatch nhận ba `CourierArrivedAtRestaurant` cho cùng một đơn. Nguyên nhân gốc: dedup dựa trên bộ nhớ thay vì state store có changelog; hoặc `at_least_once` và restart giữa ghi output và commit. Phát hiện: đếm arrival theo assignmentId. Khắc phục: state store; `exactly_once_v2`; và Dispatch vẫn phải idempotent (chương 8).

**Rebalance kéo dài vài phút.** Triệu chứng: sau khi deploy, processor đứng nhiều phút trước khi xử lý tiếp. Nguyên nhân gốc: state store lớn phải được khôi phục từ changelog trên instance mới. Phát hiện: metric thời gian restore state. Khắc phục: standby replica (bản sao state store giữ nóng trên instance khác để khôi phục nhanh khi rebalance); giảm kích thước state (TTL, dọn assignment đã xong).

**Cảnh báo "tài xế đứng yên" sai hàng loạt.** Triệu chứng: đợt cảnh báo giả sau khi một vùng mất sóng. Nguyên nhân gốc: tính cửa sổ theo processing time, hoặc watermark quá chặt khiến dữ liệu đến muộn bị bỏ. Phát hiện: tương quan giữa cảnh báo và độ trễ đến của dữ liệu (`recordedAt − occurredAt`). Khắc phục: event time; nới watermark; cho phép cập nhật kết quả khi late event đến.

**Hai nguồn sự thật về trạng thái đơn.** Triệu chứng: processor tính phí chờ cho đơn đã huỷ. Nguyên nhân gốc: logic nghiệp vụ (tính phí) đặt trong processor với bản sao trạng thái đơn cũ. Phát hiện: đối soát phí chờ với trạng thái đơn. Khắc phục: chuyển quyết định về aggregate; processor chỉ phát sự việc phát hiện được.

## 12.7 Câu hỏi Senior/Architect

1. Bản ghi GPS có phải domain event không? Lập luận theo tiêu chí nào? — *Ý chính: không ghi quyết định; không có aggregate; tần suất do thiết bị; ý nghĩa nằm ở chuỗi.*
2. Giải thích stream–table duality và chỉ ra nó xuất hiện ở đâu trong CQRS và ECST. — *Ý chính: changelog ↔ snapshot; projection; bản sao ở consumer.*
3. Watermark là đánh đổi giữa hai thứ gì? — *Ý chính: độ trễ kết quả vs độ đầy đủ; late event.*
4. Vì sao không đặt logic tính phí chờ trong stream processor? — *Ý chính: invariant thuộc aggregate; hai nguồn sự thật; processor không biết đơn đã huỷ.*
5. `exactly_once_v2` bảo vệ gì và không bảo vệ gì? — *Ý chính: offset + state + output trong Kafka; không bao phủ DB/API ngoài.*
6. Khi nào bạn chọn Flink thay Kafka Streams cho một team Spring? — *Ý chính: state lớn, nhiều nguồn, SQL streaming; chi phí vận hành cluster.*

## Nguồn tham khảo

- [Kafka Streams concepts] Apache Kafka 4.2, Kafka Streams Core Concepts. https://kafka.apache.org/42/streams/core-concepts/ — truy cập 2026-10-08.
- [Kafka Streams config] Apache Kafka 4.2, Configuring a Streams Application. https://kafka.apache.org/42/streams/developer-guide/config-streams/ — truy cập 2026-10-08.
- [Kafka downloads] Apache Kafka Downloads. https://kafka.apache.org/community/downloads/ — truy cập 2026-10-08.
- [Kafka TimeWindows] Apache Kafka 4.2 Javadoc, `TimeWindows`. https://kafka.apache.org/42/javadoc/org/apache/kafka/streams/kstream/TimeWindows.html — truy cập 2026-10-09.
- [KIP-914] KIP-914: DSL Processor Semantics for Versioned Stores. https://cwiki.apache.org/confluence/display/KAFKA/KIP-914%3A+DSL+Processor+Semantics+for+Versioned+Stores — truy cập 2026-10-09.
- [Kafka Stores] Apache Kafka 4.2 Javadoc, `Stores`. https://kafka.apache.org/42/javadoc/org/apache/kafka/streams/state/Stores.html — truy cập 2026-10-09.
- [Confluent Streams DSL] Confluent, Kafka Streams DSL (joins, co-partitioning). https://docs.confluent.io/platform/current/streams/developer-guide/dsl-api.html — truy cập 2026-10-09.
- [Kreps 2013] Jay Kreps, "The Log: What every software engineer should know about real-time data's unifying abstraction", LinkedIn Engineering, 16/12/2013. https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying — truy cập 2026-10-08.
- [Kleppmann 2026] Martin Kleppmann, Chris Riccomini, *Designing Data-Intensive Applications*, 2nd ed., O'Reilly, 03/2026 (bản 1: 2017). https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html — truy cập 2026-10-08.
- [Flink time] Apache Flink, "Timely Stream Processing". https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/ — truy cập 2026-10-08.
- [Flink 2.0] Apache Flink, "Apache Flink 2.0.0: A new Era of Real-Time Data Processing", 24/03/2025. https://flink.apache.org/2025/03/24/apache-flink-2.0.0-a-new-era-of-real-time-data-processing/ — truy cập 2026-10-08.
- [Flink downloads] Apache Flink Downloads. https://flink.apache.org/downloads/ — truy cập 2026-10-08.
