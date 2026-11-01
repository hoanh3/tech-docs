---
title: Phụ lục A — Thuật ngữ
status: final
updated: 2026-10-09
---

# A. Thuật ngữ

Thuật ngữ sắp theo bảng chữ cái. Mỗi mục: định nghĩa ngắn, chương giải thích đầy đủ, và khái niệm dễ nhầm. Thuật ngữ kỹ thuật giữ nguyên tiếng Anh.

## alternate exchange

Exchange dự phòng nhận message mà exchange chính không định tuyến được.

- **Chương**: [2](./02-amqp-routing-model.md)
- **Dễ nhầm với**: dead letter exchange (nhận message bị loại khỏi queue, không phải message không route được)

## backpressure

Tín hiệu từ phía nhận buộc phía gửi chậm lại khi không theo kịp.

- **Chương**: [7](./07-flow-control-resources.md)
- **Dễ nhầm với**: rate limiting (giới hạn theo chính sách, không theo năng lực)

## binding

Quy tắc nối exchange với queue (hoặc exchange khác), kèm binding key/arguments dùng để khớp message.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: subscription (khái niệm phía consumer)

## blue-green deployment

Dựng cluster mới song song, chuyển traffic sang rồi bỏ cluster cũ.

- **Chương**: [8](./08-clustering-ha.md)
- **Dễ nhầm với**: rolling upgrade (nâng cấp từng node trong cùng cluster)

## broker

Tiến trình trung gian nhận message từ producer, lưu giữ và giao cho consumer. RabbitMQ, Kafka, Pulsar đều là broker nhưng với mô hình dữ liệu khác nhau.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: node (một broker RabbitMQ có thể là cluster nhiều node)

## channel

Kết nối logic được multiplex trên một connection trong AMQP 0-9-1. Mọi thao tác (publish, consume, ack) diễn ra trên channel. Lỗi ở mức channel đóng channel, không đóng connection.

- **Chương**: [2](./02-amqp-routing-model.md)
- **Dễ nhầm với**: session/link (khái niệm tương ứng trong AMQP 1.0)

## claim-check

Lưu payload lớn ở object storage, message chỉ mang tham chiếu.

- **Chương**: [7](./07-flow-control-resources.md)

## classic queue

Loại queue gốc của RabbitMQ, không nhân bản (từ 4.0), lưu trên một node.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: classic mirrored queue (đã bị bỏ ở 4.0)

## cluster

Tập node RabbitMQ chia sẻ metadata (user, vhost, exchange, binding, queue definition) qua metadata store. Message không tự nhân bản giữa node trừ khi queue là quorum queue hoặc stream.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: federation (liên kết lỏng giữa các cluster độc lập)

## command / event

Command là yêu cầu "làm X", gửi tới đúng một bên xử lý. Event là thông báo "X đã xảy ra", bất kỳ ai quan tâm đều có thể nhận.

- **Chương**: [12](./12-usecase-service-messaging.md)
- **Dễ nhầm với**: message (khái niệm chung)

## competing consumers

Nhiều consumer cùng đọc một queue, mỗi message chỉ tới một consumer.

- **Chương**: [5](./05-consumer-flow.md)
- **Dễ nhầm với**: fan-out (mỗi consumer nhận bản riêng)

## connection

Một kết nối TCP (thường kèm TLS) giữa client và node, sống lâu.

- **Chương**: [2](./02-amqp-routing-model.md)
- **Dễ nhầm với**: channel

## consistent hash exchange

Exchange (plugin đi kèm) phân phối message vào các queue theo hash của routing key/header/property, theo trọng số binding.

- **Chương**: [14](./14-usecase-ordering-streams.md)
- **Dễ nhầm với**: partitioner của Kafka (Kafka gán key→partition ổn định; consistent hash exchange không ổn định khi topology đổi)

## consumer

Ứng dụng nhận message. Trong AMQP 0-9-1, consumer là một subscription đăng ký bằng `basic.consume` trên một channel, không phải một process.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: consumer instance/worker (một process có thể có nhiều consumer)

## consumer acknowledgement

Consumer báo broker đã xử lý xong (ack) hoặc thất bại (nack/reject, có hoặc không requeue). Automatic ack: broker coi message đã xong ngay khi gửi đi.

- **Chương**: [4](./04-delivery-guarantees.md)
- **Dễ nhầm với**: `AcknowledgeMode.AUTO` của Spring (container tự ack *sau khi* listener chạy xong — vẫn là manual ack ở mức AMQP)

## consumer group (Kafka)

Nhóm consumer Kafka chia partition: mỗi partition chỉ được một consumer trong group đọc.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: share group, competing consumers

## consumer priority

Ưu tiên giao message cho consumer có priority cao khi nó còn chỗ prefetch.

- **Chương**: [5](./05-consumer-flow.md)
- **Dễ nhầm với**: message priority / priority queue

