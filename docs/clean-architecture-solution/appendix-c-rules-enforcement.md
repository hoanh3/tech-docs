---
title: "Phụ lục C — Bảng tra quy tắc → cách enforce"
status: final
updated: 2026-10-11
---

# Phụ lục C. Bảng tra quy tắc → cách enforce

Mỗi dòng là một quy tắc kiến trúc rút ra từ bộ tài liệu, cách biến nó thành thứ máy kiểm tra được, và chương giải thích vì sao quy tắc đó tồn tại. Bảng này không đưa ra khẳng định mới: mọi API trong cột "Cách enforce" đã được xác minh trong claim ledger.

## Trong một service

| Quy tắc | Cách enforce | Chương sở hữu |
|---|---|---|
| Lõi (domain, application) không phụ thuộc framework và JPA | ArchUnit `noClasses().that().resideInAnyPackage("..domain..", "..application..").should().dependOnClassesThat().resideInAnyPackage("org.springframework..", "jakarta.persistence..")` | [2](./02-dependency-rule.md), [8](./08-code-organization-enforcement.md) |
| Hướng phụ thuộc vào trong giữa domain, application, adapter | ArchUnit `onionArchitecture()` với `domainModels`, `domainServices`, `applicationServices`, `adapter`, kèm `withOptionalLayers(true)` khi có layer chưa dùng | [8](./08-code-organization-enforcement.md) |
| Không có chu trình giữa package | Rule chu trình của ArchUnit; với codebase cũ dùng `FreezingArchRule.freeze(...)` | [2](./02-dependency-rule.md), [14](./14-legacy-migration.md) |
| Adapter không bị gọi trực tiếp từ ngoài | Class adapter `package-private`, chỉ interface port là public (compiler kiểm tra) | [2](./02-dependency-rule.md), [8](./08-code-organization-enforcement.md) |
| Port không kế thừa interface framework | Rule ArchUnit cấm class trong `..application.port..` phụ thuộc `org.springframework.data..` | [6](./06-adapters-frameworks.md) |
| Domain không có setter công khai cho field tham gia invariant | Rule ArchUnit cấm gọi method `set*` của package domain từ ngoài domain | [5](./05-entities-domain-model.md) |
| Đo mức tuân thủ SDP/SAP | `ArchitectureMetrics.componentDependencyMetrics(...)` xuất Ca, Ce, I, A, D trong CI | [2](./02-dependency-rule.md) |
| Rule kiến trúc thực sự kiểm tra được điều gì đó | Canary test cố ý vi phạm cho mỗi module; ArchUnit mặc định fail khi tập kiểm tra rỗng (`failOnEmptyShould`) | [8](./08-code-organization-enforcement.md) |
| Checked exception không làm commit dữ liệu nửa vời | `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)` (Spring 6.2+), hoặc chỉ dùng unchecked exception trong lõi | [7](./07-crossing-boundaries.md) |
| Mapper không bỏ sót field | MapStruct `unmappedTargetPolicy = ReportingPolicy.ERROR`; test round-trip cho mỗi adapter persistence | [6](./06-adapters-frameworks.md) |
| Entity không đi ra tới controller | `spring.jpa.open-in-view=false` để vi phạm lộ thành lỗi; rule cấm controller trả kiểu có `@Entity` | [2](./02-dependency-rule.md) |

## Giữa các module và service

| Quy tắc | Cách enforce | Chương sở hữu |
|---|---|---|
| Module chỉ dùng API public của module khác | Spring Modulith `ApplicationModules.of(App.class).verify()` | [8](./08-code-organization-enforcement.md), [9](./09-components-to-services.md) |
| Phụ thuộc giữa module được khai báo tường minh | `@ApplicationModule(allowedDependencies = ...)` trong `package-info.java`; `@NamedInterface` cho phần nội bộ được mở | [8](./08-code-organization-enforcement.md) |
| Mỗi module chỉ ghi dữ liệu của mình | Schema PostgreSQL riêng + DB user chỉ có quyền trên schema đó | [12](./12-data-ownership.md) |
| SDK của hệ thống ngoài không lọt khỏi adapter/ACL | Rule ArchUnit cấm package ngoài adapter phụ thuộc package SDK, kèm `.because("ADR-...")` | [10](./10-bounded-context.md), [13](./13-how-much-architecture.md) |
| Integration event không mất khi process chết | Transactional outbox ghi cùng transaction; alert khi số dòng outbox chưa gửi tăng | [11](./11-integration.md) |
| Consumer xử lý trùng an toàn | Bảng processed messages, `INSERT ... ON CONFLICT DO NOTHING` trong cùng transaction | [11](./11-integration.md) |
| Hợp đồng giữa service không bị phá vỡ âm thầm | Consumer-driven contract test (Pact) trong CI của provider | [11](./11-integration.md) |
| Read model không bị event cũ ghi đè | Upsert có điều kiện theo version của aggregate nguồn | [12](./12-data-ownership.md) |
| Mỗi quyết định kiến trúc quan trọng được kiểm tra liên tục | Một fitness function cho mỗi ADR, liên kết bằng `.because("ADR-NNN: ...")` | [13](./13-how-much-architecture.md) |
