---
title: Phát hành sự kiện tin cậy — dual write, Transactional Outbox, CDC
chapter: 7
status: final
updated: 2026-10-09
---

# 7. Phát hành sự kiện tin cậy — dual write, Transactional Outbox, CDC

> **Tóm tắt** — Ghi vào database rồi gửi lên Kafka là hai thao tác trên hai hệ thống không có transaction chung, và giữa chúng luôn có một khoảnh khắc process có thể chết. Chương này phân tích vì sao mọi biến thể "ghi rồi gửi" đều mất hoặc phát nhầm event, rồi trình bày lời giải: đưa event vào cùng transaction với thay đổi trạng thái (transactional outbox), sau đó đẩy ra broker bằng polling hoặc change data capture. Bạn sẽ chọn được cơ chế phù hợp và biết chính xác guarantee nhận được — at-least-once — cùng phần trách nhiệm còn lại cho consumer.
>
> **Tiền đề** — [Chương 5](./05-domain-event-design.md), [Chương 6](./06-integration-events-contracts.md)
>
> **Câu hỏi chương này trả lời**
> - Vì sao "ghi DB rồi publish" không bao giờ tin cậy, kể cả khi có retry?
> - Polling outbox và CDC khác nhau ở đâu về thứ tự, độ trễ, vận hành?
> - Kafka transactions có thay được outbox không?

## 7.1 Khái niệm & bài toán gốc

