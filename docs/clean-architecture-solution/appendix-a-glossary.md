---
title: "Phụ lục A — Thuật ngữ"
status: final
updated: 2026-10-11
---

# Phụ lục A. Thuật ngữ

Thuật ngữ giữ nguyên tiếng Anh, sắp theo thứ tự chữ cái. Mỗi mục gồm định nghĩa ngắn, chương giải thích chính, và khái niệm dễ nhầm.

## abstractness

A = Na / Nc — tỷ lệ abstract class/interface trên tổng số class của component.

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: abstraction (khái niệm thiết kế chung)

## adapter

Code chuyển đổi giữa giao thức của lõi và một công nghệ cụ thể (HTTP, JPA, Kafka, SDK cổng thanh toán).

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: Adapter pattern GoF (cùng ý tưởng, nhưng ở đây là vai trò kiến trúc)

## ADR

Bản ghi ngắn một quyết định kiến trúc: Title, Status, Context, Decision, Consequences (Nygard, 2011).

- **Giải thích chính**: [chương 13](./13-how-much-architecture.md)
- **Dễ nhầm với**: tài liệu thiết kế dài

## aggregate

Cụm object được coi là một đơn vị nhất quán khi thay đổi; mọi thay đổi đi qua một root. Bộ này chỉ dùng khái niệm ở mức "ranh giới nhất quán của một lần lưu" — thiết kế và sizing aggregate nằm ngoài phạm vi.

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: bounded context (ranh giới mô hình, lớn hơn nhiều)

## anemic domain model

Domain object chỉ có getter/setter, mọi logic nằm ở service. Fowler (2003) gọi là anti-pattern; bộ này xem nó là trade-off có điều kiện.

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: transaction script (lựa chọn có chủ đích, không giả vờ là domain model)

## anti-corruption layer

Lớp dịch giữa mô hình của mình và mô hình của context/hệ thống khác, để mô hình bên ngoài không "rò" vào trong.

- **Giải thích chính**: [chương 10](./10-bounded-context.md)
- **Dễ nhầm với**: adapter trong một service (chương 6) — ACL là adapter ở mức quan hệ giữa hai bounded context

## application business rules

Rule chỉ có nghĩa trong một ứng dụng cụ thể — thứ tự các bước của một use case, ví dụ "đặt lịch xong thì giữ chỗ 15 phút chờ thanh toán".

- **Giải thích chính**: [chương 4](./04-use-cases.md)
- **Dễ nhầm với**: enterprise business rules

## architecture

Hình dạng của hệ thống — cách chia thành component, cách sắp xếp component và cách chúng giao tiếp — được chọn để giữ chi phí phát triển, triển khai, vận hành và bảo trì ở mức thấp trong suốt vòng đời hệ thống.

- **Giải thích chính**: [chương 1](./01-what-architecture-optimizes.md)
- **Dễ nhầm với**: design (thiết kế chi tiết) — không có ranh giới cứng; kiến trúc là phần quyết định mà sai thì đắt nhất

## BCE

Cách chia object của Ivar Jacobson (OOSE, 1992): boundary giao tiếp với actor, control điều phối một use case, entity giữ dữ liệu và hành vi bền vững.

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: boundary theo nghĩa Clean Architecture (ở BCE, boundary là một loại object)

## big ball of mud

Hệ thống cấu trúc lộn xộn, lớn dần do sửa chữa tạm bợ dưới áp lực thời gian (Foote & Yoder, 1997).

- **Giải thích chính**: [chương 14](./14-legacy-migration.md)
- **Dễ nhầm với**: legacy (legacy có thể có cấu trúc tốt)

## boundary

Đường phân tách giữa policy và detail (hoặc giữa hai policy khác level), được hiện thực bằng interface do phía policy sở hữu cộng với dữ liệu đơn giản đi qua.

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: layer (một boundary có thể chạy giữa hai layer, nhưng có layer không có boundary thật); bounded context (ranh giới mô hình nghiệp vụ, chương 10)

## bounded context

Phạm vi trong đó một mô hình nghiệp vụ và ngôn ngữ của nó nhất quán; ngoài phạm vi đó cùng một từ có thể mang nghĩa khác.

- **Giải thích chính**: [chương 10](./10-bounded-context.md)
- **Dễ nhầm với**: module/service (ranh giới kỹ thuật; nên trùng nhưng không bắt buộc)

