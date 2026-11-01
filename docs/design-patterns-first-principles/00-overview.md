---
title: Tổng quan
chapter: 0
status: final
updated: 2026-09-23
---

# 0. Tổng quan

## 0.1 Bộ tài liệu này dành cho ai

Bộ tài liệu viết cho backend engineer có khoảng 2–5 năm kinh nghiệm, viết OOP thành thạo (Java, Kotlin hoặc C#), đã dùng Spring hoặc một DI framework tương tự, và biết tên một số pattern GoF nhưng mới ở mức nhận ra chúng trong code. Bộ tài liệu không giải thích lại cú pháp OOP. Nó giải thích những thứ nằm dưới pattern: dynamic dispatch, vì sao composition linh hoạt hơn inheritance, closure là gì về bản chất.

Mục tiêu không phải là thuộc 23 pattern. Mục tiêu là khi gặp một bài toán thiết kế, bạn tự suy ra được cần cô lập cái gì, bằng cơ chế nào, và trả giá bằng gì. Nếu kết quả trùng với một pattern có tên, tốt; nếu kết quả là "không cần pattern", càng tốt.

Code mẫu viết bằng Java 21, ví dụ framework dùng Spring Framework 7.0 / Spring Boot 4.1. Đọc hết mất khoảng 5–6 giờ.

## 0.2 Bản đồ khái niệm

Bộ tài liệu đi theo ba tầng: **lực** (vì sao cần tách) → **cơ chế** (ngôn ngữ cho những công cụ gì để tách) → **pattern** (những cách tách lặp lại), rồi quay lại phản biện chính các pattern.

```mermaid
flowchart TD
  F["Lực thiết kế<br/>trục thay đổi (1)"] --> C["coupling / cohesion<br/>information hiding (1)"]
  C --> I["indirection (1)"]
  L["Cơ chế ngôn ngữ (2)<br/>dispatch · composition · closure · sum type"] --> I
  I --> D["Hướng phụ thuộc (3)<br/>DIP · DI · composition root"]
  D --> K["Tạo object (4)"]
  I --> B["Hành vi thay đổi (5)<br/>Strategy · Template Method · Command"]
  I --> W["Bọc hành vi (6)<br/>Decorator · Proxy · Chain"]
  W --> R["Ranh giới (7)<br/>Adapter · Facade · Bridge"]
  B --> S["Trạng thái (8)<br/>State · state machine"]
  L --> T["Cấu trúc cây (9)<br/>Composite · Visitor · Iterator"]
  B --> E["Sự kiện (10)<br/>Observer · Mediator"]
  K & B & W & R & S & T & E --> X["Khi pattern gây hại (11)"]
  X --> Z["Case study (12)"]
  I -. "linh hoạt ↔ dễ đọc / dễ debug" .- X
  W -. "không sửa code ↔ hành vi ẩn" .- D
  E -. "decoupling tĩnh ↔ coupling thời gian, thứ tự ẩn" .- B
  S -. "exhaustiveness ↔ mở rộng từ bên ngoài" .- T
```

Các đường nét đứt là những trade-off lặp lại xuyên bộ, và mọi bảng ở mục N.4 của từng chương là một phiên bản cụ thể của một trong bốn trục đó:

| Trục trade-off | Một phía | Phía kia | Chương chính |
|---|---|---|---|
| Linh hoạt ↔ dễ đọc | Indirection cho phép thay thế | Người đọc phải tìm implementation thật | 1, 11 |
| Coupling tĩnh ↔ coupling động | Compiler kiểm tra được | Thứ tự, thời gian, lỗi không ai kiểm tra | 1, 6, 10 |
| Thêm case ↔ thêm operation | Hierarchy mở, dynamic dispatch | Sealed type, switch exhaustive | 2, 8, 9 |
| Compile-time safety ↔ runtime flexibility | Sealed, constructor injection | Plugin, proxy sinh lúc runtime | 2, 3, 6 |

## 0.3 Đường đọc đề xuất

### 0.3.1 Học tuần tự

Đọc [1](./01-forces-and-indirection.md) → [2](./02-language-mechanisms.md) → [3](./03-dependency-direction.md) theo thứ tự, vì mọi chương sau dùng khái niệm của ba chương này. Sau đó đọc 4 → 10 theo thứ tự bất kỳ, rồi [11](./11-when-patterns-hurt.md) và [12](./12-case-study.md).

### 0.3.2 Ôn phỏng vấn Senior

[1](./01-forces-and-indirection.md) → [2](./02-language-mechanisms.md) → [3](./03-dependency-direction.md), rồi mục N.4 (trade-off) và N.7 (câu hỏi) của các chương 4–10, rồi [11](./11-when-patterns-hurt.md). Các câu hỏi ở N.7 chỉ ghi ý chính cần có, không phải đáp án đầy đủ. Nếu không tự nói được lý do cho một ý, hãy đọc lại mục N.2 của chương đó.

### 0.3.3 Đang gặp vấn đề trong code thật

Bắt đầu từ triệu chứng:

| Triệu chứng | Đọc |
|---|---|
| `@Transactional` hoặc `@Cacheable` "không chạy" | [6.6](./06-wrapping-behavior.md#66-lỗi-thường-gặp-trong-production), rồi 6.2.4 |
| Email/thông báo được gửi cho đơn đã rollback | [10.6](./10-events-observer-mediator.md#106-lỗi-thường-gặp-trong-production), rồi 10.2.4 |
| Mỗi lần thêm một loại X phải sửa hàng chục file | [1.6](./01-forces-and-indirection.md#16-lỗi-thường-gặp-trong-production), rồi chương 5 hoặc 9 |
| Nâng version SDK đối tác làm vỡ nhiều chỗ | [7.6](./07-boundaries-adapter-facade-bridge.md#76-lỗi-thường-gặp-trong-production) |
| Test chập chờn, pass riêng nhưng fail cả suite | [4.6](./04-object-creation.md#46-lỗi-thường-gặp-trong-production) |
| Đơn bị giao dù đã hủy, webhook trùng gây lỗi | [8.6](./08-state-and-state-machines.md#86-lỗi-thường-gặp-trong-production) |
| Codebase đầy interface một implementation, người mới mất cả tuần | [11.6](./11-when-patterns-hurt.md#116-lỗi-thường-gặp-trong-production) |
| Ứng dụng không start vì vòng phụ thuộc | [3.6](./03-dependency-direction.md#36-lỗi-thường-gặp-trong-production) |

## 0.4 Phạm vi & non-goals

Bộ tài liệu bao phủ 19 trong 23 pattern GoF ở mức phân tích sâu, nhóm theo câu hỏi thiết kế thay vì theo phân loại creational/structural/behavioral. Bốn pattern còn lại có một dòng trong [phụ lục C](./appendix-c-gof-index.md) cùng lý do không đi sâu.

Những gì **không** có ở đây:

- **Architectural pattern**: microservices, CQRS, event sourcing, hexagonal/clean architecture. Chương 3 chạm vào DIP và chương 10 chạm vào "port", nhưng dừng ở mức class và module.
- **DDD tactical pattern**: aggregate, repository theo nghĩa DDD, anti-corruption layer.
- **Concurrency pattern**: thread pool, actor, reactive stream, backpressure.
- **Enterprise Integration Patterns** và message broker: chương 10 dừng ở event bus trong process và outbox.
- **UML chuẩn** và pattern riêng của frontend (MVVM, React hooks).
- **Chi tiết JIT, bytecode**: dynamic dispatch được giải thích bằng mô hình vtable khái niệm, không phải cách HotSpot thực sự tối ưu.

## 0.5 Quy ước trong tài liệu

**Cấu trúc chương.** Mọi chương 1–12 có cùng bảy mục: khái niệm & bài toán gốc, cơ chế, ví dụ, trade-off, best practices, lỗi production, câu hỏi Senior. Mỗi chương có một **luận điểm** in đậm ở đầu: một nhận định có thể sai, và cả chương là lập luận bảo vệ nó.

**Thuật ngữ.** Giữ nguyên tiếng Anh (coupling, dispatch, composition) để bạn tra cứu được thêm. Lần đầu xuất hiện trong mỗi chương, thuật ngữ link về [phụ lục A](./appendix-a-glossary.md).

**Mức độ chắc chắn.** Câu có nguồn được dẫn trong mục "Nguồn tham khảo" của chương và trong [phụ lục B](./appendix-b-references.md). Câu đánh dấu "quan điểm cá nhân" là ý kiến của tác giả, thường đi kèm điều kiện khiến tác giả đổi ý. Câu viết "tôi chưa xác nhận được" là thông tin chưa kiểm chứng được tại thời điểm viết; danh sách đầy đủ nằm ở [phụ lục D](./appendix-d-maintenance.md).

**Bảng trade-off.** Mọi bảng có cột "Khi nào thắng" và "Khi nào thua". Một lựa chọn không có điều kiện thua là một lựa chọn chưa được nghĩ kỹ.

**Code.** Java 21, ưu tiên record và sealed type. Snippet thường lược bỏ import; khi nhiều type `public` nằm chung một khối, mỗi type thuộc một file riêng. Tên như "AcmePay" và các số liệu tải trong mục "Ví dụ thực tế" là tình huống giả định để đặt quyết định vào bối cảnh, không phải số đo thật.
