---
title: Tổng quan
chapter: 0
status: final
updated: 2026-10-09
---

# 0. Tổng quan

> **Tóm tắt** — Bộ tài liệu này dạy cách thiết kế hệ thống quanh domain event: từ việc tìm ra đúng event và đúng ranh giới, tới việc vận hành chúng tin cậy trên hệ phân tán. Mục tiêu không phải thuộc pattern mà là tự ra được quyết định thiết kế, biết mình đang đánh đổi cái gì, và biết khi nào *không* nên dùng event. Mọi ví dụ xoay quanh *Ăn Liền*, một nền tảng giao đồ ăn hư cấu.

## 0.1 Bộ tài liệu này dành cho ai

Viết cho backend engineer 3–5 năm kinh nghiệm, dùng Java và Spring Boot, đã biết DDD tactical cơ bản (Entity, Value Object, Repository) và đã từng produce/consume trên một message broker. Không giả định bạn đã làm Event Sourcing, CQRS, saga hay EventStorming — đó là những thứ bộ tài liệu dạy.

Code ví dụ dùng Java 25 (LTS), Spring Boot 4.1, Spring Modulith 2.1, Kafka 4.x và PostgreSQL. Phần lớn nội dung ở cấp pattern và áp dụng được cho stack khác; chỗ nào quyết định phụ thuộc vào version cụ thể, chương đó ghi rõ version và ngày tra cứu.

Đọc hết khoảng 4–5 giờ. Mỗi chương tự đứng được nhờ phần "Tiền đề" ở đầu chương.

## 0.2 Bản đồ khái niệm

Các chương 4–15 đi theo **vòng đời của một sự kiện**: sinh ra trong aggregate, được định hình, vượt ranh giới context, được phát tin cậy, được tiêu thụ, điều phối quy trình, được lưu làm nguồn sự thật, được chiếu thành read model, được suy ra từ luồng thô, tiến hoá theo thời gian, được kiểm thử và quan sát, rồi được đưa vào hệ thống thật. Chương 1–3 dựng nền: ngôn ngữ chung, ranh giới và cách khám phá domain.

```mermaid
flowchart LR
  UL[ubiquitous language<br/>ch 2] -->|part-of| BC[bounded context<br/>ch 2]
  ES_W[EventStorming / Event Modeling<br/>ch 3] -->|khám phá| BC
  ES_W -->|khám phá| DE[domain event<br/>ch 5]
  INV[invariant<br/>ch 4] -->|định nghĩa| AGG[aggregate<br/>ch 4]
  AGG -->|phát| DE
  DE -->|dịch thành| IE[integration event<br/>ch 6]
  DE -->|ghi vào| OUT[transactional outbox<br/>ch 7]
  OUT -->|at-least-once| CON[idempotent consumer<br/>ch 8]
  CON --> PM[saga / process manager<br/>ch 9]
  CON --> PRJ[projection / read model<br/>ch 11]
  DE -->|nguồn sự thật trong| EVS[Event Sourcing<br/>ch 10]
  EVS --> PRJ
  STR[stream processing<br/>ch 12] -->|phát hiện| DE
  IE -->|tiến hoá qua| VER[versioning<br/>ch 13]
  EVS -->|tiến hoá qua| VER

  AGG <-.trade-off: kích thước vs phối hợp.-> PM
  IE <-.trade-off: ECST coupling vs callback.-> CON
  EVS <-.trade-off: audit vs chi phí versioning/GDPR.-> VER
  PRJ <-.trade-off: mở rộng đọc vs dữ liệu trễ.-> CON
```

Các cạnh nét đứt là những đánh đổi lớn nhất của bộ tài liệu; mỗi cạnh là khung cho mục "Trade-off & so sánh" của chương tương ứng. Quan sát và kiểm thử (chương 14) và lộ trình áp dụng (chương 15) cắt ngang toàn bộ bản đồ nên không vẽ thành nút riêng.

## 0.3 Đường đọc đề xuất

| Tình huống | Đường đọc | Vì sao |
|---|---|---|
| Học từ đầu | 1 → 2 → 3 → … → 15 | Mỗi chương dựa vào chương trước; luận điểm tích luỹ |
| Đang thiết kế một service mới | 1 → 2 → 4 → 5 → 6 → 7 → 8 | Đủ để ra quyết định ranh giới, event, phát và tiêu thụ |
| **Đang có sự cố production** | xem bảng dưới | Đi thẳng vào chương có triệu chứng |
| Cân nhắc Event Sourcing / CQRS | 1 → 4 → 10 → 11 → 13 | Hiểu cái giá trước khi quyết định |
| Đưa event-driven vào monolith đang chạy | 1 → 15 → 2 → 3, rồi theo khung quyết định 15.4.1 | Lộ trình trước, chi tiết sau |

