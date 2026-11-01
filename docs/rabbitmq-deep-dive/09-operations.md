---
title: Vận hành production — quan sát, bảo mật, Kubernetes
chapter: 9
status: final
updated: 2026-10-09
---

# 9. Vận hành production — quan sát, bảo mật, Kubernetes

> **Tóm tắt** — Chương này trả lời ba câu hỏi vận hành: đo gì để thấy sự cố trước người dùng, bảo vệ broker ra sao, và chạy RabbitMQ trên Kubernetes cần chú ý gì. Luận điểm: management UI không thay được hệ thống giám sát. Production cần Prometheus và một tập nhỏ metric có ngưỡng cảnh báo: số message ready và unacked, tốc độ publish/ack, alarm, file descriptor, và sức khoẻ Raft của quorum queue. Đọc xong, bạn dựng được bộ alert tối thiểu, cấu hình health check đúng, và có checklist trước go-live.
>
> **Tiền đề** — [Chương 7](./07-flow-control-resources.md), [Chương 8](./08-clustering-ha.md)
>
> **Câu hỏi chương này trả lời**
> - Endpoint Prometheus nào dùng cho trường hợp nào, và metric nào đáng alert?
> - Health check nào dùng làm probe, cái nào không được dùng?
> - Những thiết lập bảo mật nào bắt buộc trước khi mở broker ra mạng?
> - Cluster Operator và Messaging Topology Operator làm gì cho bạn?

## 9.1 Khái niệm & bài toán gốc

Management plugin (UI trên cổng 15672) cho bạn một bức ảnh chụp hiện tại: queue nào đang dài, connection nào đang `blocked`. Nó không cho lịch sử dài hạn, không gửi alert, và việc thu thập số liệu chiếm tài nguyên của chính broker, vì mỗi node phải định kỳ thu thập và tổng hợp số liệu cho mọi queue, connection và channel, chi phí tăng theo số đối tượng. Khi có sự cố lúc 3 giờ sáng, câu hỏi cần trả lời là "backlog bắt đầu tăng *từ lúc nào*, *sau thay đổi gì*". UI không trả lời được.

Bảo mật có một bài toán riêng: RabbitMQ thường nằm trong mạng nội bộ nên dễ bị coi là "an toàn sẵn". Nhưng broker chứa dữ liệu nghiệp vụ của mọi service và là nơi một credential bị lộ có thể đọc hoặc chèn message vào mọi luồng.

## 9.2 Cơ chế hoạt động

### 9.2.1 Prometheus plugin

Plugin `rabbitmq_prometheus` phục vụ metric trên cổng **15692** (TLS 15691), với ba endpoint:

| Endpoint | Nội dung | Khi dùng |
|---|---|---|
| `/metrics` | Metric gộp theo tên (tổng mọi queue/connection); kích thước đầu ra không phụ thuộc số đối tượng | Mặc định, scrape thường xuyên |
| `/metrics/per-object` | Một series cho mỗi queue/connection/channel | Tránh ở quy mô lớn: payload khổng lồ |
| `/metrics/detailed?family=...&vhost=...&queue=...` | Chọn họ metric và lọc theo vhost/queue (regex) | Theo dõi riêng vài queue quan trọng; docs nói hiệu quả hơn per-object tới 60 lần cho truy vấn có mục tiêu |

Về chu kỳ scrape, trang Monitoring khuyến nghị 30 giây (khoảng 30–60 giây) cho production, 5 giây chỉ cho môi trường phát triển; trang Prometheus nêu mức tối thiểu 15 giây vì số liệu được thu thập nội bộ mỗi 10 giây. Scrape nhanh hơn chu kỳ thu thập không cho thêm thông tin. Có ba dashboard Grafana chính thức: RabbitMQ-Overview, Erlang-Distribution, RabbitMQ-Raft.

Vì `/metrics` gộp, `rabbitmq_queue_messages_ready` ở đó là **tổng** của mọi queue. Muốn alert cho từng queue, dùng `/metrics/detailed` với họ `queue_coarse_metrics` cho những queue cần theo dõi. Lưu ý metric từ endpoint này có tiền tố `rabbitmq_detailed_`, ví dụ `rabbitmq_detailed_queue_messages_ready{queue="orders"}`; rule viết theo tên ở `/metrics` sẽ không khớp.

