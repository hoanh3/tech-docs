---
title: Tổng quan
chapter: 0
status: final
updated: 2026-10-11
---

# 0. Tổng quan

> **Tóm tắt** — Bộ tài liệu này dạy một cách nghĩ, không dạy một cấu trúc thư mục. Nó bắt đầu từ câu hỏi kiến trúc tối ưu cho cái gì, suy ra Dependency Rule từ cơ chế compile-time, rồi áp cùng nguyên lý đó ở hai tầng: bên trong một service (use case, entity, adapter, transaction, enforce) và giữa các service (mức boundary, bounded context, tích hợp, dữ liệu, mức kiến trúc vừa đủ, migrate). Chương này cho biết bộ tài liệu dành cho ai, các chương nối với nhau thế nào, đọc theo đường nào và cái gì *không* có ở đây.

## 0.1 Bộ tài liệu này dành cho ai

Người đọc mục tiêu là backend engineer 3–6 năm kinh nghiệm, đã làm Spring Boot theo kiểu layered (controller → service → repository) và đã từng gặp một service class phình to mà không ai dám sửa. Người đọc này đang hướng tới vai trò tech lead hoặc solution architect: cần ra quyết định về ranh giới module và service, và cần bảo vệ quyết định đó bằng lập luận.

Bộ tài liệu giả định bạn đã biết SOLID, dependency injection và các pattern GoF. Phần này được trình bày trong bộ [Design Pattern từ bản chất](../design-patterns-first-principles/README.md), và ở đây chỉ link sang. Bộ tài liệu không giả định bạn đã biết DDD: các khái niệm cần thiết (bounded context, context map, aggregate ở mức tối thiểu) được giới thiệu khi cần.

"Solution architecture" ở đây có nghĩa là *áp dụng kiến trúc ở tầng hệ thống*: ranh giới, tích hợp, dữ liệu, tiến hóa. Nó không bao gồm toàn bộ vai trò Solution Architect (pre-sales, quản lý stakeholder, ước tính chi phí).

## 0.2 Bản đồ khái niệm

```mermaid
flowchart TB
  CC["Chi phí thay đổi (ch1)"] --> PD["Policy vs detail, level (ch1)"]
  PD --> DR["Dependency Rule (ch2)"]
  DR --> FAM["Họ kiến trúc: Hexagonal / Onion / Clean (ch3)"]
  DR --> UC["Use case + port (ch4)"]
  UC --> EN["Entity / domain model (ch5)"]
  UC --> AD["Adapter (ch6)"]
  UC --> XB["Transaction, lỗi, cross-cutting (ch7)"]
  AD --> ENF["Đóng gói + enforce (ch8)"]
  DR -. "cùng nguyên lý, mức khác" .-> SVC["Mức boundary: module / service (ch9)"]
  SVC --> BC["Bounded context (ch10)"]
  BC --> INT["Tích hợp (ch11)"]
  BC --> DATA["Sở hữu dữ liệu (ch12)"]
  ENF --> HOW["Bao nhiêu là đủ (ch13)"]
  HOW --> MIG["Migrate legacy (ch14)"]
  MIG --> CASE["Case study (ch15)"]
  AD <-->|"trade-off: độc lập ↔ chi phí mapping"| EN
  SVC <-->|"trade-off: deploy độc lập ↔ chi phí phân tán"| INT
  HOW <-->|"trade-off: boundary đầy đủ ↔ tốc độ ban đầu"| FAM
```

Sơ đồ có hai loại cạnh. Cạnh liền là quan hệ "cần hiểu cái này trước". Cạnh hai chiều là các trade-off xuyên suốt, và mỗi trade-off đó là khung cho mục N.4 của các chương liên quan:

- Độ cô lập của lõi ↔ chi phí mapping (chương 6, 13).
- Boundary đầy đủ ↔ tốc độ giao tính năng ban đầu (chương 13).
- Mức boundary cao hơn ↔ chi phí phân tán và nhất quán (chương 9, 11, 12).
- Rich domain model ↔ sự đơn giản của transaction script (chương 5).
- Coupling thời gian (sync) ↔ eventual consistency (async) (chương 11).

Mạch chính của bộ tài liệu là: Dependency Rule ở chương 2 được dùng lại *nguyên vẹn* ở chương 9–12, chỉ khác mức hiện thực boundary.

## 0.3 Đường đọc đề xuất

**Học tuần tự (khoảng 3 giờ):** 1 → 2 → 3 → … → 15. Chương 1–3 nên đọc theo thứ tự, vì các chương sau dùng lại khái niệm của chúng mà không giải thích lại.

