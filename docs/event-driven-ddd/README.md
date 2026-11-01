# Event-Driven DDD — Thiết kế hướng sự kiện từ mô hình đến production

Bộ tài liệu đi từ cách *mô hình hoá* nghiệp vụ quanh domain event (bounded context, EventStorming, aggregate) tới cách *vận hành* mô hình đó trên hệ phân tán (outbox, idempotency, ordering, saga, Event Sourcing, CQRS, versioning, observability). Viết cho backend engineer 3–5 năm kinh nghiệm, đã biết DDD tactical cơ bản và đã dùng message broker. Ví dụ code bằng Java + Spring Boot + Kafka + PostgreSQL, xoay quanh case study nền tảng giao đồ ăn hư cấu *Ăn Liền*. Đọc hết khoảng 4–5 giờ; bắt đầu từ [Tổng quan](./00-overview.md).

## Mục lục

| # | Chương | Nội dung chính | Trạng thái |
|---|--------|----------------|------------|
| 0 | [Tổng quan](./00-overview.md) | Bản đồ khái niệm, đường đọc theo tình huống và theo triệu chứng, phạm vi | final |
| 1 | [Tư duy hướng sự kiện — event, command và bốn nghĩa của "event-driven"](./01-event-centric-thinking.md) | Event vs command, bốn nghĩa của "event-driven", khi nào không nên dùng | final |
| 2 | [Bounded Context, Context Map và sự kiện ở biên](./02-bounded-context-and-events.md) | Context map, ai sở hữu schema event, ACL, Published Language | final |
| 3 | [Khám phá domain bằng EventStorming và Event Modeling](./03-eventstorming-discovery.md) | Tìm event và ranh giới từ domain, policy, chạy một phiên workshop | final |
| 4 | [Aggregate và ranh giới nhất quán](./04-aggregate-consistency-boundary.md) | Invariant vs policy, hot aggregate, set validation | final |
| 5 | [Thiết kế Domain Event — tên, độ hạt, payload và thời điểm dispatch](./05-domain-event-design.md) | Tên, độ hạt, payload, metadata, dispatch theo commit | final |
| 6 | [Integration Event và hợp đồng giữa các context](./06-integration-events-contracts.md) | Lớp dịch, ECST vs Notification, format, CloudEvents, topic | final |
| 7 | [Phát hành sự kiện tin cậy — dual write, Transactional Outbox, CDC](./07-reliable-publishing-outbox.md) | Dual write, outbox polling (xid8) vs CDC, giới hạn Kafka EOS | final |
| 8 | [Phía consumer — idempotency, ordering, retry và DLQ](./08-consumer-idempotency-ordering.md) | Idempotency, ordering theo key, retry, DLQ, share groups | final |
| 9 | [Quy trình nghiệp vụ dài — Saga, Process Manager, choreography vs orchestration](./09-saga-process-manager.md) | Choreography vs orchestration, pivot, bù trừ, deadline | final |
| 10 | [Event Sourcing — sự kiện làm nguồn sự thật](./10-event-sourcing.md) | Event store, closing the books, DCB, xoá dữ liệu cá nhân | final |
| 11 | [CQRS và Read Model](./11-cqrs-read-models.md) | Mức tách, projection rebuild được, read-your-own-writes | final |
| 12 | [Stream processing gặp domain — từ luồng thô đến domain event](./12-stream-processing-domain.md) | Telemetry vs domain event, event time, Kafka Streams vs Flink | final |
| 13 | [Versioning và tiến hoá schema sự kiện](./13-event-versioning.md) | Compatibility mode và thứ tự deploy, upcasting, thay đổi ngữ nghĩa | final |
| 14 | [Kiểm thử và quan sát hệ thống hướng sự kiện](./14-testing-observability.md) | Given–When–Then, contract test, tracing xuyên async, metric nghiệp vụ | final |
| 15 | [Áp dụng vào hệ thống thật — lộ trình, anti-pattern và khung quyết định](./15-adoption-antipatterns.md) | Lộ trình từ monolith, anti-pattern xuyên chương, khung quyết định | final |

## Đường đọc
- **Học từ đầu**: 0 → 1 → 2 → … → 15
- **Đang thiết kế service mới**: 1 → 2 → 4 → 5 → 6 → 7 → 8
- **Đang có sự cố production** (mất event, trùng, sai thứ tự, quy trình treo): 7 → 8 → 9 → 14, hoặc tra theo triệu chứng ở [0.3](./00-overview.md#03-đường-đọc-đề-xuất)
- **Cân nhắc Event Sourcing / CQRS**: 1 → 4 → 10 → 11 → 13
- **Đưa vào monolith đang chạy**: 1 → 15 → 2 → 3

## Phụ lục
- [A. Thuật ngữ](./appendix-a-glossary.md)
- [B. Nguồn tham khảo](./appendix-b-references.md)
- [C. Bản đồ công cụ trên JVM](./appendix-c-tooling-landscape.md)
- [D. Ghi chú bảo trì](./appendix-d-maintenance.md)

---
**Phiên bản**: 1.0 · **Cập nhật**: 2026-10-09
**Áp dụng cho**: Java 17+ (ví dụ trên Java 25), Spring Boot 4.1, Spring Modulith 2.1, Kafka 4.x (4.3 tại thời điểm viết), PostgreSQL 13+, Debezium 3.x, Flink 2.x. Phần lớn nội dung ở cấp pattern và không phụ thuộc version.