Ở [chương 6](./06-integration-events-contracts.md), lớp dịch tạo `OrderPlacedV1` sau khi đơn được đặt. Cách gửi ngây thơ là gọi `kafkaTemplate.send(...)` ngay sau `orders.save(...)`. Đây là [dual write](./appendix-a-glossary.md#dual-write): ghi vào hai hệ thống không chung transaction. Liệt kê các điểm hỏng:

| Thứ tự | Điểm hỏng | Hệ quả |
|---|---|---|
| Gửi Kafka trong transaction, trước commit | Transaction rollback sau khi đã gửi | Event về một đơn không tồn tại — consumer nấu món cho đơn ma |
| Gửi sau commit (`AFTER_COMMIT`) | Process chết giữa commit và gửi; Kafka không sẵn sàng | Đơn tồn tại, không ai biết — đơn treo |
| Gửi sau commit, có retry trong bộ nhớ | Process chết khi đang retry | Như trên; retry trong bộ nhớ không sống qua restart |
| Gửi trước, ghi DB sau | Ghi DB lỗi sau khi đã gửi | Event về một sự việc không xảy ra |

Không có thứ tự nào an toàn, vì lý do cơ bản: với hai hệ thống độc lập, không tồn tại một thao tác nguyên tử bao cả hai, nên luôn có một trạng thái trung gian mà một bên đã ghi còn bên kia chưa. Retry chỉ thu hẹp cửa sổ, không xoá nó. Muốn xoá cửa sổ, phải biến hai lần ghi thành *một* lần ghi vào *một* hệ thống có transaction.

## 7.2 Cơ chế hoạt động

### 7.2.1 Transactional outbox

[Transactional outbox](./appendix-a-glossary.md#transactional-outbox) làm đúng điều đó: event được `INSERT` vào bảng `outbox` trong cùng transaction với thay đổi của aggregate. Commit thành công thì cả hai cùng tồn tại; rollback thì cả hai cùng biến mất. Một thành phần riêng — relay — đọc bảng outbox và đẩy lên broker, đánh dấu đã gửi khi broker xác nhận.

Relay có thể chết giữa lúc gửi và lúc đánh dấu, nên khi khởi động lại nó sẽ gửi lại. Hệ quả: outbox cho **[at-least-once delivery](./appendix-a-glossary.md#at-least-once-delivery)**, không bao giờ exactly-once. Đây không phải nhược điểm có thể sửa bằng cấu hình mà là hệ quả trực tiếp của việc broker và database vẫn là hai hệ thống. Trách nhiệm loại bản trùng được chuyển sang consumer, bằng `eventId` đã định nghĩa ở [chương 5](./05-domain-event-design.md) — xem [chương 8](./08-consumer-idempotency-ordering.md).

Có hai cách để relay đọc outbox: polling bảng, hoặc đọc log giao dịch của database (CDC).

Với Event Sourcing ([chương 10](./10-event-sourcing.md)), event *chính là* thay đổi trạng thái được ghi, nên không có lần ghi thứ hai: event store đóng vai outbox, và relay đọc thẳng từ nó. Đây là vế "hoặc event store" trong luận điểm của chương.

### 7.2.2 Polling publisher và bẫy thứ tự commit

Polling relay chạy định kỳ `SELECT ... FROM outbox WHERE id > :lastSeen ORDER BY id`. Cách này đơn giản nhưng có một bẫy ít người biết trên PostgreSQL. Giá trị sequence được cấp lúc `INSERT`, không phải lúc commit, và sequence không tham gia transaction — giá trị đã cấp không được trả lại khi rollback [PostgreSQL sequences]. Vì vậy transaction A lấy id 10, transaction B lấy id 11, B commit trước. Relay đọc thấy 11, ghi nhớ `lastSeen = 11`. A commit sau đó với id 10 — và relay không bao giờ đọc nó [Dudycz, outbox ordering].

Có ba cách sửa. Cách thứ nhất, tuần tự hoá người ghi (bảng đếm có lock, advisory lock), loại race nhưng giới hạn thông lượng ghi outbox ở một transaction tại một thời điểm. Cách thứ hai, phát hiện khoảng trống và chờ — cách Marten dùng cho event store, bàn ở [chương 10](./10-event-sourcing.md); đổi lại là độ trễ chờ khoảng trống và logic phức tạp hơn đáng kể. Cách thứ ba dựa trên transaction id: lưu `pg_current_xact_id()` (kiểu `xid8`, 64-bit, không quay vòng) vào mỗi dòng, và relay chỉ đọc những dòng có transaction id nhỏ hơn `pg_snapshot_xmin(pg_current_snapshot())` — transaction id nhỏ nhất còn đang chạy [PostgreSQL info functions; Dudycz, outbox ordering]. Mọi transaction nhỏ hơn mốc đó đã kết thúc (commit hoặc rollback), nên không còn dòng nào có thể "chen vào" phía sau.

Cái giá của cách thứ ba: một transaction chạy lâu ở bất kỳ đâu trên cùng PostgreSQL instance (kể cả database khác, và prepared transaction) giữ `xmin` đứng yên, và outbox ngừng chảy cho tới khi nó kết thúc.

Một cách tiếp cận khác hẳn là không cần thứ tự toàn cục: relay lấy batch các dòng chưa đánh dấu `sent` bằng `FOR UPDATE SKIP LOCKED`, gửi, rồi đánh dấu hoặc xoá. Cách này không bỏ sót vì relay không giữ con trỏ `lastSeen`: mọi dòng chưa gửi đều được đọc lại ở lần sau, dù commit muộn. Nó chỉ đảm bảo thứ tự *theo aggregate* (cùng key Kafka), và vì consumer chỉ cần thứ tự theo aggregate ([chương 6](./06-integration-events-contracts.md)), đây thường là đủ — miễn là hai worker không gửi song song hai event của cùng một aggregate. SKIP LOCKED khoá theo dòng chứ không theo aggregate, nên cần thêm một bước: mỗi worker lấy `pg_advisory_xact_lock(hashtext(aggregateid))` trước khi gửi, hoặc chỉ chọn dòng cũ nhất chưa gửi của mỗi aggregate.

### 7.2.3 Change data capture

[Change data capture](./appendix-a-glossary.md#change-data-capture) (CDC) đọc log giao dịch của database — WAL với PostgreSQL — thay vì query bảng. Vì logical decoding phát từng transaction trọn vẹn tại thời điểm commit, theo thứ tự commit, CDC tránh được bẫy sequence ở trên một cách tự nhiên. Debezium là công cụ CDC phổ biến nhất, chạy như một connector trong Kafka Connect — một cụm process riêng phải vận hành; bản ổn định mới nhất tính đến 10/2026 là 3.7 [Debezium releases]. Debezium có một Single Message Transform chuyên cho outbox, `io.debezium.transforms.outbox.EventRouter`, với các mặc định: cột `id` làm event id, `aggregateid` làm record key, `payload` làm nội dung, và route theo cột `aggregatetype` tới topic `outbox.event.${routedByValue}` [Debezium EventRouter]. Router chỉ coi `INSERT` là có nghĩa; `UPDATE` mặc định bị cảnh báo, `DELETE` bị bỏ qua [Debezium EventRouter] — điều cho phép xoá dòng outbox ngay sau khi ghi mà không phát gì thêm.

CDC trên PostgreSQL dùng replication slot. Slot giữ lại WAL cho tới khi consumer xác nhận đã đọc. Nếu Debezium dừng hoặc chậm, WAL tích tụ. `max_slot_wal_keep_size` (có từ PostgreSQL 13) giới hạn lượng WAL mà slot được giữ; giá trị mặc định là `-1`, tức không giới hạn, và slot vượt giới hạn sẽ bị vô hiệu hoá [PostgreSQL replication config]. Nghĩa là bạn phải chọn giữa hai kiểu hỏng: không đặt giới hạn thì một connector chết có thể làm đầy đĩa và dừng database chính; đặt giới hạn thì connector chậm quá lâu sẽ mất slot và phải snapshot lại.

### 7.2.4 Outbox dạng thư viện: Spring Modulith

Spring Modulith có Event Publication Registry: khi event được publish trong transaction, registry ghi một bản ghi cho mỗi listener quan tâm, cùng transaction. Registry *không* poll: listener và externalizer được gọi ngay sau commit, trong process; bản ghi chưa `COMPLETED` chỉ là bằng chứng để gửi lại. Từ bản 2.0, bản ghi đi qua các trạng thái `PUBLISHED`, `PROCESSING`, `COMPLETED`, `FAILED`, `RESUBMITTED`; cách xử lý bản đã hoàn tất cấu hình bằng `spring.modulith.events.completion-mode` (`UPDATE` mặc định, `DELETE`, `ARCHIVE`), và có thể bật gửi lại bản chưa hoàn tất khi khởi động bằng `spring.modulith.events.republish-outstanding-events-on-restart` [Spring Modulith events]. Đánh dấu event bằng `@Externalized("topic::key")` cùng artifact `spring-modulith-events-kafka` sẽ đẩy event ra Kafka; registry đóng vai outbox [Spring Modulith events].

Hệ quả quan trọng: at-least-once chỉ có khi bạn cấu hình việc gửi lại — bật `republish-outstanding-events-on-restart` hoặc lập lịch resubmit qua API `IncompleteEventPublications`. Nếu không, publication dở dang khi process chết sẽ nằm im trong bảng [Spring Modulith events]. Khi đã cấu hình gửi lại, handler phải idempotent như mọi consumer at-least-once. Chế độ outbox thật cho externalization (relay riêng thay vì gửi trực tiếp sau commit) được bật bằng `spring.modulith.events.externalization.mode=outbox` cùng một starter tích hợp [Spring Modulith events].

### 7.2.5 Kafka transactions có thay được outbox không?

Kafka có idempotent producer (`enable.idempotence` mặc định `true` ở các bản hiện hành) và transactions [Kafka producer configs]. Nhưng phạm vi atomic của exactly-once semantics là *bên trong Kafka*: offset đầu vào, state store và topic đầu ra được commit cùng nhau [Kafka Streams concepts]. Database của bạn không nằm trong phạm vi đó, nên Kafka transaction không giải bài toán "DB và Kafka cùng commit".

Từ Kafka 4.1, KIP-939 bổ sung khả năng producer tham gia two-phase commit do một transaction manager bên ngoài điều phối, bật bằng `transaction.two.phase.commit.enable` (mặc định `false`) [KIP-939; Kafka 4.1 producer configs]. Về lý thuyết, đây là đường để ghi DB và Kafka nguyên tử. Trên thực tế, tính đến 10/2026 tôi chưa thấy framework Spring phổ biến hỗ trợ sẵn, và 2PC kéo theo chi phí khoá và phục hồi mà outbox tránh được. Tôi coi đây là lựa chọn đáng theo dõi, chưa phải mặc định. Lưu ý 2PC không bác luận điểm của chương mà chính là một cách đưa Kafka vào *cùng transaction* với database, bằng giao thức phân tán thay vì một bảng; lời giải vẫn là một transaction chung, chỉ khác ở chỗ ai trả chi phí.

## 7.3 Ví dụ thực tế

Bối cảnh: Ordering của *Ăn Liền*, PostgreSQL, khoảng 200 đơn/giây giờ cao điểm, mỗi đơn sinh 1–3 integration event. Yêu cầu: không mất event; độ trễ outbox → Kafka p99 dưới 1 giây.

Bảng outbox theo hình dạng mà Debezium EventRouter mong đợi, kèm cột `txid` để polling an toàn nếu không dùng CDC:

```sql
CREATE TABLE outbox (
    id             uuid        PRIMARY KEY,          -- = eventId, consumer dùng để dedup
    seq            bigserial   NOT NULL,             -- thứ tự insert TRONG cùng một transaction
    aggregatetype  varchar(64) NOT NULL,             -- routing: ordering.order -> topic
    aggregateid    varchar(64) NOT NULL,             -- record key -> partition -> thứ tự theo đơn
    type           varchar(128) NOT NULL,            -- vn.anlien.ordering.OrderPlaced.v1
    payload        bytea       NOT NULL,             -- Avro đã serialize
    occurred_at    timestamptz NOT NULL,
    txid           xid8        NOT NULL DEFAULT pg_current_xact_id()  -- chỉ cần cho polling
);
```

Phương án A — polling relay an toàn với thứ tự commit (dùng khi chưa có hạ tầng Kafka Connect):

```java
@Component
class OutboxRelay {

    private static final String FETCH = """
        SELECT id, seq, aggregatetype, aggregateid, type, payload, txid
          FROM outbox
         WHERE (txid, seq) > (CAST(:lastTxid AS xid8), :lastSeq)
           AND txid < pg_snapshot_xmin(pg_current_snapshot())   -- chỉ transaction đã kết thúc
         ORDER BY txid, seq                       -- txid: thứ tự giữa transaction; seq: trong transaction
         LIMIT 500
        """;

    @Scheduled(fixedDelay = 100)                      // 100 ms: độ trễ chờ giữa hai lần quét
    void relay() {
        List<OutboxRow> batch = jdbc.query(FETCH, cursor.params(), OutboxRow.MAPPER);
        if (batch.isEmpty()) return;
        // Gửi cả batch song song, chờ ack một lần: ~600 event/s giờ cao điểm không theo kịp
        // nếu chờ ack từng record (mỗi round-trip acks=all tốn vài ms).
        // Producer giữ thứ tự theo key trong một partition khi gửi liên tiếp (idempotent producer).
        CompletableFuture<?>[] acks = batch.stream()
            .map(row -> kafka.send(topicFor(row.aggregatetype()), row.aggregateid(), row.toCloudEvent()))
            .toArray(CompletableFuture[]::new);
        CompletableFuture.allOf(acks).join();         // lỗi => không lưu cursor, lần sau gửi lại cả batch
        OutboxRow last = batch.get(batch.size() - 1);
        cursor.advanceAndPersist(last.txid(), last.seq());   // một instance relay (leader election)
    }
}
```

Dòng đã qua cursor có thể xoá bằng job định kỳ (`DELETE FROM outbox WHERE txid < :cursorTxid AND occurred_at < now() - interval '7 days'`); giữ lại một khoảng để đối soát.

Phương án B — CDC bằng Debezium, cấu hình connector rút gọn (thiếu `topic.prefix`, thông tin đăng nhập và converter cho payload `bytea`):

```json
{
  "name": "ordering-outbox",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "plugin.name": "pgoutput",
    "database.hostname": "ordering-db",
    "database.dbname": "ordering",
    "table.include.list": "public.outbox",
    "transforms": "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.route.topic.replacement": "${routedByValue}.v1",
    "heartbeat.interval.ms": "10000"
  }
}
```

Lưu ý khi chuyển từ A sang B: phương án A gửi envelope CloudEvents, còn EventRouter mặc định gửi `payload` thô; phải cấu hình EventRouter đưa `type` và `id` vào header để consumer nhận cùng envelope, nếu không đây là một breaking change với consumer. Với phương án B, dòng outbox có thể bị xoá ngay trong cùng transaction hoặc bằng job định kỳ, vì Debezium đọc từ WAL chứ không từ bảng. `heartbeat.interval.ms` giúp slot tiến lên ngay cả khi bảng outbox im lặng lâu, giảm WAL bị giữ lại. Đi kèm phải có alert trên lượng WAL mà slot đang giữ (`pg_replication_slots`), vì đó là cách hỏng nguy hiểm nhất của CDC.

## 7.4 Trade-off & so sánh

Trục đánh đổi: **độ đơn giản vận hành** với **độ trễ và thông lượng**, và **thứ tự** với **song song**.

| Phương án | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Dual write (`send` sau commit) | Hai lần ghi độc lập | Event mất được (metric, gợi ý không quan trọng) | Mọi event có ý nghĩa nghiệp vụ | Thấp — và sai |
| Polling outbox (tự viết) | Query bảng định kỳ | Không có Kafka Connect; thông lượng vừa phải; team quen SQL | Thông lượng rất cao; transaction dài làm kẹt `xmin`; tải query liên tục lên DB | Thấp–trung bình |
| Spring Modulith registry | Polling đóng gói trong thư viện | Ứng dụng Spring, modular monolith, cần cả listener nội bộ lẫn đẩy Kafka | Cần thứ tự toàn cục chặt hoặc thông lượng rất cao | Thấp |
| CDC (Debezium) | Đọc WAL theo thứ tự commit | Thông lượng cao, cần thứ tự commit chính xác, đã có Kafka Connect | Không có đội vận hành Connect; rủi ro replication slot | Trung bình–cao |
| Kafka 2PC (KIP-939) | Producer tham gia 2PC ngoài | Đã có transaction manager XA, chấp nhận chi phí 2PC | Ứng dụng Spring điển hình; chưa có hỗ trợ framework | Cao |

**Khuyến nghị**: với Spring + PostgreSQL ở quy mô vừa, bắt đầu bằng Spring Modulith registry hoặc polling outbox tự viết với `xid8`; chuyển sang Debezium khi thông lượng outbox vượt mức mà polling chịu được hoặc khi tổ chức đã vận hành Kafka Connect cho mục đích khác. Điều sẽ làm tôi đổi ý: nếu database có transaction dài thường xuyên (batch báo cáo trên primary), polling dựa trên `xmin` sẽ kẹt, và CDC trở thành mặc định.

## 7.5 Best practices

- **Ghi outbox trong cùng transaction với aggregate, bằng listener đồng bộ** → vì đó là điều kiện duy nhất để không có cửa sổ lệch → không áp dụng cho event không có giá trị nghiệp vụ (log, metric).
- **Dùng `eventId` làm khoá chính outbox và truyền nguyên tới consumer** → vì relay gửi lại sau sự cố, và consumer chỉ dedup được nếu id ổn định qua các lần gửi → không có ngoại lệ.
- **Key Kafka = aggregate id** → vì thứ tự cần giữ là thứ tự theo aggregate, và key quyết định partition → không áp dụng cho event không cần thứ tự, nhưng ngay cả khi đó key ổn định vẫn giúp debug.
- **Giám sát lượng WAL replication slot đang giữ và đặt `max_slot_wal_keep_size` có chủ đích** → vì slot không giới hạn có thể làm đầy đĩa database chính → không áp dụng nếu không dùng CDC.
- **Chạy một instance relay polling (leader election) hoặc khoá theo aggregate** → vì hai relay đọc cùng batch sẽ gửi đôi và có thể đảo thứ tự trong cùng aggregate → không áp dụng với CDC, nơi connector tự đảm bảo một reader.

## 7.6 Lỗi thường gặp trong production

**Event bị bỏ sót lẻ tẻ với polling outbox.** Triệu chứng: rất hiếm, một vài đơn không có event tương ứng trên Kafka; không lỗi trong log. Nguyên nhân gốc: polling theo `id > lastSeen` với sequence, transaction commit đảo thứ tự. Phát hiện: job đối soát so `outbox.id` đã ghi với event đã thấy trên topic. Khắc phục: polling theo `xid8`/`pg_snapshot_xmin`, hoặc CDC.

**Outbox ngừng chảy dù relay vẫn chạy.** Triệu chứng: độ trễ outbox → Kafka tăng dần lên phút; relay log "0 rows". Nguyên nhân gốc: một transaction chạy lâu giữ `xmin`. Phát hiện: `pg_stat_activity` có `xact_start` cũ; metric tuổi dòng outbox cũ nhất chưa gửi. Khắc phục: giới hạn thời gian transaction (`idle_in_transaction_session_timeout`, statement timeout), chuyển batch nặng sang replica.

**Đĩa database đầy do WAL.** Triệu chứng: dung lượng `pg_wal` tăng liên tục, cuối cùng database chính dừng ghi. Nguyên nhân gốc: Debezium connector dừng hoặc lỗi, replication slot giữ WAL không giới hạn. Phát hiện: `pg_replication_slots` (`restart_lsn` không tiến, `wal_status`); alert theo lượng WAL giữ lại. Khắc phục: khôi phục connector; đặt `max_slot_wal_keep_size` và chấp nhận snapshot lại khi vượt; heartbeat để slot tiến khi bảng im lặng.

**Consumer nhận trùng sau mỗi lần deploy relay.** Triệu chứng: đợt trùng lặp ngắn trùng với thời điểm restart. Nguyên nhân gốc: cursor lưu theo batch, restart gửi lại phần đã gửi nhưng chưa lưu cursor. Phát hiện: tỉ lệ dedup ở consumer tăng theo thời điểm deploy. Khắc phục: đây là hành vi đúng của at-least-once; đảm bảo consumer idempotent, giảm kích thước batch nếu số trùng gây tốn kém.

## 7.7 Câu hỏi Senior/Architect

1. Chứng minh vì sao không có thứ tự ghi DB/Kafka nào an toàn, kể cả với retry. — *Ý chính: hai hệ thống độc lập; luôn có trạng thái trung gian; retry trong bộ nhớ không sống qua crash.*
2. Vì sao polling outbox theo id tăng dần có thể bỏ sót event trên PostgreSQL, và sửa thế nào? — *Ý chính: sequence cấp lúc insert, commit đảo thứ tự; xid8 + pg_snapshot_xmin; CDC đọc theo thứ tự commit.*
3. Outbox cho guarantee gì, và phần nào còn lại là trách nhiệm của consumer? — *Ý chính: at-least-once; eventId ổn định; dedup ở consumer.*
4. Kafka exactly-once có thay được outbox không? KIP-939 thay đổi gì? — *Ý chính: phạm vi EOS trong Kafka; DB ngoài phạm vi; 2PC có từ 4.1 nhưng chi phí và hỗ trợ framework.*
5. So sánh rủi ro vận hành của polling và CDC. — *Ý chính: polling: tải DB, xmin kẹt; CDC: replication slot, WAL, vận hành Connect.*
6. Có cần thứ tự toàn cục trong outbox không? — *Ý chính: consumer chỉ cần thứ tự theo aggregate; SKIP LOCKED + khoá theo aggregate là đủ.*
7. Event Sourcing liên quan gì tới outbox? — *Ý chính: event store là outbox tự nhiên vì event chính là dữ liệu được ghi; xem chương 10.*

## Nguồn tham khảo

- [PostgreSQL sequences] PostgreSQL Documentation, "Sequence Manipulation Functions". https://www.postgresql.org/docs/current/functions-sequence.html — truy cập 2026-10-08.
- [PostgreSQL info functions] PostgreSQL Documentation, "System Information Functions" (`pg_current_xact_id`, `pg_snapshot_xmin`). https://www.postgresql.org/docs/current/functions-info.html — truy cập 2026-10-08.
- [PostgreSQL replication config] PostgreSQL Documentation, "Replication" (`max_slot_wal_keep_size`). https://www.postgresql.org/docs/current/runtime-config-replication.html — truy cập 2026-10-08.
- [Dudycz, outbox ordering] Oskar Dudycz, bài về thứ tự đọc outbox trên PostgreSQL, event-driven.io. https://event-driven.io/en/ordering_in_postgres_outbox/ — truy cập 2026-10-08.
- [Debezium releases] Debezium Releases. https://debezium.io/releases/ — truy cập 2026-10-08.
- [Debezium EventRouter] Debezium, "Outbox Event Router". https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html — truy cập 2026-10-08.
- [Spring Modulith events] Spring Modulith Reference, "Working with Application Events". https://docs.spring.io/spring-modulith/reference/events.html — truy cập 2026-10-08.
- [Kafka producer configs] Apache Kafka 4.2, Producer Configs. https://kafka.apache.org/42/configuration/producer-configs/ — truy cập 2026-10-08.
- [Kafka 4.1 producer configs] Apache Kafka 4.1, Producer Configs. https://kafka.apache.org/41/configuration/producer-configs/ — truy cập 2026-10-08.
- [Kafka Streams concepts] Apache Kafka 4.2, Kafka Streams Core Concepts. https://kafka.apache.org/42/streams/core-concepts/ — truy cập 2026-10-08.
- [KIP-939] KIP-939: Support Participation in 2PC. https://cwiki.apache.org/confluence/display/KAFKA/KIP-939%3A+Support+Participation+in+2PC — truy cập 2026-10-08.
