---
title: Event Sourcing — sự kiện làm nguồn sự thật
chapter: 10
status: final
updated: 2026-10-09
---

# 10. Event Sourcing — sự kiện làm nguồn sự thật

> **Tóm tắt** — Event Sourcing đảo vai trò của event: thay vì là thông báo *về* một thay đổi trạng thái, chuỗi event *chính là* trạng thái. Đổi lại bạn có lịch sử đầy đủ, audit tự nhiên và khả năng trả lời câu hỏi về quá khứ; bạn trả bằng versioning vĩnh viễn, bài toán xoá dữ liệu cá nhân, và một cách đọc dữ liệu khác hẳn. Chương này đi qua cơ chế của event store, snapshot, thiết kế stream, Dynamic Consistency Boundary và GDPR. Luận điểm: Event Sourcing là lựa chọn lưu trữ cho từng aggregate hoặc context có nhu cầu thật, không phải kiến trúc cho toàn hệ thống.
>
> **Tiền đề** — [Chương 4](./04-aggregate-consistency-boundary.md), [Chương 5](./05-domain-event-design.md)
>
> **Câu hỏi chương này trả lời**
> - Event store hoạt động thế nào, và optimistic concurrency trên stream khác gì `@Version`?
> - Khi nào cần snapshot, và khi nào nên thiết kế lại stream thay vì snapshot?
> - DCB giải bài toán gì mà aggregate không giải được?
> - Làm sao xoá dữ liệu cá nhân khỏi một log bất biến?

## 10.1 Khái niệm & bài toán gốc

Ở các chương trước, aggregate được lưu theo trạng thái: một dòng trong bảng `orders`, và event là thứ được phát ra *bên cạnh* việc lưu (chương 5, 7). Mô hình này có một nhược điểm cấu trúc: nguồn sự thật là trạng thái hiện tại, còn event là bản sao tạm. Với outbox, event được ghi cùng transaction nhưng bị xoá sau khi relay; một thay đổi trạng thái không phát event (bug, `UPDATE` tay) không để lại dấu vết nào, và không gì phát hiện được. Những câu hỏi như "giá đơn này đã thay đổi những lần nào, do ai, theo thứ tự nào" chỉ trả lời được nếu ai đó đã nhớ ghi audit log riêng.

