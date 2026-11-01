---
title: Thuật ngữ
chapter: A
status: final
updated: 2026-10-09
---

# Phụ lục A. Thuật ngữ

Bảng thuật ngữ chuẩn của bộ tài liệu, sinh từ `.techdoc/glossary.md`. Quy ước: giữ thuật ngữ tiếng Anh, giải thích bằng tiếng Việt ở lần xuất hiện đầu; cột "Dễ nhầm với" là phần đáng đọc nhất — phần lớn sự mơ hồ đến từ hai khái niệm gần nhau bị dùng lẫn.

## aggregate

Cụm đối tượng được coi là một đơn vị nhất quán; mọi thay đổi đi qua aggregate root và được commit trong một transaction.

- **Cách viết**: aggregate; aggregate root
- **Dễ nhầm với**: entity (aggregate có thể gồm nhiều entity).
- **Xuất hiện lần đầu**: [chương 4](./04-aggregate-consistency-boundary.md)

## Anticorruption Layer

Lớp dịch phía downstream chuyển model của context khác sang model của mình, ngăn rò rỉ khái niệm.

- **Cách viết**: Anticorruption Layer (ACL sau lần đầu)
- **Dễ nhầm với**: adapter kỹ thuật thuần.
- **Xuất hiện lần đầu**: [chương 2](./02-bounded-context-and-events.md)

## at-least-once delivery

Đảm bảo message không bị mất nhưng có thể được giao nhiều lần.

- **Cách viết**: at-least-once delivery; at-most-once; effectively-once
- **Dễ nhầm với**: exactly-once semantics của Kafka (chỉ trong phạm vi Kafka).
- **Xuất hiện lần đầu**: [chương 7](./07-reliable-publishing-outbox.md)

## backward compatibility

Theo nghĩa Schema Registry: backward = consumer dùng schema mới đọc được dữ liệu cũ; forward = consumer dùng schema cũ đọc được dữ liệu mới.

- **Cách viết**: backward compatibility; forward compatibility; full compatibility
- **Dễ nhầm với**: semantic compatibility.
- **Xuất hiện lần đầu**: [chương 13](./13-event-versioning.md)

## bounded context

Ranh giới tường minh trong đó một model và ngôn ngữ của nó được áp dụng nhất quán.

- **Cách viết**: bounded context (BC chỉ dùng trong bảng)
- **Dễ nhầm với**: microservice (đơn vị deploy), subdomain (vùng bài toán, không phải ranh giới giải pháp).
- **Xuất hiện lần đầu**: [chương 2](./02-bounded-context-and-events.md)

## causation id

Id của message trực tiếp gây ra message hiện tại.

- **Cách viết**: causationId (trong code/metadata), causation id (trong văn xuôi)
- **Dễ nhầm với**: correlation id.
- **Xuất hiện lần đầu**: [chương 5](./05-domain-event-design.md)

## change data capture

Đọc log giao dịch của database (WAL với PostgreSQL) để phát các thay đổi đã commit theo thứ tự commit.

- **Cách viết**: change data capture (CDC sau lần đầu)
- **Dễ nhầm với**: polling publisher.
- **Xuất hiện lần đầu**: [chương 7](./07-reliable-publishing-outbox.md)

## choreography

Điều phối phi tập trung: mỗi participant phản ứng với event của bên khác, không ai giữ toàn cảnh.

- **Cách viết**: choreography
- **Dễ nhầm với**: orchestration.
- **Xuất hiện lần đầu**: [chương 9](./09-saga-process-manager.md)

## command

Message thể hiện ý định yêu cầu một bên cụ thể làm gì đó; có địa chỉ nhận xác định và có thể bị từ chối.

- **Cách viết**: command
- **Dễ nhầm với**: event — command hướng tương lai, event hướng quá khứ.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md)

## compensating action

Thao tác nghiệp vụ ngược nghĩa để vô hiệu hoá tác động của một bước đã commit.

