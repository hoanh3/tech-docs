---
title: Áp dụng vào hệ thống thật — lộ trình, anti-pattern và khung quyết định
chapter: 15
status: final
updated: 2026-10-09
---

# 15. Áp dụng vào hệ thống thật — lộ trình, anti-pattern và khung quyết định

> **Tóm tắt** — Mười bốn chương trước trả lời từng câu hỏi thiết kế riêng lẻ. Chương này ghép chúng thành ba công cụ cho người phải đưa event-driven DDD vào một hệ thống đang chạy: một lộ trình từ CRUD/monolith hiện tại, một danh mục anti-pattern xuyên chương để nhận diện sớm, và một khung quyết định tổng hợp. Luận điểm (quan điểm): lộ trình an toàn nhất là modular monolith với domain event in-process trước, tách context thành service sau; đi thẳng vào microservices cộng broker khi domain còn đang được hiểu rất dễ cho ra distributed monolith, vì ranh giới sai bị đóng băng ở lớp đắt nhất để sửa.
>
> **Tiền đề** — Chương 1–14, đặc biệt [Chương 1](./01-event-centric-thinking.md), [Chương 2](./02-bounded-context-and-events.md), [Chương 7](./07-reliable-publishing-outbox.md)
>
> **Câu hỏi chương này trả lời**
> - Bắt đầu từ đâu khi hệ thống hiện tại là một monolith CRUD?
> - Những anti-pattern nào chỉ lộ ra khi nhìn cả hệ thống, và nhận diện chúng thế nào?
> - Với một quyết định cụ thể, nên tra chương nào?

## 15.1 Khái niệm & bài toán gốc

Phần lớn người đọc bộ tài liệu này không bắt đầu từ trang trắng. Họ có một monolith Spring với vài trăm bảng, một team đang giao tính năng hằng tuần, và áp lực "tách microservices" từ đâu đó. Bài toán của chương không phải "event-driven DDD lý tưởng trông như thế nào" — các chương trước đã trả lời — mà là "đi từ đây tới đó thế nào mà không dừng giao tính năng và không tạo ra thứ tệ hơn điểm xuất phát".

