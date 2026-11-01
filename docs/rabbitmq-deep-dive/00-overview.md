---
title: Tổng quan
chapter: 0
status: final
updated: 2026-10-09
---

# 0. Tổng quan

> **Tóm tắt** — Bộ tài liệu đi từ mô hình dữ liệu (queue vs log) và mô hình định tuyến AMQP, qua các cơ chế độ tin cậy và vận hành của RabbitMQ 4.x, tới phân tích từng cụm use case mà RabbitMQ xử lý tốt hơn hoặc kém hơn Kafka, Pulsar, NATS JetStream, Redis Streams và SQS/SNS. Chương này chỉ điều hướng: bộ tài liệu dành cho ai, đọc theo đường nào, và chủ động không đề cập gì.

## 0.1 Bộ tài liệu này dành cho ai

Backend engineer có 2–5 năm kinh nghiệm, đã từng publish/consume message (qua Spring AMQP, Kafka client hoặc tương tự), hiểu transaction DB, HTTP và retry cơ bản. Bộ tài liệu không giải thích "message queue là gì" hay "vì sao cần async". Nó giải thích những thứ người đọc ở trình độ này thường hiểu sai: định tuyến bằng exchange/binding, bảo đảm giao nhận theo từng chặng, vì sao duplicate là bình thường, quorum queue và Raft ở mức cơ chế, và vì sao "RabbitMQ hay Kafka" thường là câu hỏi đặt sai.

Hai mục đích được phục vụ song song: **ra quyết định chọn công nghệ và thiết kế, vận hành RabbitMQ trên production**, và **ôn phỏng vấn Senior/Architect** (mục N.7 của mỗi chương).

Phiên bản: **RabbitMQ 4.3.6** (GA mới nhất tính tới 2026-10), Spring Boot 4.1 / Spring AMQP 4.1, Java 21; Kafka mới nhất 4.3.0. Mọi chi tiết phiên bản đều "tính tới 2026-10"; xem [phụ lục D](./appendix-d-maintenance.md) để biết phần nào hết hạn sớm nhất.

## 0.2 Bản đồ khái niệm

```mermaid
flowchart LR
  subgraph I["Phần I — Nền tảng"]
    C1["1. Queue vs log,<br/>smart broker"] --> C2["2. Exchange, binding,<br/>connection/channel"]
    C2 --> C3["3. Classic / quorum / stream"]
  end
  subgraph II["Phần II — Độ tin cậy & vận hành"]
    C4["4. Confirm, ack,<br/>idempotency, outbox"] --> C5["5. Prefetch, thứ tự,<br/>consumer timeout"]
    C5 --> C6["6. DLX, TTL,<br/>topology retry"]
    C6 --> C7["7. Flow control,<br/>alarm, backpressure"]
    C7 --> C8["8. Cluster, Khepri,<br/>đa DC"]
    C8 --> C9["9. Prometheus, bảo mật,<br/>Kubernetes"]
  end
  subgraph III["Phần III — Use case & so sánh"]
    C10["10. Task queue"]
    C11["11. Routing, fan-out,<br/>multi-tenant"]
    C12["12. Command,<br/>request-reply"]
    C13["13. IoT, MQTT"]
    C14["14. Ordering, replay,<br/>Streams"]
    C15["15. Khi nào KHÔNG,<br/>ma trận quyết định"]
  end
  C3 --> C4
  C4 & C5 & C6 --> C10
  C2 --> C11
  C2 & C4 --> C12
  C2 & C8 --> C13
  C3 & C5 --> C14
  C10 & C11 & C12 & C13 & C14 --> C15
```

Bốn trục đánh đổi chạy xuyên suốt và làm khung cho các mục N.4:

| Trục | Một phía | Phía kia | Chương chính |
|---|---|---|---|
| Mô hình dữ liệu | Queue: trạng thái từng message, định tuyến linh hoạt | Log: replay, fan-out rẻ | 1, 3, 14, 15 |
| An toàn ↔ tốc độ | Confirm, ack, nhân bản Raft | Latency và throughput | 3, 4, 8 |
| Prefetch | Cao: throughput | Thấp: công bằng, ít bộ nhớ | 5, 10 |
| Ai gánh việc | Broker: routing, retry, DLX | Client: broker đơn giản, scale ngang | 1, 6, 11 |

