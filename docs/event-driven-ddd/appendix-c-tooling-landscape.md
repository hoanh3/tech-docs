---
title: Bản đồ công cụ trên JVM
chapter: C
status: final
updated: 2026-10-09
---

# Phụ lục C. Bản đồ công cụ trên JVM

> **Tóm tắt** — Phụ lục này liệt kê các công cụ cho từng nhu cầu trong bộ tài liệu — event store, outbox/CDC, workflow, schema registry, framework — kèm license, mô hình triển khai và trường hợp không nên chọn. Đây là phần dễ lỗi thời nhất: mọi version là "tính đến 10/2026", ngày phát hành bị bỏ có chủ đích vì nguồn tra cứu cho kết quả không nhất quán, và license cần được kiểm tra lại trước khi quyết định. Phụ lục không khuyến nghị một vendor duy nhất; khuyến nghị theo bối cảnh nằm trong từng chương.
>
> **Tiền đề** — [Chương 6](./06-integration-events-contracts.md), [Chương 7](./07-reliable-publishing-outbox.md), [Chương 9](./09-saga-process-manager.md), [Chương 10](./10-event-sourcing.md)

## C.1 Cách đọc phụ lục

Mỗi bảng có cột **license** vì license thay đổi khuyến nghị nhiều hơn tính năng: ít nhất ba thay đổi license trong giai đoạn 2024–2026 (Camunda 8.6, Axon Server 2026.0, KurrentDB 26.2) đều thu hẹp phần dùng miễn phí cho production. Version và license lấy từ trang release/repo của từng dự án, độ tin cậy trung bình — kiểm tra lại trước khi quyết định. Cột **trạng thái/lock-in** ghi độ trưởng thành và mức ràng buộc vào mô hình lập trình. Cột **không nên chọn khi** là phần quan trọng nhất của mỗi dòng; một công cụ không có điều kiện loại trừ là một quảng cáo.

Tiêu chí chọn chung, theo thứ tự ưu tiên: (1) mô hình vận hành team bạn gánh được; (2) license tương thích với cách triển khai; (3) mức lock-in vào mô hình lập trình; (4) tính năng.

## C.2 Event store

| Công cụ | Là gì | Version (10/2026) | License | Triển khai | Trạng thái / lock-in | Không nên chọn khi |
|---|---|---|---|---|---|---|
| PostgreSQL tự làm | Bảng event + unique `(stream, version)` (chương 10) | — | PostgreSQL License | Như DB hiện có | Bạn tự duy trì; lock-in thấp | Cần subscription, projection, quản lý stream phức tạp mà không muốn tự viết |
| KurrentDB (trước là EventStoreDB) | Database chuyên cho event sourcing | 26.2.x | Kurrent License v1 — source-available, không phải OSI open source | Self-host; có thể có bản managed (Kurrent Cloud, chưa xác minh) | Trưởng thành; client gRPC riêng | Cần HA/cluster mà không muốn mua license: theo thông báo của Kurrent, từ 26.2 clustering, read replica, archiving, encryption at rest cần license (chi tiết có thể đã đổi trong release note 26.2; bản 26.1 trở về trước giữ clustering miễn phí trong thời gian LTS) |
| Axon Server | Event store + message router cho Axon | 2026.1.x | Phần cơ bản miễn phí, tính năng Enterprise kích hoạt bằng license; từ 2026.0 có giới hạn throughput theo license | Self-host hoặc AxonIQ cloud | Trưởng thành; lock-in cao vào hệ Axon | Không dùng Axon Framework; không muốn ràng buộc license theo throughput |
| EventSourcingDB | Database chuyên cho event sourcing, HTTP API, hỗ trợ Dynamic Consistency Boundary (DCB, chương 10) | — (chưa xác minh được) | Độc quyền; miễn phí tới 25.000 event mỗi instance, kể cả dùng thương mại (theo docs, chưa kiểm tra lại) | Self-host (binary, Docker) | Dự án trẻ; API HTTP riêng | Lưu lượng vượt mức miễn phí mà không có ngân sách; cần mã nguồn mở |
| FactCast | Event store trên PostgreSQL, client Java | — (chưa xác minh) | Chưa xác minh | Self-host | Chưa xác minh | Chưa xác minh được license và version: chỉ chọn sau khi tự kiểm tra trạng thái duy trì |

