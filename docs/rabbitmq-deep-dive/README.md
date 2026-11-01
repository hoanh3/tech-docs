# RabbitMQ chuyên sâu: cơ chế và use case

Bộ tài liệu đi từ mô hình dữ liệu (queue vs log) và mô hình định tuyến AMQP, qua các cơ chế độ tin cậy và vận hành của RabbitMQ 4.x, tới phân tích từng cụm use case mà RabbitMQ xử lý tốt hơn (và kém hơn) Kafka, Pulsar, NATS JetStream, Redis Streams, SQS/SNS. Viết cho backend engineer 2–5 năm kinh nghiệm đã từng publish/consume message. Ví dụ dùng Java 21 + Spring Boot 4.1 / Spring AMQP 4.1. 15 chương và 4 phụ lục, đọc hết khoảng 3–4 giờ.

## Mục lục

| # | Chương | Luận điểm chính | Trạng thái |
|---|--------|-----------------|------------|
| 0 | [Tổng quan](./00-overview.md) | Bản đồ khái niệm, đường đọc, phạm vi và quy ước | final |
| | **Phần I — Nền tảng** | | |
| 1 | [RabbitMQ là loại broker gì — queue vs log, smart broker, và bản đồ đối thủ](./01-broker-model.md) | Khác biệt cốt lõi giữa RabbitMQ và Kafka nằm ở mô hình dữ liệu, không nằm ở hiệu năng | final |
| 2 | [Mô hình định tuyến AMQP 0-9-1 — exchange, binding, queue](./02-amqp-routing-model.md) | Topology (exchange + binding) mới là hợp đồng thật giữa producer và consumer | final |
| 3 | [Ba loại queue — classic, quorum, stream](./03-queue-types.md) | Từ 4.0 trở đi, quorum queue là mặc định đúng cho mọi dữ liệu không được phép mất | final |
| | **Phần II — Độ tin cậy & vận hành** | | |
| 4 | [Không mất message — publisher confirm, consumer ack, persistence, idempotency](./04-delivery-guarantees.md) | RabbitMQ chỉ cho at-least-once khi có đủ cả bốn điều kiện: durable queue (quorum queue hoặc classic với persistent message), publisher confirm, manual ack sau khi xử lý xong, và không có đường mất do định tuyến | final |
| 5 | [Tiêu thụ — prefetch, concurrency, thứ tự, consumer timeout](./05-consumer-flow.md) | Prefetch là núm vặn quan trọng nhất của hiệu năng consumer, và lệch xa giá trị đúng theo hướng nào cũng phải trả giá | final |
| 6 | [Khi message không xử lý được — reject, TTL, length limit, dead-lettering, retry](./06-failure-handling-dlx.md) | RabbitMQ không có retry miễn phí | final |
| 7 | [Flow control & giới hạn tài nguyên](./07-flow-control-resources.md) | RabbitMQ không phải nơi giữ backlog dài hạn | final |
| 8 | [Cluster, HA và đa trung tâm dữ liệu](./08-clustering-ha.md) | Cluster RabbitMQ được thiết kế cho LAN | final |
| 9 | [Vận hành production — quan sát, bảo mật, Kubernetes](./09-operations.md) | Management UI không thay được hệ thống giám sát | final |
| | **Phần III — Use case & so sánh** | | |
| 10 | [Use case — task queue & xử lý job nền](./10-usecase-task-queue.md) | Từ khi Kafka 4.2 đưa share group lên production-ready, khác biệt giữa hai bên không còn nằm ở việc ack từng message | final |
| 11 | [Use case — định tuyến linh hoạt, fan-out có chọn lọc, multi-tenant](./11-usecase-routing-fanout.md) | RabbitMQ lọc ở broker, nên thêm một subscriber chỉ tốn một binding | final |
| 12 | [Use case — giao tiếp giữa service — command, request-reply, orchestration](./12-usecase-service-messaging.md) | Command ("làm X", đúng một bên xử lý, cần kết quả) hợp với RabbitMQ; event ("X đã xảy ra", nhiều bên đọc, có thể cần đọc lại) hợp với log | final |
| 13 | [Use case — IoT, thiết bị và đa giao thức (MQTT, STOMP, AMQP 1.0)](./13-usecase-iot-multiprotocol.md) | Lợi thế riêng của RabbitMQ trong IoT là một broker vừa nhận MQTT từ thiết bị vừa phục vụ AMQP cho backend | final |
| 14 | [Use case — thứ tự theo key, replay và RabbitMQ Streams — khi nào khỏi cần Kafka](./14-usecase-ordering-streams.md) | Ở quy mô vừa, RabbitMQ Streams và super stream đủ cho replay và fan-out lớn mà không cần dựng thêm Kafka | final |
| 15 | [Khi nào KHÔNG dùng RabbitMQ — anti-use-case, ma trận quyết định, kiến trúc lai](./15-decision-matrix.md) | "RabbitMQ hay Kafka" thường là câu hỏi sai | final |

## Đường đọc

- **Học tuần tự**: 0 → 1 → 2 → … → 15
- **Đang chọn công nghệ**: 1 → 15 → chương use case tương ứng (10–14)
- **Đang gặp sự cố production**: bảng triệu chứng ở [0.3.3](./00-overview.md#033-đang-gặp-sự-cố-production) → mục N.6 của chương tương ứng
- **Ôn phỏng vấn Senior/Architect**: 1 → 3 → 4 → 5 → mục N.4 và N.7 của các chương còn lại

## Phụ lục

- [A. Thuật ngữ](./appendix-a-glossary.md)
- [B. Nguồn tham khảo](./appendix-b-references.md)
- [C. Bảng tra nhanh: arguments, policy, config](./appendix-c-quick-reference.md)
- [D. Ghi chú bảo trì](./appendix-d-maintenance.md)

---
**Phiên bản**: 1.0 · **Cập nhật**: 2026-10-09
**Áp dụng cho**: RabbitMQ 4.3.x (GA mới nhất 4.3.6 tại 2026-10; phần lớn nội dung đúng cho 4.0–4.3, khác biệt theo phiên bản được ghi rõ), Spring Boot 4.1 / Spring AMQP 4.1, Java 21; so sánh với Kafka 4.3.0
