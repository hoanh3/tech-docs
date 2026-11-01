---
title: Phụ lục C — Bảng tra nhanh
status: final
updated: 2026-10-09
---

# C. Bảng tra nhanh: arguments, policy, config, mặc định

Mỗi dòng trỏ về chương sở hữu, nơi giải thích cơ chế và cái giá. Giá trị mặc định tính tới RabbitMQ 4.3.6 (2026-10); kiểm tra lại docs của phiên bản bạn chạy. Bảng này không đưa ra claim mới; mọi dòng đều có trong claim ledger của bộ tài liệu.

## C.1 Queue arguments và policy keys

| Argument (`x-…`) | Policy key | Ý nghĩa | Mặc định / ghi chú | Chương |
|---|---|---|---|---|
| `x-queue-type` | — | `classic` / `quorum` / `stream` | Khai báo tường minh | [3](./03-queue-types.md) |
| `x-quorum-initial-group-size` | `target-group-size` (operator) | Số replica ban đầu của quorum queue | 3 | [3](./03-queue-types.md), [8](./08-clustering-ha.md) |
| `x-delivery-limit` | `delivery-limit` | Số lần giao thất bại tối đa (quorum) | 20 từ 4.0; 4.3 chỉ đếm thất bại (`basic.reject`, crash), không đếm `basic.nack` | [3](./03-queue-types.md), [6](./06-failure-handling-dlx.md) |
| `x-dead-letter-exchange` | `dead-letter-exchange` | DLX | Không có; operator policy không đặt được | [6](./06-failure-handling-dlx.md) |
| `x-dead-letter-routing-key` | `dead-letter-routing-key` | Routing key khi dead-letter | Routing key gốc | [6](./06-failure-handling-dlx.md) |
| `x-dead-letter-strategy` | `dead-letter-strategy` | `at-most-once` / `at-least-once` (quorum) | `at-most-once`; at-least-once cần `overflow=reject-publish` | [6](./06-failure-handling-dlx.md) |
| `x-message-ttl` | `message-ttl` | TTL message trong queue (ms) | Không có; property `expiration` theo message, lấy giá trị nhỏ hơn | [6](./06-failure-handling-dlx.md) |
| `x-expires` | `expires` | Xoá queue không dùng (ms) | Không có | [6](./06-failure-handling-dlx.md) |
| `x-max-length` / `x-max-length-bytes` | `max-length` / `max-length-bytes` | Giới hạn message ready | Không có; chỉ đếm ready | [6](./06-failure-handling-dlx.md), [7](./07-flow-control-resources.md) |
| `x-overflow` | `overflow` | `drop-head` / `reject-publish` / `reject-publish-dlx` | `drop-head` | [6](./06-failure-handling-dlx.md), [7](./07-flow-control-resources.md) |
| `x-consumer-timeout` | `consumer-timeout` | Thời hạn giao → ack (ms) | 30 phút; 4.3 chỉ quorum thực thi | [5](./05-consumer-flow.md) |
| `x-single-active-consumer` | — | Single active consumer | `false`; classic và quorum | [5](./05-consumer-flow.md) |
| `x-max-priority` | — | Số mức priority (classic) | Không bật; 1–255, nên 2–4. Quorum 4.3: 32 mức strict, bỏ qua argument này | [10](./10-usecase-task-queue.md) |
| `x-delayed-retry-type` | — | Delayed retry quorum (4.3): `disabled` / `all` / `returned` / `failed` | `disabled`; kèm `x-delayed-retry-min` (bắt buộc), `x-delayed-retry-max`; tuyến tính | [6](./06-failure-handling-dlx.md) |
| `x-max-age` | `max-age` | Retention stream theo thời gian | Không có; đơn vị Y/M/D/h/m/s | [3](./03-queue-types.md) |
| `x-stream-max-segment-size-bytes` | `stream-max-segment-size-bytes` | Kích thước segment stream | 500 MB | [3](./03-queue-types.md) |
| `x-stream-offset` | — | Offset bắt đầu khi consume stream qua AMQP 0-9-1 | Giá trị: `first`, `last`, số offset, timestamp, khoảng thời gian | [14](./14-usecase-ordering-streams.md) |
| `alternate-exchange` (exchange) | `alternate-exchange` | Exchange nhận message không route được | Argument thắng policy | [2](./02-amqp-routing-model.md) |

Quan hệ argument/policy: argument thắng policy khi cùng key; operator policy đặt trần cho giới hạn dạng số; mỗi queue chỉ nhận một policy (priority cao nhất).