Thứ tệ hơn điểm xuất phát có tên: [distributed monolith](./appendix-a-glossary.md#distributed-monolith). Sam Newman mô tả nó là hệ thống gồm nhiều service nhưng các service phải được deploy cùng nhau — có toàn bộ độ phức tạp của hệ phân tán mà không có tính độc lập, lợi ích chính của microservices [Newman, O'Reilly]. Event không tự động ngăn được điều đó; [chương 1](./01-event-centric-thinking.md) đã chỉ ra temporal decoupling không phải logical decoupling. Một hệ thống mà mọi tính năng cần sửa đồng bộ ba service và ba schema event là distributed monolith có broker.

## 15.2 Cơ chế hoạt động

### 15.2.1 Lộ trình bốn giai đoạn

Lộ trình dưới đây là quan điểm của tôi, dựa trên một lập luận: **chi phí sửa ranh giới tăng theo từng lớp vật lý bạn đặt lên nó**. Ranh giới giữa hai package sửa bằng refactor trong IDE; ranh giới giữa hai module sửa bằng một pull request; ranh giới giữa hai service sửa bằng migration dữ liệu, version API và phối hợp deploy. Vì ranh giới đầu tiên gần như chắc chắn sai một phần ([chương 3](./03-eventstorming-discovery.md)), nên đặt nó ở lớp rẻ nhất trước.

**Giai đoạn 1 — Khám phá và đặt ranh giới trong code.** Chạy EventStorming Big Picture ([chương 3](./03-eventstorming-discovery.md)), vẽ context map ([chương 2](./02-bounded-context-and-events.md)). Sắp lại code monolith thành module theo bounded context. Kết quả là một [modular monolith](./appendix-a-glossary.md#modular-monolith): vẫn một đơn vị deploy, nhưng chia thành module có ranh giới tường minh, chỉ giao tiếp qua API công bố hoặc event in-process — đừng nhầm với distributed monolith. Spring Modulith hỗ trợ giai đoạn này: `ApplicationModules.of(Application.class).verify()` kiểm tra không có vòng phụ thuộc giữa module và module chỉ truy cập nhau qua API đã công bố, và `Documenter` sinh tài liệu và sơ đồ module [Spring Modulith verification]. Kiểm tra ranh giới bằng test biến context map từ hình vẽ thành ràng buộc được CI thực thi.

**Giai đoạn 2 — Domain event in-process.** Thay lời gọi trực tiếp giữa module bằng domain event dispatch trong process ([chương 5](./05-domain-event-design.md)). Bật Event Publication Registry để publication được lưu cùng transaction, và cấu hình gửi lại publication chưa hoàn tất (khi khởi động hoặc bằng job định kỳ) — mặc định không có gì tự gửi lại ([chương 7](./07-reliable-publishing-outbox.md)). Ở giai đoạn này đã có gần như mọi lợi ích về thiết kế — aggregate nhỏ, event mang ý định, handler idempotent — mà chưa có chi phí broker, schema registry, hay tracing phân tán. Nếu ranh giới sai, sửa vẫn rẻ.

**Giai đoạn 3 — Externalize có chọn lọc.** Chỉ những event cần vượt ra ngoài process mới được dịch thành integration event ([chương 6](./06-integration-events-contracts.md)) và đẩy lên Kafka (Modulith `@Externalized` hoặc outbox riêng). Consumer đầu tiên ngoài process thường là thứ có lý do tách rõ ràng: khác nhịp scale (Notification), khác team, hoặc hệ thống bên ngoài.

**Giai đoạn 4 — Tách service theo [Strangler Fig](./appendix-a-glossary.md#strangler-fig).** Một module đã có ranh giới được kiểm chứng, đã giao tiếp chỉ qua event và API công bố, được tách ra thành service. Fowler mô tả Strangler Fig là thay thế dần hệ cũ bằng cách chuyển từng phần, nhấn mạnh việc tìm "seam" và chấp nhận kiến trúc chuyển tiếp [Fowler Strangler Fig]. Với event, seam tự nhiên chính là integration event, với điều kiện event đó đã được externalize ở giai đoạn 3. Service mới dùng consumer group riêng và chạy ở chế độ shadow — ghi kết quả để so sánh nhưng tắt side effect; khi kết quả khớp, chuyển side effect sang service mới và tắt listener của module cũ trong cùng một lần release, để không có giai đoạn hai bên cùng gửi thông báo hay cùng gán tài xế.

### 15.2.2 Danh mục anti-pattern xuyên chương

Mục này bàn các anti-pattern chỉ lộ ra khi nhìn cả hệ thống. Anti-pattern của từng chương chỉ được liệt kê và trỏ về chương sở hữu ở 15.2.3.

**Passive-aggressive event.** Bên phát kỳ vọng bên nhận làm một việc cụ thể nhưng gửi dưới dạng event; Fowler gọi đây là passive-aggressive command [Fowler 2017]. Ở quy mô hệ thống, nó tạo ra những quy trình mà không service nào chịu trách nhiệm hoàn thành. Nhận diện: phép thử "nếu không ai nghe event này, có phải sự cố không" ([chương 1](./01-event-centric-thinking.md)). Sửa: command tường minh hoặc process manager ([chương 9](./09-saga-process-manager.md)).

**Pinball machine architecture.** Bernd Ruecker phổ biến hình ảnh này cho hệ thống thuần choreography, nơi event nảy qua lại giữa các service tới mức không ai giải thích được chuyện gì đã xảy ra, và ông ghi công Neal Ford và Phil Calcado cho phép ẩn dụ [Ruecker]. Thuật ngữ "event soup" cũng hay được dùng cho tình trạng tương tự, nhưng tôi không tìm được nguồn gốc chính thức của nó nên chỉ coi là cách gọi không chính thức. Nhận diện: không trả lời được "đơn này đang ở đâu" mà không hỏi nhiều team; sơ đồ luồng chỉ vẽ được bằng cách đọc code của nhiều service. Sửa: process manager cho quy trình dài; read model theo dõi tiến trình theo `correlationId` ([chương 14](./14-testing-observability.md)).

**Distributed monolith qua event.** Nhiều service, nhưng mỗi tính năng cần thay đổi đồng bộ nhiều service và nhiều schema. Nguyên nhân thường gặp là ranh giới vẽ theo danh từ thay vì theo ngôn ngữ và pivotal event ([chương 3](./03-eventstorming-discovery.md)), hoặc domain event nội bộ bị xuất bản thẳng ([chương 6](./06-integration-events-contracts.md)). Nhận diện: tỉ lệ thay đổi chạm nhiều repository; release phải phối hợp. Sửa: quay lại giai đoạn 1 cho phần đó — gộp lại thành module, sửa ranh giới, rồi tách lại.

**Shared event library.** Một thư viện `common-events` chứa class của mọi event, được mọi service import. Class là artifact nhị phân dùng chung: team cần field mới phải phát hành thư viện mới mang theo cả thay đổi của các team khác, và service kéo hai version qua dependency bắc cầu sẽ gặp xung đột classpath — nên thực tế mọi team phải nâng cùng lúc, và lớp dịch biến mất vì mọi người dùng chung class. Đây là Shared Kernel giữa các team khác nhau ([chương 2](./02-bounded-context-and-events.md)). Sửa: chia sẻ *schema* (Avro/Protobuf trong registry) chứ không chia sẻ *class*; mỗi consumer tự sinh code hoặc đọc bằng tolerant reader.

**Request–reply qua broker ở mọi nơi.** Service A gửi "câu hỏi" lên topic và chờ "câu trả lời" trên topic khác cho những truy vấn cần kết quả ngay. Đây là RPC chậm hơn, với độ trễ của hai lần đi qua broker, và khó debug hơn vì một timeout không phân biệt được request bị mất, consumer chậm hay reply bị mất. Ngoại lệ hợp lệ: tác vụ chạy dài mà bên gọi không cần chờ đồng bộ. Nhận diện: correlation id dùng để ghép request với response trong code đồng bộ đang chờ. Sửa: gọi đồng bộ cho truy vấn cần trả lời ngay; event cho "điều đã xảy ra" ([chương 1](./01-event-centric-thinking.md)).

**Event Sourcing khắp nơi.** Mọi context đều dùng ES vì "đã chọn kiến trúc ES". Chi phí versioning, GDPR và projection nhân lên ở cả những context mà lịch sử không có giá trị nghiệp vụ ([chương 10](./10-event-sourcing.md)). Sửa: chọn ES theo context.

**Eventual consistency cho dữ liệu cần nhất quán mạnh.** Tách một invariant thật qua hai context rồi phối hợp bằng event, sau đó phát hiện vi phạm không bù trừ được. Nhận diện: compensating action "không thể có" theo domain expert. Sửa: kéo invariant về một aggregate ([chương 4](./04-aggregate-consistency-boundary.md)).

### 15.2.3 Anti-pattern theo chương (chỉ dẫn)

| Anti-pattern | Chương giải thích |
|---|---|
| CRUD events (`OrderUpdated`) | [5](./05-domain-event-design.md) |
| Validate event ở consumer rồi từ chối | [1](./01-event-centric-thinking.md) |
| Conformist ngầm, ACL chỉ đổi tên | [2](./02-bounded-context-and-events.md) |
| Suy event từ schema database | [3](./03-eventstorming-discovery.md) |
| Aggregate bao policy, hot aggregate | [4](./04-aggregate-consistency-boundary.md) |
| Xuất bản thẳng domain event, PII trong integration event | [6](./06-integration-events-contracts.md) |
| Dual write, polling theo sequence | [7](./07-reliable-publishing-outbox.md) |
| Retry poison message vô hạn, `@RetryableTopic` khi cần thứ tự | [8](./08-consumer-idempotency-ordering.md) |
| Timer deadline trong bộ nhớ | [9](./09-saga-process-manager.md) |
| Stream không bao giờ đóng, PII trong event store | [10](./10-event-sourcing.md) |
| Projection không rebuild được | [11](./11-cqrs-read-models.md) |
| Logic nghiệp vụ trong stream processor | [12](./12-stream-processing-domain.md) |
| Đổi nghĩa giữ nguyên tên field | [13](./13-event-versioning.md) |
| Chỉ có metric kỹ thuật | [14](./14-testing-observability.md) |

## 15.3 Ví dụ thực tế

*Ăn Liền* nhìn lại từ đầu tới cuối, theo lộ trình 15.2.1.

**Điểm xuất phát**: một monolith Spring với bảng `orders` có 40 cột, `OrderService` 3.000 dòng gọi trực tiếp code thanh toán, bếp, điều phối và thông báo. Mỗi tính năng mới đều chạm `OrderService`.

**Giai đoạn 1**: EventStorming Big Picture tìm ra pivotal event `OrderPlaced` và `OrderPickedUp`, và ranh giới Ordering / Restaurant (module bên trong gọi là Kitchen) / Dispatch / Payment / Notification (chương 2–3). Code được sắp lại thành module, với test kiểm tra ranh giới:

```java
class ModularityTests {
    ApplicationModules modules = ApplicationModules.of(AnLienApplication.class);

    @Test
    void module_boundaries_match_the_context_map() {
        modules.verify();                       // không vòng phụ thuộc, chỉ dùng API đã công bố
    }

    @Test
    void writes_module_documentation() {
        new Documenter(modules).writeDocumentation();   // sơ đồ module sinh từ code thật
    }
}
```

**Giai đoạn 2**: `OrderService` được thay bằng aggregate `Order` nhỏ (chương 4) phát `OrderPlaced`, `OrderCancelledByCustomer`... (chương 5). Kitchen, Dispatch, Notification nghe bằng `@ApplicationModuleListener`; Event Publication Registry đảm bảo không mất event. Saga giao đơn được cài thành process manager với bảng deadline (chương 9). Toàn bộ vẫn là một deploy unit, một database.

**Giai đoạn 3**: Notification là module đầu tiên ra ngoài process, vì nó scale theo một nhịp khác (đợt khuyến mãi gửi hàng triệu thông báo) và dùng nhà cung cấp bên ngoài. Ordering công bố `ordering.order.v1` với lớp dịch (chương 6), Avro, registry ở BACKWARD_TRANSITIVE (chương 13). Notification là consumer idempotent với `@RetryableTopic` — hợp lý vì nó không cần thứ tự (chương 8).

**Giai đoạn 4**: Dispatch và Courier Tracking tách thành service vì luồng GPS có lưu lượng gấp hàng chục lần luồng đơn hàng; rebalance và khôi phục state store của Kafka Streams (chương 12) làm chậm khởi động cả monolith, nên phần này cần nhịp scale và deploy riêng. Payment chọn Event Sourcing cho ví điện tử (chương 10); các context khác giữ state-based storage. Một context mới, Customer Experience, dựng read model ghép bốn context (chương 11). Metric "đơn ở mỗi bước quá thời hạn" và truy vấn đối soát Ordering–Kitchen là alert chính (chương 14).

Điều đáng chú ý là thứ *không* xảy ra: Ordering và Restaurant vẫn chung một deploy unit sau giai đoạn 4, vì không có lý do tách — cùng team, cùng nhịp release. Tách service là phương tiện, không phải mục tiêu.

## 15.4 Trade-off & so sánh

Trục đánh đổi: **tốc độ đạt kiến trúc đích** với **rủi ro đặt sai ranh giới** và **chi phí vận hành phải gánh sớm**.

| Lộ trình | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Big-bang rewrite sang microservices + broker | Viết lại toàn bộ | Hệ cũ không thể bảo trì và domain đã rất rõ | Gần như mọi trường hợp khác: ranh giới sai bị đóng băng thành service | Rất cao ngay lập tức |
| Tách service trước, event sau | Cắt monolith theo danh từ thành service gọi nhau qua REST | Áp lực tổ chức buộc phải có service | Distributed monolith đồng bộ; chuỗi gọi dài | Cao |
| Modular monolith → event in-process → externalize → tách (đề xuất) | Ranh giới ở lớp rẻ trước, vật lý sau | Hệ thống đang chạy, domain còn đang được hiểu | Tổ chức đã tách team cứng theo service, không thể chung codebase | Tăng dần theo nhu cầu |
| Giữ nguyên CRUD | Không làm gì | Domain đơn giản, một team (chương 1) | Coupling giữa team ngày càng đắt | Thấp |

### 15.4.1 Khung quyết định tổng hợp

Bảng tra cứu: với mỗi câu hỏi thiết kế, mặc định của bộ tài liệu và điều kiện để đổi.

| Câu hỏi | Mặc định | Đổi khi | Chương |
|---|---|---|---|
| Có nên event-driven không? | Không; giữ gọi trực tiếp và CRUD | Có nhiều bên phản ứng độc lập hoặc team tách nhau | 1 |
| Ai sở hữu schema event? | Upstream: Open Host Service + Published Language | Một consumer, hai team ngồi cạnh nhau: Partnership | 2 |
| Tìm event thế nào? | EventStorming Big Picture → Process Modelling | Cần đặc tả để chia việc: Event Modeling | 3 |
| Ranh giới aggregate? | Nhỏ, một command một aggregate | Xung đột đo được thấp và UX không chịu trễ: gộp | 4 |
| Set validation? | Unique constraint nếu cùng DB; aggregate-per-value | Quy trình nhiều bước, giá trị khan hiếm: reservation | 4 |
| Event bên trong context? | Theo quyết định nghiệp vụ, dispatch sau commit | Cập nhật phụ phải nhất quán cùng DB: đồng bộ trong transaction | 5 |
| Event ra ngoài context? | Lớp dịch, ECST, Avro, CloudEvents binary, topic theo aggregate | Dữ liệu nhạy cảm/lớn: Event Notification (thin event, consumer gọi lại nguồn) | 6 |
| Phát tin cậy? | Modulith registry hoặc polling outbox với `xid8` | Thông lượng cao, đã có Connect: Debezium | 7 |
| Consumer? | Inbox + version check, blocking retry ngắn, DLT | Không cần thứ tự: `@RetryableTopic` | 8 |
| Quy trình nhiều bước? | Choreography nếu 2–3 bước không deadline | Deadline hoặc nhiều bước bù trừ: process manager | 9 |
| Lưu trữ? | State-based + outbox | Lịch sử là yêu cầu nghiệp vụ: Event Sourcing | 10 |
| Đọc? | Cùng DB, query không qua aggregate | Tải đọc lớn, màn hình xuyên context: projection bất đồng bộ | 11 |
| Luồng đo đạc? | Kafka Streams phát hiện, aggregate quyết định | Lưu lượng nhỏ: consumer thường | 12 |
| Thay đổi schema? | FULL_TRANSITIVE cho integration event, thêm field có default mang nghĩa "không biết", đổi nghĩa thì đổi tên | Mọi consumer cùng tổ chức, deploy phối hợp: BACKWARD_TRANSITIVE | 13 |
| Kiểm thử, quan sát? | Test aggregate/projection nhiều nhất; correlation id từ ngày đầu; metric "quá thời hạn" | Hệ thống chủ yếu là batch: metric theo job thay cho metric theo đơn | 14 |

**Khuyến nghị**: lộ trình bốn giai đoạn, với quyền dừng ở bất kỳ giai đoạn nào khi lợi ích của giai đoạn tiếp theo không rõ. Phía ngược lại có lập luận chính đáng: ở tổ chức đã chia team cứng theo service và không thể chung codebase, modular monolith là bất khả thi về mặt tổ chức, và khi đó nên bắt đầu ở giai đoạn 3 với lớp dịch và outbox nghiêm ngặt ngay từ đầu. Điều sẽ làm tôi đổi ý: khi domain đã được hiểu rất rõ (hệ thứ hai cùng loại mà team đã từng xây), đặt ranh giới vật lý sớm ít rủi ro hơn nhiều.

## 15.5 Best practices

- **Đặt ranh giới ở lớp rẻ nhất trước (package → module → service)** → vì ranh giới đầu tiên thường sai một phần, và chi phí sửa tăng theo mỗi lớp vật lý → không áp dụng khi ràng buộc pháp lý hoặc tổ chức buộc tách vật lý ngay.
- **Kiểm tra ranh giới module bằng test trong CI** → vì context map trên giấy bị vi phạm dần mà không ai thấy → không áp dụng nếu ranh giới đã là ranh giới process.
- **Externalize từng event có lý do, không externalize mặc định** → vì mỗi integration event là hợp đồng phải duy trì → không áp dụng cho hệ thống mà mọi context đã là service riêng.
- **Tách service khi có lý do đo được (nhịp scale, team, công nghệ), không vì "kiến trúc đích"** → vì tách là phương tiện; mỗi service thêm chi phí vận hành → không áp dụng khi yêu cầu pháp lý (ví dụ cô lập dữ liệu thanh toán theo PCI DSS) buộc phải tách dù chưa có số đo.
- **Rà danh mục anti-pattern 15.2.2 ở mỗi lần review kiến trúc** → vì các anti-pattern xuyên chương chỉ lộ ra khi nhìn cả hệ thống → không cần ở hệ thống chỉ có một module hoặc chưa giao tiếp bằng event; khi đó chỉ cần rà mục distributed monolith.

## 15.6 Lỗi thường gặp trong production

**Dự án "tách microservices" kéo dài vô hạn.** Triệu chứng: sau một năm, monolith vẫn còn, ba service mới phụ thuộc chặt vào nó, tốc độ giao tính năng giảm. Nguyên nhân và khắc phục: xem distributed monolith ở 15.2.2. Phát hiện: số lời gọi từ service mới vào monolith; tỉ lệ thay đổi chạm cả hai.

**Thay đổi nhỏ cần release phối hợp năm service.** Triệu chứng: lịch release chung; "release train". Nguyên nhân và khắc phục: xem shared event library và distributed monolith ở 15.2.2. Phát hiện: dependency graph giữa repository; số service đổi cùng một ngày.

**Không ai giải thích được một sự cố.** Triệu chứng: postmortem kết luận "chuỗi event phức tạp dẫn tới trạng thái không mong muốn". Nguyên nhân và khắc phục: xem pinball machine ở 15.2.2. Phát hiện: tỉ lệ postmortem phải ghép log của từ ba service trở lên mới dựng lại được luồng; số event không có `causationId`.

**Chi phí vận hành vượt lợi ích.** Triệu chứng: team dành phần lớn thời gian cho Kafka, registry, DLQ, tracing, ít thời gian cho tính năng. Nguyên nhân gốc: đi thẳng vào giai đoạn 4 cho một hệ thống không cần. Phát hiện: tỉ lệ thời gian của team cho hạ tầng. Khắc phục: đánh giá lại theo tiêu chí ở chương 1; gộp lại những service không có lý do tách.

## 15.7 Câu hỏi Senior/Architect

1. Vì sao bạn khuyên bắt đầu bằng modular monolith thay vì microservices? Khi nào lời khuyên này sai? — *Ý chính: chi phí sửa ranh giới theo lớp vật lý; ranh giới đầu tiên thường sai; tổ chức đã tách cứng.*
2. Nhận diện một distributed monolith qua những tín hiệu nào? — *Ý chính: release phối hợp; thay đổi chạm nhiều repository; chuỗi gọi đồng bộ; shared library.*
3. Pinball machine architecture khác choreography lành mạnh ở đâu? — *Ý chính: độ dài và nhánh của luồng; trạng thái quy trình ngầm; câu hỏi "đơn ở đâu".*
4. Vì sao chia sẻ schema thì được mà chia sẻ class event thì không? — *Ý chính: schema có quy tắc tương thích và registry; class buộc nâng cấp đồng loạt; mất lớp dịch.*
5. Bạn chọn module nào để tách ra service đầu tiên, theo tiêu chí gì? — *Ý chính: nhịp scale khác, team khác, ranh giới đã kiểm chứng, ít phụ thuộc ngược.*
6. Strangler Fig áp dụng với event thế nào? — *Ý chính: integration event là seam; service mới nghe cùng topic; chạy song song rồi tắt module cũ.*
7. Với mỗi dòng của khung quyết định 15.4.1, điều gì khiến bạn chọn khác mặc định cho hệ thống của mình? — *Ý chính: đây là câu hỏi mở để người đọc tự áp vào bối cảnh.*

## Nguồn tham khảo

- [Newman, O'Reilly] Sam Newman, phỏng vấn "Sam Newman on moving from monolith systems to microservices", O'Reilly (khái niệm distributed monolith; xem thêm *Monolith to Microservices*, 2019 và *Building Microservices*, 2nd ed., 2021). https://oreilly.com/content/sam-newman-on-moving-from-monolith-systems-to-microservices — truy cập 2026-10-08.
- [Spring Modulith verification] Spring Modulith Reference, "Verifying Application Module Structure". https://docs.spring.io/spring-modulith/reference/verification.html — truy cập 2026-10-08.
- [Fowler Strangler Fig] Martin Fowler, "Strangler Fig", bản viết lại 22/08/2024. https://martinfowler.com/bliki/StranglerFigApplication.html — truy cập 2026-10-08.
- [Fowler 2017] Martin Fowler, "What do you mean by 'Event-Driven'?", 2017. https://martinfowler.com/articles/201701-event-driven.html — truy cập 2026-10-08.
- [Ruecker] Bernd Ruecker, về "pinball machine architecture", 20/04/2020. https://twitter.com/berndruecker/status/1252225715035975682 — truy cập 2026-10-08.