- **Cách viết**: compensating action
- **Dễ nhầm với**: rollback (huỷ thay đổi chưa commit).
- **Xuất hiện lần đầu**: [chương 9](./09-saga-process-manager.md)

## consistency boundary

Phạm vi dữ liệu được đảm bảo nhất quán tức thì trong một transaction.

- **Cách viết**: consistency boundary
- **Dễ nhầm với**: bounded context (ranh giới ngôn ngữ, lớn hơn nhiều).
- **Xuất hiện lần đầu**: [chương 4](./04-aggregate-consistency-boundary.md)

## consumer lag

Số record (hoặc thời gian) consumer group đang chậm so với đầu log.

- **Cách viết**: consumer lag
- **Dễ nhầm với**: end-to-end latency.
- **Xuất hiện lần đầu**: [chương 8](./08-consumer-idempotency-ordering.md)

## context map

Sơ đồ quan hệ giữa các bounded context, kèm pattern quan hệ (Customer/Supplier, Conformist, ACL...).

- **Cách viết**: context map
- **Dễ nhầm với**: sơ đồ triển khai service.
- **Xuất hiện lần đầu**: [chương 2](./02-bounded-context-and-events.md)

## contract test

Test xác nhận producer phát message đúng kỳ vọng mà consumer đã ghi lại.

- **Cách viết**: contract test; consumer-driven contract
- **Dễ nhầm với**: integration test end-to-end.
- **Xuất hiện lần đầu**: [chương 6](./06-integration-events-contracts.md) (cách viết ở chương 14)

## correlation id

Định danh chung cho mọi message thuộc cùng một luồng nghiệp vụ gốc.

- **Cách viết**: correlationId (trong code/metadata), correlation id (trong văn xuôi)
- **Dễ nhầm với**: causation id.
- **Xuất hiện lần đầu**: [chương 5](./05-domain-event-design.md)

## CQRS

Tách mô hình xử lý ghi (command) khỏi mô hình phục vụ đọc (query) trong một bounded context.

- **Cách viết**: CQRS (Command Query Responsibility Segregation)
- **Dễ nhầm với**: CQS (Meyer) — CQS ở mức method, CQRS ở mức model; read replica — cùng model, chỉ khác bản sao.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md) (chi tiết chương 11)

## crypto-shredding

Mã hoá dữ liệu cá nhân bằng khoá riêng cho từng chủ thể, rồi huỷ khoá để dữ liệu không còn đọc được.

- **Cách viết**: crypto-shredding
- **Dễ nhầm với**: Forgettable Payloads (giữ PII ngoài event store).
- **Xuất hiện lần đầu**: [chương 10](./10-event-sourcing.md)

## dead letter queue

Nơi chứa message không xử lý được sau số lần retry quy định.

- **Cách viết**: dead letter queue (DLQ); trong Spring Kafka gọi là DLT (dead-letter topic)
- **Dễ nhầm với**: retry topic.
- **Xuất hiện lần đầu**: [chương 8](./08-consumer-idempotency-ordering.md)

## distributed monolith

Hệ nhiều service nhưng phải deploy và thay đổi cùng nhau, có chi phí phân tán mà không có tính độc lập.

- **Cách viết**: distributed monolith
- **Dễ nhầm với**: modular monolith.
- **Xuất hiện lần đầu**: [chương 15](./15-adoption-antipatterns.md)

## domain event

Bản ghi bất biến về một điều có ý nghĩa nghiệp vụ đã xảy ra trong một bounded context, đặt tên bằng ubiquitous language ở thì quá khứ.

- **Cách viết**: domain event
- **Dễ nhầm với**: integration event (hợp đồng công khai giữa các context); system event / telemetry (sự kiện kỹ thuật, không mang ý nghĩa nghiệp vụ).
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md)

## dual write