## branch by abstraction

Đưa một abstraction vào trước phần cần thay, chuyển dần các caller sang abstraction, rồi thay hiện thực phía sau — mọi bước đều release được.

- **Giải thích chính**: [chương 14](./14-legacy-migration.md)
- **Dễ nhầm với**: feature branch trong VCS

## Clean Architecture

Kiến trúc do Robert C. Martin tổng hợp (blog 2012, sách 2017): các vòng tròn đồng tâm entity → use case → interface adapter → framework & driver, ràng buộc bằng Dependency Rule.

- **Giải thích chính**: [chương 1](./01-what-architecture-optimizes.md)
- **Dễ nhầm với**: "code sạch" (Clean Code — mức hàm/class)

## component

Đơn vị triển khai/release nhỏ nhất (JAR, module, package có ranh giới được enforce).

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: class; service (component có thể chạy chung process)

## component principles

REP — Reuse/Release Equivalence; CCP — Common Closure; CRP — Common Reuse; ADP — Acyclic Dependencies; SDP — Stable Dependencies; SAP — Stable Abstractions.

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: SOLID (mức class)

## consumer-driven contract

Hợp đồng API do phía provider suy ra từ kỳ vọng của các consumer, kiểm tra tự động trước khi release.

- **Giải thích chính**: [chương 11](./11-integration.md)
- **Dễ nhầm với**: OpenAPI spec (mô tả provider, không nói consumer dùng phần nào)

## context map

Bản đồ các bounded context và kiểu quan hệ giữa chúng (customer-supplier, conformist, ACL, shared kernel, open host service, published language, partnership, separate ways, big ball of mud).

- **Giải thích chính**: [chương 10](./10-bounded-context.md)
- **Dễ nhầm với**: sơ đồ triển khai

## Conway's Law

Tổ chức thiết kế hệ thống sẽ tạo ra thiết kế sao chép cấu trúc giao tiếp của chính nó (Conway, 1968).

- **Giải thích chính**: [chương 10](./10-bounded-context.md)
- **Dễ nhầm với**: inverse Conway maneuver (chủ động sắp xếp đội để đạt kiến trúc mong muốn)

## coupling

Mức độ một phần phải biết hoặc phụ thuộc vào phần khác. Hohpe (2024) phân 8 chiều: technology, location, topology, data format & type, semantic, conversation, order, temporal.

- **Giải thích chính**: [chương 1](./01-what-architecture-optimizes.md)
- **Dễ nhầm với**: dependency (một đường coupling cụ thể)

## CQRS

Dùng mô hình riêng để ghi và mô hình riêng để đọc.

- **Giải thích chính**: [chương 12](./12-data-ownership.md)
- **Dễ nhầm với**: CQS; event sourcing (thường đi cùng nhưng độc lập)

## CQS

Nguyên lý mức method (Meyer): method hoặc đổi trạng thái, hoặc trả dữ liệu, không làm cả hai.

- **Giải thích chính**: [chương 4](./04-use-cases.md)
- **Dễ nhầm với**: CQRS

## cross-cutting concern

Mối quan tâm cắt ngang nhiều use case: logging, metrics, tracing, security, transaction.

- **Giải thích chính**: [chương 7](./07-crossing-boundaries.md)

## data ownership

Mỗi dữ liệu có đúng một boundary được quyền ghi và quyết định schema.

- **Giải thích chính**: [chương 12](./12-data-ownership.md)
- **Dễ nhầm với**: quyền truy cập (đọc được ≠ sở hữu)

## Dependency Rule

Source-code dependency chỉ được hướng vào policy level cao hơn; code ở vòng trong không được nhắc tên bất kỳ thứ gì ở vòng ngoài.

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: DIP (Dependency Inversion Principle, mức class) — DIP là kỹ thuật để thực thi Dependency Rule

## detail

Những thứ cần để người, hệ thống khác hoặc lập trình viên giao tiếp với policy nhưng không ảnh hưởng hành vi nghiệp vụ: database, web, framework, message broker, thiết bị I/O.

- **Giải thích chính**: [chương 1](./01-what-architecture-optimizes.md)
- **Dễ nhầm với**: "không quan trọng" — detail vẫn quan trọng về vận hành; "detail" chỉ nói về hướng phụ thuộc

## distance from the main sequence

