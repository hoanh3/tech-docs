---
title: "Dữ liệu ở tầng hệ thống: sở hữu dữ liệu, CQRS, event sourcing như lựa chọn"
chapter: 12
status: final
updated: 2026-10-11
---

# 12. Dữ liệu ở tầng hệ thống: sở hữu dữ liệu, CQRS, event sourcing như lựa chọn

> **Tóm tắt** — Hai context có thể có ranh giới code hoàn hảo và tích hợp qua event chuẩn mực, nhưng vẫn coupling chặt nếu cùng đọc ghi một bảng. Chương này coi database dùng chung là dependency ẩn mạnh nhất giữa các boundary, và xây nguyên tắc [data ownership](./appendix-a-glossary.md#data-ownership): mỗi dữ liệu có đúng một chủ. Từ đó, chương trả lời câu hỏi hệ quả: các context đọc dữ liệu của nhau thế nào. Chương cũng đặt [CQRS](./appendix-a-glossary.md#cqrs) và [event sourcing](./appendix-a-glossary.md#event-sourcing) vào đúng vị trí: chúng là lựa chọn kiến trúc đắt tiền, có điều kiện, không phải mặc định. Đọc xong, bạn có thể chọn mô hình lưu trữ cho từng context và nói được khi nào CQRS đáng chi phí.
>
> **Tiền đề** — [Chương 9](./09-components-to-services.md), [Chương 10](./10-bounded-context.md), [Chương 11](./11-integration.md) (outbox, integration event).
>
> **Câu hỏi chương này trả lời**
> - Vì sao database dùng chung là dependency ẩn, và đo nó thế nào?
> - Khi dữ liệu thuộc về context khác, có những cách nào để đọc nó?
> - CQRS có những mức nào, và mức nào đáng cho hệ thống của bạn?
> - Khi nào event sourcing đáng chi phí?

**Luận điểm của chương**: database dùng chung là dependency ẩn mạnh nhất giữa các boundary; CQRS và event sourcing là lựa chọn kiến trúc đắt tiền, chỉ đáng khi có lực cụ thể.

## 12.1 Khái niệm & bài toán gốc

Đội báo cáo cần thống kê "tỷ lệ bệnh nhân không đến khám theo bác sĩ". Cách nhanh nhất là query thẳng bảng `appointments` của `scheduling`. Ba tháng sau, đội đặt lịch tách cột `status` thành hai cột `status` và `hold_state` để mô hình hóa trạng thái giữ chỗ (chương 5). Migration chạy thành công, test của `scheduling` xanh, còn báo cáo tháng gửi ban giám đốc thì sai số liệu mà không ai biết.

Không có import nào nối `reporting` với `scheduling`, nên mọi rule ArchUnit và Spring Modulith ở chương 8 đều xanh. Coupling nằm ở schema: theo định nghĩa ở chương 2, bảng `appointments` là thứ mà nhiều bên phụ thuộc vào, tức Ca lớn, rất cụ thể (A bằng 0) và hay bị sửa. Đó chính xác là zone of pain, chỉ là nằm ngoài tầm nhìn của mọi công cụ phân tích code. Gọi nó là dependency ẩn *mạnh nhất* vì nó hội đủ ba điều cùng lúc: nằm ở zone of pain, không công cụ phân tích code nào thấy, và vỡ âm thầm lúc chạy thay vì vỡ lúc compile. Shared library cũng coupling chặt nhưng vỡ lúc build; temporal coupling (chương 11) vỡ ồn ào bằng timeout. Bài toán của chương: đưa dependency này ra ánh sáng và kiểm soát hướng của nó.

## 12.2 Cơ chế hoạt động

### 12.2.1 Data ownership

Nguyên tắc: mỗi dữ liệu có đúng một context được quyền ghi và quyết định schema. Context khác có thể đọc, nhưng qua một hợp đồng do chủ sở hữu công bố, không qua cấu trúc lưu trữ nội bộ. Lý do là cùng lập luận với port ở chương 2, chỉ áp cho dữ liệu: schema là chi tiết hiện thực của context sở hữu. Cho phép bên ngoài đọc thẳng schema giống như cho phép bên ngoài gọi class package-private, vì nó đóng băng hiện thực nội bộ.

Trang microservices.io của Chris Richardson tóm tắt trade-off của hai thái cực ([microservices.io](#nguồn-tham-khảo)). *Database per service* cho coupling lỏng (đổi schema không ảnh hưởng service khác) và cho phép chọn công nghệ lưu trữ phù hợp. Đổi lại, transaction nhiều service trở nên phức tạp (phải dùng saga), join xuyên service khó (phải dùng API composition hoặc CQRS), và phải vận hành nhiều loại DB. *Shared database* cho ACID quen thuộc và một DB dễ vận hành. Đổi lại là coupling lúc phát triển (đổi schema phải phối hợp), nhiễu lúc chạy (transaction dài của bên này khóa bên kia), và một DB khó vừa với mọi nhu cầu.

### 12.2.2 Ba mức tách dữ liệu

Giữa hai thái cực có một mức trung gian rất phù hợp cho modular monolith: *schema riêng cho mỗi module trên cùng một instance DB*. Mỗi module có schema PostgreSQL riêng và một DB user riêng chỉ được cấp quyền trên schema của mình. Cơ chế cấp quyền của DB trở thành công cụ enforce, tương tự `package-private` ở chương 8: query xuyên schema thất bại ngay lúc chạy. Chi phí vận hành vẫn là một DB. Muốn hai module chung một transaction thì phải dùng một user có quyền trên cả hai schema, tức là chủ động mở ranh giới; ngoại lệ đó nên được ghi bằng ADR. Khi tách service (chương 9), schema của module được chuyển sang một instance mới mà không cần tách dữ liệu, vì nó đã tách sẵn, với điều kiện không có foreign key, view hay transaction xuyên schema. Nếu có, những chỗ đó phải được gỡ trước khi tách.

### 12.2.3 Đọc dữ liệu của context khác

Có ba cách, mỗi cách tạo ra một kiểu phụ thuộc khác nhau:

- **API composition**: hỏi chủ sở hữu qua API mỗi khi cần. Dữ liệu luôn mới nhất, nhưng tạo phụ thuộc thời gian (chương 11) và tốn chi phí cho mỗi lần đi qua boundary (chương 9).
- **Read model sao chép**: context cần dữ liệu tự giữ một bản sao *chỉ gồm những field nó cần*, cập nhật bằng integration event của chủ sở hữu. Không phụ thuộc thời gian, đọc nhanh, nhưng dữ liệu có độ trễ (eventual consistency).
- **Kho báo cáo riêng**: dữ liệu từ nhiều context được đưa về một kho phân tích (qua event, hoặc qua change data capture, tức đọc log thay đổi của DB), có schema riêng cho mục đích báo cáo. Đây là cách đúng cho mục 12.1: báo cáo phụ thuộc vào *hợp đồng event*, không phụ thuộc vào schema nội bộ. Change data capture chỉ giữ được tính chất này khi nó đọc bảng outbox (chương 11). Nếu nó đọc thẳng bảng `appointments`, báo cáo lại phụ thuộc schema nội bộ như ở mục 12.1.

### 12.2.4 CQRS: một định nghĩa hẹp và ba mức

CQRS là dùng mô hình riêng để ghi và mô hình riêng để đọc. Fowler, trong bài viết năm 2011, ghi nhận Greg Young là người khởi xướng (khoảng năm 2010) và đặt tên theo CQS của Meyer. Fowler cũng cảnh báo thẳng: "for most systems CQRS adds risky complexity" ([martinfowler.com](#nguồn-tham-khảo)). Cảnh báo này đúng khi người ta hiểu CQRS theo nghĩa rộng nhất (hai kho dữ liệu, đồng bộ bằng event). Nhưng CQRS có ba mức, với chi phí rất khác nhau:

1. **Tách đường đọc trong cùng DB**: use case query đi qua một read port trả DTO tối ưu cho hiển thị, không nạp aggregate. Đây gần như chỉ là CQS ở mức use case (chương 4), chi phí rất thấp.
2. **Bảng đọc riêng, cập nhật trong cùng transaction**: thêm bảng hoặc view tối ưu cho truy vấn, ghi cùng transaction với mô hình ghi. Vẫn nhất quán ngay, nhưng mỗi lần ghi phải ghi thêm.
3. **Kho đọc riêng, cập nhật bất đồng bộ**: kho khác (search engine, cache, DB khác) cập nhật qua event. Scale việc đọc độc lập, nhưng đổi lấy eventual consistency, cơ chế rebuild và vận hành thêm một hệ thống.

Mức 1 nên là mặc định. Mức 3 chỉ đáng khi có lực cụ thể: tải đọc lớn hơn tải ghi vài bậc, truy vấn mà mô hình ghi không phục vụ được (tìm kiếm full-text, tổng hợp nặng), hoặc dữ liệu đọc phải gộp từ nhiều context.

### 12.2.5 Event sourcing: quyết định không phải detail

Event sourcing lưu trạng thái dưới dạng chuỗi event bất biến, và trạng thái hiện tại là kết quả của việc replay chuỗi đó. Bài viết của Fowler (2005) nêu cả lợi ích lẫn các điểm khó ([martinfowler.com](#nguồn-tham-khảo)): nhiều người thấy lối mô hình hóa này khó quen; tương tác với hệ thống bên ngoài không theo event là phức tạp, vì khi replay không được gọi lại hệ thống ngoài; replay một chuỗi dài thì chậm, nên cần snapshot; tiến hóa code trong khi các event lịch sử vẫn phải đọc được là khó; và các bản sao đọc có thể bị trễ.

Điểm quan trọng nhất về mặt kiến trúc: theo chương 1, detail là thứ có thể đổi mà không chạm policy. Event sourcing *không* phải detail, vì nó định hình cách domain model được viết (entity được dựng từ event, mọi thay đổi là một event). Vì vậy đây là quyết định phải đưa ra sớm cho từng context và ghi bằng ADR. Nó đáng chi phí khi lịch sử thay đổi *chính là* nghiệp vụ: kiểm toán tài chính, các câu hỏi kiểu "trạng thái lúc 9 giờ sáng thứ Ba là gì", hoặc khi cần phân tích lại dữ liệu cũ theo cách mới. Nó không đáng cho context mà nghiệp vụ chỉ quan tâm trạng thái hiện tại. Thêm một chi phí thường bị bỏ quên: event bất biến xung đột với yêu cầu xóa dữ liệu cá nhân, nên phải có thiết kế riêng cho việc này ngay từ đầu.

### 12.2.6 Eventual consistency là câu hỏi nghiệp vụ

Mỗi khi chọn read model sao chép hay CQRS mức 3, phải trả lời được: *dữ liệu cũ bao lâu thì nghiệp vụ chấp nhận được, và người dùng sẽ thấy gì trong khoảng trễ đó?* Biên lai thanh toán hiển thị tên bác sĩ cũ 5 giây sau khi bác sĩ đổi tên thì không sao. Màn hình đặt lịch hiển thị slot trống mà thực ra đã có người giữ 5 giây trước thì có vấn đề. Lời giải là để lõi của `scheduling` kiểm tra lại khi giữ chỗ (chương 5), còn read model chỉ dùng để *gợi ý*. Một kỹ thuật rẻ là hiển thị thời điểm dữ liệu được cập nhật, biến độ trễ ngầm thành thông tin minh bạch cho người dùng.

## 12.3 Ví dụ thực tế

Context `payment` cần in biên lai có tên bác sĩ, chuyên khoa và giờ khám, tức dữ liệu do `scheduling` sở hữu. Với khoảng 3.000 biên lai mỗi ngày, gọi API sang `scheduling` cho từng biên lai là chấp nhận được về tải. Nhưng nó tạo phụ thuộc thời gian: `scheduling` ngừng thì không in được biên lai. Lựa chọn ở đây là read model sao chép, chỉ gồm các field cần thiết.

```sql
-- Schema của payment; payment là chủ sở hữu bảng này, scheduling không biết nó tồn tại
CREATE TABLE payment.appointment_view (
  appointment_id  uuid PRIMARY KEY,
  doctor_name     text        NOT NULL,
  specialty       text        NOT NULL,
  starts_at       timestamptz NOT NULL,
  source_version  bigint      NOT NULL,      -- version từ event, chống ghi đè bởi event cũ đến muộn
  updated_at      timestamptz NOT NULL DEFAULT now()
);
```

```java
// payment/adapter/in/messaging/AppointmentViewProjection.java — cập nhật read model từ event
package com.clinic.payment.adapter.in.messaging;

@Component
class AppointmentViewProjection {
    private final JdbcClient jdbc;
    AppointmentViewProjection(JdbcClient jdbc) { this.jdbc = jdbc; }

    @Transactional
    @RabbitListener(queues = "payment.appointment-view")   // cơ chế nhận event: xem chương 11
    void on(AppointmentScheduledV1 e) {          // integration event do scheduling công bố
        jdbc.sql("""
            INSERT INTO payment.appointment_view
              (appointment_id, doctor_name, specialty, starts_at, source_version)
            VALUES (:id, :doctor, :specialty, :startsAt, :version)
            ON CONFLICT (appointment_id) DO UPDATE
              SET doctor_name = EXCLUDED.doctor_name, specialty = EXCLUDED.specialty,
                  starts_at = EXCLUDED.starts_at, source_version = EXCLUDED.source_version,
                  updated_at = now()
              WHERE payment.appointment_view.source_version < EXCLUDED.source_version
            """)
            .param("id", e.appointmentId()).param("doctor", e.doctorName())
            .param("specialty", e.specialty()).param("startsAt", e.startsAt())
            .param("version", e.version())
            .update();
    }
}
```

Đoạn code trên là một *projection*: code cập nhật read model từ event. `version` trong event phải là version của aggregate ở `scheduling` (cột optimistic locking ở chương 5), tăng sau mỗi thay đổi; timestamp của broker không dùng được vì không đơn điệu theo từng lịch hẹn. Câu `ON CONFLICT ... WHERE source_version < EXCLUDED.source_version` làm cho projection vừa idempotent (event trùng không đổi gì) vừa an toàn với thứ tự (event cũ đến muộn không ghi đè dữ liệu mới). Hai điều này là yêu cầu bắt buộc khi broker chỉ giao "ít nhất một lần" và không đảm bảo thứ tự giữa các partition. Read model có thể được *rebuild* bất kỳ lúc nào bằng cách xóa bảng và replay event, với điều kiện `scheduling` cung cấp cơ chế phát lại hoặc một API trả trạng thái hiện tại. Đây là một yêu cầu với chủ sở hữu, nên được ghi vào hợp đồng giữa hai context.

## 12.4 Trade-off & so sánh

| Mô hình dữ liệu | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Shared database, không phân quyền | Mọi module hoặc service đọc ghi mọi bảng | Ứng dụng nhỏ, một đội, chưa có ranh giới | Nhiều đội; đổi schema làm vỡ bên khác một cách âm thầm | Thấp; coupling ẩn cao nhất |
| Schema riêng mỗi module, cùng instance | Mỗi module một schema và một DB user có quyền giới hạn | Modular monolith; chuẩn bị tách service | Module cần hồ sơ tải hoặc công nghệ DB khác hẳn | Thấp–trung bình |
| Database per service | Mỗi service một instance hoặc cluster riêng | Service đã tách vì lực thật; công nghệ lưu trữ khác nhau | Truy vấn xuyên context nhiều; đội nhỏ phải vận hành nhiều DB | Cao |

| Mức CQRS | Nhất quán | Khi nào đáng | Chi phí |
|---|---|---|---|
| 1. Read port riêng, cùng DB | Ngay | Gần như luôn luôn: query không cần aggregate | Rất thấp |
| 2. Bảng đọc riêng, cùng transaction | Ngay | Truy vấn hiển thị đắt nếu tính từ mô hình ghi | Thấp–trung bình (ghi thêm) |
| 3. Kho đọc riêng, bất đồng bộ | Eventual | Tải đọc lớn hơn tải ghi vài bậc; full-text; gộp nhiều context | Cao (rebuild, độ trễ, thêm hệ thống) |

Khuyến nghị: dùng schema riêng cho mỗi module ngay từ đầu, kèm phân quyền DB. Dùng CQRS mức 1 làm mặc định. Dùng read model sao chép khi một context cần dữ liệu của context khác mà không được phụ thuộc thời gian. Chỉ dùng event sourcing cho context mà lịch sử thay đổi là nghiệp vụ. Điều sẽ làm thay đổi khuyến nghị này là khi đội chưa đủ năng lực vận hành pipeline event (phát lại, giám sát độ trễ). Khi đó, API composition với cache ngắn hạn an toàn hơn read model sao chép. Ngoại lệ cho khuyến nghị schema riêng: ứng dụng một đội chưa có ranh giới context rõ ràng thì dùng chung một schema cũng chấp nhận được, đến khi ranh giới hiện ra.

## 12.5 Best practices

**Mỗi module một DB user chỉ có quyền trên schema của mình.** Cơ chế: biến ranh giới dữ liệu thành thứ DB enforce, giống `package-private` cho code. Không áp dụng cho user chỉ đọc của công cụ quản trị hoặc sao lưu, nhưng user đó không được dùng trong code ứng dụng.

**Báo cáo đọc từ hợp đồng event hoặc kho báo cáo, không đọc từ schema vận hành.** Cơ chế: schema vận hành là hiện thực nội bộ và đổi theo nghiệp vụ; báo cáo phụ thuộc vào nó sẽ sai âm thầm (mục 12.1). Không áp dụng cho truy vấn điều tra sự cố một lần, ad-hoc, không được lưu thành báo cáo định kỳ.

**Read model chỉ chứa field context đó cần, và kèm version của nguồn.** Cơ chế: sao chép toàn bộ tạo lại coupling định dạng; thiếu version thì event đến sai thứ tự sẽ ghi đè dữ liệu mới. Không áp dụng khi nguồn đảm bảo thứ tự cho mỗi khóa và giao đúng một lần, điều hiếm gặp trong thực tế.

**Quyết định event sourcing cho từng context, bằng ADR, trước khi viết domain.** Cơ chế: event sourcing định hình domain model nên không thể thêm vào sau như một detail. Không áp dụng cho audit log đơn giản (ghi thêm một bảng lịch sử), thứ không cần event sourcing.

## 12.6 Lỗi thường gặp trong production

**Báo cáo sai âm thầm sau một migration.** Triệu chứng: số liệu tháng lệch mà không có lỗi nào. Nguyên nhân gốc: báo cáo query trực tiếp schema vận hành của một context khác. Phát hiện: nếu mỗi module đã có DB user riêng, lọc log truy vấn theo user để tìm truy cập chéo. Nếu mọi module còn dùng chung một user, lấy câu truy vấn từ `pg_stat_statements` và đối chiếu tên bảng với module sở hữu bảng đó. Sau đó bật phân quyền theo schema để lỗi lộ ra. Khắc phục: kho báo cáo cập nhật từ event; hợp đồng event có version.

**Read model lệch dần so với nguồn.** Triệu chứng: biên lai hiển thị giờ khám cũ sau khi bệnh nhân đổi lịch. Nguyên nhân gốc: event đến sai thứ tự ghi đè dữ liệu mới, hoặc một event bị mất trước khi có outbox. Phát hiện: job đối soát định kỳ so sánh một mẫu bản ghi với API của chủ sở hữu; metric độ trễ projection. Khắc phục: version trong read model (mục 12.3); cơ chế rebuild từ đầu.

**Khởi động service event-sourced mất hàng chục phút.** Triệu chứng: deploy lâu, scale-out chậm. Nguyên nhân gốc: aggregate có chuỗi event dài, replay toàn bộ mỗi lần nạp, đúng điểm khó mà Fowler đã cảnh báo. Phát hiện: metric số event trung bình được replay cho mỗi lần nạp aggregate. Khắc phục: snapshot định kỳ; xem lại ranh giới aggregate (chuỗi event quá dài thường cho thấy aggregate quá lớn).

## 12.7 Câu hỏi Senior/Architect

1. Vì sao database dùng chung là dependency mà ArchUnit không thấy? Đo nó bằng gì? *Ý chính: coupling qua schema; log truy vấn theo user; phân quyền schema.*
2. So sánh shared database, schema riêng mỗi module và database per service. Mức nào hợp cho modular monolith? *Ý chính: schema riêng cùng instance.*
3. Ba cách đọc dữ liệu của context khác, mỗi cách tạo phụ thuộc gì? *Ý chính: thời gian; độ trễ và định dạng tối thiểu; hợp đồng event.*
4. Phân biệt ba mức CQRS. Cảnh báo của Fowler ứng với mức nào trong cách chia của chương? *Ý chính: gần với mức 3 nhất; mức 1 gần như miễn phí.*
5. Vì sao event sourcing không phải detail theo nghĩa của chương 1? *Ý chính: định hình domain model; quyết định sớm.*
6. Thiết kế projection thế nào để chịu được event trùng và đến sai thứ tự? *Ý chính: upsert có điều kiện theo version.*
7. "Eventual consistency" nghe như vấn đề kỹ thuật. Vì sao nó thực chất là câu hỏi nghiệp vụ? *Ý chính: độ trễ chấp nhận được; lõi kiểm tra lại; hiển thị thời điểm cập nhật.*

## Nguồn tham khảo

- Chris Richardson, "Pattern: Database per service" — https://microservices.io/patterns/data/database-per-service.html (truy cập 2026-10-07)
- Chris Richardson, "Pattern: Shared database" — https://microservices.io/patterns/data/shared-database.html (truy cập 2026-10-07)
- Martin Fowler, "CQRS", 2011-07-14 — https://martinfowler.com/bliki/CQRS.html (truy cập 2026-10-07)
- Martin Fowler, "Event Sourcing", 2005-12-12 — https://martinfowler.com/eaaDev/EventSourcing.html (truy cập 2026-10-07)