## consumer timeout

Thời hạn tối đa từ lúc giao tới lúc ack; quá hạn broker cancel consumer hoặc đóng channel.

- **Chương**: [5](./05-consumer-flow.md)
- **Dễ nhầm với**: TTL (thời hạn message nằm trong queue)

## correlation id

Định danh gắn reply với request tương ứng.

- **Chương**: [2](./02-amqp-routing-model.md)
- **Dễ nhầm với**: message id

## dead letter exchange

Exchange nhận message bị loại khỏi queue vì rejected, expired, maxlen hoặc delivery_limit. DLQ là queue bind vào DLX.

- **Chương**: [6](./06-failure-handling-dlx.md)
- **Dễ nhầm với**: alternate exchange

## delivery guarantee

Mức bảo đảm số lần message được xử lý. RabbitMQ cung cấp at-least-once; exactly-once chỉ đạt được ở mức xử lý nhờ idempotency.

- **Chương**: [4](./04-delivery-guarantees.md)
- **Dễ nhầm với**: effectively-once (thuật ngữ của stream dedup)

## delivery limit

Số lần giao thất bại tối đa của quorum queue trước khi message bị dead-letter hoặc bỏ. Mặc định 20 từ 4.0.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: retry count phía client

## direct reply-to

Pseudo-queue cho phép nhận reply mà không cần khai báo queue reply.

- **Chương**: [12](./12-usecase-service-messaging.md)
- **Dễ nhầm với**: exclusive reply queue

## dual-write

Ghi vào hai hệ thống (DB và broker) mà không có transaction chung, dẫn tới khả năng một bên thành công, một bên thất bại.

- **Chương**: [4](./04-delivery-guarantees.md)

## durable / persistent

Durable queue sống sót qua restart; persistent message được ghi đĩa. Hai thuộc tính độc lập.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: replicated (durable không có nghĩa là có bản sao ở node khác)

## exchange

Đối tượng nhận message từ publisher và quyết định chuyển tới queue nào dựa trên loại exchange, routing key/headers và binding. Exchange không lưu message.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: queue

## exchange type

Thuật toán định tuyến của exchange.

- **Chương**: [2](./02-amqp-routing-model.md)

## fan-out

Một message tới nhiều đích, mỗi đích nhận bản riêng.

- **Chương**: [2](./02-amqp-routing-model.md)
- **Dễ nhầm với**: fanout exchange (một cách cụ thể để fan-out)

## feature flag

Cờ bật tính năng ở mức cluster; mọi stable feature flag phải bật trước khi nâng cấp.

- **Chương**: [8](./08-clustering-ha.md)
- **Dễ nhầm với**: deprecated feature

## federation / shovel

Federation liên kết lỏng các broker để chuyển message theo nhu cầu; shovel là bơm message một chiều từ nguồn tới đích. Cả hai bất đồng bộ, hợp với WAN.

- **Chương**: [8](./08-clustering-ha.md)
- **Dễ nhầm với**: clustering

## flow control

Cơ chế nội bộ làm chậm connection publish khi process phía sau không theo kịp.

- **Chương**: [7](./07-flow-control-resources.md)
- **Dễ nhầm với**: resource alarm (chặn hẳn publish toàn cluster)

## head-of-line blocking

Một phần tử chậm hoặc lỗi ở đầu hàng chặn mọi phần tử phía sau.

- **Chương**: [10](./10-usecase-task-queue.md)

## idempotency

Tính chất xử lý cùng một message nhiều lần cho cùng kết quả như một lần.

- **Chương**: [4](./04-delivery-guarantees.md)
- **Dễ nhầm với**: deduplication (một cách đạt idempotency)

## Khepri

Metadata store dựa trên Raft. Là metadata store duy nhất từ RabbitMQ 4.3, thay cho Mnesia.

- **Chương**: [8](./08-clustering-ha.md)
- **Dễ nhầm với**: Mnesia (store cũ, đã bị bỏ)

## KRaft

Chế độ metadata dựa trên Raft của Kafka, thay ZooKeeper; là chế độ duy nhất từ Kafka 4.0.

- **Chương**: [11](./11-usecase-routing-fanout.md)
- **Dễ nhầm với**: Khepri (metadata store dựa trên Raft của RabbitMQ)

## length limit

Giới hạn số/byte message ready trong queue và hành vi khi tràn.

- **Chương**: [6](./06-failure-handling-dlx.md)
- **Dễ nhầm với**: memory alarm (giới hạn toàn node)

## load leveling

Dùng queue để hấp thụ đỉnh tải, consumer xử lý với tốc độ ổn định.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: load balancing

## log compaction

Kafka giữ lại record mới nhất cho mỗi key, bỏ các bản cũ. RabbitMQ stream không có.