### 9.2.2 Bộ metric tối thiểu

Các tên dưới đây có trong danh sách metric chính thức của plugin:

| Mục tiêu | Metric | Alert gợi ý |
|---|---|---|
| Backlog | `rabbitmq_queue_messages_ready` | Tăng liên tục trong N phút ở queue quan trọng |
| Consumer treo/chậm | `rabbitmq_queue_messages_unacked` | Cao bất thường so với số consumer × prefetch |
| Cân bằng luồng | `rabbitmq_global_messages_received_total`, `..._confirmed_total`, `..._delivered_total`, `..._acknowledged_total` | Tốc độ ack thấp hơn tốc độ nhận kéo dài |
| Vòng lặp requeue | `rabbitmq_global_messages_redelivered_total` | Tăng vọt (chương 4, 6) |
| Bộ nhớ, đĩa | `rabbitmq_process_resident_memory_bytes` so với `rabbitmq_resident_memory_limit_bytes`; `rabbitmq_disk_space_available_bytes` | Gần ngưỡng alarm (chương 7) |
| File descriptor | `rabbitmq_process_open_fds` so với `rabbitmq_process_max_fds` | > 80% |
| Raft | `rabbitmq_raft_term`, `rabbitmq_raft_commit_index`, `rabbitmq_raft_last_written_index` | Term tăng nhanh (bầu lại leader liên tục); khoảng cách last_written_index − commit_index tăng dần (follower ghi không kịp: đĩa chậm hoặc mạng) |

Một số bộ rule cộng đồng dùng metric trạng thái alarm, nhưng danh sách metric chính thức mà mình đối chiếu không liệt kê metric này. Hãy kiểm tra `/metrics` của phiên bản bạn chạy trước khi viết rule; nếu không có, alert theo `rabbitmq-diagnostics check_local_alarms` hoặc theo khoảng cách tới ngưỡng ở dòng bộ nhớ/đĩa phía trên. Tương tự, mình không tìm được metric chính thức cho "số replica của quorum queue đang online". Dùng `rabbitmq-diagnostics check_if_node_is_quorum_critical` (mục 9.2.3) hoặc HTTP API để kiểm tra.

Management plugin vẫn thu thập số liệu mặc định. Nếu đã có Prometheus và cần giảm tải cho broker, docs chỉ hai key: `management_agent.disable_metrics_collector = true` (tắt thu thập) hoặc `management.disable_stats = true` (tắt tổng hợp, giữ HTTP API). Lưu ý: KEDA với các mode khác `QueueLength` cần HTTP API ([chương 10](./10-usecase-task-queue.md)).

### 9.2.3 Health check

Docs đưa ra một thang kiểm tra, từ rẻ tới đắt:

1. `rabbitmq-diagnostics ping`: runtime sống, gần như không có dương tính giả.
2. `rabbitmq-diagnostics status`.
3. `rabbitmq-diagnostics check_running` + `check_local_alarms`.
4. `rabbitmq-diagnostics check_port_connectivity`: mọi listener nhận TCP.
5. `rabbitmq-diagnostics check_virtual_hosts`.

Các lệnh CLI này tham gia Erlang distribution (kênh liên lạc nội bộ giữa các Erlang VM: lệnh CLI khởi động một node Erlang tạm thời rồi kết nối vào node RabbitMQ), nên tốn CPU, và giả định node đã khởi động xong, đã nhập lại cluster. Docs vì vậy **không khuyến nghị dùng chúng làm liveness probe**: probe thất bại trong lúc node đang đồng bộ sau restart sẽ làm Kubernetes giết node, rồi node lại restart, thành vòng lặp. Cluster Operator dùng **TCP readiness probe trên cổng AMQP** và **không đặt liveness probe**. `rabbitmq-diagnostics node_health_check` cũ đã deprecated và không làm gì.