Khoảng cách của component tới đường A + I = 1. Bộ tài liệu này dùng D chuẩn hóa 0..1 (như sách *Clean Architecture* và JDepend); một số nguồn gọi bản này là D' và chia thêm √2.

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)

## distributed monolith

Nhiều service tách process nhưng phải deploy cùng nhau — chịu chi phí phân tán mà không có independent deployability.

- **Giải thích chính**: [chương 9](./09-components-to-services.md)
- **Dễ nhầm với**: microservices

## domain event

Sự kiện nghiệp vụ phát và xử lý trong cùng process, trong một bounded context.

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: integration event

## domain service

Hành vi nghiệp vụ không thuộc tự nhiên về một entity nào, vẫn nằm trong lõi, không biết hạ tầng.

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: application service / interactor (điều phối use case, có thể gọi port)

## enterprise business rules

Rule đúng với doanh nghiệp bất kể có ứng dụng nào, ví dụ "một bác sĩ không thể có hai lịch hẹn chồng giờ".

- **Giải thích chính**: [chương 4](./04-use-cases.md)
- **Dễ nhầm với**: application business rules

## entity

Trong Clean Architecture: object chứa enterprise business rules — rule cốt lõi, tồn tại độc lập với ứng dụng cụ thể.

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: JPA `@Entity` (lớp ánh xạ bảng — detail của persistence); entity theo DDD (object có identity)

## event sourcing

Lưu trạng thái dưới dạng chuỗi event bất biến; trạng thái hiện tại là kết quả replay.

- **Giải thích chính**: [chương 12](./12-data-ownership.md)
- **Dễ nhầm với**: event-driven architecture (giao tiếp bằng event, không nói cách lưu)

## eventual consistency

Các bản dữ liệu sẽ nhất quán sau một khoảng trễ nếu không có thay đổi mới.

- **Giải thích chính**: [chương 11](./11-integration.md)
- **Dễ nhầm với**: "không nhất quán"

## fitness function

Cơ chế đánh giá khách quan một đặc tính kiến trúc, thường là test tự động chạy trong CI.

- **Giải thích chính**: [chương 13](./13-how-much-architecture.md)
- **Dễ nhầm với**: unit test (kiểm hành vi, không kiểm đặc tính kiến trúc)

## flow of control

Thứ tự các lời gọi lúc runtime (controller → use case → DB).

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: source-code dependency

## Functional Core, Imperative Shell

Lõi gồm hàm thuần không side effect chứa toàn bộ quyết định; vỏ mỏng làm I/O và gọi lõi (Gary Bernhardt).

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: Hexagonal (FC/IS là một cách hiện thực cùng lõi ý tưởng, ràng buộc bằng tính thuần thay vì interface)

## Hexagonal Architecture

Kiến trúc của Alistair Cockburn (2005): ứng dụng giao tiếp với mọi actor ngoài qua port, mỗi port có một hoặc nhiều adapter; mục đích ban đầu là chạy và test ứng dụng không cần UI hay DB. Hình lục giác chỉ là công cụ vẽ.

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: layered architecture (Hexagonal không có trên/dưới, chỉ có trong/ngoài)

## idempotent consumer

Consumer xử lý cùng một message nhiều lần cho kết quả như một lần, thường bằng cách lưu ID message đã xử lý trong cùng transaction.

- **Giải thích chính**: [chương 11](./11-integration.md)
- **Dễ nhầm với**: exactly-once delivery

## instability

I = Ce / (Ca + Ce), với Ca là số phụ thuộc đi vào (fan-in), Ce là số phụ thuộc đi ra (fan-out). I = 0: rất ổn định (khó đổi); I = 1: rất bất ổn định (dễ đổi).

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: "hay lỗi" — instability chỉ đo hướng phụ thuộc, không đo chất lượng

## integration event

Sự kiện vượt boundary sang module/service/bounded context khác, luôn bất đồng bộ, chỉ phát sau khi transaction đã commit.

- **Giải thích chính**: [chương 11](./11-integration.md)
- **Dễ nhầm với**: domain event

## interactor

Class hiện thực một use case, nhận request model qua input port, gọi entity và output port.

- **Giải thích chính**: [chương 4](./04-use-cases.md)
- **Dễ nhầm với**: application service (tên DDD/Onion cho vai trò tương tự)

## invariant