- **Chương**: [14](./14-usecase-ordering-streams.md)
- **Dễ nhầm với**: retention

## memory high watermark

Ngưỡng bộ nhớ mà vượt qua thì kích hoạt memory alarm. Mặc định 0.6 RAM.

- **Chương**: [7](./07-flow-control-resources.md)

## message

Đơn vị dữ liệu đi qua broker, gồm body (bytes) và properties/headers.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: event (một loại message mang ý nghĩa "điều đã xảy ra"), record (thuật ngữ Kafka)

## MQTT QoS

Mức bảo đảm giao của MQTT: tối đa một lần / ít nhất một lần / đúng một lần. RabbitMQ hỗ trợ QoS 0 và 1.

- **Chương**: [13](./13-usecase-iot-multiprotocol.md)
- **Dễ nhầm với**: AMQP prefetch (`basic.qos`)

## multi-tenancy

Nhiều khách hàng/đội dùng chung hạ tầng với cách ly logic.

- **Chương**: [11](./11-usecase-routing-fanout.md)

## network partition

Mạng giữa các node bị chia cắt, mỗi phía không thấy phía kia.

- **Chương**: [8](./08-clustering-ha.md)
- **Dễ nhầm với**: partition của Kafka (đơn vị chia dữ liệu)

## node

Một instance RabbitMQ (một Erlang VM). Cluster gồm nhiều node chia sẻ metadata.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: replica (bản sao của một queue trên một node)

## offset

Vị trí của message trong log/stream; consumer lưu offset để đọc tiếp.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: delivery tag (định danh giao trên channel)

## parking-lot queue

Queue cuối của chuỗi retry, giữ message cần người can thiệp; không có consumer tự động.

- **Chương**: [6](./06-failure-handling-dlx.md)
- **Dễ nhầm với**: DLQ (DLQ có thể là bước trung gian của retry)

## partition (Kafka)

Đơn vị chia dữ liệu và song song trong Kafka; một log có thứ tự.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: network partition

## poison message

Message luôn làm consumer thất bại; nếu requeue vô hạn sẽ chặn hoặc làm nóng hệ thống.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: transient failure (lỗi tạm thời, retry có thể thành công)

## policy

Cấu hình áp vào queue/exchange theo pattern tên, thay đổi được lúc chạy mà không phải khai báo lại. Operator policy do người vận hành đặt để giới hạn.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: queue argument (`x-...`, cố định khi khai báo)

## prefetch

Số message tối đa đã giao nhưng chưa ack mà một consumer được giữ.

- **Chương**: [5](./05-consumer-flow.md)
- **Dễ nhầm với**: batch size (prefetch không gom message thành lô)

## producer / publisher

Ứng dụng gửi message vào broker.

- **Chương**: [1](./01-broker-model.md)

## publisher confirm

Cơ chế broker gửi `basic.ack`/`basic.nack` cho publisher khi đã nhận trách nhiệm với message.

- **Chương**: [4](./04-delivery-guarantees.md)
- **Dễ nhầm với**: consumer ack (chiều ngược lại), transaction (`tx`)

## queue argument

Tham số truyền lúc khai báo queue; không đổi được nếu không xoá queue.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: policy

## queue model / log model

Queue: consume là lấy message ra khỏi broker, mỗi message có trạng thái riêng (ready/unacked). Log: message được append và giữ lại theo retention; consumer chỉ dịch offset, nhiều consumer đọc độc lập.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: queue (cấu trúc cụ thể trong RabbitMQ — stream của RabbitMQ thuộc mô hình log dù được khai báo như một queue)

## quorum queue

Queue nhân bản dựa trên Raft (thư viện Ra), confirm khi đa số replica đã ghi. Lựa chọn mặc định cho dữ liệu không được mất.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: stream (cũng nhân bản nhưng là mô hình log)

## Raft

Thuật toán đồng thuận: một thao tác được commit khi đa số thành viên đã ghi log. RabbitMQ dùng Raft cho quorum queue (qua thư viện Ra) và metadata store Khepri.

- **Chương**: [3](./03-queue-types.md)

## redelivery

Message được giao lại sau khi chưa được ack (consumer chết, nack requeue). Cờ `redelivered=true` báo khả năng đã được xử lý một phần.

- **Chương**: [4](./04-delivery-guarantees.md)
- **Dễ nhầm với**: duplicate do publisher gửi lại

## replica

Bản sao của một quorum queue/stream trên một node. Leader nhận ghi, follower sao chép.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: node

## request-reply

Gửi request kèm `reply_to` và `correlation_id`, chờ reply.

- **Chương**: [12](./12-usecase-service-messaging.md)

## requeue

Đưa message đã giao trở lại queue để giao lại.

- **Chương**: [4](./04-delivery-guarantees.md)
- **Dễ nhầm với**: retry (chiến lược tổng thể, có thể dùng requeue hoặc topology riêng)