[Event Sourcing](./appendix-a-glossary.md#event-sourcing) (ES) giải bài toán đó bằng cách bỏ hẳn bảng trạng thái: aggregate được lưu như một chuỗi event append-only, và trạng thái hiện tại là kết quả của việc áp lần lượt các event đó. Không còn hai thứ để lệch nhau.

Cần tách ES khỏi event-driven architecture ngay từ đầu, vì hai thứ thường bị nhầm. ES là quyết định *persistence* bên trong một context; nó không đòi hỏi broker, không đòi hỏi event được phát ra ngoài. Ngược lại, một hệ thống có thể hoàn toàn event-driven với mọi context lưu theo trạng thái và dùng outbox. Event lưu trong event store là domain event *riêng tư* của context; cái đi ra ngoài vẫn là integration event qua lớp dịch ([chương 6](./06-integration-events-contracts.md)).

Ba chủ đề các chương trước đã nhắc được giải ở đây: Dynamic Consistency Boundary ([chương 4](./04-aggregate-consistency-boundary.md)), event store như outbox tự nhiên ([chương 7](./07-reliable-publishing-outbox.md)), và xoá dữ liệu cá nhân ([chương 6](./06-integration-events-contracts.md)).

Cái giá của ES cần được nói rõ từ đầu. Với bảng trạng thái, đổi schema là một migration chạy một lần. Với ES, mọi dạng event từng được ghi phải còn đọc được bởi code `apply()` mãi mãi, hoặc phải viết lại log ([chương 13](./13-event-versioning.md)). Và bạn không thể `SELECT ... WHERE balance > X` trên event store: mọi truy vấn ngoài "tải một stream" đều cần projection, kèm độ trễ eventual consistency ([chương 11](./11-cqrs-read-models.md)).

## 10.2 Cơ chế hoạt động

### 10.2.1 Event store: stream, append, expected version

Một [event store](./appendix-a-glossary.md#event-store) tối thiểu cung cấp hai thao tác. **Đọc stream**: lấy mọi event của một [stream](./appendix-a-glossary.md#stream) (thường là một aggregate instance) theo thứ tự. **Append có điều kiện**: thêm event vào cuối stream *chỉ khi* stream đang ở version mà bên ghi kỳ vọng. Điều kiện đó là optimistic concurrency ở mức stream: hai command cùng đọc stream ở version 7, cùng quyết định, cùng append với expected version 7 — chỉ một bên thành công, bên kia nhận lỗi xung đột và phải đọc lại.

Về bản chất, đây là cùng cơ chế với `@Version` của JPA ở [chương 4](./04-aggregate-consistency-boundary.md), chỉ khác ở chỗ được kiểm tra trên độ dài stream thay vì trên một cột. Ranh giới aggregate vẫn là ranh giới concurrency.

### 10.2.2 Rehydrate và snapshot

Để xử lý command, aggregate được [rehydrate](./appendix-a-glossary.md#rehydrate): đọc stream và áp từng event để dựng trạng thái (thao tác này hay được gọi là fold). Chi phí rehydrate tỉ lệ với độ dài stream. Với stream ngắn (đơn hàng sống vài chục event), chi phí không đáng kể. Với stream dài (tài khoản ví sống nhiều năm), nó trở thành vấn đề.

[Snapshot](./appendix-a-glossary.md#snapshot) lưu trạng thái đã fold tại một version; rehydrate bắt đầu từ snapshot và chỉ áp các event sau đó. Không có ngưỡng chung cho "khi nào cần snapshot": Axon Framework 5 cung cấp các policy như sau N event hoặc khi thời gian sourcing vượt một ngưỡng, và khuyên đo số event thực tế phải tải cho mỗi command thay vì đoán [Axon snapshotting]. Snapshot có giá của nó: nó là một dạng dữ liệu dẫn xuất phải version theo cấu trúc aggregate, nên mỗi lần đổi cấu trúc aggregate, snapshot cũ phải bị bỏ hoặc chuyển đổi.

Trước khi snapshot, nên hỏi liệu stream có quá dài vì mô hình sai không. Oskar Dudycz khuyên xem lại thiết kế stream trước, snapshot sau [Kurrent, snapshots]. Kỹ thuật thiết kế điển hình là **closing the books**, mượn từ kế toán: kết thúc một kỳ bằng event tổng kết mang trạng thái chuyển sang, và mở stream mới cho kỳ sau — ví dụ mỗi ca làm việc của nhà hàng là một stream, mở bằng số dư đầu ca và đóng bằng `ShiftClosed` [Dudycz, closing the books]. Kỹ thuật này phổ biến trong cộng đồng event sourcing, nhưng tôi không xác định được ai là người đầu tiên đặt tên cho nó.

### 10.2.3 Thứ tự toàn cục và vấn đề trên PostgreSQL

Projection ([chương 11](./11-cqrs-read-models.md)) thường cần đọc *mọi* event của store theo một thứ tự toàn cục và lưu vị trí đã đọc. Nếu tự làm event store trên PostgreSQL với cột `global_position` lấy từ sequence, bạn gặp đúng bẫy đã mô tả ở [chương 7](./07-reliable-publishing-outbox.md): giá trị được cấp lúc insert, transaction commit đảo thứ tự, và projection đọc theo vị trí có thể bỏ sót event. Marten (thư viện .NET trên PostgreSQL) xử lý bằng một "high water mark" — vị trí cao nhất mà mọi event tới đó đã chắc chắn hiển thị — và phân biệt khoảng trống tạm thời với khoảng trống "chết" do rollback, bỏ qua khoảng trống chết khi không còn transaction nào có thể lấp nó [Marten async daemon]. Cách dùng `xid8` ở chương 7 áp dụng được cho event store tự làm, với một chi tiết: projection lưu checkpoint là cặp `(txid, global_position)` và chỉ đọc dòng có `txid < pg_snapshot_xmin(pg_current_snapshot())`.

### 10.2.4 Event store là outbox tự nhiên

Khi event là dữ liệu được lưu, không còn dual write giữa "trạng thái" và "event": append vào event store là thao tác ghi duy nhất — miễn là command không ghi thêm vào hệ lưu trữ thứ hai; event store chuyên dụng cộng một bảng PostgreSQL trong cùng command lại là dual write. Phát event ra ngoài trở thành việc đọc event store theo thứ tự (subscription — bộ đọc liên tục và lưu vị trí đã đọc) và dịch sang integration event — cùng hình dạng với relay của outbox, cùng guarantee at-least-once. Đây là lý do ES và outbox giải cùng một bài toán ở chương 7 từ hai hướng.

### 10.2.5 Dynamic Consistency Boundary

Aggregate-per-stream có một giới hạn mà chương 4 đã chạm tới: một quyết định đôi khi cần dữ liệu từ nhiều "thực thể", và aggregate buộc bạn phải chọn trước ranh giới nào là ranh giới nhất quán. Ví dụ voucher: quy tắc "mỗi khách chỉ dùng voucher X một lần, và voucher X có tối đa 1000 lượt" chạm cả "khách" lẫn "voucher".

[Dynamic Consistency Boundary](./appendix-a-glossary.md#dynamic-consistency-boundary) (DCB) bắt nguồn từ bài viết "I am here to kill the aggregate" của Sara Pellegrini (04/2023) và được phát triển thành một spec cộng đồng tại dcb.events [DCB articles]. Spec mô tả tập tính năng tối thiểu mà một event store phải có để tương thích DCB: event mang **tag** (ví dụ `customer:42`, `voucher:TET2027`) để một event có thể thuộc nhiều thực thể; **đọc** bằng query theo loại event và/hoặc tag; và **append** kèm một *append condition* gồm một query `failIfEventsMatch` và một vị trí `after` tuỳ chọn — append thất bại nếu từ sau vị trí đó đã có event khớp query [DCB spec]. Nói cách khác, optimistic concurrency không còn kiểm tra trên version của *một stream cố định*, mà trên *kết quả của chính query đã dùng để quyết định*.

Với ví dụ voucher, query là: loại `VoucherRedeemed` với tag `voucher:TET2027`. Kết quả vừa cho tổng số lượt đã dùng, vừa cho biết khách 42 đã dùng chưa (mỗi event mang cả tag `customer:42`). Quyết định append `VoucherRedeemed` với điều kiện "không có event nào khớp query đó sau vị trí tôi đã đọc". Lưu ý mọi lượt dùng `TET2027` vẫn xung đột với nhau, giống hệt một aggregate theo voucher; cái DCB bỏ được là việc dựng và duy trì aggregate phụ `VoucherRedemption` như chương 4, chứ không phải contention.

Trạng thái hệ sinh thái tính đến 10/2026: spec tại dcb.events không có số phiên bản và là một spec cộng đồng đang phát triển, chưa phải chuẩn [DCB spec]. Danh sách triển khai tương thích được liệt kê gồm Axon Server, EventSourcingDB, UmaDB và một số store khác; về thư viện Java có Axon Framework 5 [DCB libraries]. Axon Framework 5 GA vào cuối năm 2025 với hỗ trợ DCB (hai nguồn của AxonIQ ghi ngày khác nhau, tháng 10 và tháng 11) [Axon 5 release].

Các phê bình đáng nghe: tag quá rộng (chạm một nửa lượng ghi) biến store thành một stream khổng lồ với contention tương ứng; mọi handler phải theo vòng đọc–quyết định–append–retry một cách kỷ luật; và DCB không giải bài toán phân tán — ranh giới vắt qua nhiều node lại thành transaction phân tán [denbeke DCB].

### 10.2.6 Xoá dữ liệu cá nhân khỏi log bất biến

Điều 17 của GDPR cho chủ thể dữ liệu quyền yêu cầu xoá dữ liệu cá nhân trong một số trường hợp, như khi dữ liệu không còn cần thiết hoặc khi rút lại sự đồng ý [GDPR Art. 17]. Event store bất biến xung đột trực tiếp với yêu cầu đó. Có hai kỹ thuật chính, đều được Mathias Verraes mô tả:

- **[Crypto-shredding](./appendix-a-glossary.md#crypto-shredding)**: mã hoá dữ liệu cá nhân trong event bằng một khoá riêng cho mỗi chủ thể; khi cần xoá, huỷ khoá [Verraes, throw away the key].
- **Forgettable Payloads**: không đưa dữ liệu cá nhân vào event; event chỉ mang tham chiếu tới một kho riêng có thể xoá được [Verraes, forgettable payloads].

Điều quan trọng về mặt pháp lý: tôi không tìm thấy cơ quan quản lý nào xác nhận rõ ràng rằng crypto-shredding đủ để coi là "xoá" đối với event store. Ngay dưới bài viết của Verraes có ý kiến rằng dữ liệu đã mã hoá vẫn là dữ liệu cá nhân [Verraes, throw away the key]. Theo các bản tóm tắt, hướng dẫn 02/2025 của EDPB về blockchain có vẻ chấp nhận hướng làm dữ liệu không còn nhận diện được (xoá dữ liệu ngoài chuỗi, huỷ khoá) — nhưng tôi chưa đối chiếu được văn bản gốc, và đó là bối cảnh blockchain, không phải event store [EDPB 02/2025]. Vì vậy Forgettable Payloads là lựa chọn an toàn hơn về pháp lý, và mọi thiết kế nên được tư vấn pháp lý.

Xoá còn phải phủ mọi bản sao ngoài event store: read model (rebuild hoặc xoá theo `customerId`), integration event đã phát lên topic (không đưa PII lên topic, hoặc giới hạn retention — [chương 6](./06-integration-events-contracts.md)), và backup. Forgettable Payloads chỉ giải phần event store.

## 10.3 Ví dụ thực tế

Bối cảnh: Payment context của *Ăn Liền* chọn ES cho ví điện tử của khách. Ví là phần Payment mà *Ăn Liền* tự xây — khác với tích hợp cổng thanh toán, phần generic dùng dịch vụ sẵn có ở [chương 2](./02-bounded-context-and-events.md) — vì đây là nơi audit và câu hỏi về quá khứ ("số dư lúc 14:00 hôm qua là bao nhiêu, vì sao") là yêu cầu thật. Các context khác giữ state-based storage. Event store tự làm trên PostgreSQL vì team đã vận hành PostgreSQL.

```sql
CREATE TABLE events (
    global_position bigserial   PRIMARY KEY,
    stream_id       varchar(128) NOT NULL,           -- wallet-<customerId>-<yyyyMM> (closing the books theo tháng)
    stream_version  int         NOT NULL,
    event_id        uuid        NOT NULL UNIQUE,
    event_type      varchar(128) NOT NULL,
    payload         jsonb       NOT NULL,            -- KHÔNG chứa PII; chỉ customerId
    metadata        jsonb       NOT NULL,
    txid            xid8        NOT NULL DEFAULT pg_current_xact_id(),
    UNIQUE (stream_id, stream_version)               -- đây chính là optimistic concurrency
);
```

Ràng buộc `UNIQUE (stream_id, stream_version)` làm toàn bộ việc kiểm tra expected version: hai bên cùng append version 8 thì một bên vi phạm ràng buộc.

```java
public sealed interface WalletEvent permits WalletCredited, WalletDebited, MonthClosed {}

public final class Wallet {
    private final UUID customerId;
    private long balanceVnd;
    private int version;                               // = số event đã áp

    public static Wallet rehydrate(UUID customerId, OpeningBalance opening, List<WalletEvent> events) {
        var w = new Wallet(customerId, opening.balanceVnd());
        events.forEach(w::apply);
        return w;
    }

    public List<WalletEvent> pay(UUID orderId, long amountVnd, Instant now) {
        if (amountVnd > balanceVnd) {
            throw new InsufficientBalance(customerId, balanceVnd, amountVnd);  // command bị từ chối
        }
        return List.of(new WalletDebited(customerId, orderId, amountVnd, now));
    }

    private void apply(WalletEvent e) {
        switch (e) {
            case WalletCredited c -> balanceVnd += c.amountVnd();
            case WalletDebited d  -> balanceVnd -= d.amountVnd();
            case MonthClosed m    -> { /* chỉ xuất hiện cuối stream tháng; không đổi số dư */ }
        }
        version++;
    }

    int version() { return version; }
}

@Service
class PayWithWallet {
    @Transactional
    public void handle(PayCommand cmd) {
        var stream = streams.currentMonth(cmd.customerId());          // wallet-42-202610
        var wallet = Wallet.rehydrate(cmd.customerId(), stream.opening(), stream.events());
        var newEvents = wallet.pay(cmd.orderId(), cmd.amountVnd(), clock.instant());
        // append với expected version = wallet.version(); vi phạm UNIQUE -> ConcurrencyConflict,
        // tầng gọi retry toàn bộ: đọc lại, quyết định lại.
        eventStore.append(stream.id(), wallet.version(), newEvents);
    }
}
```

Quyết định "closing the books theo tháng" giữ mỗi stream ở mức vài trăm event cho khách dùng nhiều nhất, nên không cần snapshot. Event `MonthClosed` mang số dư cuối tháng và là `OpeningBalance` của stream tháng sau. Cơ chế đóng kỳ: một job lúc chuyển tháng append `MonthClosed` vào stream cũ với expected version — nếu một command ghi chen vào, job nhận xung đột và thử lại. Command nào tìm stream tháng mới mà chưa có opening thì tự đóng sổ tháng trước trước (idempotent nhờ ràng buộc UNIQUE), rồi mới ghi.

Câu hỏi "số dư lúc 14:00 hôm qua" được trả lời bằng cách rehydrate stream tháng tương ứng tới thời điểm đó. Một ví state-based có bảng giao dịch cũng trả lời được câu này, nhưng khi đó số dư và bảng giao dịch là hai thứ có thể lệch nhau nếu một đường ghi quên cập nhật cả hai. Với ES, số dư *được tính từ* event, nên không có đường ghi thứ hai để lệch.

## 10.4 Trade-off & so sánh

Trục đánh đổi: **khả năng audit và truy vấn quá khứ** với **chi phí versioning, xoá dữ liệu và độ phức tạp đọc** (maintainability), và **linh hoạt của consistency boundary** với **contention**.

| Phương án lưu trữ | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| State-based + outbox | Bảng trạng thái, event phát kèm | Phần lớn context; truy vấn trạng thái hiện tại là chính | Cần lịch sử đầy đủ, temporal query, audit chặt | Thấp–trung bình |
| ES, aggregate-per-stream | Stream theo aggregate, expected version | Audit, tài chính, quy trình có lịch sử là nghiệp vụ | Domain chưa ổn định (event là hợp đồng vĩnh viễn); nhiều PII; team chưa quen | Trung bình–cao: versioning, projection |
| ES + DCB | Query theo tag, append condition | Quy tắc vắt qua nhiều thực thể, không muốn dựng aggregate phụ | Tag rộng gây contention; hệ sinh thái còn non; cần store hỗ trợ | Cao, còn ít kinh nghiệm vận hành công khai |

| Event store | Khi nào thắng | Khi nào thua |
|---|---|---|
| Tự làm trên PostgreSQL | Đã vận hành PostgreSQL; quy mô vừa; muốn cùng transaction với dữ liệu khác | Phải tự giải thứ tự toàn cục, subscription, snapshot |
| Store chuyên dụng (KurrentDB, Axon Server, EventSourcingDB...) | Subscription, projection, quản lý stream sẵn có | Thêm một hệ thống phải vận hành; license (xem phụ lục C) |

**Khuyến nghị**: dùng ES cho context nơi lịch sử là yêu cầu nghiệp vụ (ví, sổ cái, quy trình pháp lý), không dùng làm mặc định. Với Java/PostgreSQL, tự làm event store đơn giản như ví dụ là điểm xuất phát hợp lý; chuyển sang store chuyên dụng khi nhu cầu subscription và projection vượt khả năng tự duy trì. DCB đáng thử nghiệm ở những context có quy tắc vắt qua nhiều thực thể, nhưng tôi chưa coi nó là lựa chọn mặc định cho production khi kinh nghiệm vận hành công khai còn mỏng. Điều sẽ làm tôi đổi ý về DCB: thêm vài báo cáo vận hành công khai ở quy mô lớn trên store mà team bạn có thể vận hành.

## 10.5 Best practices

- **Chọn ES theo context, dựa trên nhu cầu lịch sử thật** → vì mỗi event lưu trữ là hợp đồng vĩnh viễn với chính tương lai của bạn (chương 13) → không áp dụng khi cả hệ thống là một sổ cái, khi đó ES gần như là mô hình tự nhiên.
- **Không đưa PII vào event; dùng Forgettable Payloads** → vì xoá khỏi log bất biến rất khó và crypto-shredding chưa được cơ quan quản lý xác nhận → không áp dụng khi luật yêu cầu giữ dữ liệu, lúc đó ghi rõ cơ sở pháp lý.
- **Thiết kế stream ngắn (closing the books) trước khi nghĩ tới snapshot** → vì snapshot là dữ liệu dẫn xuất phải version, còn stream ngắn loại bỏ nhu cầu đó → không áp dụng khi nghiệp vụ không có ranh giới kỳ tự nhiên.
- **Dùng unique `(stream_id, stream_version)` cho optimistic concurrency** → vì database đảm bảo nó nguyên tử mà không cần lock tường minh → luôn áp dụng với event store tự làm.
- **Giải thứ tự toàn cục (xid8 hoặc high water mark) trước khi viết projection đầu tiên** → vì projection đọc theo vị trí sẽ bỏ sót event một cách im lặng → không áp dụng với store chuyên dụng đã giải sẵn.

## 10.6 Lỗi thường gặp trong production

**Projection thiếu event lẻ tẻ.** Triệu chứng: số dư trên read model lệch vài giao dịch so với rehydrate trực tiếp. Nguyên nhân gốc: đọc theo `global_position` từ sequence, transaction commit đảo thứ tự. Phát hiện: job đối soát rehydrate ngẫu nhiên một số stream và so với read model. Khắc phục: xid8 hoặc high water mark (10.2.3), rebuild projection.

**Command chậm dần theo thời gian.** Triệu chứng: p99 của thao tác trên ví tăng đều theo tháng. Nguyên nhân gốc: stream không bao giờ đóng, rehydrate ngày càng dài. Phát hiện: metric số event tải cho mỗi command. Khắc phục: closing the books; snapshot nếu không có ranh giới kỳ.

**Không thể deploy vì snapshot cũ.** Triệu chứng: sau khi thêm field vào aggregate, rehydrate từ snapshot ném lỗi deserialize. Nguyên nhân gốc: snapshot là dữ liệu dẫn xuất nhưng được đối xử như dữ liệu gốc. Phát hiện: lỗi đọc snapshot sau deploy. Khắc phục: version snapshot theo version cấu trúc aggregate; snapshot lệch version thì bỏ và rehydrate từ đầu.

**Yêu cầu xoá dữ liệu không thực hiện được.** Triệu chứng: bộ phận pháp lý không thể xác nhận đã xoá dữ liệu của khách. Nguyên nhân gốc: số điện thoại, địa chỉ nằm trong payload event. Phát hiện: quét schema event tìm field PII. Khắc phục: chuyển PII sang kho riêng có thể xoá; với event đã lưu, cần một đợt migration copy-and-transform (chương 13) có tư vấn pháp lý.

## 10.7 Câu hỏi Senior/Architect

1. Event Sourcing và event-driven architecture khác nhau thế nào? Cho ví dụ dùng cái này không có cái kia. — *Ý chính: persistence vs tích hợp; ES trong một context không phát ra ngoài; EDA với state + outbox.*
2. Expected version trong event store giống và khác `@Version` của JPA ở đâu? — *Ý chính: cùng optimistic concurrency; kiểm tra trên độ dài stream; ranh giới aggregate vẫn là ranh giới concurrency.*
3. Khi stream dài, bạn chọn snapshot hay closing the books? — *Ý chính: snapshot là dữ liệu dẫn xuất phải version; closing the books sửa mô hình; ranh giới kỳ tự nhiên.*
4. DCB giải bài toán gì mà aggregate-per-stream không giải được, và cái giá là gì? — *Ý chính: quy tắc vắt nhiều thực thể; append condition theo query; contention với tag rộng; hệ sinh thái non.*
5. Crypto-shredding có đủ để tuân thủ quyền xoá dữ liệu không? — *Ý chính: chưa có xác nhận của cơ quan quản lý; dữ liệu mã hoá vẫn là dữ liệu cá nhân; Forgettable Payloads; tư vấn pháp lý.*
6. Vì sao event store là "outbox tự nhiên"? — *Ý chính: một lần ghi duy nhất; subscription theo thứ tự; vẫn at-least-once.*
7. Bạn thuyết phục một team *không* dùng ES cho mọi service thế nào? — *Ý chính: chi phí versioning vĩnh viễn; GDPR; độ phức tạp đọc; chọn theo context.*

## Nguồn tham khảo

- [Axon snapshotting] AxonIQ, Axon Framework 5.2 Reference, "Snapshotting". https://docs.axoniq.io/axon-framework-reference/5.2/tuning/snapshotting/ — truy cập 2026-10-08.
- [Kurrent, snapshots] Oskar Dudycz, "Snapshots in Event Sourcing", Kurrent blog, 2021. https://kurrentdb.kurrent.io/blog/snapshots-in-event-sourcing — truy cập 2026-10-08.
- [Dudycz, closing the books] Oskar Dudycz, "Closing the books in practice". https://event-driven.io/en/closing_the_books_in_practice/ — truy cập 2026-10-08.
- [Marten async daemon] Marten, "Async Daemon" (high water mark). https://martendb.io/events/projections/async-daemon.html — truy cập 2026-10-08.
- [DCB spec] Dynamic Consistency Boundary, Specification. https://dcb.events/specification/ — truy cập 2026-10-08.
- [DCB articles] dcb.events, Articles (gồm Sara Pellegrini, "I am here to kill the aggregate", 04/2023). https://dcb.events/resources/articles/ — truy cập 2026-10-08.
- [DCB libraries] dcb.events, Libraries & event stores. https://dcb.events/resources/libraries/ — truy cập 2026-10-08.
- [Axon 5 release] AxonIQ Forum, "Axon Framework release 5.0.0". https://discuss.axoniq.io/t/axon-framework-release-5-0-0/6511 — truy cập 2026-10-08.
- [denbeke DCB] Mathias Beke, bài phân tích về DCB. https://denbeke.be/blog/?p=2376 — truy cập 2026-10-08.
- [GDPR Art. 17] GDPR Article 17, "Right to erasure". https://gdpr-info.eu/art-17-gdpr/ (văn bản chính thức: https://eur-lex.europa.eu/eli/reg/2016/679/oj) — truy cập 2026-10-08.
- [Verraes, throw away the key] Mathias Verraes, "Eventsourcing Patterns: Crypto-Shredding", 2019. https://verraes.net/2019/05/eventsourcing-patterns-throw-away-the-key/ — truy cập 2026-10-08.
- [Verraes, forgettable payloads] Mathias Verraes, "Eventsourcing Patterns: Forgettable Payloads", 2019. https://verraes.net/2019/05/eventsourcing-patterns-forgettable-payloads/ — truy cập 2026-10-08.
- [EDPB 02/2025] EDPB, Guidelines 02/2025 on processing of personal data through blockchain technologies. https://www.edpb.europa.eu/documents/guideline/guidelines-022025-on-processing-of-personal-data-through-blockchain_en — truy cập 2026-10-08.