Ghi vào hai hệ thống (DB và broker) không có transaction chung, có thể lệch khi lỗi xảy ra giữa hai lần ghi.

- **Cách viết**: dual write
- **Dễ nhầm với**: replication.
- **Xuất hiện lần đầu**: [chương 7](./07-reliable-publishing-outbox.md)

## Dynamic Consistency Boundary

Cách tiếp cận Event Sourcing trong đó consistency boundary được xác định theo từng quyết định bằng query trên type và tag của event, thay vì cố định theo stream của aggregate.

- **Cách viết**: Dynamic Consistency Boundary (DCB sau lần đầu)
- **Dễ nhầm với**: aggregate stream.
- **Xuất hiện lần đầu**: [chương 4](./04-aggregate-consistency-boundary.md) (nhắc), chương 10 (chi tiết)

## event

Message khẳng định một sự thật đã xảy ra; bên nhận có thể bỏ qua nhưng không thể phủ nhận.

- **Cách viết**: event (khi nói chung); "sự kiện" chấp nhận trong văn xuôi
- **Dễ nhầm với**: command (yêu cầu, có thể bị từ chối).
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md)

## Event Modeling

Phương pháp của Adam Dymitruk mô tả hệ thống bằng timeline các slice gồm command, event, view.

- **Cách viết**: Event Modeling
- **Dễ nhầm với**: EventStorming.
- **Xuất hiện lần đầu**: [chương 3](./03-eventstorming-discovery.md)

## Event Notification

Pattern trong đó event chỉ báo "có gì đó thay đổi" với dữ liệu tối thiểu; consumer cần thêm dữ liệu thì gọi lại nguồn.

- **Cách viết**: Event Notification
- **Dễ nhầm với**: thin event — thin event là thuộc tính payload, Event Notification là pattern tích hợp.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md) (chi tiết chương 6)

## Event Sourcing

Cách lưu trữ trong đó chuỗi event append-only là nguồn sự thật; trạng thái hiện tại được suy ra bằng cách fold các event.

- **Cách viết**: Event Sourcing (ES sau lần đầu trong chương)
- **Dễ nhầm với**: event-driven architecture — ES là quyết định persistence nội bộ, không bắt buộc có broker.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md) (chi tiết chương 10)

## event store

Hệ lưu trữ append-only cho event, hỗ trợ đọc theo stream và ghi có điều kiện (expected version hoặc append condition).

- **Cách viết**: event store
- **Dễ nhầm với**: Kafka topic (log, không có optimistic concurrency theo stream).
- **Xuất hiện lần đầu**: [chương 10](./10-event-sourcing.md)

## event time

Event time là thời điểm sự việc xảy ra tại nguồn; processing time là thời điểm hệ thống xử lý record.

- **Cách viết**: event time; processing time
- **Dễ nhầm với**: occurredAt vs recordedAt (chương 5) — cùng ý tưởng ở mức metadata.
- **Xuất hiện lần đầu**: [chương 12](./12-stream-processing-domain.md)

## Event-Carried State Transfer

Pattern trong đó event mang đủ trạng thái để consumer duy trì bản sao cục bộ mà không cần gọi lại nguồn.

- **Cách viết**: Event-Carried State Transfer (viết tắt ECST sau lần đầu)
- **Dễ nhầm với**: Event Sourcing — ECST là cách tích hợp, ES là cách lưu trữ.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md) (chi tiết chương 6)

## event-driven architecture

Kiến trúc trong đó các thành phần giao tiếp chủ yếu bằng event bất đồng bộ.

- **Cách viết**: event-driven architecture (EDA sau lần đầu)
- **Dễ nhầm với**: Event Sourcing.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md)

## EventStorming

Kỹ thuật workshop của Alberto Brandolini, mô hình hoá domain bằng chuỗi domain event trên trục thời gian.

- **Cách viết**: EventStorming
- **Dễ nhầm với**: Event Modeling.
- **Xuất hiện lần đầu**: [chương 3](./03-eventstorming-discovery.md)