Trước khi tắt một node để bảo trì, `rabbitmq-diagnostics check_if_node_is_quorum_critical` cho biết việc tắt node đó có làm quorum queue, stream hay thành phần nội bộ nào mất đa số không. `rabbitmq-upgrade drain` đưa node vào chế độ bảo trì: ngừng nhận client, đóng connection hiện có và chuyển leader của quorum queue sang node khác trước khi tắt.

### 9.2.4 Bảo mật

- **User `guest`**: tạo sẵn với mật khẩu `guest`, toàn quyền trên vhost `/`. Mặc định `loopback_users` giới hạn `guest` chỉ đăng nhập từ localhost. Đặt `loopback_users = none` sẽ mở ra mạng, và docs phản đối mạnh việc này. Checklist production: xoá `guest`.
- **Permission**: mỗi user trên mỗi vhost có ba regex: configure, write, read. Topic permission giới hạn routing key được publish/consume trên topic exchange, với biến thay thế như tên user, vhost.
- **TLS**: bật cho client và giữa các node, có xác minh peer.
- **Xác thực ngoài**: OAuth 2.0 qua plugin `rabbitmq_auth_backend_oauth2`, scope dạng `<resource_server_id>.<permission>:<vhost>/<resource>`, hỗ trợ nhiều identity provider từ 3.13. LDAP qua `rabbitmq_auth_backend_ldap`, nên kèm `rabbitmq_auth_backend_cache` để không gọi LDAP mỗi thao tác. Chứng chỉ client x509 qua `rabbitmq_auth_mechanism_ssl` với cơ chế `EXTERNAL`.
- **Operator policy** đặt trần cho các key như `max-length`, `message-ttl`, `delivery-limit` mà ứng dụng không vượt qua được (chương 3); lưu ý operator policy không đặt được DLX.
- **Giới hạn**: `rabbitmqctl set_vhost_limits` (`max-connections`, `max-queues`) và `set_user_limits` (`max-connections`, `max-channels`) chặn một tenant hoặc một ứng dụng lỗi chiếm hết tài nguyên.

### 9.2.5 Kubernetes

**Cluster Operator** quản lý cluster qua CRD `RabbitmqCluster` (`rabbitmq.com/v1beta1`): `replicas` (nên là số lẻ, chương 8), `persistence` (storage class, dung lượng), `resources`, `rabbitmq.additionalConfig`, `rabbitmq.additionalPlugins`. Mặc định bật peer discovery Kubernetes, Prometheus và management. Bên dưới là StatefulSet với volume bền cho mỗi pod; đặt dung lượng persistence bằng 0 thì tắt lưu trữ bền, điều không chấp nhận được với quorum queue và stream.

**Messaging Topology Operator** quản lý topology như tài nguyên Kubernetes: `Queue`, `Exchange`, `Binding`, `User`, `Permission`, `TopicPermission`, `Policy`, `OperatorPolicy`, `Vhost`, `Shovel`, `Federation`, `SchemaReplication`. Nó yêu cầu Cluster Operator (docs nêu từ 1.7.0 trở lên). Với cách này, topology đi qua review trong Git (chương 2, mục 2.4).

### 9.2.6 Capacity và nâng cấp

Checklist production: mỗi node tối thiểu 4 core và 4 GiB RAM, không chạy chung máy với dịch vụ nặng khác. Giới hạn file descriptor tối thiểu 50K và có thể tới 500K, theo công thức của docs: **2 × p95 số connection đồng thời + số queue**. Ví dụ 1.500 connection và 200 queue: 2 × 1.500 + 200 = 3.200, thấp hơn mức sàn, nên dùng 50K. Trên Kubernetes, giới hạn này đến từ container runtime (ulimit của node), không đặt được trong `additionalConfig`; kiểm tra bằng `rabbitmq_process_max_fds`. Dùng NTP. Watermark bộ nhớ và đĩa như chương 7.

Trước khi nâng cấp, kiểm tra **deprecated features**. Mỗi tính năng đi qua bốn giai đoạn: cho phép mặc định → từ chối mặc định → ngắt kết nối → loại bỏ. `rabbitmq-diagnostics list_deprecated_features` (và `GET /api/deprecated-features/used`) cho biết tính năng nào đang được dùng. Đặt `deprecated_features.permit.<tên> = false` trên môi trường staging để thử hệ thống như thể tính năng đó đã bị bỏ.

