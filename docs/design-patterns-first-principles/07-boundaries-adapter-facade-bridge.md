---
title: "Ranh giới: Adapter, Facade, Bridge"
chapter: 7
status: final
updated: 2026-09-23
---

# 7. Ranh giới: Adapter, Facade, Bridge

> **Tóm tắt** — Code của bạn luôn phải chạm vào code bạn không sở hữu: SDK của đối tác, thư viện logging, một subsystem cũ phức tạp. Chương này phân tích ba cách đặt ranh giới ở chỗ tiếp xúc đó. [Adapter](./appendix-a-glossary.md#adapter) đổi interface của bên kia thành interface bạn cần. [Facade](./appendix-a-glossary.md#facade) che độ phức tạp sau một interface đơn giản. [Bridge](./appendix-a-glossary.md#bridge) tách hai trục thay đổi độc lập để tránh bùng nổ subclass. Sau chương này, bạn biết đặt ranh giới ở đâu để một lần nâng cấp SDK không lan ra khắp codebase, và biết khi nào một Facade đang dần thành [god object](./appendix-a-glossary.md#god-object).
>
> **Tiền đề** — [Chương 2](./02-language-mechanisms.md) (nominal typing, composition), [Chương 6](./06-wrapping-behavior.md) (Decorator, Proxy).
>
> **Câu hỏi chương này trả lời**
> - Adapter khác Decorator và Proxy ở điểm nào, khi cả ba đều bọc một object?
> - Vì sao Adapter ở ranh giới với bên thứ ba gần như luôn đáng giá?
> - Khi nào hai trục thay đổi đủ độc lập để cần Bridge?

**Luận điểm của chương**: Adapter ở ranh giới với code bạn không sở hữu là indirection rẻ nhất mà lợi nhất; Facade và Bridge thì phải có lý do cụ thể mới đáng dựng.

## 7.1 Khái niệm & bài toán gốc

Hãy nhìn một codebase gọi thẳng SDK của cổng thanh toán từ mười lăm service class. Kiểu dữ liệu của SDK (`ChargeResponse`, `AcmePayApiException`) xuất hiện trong chữ ký method, trong khối `catch`, trong test. Khi đối tác phát hành phiên bản SDK mới đổi tên field hoặc đổi cách báo lỗi, mười lăm service phải sửa cùng lúc. Theo định nghĩa ở chương 1, mọi service đó đều coupled với một quyết định bạn không kiểm soát: lịch phát hành của đối tác.

Chương 1 đã lập luận rằng một indirection chỉ đáng giá khi có một trục thay đổi có thật. Ranh giới với bên thứ ba là trường hợp hiếm hoi mà trục đó *chắc chắn* có thật: bên kia sẽ thay đổi theo lịch của họ, không theo lịch của bạn. Chương này bàn ba lời giải cho ba dạng của vấn đề ranh giới: interface không khớp, subsystem quá phức tạp, và hai trục thay đổi đan chéo nhau.

## 7.2 Cơ chế hoạt động

### 7.2.1 Adapter: dịch interface, không chỉ bọc

Adapter implement interface mà bên dùng mong đợi (thường do chính bạn định nghĩa, theo 3.2.1), và bên trong gọi API của bên thứ ba. Công việc của nó là *dịch*, và phần dịch quan trọng nhất thường không nằm ở tên method:

- **Kiểu dữ liệu**: chuyển `ChargeResponse` của SDK thành `PaymentResult` của domain.
- **Đơn vị**: SDK nhận số tiền theo đơn vị nhỏ nhất dạng `long`, domain dùng `Money`.
- **Ngữ nghĩa lỗi**: SDK ném một loại exception cho mọi lỗi HTTP, còn domain cần phân biệt "bị từ chối" (không retry) với "cổng tạm không phản hồi" (retry được).

Có hai cách cài. *Object adapter* giữ một tham chiếu tới object của SDK (composition). *Class adapter* extends class của SDK và implement interface đích. Trong Java, class adapter chỉ làm được khi class của SDK không `final`, và nó mang theo toàn bộ coupling của inheritance với code bạn không kiểm soát (2.2.3), nên object adapter gần như luôn là lựa chọn đúng. Adapter còn một lợi ích phụ: vì domain chỉ thấy `PaymentGateway`, test domain dùng một fake implementation mà không cần mock các class SDK mình không kiểm soát.

Như đã nói ở 2.2.4, trong Java việc có Adapter là bắt buộc, vì nominal typing không cho một class của SDK tự thỏa interface của bạn. Trong Go, bên dùng định nghĩa interface hẹp và type của SDK có thể tự thỏa mãn nó. Nhưng ngay cả ở Go, Adapter vẫn cần cho phần dịch kiểu dữ liệu và ngữ nghĩa lỗi.

### 7.2.2 Phân biệt bốn cách bọc

Adapter, Decorator, Proxy và Facade đều "đứng trước" một thứ khác. Cơ chế của Decorator và Proxy nằm ở chương 6. Bảng dưới đây chỉ để phân biệt:

| Pattern | Interface bên ngoài so với bên trong | Mục đích | Bọc bao nhiêu thứ |
|---|---|---|---|
| Decorator | Giống hệt | Thêm hành vi | Một object |
| Proxy | Giống hệt | Kiểm soát truy cập | Một object |
| Adapter | Khác: khớp với interface bên dùng đã định | Dịch kiểu, đơn vị, lỗi | Một object hoặc một API |
| Facade | Mới, đơn giản hơn | Che độ phức tạp của cả một nhóm | Nhiều class của một subsystem |

### 7.2.3 Facade: đơn giản hóa, và giữ mỏng

Facade đặt một interface đơn giản trước một subsystem phức tạp, cho trường hợp dùng phổ biến. Ví dụ: tạo một báo cáo PDF cần gọi sáu class của thư viện theo đúng thứ tự, còn phần lớn code chỉ cần `reports.renderInvoice(order)`. Facade không cấm truy cập trực tiếp vào subsystem; code cần tùy biến sâu vẫn gọi thẳng.

Rủi ro của Facade là nó hút logic vào mình. Vì mọi người đều gọi qua nó, mỗi quy tắc mới được thêm vào "cho tiện", và sau một năm Facade chứa quy tắc nghiệp vụ của năm module khác nhau. Lúc đó nó là một god object: mọi thay đổi đều đi qua một class, và theo định nghĩa ở 1.2.1, mọi thứ coupled với nó. Tiêu chí để giữ Facade lành mạnh là **Facade chỉ điều phối và dịch, không quyết định**. Điều phối là gọi `layout`, rồi `render`, rồi `store` theo đúng thứ tự. Quyết định là `if (order.isVip()) watermark = false`. Nếu một câu `if` dựa trên dữ liệu nghiệp vụ, nó thuộc về module sở hữu dữ liệu đó, không thuộc Facade. Chương 11 phân tích cách gỡ một god object đã hình thành.

### 7.2.4 Bridge: hai trục thay đổi độc lập

Giả sử hệ thống gửi thông báo có hai loại nội dung (đơn đã giao, thanh toán thất bại) qua ba kênh (email, SMS, push). Nếu mỗi tổ hợp là một class, bạn có sáu class. Thêm một kênh là thêm hai class, thêm một loại là thêm ba. Đây là bùng nổ N×M, và nó xuất hiện khi hai trục thay đổi bị gộp vào cùng một hierarchy.

Bridge tách hai trục thành hai hierarchy và nối chúng bằng composition: một phía mô tả *cái gì* (nội dung thông báo), phía kia mô tả *bằng cách nào* (kênh gửi). Số class giảm từ N×M xuống N+M, và mỗi trục thay đổi mà không chạm vào trục kia. Về cấu trúc, Bridge là Strategy (5.2.1) áp cho cả một hierarchy. Tên riêng của nó chỉ có ý nghĩa khi *cả hai phía đều tiến hóa độc lập*. Nếu chỉ một phía thay đổi, đó đơn giản là Strategy.

### 7.2.5 Case study: SLF4J

SLF4J là "Simple Logging Facade for Java", và dự án tự mô tả mình là một facade cho phép cắm framework logging thật (Logback, `java.util.logging`, Log4j…) lúc deploy mà không đổi code gọi log. Code ứng dụng chỉ phụ thuộc `slf4j-api`. Từ phiên bản 2.0.0, `slf4j-api` tìm implementation bằng `java.util.ServiceLoader` thông qua interface `SLF4JServiceProvider`, thay cho cơ chế `StaticLoggerBinder` của dòng 1.7.x. Vì hai cơ chế khác nhau, provider viết cho 1.7.x không dùng được với API 2.x và ngược lại. Nếu không tìm thấy provider nào, SLF4J rơi về một cài đặt no-operation: mọi lời gọi log trở thành không làm gì.

SLF4J minh họa cả ba khái niệm của chương. Tên gọi và API là một Facade: một interface đơn giản cho việc ghi log. Mỗi provider là một Adapter từ API đó sang một backend cụ thể. Và cấu trúc tổng thể tách hai phía tiến hóa độc lập (API mà ứng dụng dùng, backend mà vận hành chọn), đúng tinh thần Bridge. Tên nào đúng không quan trọng bằng việc thấy được hai trục đó.

Hành vi rơi về no-operation cũng là một bài học về ranh giới. Nó giúp ứng dụng không chết khi thiếu backend, nhưng đổi lại, một lỗi cấu hình dependency làm log biến mất mà ứng dụng vẫn chạy như bình thường, và không có exception nào báo hiệu (xem 7.6).

## 7.3 Ví dụ thực tế

Bối cảnh: dịch vụ thanh toán tích hợp một cổng thanh toán qua SDK của đối tác. Trong ví dụ, SDK được gọi là "AcmePay", là tên giả định. Đối tác phát hành SDK mới khoảng mỗi quý, và mỗi lần nâng major version đều có breaking change. Domain cần phân biệt từ chối (hiển thị cho khách) với lỗi tạm thời (retry, tối đa 3 lần).

**Adapter** dịch cả kiểu dữ liệu, đơn vị lẫn ngữ nghĩa lỗi. Không type nào của SDK đi qua được ranh giới này:

```java
// SDK giả định (không sở hữu): AcmePayClient#createCharge(ChargeParams) -> ChargeResponse,
// ném AcmePayTimeoutException khi mất kết nối, AcmePayApiException(httpStatus, code, isCardDecline) cho lỗi HTTP.
// PaymentGateway: interface của domain ở 3.3 (charge(OrderId, Money)), ở đây mở rộng thêm attemptId để retry an toàn
final class AcmePayGateway implements PaymentGateway {
    private final AcmePayClient client;

    AcmePayGateway(AcmePayClient client) {
        this.client = client;
    }

    @Override
    public PaymentResult charge(PaymentAttemptId attemptId, OrderId orderId, Money amount) {
        var params = new ChargeParams(
                amount.minorUnits(),                           // dịch đơn vị
                amount.currency().getCurrencyCode(),
                orderId.value(),
                attemptId.value());                            // idempotency key: một lần thử, không phải một đơn
        try {
            ChargeResponse response = client.createCharge(params);
            return "succeeded".equals(response.status())
                    ? PaymentResult.approved(response.id())
                    : PaymentResult.declined(response.failureCode());
        } catch (AcmePayTimeoutException e) {
            throw new PaymentUnavailableException(orderId, e);      // mạng/timeout: tạm thời, retry được
        } catch (AcmePayApiException e) {
            int status = e.httpStatus();
            if (status >= 500 || status == 429) {
                throw new PaymentUnavailableException(orderId, e);  // tạm thời, retry được
            }
            if (e.isCardDecline()) {
                return PaymentResult.declined(e.code());            // ngân hàng từ chối: hiển thị cho khách
            }
            // 400/401...: lỗi cấu hình hoặc bug phía ta, không phải lời từ chối -> alert, không hiện cho khách
            throw new IllegalStateException("AcmePay integration error " + status + ": " + e.code(), e);
        }
    }
}
```

**Bridge** cho thông báo, vì cả hai trục đều đã thay đổi trong lịch sử: marketing thêm loại thông báo khoảng mỗi tháng, còn kênh mới (Zalo, push) được thêm khoảng mỗi năm:

```java
public interface Channel {                                  // trục 1: gửi bằng cách nào
    void deliver(Recipient to, String subject, String body);
}

public sealed interface Notification permits OrderShipped, PaymentFailed {   // trục 2: gửi cái gì
    String subject();
    String body();
    default boolean urgent() { return false; }             // quy tắc gửi thuộc về phía nội dung
}
public record OrderShipped(OrderId orderId, String trackingCode) implements Notification {
    public String subject() { return "Đơn " + orderId.value() + " đã được giao cho đơn vị vận chuyển"; }
    public String body()    { return "Mã vận đơn: " + trackingCode; }
}
public record PaymentFailed(OrderId orderId, String reason) implements Notification {
    public String subject() { return "Thanh toán cho đơn " + orderId.value() + " chưa thành công"; }
    public String body()    { return "Lý do: " + reason; }
    public boolean urgent() { return true; }                // gửi qua mọi kênh khách có, không chỉ kênh ưa thích
}

public final class Notifier {                               // cầu nối giữa hai trục
    private final Map<ChannelType, Channel> channels;

    public Notifier(Map<ChannelType, Channel> channels) {
        this.channels = Map.copyOf(channels);
    }

    public void send(Recipient to, Notification notification) {
        Set<ChannelType> targets = notification.urgent() ? to.reachableChannels() : to.preferredChannels();
        for (ChannelType type : targets) {
            Channel channel = channels.get(type);
            if (channel == null) throw new IllegalStateException("Kênh chưa cấu hình: " + type);
            channel.deliver(to, notification.subject(), notification.body());
        }
    }
}
```

Các quyết định trong ví dụ cần giải thích. Adapter chia lỗi thành ba loại. HTTP 429, 5xx và timeout là lỗi tạm thời, vì chúng sẽ hết khi đợi. Mã từ chối thẻ là lời từ chối của ngân hàng. Còn 400/401 là lỗi của chính ta (sai API key, request sai), nên không được hiển thị cho khách như "thẻ bị từ chối". Idempotency key gắn với *một lần thử thanh toán*, không gắn với đơn: nếu lần gọi đầu đã trừ tiền nhưng response bị mất, lần retry cùng key sẽ không trừ lần hai, còn khách đổi thẻ vẫn tạo được lần thử mới.

Về Bridge, điều làm nó khác một Strategy chọn theo map là phía nội dung có quy tắc gửi riêng: `PaymentFailed` khẩn nên đi qua mọi kênh, còn `OrderShipped` chỉ đi kênh ưa thích. Nếu phía nội dung chỉ là dữ liệu, cấu trúc này về cơ chế chỉ là Strategy. Phía `Notification` dùng sealed interface để mọi chỗ `switch` trên loại thông báo (ví dụ chọn bản rút gọn cho SMS) ngừng compile khi có loại mới; cái giá là mỗi loại mới phải sửa `permits`, chấp nhận được với nhịp mỗi tháng một loại. Ngược lại, `Channel` là interface mở, vì kênh mới có thể đến từ module tích hợp khác. Hai trục được chọn hai cơ chế khác nhau đúng theo bảng ở 2.4.

## 7.4 Trade-off & so sánh

| Phương án | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Gọi thẳng SDK | Type của SDK lan vào domain | Prototype; SDK là chuẩn ổn định lâu năm (API của JDK) | SDK đối tác đổi theo lịch của họ; cần test không gọi mạng | Rẻ lúc đầu, đắt mỗi lần nâng cấp |
| Adapter | Interface của domain, class dịch ở hạ tầng | Ranh giới với code bên thứ ba có lịch phát hành riêng (SDK đối tác, thư viện hay đổi major) | API đã là chuẩn ổn định (JDK, Jakarta, framework chọn làm nền): bọc lại chỉ thêm một tầng dịch không che được thay đổi nào | Một class mỗi tích hợp |
| Facade | Interface đơn giản trước subsystem | Nhiều chỗ dùng cùng một chuỗi thao tác phức tạp | Facade bắt đầu chứa quy tắc nghiệp vụ | Thấp nếu giữ mỏng; cao khi thành god object |
| Bridge | Hai hierarchy nối bằng composition | Cả hai trục đều đã thay đổi; N×M class đang xuất hiện | Chỉ một trục thay đổi: Strategy là đủ | Thêm một khái niệm; khó hiểu với người mới |

**Khuyến nghị (quan điểm cá nhân)**: tôi luôn đặt Adapter ở ranh giới với SDK của đối tác, kể cả khi chỉ có một đối tác, vì trục thay đổi ở đây đã được đảm bảo bởi lịch phát hành của bên kia. Đây là ngoại lệ thứ hai của quy tắc "chờ implementation thứ hai", bên cạnh API public ở 1.4; cả hai có chung một lý do: trục thay đổi nằm ngoài quyền kiểm soát của bạn. Rủi ro là interface domain bị đúc theo hình dạng của đối tác đầu tiên. Nó vẫn rẻ vì bạn chỉ cần đoán những gì *domain* cần (charge, refund, phân loại lỗi), không cần đoán các đối tác khác trông ra sao. Khi đối tác thứ hai đến, interface domain có thể phải sửa, nhưng phần sửa nằm gọn trong một interface và các adapter của nó, không lan ra mười lăm service class. Tôi chỉ dựng Facade khi thấy cùng một chuỗi gọi lặp lại ở ba chỗ trở lên, vì với hai chỗ, chép lại chuỗi gọi vẫn rẻ hơn thêm một khái niệm, còn đến chỗ thứ ba, mỗi lần subsystem đổi thứ tự gọi là ba chỗ phải sửa. Tôi chỉ gọi thứ gì đó là Bridge khi lịch sử commit cho thấy cả hai trục đều đã tự thay đổi.

## 7.5 Best practices

**Định nghĩa interface của Adapter bằng ngôn ngữ domain, không bằng ngôn ngữ SDK.** Nếu interface nhận `ChargeParams` của SDK, ranh giới không giấu được gì (3.2.1). Ngoại lệ: không có.

**Dịch exception ở Adapter thành các loại mà domain phân biệt được.** Domain cần biết có retry được hay không, và chỉ Adapter biết mã lỗi nào của đối tác mang nghĩa gì. Ngoại lệ: không có; nuốt exception hoặc ném lại nguyên văn đều làm hỏng ranh giới.

**Viết contract test (test kiểm tra hợp đồng giữa code của ta và API thật của đối tác) cho Adapter với sandbox của đối tác.** Adapter là chỗ duy nhất chạm SDK, nên chạy test ở đó phát hiện breaking change trước khi nó lên production. Ngoại lệ: đối tác không có sandbox; khi đó ghi lại response thật để replay.

**Giữ Facade chỉ điều phối, không quyết định.** Quy tắc nghiệp vụ trong Facade biến nó thành chỗ mọi thay đổi phải đi qua (7.2.3). Ngoại lệ: không có.

**Kiểm tra SLF4J đã tìm thấy provider khi khởi động.** Thiếu provider không làm ứng dụng lỗi mà chỉ làm log biến mất (7.2.5). Cách làm: lúc khởi động, kiểm tra class của `LoggerFactory.getILoggerFactory()` và fail-fast nếu đó là cài đặt no-operation. Ngoại lệ: thư viện chỉ phụ thuộc `slf4j-api` và để ứng dụng chọn backend. Đây là cách dùng đúng cho thư viện.

## 7.6 Lỗi thường gặp trong production

**Nâng cấp SDK làm vỡ nhiều service.** *Triệu chứng*: PR nâng version SDK chạm vào hàng chục file ở nhiều module. *Nguyên nhân gốc*: type của SDK đã lan vào domain, không có Adapter. *Phát hiện*: đếm file import package của SDK ngoài module hạ tầng; một test ArchUnit (thư viện viết test JUnit cho quy tắc kiến trúc) có thể cấm việc đó. *Khắc phục*: đưa Adapter vào trước lần nâng cấp tiếp theo, từng class một. Nếu các nơi gọi là nhiều deployable riêng, đặt Adapter và interface domain vào một module dùng chung, để mỗi lần nâng SDK chỉ phải release một artifact.

**Log biến mất sau khi đổi dependency.** *Triệu chứng*: sau một lần dọn dependency, ứng dụng chạy bình thường nhưng không ghi log nào. *Nguyên nhân gốc*: provider SLF4J bị loại khỏi classpath (hoặc chỉ còn provider của dòng 1.7.x), nên SLF4J rơi về no-operation. *Phát hiện*: kiểm tra lúc khởi động như ở 7.5, và cây dependency (`mvn dependency:tree` / `gradle dependencies`); alert khi lượng log gửi về hệ thống tập trung giảm đột ngột. *Khắc phục*: khai báo tường minh một provider tương thích với phiên bản API.

**Adapter nuốt lỗi tạm thời thành lời từ chối.** *Triệu chứng*: tỷ lệ thanh toán bị từ chối tăng vọt trong một sự cố của đối tác, và khách hàng thấy thông báo "thẻ bị từ chối". *Nguyên nhân gốc*: Adapter dịch mọi exception thành `declined`, nên lỗi 5xx và timeout không được retry. Chiều ngược lại cũng xảy ra: lỗi 401 do API key hết hạn bị hiển thị cho khách như lời từ chối thẻ. *Phát hiện*: so sánh tỷ lệ từ chối với trang trạng thái của đối tác; metric theo mã lỗi gốc. *Khắc phục*: phân loại lỗi như ở 7.3.

**Facade thành god object.** *Triệu chứng*: class `OrderFacade` dài vài nghìn dòng, xuất hiện trong phần lớn PR, và conflict merge liên tục. *Nguyên nhân gốc*: quy tắc nghiệp vụ được thêm vào Facade "cho tiện". *Phát hiện*: file thay đổi nhiều nhất trong `git log` (1.5); số dependency trong constructor. *Khắc phục*: đưa quy tắc về module sở hữu nó, để Facade chỉ điều phối (chương 11).

## 7.7 Câu hỏi Senior/Architect

1. **Adapter, Decorator, Proxy, Facade: phân biệt bằng hai tiêu chí.** — Interface ngoài so với trong (giống / khác / mới) tách Adapter và Facade khỏi nhóm còn lại; ý định (thêm hành vi hay kiểm soát truy cập) tách Decorator khỏi Proxy.
2. **Vì sao Adapter là ngoại lệ của quy tắc "chờ implementation thứ hai"?** — Trục thay đổi được đảm bảo bởi bên thứ ba; chi phí thấp; lợi ích khi nâng cấp và test.
3. **Adapter cho một cổng thanh toán cần dịch những gì ngoài tên method?** — Kiểu, đơn vị, ngữ nghĩa lỗi (retry được hay không), idempotency.
4. **Khi nào Bridge chỉ là Strategy mang tên khác?** — Khi chỉ một phía thay đổi; Bridge cần hai trục tiến hóa độc lập.
5. **SLF4J là Facade, Adapter hay Bridge?** — Cả ba góc nhìn; API là facade, provider là adapter, cấu trúc tách hai trục; bẫy NOP.
6. **Làm sao ngăn Facade thành god object?** — Chỉ điều phối; quy tắc thuộc module sở hữu; theo dõi kích thước và tần suất thay đổi.
7. **Object adapter hay class adapter, và vì sao?** — Composition; class adapter coupled với cài đặt của SDK và không dùng được với class `final`.

## Nguồn tham khảo

- Gamma, Helm, Johnson, Vlissides — *Design Patterns*, 1994 (Adapter, Facade, Bridge).
- SLF4J FAQ. https://www.slf4j.org/faq.html (truy cập 2026-09-23)
- Javadoc `java.util.ServiceLoader`. https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html (truy cập 2026-09-23)
- A Tour of Go — Interfaces are implemented implicitly. https://go.dev/tour/methods/10 (truy cập 2026-09-23)
