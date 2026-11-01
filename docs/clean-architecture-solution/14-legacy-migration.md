---
title: "Migrate legacy về boundary rõ ràng: seam, branch by abstraction, strangler fig"
chapter: 14
status: final
updated: 2026-10-11
---

# 14. Migrate legacy về boundary rõ ràng: seam, branch by abstraction, strangler fig

> **Tóm tắt** — Phần lớn kỹ sư không bắt đầu từ trang giấy trắng. Họ thừa hưởng một codebase layered đã thành [big ball of mud](./appendix-a-glossary.md#big-ball-of-mud), vẫn phải giao tính năng mỗi sprint. Chương này trình bày cách dịch chuyển dần về các boundary rõ ràng mà không dừng giao hàng: chẩn đoán bằng số liệu, tìm [seam](./appendix-a-glossary.md#seam), dùng [branch by abstraction](./appendix-a-glossary.md#branch-by-abstraction) để thay phần lõi ngay trong một codebase, và [strangler fig](./appendix-a-glossary.md#strangler-fig) để thay cả hệ thống. Đọc xong, bạn có thể lập kế hoạch migrate trong đó mỗi bước đều deploy được, đo được, và dừng được.
>
> **Tiền đề** — [Chương 2](./02-dependency-rule.md) (metric, chu trình), [Chương 8](./08-code-organization-enforcement.md) (`FreezingArchRule`), [Chương 9](./09-components-to-services.md), [Chương 13](./13-how-much-architecture.md).
>
> **Câu hỏi chương này trả lời**
> - Bắt đầu migrate từ đâu, và đo tiến độ bằng gì?
> - Seam là gì, và tìm nó trong code layered thế nào?
> - Branch by abstraction và strangler fig khác nhau ở đâu, và dùng khi nào?
> - Khi nào nên dừng?

**Luận điểm của chương**: không có "rewrite sang Clean Architecture"; chỉ có dịch chuyển từng boundary một, và mỗi bước đều deploy được.

## 14.1 Khái niệm & bài toán gốc

Hệ thống phòng khám ở chương 1, sau bốn năm, có 180.000 dòng code, `AppointmentService` dài 3.200 dòng, và 70 chu trình giữa các package. Đội đề xuất viết lại từ đầu theo Clean Architecture trong 9 tháng, đóng băng tính năng trong thời gian đó. Ban điều hành từ chối, vì không thể dừng giao tính năng 9 tháng. Đội chán nản, kết luận rằng kiến trúc chỉ áp dụng được cho dự án mới.

Brian Foote và Joseph Yoder, trong bài "Big Ball of Mud" (PLoP 1997), mô tả kiểu hệ thống này: cấu trúc lộn xộn, lớn dần do sửa chữa tạm bợ dưới áp lực thời gian và yêu cầu thay đổi. Họ lập luận rằng đây là kết quả phổ biến của áp lực thực tế, không phải dấu hiệu của sự kém cỏi ([laputan.org](#nguồn-tham-khảo)). Nhìn như vậy, lời giải không phải là "làm lại cho đúng" mà là *thay đổi cách hệ thống lớn lên*: mỗi thay đổi mới đi qua một boundary mới, và boundary lan dần ra.

Quan điểm của bộ tài liệu này: big-bang rewrite gần như luôn là lựa chọn sai cho hệ thống đang chạy production. Lý do: hệ thống cũ chứa hàng trăm rule ngầm chỉ được ghi lại trong code, và bản viết lại phải tái tạo tất cả trong khi hệ thống cũ vẫn tiếp tục thay đổi. Ngoại lệ hiếm hoi là hệ thống nhỏ, rule ít, có thể viết lại trong vài tuần.

## 14.2 Cơ chế hoạt động

### 14.2.1 Chẩn đoán bằng số liệu

Bắt đầu bằng ba loại số liệu. *Cấu trúc phụ thuộc*: chu trình giữa package, Ca và Ce của từng package (chương 2). Trong vùng đã chọn để migrate, chu trình là thứ đầu tiên cần cắt, vì hai package nằm trong một chu trình không thể tách thành module riêng mà không kéo package kia theo. *Điểm nóng thay đổi*: số commit vào mỗi file trong 6–12 tháng, lấy từ `git log`. *Vi phạm hiện có*: viết rule ArchUnit cho kiến trúc mong muốn rồi dùng `FreezingArchRule` ghi lại toàn bộ vi phạm hiện tại (chương 8). Từ đó, số vi phạm giảm dần là chỉ số tiến độ khách quan, và không vi phạm *mới* nào được phép xuất hiện.

Thứ tự là: chọn vùng theo giao điểm giữa "hay thay đổi" và "chứa rule quan trọng", rồi trong vùng đó cắt chu trình trước. Code rối nhưng không ai sửa thì chưa cần đụng tới, vì chi phí thay đổi chỉ phát sinh khi có thay đổi (chương 1). Code hay sửa mà toàn là CRUD có thể chỉ cần vertical slice (chương 13).

### 14.2.2 Seam

Michael Feathers, trong *Working Effectively with Legacy Code*, định nghĩa seam là một vị trí mà ở đó ta có thể thay đổi hành vi của chương trình mà không phải sửa code tại chính vị trí đó ([understandlegacycode.com](#nguồn-tham-khảo)). Trong code Spring layered, seam phổ biến nhất là *bean injection*: mọi class được inject qua constructor đều có thể được thay bằng hiện thực khác trong cấu hình. Ngoài ra còn có các seam khác: interface sẵn có, method `protected` có thể override, và ranh giới HTTP giữa client và server.

Port chính là seam được thiết kế có chủ đích. Migrate về Clean Architecture, xét về cơ chế, là biến các seam *ngẫu nhiên* thành seam *có chủ đích*, ở đúng chỗ, nói đúng ngôn ngữ nghiệp vụ.

### 14.2.3 Kỹ thuật ở tầng code: tách use case và chèn port

Quy trình tách một use case khỏi service class phình to, mỗi bước là một commit deploy được:

1. **Viết test đặc tả hành vi hiện tại** (characterization test) cho method cần tách, qua API công khai. Mục đích là khóa hành vi lại, kể cả hành vi sai, trước khi động vào.
2. **Tách method thành class use case** có cùng dependency. Service cũ delegate sang class mới. Hành vi không đổi.
3. **Chèn port trước mỗi truy cập hạ tầng** trong use case: định nghĩa interface theo ngôn ngữ nghiệp vụ, rồi để repository hoặc client cũ implement nó qua một adapter mỏng.
4. **Kéo rule về entity hoặc value object** (chương 5). Lúc này test domain chạy không cần DB.
5. **Bật rule ArchUnit** cho package mới. Package mới bắt đầu "sạch" và được bảo vệ, dù phần còn lại vẫn rối.

### 14.2.4 Branch by abstraction

Khi cần thay *hiện thực* của một phần đang được nhiều nơi dùng, ví dụ thay cách lưu lịch từ bảng cũ sang mô hình mới, branch by abstraction cho phép làm việc đó trên nhánh chính, với mọi bước đều release được. Fowler mô tả kỹ thuật này năm 2014, ghi nhận Paul Hammant là người phổ biến thuật ngữ và Stacy Curl là người đưa ra khái niệm ([martinfowler.com](#nguồn-tham-khảo)). Các bước: tạo abstraction đứng trước phần cần thay; chuyển dần mọi caller sang dùng abstraction; viết hiện thực mới phía sau abstraction; chuyển lưu lượng sang hiện thực mới (có thể theo cờ tính năng, theo tỷ lệ); xóa hiện thực cũ; và nếu muốn, xóa luôn abstraction.

Điểm khác với feature branch trong Git: code mới và cũ cùng nằm trên nhánh chính, cùng được build và test hằng ngày. Không có một lần merge khổng lồ ở cuối, và mỗi bước đều có thể dừng mà hệ thống vẫn chạy.

### 14.2.5 Strangler fig: thay cả hệ thống

Strangler fig là cùng ý tưởng ở tầng hệ thống: xây hệ mới bao quanh hệ cũ, chuyển dần từng chức năng sang, cho đến khi hệ cũ có thể tắt. Fowler lấy ẩn dụ từ loài cây đa bóp cổ mà ông thấy ở rừng mưa Queensland năm 2001. Bài viết của ông ban đầu có tên "Strangler Application", sau đổi thành "Strangler Fig Application" để nhấn mạnh hình ảnh thực vật ([martinfowler.com](#nguồn-tham-khảo)). Cơ chế điển hình: một lớp định tuyến (gateway, reverse proxy, hoặc chính controller cũ) quyết định mỗi request đi vào hệ cũ hay hệ mới. Từng nhóm chức năng được chuyển sang, kèm cơ chế đồng bộ dữ liệu trong giai đoạn hai hệ cùng tồn tại. Đồng bộ dữ liệu là phần khó nhất, và nguyên tắc giữ nó trong tầm kiểm soát là: với mỗi nhóm dữ liệu, chỉ một hệ được ghi tại một thời điểm (data ownership, chương 12); hệ còn lại nhận thay đổi qua outbox hoặc change data capture (chương 11), và đồng bộ chỉ chạy một chiều trong mỗi giai đoạn.

Branch by abstraction và strangler fig khác nhau chủ yếu ở *vị trí của abstraction*: một interface trong code, hay một điểm định tuyến trên mạng. Trong thực tế chúng thường được dùng cùng nhau. Trong monolith, dùng branch by abstraction để tách module (chương 8). Khi một module cần thành service (chương 9), dùng strangler fig để chuyển lưu lượng sang service mới.

### 14.2.6 Parallel run và tín hiệu dừng

Với những phần rủi ro cao như tính phí hay kiểm tra chồng giờ, có thể chạy *song song*: hiện thực cũ vẫn quyết định kết quả trả về, hiện thực mới chạy cùng lúc và chỉ ghi lại kết quả của mình. Hai kết quả được so sánh, và mọi sai khác được ghi log. Tiêu chí chuyển quyền quyết định sang hiện thực mới là *độ phủ*, không phải số ngày: dữ liệu thật phải đã đi qua mọi nhánh rule đã biết (ngày lễ, cuối tháng, ca chồng giờ) với tỷ lệ sai khác bằng 0. Quyết định mới cũng phải được tính trên *cùng trạng thái DB* mà code cũ nhìn thấy, nếu không sai khác sẽ đến từ thời điểm tính chứ không đến từ rule.

Migrate cũng phải có tín hiệu dừng. Nên dừng khi phần còn lại không còn là điểm nóng thay đổi, vì lợi ích kỳ vọng đã thấp hơn chi phí (chương 13). Cũng nên dừng khi tỷ lệ sai khác của parallel run không giảm, vì điều đó cho thấy chưa hiểu đủ rule cũ. Một dự án migrate không có điểm dừng sẽ trở thành một hệ thống có hai hiện thực mãi mãi.

## 14.3 Ví dụ thực tế

Tách use case "đặt lịch" khỏi `AppointmentService` 3.200 dòng. Hệ thống đang chạy khoảng 3.000 lượt đặt mỗi ngày. Kế hoạch gồm năm bước ở mục 14.2.3, cộng giai đoạn parallel run và dọn dẹp, tổng cộng khoảng 8 tuần, mỗi bước là một release.

```java
// Bước 2–3: service cũ delegate sang use case mới; cờ tính năng chọn hiện thực
@Service
public class AppointmentService {                     // legacy, vẫn được 14 controller dùng
    private final LegacyBookingLogic legacy;          // logic cũ, tách ra nguyên trạng ở bước 2
    private final BookAppointment newBooking;         // use case mới, có port và domain
    private final FeatureFlags flags;
    private final BookingShadowComparator shadow;

    @Transactional
    public Appointment book(Long doctorId, LocalDateTime start, LocalDateTime end) {
        return switch (flags.mode("booking.v2")) {
            case OFF    -> legacy.book(doctorId, start, end);
            case SHADOW -> {                                       // parallel run
                var newDecision = shadow.decide(doctorId, start, end);    // ĐỒNG BỘ, trước khi cũ ghi:
                                                                           // cùng trạng thái DB với code cũ
                try {
                    Appointment result = legacy.book(doctorId, start, end); // cũ vẫn quyết định
                    shadow.compareAsync(newDecision, true);
                    yield result;
                } catch (RuntimeException rejected) {                    // cũ từ chối bằng exception
                    shadow.compareAsync(newDecision, false);            // ca từ chối cũng được so
                    throw rejected;
                }
            }
            case ON     -> LegacyMapping.toLegacy(newBooking.book(LegacyMapping.toCommand(doctorId, start, end)));
        };
    }
}
```

```java
// BookingShadowComparator — tính quyết định mới ở chế độ "dry run" (không ghi gì), so ở luồng nền
@Component
class BookingShadowComparator {
    private static final Logger log = LoggerFactory.getLogger(BookingShadowComparator.class);
    private final BookAppointmentDryRun dryRun;   // cùng domain, port lưu trữ là no-op
    private final MeterRegistry metrics;

    BookingDecision decide(Long doctorId, LocalDateTime start, LocalDateTime end) {
        return dryRun.decide(LegacyMapping.toCommand(doctorId, start, end));   // nhanh: chỉ đọc
    }

    @Async   // cần @EnableAsync và một executor riêng có giới hạn hàng đợi
    void compareAsync(BookingDecision newDecision, boolean legacyAccepted) {
        boolean same = newDecision.accepted() == legacyAccepted;
        metrics.counter("booking.shadow", "match", String.valueOf(same)).increment();
        if (!same) log.warn("booking shadow mismatch legacy={} new={}", legacyAccepted, newDecision);
    }
}
```

Có ba quyết định đáng chú ý trong ví dụ này. Use case mới chạy ở chế độ dry run với port lưu trữ không ghi gì, để parallel run không gây side effect hai lần. Quyết định mới được tính đồng bộ *trước* khi code cũ ghi, để hai bên nhìn cùng một trạng thái DB, và cả ca code cũ từ chối bằng exception cũng được so. Chỉ phần so sánh và ghi metric chạy bất đồng bộ, để không cộng thêm latency đáng kể vào request thật. Trong hai tuần chạy SHADOW, metric `booking.shadow{match=false}` phát hiện 11 trường hợp sai khác. Tất cả đến từ một rule ngầm của code cũ: ngày lễ, bác sĩ chỉ nhận đến 11 giờ trưa. Rule này không có trong tài liệu nào, và đó chính xác là loại rule mà một bản viết lại từ đầu sẽ bỏ sót. Sau khi đưa rule vào `DoctorSchedule`, đội tiếp tục chạy SHADOW cho đến khi dữ liệu thật đã đi qua một ngày lễ với tỷ lệ sai khác bằng 0, rồi mới chuyển cờ sang ON. Hai tuần sau, `LegacyBookingLogic` bị xóa cùng với nhánh OFF và SHADOW.

## 14.4 Trade-off & so sánh

| Chiến lược | Cơ chế | Khi nào thắng | Khi nào thua | Rủi ro |
|---|---|---|---|---|
| Big-bang rewrite | Viết hệ mới, đóng băng hệ cũ, chuyển một lần | Hệ nhỏ, ít rule, viết lại được trong vài tuần | Hệ lớn, rule ngầm nhiều, không đóng băng được tính năng | Rất cao: bỏ sót rule, trễ hạn, hai hệ cùng thay đổi |
| Refactor tại chỗ (seam + tách use case) | Biến đổi code hiện có từng bước nhỏ | Một codebase, đội hiểu code cũ | Cần thay công nghệ nền (ngôn ngữ, DB) | Thấp, mỗi bước nhỏ |
| Branch by abstraction | Abstraction trước phần cần thay, hai hiện thực cùng tồn tại | Thay một phần lõi đang được nhiều nơi dùng | Phần cần thay không có điểm vào chung để đặt abstraction | Thấp–trung bình; cần dọn hiện thực cũ |
| Strangler fig | Định tuyến request giữa hệ cũ và hệ mới | Tách module thành service; thay cả hệ thống hoặc nền tảng | Dữ liệu dùng chung chặt, khó đồng bộ hai chiều | Trung bình; đồng bộ dữ liệu là phần khó nhất |

Khuyến nghị: ở tầng code, dùng refactor tại chỗ kết hợp branch by abstraction. Khi một module đã sạch và có lực tách thật, mới dùng strangler fig để đưa nó thành service. Mọi bước đều có freeze rule và chỉ số vi phạm. Điều sẽ làm thay đổi khuyến nghị này là khi nền tảng cũ không thể chạy tiếp, ví dụ runtime hết hỗ trợ bảo mật. Khi đó strangler fig ở tầng hệ thống phải bắt đầu ngay, kể cả khi code bên trong chưa sạch.

## 14.5 Best practices

**Freeze vi phạm trước khi sửa bất cứ thứ gì.** Cơ chế: chặn vi phạm mới ngay lập tức, và biến tiến độ thành con số giảm dần. Không áp dụng khi rule chưa ổn định. Hãy chốt kiến trúc mục tiêu (ADR) trước, nếu không sẽ phải freeze lại nhiều lần.

**Viết characterization test trước khi tách.** Cơ chế: khóa hành vi hiện tại, kể cả lỗi, để mọi thay đổi hành vi đều là cố ý. Không áp dụng cho code sắp bị xóa hoàn toàn và không còn ai gọi.

**Dùng parallel run cho rule có hậu quả tài chính hoặc pháp lý.** Cơ chế: rule ngầm chỉ lộ ra khi chạy trên dữ liệu thật. Không áp dụng cho chức năng có side effect không thể chạy dry run, ví dụ gửi tiền ra ngoài. Với loại này, hãy dùng chuyển dần theo tỷ lệ nhỏ kèm đối soát.

**Đặt hạn xóa hiện thực cũ ngay khi tạo hiện thực mới.** Cơ chế: hai hiện thực song song là chi phí kép; không có hạn thì chúng tồn tại mãi. Không áp dụng cứng nhắc khi parallel run chưa đạt tiêu chí độ phủ; khi đó dời hạn kèm lý do ghi trong ADR.

## 14.6 Lỗi thường gặp trong production

**Hai hiện thực tồn tại mãi mãi.** Triệu chứng: sau 18 tháng vẫn còn cờ `booking.v2`, và mỗi thay đổi rule phải sửa ở cả hai nơi. Nguyên nhân gốc: không có tiêu chí và hạn chuyển đổi; ưu tiên tính năng mới đẩy việc dọn dẹp ra sau. Phát hiện: số cờ tính năng tồn tại quá 90 ngày; số method có hai hiện thực. Khắc phục: đưa việc xóa hiện thực cũ vào kế hoạch như một tính năng có hạn chót.

**Parallel run báo sai khác liên tục mà không giảm.** Triệu chứng: tỷ lệ mismatch đứng yên ở 3% trong nhiều tuần. Nguyên nhân gốc: so sánh sai phương pháp (so timestamp, so thứ tự danh sách), hoặc chưa hiểu một rule cũ. Phát hiện: phân loại mismatch theo nguyên nhân; nếu phần lớn là "nhiễu" thì phép so sánh đang sai. Khắc phục: so sánh theo *quyết định nghiệp vụ* (chấp nhận hay từ chối, số tiền), không so toàn bộ object; điều tra từng nhóm mismatch còn lại.

**Rewrite song song bị hệ cũ bỏ xa.** Triệu chứng: sau 9 tháng, hệ mới vẫn thiếu 30% tính năng vì hệ cũ đã có thêm tính năng mới. Nguyên nhân gốc: big-bang rewrite trong khi hệ cũ vẫn tiếp tục thay đổi. Phát hiện: đếm số tính năng mới của hệ cũ trong thời gian rewrite. Khắc phục: dừng rewrite, chuyển sang strangler fig, dùng phần đã viết như hiện thực mới cho từng nhóm chức năng.

## 14.7 Câu hỏi Senior/Architect

1. Vì sao big-bang rewrite thường thất bại với hệ đang chạy production? Khi nào nó hợp lý? *Ý chính: rule ngầm, hệ cũ vẫn thay đổi; hệ nhỏ thì hợp lý.*
2. Bạn chọn phần nào để migrate trước, dựa trên số liệu nào? *Ý chính: giao điểm điểm nóng thay đổi và rule quan trọng; chu trình trước.*
3. Seam là gì? Kể ba loại seam trong một ứng dụng Spring. *Ý chính: bean injection, interface có sẵn, ranh giới HTTP.*
4. Branch by abstraction khác feature branch trong Git ở đâu? *Ý chính: cùng trên nhánh chính, release được từng bước.*
5. Strangler fig và branch by abstraction khác nhau ở vị trí nào của abstraction? *Ý chính: điểm định tuyến trên mạng, so với interface trong code.*
6. Thiết kế parallel run cho một use case có ghi DB. Làm sao tránh side effect hai lần? *Ý chính: dry run với port no-op; so quyết định chứ không so object.*
7. Tín hiệu nào cho biết nên dừng migrate? *Ý chính: phần còn lại không còn nóng; lợi ích thấp hơn chi phí.*

## Nguồn tham khảo

- Brian Foote & Joseph Yoder, "Big Ball of Mud", PLoP '97 — http://www.laputan.org/mud/ (truy cập 2026-10-07)
- Key points of *Working Effectively with Legacy Code* (định nghĩa seam của Feathers) — https://understandlegacycode.com/blog/key-points-of-working-effectively-with-legacy-code/ (truy cập 2026-10-07)
- Martin Fowler, "BranchByAbstraction", 2014-01-07 — https://martinfowler.com/bliki/BranchByAbstraction.html (truy cập 2026-10-07)
- Martin Fowler, "StranglerFigApplication" — https://martinfowler.com/bliki/StranglerFigApplication.html (truy cập 2026-10-07)