## 9.3 Ví dụ thực tế

Bối cảnh: cluster 3 node trên Kubernetes phục vụ khoảng 40 service, 200 queue, 1.500 connection lúc cao điểm. Đội platform cần bộ alert tối thiểu và quy trình go-live.

```yaml
apiVersion: rabbitmq.com/v1beta1
kind: RabbitmqCluster
metadata:
  name: core
spec:
  replicas: 3
  resources:
    requests: { cpu: "4", memory: 8Gi }
    limits:   { cpu: "4", memory: 8Gi }
  persistence:
    storageClassName: ssd
    storage: 200Gi
  rabbitmq:
    additionalConfig: |
      vm_memory_high_watermark.absolute = 5GB
      disk_free_limit.absolute = 8GB
```

```yaml
# Prometheus rules — bộ tối thiểu
groups:
- name: rabbitmq
  rules:
  - alert: RabbitFdNearLimit
    expr: rabbitmq_process_open_fds / rabbitmq_process_max_fds > 0.8
    for: 5m
    labels: { severity: page }
  - alert: RabbitMemoryNearAlarm
    expr: rabbitmq_process_resident_memory_bytes / rabbitmq_resident_memory_limit_bytes > 0.9
    for: 5m
    labels: { severity: page }
  - alert: RabbitDiskNearAlarm
    # khoảng cách tới disk_free_limit 8GB < 4GB
    expr: rabbitmq_disk_space_available_bytes < 12e9
    for: 5m
    labels: { severity: page }
  - alert: RabbitAckFallingBehind
    expr: rate(rabbitmq_global_messages_acknowledged_total[10m]) < 0.8 * rate(rabbitmq_global_messages_delivered_total[10m])
    for: 15m
    labels: { severity: warning }
  - alert: RabbitRedeliveryStorm
    expr: rate(rabbitmq_global_messages_redelivered_total[5m]) > 100
    for: 10m
    labels: { severity: warning }
  - alert: RabbitRaftLeaderChurn
    # term là gauge, gộp mọi quorum queue: dùng delta, ngưỡng tỉ lệ với số quorum queue
    # (~200 queue ở đây), và silence khi bảo trì có kế hoạch.
    expr: delta(rabbitmq_raft_term[10m]) > 400
    for: 10m
    labels: { severity: warning }
  # Backlog từng queue quan trọng: scrape /metrics/detailed?family=queue_coarse_metrics
  - alert: RabbitCriticalQueueBacklog
    expr: deriv(rabbitmq_detailed_queue_messages_ready{queue=~"orders|payments"}[15m]) > 0
    for: 15m
    labels: { severity: page }
```

Lý do thiết kế:

- **Watermark tuyệt đối 5 GB trên limit 8 Gi**: chừa chỗ cho phần bộ nhớ Erlang ngoài phần được theo dõi và cho hệ điều hành, tránh bị OOM-kill trước khi alarm kịp bật (chương 7).
- **Disk limit 8 GB** ≈ RAM của pod, theo khuyến nghị docs.
- **Alert dựa trên tỉ lệ và xu hướng, không dựa trên giá trị tuyệt đối của backlog toàn cluster**: backlog tổng gộp 200 queue không có nghĩa. Alert backlog theo từng queue quan trọng được đặt riêng qua `/metrics/detailed`.
- **Ngưỡng 100 redelivery/giây và 400 lần đổi term/10 phút** là giá trị khởi điểm cho cluster cỡ này; phải hiệu chỉnh theo baseline của bạn. Một lần restart node có kế hoạch cũng làm nhiều quorum queue bầu lại leader, nên silence alert Raft khi bảo trì.

Checklist go-live rút gọn: xoá `guest`; TLS; một user cho mỗi service với permission tối thiểu trên vhost của nó; vhost/user limits; mọi queue nghiệp vụ là quorum với DLX bằng policy; length limit cho queue có thể phình; FD limit đúng công thức; alert như trên; đã diễn tập tắt một node (`check_if_node_is_quorum_critical` trước); đã kiểm tra `list_deprecated_features`.