## C.2 Consumer arguments

| Argument | Ý nghĩa | Mặc định | Chương |
|---|---|---|---|
| `x-priority` (basic.consume) | Consumer priority | 0 | [5](./05-consumer-flow.md) |
| prefetch (`basic.qos`) | Số message chưa ack tối đa mỗi consumer | Spring AMQP: 250; docs khuyên 100–300 cho message nhanh; quorum cap 2000 | [5](./05-consumer-flow.md) |

## C.3 Cấu hình node (`rabbitmq.conf`)

| Key | Ý nghĩa | Mặc định | Chương |
|---|---|---|---|
| `vm_memory_high_watermark.relative` / `.absolute` | Ngưỡng memory alarm | 0.6; dùng absolute trong container | [7](./07-flow-control-resources.md) |
| `disk_free_limit.absolute` | Ngưỡng disk alarm | 50 MB; production ≈ RAM | [7](./07-flow-control-resources.md) |
| `max_message_size` | Kích thước message tối đa | 16 MiB; tối đa 512 MiB | [7](./07-flow-control-resources.md) |
| `channel_max` | Channel mỗi connection | 2047 | [2](./02-amqp-routing-model.md) |
| `consumer_timeout` | Consumer timeout toàn node (ms) | 1.800.000 (30 phút) | [5](./05-consumer-flow.md) |
| `quorum_queue.continuous_membership_reconciliation.enabled` | Tự điều chỉnh số replica | `false`; chu kỳ 3.600.000 ms | [8](./08-clustering-ha.md) |
| `loopback_users` | User chỉ đăng nhập từ localhost | gồm `guest` | [9](./09-operations.md) |
| `mqtt.exchange` | Exchange của plugin MQTT | `amq.topic` | [13](./13-usecase-iot-multiprotocol.md) |
| `mqtt.durable_queue_type` | Loại queue cho subscription QoS 1 | `classic`; `quorum` chỉ với cluster mới | [13](./13-usecase-iot-multiprotocol.md) |
| `management_agent.disable_metrics_collector` | Tắt thu thập số liệu management | `false` | [9](./09-operations.md) |
| `stream.read_ahead` | Đọc trước chunk stream | `true` | [14](./14-usecase-ordering-streams.md) |

## C.4 Cổng mặc định

| Cổng | Dùng cho | Chương |
|---|---|---|
| 5672 / 5671 | AMQP 0-9-1 và 1.0 (TLS) | [2](./02-amqp-routing-model.md) |
| 5552 / 5551 | Stream protocol (TLS) | [3](./03-queue-types.md) |
| 15672 / 15671 | Management UI/HTTP API (TLS) | [9](./09-operations.md) |
| 15692 / 15691 | Prometheus (TLS) | [9](./09-operations.md) |
| 61613 | STOMP | [13](./13-usecase-iot-multiprotocol.md) |
| 15675 (`/ws`) | Web MQTT | [13](./13-usecase-iot-multiprotocol.md) |

## C.5 Lệnh CLI hay dùng

| Lệnh | Mục đích | Chương |
|---|---|---|
| `rabbitmq-diagnostics check_local_alarms` | Kiểm tra alarm trên node | [7](./07-flow-control-resources.md), [9](./09-operations.md) |
| `rabbitmq-diagnostics check_if_node_is_quorum_critical` | Tắt node này có làm mất đa số không | [9](./09-operations.md) |
| `rabbitmq-upgrade drain` | Đưa node vào chế độ bảo trì | [9](./09-operations.md) |
| `rabbitmq-queues grow` / `shrink` / `rebalance` | Quản lý replica và leader quorum queue | [8](./08-clustering-ha.md) |
| `rabbitmqctl enable_feature_flag all` | Bật mọi stable feature flag trước nâng cấp | [8](./08-clustering-ha.md) |
| `rabbitmq-diagnostics list_deprecated_features` | Tính năng deprecated đang dùng | [9](./09-operations.md) |
| `rabbitmqctl set_vhost_limits` / `set_user_limits` | Giới hạn theo vhost / user | [9](./09-operations.md) |
| `rabbitmq-streams add_super_stream` | Tạo super stream (`--max-age` theo ISO 8601) | [14](./14-usecase-ordering-streams.md) |
| `rabbitmq-plugins enable rabbitmq_mqtt` | Bật plugin MQTT | [13](./13-usecase-iot-multiprotocol.md) |
