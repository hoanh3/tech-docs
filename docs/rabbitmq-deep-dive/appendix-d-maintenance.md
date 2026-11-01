---
title: Phụ lục D — Ghi chú bảo trì
status: final
updated: 2026-10-09
---

# D. Ghi chú bảo trì

Phụ lục này trả lời câu hỏi mà người bảo trì nào cũng sẽ gặp: phần nào của bộ tài liệu có khả năng đã sai vào lúc bạn đọc? Trạng thái làm việc của pipeline (plan, glossary, claim ledger, research note) nằm ở `.techdoc/`; hãy giữ thư mục này khi cập nhật.

## D.1 Nội dung hết hạn sớm nhất

| Nội dung | Ở đâu | Vì sao dễ lỗi thời | Kiểm tra lại khi |
|---|---|---|---|
| Kafka share group: DLQ (KIP-1191), client ngoài Java | 1, 10 (10.2.6, 10.4), 12, 15 | Kafka 4.4 dự kiến có DLQ; librdkafka share consumer đang preview | Kafka 4.4 phát hành; librdkafka GA share consumer |
| Delay native cho quorum queue | 6 (6.2.5), 10 (10.2.4) | README plugin cũ nói dự kiến ở 4.4+ | RabbitMQ 4.4 phát hành |
| Ngữ nghĩa delivery count (nack vs reject), delayed retry | 3, 4, 5, 6 | Mới đổi ở 4.3 | Mỗi bản minor |
| Hành vi consumer timeout trên AMQP 0-9-1 | 5 (5.2.5) | Hai nguồn chính thức đang mâu thuẫn | Khi docs "Consumers" được cập nhật cho 4.3+ |
| Mặc định cấu hình (watermark, disk limit, max message size, prefetch Spring) | 5, 7, phụ lục C | Đổi giữa các bản minor | Mỗi lần nâng phiên bản |
| Đường nâng cấp, Khepri/Mnesia | 8 (8.2.1, 8.2.7) | Bảng đường nâng cấp đổi mỗi series | Mỗi series mới |
| MQTT: shared subscription, QoS 2 | 13 | Có thể được bổ sung | Mỗi bản minor |
| Amazon MQ hỗ trợ stream hay không | 15 (15.3) | Nguồn mâu thuẫn; dịch vụ managed đổi nhanh | Trước khi dựa vào |
| Số liệu benchmark (native MQTT, AMQP 1.0, stream) | 13, 14, 15 | Đo trên bản cũ (3.12, 4.0 beta, 4.1–4.2) | Khi có benchmark mới chính thức |
| Spring AMQP API (retry, Confirm, converter) | 4, 6, 7, 12 | Spring AMQP 4.x vừa đổi nhiều API | Mỗi bản minor Spring AMQP |

## D.2 Claim chưa xác minh (được viết kèm rào đón hoặc đã bỏ)

| Claim | Xử lý trong tài liệu |
|---|---|
| Nguồn gốc cụm "smart broker / dumb consumer" | Gọi là cách nói phổ biến, không gán tác giả (chương 1) |
| Năm Broadcom hoàn tất mua VMware | Không nêu năm (chương 1) |
| Cấu trúc trie và hiệu năng topic exchange với rất nhiều binding | Đã bỏ khỏi chương 11 |
| Giá trị credit flow mặc định ở 4.x | Không nêu số (chương 7) |
| Số byte bộ nhớ mỗi connection/queue | Không nêu số; khuyên tự đo (chương 7) |
| Hành vi partition handling ở 4.0–4.2 khi đã bật Khepri | Khuyên đối chiếu docs đúng phiên bản (chương 8) |
| Phiên bản ra mắt continuous membership reconciliation | Không nêu (chương 8) |
| Metric trạng thái alarm (`rabbitmq_alarms_*`) | Không nêu tên; dùng cách thay thế (chương 9) |
| Hành vi subscribe QoS 2 với client MQTT 5 | Rào đón (chương 13) |
| Mosquitto không có clustering native | Gắn nhãn nguồn từ đối thủ (chương 13) |
| Boot 4.1 tự cấu hình `AsyncRabbitTemplate` | Ví dụ tự khai báo bean (chương 12) |
| Broker 4.x bỏ qua header `x-` do client đặt | Chỉ dùng làm lý do đặt tên header, có rào đón (chương 6) |
| Spring AMQP container trả lỗi bằng `basic.nack` hay `basic.reject` | Khuyên kiểm tra client (chương 4, 6) |

## D.3 Chủ đề cố ý loại khỏi phạm vi

| Chủ đề | Lý do | Nếu mở rộng thì đặt ở |
|---|---|---|
| Cài đặt từng bước | Docs chính thức và Cluster Operator đã làm tốt; lỗi thời nhanh | Không nên thêm |
| Internals Erlang/OTP, Ra, Osiris ở mức code | Vượt nhu cầu của người đọc mục tiêu | Chương mới sau chương 3 |
| Tanzu RabbitMQ (Warm Standby, delayed queue) | Thương mại, tài liệu khác nguồn | Phụ lục riêng |
| Client ngôn ngữ khác Java | Giữ ví dụ nhất quán | Phụ lục ví dụ đa ngôn ngữ |
| Schema registry, serialization | Chủ đề độc lập với broker | Bộ tài liệu riêng |
| Stream processing, workflow engine | Chỉ cần ranh giới với RabbitMQ | Bộ tài liệu riêng |
| ActiveMQ Artemis, Azure Service Bus, Google Pub/Sub | Không nằm trong tập so sánh đã chốt | Cột mới ở bảng chương 15 |

## D.4 Quy trình cập nhật

1. Đọc `.techdoc/plan.md` (ranh giới chương, phán quyết scope) và `.techdoc/glossary.md` trước khi sửa.
2. Claim mới có số liệu, phiên bản hay tên key phải vào `.techdoc/claims.md` kèm nguồn.
3. Chạy `python .claude/scripts/check_consistency.py docs/rabbitmq-deep-dive --strict` trước khi phát hành.
4. Sinh lại phụ lục A từ glossary và README từ `state.json`, không sửa tay.