## 0.3 Đường đọc đề xuất

### 0.3.1 Học tuần tự

0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15. Phần I phải đọc theo thứ tự; Phần II và III đọc độc lập được sau khi xong Phần I.

### 0.3.2 Đang chọn công nghệ

1 → 15 → chương use case tương ứng với nhu cầu của bạn (10 task queue, 11 fan-out có lọc, 12 giao tiếp service, 13 IoT, 14 ordering/replay). Chương 15 tóm kết luận từng chương và chỉ rõ điều kiện làm kết luận đảo chiều.

### 0.3.3 Đang gặp sự cố production

| Triệu chứng | Đọc ngay |
|---|---|
| Message "biến mất", confirm vẫn ack | [2.6](./02-amqp-routing-model.md), [4.6](./04-delivery-guarantees.md) |
| Cùng message xử lý lặp lại / vòng lặp requeue | [4.6](./04-delivery-guarantees.md), [6.6](./06-failure-handling-dlx.md) |
| Một pod quá tải, pod khác rảnh | [5.6](./05-consumer-flow.md) |
| Mọi publisher bị chặn cùng lúc | [7.6](./07-flow-control-resources.md) |
| Node chết làm queue không dùng được | [3.6](./03-queue-types.md), [8.6](./08-clustering-ha.md) |
| Pod RabbitMQ restart liên tục trên Kubernetes | [9.6](./09-operations.md) |
| Nâng cấp lên 4.3 thất bại / plugin không chạy | [6.6](./06-failure-handling-dlx.md), [8.6](./08-clustering-ha.md) |

### 0.3.4 Ôn phỏng vấn Senior/Architect

1 → 3 → 4 → 5, rồi mục N.4 (trade-off) và N.7 (câu hỏi) của các chương còn lại.

## 0.4 Phạm vi & non-goals

Bộ tài liệu **không** đề cập:

- Hướng dẫn cài đặt từng bước: xem docs chính thức (rabbitmq.com/docs) và Cluster Operator.
- Source code Erlang/OTP, internals của Ra/Osiris ở mức code.
- Tính năng thương mại của Tanzu RabbitMQ (Warm Standby Replication, delayed queue): chỉ nhắc tên khi liên quan.
- Benchmark tự chạy: mọi con số hiệu năng đều có nguồn, số của vendor được ghi rõ.
- Internals của Kafka/Pulsar/NATS/Redis: chỉ đủ để so sánh.
- API reference đầy đủ của Spring AMQP; client ngôn ngữ khác Java.
- Classic mirrored queue: chỉ như lịch sử (đã bị bỏ ở 4.0).
- Schema registry, định dạng serialization, event schema versioning.
- Stream processing framework (Kafka Streams, Flink) và workflow engine (Temporal, Airflow): chỉ nhắc ranh giới.

## 0.5 Quy ước trong tài liệu

- **Thuật ngữ** giữ tiếng Anh, giải thích ở lần xuất hiện đầu mỗi chương và link về [phụ lục A](./appendix-a-glossary.md).
- **Bốn loại khẳng định**: sự kiện bên ngoài (có nguồn trong mục "Nguồn tham khảo" của chương và [phụ lục B](./appendix-b-references.md)); kiến thức ổn định; suy luận (chuỗi lập luận nằm ngay trong đoạn); và ý kiến, được ghi rõ ("theo mình", "đánh giá của mình", "opinion").
- **Mức độ chắc chắn**: điều chưa xác minh được viết kèm rào đón ("mình chưa xác minh được…"); khi hai nguồn chính thức mâu thuẫn, tài liệu trình bày cả hai thay vì chọn một.
- **Bảng trade-off** (mục N.4) luôn có cột "Khi nào thắng" và "Khi nào thua", và kết thúc bằng một khuyến nghị kèm điều kiện đổi ý.
- **Best practice** (mục N.5) luôn có "khi không áp dụng"; **lỗi production** (mục N.6) theo thứ tự triệu chứng → nguyên nhân → phát hiện → khắc phục.
- **Code** là Java 21 + Spring Boot 4.1 / Spring AMQP 4.1, cấu hình YAML, lệnh `rabbitmqctl` / `rabbitmq-diagnostics`.