Nguồn: [KurrentDB releases; KurrentDB licensing; Kurrent 25.0; Axon Server release notes; EventSourcingDB docs; FactCast docs].

## C.3 Outbox và CDC

| Công cụ | Là gì | Version (10/2026) | License | Triển khai | Trạng thái / lock-in | Không nên chọn khi |
|---|---|---|---|---|---|---|
| Debezium | CDC đọc log giao dịch DB; có Outbox Event Router | 3.7 | Apache-2.0 | Kafka Connect, Debezium Server, Operator | Rất tích cực; lock-in thấp | Không có đội vận hành Kafka Connect; không giám sát được replication slot (chương 7) |
| Spring Modulith (Event Publication Registry) | Outbox dạng thư viện trong ứng dụng Spring | 2.1.x | Apache-2.0 | Thư viện | Tích cực; gắn với Spring | Cần thứ tự commit toàn cục chặt: publication được giao cho từng listener sau commit, không theo thứ tự commit toàn cục; mỗi event thêm một lần ghi và cập nhật bảng registry (chương 7) |
| Eventuate Tram | Messaging transactional + saga cho Spring/Micronaut/Quarkus | 0.37.x | Apache-2.0 | Thư viện + dịch vụ CDC riêng | Duy trì, nhịp phát hành thấp, version trước 1.0 | Cần cộng đồng lớn; không muốn vận hành thêm dịch vụ CDC của Eventuate |
| Outbox tự viết (polling `xid8`) | Bảng outbox + relay (chương 7) | — | — | Trong ứng dụng | Bạn tự duy trì | Thông lượng cao; DB có transaction dài thường xuyên |

Nguồn: [Debezium releases; Spring Modulith releases; Eventuate Tram].

## C.4 Workflow và saga

| Công cụ | Là gì | Version (10/2026) | License | Triển khai | Trạng thái / lock-in | Không nên chọn khi |
|---|---|---|---|---|---|---|
| Temporal | Workflow-as-code, timer và lịch sử bền vững | Server 1.32.x; Java SDK 1.40.x | Server: MIT; Java SDK: Apache-2.0 | Self-host (cần DB + visibility store) hoặc Temporal Cloud | Tích cực; lock-in cao vào mô hình workflow | Không chấp nhận ràng buộc workflow code phải deterministic; luồng đơn giản |
| Camunda 8 (Zeebe) | Workflow engine dựa trên BPMN | 8.10.x | Từ 8.6: Camunda License 1.0, miễn phí dev/test; production self-managed cần license (có hình thức license miễn phí riêng — kiểm tra điều kiện trước khi dựa vào) | Self-managed hoặc SaaS | Trưởng thành; lock-in vào BPMN | Không có ngân sách license production; team không muốn mô hình BPMN |
| Conductor (conductor-oss, Orkes duy trì) | Workflow định nghĩa bằng JSON DSL | 3.32.x | Apache-2.0 | Self-host hoặc Orkes cloud | Tích cực; lock-in vào DSL | Muốn workflow-as-code; cần tính năng chỉ có ở bản Orkes |
| Process manager tự viết | Bảng trạng thái + bảng deadline (chương 9) | — | — | Trong ứng dụng | Bạn tự duy trì | Nhiều loại quy trình dài, cần UI xem lịch sử từng instance |

Nguồn: [Temporal; Temporal Java SDK; Camunda licensing; Camunda licenses; Conductor].

## C.5 Schema registry

| Công cụ | Là gì | Version (10/2026) | License | Triển khai | Trạng thái / lock-in | Không nên chọn khi |
|---|---|---|---|---|---|---|
| Confluent Schema Registry | Registry chuẩn de facto cho Kafka | — (chưa xác minh) | Server: Confluent Community License; client/serde: Apache-2.0 | Self-host hoặc Confluent Cloud | Chuẩn de facto | Định cung cấp registry như dịch vụ SaaS cạnh tranh (CCL cấm) |
| Apicurio Registry | Registry đa format, API tương thích Confluent | 3.3.x | Apache-2.0 | Self-host, nhiều backend lưu trữ | Tích cực; API tương thích Confluent | Phụ thuộc tính năng chỉ có ở Confluent; đang ở v2 và chưa sẵn sàng migrate API |
| Karapace (Aiven) | Thay thế drop-in cho Schema Registry và REST proxy | 6.2.x | Apache-2.0 | Self-host hoặc qua Aiven | Viết bằng Python | Cần đảm bảo tương đương hoàn toàn với Confluent; team không muốn vận hành một dịch vụ Python |

