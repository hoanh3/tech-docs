# Clean Architecture: từ bản chất đến solution architecture

Bộ tài liệu suy ra Clean Architecture từ lực thiết kế: kiến trúc tối ưu cho cái gì, vì sao Dependency Rule là hệ quả của cơ chế compile-time, và vì sao Hexagonal, Onion, Clean là một họ với cùng một bất biến. Từ đó, cùng nguyên lý được đưa lên tầng hệ thống: modular monolith, bounded context, tích hợp, dữ liệu, mức kiến trúc vừa đủ và migrate legacy. Viết cho backend engineer 3–6 năm kinh nghiệm đang hướng tới vai trò tech lead hoặc solution architect. Ví dụ dùng Java 21 và Spring Boot 4.1 trên một domain phòng khám xuyên suốt. Gồm 15 chương và 4 phụ lục, đọc hết khoảng 3 giờ.

## Mục lục

| # | Chương | Nội dung chính | Trạng thái |
|---|--------|----------------|------------|
| 0 | [Tổng quan](./00-overview.md) | Người đọc, bản đồ khái niệm, đường đọc, phạm vi | final |
| **Phần I** | **Nền tảng** | | |
| 1 | [Kiến trúc tối ưu cho cái gì: chi phí thay đổi, policy vs detail](./01-what-architecture-optimizes.md) | Chi phí thay đổi, policy vs detail, vì sao layered thất bại | final |
| 2 | [Dependency Rule từ cơ chế: compile-time, runtime và component principles](./02-dependency-rule.md) | Compile-time vs runtime, component principles, metric I/A/D | final |
| 3 | [Một lõi, nhiều tên: Hexagonal, Onion, Clean, BCE — và trường phái phản biện](./03-architecture-family.md) | Hexagonal, Onion, Clean, BCE; Vertical Slice, FC/IS | final |
| **Phần II** | **Kiến trúc trong một service** | | |
| 4 | [Use case là đơn vị kiến trúc: interactor, port vào/ra, presenter](./04-use-cases.md) | Interactor, input/output port, presenter, sealed result | final |
| 5 | [Entity và domain model: rule nghiệp vụ cốt lõi sống ở đâu](./05-entities-domain-model.md) | Invariant, value object, rich vs anemic, persistence ignorance | final |
| 6 | [Adapter và framework là detail: persistence, web, messaging](./06-adapters-frameworks.md) | Repository port, ba chiến lược JPA, chi phí mapping | final |
| 7 | [Xuyên boundary: transaction, lỗi, validation và cross-cutting concern](./07-crossing-boundaries.md) | Transaction ở use case, lỗi, validation, phân quyền | final |
| 8 | [Tổ chức code, enforce và test: biến quy tắc thành thứ máy kiểm tra](./08-code-organization-enforcement.md) | Package by component, ArchUnit, Spring Modulith, test theo tầng | final |
| **Phần III** | **Vận dụng ở tầng hệ thống** | | |
| 9 | [Từ component đến service: mức boundary, modular monolith và khi nào tách](./09-components-to-services.md) | Mức boundary, modular monolith, lực tách thật và giả | final |
| 10 | [Tìm ranh giới: bounded context, context map và Conway's Law](./10-bounded-context.md) | Bounded context, context map, ACL, Conway's Law | final |
| 11 | [Tích hợp giữa các boundary: sync, async, event, saga](./11-integration.md) | Coupling, command vs event, outbox, saga, contract | final |
| 12 | [Dữ liệu ở tầng hệ thống: sở hữu dữ liệu, CQRS, event sourcing như lựa chọn](./12-data-ownership.md) | Data ownership, schema riêng, CQRS ba mức, event sourcing | final |
| 13 | [Bao nhiêu kiến trúc là đủ: quality attribute, partial boundary, ADR, fitness function](./13-how-much-architecture.md) | Quality attribute, partial boundary, ADR, fitness function | final |
| 14 | [Migrate legacy về boundary rõ ràng: seam, branch by abstraction, strangler fig](./14-legacy-migration.md) | Seam, branch by abstraction, strangler fig, parallel run | final |
| 15 | [Case study: phòng khám từ layered đến modular monolith rồi tách một service](./15-case-study.md) | Phòng khám: layered → modular monolith → tách payment | final |

## Đường đọc

- **Học tuần tự**: 0 → 1 → 2 → … → 15
- **Đang refactor một service**: 1 → 2 → 4 → 6 → 7 → 8 → 14
- **Đang thiết kế hệ thống mới / cân nhắc microservices**: 2 → 9 → 10 → 11 → 12 → 13 → 15
- **Đang gặp sự cố production**: bảng triệu chứng ở [0.3](./00-overview.md#03-đường-đọc-đề-xuất), rồi mục N.6 tương ứng
- **Ôn phỏng vấn Senior/Architect**: 2 → 3 → 9 → 13 → mục N.7 của mọi chương

## Phụ lục

- [A. Thuật ngữ](./appendix-a-glossary.md)
- [B. Nguồn tham khảo](./appendix-b-references.md)
- [C. Bảng tra quy tắc → cách enforce](./appendix-c-rules-enforcement.md)
- [D. Ghi chú bảo trì](./appendix-d-maintenance.md)

---
**Phiên bản**: 1.0 · **Cập nhật**: 2026-10-11
**Áp dụng cho**: Java 21, Spring Boot 4.1 / Spring Framework 7.0, Hibernate 7.4, Spring Modulith 2.1, ArchUnit 1.5, MapStruct 1.6