## 9.4 Trade-off & so sánh

| Lựa chọn | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Chỉ management UI | Ảnh chụp hiện tại, trong broker | Dev, cluster rất nhỏ | Không lịch sử, không alert; tốn tài nguyên broker | Thấp nhưng mù |
| Prometheus `/metrics` | Gộp theo tên | Mặc định production | Không có chi tiết theo queue | Thấp |
| Prometheus `/metrics/per-object` | Series cho mỗi đối tượng | Cluster ít queue | Hàng nghìn queue: payload lớn, Prometheus quá tải | Cao |
| Prometheus `/metrics/detailed` | Lọc theo họ/vhost/queue | Theo dõi riêng queue quan trọng | Phải liệt kê queue cần theo dõi | Trung bình |
| CLI diagnostics làm liveness probe | Join Erlang distribution | — | Giết node đang khởi động → vòng restart | Rủi ro cao |
| TCP readiness probe (cách Operator dùng) | Kiểm tra cổng AMQP | Mặc định trên Kubernetes | Không phát hiện node "sống nhưng hỏng" | Thấp |
| User nội bộ + mật khẩu | Lưu trong broker | Ít service, ít người | Xoay vòng credential thủ công | Trung bình |
| OAuth 2.0 | Token có scope, IdP ngoài | Nhiều đội, cần SSO và thu hồi tập trung | Phụ thuộc IdP; cấu hình phức tạp hơn | Trung bình |

**Khuyến nghị.** Prometheus `/metrics` cho mọi thứ, cộng `/metrics/detailed` cho những queue mà backlog ảnh hưởng trực tiếp tới SLA người dùng; giữ danh sách này ngắn để payload detailed nhỏ. Alert theo xu hướng và tỉ lệ. Trên Kubernetes, dùng Cluster Operator và giữ nguyên chiến lược probe của nó; đưa topology vào Topology Operator khi nhiều đội cùng sửa topology, vì lúc đó cần review qua Git để tránh xung đột policy và argument. Xác thực: user nội bộ với permission tối thiểu là đủ cho tổ chức nhỏ; chuyển sang OAuth 2.0 khi cần thu hồi quyền tập trung.

## 9.5 Best practices

- **Alert theo xu hướng backlog từng queue quan trọng, không theo backlog tổng.** Vì sao: metric gộp che queue đang chết dưới queue đang khoẻ. Khi không áp dụng: cluster chỉ có vài queue.
- **Không dùng CLI diagnostics làm liveness probe.** Vì sao: chúng giả định node đã khởi động xong; probe thất bại lúc đồng bộ gây vòng restart. Khi không áp dụng: không có.
- **Xoá `guest`, một user cho mỗi service, permission theo regex tối thiểu.** Vì sao: một credential lộ chỉ chạm được vhost/queue của service đó. Khi không áp dụng: môi trường dev cục bộ.
- **Đặt FD limit theo công thức docs.** Vì sao: hết file descriptor thì node từ chối connection mới, kể cả connection của công cụ quản trị. Khi không áp dụng: không có ngoại lệ thực tế; chi phí đặt limit cao là gần như bằng 0.
- **Kiểm tra deprecated features trước mỗi lần nâng cấp, thử với `permit = false` trên staging.** Vì sao: tính năng bị bỏ ở bản mới (mirroring, plugin phụ thuộc Mnesia) gây sự cố đúng lúc nâng cấp. Khi không áp dụng: nâng cấp bản vá trong cùng một series, nơi tính năng không bị loại bỏ.

## 9.6 Lỗi thường gặp trong production