## eventual consistency

Đảm bảo rằng nếu không có cập nhật mới, các bản sao sẽ hội tụ về cùng trạng thái sau một khoảng trễ.

- **Cách viết**: eventual consistency
- **Dễ nhầm với**: "không nhất quán" — eventual consistency có giới hạn và có thể đo được.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md)

## hot aggregate

Aggregate instance nhận lượng ghi đồng thời cao, gây xung đột version liên tục.

- **Cách viết**: hot aggregate
- **Dễ nhầm với**: hotspot.
- **Xuất hiện lần đầu**: [chương 4](./04-aggregate-consistency-boundary.md)

## hotspot

Đánh dấu trong EventStorming cho chỗ có mâu thuẫn, câu hỏi mở hoặc rủi ro.

- **Cách viết**: hotspot
- **Dễ nhầm với**: hot aggregate.
- **Xuất hiện lần đầu**: [chương 3](./03-eventstorming-discovery.md)

## idempotent consumer

Consumer xử lý cùng một message nhiều lần cho kết quả như xử lý một lần.

- **Cách viết**: idempotent consumer; idempotency
- **Dễ nhầm với**: deduplication ở broker.
- **Xuất hiện lần đầu**: [chương 7](./07-reliable-publishing-outbox.md) (chi tiết chương 8)

## inbox

Bảng phía consumer ghi id message đã xử lý trong cùng transaction với side effect, để loại bản trùng.

- **Cách viết**: inbox (bảng inbox)
- **Dễ nhầm với**: outbox.
- **Xuất hiện lần đầu**: [chương 8](./08-consumer-idempotency-ordering.md)

## integration event

Event được phát ra ngoài bounded context như một hợp đồng công khai, có schema được quản lý, thường được dịch từ một hoặc nhiều domain event.

- **Cách viết**: integration event
- **Dễ nhầm với**: domain event — khác ở người sở hữu và tốc độ được phép thay đổi.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md) (định nghĩa đầy đủ ở chương 6)

## invariant

Quy tắc nghiệp vụ phải luôn đúng tại mọi thời điểm được quan sát, đòi hỏi nhất quán transactional.

- **Cách viết**: invariant
- **Dễ nhầm với**: policy / business rule chịu được eventual consistency.
- **Xuất hiện lần đầu**: [chương 4](./04-aggregate-consistency-boundary.md)

## modular monolith

Một đơn vị deploy được chia thành module có ranh giới tường minh, giao tiếp qua API hoặc event in-process.

- **Cách viết**: modular monolith
- **Dễ nhầm với**: distributed monolith.
- **Xuất hiện lần đầu**: [chương 15](./15-adoption-antipatterns.md)

## optimistic concurrency

Phát hiện xung đột khi ghi bằng cách so sánh version kỳ vọng với version hiện tại.

- **Cách viết**: optimistic concurrency (optimistic locking chấp nhận khi nói về JPA @Version)
- **Dễ nhầm với**: pessimistic locking.
- **Xuất hiện lần đầu**: [chương 4](./04-aggregate-consistency-boundary.md)

## orchestration

Một orchestrator gửi command tới từng participant và theo dõi kết quả.

- **Cách viết**: orchestration
- **Dễ nhầm với**: choreography.
- **Xuất hiện lần đầu**: [chương 9](./09-saga-process-manager.md)

## partition key

Giá trị quyết định partition của record; các record cùng key vào cùng partition nên giữ thứ tự với nhau.

- **Cách viết**: partition key
- **Dễ nhầm với**: message id.
- **Xuất hiện lần đầu**: [chương 6](./06-integration-events-contracts.md) (chi tiết chương 8)

## passive-aggressive event

Command đội lốt event: bên phát kỳ vọng bên nhận phải làm một việc cụ thể nhưng gửi dưới dạng thông báo sự kiện.

