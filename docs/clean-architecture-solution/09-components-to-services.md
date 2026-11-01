---
title: "Từ component đến service: mức boundary, modular monolith và khi nào tách"
chapter: 9
status: final
updated: 2026-10-11
---

# 9. Từ component đến service: mức boundary, modular monolith và khi nào tách

> **Tóm tắt** — Các chương trước dựng boundary *trong* một ứng dụng. Chương này mở đầu phần tầng hệ thống với một quan sát: cùng một boundary có thể được hiện thực ở nhiều mức (lời gọi hàm, component triển khai riêng, process riêng, [service](./appendix-a-glossary.md#service) qua mạng), và mỗi mức có giá khác nhau. Từ đó, chương lập luận rằng service là một *cách triển khai* boundary chứ không phải kiến trúc, rằng [modular monolith](./appendix-a-glossary.md#modular-monolith) là điểm xuất phát hợp lý cho đa số hệ thống, và chỉ ra những lực thật sự đáng để tách service. Đọc xong, bạn có thể phản biện một đề xuất "chuyển sang microservices" bằng lý lẽ cụ thể, và nhận diện [distributed monolith](./appendix-a-glossary.md#distributed-monolith) trước khi nó thành hiện thực.
>
> **Tiền đề** — [Chương 2](./02-dependency-rule.md) (component principles), [Chương 8](./08-code-organization-enforcement.md) (module, Spring Modulith).
>
> **Câu hỏi chương này trả lời**
> - Một boundary có thể được hiện thực ở những mức nào, và mỗi mức tốn gì?
> - Vì sao "tách thành service" không tự động tạo ra kiến trúc tốt?
> - Lực nào thật sự đáng để tách service, lực nào là giả?
> - Làm sao giữ khả năng tách service sau này mà không trả giá phân tán ngay bây giờ?

**Luận điểm của chương**: service là một *cách triển khai* boundary, không phải kiến trúc; modular monolith là mặc định đúng cho đa số hệ thống cho đến khi có lực tách cụ thể. Đây là quan điểm có chủ đích; mục 9.2.6 trình bày phe phản đối.

## 9.1 Khái niệm & bài toán gốc

Hệ thống phòng khám chạy tốt hai năm như một ứng dụng Spring Boot. Trong một buổi họp, đề xuất được đưa ra: "tách thành sáu microservice cho hiện đại và dễ scale". Lý do nghe hợp lý, nhưng không ai trả lời được hai câu hỏi. Phần nào của hệ thống đang không scale được? Hai team nào đang cản đường nhau khi release?

Câu hỏi kiến trúc thật ở đây không phải là "monolith hay microservices". Đó là hai đầu của một thang. Câu hỏi đúng là: các boundary hiện có nên được hiện thực ở mức nào, và có lực nào buộc phải nâng một boundary lên mức đắt hơn không? Nếu chưa có boundary rõ ràng ở mức code (chương 2 đến 8), tách service chỉ chuyển một mớ phụ thuộc rối từ lời gọi hàm sang lời gọi mạng. Nó vẫn rối như cũ, chỉ chậm hơn và khó debug hơn.

## 9.2 Cơ chế hoạt động

### 9.2.1 Các mức hiện thực boundary

Martin liệt kê các hình thái mà một boundary có thể mang ([*Clean Architecture*, chương 18](#nguồn-tham-khảo)):

1. **Monolith (mức source)**: một file thực thi, một không gian địa chỉ. Boundary được giữ bằng kỷ luật và công cụ (chương 8). Đi qua boundary chỉ tốn một lời gọi hàm, gần như miễn phí.
2. **Component triển khai riêng**: JAR hoặc thư viện được build và version riêng. Lúc chạy vẫn là lời gọi hàm, nhưng có thể release độc lập ở mức artifact.
3. **Thread**: Martin nói rõ thread *không* phải boundary, chỉ là cách lập lịch thực thi. Một thread có thể chạy xuyên qua nhiều component.
4. **Local process**: hai process trên cùng máy, giao tiếp qua socket hoặc IPC. Mỗi lần đi qua tốn chi phí đáng kể, nên phải hạn chế số lời gọi qua lại.
5. **Service**: giao tiếp qua mạng, chậm nhất (chậm hơn lời gọi hàm nhiều bậc độ lớn, con số cụ thể tùy mạng), và có thể thất bại theo những cách mà lời gọi hàm không bao giờ gặp.

Từ mức 1 đến 5, chi phí mỗi lần đi qua boundary tăng nhiều bậc độ lớn. Mức 4 và 5 còn thêm loại lỗi hoàn toàn mới: timeout, lỗi một phần, thứ tự tin nhắn, phiên bản không tương thích. Quan trọng hơn, *hướng phụ thuộc thì giống nhau ở mọi mức*: thành phần cấp thấp vẫn là plugin của thành phần cấp cao. Đổi mức hiện thực không làm thay đổi kiến trúc. Nó chỉ thay đổi giá của việc đi qua boundary.

### 9.2.2 Service không phải kiến trúc

Trong chương "Services: Great and Small", Martin chỉ ra hai ngụy biện ([*Clean Architecture*, chương 27](#nguồn-tham-khảo), qua tóm tắt thứ cấp). *Ngụy biện tách rời*: hai service ở hai process khác nhau vẫn coupling với nhau qua dữ liệu chúng chia sẻ. Thêm một field vào message mà cả hai cùng dùng thì cả hai đều phải đổi. *Ngụy biện phát triển và triển khai độc lập*: service coupling qua dữ liệu và hành vi thì vẫn phải phối hợp khi release, nên tính độc lập chỉ đúng một phần.

Ví dụ của ông về "kitty problem" rất đáng nhớ. Một hệ thống gọi xe được chia thành các service theo *chức năng* (tìm tài xế, tính giá, điều phối). Khi xuất hiện tính năng xuyên suốt mới (giao mèo con tới tận nhà), mọi service đều phải đổi. Cách sửa là để boundary *chạy xuyên qua* các service: mỗi service được chia thành component theo Dependency Rule, và tính năng mới trở thành một plugin. Bài học: service chia theo chức năng kỹ thuật không bảo vệ khỏi thay đổi nghiệp vụ. Chỉ boundary theo Dependency Rule, ở bất kỳ mức nào, mới làm được điều đó.

### 9.2.3 Modular monolith

Shopify mô tả modular monolith là một hệ thống có toàn bộ code nằm trong một ứng dụng, với ranh giới giữa các domain được enforce chặt ([Westeinde, 2019](#nguồn-tham-khảo)). Bài viết năm 2019 kể lại việc họ cân nhắc rồi *không* chọn microservices: nhiều pipeline triển khai, chi phí hạ tầng, độ trễ mạng, và khó refactor xuyên service. Thay vào đó, họ tổ chức lại khoảng 6.000 class theo domain thành các component trong cùng một đơn vị triển khai. Bài cập nhật năm 2020 cho biết họ dùng công cụ Packwerk để kiểm tra tĩnh các tham chiếu giữa component. Lúc đó có 37 component với entrypoint public, và Packwerk bảo vệ được khoảng một phần ba ([Müller, 2020](#nguồn-tham-khảo)). Con số "một phần ba" khoảng một năm rưỡi sau bài 2019 đáng chú ý: modular hóa một monolith lớn là việc nhiều năm, không phải một sprint. Cách làm được là chặn vi phạm mới trước, rồi trả dần vi phạm cũ, giống `FreezingArchRule` ở chương 8.

Trong hệ sinh thái Java, Spring Modulith (chương 8) đóng vai trò tương tự Packwerk. Modular monolith giữ chi phí mức 1 (lời gọi hàm, một transaction, một lần deploy) trong khi có boundary đo được ở mức nghiệp vụ. Nhờ đó, nếu sau này có lực tách thật, ranh giới đã sẵn sàng.

### 9.2.4 Lực tách thật và lực tách giả

Một boundary đáng được nâng lên mức service khi có lực mà *chỉ* mức service mới đáp ứng được:

- **Scale độc lập với hồ sơ tài nguyên khác biệt**: một phần cần 40 instance vào giờ cao điểm, phần còn lại cần 2. Lý do chỉ service đáp ứng được: mỗi instance monolith mang theo bộ nhớ, connection pool và thời gian khởi động của *mọi* module. Khi phần cần scale chỉ chiếm phần nhỏ tài nguyên, nhân cả monolith lên 40 lần là lãng phí phần còn lại. Nếu chi phí đó chấp nhận được, đây không phải lực tách.
- **Cô lập lỗi**: lỗi hoặc rò bộ nhớ ở phần A không được làm sập phần B.
- **Release độc lập giữa các team**: hai team có nhịp release khác nhau và đang chặn nhau. Chương 10 bàn quan hệ với cấu trúc đội.
- **Cô lập phạm vi tuân thủ**: phần xử lý thẻ thanh toán nằm trong phạm vi kiểm toán bảo mật, tách ra để phần còn lại không bị kéo vào phạm vi đó.
- **Công nghệ khác biệt thật sự**: một phần cần runtime hoặc ngôn ngữ khác.

Lực giả, những thứ thường được nêu nhưng không đòi hỏi service: "code đang rối" (tách ra thì rối vẫn còn, chỉ là phân tán); "để giữ ranh giới" (Modulith và ArchUnit làm việc này rẻ hơn nhiều); "cho hiện đại"; "để scale" khi chưa chỉ ra được phần nào không scale.

### 9.2.5 Distributed monolith

Sam Newman dùng thuật ngữ [distributed monolith](./appendix-a-glossary.md#distributed-monolith) cho hệ thống gồm nhiều service nhưng phải deploy cùng nhau. Nó chịu đủ chi phí phân tán mà không có lợi ích lớn nhất của service là triển khai độc lập ([InfoQ](#nguồn-tham-khảo), nguồn thứ cấp tóm tắt quan điểm của Newman). Dấu hiệu nhận biết: một tính năng phải sửa nhiều service; các service release theo lịch chung; có database dùng chung; lời gọi đồng bộ tạo thành chuỗi dài. Nguyên nhân gốc thường là service được tách theo lớp kỹ thuật hoặc theo bảng dữ liệu, thay vì theo ranh giới nghiệp vụ có hướng phụ thuộc rõ ràng.

### 9.2.6 Hai phe: bắt đầu bằng monolith hay bằng service

Ngành không đồng thuận ở điểm này, và cả hai phe đều có lập luận vững. Martin Fowler, trong "MonolithFirst" (2015-06-03), quan sát rằng các hệ thống microservices thành công thường bắt đầu từ một monolith, còn các dự án microservices làm từ đầu thường gặp rắc rối. Lý do: ban đầu chưa biết sản phẩm có ai dùng không, và ranh giới service rất khó vẽ đúng khi chưa hiểu domain ([martinfowler.com](#nguồn-tham-khảo)). Sáu ngày sau, Stefan Tilkov đăng bài phản biện "Don't start with a monolith" trên cùng trang. Ông cho rằng một monolith có xu hướng coupling qua nền tảng, domain object và persistence dùng chung, khiến việc tách sau này rất khó. Trường hợp tốt nhất để bắt đầu bằng service là khi xây phiên bản thứ hai của một hệ thống đã hiểu rõ ([martinfowler.com](#nguồn-tham-khảo)).

Quan điểm của bộ tài liệu này: hai phe thực ra tranh luận về *monolith không có boundary*. Lập luận của Tilkov đúng với monolith kiểu chương 1. Một modular monolith có ranh giới được enforce (chương 8) cắt được hai trong ba nguồn coupling mà Tilkov nêu: Modulith `verify()` chặn truy cập vào phần nội bộ của module khác, nên coupling qua domain object bị cắt. Nguồn thứ ba, coupling qua persistence, chỉ mất khi mỗi module sở hữu bảng riêng (chương 12); nếu không, rủi ro của Tilkov vẫn còn nguyên. Modular monolith làm đủ cả hai điều đó vẫn giữ được lợi thế "chưa phải trả giá phân tán" của Fowler. Điều sẽ làm thay đổi quan điểm này là khi domain đã được hiểu rõ (phiên bản thứ hai) *và* đã có nhiều team độc lập ngay từ đầu.

## 9.3 Ví dụ thực tế

Hệ thống phòng khám có ba module (chương 8). Sau một năm, bộ phận thanh toán tách thành team riêng, phải qua kiểm toán bảo mật cho dữ liệu thẻ, và tích hợp thêm hai nhà cung cấp. Hai lực thật xuất hiện: cô lập phạm vi tuân thủ và release độc lập. Module `scheduling` không có lực nào như vậy, nên vẫn ở lại trong monolith.

Điểm mấu chốt: `scheduling` đã dùng `payment` qua một port do *chính nó* sở hữu, nên tách service không chạm vào lõi của `scheduling`.

```java
// scheduling/application/port/out/PaymentRequests.java — port thuộc scheduling, không đổi khi tách
package com.clinic.scheduling.application.port.out;

public interface PaymentRequests {
    DepositResult requestDeposit(AppointmentId appointment, Money deposit, IdempotencyKey key);

    sealed interface DepositResult {          // thiết kế cho mức mạng ngay từ đầu: có nhánh Unavailable
        record Created(PaymentIntent intent) implements DepositResult { }
        record Unavailable() implements DepositResult { }
    }
}
```

```java
// Giai đoạn 1 — trong monolith: adapter gọi API public của module payment (lời gọi hàm)
package com.clinic.scheduling.adapter.out.payment;

@Component
class InProcessPaymentRequests implements PaymentRequests {
    private final com.clinic.payment.PaymentApi paymentApi;   // API public của module payment
    InProcessPaymentRequests(com.clinic.payment.PaymentApi paymentApi) { this.paymentApi = paymentApi; }

    @Override
    public DepositResult requestDeposit(AppointmentId id, Money deposit, IdempotencyKey key) {
        var r = paymentApi.createIntent(id.value(), deposit.minorUnits(), deposit.currency().code(), key.value());
        return new DepositResult.Created(new PaymentIntent(r.intentId(), r.redirectUrl()));
    }
}
```

```java
// Giai đoạn 2 — payment thành service: thay adapter, port và use case giữ nguyên
package com.clinic.scheduling.adapter.out.payment;

@Component
class HttpPaymentRequests implements PaymentRequests {
    private final RestClient client;     // read timeout 2s cấu hình trên request factory của builder

    HttpPaymentRequests(RestClient.Builder builder, PaymentServiceProperties props) {
        this.client = builder.baseUrl(props.baseUrl()).build();
    }

    @Override
    public DepositResult requestDeposit(AppointmentId id, Money deposit, IdempotencyKey key) {
        var body = new CreateIntentJson(id.value(), deposit.minorUnits(), deposit.currency().code());
        try {
            var r = client.post().uri("/intents")
                    .header("Idempotency-Key", key.value())      // retry an toàn qua mạng
                    .body(body).retrieve().body(IntentJson.class);
            return new DepositResult.Created(new PaymentIntent(r.id(), r.redirectUrl()));
        } catch (RestClientException e) {                    // timeout, 5xx, mất kết nối
            return new DepositResult.Unavailable();          // lõi quyết định: giữ chỗ chờ hay báo lỗi
        }
    }
}
```

Lõi của `scheduling` không đổi một dòng nào, *với điều kiện* port đã được thiết kế cho mức mạng ngay từ đầu: có nhánh `Unavailable`, giao diện thô (một lời gọi cho một ý định), và idempotency key có sẵn từ giai đoạn 1. Nếu port được thiết kế như một lời gọi hàm (không có nhánh lỗi, gọi nhiều lần cho một ý định), việc tách sẽ buộc phải sửa cả port lẫn use case. Phần thay đổi ở adapter là các chuyện mà mức service đòi hỏi: dùng idempotency key để retry qua mạng, timeout, và dịch lỗi mạng thành `Unavailable`. Chương 11 bàn nốt cách chuyển các lời gọi đồng bộ còn lại, như "thanh toán xong thì xác nhận lịch", sang event, để `scheduling` không phụ thuộc thời gian vào `payment`.

## 9.4 Trade-off & so sánh

| Hình thái | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí vận hành |
|---|---|---|---|---|
| Monolith không boundary | Một ứng dụng, phụ thuộc tự do | Sản phẩm rất sớm, 1–3 kỹ sư (ngưỡng kinh nghiệm, không phải số liệu đo), vòng đời ngắn | Codebase lớn dần: chi phí thay đổi tăng không kiểm soát | Thấp |
| Modular monolith | Một ứng dụng, module nghiệp vụ được enforce | Đa số hệ thống nghiệp vụ; 1–5 team; domain đang được khám phá | Hồ sơ tài nguyên rất khác nhau giữa module; cần cô lập lỗi hoặc tuân thủ | Thấp–trung bình |
| Service theo boundary nghiệp vụ | Boundary nâng lên mức mạng, mỗi service sở hữu dữ liệu | Lực tách thật (mục 9.2.4); team độc lập; domain đã rõ | Domain chưa rõ: vẽ sai ranh giới thì sửa rất đắt | Cao: hạ tầng, observability, nhất quán dữ liệu |
| Distributed monolith | Nhiều service nhưng coupling chặt, deploy cùng nhau | Không bao giờ là mục tiêu | Mọi trường hợp | Cao nhất: giá phân tán, không có lợi ích độc lập |

Khuyến nghị: bắt đầu bằng modular monolith có boundary enforce. Chỉ nâng một module lên service khi chỉ ra được ít nhất một lực thật ở mục 9.2.4, và ghi lực đó vào ADR (chương 13). Điều sẽ làm thay đổi khuyến nghị này: tổ chức đã có nhiều team độc lập ngay từ đầu *và* domain đã được hiểu rõ, đúng điều kiện mà phe Tilkov nêu.

## 9.5 Best practices

**Hướng phụ thuộc giữa service tuân theo cùng Dependency Rule và ADP như giữa component.** Cơ chế: chu trình giữa service buộc chúng phải deploy cùng nhau, tức distributed monolith. Service ổn định (nhiều bên phụ thuộc) phải có API ổn định (SDP, SAP ở chương 2). Không có ngoại lệ đáng kể. Nếu thấy cần chu trình, ranh giới đang sai.

**Mỗi module dùng module khác qua port do chính nó sở hữu.** Cơ chế: khi tách service, chỉ adapter thay đổi (mục 9.3), lõi không đổi. Không áp dụng cho value object thật sự dùng chung như `Money`. Chúng có thể nằm trong module `shared` nhỏ.

**Đo trước khi tách.** Cơ chế: lực "cần scale" phải chỉ ra được bằng số liệu (CPU, bộ nhớ, latency của phần cụ thể); lực "team chặn nhau" phải chỉ ra được bằng lịch release và số lượng conflict. Không áp dụng cho lực tuân thủ pháp lý. Loại lực này là ràng buộc, không cần số liệu.

## 9.6 Lỗi thường gặp trong production

**Mọi release đều phải deploy năm service cùng lúc.** Triệu chứng: có "release train" cho cả hệ thống, rollback một service làm vỡ service khác. Nguyên nhân gốc: service coupling qua schema message hoặc DB dùng chung, không có tương thích ngược. Đây là distributed monolith. Phát hiện: tỷ lệ release chạm nhiều hơn một service; các bảng có nhiều service cùng ghi. Khắc phục: định nghĩa lại ranh giới theo nghiệp vụ (chương 10), hợp đồng có version (chương 11), sở hữu dữ liệu riêng (chương 12). Nếu không làm được, hãy gộp lại thành modular monolith.

**Latency tăng gấp nhiều lần sau khi tách.** Triệu chứng: endpoint xem lịch từ 50 ms tăng lên 600 ms. Nguyên nhân gốc: boundary được nâng lên mức mạng nhưng giao diện vẫn giữ kiểu "nói nhiều" của lời gọi hàm, tức N lời gọi cho N bác sĩ. Phát hiện: distributed tracing cho thấy hàng chục span liên tiếp giữa hai service trong một request. Khắc phục: thiết kế lại port theo lô (lấy lịch nhiều bác sĩ trong một lần) hoặc dùng read model sao chép (chương 12). Chi phí đi qua boundary phải được tính khi thiết kế, đúng như Martin cảnh báo ở mục 9.2.1.

**Service mới tách ra không chạy được khi service kia chết.** Triệu chứng: `payment` ngừng 5 phút, không ai đặt lịch được. Nguyên nhân gốc: lời gọi đồng bộ trên đường đi chính, không có phương án khi lỗi. Phát hiện: tỷ lệ lỗi của `scheduling` tương quan trực tiếp với tình trạng của `payment`. Khắc phục: lõi quyết định hành vi khi đối tác `Unavailable` (giữ chỗ, thanh toán sau); chuyển những gì có thể sang bất đồng bộ (chương 11).

## 9.7 Câu hỏi Senior/Architect

1. Liệt kê các mức hiện thực một boundary và chi phí của từng mức. Vì sao thread không phải boundary? *Ý chính: lời gọi hàm, IPC, mạng; thread là cơ chế lập lịch.*
2. Giải thích "kitty problem". Bài học về cách chia service là gì? *Ý chính: chia theo chức năng không chống được thay đổi nghiệp vụ; boundary chạy xuyên service.*
3. Phân biệt lực tách thật và lực tách giả, mỗi loại hai ví dụ. *Ý chính: hồ sơ tài nguyên, cô lập lỗi hoặc tuân thủ, team; còn "code rối", "hiện đại" là giả.*
4. Trình bày lập luận của Fowler và Tilkov. Modular monolith thay đổi cuộc tranh luận thế nào? *Ý chính: hai phe tranh luận về monolith không có boundary.*
5. Dấu hiệu nào cho thấy hệ thống là distributed monolith? *Ý chính: deploy cùng nhau, DB chung, chuỗi gọi đồng bộ.*
6. Thiết kế thế nào để tách `payment` thành service mà lõi của `scheduling` không đổi? *Ý chính: port do scheduling sở hữu; chỉ đổi adapter.*
7. Shopify chỉ bảo vệ được khoảng một phần ba component sau khoảng một năm rưỡi. Điều này nói gì về chi phí modular hóa? *Ý chính: việc nhiều năm; cần công cụ và freeze.*

## Nguồn tham khảo

- Robert C. Martin, *Clean Architecture*, Pearson, 2017 (chương 18, 27) — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- Kirsten Westeinde, "Deconstructing the Monolith", Shopify Engineering, 2019-02-21 — https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity (truy cập 2026-10-07)
- Philip Müller, "Under Deconstruction: The State of Shopify's Monolith", 2020-09-16 — https://shopify.engineering/shopify-monolith (truy cập 2026-10-07)
- Martin Fowler, "MonolithFirst", 2015-06-03 — https://martinfowler.com/bliki/MonolithFirst.html (truy cập 2026-10-07)
- Stefan Tilkov, "Don't start with a monolith", 2015-06-09 — https://martinfowler.com/articles/dont-start-monolith.html (truy cập 2026-10-07)
- InfoQ, Sam Newman về tách monolith (2020) — https://www.infoq.com/news/2020/05/monolith-decomposition-newman/ (truy cập 2026-10-07)