- **Triệu chứng**: pod RabbitMQ restart liên tục sau một lần bảo trì, không bao giờ vào trạng thái sẵn sàng. **Nguyên nhân**: liveness probe dùng lệnh CLI thất bại trong lúc node đang đồng bộ, Kubernetes giết node. **Phát hiện**: sự kiện pod; log node bị dừng giữa lúc khởi động. **Khắc phục**: bỏ liveness probe kiểu này; dùng cấu hình probe của Operator.
- **Triệu chứng**: Prometheus chậm, scrape timeout sau khi số queue tăng lên vài nghìn. **Nguyên nhân**: bật `return_per_object_metrics` hoặc scrape `/metrics/per-object`. **Phát hiện**: thời gian và kích thước scrape. **Khắc phục**: về `/metrics` + `/metrics/detailed` có lọc.
- **Triệu chứng**: node từ chối connection mới, log có lỗi file descriptor. **Nguyên nhân**: FD limit thấp so với số connection + queue. **Phát hiện**: `rabbitmq_process_open_fds` chạm `rabbitmq_process_max_fds`. **Khắc phục**: nâng limit theo công thức; tìm nguồn rò rỉ connection.
- **Triệu chứng**: một service bị tấn công hoặc lỗi tạo hàng chục nghìn queue, broker chậm toàn cục. **Nguyên nhân**: không có vhost/user limits. **Phát hiện**: metric `rabbitmq_queues` tăng vọt. **Khắc phục**: `set_vhost_limits max-queues`, `set_user_limits`.
- **Triệu chứng**: tắt một node để bảo trì làm vài queue ngừng nhận message. **Nguyên nhân**: quorum queue đó đã mất một replica trước đó; tắt thêm node làm mất đa số. **Phát hiện**: `rabbitmq-diagnostics check_if_node_is_quorum_critical` trước khi tắt. **Khắc phục**: đưa node chứa replica thiếu trở lại, hoặc `rabbitmq-queues grow` nếu có node khác chưa chứa replica, rồi mới bảo trì.

## 9.7 Câu hỏi Senior/Architect

1. Vì sao `rabbitmq_queue_messages_ready` từ `/metrics` không đủ để alert backlog? *Ý chính*: gộp mọi queue; dùng detailed/per-object có chọn lọc.
2. Thiết kế probe cho RabbitMQ trên Kubernetes. Vì sao không có liveness probe lại là lựa chọn có chủ đích? *Ý chính*: node khởi động/đồng bộ chậm; giết nhầm gây vòng lặp; readiness đủ để chặn traffic.
3. Bạn có 30 đội dùng chung một cluster. Bảo vệ cluster khỏi một đội gây sự cố bằng những cơ chế nào? *Ý chính*: vhost theo đội, limits, permission tối thiểu, operator policy đặt trần, alarm là lưới cuối.
4. Khi nào nên tắt thu thập số liệu của management plugin? Ảnh hưởng gì tới công cụ khác? *Ý chính*: cluster lớn đã có Prometheus; KEDA mode HTTP và UI mất số liệu.
5. Viết quy trình bảo trì một node trong cluster 3 node có quorum queue. *Ý chính*: kiểm tra quorum critical, alarm, feature flag; drain; bảo trì; theo dõi Raft khi node quay lại.

## Nguồn tham khảo

- RabbitMQ docs — Monitoring with Prometheus and Grafana: https://www.rabbitmq.com/docs/prometheus
- RabbitMQ docs — Monitoring (health checks): https://www.rabbitmq.com/docs/monitoring
- rabbitmq_prometheus — metrics.md: https://github.com/rabbitmq/rabbitmq-server/blob/main/deps/rabbitmq_prometheus/metrics.md
- RabbitMQ docs — Management Plugin: https://www.rabbitmq.com/docs/management
- RabbitMQ docs — Access Control: https://www.rabbitmq.com/docs/access-control
- RabbitMQ docs — OAuth 2.0: https://www.rabbitmq.com/docs/oauth2
- RabbitMQ docs — LDAP: https://www.rabbitmq.com/docs/ldap
- RabbitMQ docs — Virtual Hosts (limits): https://www.rabbitmq.com/docs/vhosts
- RabbitMQ docs — User Limits: https://www.rabbitmq.com/docs/user-limits
- RabbitMQ docs — Deprecated Features: https://www.rabbitmq.com/docs/deprecated-features
- RabbitMQ docs — Production Checklist: https://www.rabbitmq.com/docs/production-checklist
- RabbitMQ Cluster Operator — Using the operator: https://www.rabbitmq.com/kubernetes/operator/using-operator
- RabbitMQ Messaging Topology Operator: https://www.rabbitmq.com/kubernetes/operator/using-topology-operator