- **Cách viết**: passive-aggressive event (Fowler gọi là passive-aggressive command)
- **Dễ nhầm với**: event notification hợp lệ — bên phát thật sự không quan tâm ai phản ứng.
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md) (danh mục anti-pattern ở chương 15)

## pivot transaction

Bước "điểm không quay lại" của saga: sau khi nó commit, các bước còn lại phải retry tới khi thành công thay vì bù trừ.

- **Cách viết**: pivot transaction; compensatable transaction; retriable transaction
- **Dễ nhầm với**: pivotal event.
- **Xuất hiện lần đầu**: [chương 9](./09-saga-process-manager.md)

## pivotal event

Domain event đánh dấu chuyển pha lớn của quy trình, thường gợi ý ranh giới bounded context.

- **Cách viết**: pivotal event
- **Dễ nhầm với**: pivot transaction (khái niệm saga).
- **Xuất hiện lần đầu**: [chương 3](./03-eventstorming-discovery.md)

## poison message

Message luôn làm consumer lỗi dù retry bao nhiêu lần.

- **Cách viết**: poison message
- **Dễ nhầm với**: lỗi tạm thời (transient failure).
- **Xuất hiện lần đầu**: [chương 8](./08-consumer-idempotency-ordering.md)

## policy

Quy tắc phản ứng dạng "khi event X xảy ra thì phát command Y".

- **Cách viết**: policy
- **Dễ nhầm với**: invariant (phải đúng tức thì); process manager (policy có trạng thái).
- **Xuất hiện lần đầu**: [chương 3](./03-eventstorming-discovery.md)

## process manager

Thành phần có trạng thái lưu trữ, nhận event và quyết định command kế tiếp cho một quy trình nhiều bước.

- **Cách viết**: process manager
- **Dễ nhầm với**: saga orchestrator (thường dùng như đồng nghĩa trong thực tế).
- **Xuất hiện lần đầu**: [chương 9](./09-saga-process-manager.md)

## projection

Projection là quá trình biến chuỗi event thành read model; read model là cấu trúc dữ liệu tối ưu cho truy vấn.

- **Cách viết**: projection; read model
- **Dễ nhầm với**: materialized view của database.
- **Xuất hiện lần đầu**: [chương 11](./11-cqrs-read-models.md)

## Published Language

Định dạng trao đổi được tài liệu hoá, dùng chung giữa các context; schema integration event là một dạng Published Language.

- **Cách viết**: Published Language
- **Dễ nhầm với**: Shared Kernel (chia sẻ code/model, coupling chặt hơn).
- **Xuất hiện lần đầu**: [chương 2](./02-bounded-context-and-events.md)

## read-your-own-writes

Đảm bảo người dùng thấy ngay thay đổi do chính mình tạo ra.

- **Cách viết**: read-your-own-writes
- **Dễ nhầm với**: strong consistency toàn hệ thống.
- **Xuất hiện lần đầu**: [chương 11](./11-cqrs-read-models.md)

## rehydrate

Dựng lại trạng thái aggregate bằng cách áp lần lượt các event trong stream.

- **Cách viết**: rehydrate
- **Dễ nhầm với**: replay projection.
- **Xuất hiện lần đầu**: [chương 10](./10-event-sourcing.md)

## reservation pattern

Kỹ thuật cộng đồng cho set validation: ghi một bản giữ chỗ (có hạn) cho giá trị cần duy nhất trước khi thực hiện thao tác nghiệp vụ.

- **Cách viết**: reservation pattern
- **Dễ nhầm với**: Try-Confirm/Cancel.
- **Xuất hiện lần đầu**: [chương 4](./04-aggregate-consistency-boundary.md)

## saga

Chuỗi local transaction ở nhiều participant, mỗi bước có compensating action để bù trừ khi bước sau thất bại.