Điều kiện nghiệp vụ phải luôn đúng với một object sau mọi thao tác, ví dụ "tổng tiền đã thanh toán ≤ giá lịch hẹn".

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: validation đầu vào (kiểm tra cú pháp ở adapter)

## level

Khoảng cách của một policy tới input và output của hệ thống. Càng xa I/O càng cao level, càng ít thay đổi vì lý do kỹ thuật.

- **Giải thích chính**: [chương 1](./01-what-architecture-optimizes.md)
- **Dễ nhầm với**: layer — layer là cách tổ chức code; level là thuộc tính của policy

## mapping

Code chuyển object giữa domain model, persistence model và web model.

- **Giải thích chính**: [chương 6](./06-adapters-frameworks.md)
- **Dễ nhầm với**: ORM mapping (ánh xạ object ↔ bảng)

## modular monolith

Một đơn vị triển khai duy nhất, bên trong chia module theo domain với ranh giới được enforce chặt.

- **Giải thích chính**: [chương 9](./09-components-to-services.md)
- **Dễ nhầm với**: monolith thông thường (không có ranh giới được enforce)

## Onion Architecture

Kiến trúc của Jeffrey Palermo (2008): domain model ở tâm, các vòng domain service và application service bao quanh, infrastructure ở ngoài cùng; phụ thuộc hướng vào tâm.

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: Clean Architecture (gần như trùng ý; Onion nhấn domain model, Clean nhấn use case)

## optimistic locking

Phát hiện ghi đè đồng thời bằng cột version: lần ghi nào thấy version đã đổi thì thất bại và phải thử lại.

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: pessimistic locking (khóa trước khi đọc)

## package by layer / package by feature / package by component

Simon Brown so sánh bốn cách đóng gói: theo tầng kỹ thuật (layer); theo tính năng (feature); ports & adapters; theo component (một interface public + phần hiện thực package-private).

- **Giải thích chính**: [chương 8](./08-code-organization-enforcement.md)
- **Dễ nhầm với**: Vertical Slice Architecture

## partial boundary

Boundary làm một phần để giảm chi phí: Skip the Last Step, One-Dimensional Boundary, Facade (Martin).

- **Giải thích chính**: [chương 13](./13-how-much-architecture.md)
- **Dễ nhầm với**: "không có boundary"

## persistence ignorance

Domain class không bị định hình bởi cách nó được lưu trữ — không annotation ORM, không constructor rỗng bắt buộc, không lazy proxy.

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: "không có DB" — vẫn có DB, chỉ là domain không biết

## policy

Quy tắc và thủ tục nghiệp vụ — phần mang giá trị thật của hệ thống, tồn tại kể cả khi không có máy tính.

- **Giải thích chính**: [chương 1](./01-what-architecture-optimizes.md)
- **Dễ nhầm với**: business logic nói chung — policy có "level"; không phải mọi logic đều cùng level

## port

Interface do lõi ứng dụng sở hữu, định nghĩa một cuộc hội thoại có mục đích với thế giới ngoài.

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: network port; adapter (bên hiện thực/gọi port)

## presenter

Adapter phía output, chuyển response model của use case thành view model cho một kênh hiển thị cụ thể.

- **Giải thích chính**: [chương 4](./04-use-cases.md)
- **Dễ nhầm với**: controller (phía input)

## quality attribute

Đặc tính phi chức năng của hệ thống: maintainability, testability, deployability, performance, availability… (ISO/IEC 25010 là một bảng phân loại).

- **Giải thích chính**: [chương 13](./13-how-much-architecture.md)
- **Dễ nhầm với**: requirement chức năng

## repository

Abstraction cho phép lõi truy xuất aggregate/entity như một collection trong bộ nhớ.

- **Giải thích chính**: [chương 6](./06-adapters-frameworks.md)
- **Dễ nhầm với**: Spring Data `JpaRepository` (một adapter/công cụ, kéo theo kiểu của framework)

## request model / response model

Cấu trúc dữ liệu đơn giản đi qua boundary của use case; không chứa entity, không chứa kiểu của framework.

- **Giải thích chính**: [chương 4](./04-use-cases.md)
- **Dễ nhầm với**: DTO của web layer (có thể trùng hình dạng nhưng thuộc adapter)

## rich domain model

Domain object chứa cả dữ liệu lẫn hành vi và tự bảo vệ invariant của nó.

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: "object nhiều method" — tiêu chí là bảo vệ invariant, không phải số method