## resource alarm

Trạng thái node vượt memory high watermark hoặc dưới disk free limit; toàn cluster chặn connection publish.

- **Chương**: [7](./07-flow-control-resources.md)
- **Dễ nhầm với**: flow control

## retained message

Message MQTT broker giữ lại cho topic để giao ngay cho subscriber mới.

- **Chương**: [13](./13-usecase-iot-multiprotocol.md)
- **Dễ nhầm với**: persistent message

## retention

Chính sách giữ dữ liệu của log/stream theo thời gian hoặc kích thước.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: TTL (áp lên message trong queue)

## routing key

Chuỗi (tối đa 255 byte) publisher gắn vào message; exchange dùng nó để khớp với binding key.

- **Chương**: [2](./02-amqp-routing-model.md)
- **Dễ nhầm với**: binding key (mẫu phía binding, có thể chứa wildcard `*`, `#`), partition key của Kafka

## RPO / RTO

RPO là lượng dữ liệu tối đa có thể mất khi sự cố; RTO là thời gian hệ thống không phục vụ được.

- **Chương**: [8](./08-clustering-ha.md)
- **Dễ nhầm với**: availability (RTO), durability (RPO)

## share group (Kafka)

Cơ chế Kafka (production-ready từ 4.2) cho nhiều consumer cùng đọc một partition với ack từng record.

- **Chương**: [10](./10-usecase-task-queue.md)
- **Dễ nhầm với**: consumer group

## shared subscription

Nhiều client MQTT cùng subscribe `$share/<group>/<topic>`, mỗi message chỉ tới một client trong nhóm — competing consumers phía MQTT. RabbitMQ 4.3 chưa hỗ trợ.

- **Chương**: [13](./13-usecase-iot-multiprotocol.md)
- **Dễ nhầm với**: competing consumers trên queue AMQP (RabbitMQ hỗ trợ)

## single active consumer

Chế độ queue chỉ giao cho một consumer tại một thời điểm, các consumer khác đứng chờ thay thế.

- **Chương**: [5](./05-consumer-flow.md)
- **Dễ nhầm với**: exclusive consumer (không có cơ chế chuyển giao, quorum queue không hỗ trợ)

## smart broker / dumb consumer

Cách mô tả phổ biến: broker gánh định tuyến và theo dõi trạng thái từng message (RabbitMQ), đối lập với broker chỉ lưu log còn consumer tự quản lý vị trí đọc (Kafka).

- **Chương**: [1](./01-broker-model.md)

## stream

Loại queue append-only, consume không phá huỷ, đọc theo offset, có retention. Super stream là một stream logic gồm nhiều partition stream.

- **Chương**: [3](./03-queue-types.md)
- **Dễ nhầm với**: Kafka topic (super stream ≈ topic, stream ≈ partition), Redis Streams (sản phẩm khác)

## throughput / latency

Throughput: số message (hoặc byte) xử lý mỗi giây. Latency: thời gian một message đi qua hệ thống.

- **Chương**: [1](./01-broker-model.md)

## tiered storage

Đẩy segment cũ của log sang object storage để giữ lâu với chi phí thấp.

- **Chương**: [14](./14-usecase-ordering-streams.md)

## topology

Tập exchange, queue, binding, policy của một hệ thống — "hình dạng" đường đi của message.

- **Chương**: [2](./02-amqp-routing-model.md)
- **Dễ nhầm với**: cluster topology (bố trí node)

## transactional outbox

Ghi message vào bảng outbox trong cùng transaction DB với thay đổi nghiệp vụ, rồi một tiến trình riêng publish sang broker. Giải bài toán dual-write.

- **Chương**: [4](./04-delivery-guarantees.md)
- **Dễ nhầm với**: CDC (một cách đọc bảng outbox)

## TTL

Thời gian sống: message TTL giới hạn thời gian message nằm trong queue; queue TTL (`x-expires`) xoá queue không dùng.

- **Chương**: [6](./06-failure-handling-dlx.md)
- **Dễ nhầm với**: consumer timeout

## unroutable message

Message mà exchange không khớp với binding nào; bị bỏ, trả về qua `basic.return` (khi `mandatory`) hoặc chuyển tới alternate exchange.

- **Chương**: [2](./02-amqp-routing-model.md)
- **Dễ nhầm với**: dead-lettered message

## virtual host

Namespace logic trong một cluster: mỗi vhost có exchange, queue, binding, permission riêng.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: cluster riêng (vhost vẫn dùng chung tài nguyên và alarm của cluster)

## visibility timeout

Cơ chế SQS: message nhận về bị ẩn trong một khoảng thời gian; nếu consumer không xoá, message hiện lại.

- **Chương**: [1](./01-broker-model.md)
- **Dễ nhầm với**: consumer timeout của RabbitMQ (gần tương đương về mục đích)