Tra theo triệu chứng:

| Triệu chứng | Đọc trước |
|---|---|
| Event mất, đơn tồn tại nhưng không ai phản ứng | [7.6](./07-reliable-publishing-outbox.md), [14.6](./14-testing-observability.md) |
| Xử lý trùng (hoàn tiền hai lần, hai phiếu nấu) | [8.2.1–8.2.2](./08-consumer-idempotency-ordering.md) |
| Event đến sai thứ tự | [8.2.3–8.2.4](./08-consumer-idempotency-ordering.md) |
| Một partition đứng, lag tăng tuyến tính | [8.6](./08-consumer-idempotency-ordering.md) |
| Quy trình treo ở một bước | [9.6](./09-saga-process-manager.md) |
| Retry storm, `OptimisticLockException` | [4.6](./04-aggregate-consistency-boundary.md) |
| Người dùng thấy dữ liệu cũ ngay sau thao tác | [11.2.4](./11-cqrs-read-models.md) |
| Consumer vỡ sau khi producer deploy | [13.6](./13-event-versioning.md) |
| Đĩa PostgreSQL đầy vì WAL | [7.6](./07-reliable-publishing-outbox.md) |

## 0.4 Phạm vi & non-goals

Bộ tài liệu bao phủ: strategic design (bounded context, context map) nhìn qua lăng kính event; khám phá domain; aggregate và consistency boundary; thiết kế domain event và integration event; outbox, CDC, consumer idempotent, ordering, retry; saga và process manager; Event Sourcing (gồm DCB và xoá dữ liệu cá nhân); CQRS; stream processing ở góc nhìn domain; versioning; kiểm thử và quan sát; lộ trình áp dụng và anti-pattern; bản đồ công cụ JVM.

**Không** bao phủ, có chủ đích:

| Không có ở đây | Vì sao | Tìm ở đâu |
|---|---|---|
| Vận hành, tuning, HA của Kafka/RabbitMQ | Ngoài trọng tâm thiết kế | Tài liệu broker; bộ [rabbitmq-deep-dive](../rabbitmq-deep-dive/README.md) |
| DDD tactical cơ bản (Entity, Value Object, Repository) | Giả định người đọc đã biết | Evans, *Domain-Driven Design*; Vernon, *Implementing DDD* |
| "Event" theo nghĩa reactive programming, event loop, GUI | Khác khái niệm | — |
| Hạ tầng microservices chung (service mesh, API gateway, K8s) | Chỉ đề cập ở điểm giao: scale consumer theo lag (8.2.6), trace context qua message (14.2.5) | — |
| Vận hành chi tiết Flink, Kafka Streams, Debezium, workflow engine | Ngoài trọng tâm thiết kế | Tài liệu chính thức của từng công cụ |
| Pipeline analytics, data warehouse, data mesh | Ngoài phạm vi | — |
| Hướng dẫn cài đặt, benchmark | Lỗi thời nhanh | — |
| Quản trị thay đổi tổ chức | Ngoài phạm vi kỹ thuật | Team Topologies (chỉ nhắc ở chương 2) |
| Listen-to-yourself (biến thể outbox) | Không đổi quyết định outbox/CDC ở chương 7 | — |
| Hệ sinh thái ngoài JVM | Đối tượng đọc là Java | Chỉ nhắc Marten như tham chiếu khái niệm |

## 0.5 Quy ước trong tài liệu

- **Thuật ngữ** giữ nguyên tiếng Anh, giải thích bằng tiếng Việt ở lần xuất hiện đầu và link tới [Phụ lục A](./appendix-a-glossary.md). Không dịch nửa vời, để bạn tìm thêm tài liệu được.
- **Cấu trúc chương** cố định bảy mục: khái niệm & bài toán gốc, cơ chế, ví dụ, trade-off, best practices, lỗi production, câu hỏi senior. Học cách đọc một chương là đọc được cả bộ.
- **Bảng trade-off** luôn có cột "khi nào thắng" và "khi nào thua", theo sau là khuyến nghị có chủ kiến và điều kiện khiến tác giả đổi ý.
- **Best practice** luôn có dạng: làm gì → vì sao (cơ chế) → khi nào không áp dụng.
- **Mức độ chắc chắn**: fact có nguồn được trích dẫn trong mục "Nguồn tham khảo" của chương và gom ở [Phụ lục B](./appendix-b-references.md); suy luận được viết kèm chuỗi lý do; quan điểm cá nhân được gắn nhãn ("quan điểm của tôi", "tôi khuyến nghị"); điều chưa xác minh được ghi rõ là chưa xác minh. Những phần dễ lỗi thời nhất được liệt kê ở [Phụ lục D](./appendix-d-maintenance.md).
- **Version và ngày**: mọi version là "tính đến 10/2026"; nguồn có ngày truy cập.
