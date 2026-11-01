# D. Ghi chú bảo trì

Phụ lục này trả lời câu hỏi mà người bảo trì nào cũng sẽ gặp: phần nào của bộ tài liệu có khả năng đã sai vào lúc bạn đọc.

## Nội dung dễ lỗi thời nhất

| Nội dung | Ở đâu | Vì sao lỗi thời | Kiểm lại khi |
|---|---|---|---|
| Phiên bản Spring Framework 7.0 / Boot 4.1 | 0.1, 3.3, 6.2.4 | Spring phát hành minor mỗi khoảng nửa năm | Mỗi lần nâng version Spring |
| Mặc định proxy của Spring Boot (`spring.aop.proxy-target-class=true`) | 6.2.4, 3.5 | Mặc định có thể đổi giữa các major | Nâng major Spring Boot |
| Ngữ nghĩa `@TransactionalEventListener`, `fallbackExecution` | 10.2.4 | API có thể được bổ sung thuộc tính | Nâng major Spring Framework |
| Circular reference bị cấm mặc định | 3.6 | Mặc định của Boot | Nâng major Spring Boot |
| Cơ chế provider của SLF4J 2.x | 7.2.5 | Thư viện bên thứ ba | Nâng major SLF4J |
| JDK LTS hiện hành (JDK 25) | 0.1 | JDK LTS mới mỗi hai năm | Mỗi bản LTS |

## Claim chưa xác minh

| Claim | Ở đâu | Cách viết hiện tại |
|---|---|---|
| JEP 468 (derived record creation) đã vào bản JDK nào | 4.2.4 | Chỉ nêu JEP tồn tại; không dùng trong code |
| Tên viết tắt SOLID do Michael Feathers đặt | 3.2.6 | "thường được cho là", kèm ghi chú chưa tìm được nguồn gốc |
| Con số 16/23 của Norvig, từng chữ trên slide gốc | 2.1 | Dẫn theo norvig.com, ghi rõ chưa đối chiếu từng chữ |
| `Collections.unmodifiableList` là Decorator hay Proxy | 6.2.2 | Trình bày như câu hỏi không có lời giải có thẩm quyền |
| JDBC `DriverManager` như ví dụ Bridge | — | Đã loại khỏi bộ tài liệu |
| Annotation `@Proxyable` trong Spring 7.0 | — | Đã loại khỏi bộ tài liệu |

## Chủ đề cố ý không đưa vào

| Chủ đề | Lý do |
|---|---|
| Architectural pattern (microservices, CQRS, event sourcing, hexagonal) | Phạm vi toàn hệ thống, cần một bộ tài liệu riêng |
| DDD tactical pattern | Phụ thuộc mô hình domain, không phải cơ chế ngôn ngữ |
| Concurrency pattern, reactive | Lực chính là hiệu năng và tính đúng đắn đồng thời, khác trục của bộ này |
| Message broker, Enterprise Integration Patterns | Ranh giới là process; chương 10 dừng ở outbox |
| JIT, bytecode, chi phí dispatch có số liệu | Cần benchmark có nguồn; bộ này chỉ nói định tính |
| Prototype, Flyweight, Interpreter, Memento | Xem lý do trong phụ lục C |

## Cách cập nhật

Trạng thái làm việc nằm trong `.techdoc/`: `plan.md` (ranh giới từng chương, luận điểm, phán quyết scope), `glossary.md` (thuật ngữ chuẩn; phụ lục A sinh từ đây), `claims.md` (mọi claim cần nguồn; phụ lục B sinh từ đây). Khi sửa một chương, đọc `plan.md` và `glossary.md` trước, rồi chạy `.claude/scripts/check_consistency.py` trên thư mục này.
