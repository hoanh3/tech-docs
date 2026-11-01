---
title: Cluster, HA và đa trung tâm dữ liệu
chapter: 8
status: final
updated: 2026-10-09
---

# 8. Cluster, HA và đa trung tâm dữ liệu

> **Tóm tắt** — Chương này trả lời: cần bao nhiêu node, chịu được loại lỗi nào, mất gì khi mạng chia cắt, và mở rộng sang nhiều data center thế nào. Từ RabbitMQ 4.3, metadata của cluster nằm hoàn toàn trên [Khepri](./appendix-a-glossary.md#khepri) (dựa trên Raft), nên các chiến lược partition handling cũ chỉ còn là lịch sử. Luận điểm: cluster RabbitMQ được thiết kế cho LAN. Muốn chịu lỗi giữa nhiều data center thì dùng [federation hoặc shovel](./appendix-a-glossary.md#federation--shovel) và chấp nhận nhân bản bất đồng bộ, đừng kéo dãn một cluster qua WAN. Đọc xong, bạn chọn được kích thước cluster, lên được kế hoạch nâng cấp, và thiết kế được kiến trúc đa DC.
>
> **Tiền đề** — [Chương 3](./03-queue-types.md), [Chương 7](./07-flow-control-resources.md)
>
> **Câu hỏi chương này trả lời**
> - Cluster lưu gì chung, cái gì không, và Khepri thay đổi gì?
> - Khi mạng chia cắt, phía nào tiếp tục chạy?
> - Vì sao số node nên lẻ, và tối đa bao nhiêu là hợp lý?
> - Nâng cấp từ 3.13 lên 4.3 phải đi đường nào?
> - Federation và shovel khác nhau ra sao, khi nào dùng cái nào?

## 8.1 Khái niệm & bài toán gốc

Một node đơn là một điểm chết duy nhất. [Cluster](./appendix-a-glossary.md#cluster) gồm nhiều node chia sẻ **metadata**: user, vhost, permission, exchange, binding, định nghĩa queue, policy. Client kết nối node nào cũng thấy cùng topology. Nhưng cluster *không* tự nhân bản message. Message chỉ có bản sao ở node khác khi queue là quorum queue hoặc stream (chương 3). Một classic queue trong cluster vẫn sống trên đúng một node.

Có hai câu hỏi HA tách biệt. Thứ nhất, metadata có nhất quán khi node chết hoặc mạng chia cắt ([network partition](./appendix-a-glossary.md#network-partition)) không. Thứ hai, *dữ liệu message* của từng queue có sống sót không. Câu hỏi thứ hai đã được trả lời ở chương 3 (quorum queue, Raft). Chương này tập trung vào câu hỏi thứ nhất và vào giới hạn địa lý của cả hai.

## 8.2 Cơ chế hoạt động

### 8.2.1 Metadata store: từ Mnesia tới Khepri

Trước đây metadata nằm trong Mnesia, cơ sở dữ liệu phân tán của Erlang. Mnesia không có cơ chế đồng thuận mạnh: khi mạng chia cắt, mỗi phía có thể tiếp tục ghi, dẫn tới *split-brain*. RabbitMQ phải thêm các chiến lược xử lý sau sự cố (`ignore`, `pause_minority`, `autoheal`), mỗi chiến lược đánh đổi khả dụng lấy nhất quán theo một cách.

Khepri thay Mnesia bằng một store dựa trên Raft, với một replica trên mỗi node. Lộ trình: experimental ở 3.13, được hỗ trợ chính thức ở 4.0, mặc định cho cluster mới ở 4.2, và **là metadata store duy nhất ở 4.3** (Mnesia bị loại bỏ). Trang docs "partitions" của 4.3 nói rõ: các key `cluster_partition_handling` vẫn được chấp nhận để tương thích ngược nhưng **không có tác dụng**, và các chế độ `ignore`/`pause_minority`/`autoheal` không còn tồn tại. Tại thời điểm viết (2026-10), trang "metadata store" vẫn dùng thì tương lai cho việc loại bỏ Mnesia; hãy coi trang "partitions" và blog 4.3 là nguồn hiện hành.

### 8.2.2 Mạng chia cắt: quy tắc đa số

Cả Khepri lẫn quorum queue dùng Raft: một thao tác chỉ commit khi đa số *thành viên của nhóm Raft đó* ghi được. Khác nhau ở chỗ thành viên là ai. Với **Khepri**, mỗi node có một replica metadata, nên đa số tính trên toàn bộ node của cluster: phía có đa số node tiếp tục ghi metadata (khai báo queue, binding), phía thiểu số không ghi được. Với **quorum queue**, đa số tính trên các replica *của riêng queue đó*: queue tiếp tục ở phía chứa đa số replica của nó, kể cả khi phía đó có ít node hơn (ví dụ cluster 5 node chia 3|2, queue 3 replica có 2 replica ở phía 2 node). Phía không có đa số replica thì không commit được, bất kể leader cũ nằm ở đâu.

```mermaid
flowchart LR
  subgraph A["Phía đa số (2 node)"]
    N1[node 1] --- N2[node 2]
  end
  subgraph B["Phía thiểu số (1 node)"]
    N3[node 3]
  end
  A -. mạng đứt .- B
  A -->|"metadata: ghi được; QQ: theo đa số replica của từng queue"| OK[khả dụng]
  B -->|"metadata: không ghi được; QQ: theo đa số replica của từng queue"| STOP[không ghi metadata được]
```

Classic queue vẫn khác: nó chỉ sống trên một node. Nếu node đó nằm ở phía thiểu số, client ở phía đa số không dùng được queue đó.

Hành vi partition ở các bản 4.0–4.2 khi cluster đã bật Khepri nhưng vẫn còn cấu hình `cluster_partition_handling` khác nhau theo bản; hãy đối chiếu docs của đúng phiên bản. Từ 4.3, câu trả lời đơn giản: Raft đa số.

### 8.2.3 Kích thước cluster

Raft cần đa số, nên cluster 2 node **không chịu được** mất node nào (mất 1 thì còn 1/2, không phải đa số). Docs khuyến nghị mạnh số node lẻ: 1, 3, 5, 7. Cluster 4 hoặc 6 node có cùng mức chịu lỗi với 3 hoặc 5 nhưng tốn thêm một node. Với quorum queue, docs khuyến nghị không đặt trên hơn 7 node và lưu ý hiệu năng giảm khi vượt 5 replica (chương 3). Nếu cần trải trên nhiều data center trong cùng một cluster (khi độ trễ cho phép, xem 8.2.5), cần ít nhất 3 site để mất một site vẫn còn đa số.

Kích thước nhóm mặc định của quorum queue là 3. Trong cluster 5 node, mỗi quorum queue chỉ nằm trên 3 trong 5 node. Thêm node *không* tự động thêm replica cho queue đã tồn tại. Công cụ quản lý thành viên: `rabbitmq-queues add_member`, `delete_member`, `grow` (thêm replica trên node mới cho nhiều queue), `shrink`. Docs quorum queue mô tả **continuous membership reconciliation**: broker tự điều chỉnh số replica về mục tiêu. Tính năng này **tắt theo mặc định** (`quorum_queue.continuous_membership_reconciliation.enabled = false`); chu kỳ mặc định 3.600.000 ms (1 giờ).

### 8.2.4 Hình thành cluster và client

Node tìm nhau qua **peer discovery**. Classic config (danh sách node tĩnh) và DNS có sẵn; AWS, Kubernetes, Consul, etcd là plugin, phải bật trước lần khởi động đầu. Trên Kubernetes, Cluster Operator lo phần này ([chương 9](./09-operations.md)).

Phía client, Java client từ 4.0.0 bật mặc định **automatic recovery** (tự kết nối lại) và **topology recovery** (khai báo lại exchange, queue, binding, consumer mà client đã tạo). Topology recovery có ích cho queue exclusive/auto-delete của client, nhưng có thể xung đột với topology do operator quản lý: client khai báo lại queue/binding theo bản nó nhớ, nên có thể tạo lại queue mà operator đã xoá, hoặc khai báo argument khác và bị đóng channel (`PRECONDITION_FAILED`). Nếu Topology Operator quản lý topology, hãy tắt topology recovery và chỉ giữ automatic recovery. Client nên được cấu hình nhiều địa chỉ node, hoặc trỏ tới một load balancer, để kết nối lại vào node còn sống.

### 8.2.5 Giới hạn địa lý: vì sao không clustering qua WAN

Mọi thao tác ghi metadata và mọi commit của quorum queue đều chờ đa số. Latency của mỗi publish có confirm vì thế ít nhất bằng một round-trip tới replica nhanh thứ hai. Với các node cùng LAN, con số này dưới 1 ms. Với RTT 80 ms giữa các node, mỗi confirm thêm ít nhất 80 ms. Mạng WAN còn hay mất gói: follower không nhận được heartbeat của leader trong thời hạn, coi leader đã chết và mở cuộc bầu mới, nên leader bị bầu lại liên tục.

Docs đưa ngưỡng cụ thể: độ trễ 10–100 ms có thể chạy được nếu cẩn thận; **trên 100 ms hoặc có mất gói thấy được thì không khuyến nghị clustering**, nên dùng Shovel hoặc Federation.

### 8.2.6 Federation và shovel

Cả hai đều chuyển message giữa các broker (hoặc cluster) **độc lập**, bất đồng bộ, và giả định liên kết có thể đứt bất kỳ lúc nào.

- **Federation**: liên kết lỏng theo nhu cầu. *Exchange federation* đưa message publish ở exchange upstream sang exchange downstream. *Queue federation* để queue downstream kéo message từ upstream khi consumer downstream có năng lực mà không có consumer nào khác. Cấu hình bằng upstream (runtime parameter) + policy. Thiết kế cho WAN, cho phép các broker khác phiên bản và khác miền quản trị. Phía downstream là bên mở kết nối tới upstream.
- **Shovel**: node chạy shovel mở kết nối tới cả nguồn và đích; một "máy bơm" một chiều, chuyển message vô điều kiện từ nguồn tới đích. Hỗ trợ AMQP 0-9-1, AMQP 1.0 và giao thức "local" (mới ở 4.2). Shovel dùng consumer ack và publisher confirm, cho **at-least-once**. Có hai dạng: dynamic (runtime parameter) và static (cấu hình file).

Cả hai đều cho at-least-once **bất đồng bộ**. Khi DC nguồn mất hẳn, message chưa được chuyển sẽ mất hoặc kẹt lại tới khi DC đó hồi phục. RPO (recovery point objective) là lượng dữ liệu có thể mất khi sự cố; RTO là thời gian không phục vụ được. Không có cơ chế nào trong bản open source cho RPO = 0 giữa hai cluster ở hai DC. Bản thương mại Tanzu RabbitMQ có tính năng Warm Standby Replication cho bài toán này; bộ tài liệu này không đề cập sâu.

### 8.2.7 Nâng cấp

Docs ưu tiên **rolling upgrade** (nâng từng node trong cluster đang chạy); khi không làm được thì dùng **blue-green** (dựng cluster mới, chuyển traffic, có thể quay lui). Điều kiện tiên quyết: mọi **stable [feature flag](./appendix-a-glossary.md#feature-flag)** đã bật (feature flag là cờ bật tính năng ở mức cluster; đã bật thì không hạ cấp node xuống phiên bản không biết flag đó được, nên việc bật flag là điểm không quay lui), không có alarm, đã sao lưu thư mục dữ liệu, và giữ được quorum trong lúc nâng (3 node thì ít nhất 2 phải sống).

Đường nâng cấp được phép theo docs:

| Từ | Lên được |
|---|---|
| 3.13.x | 4.0, 4.1, 4.2 |
| 4.0.x | 4.1, 4.2 |
| 4.1.x | 4.2 |
| 4.2.x | 4.3 |

4.3 chỉ lên được từ 4.2, nên từ 3.13 phải đi 3.13 → 4.2 → 4.3. Trước khi lên 4.3, hãy chắc chắn cluster đã chạy trên Khepri (feature flag `khepri_db`), vì 4.3 không còn Mnesia. Riêng cluster 3.13 *đã bật Khepri* (khi đó Khepri còn experimental) **không nâng cấp được lên 4.x**, bắt buộc blue-green.

## 8.3 Ví dụ thực tế

Bối cảnh: một công ty thanh toán có hai data center, Hà Nội và TP.HCM, độ trễ khoảng 25 ms, đôi khi mất gói vào giờ cao điểm. Yêu cầu: mất một DC thì DC kia vẫn nhận lệnh thanh toán; báo cáo tổng hợp ở HCM cần mọi sự kiện từ cả hai nơi.

Phương án bị loại: một cluster 3 node trải hai DC (2 + 1). Mất DC có 2 node thì DC còn lại là thiểu số và dừng ghi. Thêm vào đó, mất gói giờ cao điểm vượt ngưỡng docs khuyến nghị.

Phương án chọn: **mỗi DC một cluster 3 node**, ứng dụng ở mỗi DC publish vào cluster của mình, và **shovel** chuyển sự kiện cần tổng hợp từ Hà Nội sang HCM.

```bash
# Trên cluster HCM: dynamic shovel kéo sự kiện từ HN về exchange tổng hợp.
rabbitmqctl set_parameter shovel hn-to-hcm-events '{
  "src-protocol": "amqp091",
  "src-uri": "amqps://shovel:***@rabbit-hn.internal",
  "src-queue": "events.to-hcm",
  "dest-protocol": "amqp091",
  "dest-uri": "amqp://",
  "dest-exchange": "events.aggregate",
  "ack-mode": "on-confirm"
}'
```

```bash
# Kiểm tra trước khi nâng cấp mỗi cluster lên 4.3
rabbitmq-diagnostics check_local_alarms
rabbitmqctl list_feature_flags        # mọi stable flag phải "enabled"
rabbitmqctl enable_feature_flag all
rabbitmq-diagnostics list_deprecated_features
```

Lý do thiết kế:

- **Hai cluster độc lập** thay vì một cluster trải rộng: mỗi DC tự đủ đa số. Cái giá: không có namespace chung; ứng dụng phải biết DC của mình.
- **Shovel đặt ở phía đích (HCM)**: kết nối WAN do HCM khởi tạo, nên chỉ cần mở firewall chiều HCM → HN; publish tới đích là cục bộ nên confirm nhanh, chỉ phần consume đi qua WAN. Trên HN, `events.to-hcm` (quorum queue) được bind vào exchange sự kiện; ứng dụng ở HCM publish thẳng vào `events.aggregate`. Khi liên kết đứt, message nằm lại ở `events.to-hcm` chờ đồng bộ tiếp. `ack-mode: on-confirm` nghĩa là chỉ ack nguồn sau khi đích confirm, tức at-least-once; hệ thống báo cáo ở HCM phải chịu được trùng.
- **Lệnh thanh toán không được shovel**: mỗi lệnh xử lý ở DC nhận nó. Nếu DC Hà Nội chỉ mất kết nối, lệnh *đang nằm trong queue* ở đó bị trễ tới khi DC hồi phục (RTO > 0); nếu DC bị phá huỷ hẳn, các lệnh đó mất (RPO > 0). Lệnh mới được định tuyến sang HCM ở tầng ứng dụng/DNS. Đây là giới hạn phải ghi vào thiết kế, không giấu.

## 8.4 Trade-off & so sánh

| Kiến trúc | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Node đơn | — | Dev, dữ liệu tạm | Mọi yêu cầu HA | Thấp |
| Cluster 3 node, một LAN | Raft đa số cho metadata và quorum queue | Mặc định production; chịu mất 1 node | Mất cả DC | Trung bình |
| Cluster 5 node | Như trên, chịu mất 2 node | Bảo trì một node trong khi vẫn chịu được lỗi thêm một node | Commit chờ nhiều replica hơn nếu queue có 5 replica | Cao hơn |
| Cluster trải 3 site cùng vùng (< 10 ms) | Raft đa số qua site | Mất một site vẫn chạy, RPO = 0 cho quorum queue *nếu* mỗi queue có replica ở cả ba site | Latency ghi tăng; nhạy với mạng giữa site | Cao |
| Cluster trải WAN (> 100 ms) | — | Không khuyến nghị | Latency, bầu lại leader, khả dụng kém | Rất cao |
| Hai cluster + federation | Kéo theo nhu cầu, bất đồng bộ | Chia sẻ một phần topology giữa DC, liên kết lỏng | RPO > 0; khó suy luận thứ tự | Trung bình |
| Hai cluster + shovel | Bơm một chiều, at-least-once | Chuyển luồng cụ thể (tổng hợp, di chuyển dữ liệu) | RPO > 0; duplicate | Trung bình |

**Khuyến nghị.** Mặc định **cluster 3 node trong một vùng LAN**, mọi queue nghiệp vụ là quorum queue. Đa DC thì **mỗi DC một cluster + shovel cho các luồng cần di chuyển**, chấp nhận RPO > 0 và ghi rõ trong thiết kế. Mình chỉ trải một cluster qua 3 site khi độ trễ giữa các site dưới khoảng 10 ms và mạng ổn định, và yêu cầu RPO = 0 đủ giá trị để trả thêm latency. Ngưỡng 10 ms là lựa chọn của mình, không phải của docs (docs chỉ nói 10–100 ms có thể chạy nếu cẩn thận): dưới mức đó mỗi confirm chỉ thêm vài ms, cùng bậc với latency ghi đĩa. Trong chương này "LAN" bao gồm các site cùng vùng có độ trễ thấp như vậy, còn "WAN" là liên kết giữa các vùng. RPO = 0 chỉ đúng khi mỗi quorum queue có replica ở cả ba site; cách đơn giản nhất là một node mỗi site, nếu nhiều node mỗi site thì phải kiểm tra thành viên của từng queue.

## 8.5 Best practices

- **Số node lẻ: 3 hoặc 5.** Vì sao: Raft cần đa số; node chẵn không tăng khả năng chịu lỗi. Khi không áp dụng: node đơn cho môi trường không cần HA.
- **Sau khi thêm node, chủ động phân bổ lại replica (`grow`) hoặc bật continuous membership reconciliation.** Vì sao: queue đã tồn tại không tự có replica trên node mới; mặc định reconciliation tắt. Khi không áp dụng: cluster không đổi kích thước.
- **Bật mọi stable feature flag ngay sau mỗi lần nâng cấp.** Vì sao: lần nâng cấp kế tiếp yêu cầu điều đó; để dồn lại sẽ chặn đường nâng cấp đúng lúc cần vá bảo mật. Khi không áp dụng: đang trong cửa sổ có thể cần quay lui về phiên bản trước.
- **Không clustering qua liên kết > 100 ms hoặc có mất gói.** Vì sao: mỗi commit chờ round-trip WAN; mất gói gây bầu lại leader. Khi không áp dụng: liên kết 10–100 ms ổn định, đã đo đạc và chấp nhận latency confirm tăng (xem 8.4).
- **Cấu hình client với nhiều địa chỉ node hoặc load balancer, và kiểm tra hành vi topology recovery.** Vì sao: kết nối lại vào node còn sống; tránh client khai báo lại topology trái với operator. Khi không áp dụng: dev một node; nếu Topology Operator quản lý topology thì tắt topology recovery thay vì chỉ kiểm tra.

## 8.6 Lỗi thường gặp trong production

- **Triệu chứng**: sau khi một node chết, một số queue không dùng được dù cluster 3 node "có HA". **Nguyên nhân**: đó là classic queue (từ 4.0 không còn mirroring). **Phát hiện**: `rabbitmqctl list_queues name type` (lọc `classic`) và kiểm tra queue đó nằm trên node nào trong management UI hoặc HTTP API. **Khắc phục**: chuyển sang quorum queue.
- **Triệu chứng**: thêm 2 node mới vào cluster nhưng chúng gần như không có tải; node cũ vẫn quá tải. **Nguyên nhân**: replica và leader của queue cũ không tự di chuyển. **Phát hiện**: phân bố leader/replica theo node. **Khắc phục**: `rabbitmq-queues grow` rồi `rebalance`; bật reconciliation nếu phù hợp.
- **Triệu chứng**: nâng cấp từ 3.13 thẳng lên 4.3 thất bại. **Nguyên nhân**: 4.3 chỉ lên được từ 4.2. **Phát hiện**: log khởi động, kiểm tra feature flag. **Khắc phục**: 3.13 → 4.2 → 4.3; bật mọi feature flag ở mỗi bước; nếu 3.13 đã bật Khepri thì dùng blue-green.
- **Triệu chứng**: cluster trải hai DC, mỗi lần mạng chập chờn thì latency publish tăng vọt và leader bị bầu lại liên tục. **Nguyên nhân**: Raft trên liên kết WAN không ổn định. **Phát hiện**: `rabbitmq_raft_term` tăng nhanh; latency confirm. **Khắc phục**: tách thành cluster theo DC + shovel/federation.
- **Triệu chứng**: shovel ngừng chuyển, message dồn ở queue nguồn. **Nguyên nhân**: liên kết đứt, credential hết hạn, hoặc đích có alarm. **Phát hiện**: trạng thái shovel (`rabbitmqctl shovel_status`); độ sâu queue nguồn. **Khắc phục**: alert trên trạng thái shovel và độ sâu queue nguồn.

## 8.7 Câu hỏi Senior/Architect

1. Cluster 4 node và cluster 3 node chịu lỗi giống nhau thế nào? *Ý chính*: đa số của 4 là 3; vẫn chỉ chịu mất 1 node.
2. Vì sao 4.3 bỏ hẳn `pause_minority`/`autoheal`? *Ý chính*: Khepri dùng Raft; phía thiểu số tự động không ghi được; không còn split-brain metadata cần chữa.
3. Một classic queue và một quorum queue cùng nằm trên node thuộc phía thiểu số khi mạng chia cắt. Client ở phía đa số thấy gì với từng queue? *Ý chính*: classic không dùng được; quorum bầu leader mới ở phía đa số nếu có đủ replica.
4. Thiết kế đa DC cho lệnh thanh toán với yêu cầu "mất một DC không mất lệnh nào". RabbitMQ open source đáp ứng tới đâu? *Ý chính*: cluster trải 3 site độ trễ thấp cho RPO = 0; hai cluster + shovel thì RPO > 0; ranh giới với giải pháp thương mại.
5. Federation và shovel: chọn cái nào để gom sự kiện từ 10 cửa hàng về trung tâm? *Ý chính*: shovel (một chiều, vô điều kiện) hoặc exchange federation; chi phí cấu hình; ai khởi tạo kết nối qua firewall.
6. Lên kế hoạch nâng cấp một cluster 3.13 (Mnesia) lên 4.3 với downtime tối thiểu. *Ý chính*: 3.13 → 4.2 → 4.3, rolling, bật feature flag và `khepri_db`, kiểm tra deprecated feature, quorum giữ được.

## Nguồn tham khảo

- RabbitMQ docs — Clustering Guide: https://www.rabbitmq.com/docs/clustering
- RabbitMQ docs — Cluster Formation and Peer Discovery: https://www.rabbitmq.com/docs/cluster-formation
- RabbitMQ docs — Metadata store (Khepri): https://www.rabbitmq.com/docs/metadata-store
- RabbitMQ docs — Clustering and Network Partitions: https://www.rabbitmq.com/docs/partitions
- RabbitMQ blog — RabbitMQ 4.3 release (2026-04-23): https://www.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release
- RabbitMQ docs — Quorum Queues (membership, reconciliation): https://www.rabbitmq.com/docs/quorum-queues
- RabbitMQ docs — Upgrading RabbitMQ: https://www.rabbitmq.com/docs/upgrade
- RabbitMQ docs — Federation Plugin: https://www.rabbitmq.com/docs/federation
- RabbitMQ docs — Shovel Plugin: https://www.rabbitmq.com/docs/shovel
- RabbitMQ docs — Production Checklist: https://www.rabbitmq.com/docs/production-checklist
- RabbitMQ Java client API guide (automatic recovery): https://www.rabbitmq.com/client-libraries/java-api-guide
