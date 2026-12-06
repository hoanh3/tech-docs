---
title: Lực thiết kế và cái giá của indirection
chapter: 1
status: final
updated: 2026-12-06
---

# 1. Lực thiết kế và cái giá của indirection

> **Tóm tắt** — Chương này đặt nền cho cả bộ: một [design pattern](./appendix-a-glossary.md#design-pattern) là lời giải cho một tập *lực* cụ thể, không phải một hình dạng class để sao chép. Mọi pattern đều mua tính linh hoạt bằng [indirection](./appendix-a-glossary.md#indirection), và indirection có giá thật: code khó đọc hơn, debug nhiều tầng hơn. Sau chương này, bạn có thể nhìn một đề xuất "thêm interface ở đây" và trả lời được nó phục vụ trục thay đổi nào, trục đó có thật không, và cái giá có đáng không.
>
> **Tiền đề** — không có. Đây là chương đầu tiên.
>
> **Câu hỏi chương này trả lời**
> - Một pattern thực sự giải quyết cái gì?
> - Làm sao đo coupling và cohesion bằng thứ quan sát được, không bằng cảm giác?
> - Khi nào indirection đáng giá hơn chi phí của nó?

**Luận điểm của chương**: mọi pattern là một khoản vay indirection; nó chỉ đáng khi trả được bằng một trục thay đổi có thật, không phải trục tưởng tượng.

## 1.1 Khái niệm & bài toán gốc

### 1.1.1 Pattern là lời giải cho lực, không phải hình dạng class

Cách học pattern phổ biến nhất là học hình dạng: Strategy là "một interface và vài class implement nó", Decorator là "class bọc class cùng interface". Học như vậy thì nhận ra được pattern trong code của người khác, nhưng không biết khi nào nên dùng. Lý do là hình dạng không chứa thông tin về *vấn đề*: Strategy, State và Bridge có sơ đồ class gần như giống hệt nhau, và chỉ khác nhau ở lực (yêu cầu hoặc ràng buộc kéo thiết kế, xem 1.1.2) mà chúng cân bằng.

Định nghĩa gốc nói rõ điều này. Christopher Alexander, kiến trúc sư mà GoF lấy ý tưởng, viết trong *A Pattern Language* (1977) rằng mỗi pattern mô tả "a problem which occurs over and over again in our environment, and then describes the core of the solution to that problem" — vấn đề đứng trước, lời giải đứng sau. GoF giữ tinh thần đó và định nghĩa một pattern gồm bốn phần: tên, vấn đề, lời giải và **hệ quả** (consequences). Phần hệ quả hay bị bỏ qua nhất khi học, trong khi đó là nơi GoF nói thẳng cái giá của pattern, tức là nguyên liệu để quyết định khi nào *không* nên dùng nó.

### 1.1.2 Lực và trục thay đổi

Một [lực thiết kế](./appendix-a-glossary.md#force) (force) là một yêu cầu hoặc ràng buộc kéo thiết kế về một hướng. "Marketing thêm chương trình khuyến mãi mới mỗi tháng" là một lực. "Mỗi request phải trả lời dưới 50 ms" là một lực khác. "Team chỉ có hai người nắm nghiệp vụ thanh toán" cũng là một lực. Các lực thường kéo ngược chiều nhau: muốn thêm khuyến mãi mới mà không đụng vào code cũ thì cần một tầng trung gian, nhưng tầng trung gian lại làm luồng chạy khó theo dõi hơn với người mới.

Trong các loại lực, loại quyết định trực tiếp nhất đến việc dùng hay không dùng pattern là [trục thay đổi](./appendix-a-glossary.md#axis-of-change) (axis of change). Để nhìn rõ khái niệm này trong công việc hàng ngày, cần phân biệt **một thay đổi đơn lẻ** với **một trục thay đổi**:

- **Thay đổi đơn lẻ**: luật thuế đổi mức VAT từ 10% sang 8%. Bạn mở hàm tính thuế, sửa hệ số một lần rồi đóng lại; cấu trúc code vẫn giữ nguyên.
- **Trục thay đổi**: tháng 1 thêm "giảm theo phần trăm", tháng 2 thêm "mua 2 tặng 1", tháng 3 thêm "miễn phí vận chuyển cho đơn từ 500 nghìn", tháng 4 thêm "voucher sinh nhật". Bốn yêu cầu khác nhau về chi tiết nhưng đều kéo code giãn ra theo **cùng một chiều biến thể lặp đi lặp lại**: *loại khuyến mãi*. Trong code chưa tách, dấu hiệu dễ thấy nhất của một trục thay đổi là cùng một cụm `if / else` hoặc `switch` cứ vài tuần lại mọc thêm một nhánh mới.

Sở dĩ gọi là **trục** (tương tự các trục tọa độ X, Y, Z) là vì một luồng nghiệp vụ thường có nhiều chiều biến đổi **độc lập với nhau**. Xét hàm đặt hàng `placeOrder()` vừa tính khuyến mãi, vừa thu tiền, vừa gửi thông báo:

| Trục thay đổi (gọi theo domain) | Nguồn gốc thúc đẩy | Chuỗi biến thể nối đuôi nhau xuất hiện | Độc lập với |
|---|---|---|---|
| Loại khuyến mãi | Marketing tung chiến dịch hàng tháng | Giảm % → Mua X tặng Y → Freeship theo ngưỡng | Cổng thanh toán, kênh thông báo |
| Cổng thanh toán | Kinh doanh tích hợp thêm đối tác mới | Thẻ nội địa → Ví điện tử → Mua trước trả sau | Loại khuyến mãi, kênh thông báo |
| Kênh gửi thông báo | Sản phẩm mở thêm điểm chạm khách hàng | Email → SMS → Push notification | Loại khuyến mãi, cổng thanh toán |

Thêm một ví điện tử mới không làm đổi công thức khuyến mãi; thêm kênh SMS không làm đổi cách trừ tiền. Nhưng nếu nhồi cả ba vào chung hàm `placeOrder()`, ba trục bị trộn lẫn: mỗi lần thêm một loại khuyến mãi, lập trình viên vẫn phải mở file trung tâm, đọc lướt qua cả code thanh toán lẫn thông báo và chạy lại test cho toàn bộ luồng.

Phần lớn pattern trong bộ tài liệu này là cách **cô lập một trục thay đổi** ra sau một ranh giới (như interface `DiscountPolicy`), sao cho khi biến thể tiếp theo xuất hiện, ta chỉ *thêm một cài đặt mới ở rìa* thay vì *mở code trung tâm ra sửa*. Muốn làm đúng, bạn phải gọi tên được trục bằng ngôn ngữ domain ("loại khuyến mãi", "thị trường" — không phải "strategy" hay "handler") và xác nhận trục đó **có thật** qua lịch sử yêu cầu, chứ không phải câu phỏng đoán kiểu *"biết đâu sau này đổi từ MySQL sang MongoDB"* khi suốt nhiều năm hệ thống chỉ chạy một database duy nhất.

Ngoại lệ là nhóm pattern cân bằng các lực không phải trục thay đổi: Builder phục vụ khả năng đọc khi khởi tạo object nhiều tham số, Flyweight phục vụ bộ nhớ, Proxy lazy-load phục vụ chi phí khởi tạo. Với nhóm này, câu hỏi kiểm chứng tương ứng là *"lực đó đã đo được thực tế chưa"*.

Hệ quả trực tiếp: nếu bạn không chỉ ra được *lực* cụ thể mà một pattern phục vụ — thường là một trục thay đổi đã quan sát được — bạn đang áp pattern chỉ vì hình dạng của nó.

## 1.2 Cơ chế hoạt động

### 1.2.1 Coupling là đại lượng đo được

[Coupling](./appendix-a-glossary.md#coupling) thường được giải thích bằng những từ mơ hồ như "gắn chặt" hay "phụ thuộc nhiều". Định nghĩa dùng được trong thực tế cụ thể hơn: **A coupled với B ở mức độ mà một thay đổi ở B buộc A phải sửa, build lại, hoặc deploy lại.** Định nghĩa này đo được: nhìn lịch sử commit, nếu hai file hầu như luôn đổi cùng nhau thì chúng coupled, bất kể sơ đồ class nói gì. Cần loại khỏi phép đo các commit cơ học (format code, đổi tên hàng loạt, nâng version dependency), vì chúng làm mọi file trông như coupled.

Coupling có nhiều dạng, xếp theo độ khó phát hiện tăng dần:

| Dạng coupling | Ví dụ | Compiler có bắt được không |
|---|---|---|
| Qua kiểu | `OrderService` gọi `new MySqlOrderRepository()` | Có — đổi tên class là lỗi compile |
| Qua thứ tự gọi | Phải gọi `init()` trước `process()` | Không — lỗi lúc runtime |
| Qua định dạng dữ liệu | Hai service cùng parse một chuỗi JSON theo quy ước ngầm | Không |
| Qua thời gian | Listener giả định event đến sau khi transaction commit | Không — thường chỉ lộ khi tải cao |

Bảng này cho thấy một điều quan trọng cho các chương sau: nhiều pattern chuyển coupling từ dòng trên xuống dòng dưới. Observer (chương 10) xóa coupling qua kiểu *cụ thể* giữa publisher và listener, vì hai bên chỉ còn chung kiểu event, nhưng tạo ra coupling qua thời gian và thứ tự. Việc chuyển này có thể đúng, nhưng nó không miễn phí: bạn đổi một coupling compiler kiểm tra được lấy một coupling không ai kiểm tra.

### 1.2.2 Cohesion: thứ thay đổi cùng nhau nên ở cùng nhau

[Cohesion](./appendix-a-glossary.md#cohesion) là mặt kia của coupling. Một module cohesion cao khi các phần của nó phục vụ cùng một mục đích và vì thế thay đổi cùng nhau. Nếu một yêu cầu thay đổi luôn chạm vào năm package khác nhau, vấn đề không nằm ở từng package mà ở cách chia: code thay đổi cùng nhau đang bị đặt xa nhau.

Coupling và cohesion được tối ưu cùng lúc bằng một thao tác: **đặt ranh giới module dọc theo trục thay đổi.** Code nằm cùng trục được gom lại (cohesion tăng), code nằm khác trục được tách ra sau một interface (coupling giảm). Điều này chỉ trọn vẹn khi có một trục chiếm ưu thế. Khi hai trục độc lập cắt nhau, ranh giới dọc trục này sẽ cắt ngang trục kia; đó là bài toán mà Bridge giải (chương 7).

### 1.2.3 Information hiding: phân rã theo quyết định dễ thay đổi

Năm 1972, David Parnas đăng bài "On the Criteria To Be Used in Decomposing Systems into Modules" trên *Communications of the ACM*. Luận điểm của bài: đừng chia hệ thống theo các bước xử lý (đọc input → xử lý → ghi output), mà hãy chia theo **các quyết định thiết kế khó, hoặc có khả năng thay đổi**, mỗi module giấu một quyết định như vậy sau interface của nó. Đây là gốc của khái niệm [information hiding](./appendix-a-glossary.md#information-hiding).

Cách chia này tốt hơn vì nó giới hạn phạm vi lan của một thay đổi. Nếu quyết định "lưu đơn hàng vào MySQL" nằm gọn trong một module, thì khi quyết định đó đổi, chỉ module đó phải sửa. Nếu nó rải ra ở mọi bước xử lý, mọi bước đều phải sửa. Gần như mọi pattern GoF có thể đọc lại như một cách cụ thể để giấu một loại quyết định: Strategy giấu thuật toán, Factory giấu class cụ thể được tạo, Adapter giấu API của bên thứ ba.

### 1.2.4 Indirection: cơ chế và cái giá

Để giấu một quyết định, bạn cần một tầng trung gian giữa bên dùng và bên thực thi: một interface, một object bọc, một function được truyền vào. Đó là indirection. Indirection là cơ chế; [abstraction](./appendix-a-glossary.md#abstraction) là hợp đồng mô tả *cái gì* mà cơ chế đó mang theo, và có thể có indirection mà không có abstraction nào tốt. Indirection mang lại khả năng *thay thế*: bên dùng không biết bên thực thi là gì, nên đổi bên thực thi không phải sửa bên dùng.

```mermaid
flowchart LR
  subgraph Direct["Không indirection"]
    A1[OrderService] --> B1[PercentDiscount]
  end
  subgraph Indirect["Có indirection"]
    A2[OrderService] --> I2["DiscountPolicy (interface)"]
    P1[PercentDiscount] -.implements.-> I2
    P2[BuyXGetY] -.implements.-> I2
  end
```

Cái giá gồm ba phần. **Thứ nhất, chi phí đọc**: người đọc `OrderService` không còn biết lời gọi `policy.apply(order)` chạy code nào; họ phải tìm mọi implementation và đoán cái nào được nối lúc runtime. **Thứ hai, chi phí debug**: đọc code tĩnh thì không biết nên đặt breakpoint ở implementation nào, phải chạy tới lời gọi mới biết object thật. Riêng các tầng *bọc* (Decorator, Proxy, proxy AOP của Spring) còn làm stack trace dài thêm, vì mỗi tầng là một lời gọi forward thật; gọi qua interface đơn thuần thì không thêm frame nào. **Thứ ba, và đắt nhất, là chi phí đặt sai trục**: một interface là một lời cược rằng thay đổi sẽ đến theo hình dạng của interface đó. Nếu `DiscountPolicy` được thiết kế để trả về một số tiền giảm, rồi yêu cầu mới là "tặng kèm sản phẩm" hoặc "miễn phí vận chuyển", thứ không biểu diễn được bằng một con số, thì kiểu trả về của interface sai. Lúc đó bạn phải sửa interface *và* mọi implementation, tức là indirection làm thay đổi đắt hơn so với không có nó.

Vì vậy câu hỏi đúng không phải "có nên dùng interface không", mà là "trục thay đổi nào đã được quan sát, và interface này có hình dạng của trục đó không".

## 1.3 Ví dụ thực tế

Tình huống giả định: service tính giá của một sàn thương mại điện tử cỡ vừa, team 6 người, khoảng 40 nghìn đơn/ngày. Lịch sử 12 tháng cho thấy marketing thêm trung bình hai loại khuyến mãi mỗi tháng, trong khi cách tính thuế chỉ đổi một lần khi luật đổi.

Phiên bản đầu tiên viết thẳng, và điều đó đúng ở thời điểm viết, vì lúc đó chỉ có một loại khuyến mãi:

```java
// v1 — chỉ có giảm theo phần trăm; không cần indirection
public final class PricingService {
    public long finalPriceCents(Order order) {
        long subtotal = order.subtotalCents();
        long discount = subtotal * order.discountPercent() / 100;
        return subtotal - discount + TaxRules.vatCents(subtotal - discount);
    }
}
```

Trong lịch sử của team này, method bị để tới khi có một chuỗi `if` theo `order.promotionType()` với sáu nhánh (muộn hơn quy tắc ở 1.4), và mỗi lần thêm khuyến mãi là một lần sửa `PricingService`, chạy lại toàn bộ test tính giá và review bởi người hiểu phần thuế. Lịch sử commit cho thấy rõ trục thay đổi: *loại khuyến mãi*. Lúc này indirection có trục để trả nợ. Tách sớm hơn, khi đã có hai implementation thật, sẽ rẻ hơn; nếu hai implementation đầu chưa cho thấy interface cần cả `Order`, sửa interface khi mới có ba implementation vẫn rẻ.

```java
// v2 — indirection đặt đúng trục đã quan sát được: loại khuyến mãi
public interface DiscountPolicy {
    long discountCents(Order order);
}

public final class PricingService {
    private final Map<PromotionType, DiscountPolicy> policies;

    public PricingService(Map<PromotionType, DiscountPolicy> policies) {
        this.policies = Map.copyOf(policies);  // dựng ở composition root (@Bean): Spring không tự gom Map có key không phải String
    }

    public long finalPriceCents(Order order) {
        long subtotal = order.subtotalCents();
        DiscountPolicy policy = policies.getOrDefault(order.promotionType(), o -> 0L); // giả định promotionType() không null (có NONE)
        long afterDiscount = subtotal - policy.discountCents(order);
        return afterDiscount + TaxRules.vatCents(afterDiscount); // thuế: không có trục thay đổi -> gọi thẳng
    }
}
```

Hai chi tiết trong v2 là quyết định thiết kế, không phải thói quen. `DiscountPolicy` nhận cả `Order` chứ không chỉ `subtotal`, vì bốn trong sáu khuyến mãi đã quan sát cần đọc danh sách sản phẩm. Hình dạng interface được suy ra từ các implementation đã có, không đoán trước. Còn `TaxRules` vẫn là lời gọi trực tiếp, vì thuế không có trục thay đổi: một lần đổi trong 12 tháng không đủ để trả chi phí đọc của một interface.

Với v2, thêm khuyến mãi thứ bảy nghĩa là thêm một giá trị vào `PromotionType`, một cài đặt `DiscountPolicy` mới và một dòng đăng ký ở nơi dựng map. `PricingService` và phần thuế không bị chạm, nên không cần người hiểu phần thuế review.

## 1.4 Trade-off & so sánh

Trục bị đánh đổi trong chương này là **khả năng thay đổi dọc một trục** so với **độ dễ đọc và debug**.

| Phương án | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| Code trực tiếp | Gọi thẳng class cụ thể | Chưa có trục thay đổi được quan sát; logic ổn định; team nhỏ đọc code nhiều hơn sửa | Thay đổi dọc một trục xảy ra thường xuyên — mỗi lần là một lần sửa code trung tâm | Thấp nhất; rẻ để refactor sau nếu logic còn gọn một chỗ và có test |
| Indirection đúng trục | Interface có hình dạng suy ra từ các implementation đã có | Trục đã có ít nhất hai implementation thật; thay đổi đến đều | Trục thay đổi thật nằm ở chỗ khác; người đọc mới phải tìm implementation | Trung bình: thêm một khái niệm; phải tìm implementation được nối lúc runtime |
| Indirection đoán trước | Interface dựng trước khi có implementation thứ hai | API public cho người dùng bên ngoài, nơi đổi interface sau này sẽ làm vỡ client | Code nội bộ: đoán sai hình dạng làm thay đổi đắt hơn không có interface | Cao nếu đoán sai |
| Data-driven | Quy tắc chuyển thành cấu hình/bảng | Quy tắc có cấu trúc đều, người không lập trình cần sửa | Quy tắc có logic tùy biến mạnh; lỗi cấu hình khó test | Cao: cần validate, cần tooling |

**Khuyến nghị (quan điểm cá nhân)**: với code nội bộ, mặc định viết trực tiếp và chỉ tách interface khi đã có hai implementation thật cho cùng một trục. Hai implementation cho bạn hai điểm dữ liệu để suy ra hình dạng interface; một điểm thì chỉ là đoán. Điều làm tôi đổi ý là ranh giới public: khi client nằm ngoài quyền kiểm soát của bạn, chi phí đổi interface sau này lớn hơn nhiều chi phí đoán sai hôm nay.

## 1.5 Best practices

**Tìm trục thay đổi trong lịch sử commit trước khi dựng abstraction.** Lịch sử thay đổi thực tế là bằng chứng tốt nhất về việc code *sẽ* thay đổi thế nào, vì các lực tạo ra thay đổi (nhu cầu kinh doanh, quy định, đối tác) thường ổn định hơn code. Không áp dụng khi viết code mới hoàn toàn cho một domain chưa có lịch sử; lúc đó hỏi người nắm domain về những gì đã đổi ở hệ thống cũ.

```bash
# Hotspot: file thay đổi nhiều nhất trong 12 tháng (ứng viên cho trục thay đổi, hoặc class ôm quá nhiều việc)
git log --since="12 months ago" --name-only --pretty=format: -- src/main/java \
  | grep -v '^$' | sort | uniq -c | sort -rn | head -20

# Co-change: cặp file hay đổi trong cùng commit (đo coupling theo định nghĩa ở 1.2.1)
git log --since="12 months ago" --name-only --pretty=format:'@@' -- src/main/java \
  | awk '/^@@/ { for (i in f) for (j in f) if (i < j) print i, j; delete f; next }
         NF    { f[$0] = 1 }
         END   { for (i in f) for (j in f) if (i < j) print i, j }' \
  | sort | uniq -c | sort -rn | head -20
```

**Suy ra hình dạng interface từ các implementation đã có, không từ trí tưởng tượng.** Interface viết từ hai implementation thật chứa đúng dữ liệu mà các trường hợp thật cần; interface viết từ không implementation nào chứa dữ liệu mà người viết *nghĩ* là cần. Không áp dụng cho API public (xem 1.4).

**Giấu quyết định, không giấu dữ liệu.** Một interface `OrderRepository` giấu quyết định "lưu ở đâu"; một class chỉ có getter/setter cho mọi field không giấu gì cả, vì mọi quyết định về dữ liệu vẫn rải ở bên dùng. Ngoại lệ: data transfer object ở ranh giới hệ thống vốn không có quyết định nào để giấu.

**Đặt tên theo vai trò trong domain, chỉ dùng tên pattern khi nó giúp người đọc.** `DiscountPolicy` cho người đọc biết nó làm gì; `DiscountStrategyFactoryImpl` chỉ cho biết người viết đã học pattern nào. Ngoại lệ: code hạ tầng dùng chung, nơi tên pattern là từ vựng chung của team (`RetryDecorator`).

## 1.6 Lỗi thường gặp trong production

**Shotgun surgery** (tên gọi phổ biến của code smell này). *Triệu chứng*: một thay đổi nghiệp vụ nhỏ (thêm một trường vào hóa đơn) sinh ra PR chạm vào 10–15 file ở nhiều module. *Nguyên nhân gốc*: ranh giới module cắt ngang trục thay đổi, nên code thay đổi cùng nhau bị đặt xa nhau (cohesion thấp). *Phát hiện*: số file trung bình mỗi PR cho cùng loại yêu cầu; các cặp file luôn xuất hiện cùng nhau trong `git log`. *Khắc phục*: gom code cùng trục về một module, trước khi thêm bất kỳ interface nào.

**Interface một implementation tồn tại nhiều năm.** *Triệu chứng*: mỗi class có một interface `XxxService` và một `XxxServiceImpl`; "Go to definition" luôn dẫn tới interface rỗng, và mỗi lần đổi signature là sửa hai file. *Nguyên nhân gốc*: indirection dựng theo quy ước, không theo trục thay đổi. *Phát hiện*: đếm interface chỉ có một class implement trong toàn codebase (Find Implementations trong IDE, hoặc một test ArchUnit với điều kiện tự viết). *Khắc phục*: inline những interface không phục vụ test double hay ranh giới module; xem chương 11.

**Abstraction đặt sai trục.** *Triệu chứng*: tích hợp nhà cung cấp mới đòi sửa chính interface chung và mọi implementation cũ, ví dụ interface `PaymentGateway.charge()` giả định trả kết quả đồng bộ, rồi đối tác mới chỉ trả kết quả qua webhook. *Nguyên nhân gốc*: hình dạng interface được đoán trước từ một implementation duy nhất. *Phát hiện*: commit sửa interface kéo theo sửa mọi implementation. *Khắc phục*: thiết kế lại interface theo điểm chung thật của các nhà cung cấp (ở đây: tách "khởi tạo thanh toán" khỏi "nhận kết quả"), chấp nhận một lần migration.

## 1.7 Câu hỏi Senior/Architect

1. **Strategy, State và Bridge có sơ đồ class gần giống nhau. Vậy cái gì phân biệt chúng?** — Ý chính: lực và ý định, không phải cấu trúc; ai chọn implementation, có transition không, có hai trục cùng tiến hóa không.
2. **Định nghĩa coupling sao cho đo được.** — Thay đổi ở B buộc A sửa/build/deploy; đo qua co-change trong lịch sử commit; phân biệt coupling compiler thấy và coupling ẩn.
3. **Khi nào một interface làm thay đổi đắt hơn?** — Khi đặt sai trục: thay đổi thật cần dữ liệu interface không có, phải sửa interface và mọi implementation.
4. **Parnas nói gì, và nó liên quan gì đến pattern?** — Phân rã theo quyết định dễ thay đổi; pattern là cách cụ thể để giấu từng loại quyết định.
5. **Bạn review một PR thêm năm interface cho một feature mới. Bạn hỏi gì?** — Trục thay đổi nào, đã quan sát chưa, có implementation thứ hai chưa, có phải ranh giới public không, chi phí đọc cho người mới.
6. **"Viết thẳng trước, tách interface sau" có rủi ro gì?** — Refactor muộn khi code đã lan rộng; không áp dụng cho API public; cần test đủ để refactor an toàn.
7. **Chuyển coupling từ kiểu sang thời gian có bao giờ là đúng không?** — Có, khi publisher thật sự không được biết listener (ranh giới team, plugin); phải bù bằng quan sát và test tích hợp.

## Thông điệp cốt lõi

> **Mọi design pattern đều là một "khoản vay indirection" (tầng trung gian) để đổi lấy tính linh hoạt; khoản vay này chỉ đáng giá khi trả được bằng một *trục thay đổi có thật*, không phải sự phỏng đoán.**

1. **Học pattern là học "lực" và "hệ quả", không phải học thuộc sơ đồ class** ([1.1](#11-khái-niệm--bài-toán-gốc))
   - Nhiều pattern (như Strategy, State, Bridge) có cấu trúc class gần như giống hệt nhau; thứ phân biệt chúng là **lực thiết kế** (các yêu cầu hoặc ràng buộc kéo thiết kế về các hướng mâu thuẫn) và cái giá phải trả (*consequences*).
   - Lực quan trọng nhất là **trục thay đổi** (*axis of change* — chiều mà nghiệp vụ và code thực sự biến đổi lặp đi lặp lại). Nếu không gọi tên được lực hay trục thay đổi mà pattern phục vụ, bạn đang dùng pattern máy móc vì hình dạng.

2. **Đo coupling, cohesion bằng dữ liệu thật và phân rã theo "quyết định dễ đổi"** ([1.2.1](#121-coupling-là-đại-lượng-đo-được)–[1.2.3](#123-information-hiding-phân-rã-theo-quyết-định-dễ-thay-đổi))
   - **Coupling đo được qua lịch sử commit (`co-change`)**: hai file hầu như luôn phải sửa cùng nhau thì chúng coupled, bất kể sơ đồ kiến trúc vẽ gì. Nhiều pattern (như Observer) không triệt tiêu coupling mà chỉ **đổi coupling qua kiểu cụ thể** (compiler bắt lỗi được) **sang coupling ẩn** (qua thứ tự gọi, định dạng dữ liệu, thời gian — chỉ lộ lúc runtime).
   - **Cohesion & information hiding (Parnas)**: thay vì chia module theo bước xử lý tuần tự, hãy đặt ranh giới module dọc theo trục thay đổi để gom thứ hay đổi cùng nhau về một chỗ và **giấu các quyết định thiết kế dễ biến động** sau interface.

3. **Indirection không miễn phí — nó có ba cái giá rất thật** ([1.2.4](#124-indirection-cơ-chế-và-cái-giá))
   - **Chi phí đọc**: nhìn lời gọi qua interface không biết ngay logic thật nằm ở implementation nào.
   - **Chi phí debug**: khó đặt breakpoint tĩnh; các tầng bọc (Decorator, Proxy, proxy AOP) còn làm dài thêm stack trace.
   - **Chi phí đặt sai trục (đắt nhất)**: thiết kế interface dựa trên suy đoán khiến khi yêu cầu thực tế lệch khỏi dự tính, ta phải sửa cả interface lẫn toàn bộ implementation — tốn kém hơn so với viết trực tiếp ngay từ đầu.

4. **Nguyên tắc thực chiến: viết thẳng trước, suy ra interface từ bằng chứng** ([1.3](#13-ví-dụ-thực-tế)–[1.5](#15-best-practices))
   - Với **code nội bộ**, mặc định gọi trực tiếp (như `TaxRules` ổn định thì không bọc interface). Chỉ tách interface khi đã có **ít nhất hai implementation thật** để có đủ dữ liệu định hình đúng chữ ký hàm (*ngoại lệ*: thiết kế **API public** cho client bên ngoài).
   - Dùng `git log` (tìm file hotspot và cặp file co-change) để xác nhận trục thay đổi thực tế thay vì đoán trước, và đặt tên theo vai trò trong domain (`DiscountPolicy`) thay vì ghép tên pattern (`DiscountStrategyFactoryImpl`).

5. **Nhận diện ba lỗi kinh điển trên production** ([1.6](#16-lỗi-thường-gặp-trong-production))
   - **Shotgun surgery**: một thay đổi nhỏ phải sửa 10–15 file rải rác do ranh giới module cắt ngang trục thay đổi (cohesion thấp).
   - **Interface một implementation tồn tại nhiều năm**: cặp `XxxService` / `XxxServiceImpl` dựng theo quy ước mà không có trục thay đổi thật, không phục vụ test double hay ranh giới module.
   - **Abstraction đặt sai trục**: tích hợp thêm đối tác hoặc tính năng mới lại buộc phải sửa chính interface chung và kéo theo mọi implementation cũ.

## Nguồn tham khảo

- Alexander, Ishikawa, Silverstein — *A Pattern Language*, Oxford University Press, 1977 (trích qua GoF chương 1).
- Gamma, Helm, Johnson, Vlissides — *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994, chương 1. https://www.cs.virginia.edu/~horton/cs494/info/gof-chap1.pdf (truy cập 2026-09-23)
- Parnas — "On the Criteria To Be Used in Decomposing Systems into Modules", *Communications of the ACM* 15(12), 1972. https://dl.acm.org/doi/10.1145/361598.361623 (truy cập 2026-09-23)