**Đang refactor một service cụ thể:** 1 → 2 → 4 → 6 → 7 → 8 → 14. Đọc mục N.6 (lỗi production) của chương 6 và 7 trước nếu đang có sự cố.

**Đang thiết kế hệ thống mới hoặc được hỏi "có nên tách microservices không":** 2 → 9 → 10 → 11 → 12 → 13, rồi chương 15 để xem các quyết định được đưa ra theo thời gian thế nào.

**Đang gặp sự cố production liên quan kiến trúc:** đi thẳng vào mục N.6 của chương phù hợp:

| Triệu chứng | Đi tới |
|---|---|
| Nâng cấp framework làm vỡ test nghiệp vụ | 1.6 |
| `LazyInitializationException` / truy vấn ẩn khi serialize | 2.6 |
| Đặt trùng dù đã kiểm tra | 5.6 |
| N+1 sau khi tách mô hình, mất cập nhật | 6.6 |
| Dữ liệu nửa vời, cạn connection pool | 7.6 |
| Rule kiến trúc xanh mà vẫn vi phạm | 8.6 |
| Phải deploy nhiều service cùng lúc | 9.6 |
| Trừ tiền mà trạng thái không cập nhật, xử lý trùng | 11.6 |
| Báo cáo sai âm thầm, read model lệch | 12.6 |

**Ôn phỏng vấn Senior/Architect:** 2 → 3 → 9 → 13, rồi mục N.7 của mọi chương.

## 0.4 Phạm vi & non-goals

Bộ tài liệu bao gồm kiến trúc backend, từ cấu trúc bên trong một service đến ranh giới giữa các service, với ví dụ bằng Java 21, Spring Boot 4.1, Spring Modulith 2.1 và ArchUnit 1.5.

Những thứ **không** có ở đây:

- **Kiến trúc frontend, mobile, Android.** Nguyên lý tương tự nhưng ràng buộc khác.
- **SOLID, DI, pattern GoF.** Xem [bộ Design Pattern từ bản chất](../design-patterns-first-principles/README.md).
- **Nội tại message broker** (ack, prefetch, quorum queue). Xem [bộ RabbitMQ chuyên sâu](../rabbitmq-deep-dive/README.md).
- **Triển khai đầy đủ event sourcing / CQRS** (event store, projection framework). Chương 12 chỉ bàn chúng như lựa chọn kiến trúc.
- **DDD tactical chi tiết** (thiết kế và sizing aggregate). Chương 5 chỉ dùng tới mức "cái gì nằm ở lớp entity".
- **Hạ tầng:** Kubernetes, service mesh, cấu hình API gateway.
- **TOGAF, framework enterprise architecture, chứng chỉ;** các phần không kỹ thuật của vai trò Solution Architect.

## 0.5 Quy ước trong tài liệu

**Thuật ngữ** giữ tiếng Anh (port, adapter, boundary, bounded context…). Lần đầu xuất hiện trong mỗi chương, thuật ngữ được giải thích ngắn và link về [phụ lục A](./appendix-a-glossary.md).

**Mỗi chương có một luận điểm** in đậm dưới phần tóm tắt. Đó là một khẳng định có thể sai, và cả chương lập luận cho nó. Phần nào là quan điểm của bộ tài liệu được ghi rõ ("Quan điểm của bộ tài liệu này…"). Ở những chỗ ngành chưa thống nhất (ví dụ monolith-first so với microservices-first ở chương 9), cả hai phe được trình bày.

**Bảng trade-off** ở mục N.4 luôn có cột "khi nào thắng" và "khi nào thua", kèm một khuyến nghị và điều kiện làm thay đổi khuyến nghị đó.

**Mức độ chắc chắn:** sự kiện bên ngoài (năm xuất bản, phiên bản, API) đều có nguồn ở cuối chương và ở [phụ lục B](./appendix-b-references.md). Những điểm chưa xác minh được viết kèm rào đón ("chưa được xác minh", "thường được dẫn là") và liệt kê ở [phụ lục D](./appendix-d-maintenance.md). Số liệu trong ví dụ (3.000 lịch hẹn/ngày, 40 chi nhánh) là bối cảnh giả định của hệ thống phòng khám dùng xuyên suốt, không phải dữ liệu đo.

**Domain ví dụ** xuyên suốt là hệ thống đặt lịch và thanh toán cho chuỗi phòng khám, với các module `scheduling`, `payment`, `notification`, `catalog`, `reporting`.
