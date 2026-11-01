# Thư viện tài liệu kỹ thuật

Bốn bộ tài liệu về kiến trúc và hệ thống backend, viết bằng tiếng Việt cho backend engineer từ 2 đến 6 năm kinh nghiệm. Ví dụ code dùng Java và Spring Boot. Mỗi bộ đứng độc lập, có chương tổng quan, gợi ý đường đọc theo tình huống và phụ lục thuật ngữ, nguồn tham khảo.

| Bộ tài liệu | Nội dung | Quy mô |
|-------------|----------|--------|
| [Design Pattern từ bản chất](design-patterns-first-principles/README.md) | Suy ra design pattern từ lực thiết kế và cơ chế ngôn ngữ thay vì học thuộc catalog GoF | 12 chương · ~5–6 giờ |
| [Clean Architecture: từ bản chất đến solution architecture](clean-architecture-solution/README.md) | Dependency Rule, use case, adapter; rồi modular monolith, bounded context, tích hợp, migrate legacy | 15 chương · ~3 giờ |
| [Event-Driven DDD](event-driven-ddd/README.md) | Mô hình hoá quanh domain event và vận hành trên hệ phân tán: outbox, idempotency, saga, Event Sourcing, CQRS | 15 chương · ~4–5 giờ |
| [RabbitMQ chuyên sâu](rabbitmq-deep-dive/README.md) | Mô hình định tuyến AMQP, độ tin cậy, vận hành RabbitMQ 4.x và so sánh theo use case với Kafka, NATS, SQS | 15 chương · ~3–4 giờ |

## Gợi ý thứ tự đọc

Các bộ tài liệu dựa vào nhau theo thứ tự từ nhỏ đến lớn:

1. **Design Pattern**: lực thiết kế và hướng phụ thuộc ở mức class.
2. **Clean Architecture**: cùng nguyên lý đó ở mức service và hệ thống.
3. **Event-Driven DDD**: thiết kế giao tiếp bất đồng bộ giữa các boundary.
4. **RabbitMQ**: một broker cụ thể để hiện thực phần giao tiếp đó.

Nếu đã nắm phần nền, có thể vào thẳng bộ đang cần.