## saga

Chuỗi local transaction, mỗi bước có compensating transaction để bù khi bước sau thất bại.

- **Giải thích chính**: [chương 11](./11-integration.md)
- **Dễ nhầm với**: distributed transaction (2PC)

## Screaming Architecture

Cấu trúc cấp cao nhất của codebase phải "hét lên" nghiệp vụ (đặt lịch, thanh toán) thay vì framework (controller, repository).

- **Giải thích chính**: [chương 1](./01-what-architecture-optimizes.md)
- **Dễ nhầm với**: package by feature (một cách đạt được)

## seam

Chỗ có thể đổi hành vi của chương trình mà không sửa code tại chỗ đó (Feathers).

- **Giải thích chính**: [chương 14](./14-legacy-migration.md)
- **Dễ nhầm với**: port (port là seam được thiết kế có chủ đích)

## service

Một cách hiện thực boundary ở mức process/mạng — không tự nó là kiến trúc.

- **Giải thích chính**: [chương 9](./09-components-to-services.md)
- **Dễ nhầm với**: service class trong layered (Spring `@Service`) — luôn ghi rõ "service class" khi nói loại này

## source-code dependency

Quan hệ "A nhắc tên B trong code" — A phải biết B để compile.

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: flow of control — luồng chạy lúc runtime, có thể ngược chiều source-code dependency

## strangler fig

Xây hệ mới bao quanh hệ cũ, chuyển dần chức năng sang đến khi hệ cũ có thể tắt.

- **Giải thích chính**: [chương 14](./14-legacy-migration.md)
- **Dễ nhầm với**: big-bang rewrite

## transaction boundary

Điểm mở và đóng một transaction DB; trong bộ này đặt ở mức use case.

- **Giải thích chính**: [chương 7](./07-crossing-boundaries.md)
- **Dễ nhầm với**: boundary kiến trúc

## transactional outbox

Ghi message vào bảng outbox trong cùng transaction với thay đổi nghiệp vụ; một relay đọc bảng và publish ra broker.

- **Giải thích chính**: [chương 11](./11-integration.md)
- **Dễ nhầm với**: two-phase commit

## ubiquitous language

Ngôn ngữ chung giữa người nghiệp vụ và kỹ sư, dùng nguyên văn trong code, trong một bounded context.

- **Giải thích chính**: [chương 10](./10-bounded-context.md)
- **Dễ nhầm với**: glossary toàn công ty (không tồn tại một ngôn ngữ đúng cho mọi context)

## unit of work

Object theo dõi các thay đổi trong một giao dịch nghiệp vụ và ghi chúng xuống một lần (Fowler, PoEAA 2002).

- **Giải thích chính**: [chương 7](./07-crossing-boundaries.md)
- **Dễ nhầm với**: transaction DB (unit of work có thể bao một transaction)

## use case

Một hành động mà hệ thống thực hiện cho actor, chứa application business rules và điều phối entity. Trong code thường là một interactor.

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: service class kiểu layered (gom nhiều use case, thường biết cả DB lẫn web)

## value object

Object không có identity, so sánh theo giá trị, bất biến (immutable), ví dụ `Money`, `TimeSlot`.

- **Giải thích chính**: [chương 5](./05-entities-domain-model.md)
- **Dễ nhầm với**: DTO (không có hành vi, không bảo vệ invariant)

## Vertical Slice Architecture

Tổ chức code theo từng request/tính năng (slice) thay vì theo layer; tối thiểu coupling giữa slice, tối đa coupling trong slice (Jimmy Bogard, 2018).

- **Giải thích chính**: [chương 3](./03-architecture-family.md)
- **Dễ nhầm với**: package by feature (chỉ là cách đóng gói; vertical slice còn từ chối áp chung một cấu trúc cho mọi slice)

## zone of pain

Vùng gần (A=0, I=0): component cụ thể và rất ổn định — nhiều thứ phụ thuộc vào nó nên khó đổi, nhưng không có abstraction để mở rộng. Metric không thấy tần suất sửa; component ở vùng này chỉ thật sự "đau" khi còn hay phải sửa (ví dụ schema DB dùng chung).

- **Giải thích chính**: [chương 2](./02-dependency-rule.md)
- **Dễ nhầm với**: zone of uselessness (gần A=1, I=1: abstraction không ai dùng)
