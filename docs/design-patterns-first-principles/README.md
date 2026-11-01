# Design Pattern từ bản chất

Bộ tài liệu đi từ lực thiết kế và cơ chế ngôn ngữ để *suy ra* design pattern thay vì học thuộc catalog. Viết cho backend engineer 2–5 năm kinh nghiệm đã quen OOP và DI framework. Code mẫu Java 21, ví dụ framework Spring. 12 chương và 4 phụ lục, đọc hết khoảng 5–6 giờ.

## Mục lục

| # | Chương | Luận điểm chính | Trạng thái |
|---|--------|-----------------|------------|
| 0 | [Tổng quan](./00-overview.md) | Bản đồ khái niệm, đường đọc, phạm vi và quy ước | final |
| 1 | [Lực thiết kế và cái giá của indirection](./01-forces-and-indirection.md) | Mọi pattern là một khoản vay indirection | final |
| 2 | [Nguyên liệu ngôn ngữ: dispatch, composition, closure, sum type](./02-language-mechanisms.md) | Phần lớn *hình dạng class* của pattern GoF là hệ quả giới hạn của C++ thời 1994 | final |
| 3 | [Hướng phụ thuộc: DIP, DI và Service Locator](./03-dependency-direction.md) | Hướng phụ thuộc quan trọng hơn cơ chế nối phụ thuộc: DIP là quyết định thiết kế, DI container chỉ là tiện ích thực thi nó | final |
| 4 | [Tạo object: Factory, Builder, Singleton](./04-object-creation.md) | Trong ứng dụng có DI container, Singleton tự viết hầu như luôn là dấu hiệu thiết kế sai, Abstract Factory chỉ đáng viết khi họ object được chọn theo dữ liệu của từng request | final |
| 5 | [Hành vi thay đổi được: Strategy, Template Method, Command](./05-varying-behavior.md) | Trong Java hiện đại, mặc định đặt phần thay đổi vào function | final |
| 6 | [Bọc thêm hành vi: Decorator, Proxy, Chain of Responsibility](./06-wrapping-behavior.md) | Decorator và Proxy là cùng một cấu trúc | final |
| 7 | [Ranh giới: Adapter, Facade, Bridge](./07-boundaries-adapter-facade-bridge.md) | Adapter ở ranh giới với code bạn không sở hữu là indirection rẻ nhất mà lợi nhất | final |
| 8 | [Hành vi theo trạng thái: State và state machine](./08-state-and-state-machines.md) | Với Java 21, sealed type + switch exhaustive nên là mặc định thay cho State pattern kiểu GoF | final |
| 9 | [Cấu trúc cây: Composite, Visitor, Iterator](./09-trees-composite-visitor.md) | Visitor là lời giải cho một giới hạn ngôn ngữ phần lớn đã được gỡ | final |
| 10 | [Phản ứng với sự kiện: Observer, Mediator, event bus](./10-events-observer-mediator.md) | Observer đổi coupling tĩnh (dễ thấy) lấy coupling động (khó thấy) | final |
| 11 | [Khi pattern gây hại](./11-when-patterns-hurt.md) | Pattern thừa gây hại lâu dài hơn pattern thiếu: thiếu thì refactor thêm vào được, thừa thì hiếm ai dám gỡ | final |
| 12 | [Case study: để pattern tự xuất hiện](./12-case-study.md) | Nếu thiết kế theo lực thay đổi thật, pattern xuất hiện muộn hơn và ít hơn người ta tưởng | final |

## Đường đọc

- **Học tuần tự**: 0 → 1 → 2 → 3 → 4 … → 12
- **Ôn phỏng vấn Senior**: 1 → 2 → 3 → mục N.4 và N.7 của các chương 4–10 → 11
- **Đang gặp vấn đề trong code thật**: bảng triệu chứng ở [0.3.3](./00-overview.md#033-đang-gặp-vấn-đề-trong-code-thật) → mục N.6 của chương tương ứng

## Phụ lục

- [A. Thuật ngữ](./appendix-a-glossary.md)
- [B. Nguồn tham khảo](./appendix-b-references.md)
- [C. Bảng tra 23 pattern GoF](./appendix-c-gof-index.md)
- [D. Ghi chú bảo trì](./appendix-d-maintenance.md)

---
**Phiên bản**: 1.0 · **Cập nhật**: 2026-09-23
**Áp dụng cho**: Java 21 (JDK 25 là LTS hiện hành), Spring Framework 7.0 / Spring Boot 4.1