- **Cách viết**: saga
- **Dễ nhầm với**: process manager (cơ chế điều phối có trạng thái; một cách cài saga).
- **Xuất hiện lần đầu**: [chương 9](./09-saga-process-manager.md)

## snapshot

Trạng thái đã fold sẵn tại một version, dùng để rút ngắn rehydrate.

- **Cách viết**: snapshot
- **Dễ nhầm với**: closing the books (giải pháp mô hình hoá).
- **Xuất hiện lần đầu**: [chương 10](./10-event-sourcing.md)

## Strangler Fig

Thay thế hệ cũ dần dần bằng cách chặn và chuyển từng phần chức năng sang hệ mới.

- **Cách viết**: Strangler Fig
- **Dễ nhầm với**: big-bang rewrite.
- **Xuất hiện lần đầu**: [chương 15](./15-adoption-antipatterns.md)

## stream

Chuỗi event có thứ tự thuộc một định danh (thường là một aggregate instance).

- **Cách viết**: stream (event stream của một aggregate trong event store)
- **Dễ nhầm với**: data stream trong stream processing (chương 12 dùng "luồng dữ liệu").
- **Xuất hiện lần đầu**: [chương 10](./10-event-sourcing.md)

## stream processing

Xử lý liên tục luồng record không giới hạn, có thể có trạng thái và cửa sổ thời gian.

- **Cách viết**: stream processing; stream processor
- **Dễ nhầm với**: consumer thường.
- **Xuất hiện lần đầu**: [chương 12](./12-stream-processing-domain.md)

## subdomain

Một vùng của bài toán nghiệp vụ, phân loại theo giá trị cạnh tranh.

- **Cách viết**: subdomain; core subdomain, supporting subdomain, generic subdomain
- **Dễ nhầm với**: bounded context.
- **Xuất hiện lần đầu**: [chương 2](./02-bounded-context-and-events.md)

## tolerant reader

Consumer chỉ đọc field cần thiết và bỏ qua field lạ, để chịu được thay đổi không phá vỡ.

- **Cách viết**: tolerant reader
- **Dễ nhầm với**: weak schema.
- **Xuất hiện lần đầu**: [chương 13](./13-event-versioning.md)

## transactional outbox

Ghi event vào bảng outbox trong cùng transaction với thay đổi trạng thái, rồi một relay riêng đẩy sang broker.

- **Cách viết**: transactional outbox (outbox sau lần đầu)
- **Dễ nhầm với**: inbox (phía consumer, dùng cho dedup).
- **Xuất hiện lần đầu**: [chương 7](./07-reliable-publishing-outbox.md)

## ubiquitous language

Ngôn ngữ chung giữa domain expert và developer, chỉ có nghĩa nhất quán bên trong một bounded context.

- **Cách viết**: ubiquitous language
- **Dễ nhầm với**: glossary toàn công ty — ubiquitous language không có tính toàn cục.
- **Xuất hiện lần đầu**: [chương 2](./02-bounded-context-and-events.md)

## upcasting

Biến đổi event dạng cũ sang dạng mới tại thời điểm đọc, không sửa dữ liệu đã lưu.

- **Cách viết**: upcasting; upcaster
- **Dễ nhầm với**: copy-and-transform migration (sửa dữ liệu đã lưu).
- **Xuất hiện lần đầu**: [chương 13](./13-event-versioning.md)

## watermark

Khẳng định của stream processor rằng event time đã tiến tới t, không còn chờ record có timestamp ≤ t.

- **Cách viết**: watermark
- **Dễ nhầm với**: high water mark (Marten, thứ tự ghi trong DB).
- **Xuất hiện lần đầu**: [chương 12](./12-stream-processing-domain.md)

## Ăn Liền

Nền tảng giao đồ ăn hư cấu dùng làm case study xuyên suốt.

- **Cách viết**: *Ăn Liền* (in nghiêng)
- **Xuất hiện lần đầu**: [chương 1](./01-event-centric-thinking.md)