Nguồn: [Confluent Schema Registry repo; Apicurio Registry; Karapace].

## C.6 Framework và thư viện DDD

| Công cụ | Là gì | Version (10/2026) | License | Không nên chọn khi |
|---|---|---|---|---|
| Axon Framework | CQRS/ES framework; từ bản 5 hỗ trợ DCB | 5.x (mốc GA cuối 2025 được giữ vì nó quyết định dùng 4.x hay 5.x) | Apache-2.0 | Không muốn ràng buộc vào mô hình lập trình Axon; đang ở 4.x và chưa sẵn sàng migration lớn |
| Spring Modulith | Module hoá ứng dụng Spring, kiểm tra ranh giới, event registry | 2.1.x | Apache-2.0 | Không dùng Spring |
| jMolecules | Annotation/interface cho khái niệm DDD và kiến trúc (`@DomainEvent`, `@AggregateRoot`...) | 2.0.x (có thể đã có bản mới hơn) | Apache-2.0 | Cần hành vi runtime — jMolecules chỉ cung cấp từ vựng và tích hợp kiểm tra |
| Marten (.NET) | Event store và document DB trên PostgreSQL | — | — | Chỉ dùng làm tham chiếu khái niệm (high water mark, chương 10); không thuộc hệ JVM |

Nguồn: [Axon Framework releases; Axon 5 release; Spring Modulith; jMolecules; Marten async daemon].

## C.7 Nguồn tham khảo

- [KurrentDB releases] https://github.com/kurrent-io/KurrentDB/releases — truy cập 2026-10-08.
- [KurrentDB licensing] Kurrent, "Licensing in KurrentDB v26.2 and beyond". https://kurrentdb.kurrent.io/blog/licensing-in-kurrentdb-v26-2-and-beyond-what-s-free-and-what-s-licensed — truy cập 2026-10-08.
- [Kurrent 25.0] Kurrent, KurrentDB 25.0 release. https://www.kurrent.io/releases/kurrentdb/25-0/ — truy cập 2026-10-08.
- [Axon Server release notes] AxonIQ, Axon Server 2026.1 major releases. https://docs.axoniq.io/axon-server-reference/v2026.1/rn-as-major-releases/ — truy cập 2026-10-08.
- [EventSourcingDB docs] https://docs.eventsourcingdb.io/ — truy cập 2026-10-08.
- [FactCast docs] https://docs.factcast.org/about/ — truy cập 2026-10-08.
- [Debezium releases] https://debezium.io/releases/ — truy cập 2026-10-08.
- [Spring Modulith releases] https://github.com/spring-projects/spring-modulith/releases — truy cập 2026-10-08.
- [Spring Modulith] https://docs.spring.io/spring-modulith/reference/events.html — truy cập 2026-10-08.
- [Eventuate Tram] https://github.com/eventuate-tram/eventuate-tram-core — truy cập 2026-10-08.
- [Temporal] https://github.com/temporalio/temporal — truy cập 2026-10-08.
- [Temporal Java SDK] https://github.com/temporalio/sdk-java/releases — truy cập 2026-10-08.
- [Camunda licensing] Camunda, "Licensing update for Camunda 8 Self-Managed", 04/2024. https://camunda.com/blog/2024/04/licensing-update-camunda-8-self-managed/ — truy cập 2026-10-08.
- [Camunda licenses] https://docs.camunda.io/docs/reference/licenses/ — truy cập 2026-10-08.
- [Conductor] https://github.com/conductor-oss/conductor — truy cập 2026-10-08.
- [Confluent Schema Registry repo] https://github.com/confluentinc/schema-registry — truy cập 2026-10-08.
- [Apicurio Registry] https://github.com/Apicurio/apicurio-registry — truy cập 2026-10-08.
- [Karapace] https://github.com/aiven-open/karapace — truy cập 2026-10-08.
- [Axon Framework releases] https://github.com/AxonFramework/AxonFramework/releases — truy cập 2026-10-08.
- [Axon 5 release] https://discuss.axoniq.io/t/axon-framework-release-5-0-0/6511 — truy cập 2026-10-08.
- [jMolecules] https://github.com/xmolecules/jmolecules — truy cập 2026-10-08.
- [Marten async daemon] https://martendb.io/events/projections/async-daemon.html — truy cập 2026-10-08.
