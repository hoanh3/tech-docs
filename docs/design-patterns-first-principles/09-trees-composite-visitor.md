---
title: "Cấu trúc cây: Composite, Visitor, Iterator"
chapter: 9
status: final
updated: 2026-09-23
---

# 9. Cấu trúc cây: Composite, Visitor, Iterator

> **Tóm tắt** — Điều kiện khuyến mãi, cây danh mục, biểu thức, hệ thống file đều là cây, và số phép toán trên chúng tăng dần theo thời gian: đánh giá, giải thích, kiểm tra hợp lệ, tối ưu. Chương này dùng [Composite](./appendix-a-glossary.md#composite) để biểu diễn cây, dùng [expression problem](./appendix-a-glossary.md#expression-problem) để hiểu vì sao "thêm loại node" và "thêm phép toán" kéo thiết kế về hai hướng ngược nhau, và so sánh [Visitor](./appendix-a-glossary.md#visitor) với sealed type + pattern matching. Sau chương này, bạn chọn được cách tổ chức phép toán trên cây theo trục nào đang thay đổi, và biết Visitor còn đáng dùng ở đâu trong Java 21.
>
> **Tiền đề** — [Chương 2](./02-language-mechanisms.md) (double dispatch, sealed type, record pattern, exhaustiveness).
>
> **Câu hỏi chương này trả lời**
> - Composite nên đặt thao tác quản lý con ở interface chung hay chỉ ở node nhánh?
> - Expression problem là gì, và OOP lẫn pattern matching giải được nửa nào?
> - Trong Java 21, khi nào Visitor vẫn hơn switch trên sealed type?

**Luận điểm của chương**: Visitor là lời giải cho một giới hạn ngôn ngữ phần lớn đã được gỡ; trong Java 21, phần còn sống của nó là callback duyệt do thư viện điều khiển (kiểu `FileVisitor`), còn Visitor đầy đủ với `accept` chỉ đáng khi phía gọi không thấy kiểu node cụ thể hoặc không dùng được sealed type.

## 9.1 Khái niệm & bài toán gốc

Marketing muốn cấu hình điều kiện khuyến mãi mà không cần lập trình viên: "đơn từ 500.000 đồng VÀ (có sản phẩm thuộc danh mục sách HOẶC khách là thành viên vàng) VÀ KHÔNG áp dụng cho hàng giảm giá". Đây là một cây: node nhánh là các phép logic (VÀ, HOẶC, KHÔNG), node lá là các điều kiện cơ bản. Hệ thống cần nhiều phép toán trên cây này: đánh giá với một giỏ hàng, sinh câu giải thích cho khách, kiểm tra hợp lệ khi lưu, và sau này có thể là tối ưu hóa hay chuyển thành truy vấn.

Có hai loại thay đổi. Marketing sẽ xin thêm *loại điều kiện* ("mua trong khung giờ vàng"). Đội sản phẩm sẽ xin thêm *phép toán* ("hiển thị điều kiện còn thiếu để được khuyến mãi"). Cách tổ chức code quyết định loại thay đổi nào rẻ. Philip Wadler đặt tên cho sự căng thẳng này là expression problem, trong một email gửi danh sách java-genericity ngày 12/11/1998: mục tiêu là thêm được cả case mới lẫn hàm mới cho một kiểu dữ liệu mà không phải sửa hay biên dịch lại code cũ, và vẫn giữ kiểm tra kiểu tĩnh.

## 9.2 Cơ chế hoạt động

### 9.2.1 Composite: lá và nhánh cùng một kiểu

Composite cho node lá và node nhánh implement cùng một interface, để bên dùng xử lý cả cây như một phần tử duy nhất. `AllOf(parts)` là một `Condition`, và các phần tử của nó cũng là `Condition`. Hệ quả là phép toán trên cây tự nhiên là đệ quy: đánh giá `AllOf` là đánh giá từng phần tử con.

GoF nêu một trade-off kinh điển: thao tác quản lý con (`add`, `remove`) nên đặt ở đâu. Đặt vào interface chung thì bên dùng đối xử lá và nhánh hoàn toàn như nhau (transparency), nhưng gọi `add` trên một lá là lỗi lúc runtime. Chỉ đặt ở node nhánh thì an toàn kiểu (safety), nhưng bên dùng phải phân biệt lá và nhánh. Với record bất biến, trade-off này gần như biến mất: không có `add` nào cả, danh sách con là một field bất biến chỉ có ở node nhánh, và cây được dựng một lần.

### 9.2.2 Expression problem dưới dạng ma trận

Wadler mô tả vấn đề bằng hình ảnh một ma trận: hàng là các case (loại node), cột là các hàm (phép toán).

| | `matches` | `explain` | `validate` | *(phép toán mới)* |
|---|---|---|---|---|
| `AllOf` | ✓ | ✓ | ✓ | ? |
| `AnyOf` | ✓ | ✓ | ✓ | ? |
| `MinSubtotal` | ✓ | ✓ | ✓ | ? |
| *(loại node mới)* | ? | ? | ? | ? |

(Bảng rút gọn; 9.3 có đủ năm loại node.)

Cách tổ chức hướng đối tượng cổ điển đặt mỗi *hàng* vào một class: mỗi loại node có method `matches`, `explain`, `validate`. Thêm hàng là thêm một class, không chạm vào class cũ. Thêm cột buộc sửa mọi class. Cách tổ chức hàm (và pattern matching) đặt mỗi *cột* vào một hàm: `matches` là một hàm với một nhánh cho mỗi loại node. Thêm cột là thêm một hàm. Thêm hàng buộc sửa mọi hàm. Trong Java có những lời giải đầy đủ cho expression problem, nhưng chúng dựa vào generics phức tạp mà hiếm team nghiệp vụ muốn bảo trì. Trên thực tế bạn chọn một trong hai phía, nên câu hỏi thiết kế là **trục nào thay đổi thường hơn**.

### 9.2.3 Visitor: lật ma trận trong một ngôn ngữ single dispatch

GoF định nghĩa ý định của Visitor là biểu diễn một phép toán trên các phần tử của một cấu trúc object, sao cho có thể định nghĩa phép toán mới mà không đổi class của các phần tử. Nói cách khác, Visitor chuyển một ngôn ngữ hướng đối tượng sang cách tổ chức theo cột.

Cơ chế là [double dispatch](./appendix-a-glossary.md#double-dispatch) giả lập (2.2.2). Mỗi node có method `accept(visitor)` gọi ngược lại `visitor.visitXxx(this)`. Lời gọi thứ nhất dispatch theo kiểu runtime của node, lời gọi thứ hai dispatch theo kiểu runtime của visitor. Mỗi phép toán là một class implement interface visitor với một method cho mỗi loại node:

```java
// Phiên bản Visitor — cách làm trước Java 21
public interface ConditionVisitor<R> {
    R visitAllOf(AllOf c);
    R visitAnyOf(AnyOf c);
    R visitMinSubtotal(MinSubtotal c);
}

public interface Condition {
    <R> R accept(ConditionVisitor<R> visitor);
}

public record MinSubtotal(long amount) implements Condition {
    public <R> R accept(ConditionVisitor<R> v) { return v.visitMinSubtotal(this); }   // lặp lại ở mọi node
}
```

Lợi ích thật của Visitor là khi thêm loại node mới, interface `ConditionVisitor` có thêm một method, và mọi visitor chưa implement method đó đều lỗi compile. Compiler liệt kê mọi phép toán cần cập nhật. Cái giá là method `accept` lặp lại ở mọi node, một interface cần sửa mỗi lần thêm node, và đệ quy đi vòng qua `p.accept(this)` thay vì gọi thẳng, nên mọi trạng thái cần chia sẻ giữa các nhánh (độ sâu hiện tại, tập node đã thăm) phải thành field của visitor.

### 9.2.4 Sealed type + pattern matching: cùng bảo đảm, ít cấu trúc hơn

Java 21 cho cùng bảo đảm đó mà không cần `accept` hay interface visitor. Cây là một sealed interface với các record. Mỗi phép toán là một hàm dùng switch exhaustive với record pattern (JEP 440, 441). Thêm loại node mới làm mọi switch không `default` ngừng compile (2.2.6), tức đúng lợi ích của Visitor. Phép toán giờ là một hàm đệ quy đọc được từ trên xuống, không còn là mỗi loại node một method rời.

Điều này dẫn tới luận điểm của chương. Nếu sealed type là public, *code bên ngoài* cũng viết được switch của riêng nó với cùng bảo đảm exhaustiveness. Vì vậy lý do cổ điển "Visitor cho phép bên ngoài thêm phép toán" không còn là ưu thế riêng của Visitor. Có một sắc thái chung cho cả hai cách: với code bên ngoài đã compile từ trước, bảo đảm này chỉ có hiệu lực khi họ build lại; nếu chưa, switch cũ ném `MatchException` lúc runtime, cũng như một visitor cũ gặp lỗi linkage. Visitor chỉ còn hai chỗ đứng. Thứ nhất là codebase không dùng được sealed type (phiên bản Java cũ, hoặc hierarchy phải mở cho module khác thêm node), hoặc phía gọi không nhìn thấy kiểu node cụ thể. Thứ hai là ý tưởng *callback duyệt*: khi **cấu trúc phải tự điều khiển việc duyệt**, xem 9.2.5.

### 9.2.5 Iterator và việc ai điều khiển phép duyệt

[Iterator](./appendix-a-glossary.md#iterator) tách việc duyệt khỏi cấu trúc. Có hai kiểu, khác nhau ở ai giữ quyền điều khiển. *External iteration* (`Iterator.next()`) để bên dùng kéo từng phần tử và tự quyết định khi nào dừng. *Internal iteration* (`forEach`, Stream) để cấu trúc tự duyệt và gọi function của bên dùng cho từng phần tử.

Visitor có thể mang cả việc duyệt, và đây là chỗ nó vẫn thắng. `java.nio.file.FileVisitor`, dùng qua `Files.walkFileTree`, là ví dụ trong JDK. Thư viện tự đi qua cây thư mục, gọi `preVisitDirectory`, `visitFile`, `postVisitDirectory` của bạn, và bạn điều khiển phép duyệt bằng giá trị trả về (`CONTINUE`, `SKIP_SUBTREE`, `TERMINATE`). Thư viện giữ các chi tiết duyệt phức tạp (thứ tự, symbolic link) và chuyển lỗi I/O về `visitFileFailed` để bạn quyết định. Một switch trên sealed type không làm được điều này, vì bên dùng switch luôn tự viết đệ quy.

Cần nói rõ: `FileVisitor` không dùng double dispatch. Mọi node đều là `Path`, và thư viện chọn gọi `visitFile` hay `preVisitDirectory` trong lúc duyệt. Cái nó giữ lại từ Visitor là *một interface với một method cho mỗi loại sự kiện duyệt*, và bạn cũng dựng được điều đó trên cây sealed bằng một hàm `walk` gọi callback. Visitor theo đúng nghĩa (có `accept`) chỉ thật sự cần khi phía gọi không nhìn thấy các kiểu node cụ thể, như `javax.lang.model.element.ElementVisitor` với các `Element` do compiler tạo ra cho annotation processor.

## 9.3 Ví dụ thực tế

Bối cảnh: khoảng 300 điều kiện khuyến mãi đang hoạt động, được marketing tạo trong trang admin và lưu dạng JSON. Mỗi giỏ hàng được đánh giá với mọi khuyến mãi phù hợp ở bước checkout, với ngân sách p99 khoảng 5 ms cho toàn bộ phần này. Với khoảng 300 cây nông, chi phí đệ quy không đáng kể so với 5 ms; rủi ro thật là độ sâu bất thường (9.6), không phải tốc độ. Lịch sử 6 tháng cho thấy 2 loại điều kiện mới và 4 phép toán mới (giải thích, kiểm tra hợp lệ, tìm điều kiện còn thiếu, ước tính số khách đủ điều kiện). Trục thay đổi chính là *phép toán*.

```java
// Mỗi type public nằm ở file riêng, cùng package
public sealed interface Condition permits AllOf, AnyOf, Not, MinSubtotal, HasCategory {}
public record AllOf(List<Condition> parts) implements Condition {
    public AllOf { parts = List.copyOf(parts); }         // bất biến: không có add/remove
}
public record AnyOf(List<Condition> parts) implements Condition {
    public AnyOf { parts = List.copyOf(parts); }
}
public record Not(Condition inner) implements Condition {}
public record MinSubtotal(long amount) implements Condition {}
public record HasCategory(String category) implements Condition {}

public final class Conditions {
    private Conditions() {}

    public static boolean matches(Condition c, Cart cart) {
        return switch (c) {
            case AllOf(var parts)         -> parts.stream().allMatch(p -> matches(p, cart));
            case AnyOf(var parts)         -> parts.stream().anyMatch(p -> matches(p, cart));
            case Not(var inner)           -> !matches(inner, cart);
            case MinSubtotal(long min)    -> cart.subtotal() >= min;
            case HasCategory(String cat)  -> cart.lines().stream().anyMatch(l -> l.category().equals(cat));
        };
    }

    public static String explain(Condition c) {           // phép toán mới = một hàm mới, không sửa record nào
        return switch (c) {
            case AllOf(var parts)         -> join(parts, " VÀ ");
            case AnyOf(var parts)         -> join(parts, " HOẶC ");
            case Not(var inner)           -> "KHÔNG " + explain(inner);
            case MinSubtotal(long min)    -> "đơn từ " + min + " đồng";
            case HasCategory(String cat)  -> "có sản phẩm thuộc " + cat;
        };
    }

    public static int depth(Condition c) {                // dùng khi validate lúc lưu
        return switch (c) {
            case AllOf(var parts) -> 1 + parts.stream().mapToInt(Conditions::depth).max().orElse(0);
            case AnyOf(var parts) -> 1 + parts.stream().mapToInt(Conditions::depth).max().orElse(0);
            case Not(var inner)   -> 1 + depth(inner);
            case MinSubtotal m    -> 1;
            case HasCategory h    -> 1;
        };
    }

    private static String join(List<Condition> parts, String sep) {
        return parts.stream().map(Conditions::explain).collect(Collectors.joining(sep, "(", ")"));
    }
}
```

Ở chỗ khác trong cùng hệ thống, job dọn file export tạm dùng `FileVisitor`, vì ở đó thư viện điều khiển phép duyệt tốt hơn code tự viết:

```java
AtomicLong freedBytes = new AtomicLong();
Files.walkFileTree(exportRoot, new SimpleFileVisitor<>() {
    @Override
    public FileVisitResult preVisitDirectory(Path dir, BasicFileAttributes attrs) {
        return dir.endsWith("keep") ? FileVisitResult.SKIP_SUBTREE : FileVisitResult.CONTINUE;
    }

    @Override
    public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) throws IOException {
        if (attrs.lastModifiedTime().toInstant().isBefore(cutoff) && Files.deleteIfExists(file)) {
            freedBytes.addAndGet(attrs.size());          // file có thể đã bị process khác xóa trước
        }
        return FileVisitResult.CONTINUE;
    }

    @Override
    public FileVisitResult visitFileFailed(Path file, IOException e) {
        log.warn("Bỏ qua {}: {}", file, e.toString());   // mặc định của SimpleFileVisitor là ném lại, dừng cả lượt
        return FileVisitResult.CONTINUE;
    }
});
```

Có ba quyết định cần giải thích. Điều kiện dùng sealed type vì trục thay đổi chính là phép toán (bốn so với hai trong sáu tháng), và mỗi lần thêm loại điều kiện, compiler liệt kê mọi hàm switch trên `Condition` cần cập nhật (ba hàm ở đây, cùng các phép toán còn lại trong thực tế). Hàm `depth` tồn tại để trang admin từ chối cây quá sâu lúc lưu, vì phép đánh giá là đệ quy (xem 9.6). Và job dọn file dùng `FileVisitor` chứ không tự đệ quy, vì thư viện đã xử lý thứ tự duyệt và việc bỏ qua cả nhánh con bằng `SKIP_SUBTREE`; nó override `visitFileFailed` vì mặc định của `SimpleFileVisitor` là ném lại lỗi, và một file không đọc được sẽ dừng cả lượt dọn.

## 9.4 Trade-off & so sánh

| Cách tổ chức | Thêm loại node | Thêm phép toán | Khi nào thắng | Khi nào thua |
|---|---|---|---|---|
| Method trên từng class node (OOP cổ điển) | Rẻ: thêm một class | Đắt: sửa mọi class | Loại node do module khác thêm (plugin); phép toán ổn định | Phép toán mới đến thường xuyên |
| Visitor | Đắt: sửa interface và mọi visitor (compiler chỉ chỗ) | Rẻ: thêm một visitor | Không dùng được sealed type; cần cấu trúc tự điều khiển duyệt | Java 21 với cây do mình sở hữu: nhiều boilerplate hơn switch |
| Sealed + switch exhaustive | Đắt: sửa mọi switch (compiler chỉ chỗ) | Rẻ: thêm một hàm | Cây do mình sở hữu; phép toán tăng nhanh; muốn đọc phép toán liền mạch | Bên ngoài cần thêm loại node |
| Iterator / internal iteration | — (không phải phép toán trên cấu trúc) | — | Cần duyệt phẳng, dừng sớm, hoặc pipeline Stream | Phép toán cần cấu trúc cây (độ sâu, cha–con) |

Hai ô "—" ở hàng cuối có nghĩa là Iterator không nằm trên trục thêm node/thêm phép toán. Nó giải bài toán khác: ai điều khiển phép duyệt.

**Khuyến nghị (quan điểm cá nhân)**: với cây nghiệp vụ trong Java 21, tôi mặc định dùng sealed + record + switch exhaustive, và chỉ viết Visitor đầy đủ khi phải hỗ trợ hierarchy mở hoặc phía gọi không thấy kiểu node. Khi muốn đóng gói một phép duyệt phức tạp cho người khác dùng lại, tôi viết một hàm `walk` nhận callback kiểu `FileVisitor`, chứ không cần `accept`. Điều làm tôi đổi ý là lịch sử thay đổi: nếu loại node mới đến thường hơn phép toán mới, và đến từ module khác, tôi quay lại method trên từng class node.

## 9.5 Best practices

**Chọn cách tổ chức theo trục thay đổi thường xuyên hơn.** Expression problem không có lời giải rẻ cho cả hai phía trong Java, nên hãy tối ưu cho phía đến thường hơn (9.2.2). Ngoại lệ: cây mới chưa có lịch sử; khi đó bắt đầu bằng sealed + switch, vì nó không thêm `accept` hay interface visitor nào vào các record. Nếu sau này node mới đến nhiều hơn phép toán mới, chuyển mỗi hàm thành method trên từng record là thay đổi cục bộ, và compiler vẫn chỉ ra chỗ thiếu.

**Dựng cây bằng record bất biến và `List.copyOf`.** Không có thao tác sửa nào thì trade-off transparency/safety của Composite không còn (9.2.1), và cây chia sẻ được giữa các thread mà không cần khóa. Ngoại lệ: cây rất lớn thay đổi từng phần liên tục (editor), nơi dựng lại cả cây quá đắt.

**Kiểm tra độ sâu và chu trình khi nhận cây từ bên ngoài.** Phép toán đệ quy trên cây do người dùng cấu hình có thể tràn stack, hoặc lặp vô hạn nếu mô hình có node tham chiếu theo id tạo thành chu trình. Ngoại lệ: cây record bất biến không có node tham chiếu theo id; dựng từ dưới lên thì không thể có chu trình.

**Không cho visitor có method mặc định rỗng.** Method `default` trong interface visitor giống nhánh `default` trong switch: nó nuốt loại node mới mà không báo gì. Ngoại lệ: visitor kiểu `SimpleFileVisitor` của thư viện, nơi hành vi mặc định là "tiếp tục duyệt" có nghĩa rõ ràng, trừ `visitFileFailed`, method mặc định ném lại exception.

## 9.6 Lỗi thường gặp trong production

**`StackOverflowError` khi đánh giá khuyến mãi.** *Triệu chứng*: checkout lỗi 500 cho một số giỏ hàng sau khi marketing nhập một bộ điều kiện mới. *Nguyên nhân gốc*: cây điều kiện lồng sâu hàng nghìn cấp (thường do một công cụ nhập liệu sinh `AllOf(AllOf(...))` lặp lại), và phép đánh giá là đệ quy. *Phát hiện*: alert theo `StackOverflowError`; metric độ sâu cây khi lưu. *Khắc phục*: validate độ sâu lúc lưu, và làm phẳng các node lồng cùng loại. Lưu ý hàm `depth` ở 9.3 cũng đệ quy, nên chỉ an toàn khi độ sâu đã được chặn trước: giới hạn độ sâu lồng ngay lúc parse JSON, hoặc viết `depth` bằng vòng lặp với `ArrayDeque` làm stack tường minh, để cây quá sâu trả về lỗi validate chứ không phải `StackOverflowError`.

**Lặp vô hạn do cây thực ra là đồ thị.** *Triệu chứng*: request treo, CPU tăng, không có exception. *Nguyên nhân gốc*: mô hình được mở rộng thêm một node kiểu `Ref(String conditionId)` phân giải lúc đánh giá (để tái dùng điều kiện đã lưu), và hai điều kiện tham chiếu lẫn nhau. Cây record thuần như ở 9.3 không thể có chu trình. *Phát hiện*: thread dump cho thấy stack lặp lại cùng một hàm; kiểm tra chu trình khi lưu. *Khắc phục*: phát hiện chu trình lúc lưu bằng một phép duyệt có tập node đã thăm.

**Loại node mới bị xử lý im lặng.** *Triệu chứng*: loại điều kiện mới luôn được đánh giá là đúng (hoặc sai) trong một phép toán. *Nguyên nhân gốc*: một phép toán dùng switch có `default`, hoặc visitor có method mặc định rỗng. *Phát hiện*: grep `default` trong switch trên kiểu cây; test tham số hóa chạy mọi phép toán trên mọi loại node. *Khắc phục*: bỏ `default` để compiler chỉ ra chỗ thiếu.

**`ConcurrentModificationException` khi duyệt.** *Triệu chứng*: với Composite *có thể sửa* (danh sách con là `ArrayList`), exception khi job vừa duyệt vừa gỡ các node hết hạn. (Cây dựng bằng `List.copyOf` như 9.3 sẽ ném `UnsupportedOperationException` thay vì CME.) *Nguyên nhân gốc*: sửa collection trong lúc external iterator đang duyệt nó. *Phát hiện*: stack trace chỉ tới `Iterator.next()`. *Khắc phục*: dựng cây mới thay vì sửa tại chỗ, hoặc dùng `Iterator.remove()`/`removeIf`.

## 9.7 Câu hỏi Senior/Architect

1. **Expression problem là gì? OOP và pattern matching giải được nửa nào?** — Ma trận case × hàm; OOP rẻ thêm case, hàm/pattern matching rẻ thêm hàm; lời giải cho cả hai tồn tại nhưng cần generics phức tạp.
2. **Visitor giả lập double dispatch như thế nào?** — `accept` dispatch theo node, `visit` dispatch theo visitor; hai lời gọi single dispatch nối nhau.
3. **Sealed + switch có thay thế hoàn toàn Visitor không?** — Cùng bảo đảm exhaustiveness; callback duyệt kiểu `FileVisitor` dựng được trên cây sealed; Visitor có `accept` chỉ cần khi phía gọi không thấy kiểu node cụ thể hoặc hierarchy phải mở.
4. **Composite: đặt `add`/`remove` ở đâu? Record thay đổi câu trả lời thế nào?** — Transparency vs safety; cây bất biến loại bỏ câu hỏi.
5. **External và internal iteration khác nhau ở điểm nào quan trọng cho thiết kế?** — Ai giữ quyền điều khiển; dừng sớm; `FileVisitResult` là internal có điều khiển.
6. **Bạn nhận cây cấu hình từ người dùng. Cần kiểm tra gì trước khi đánh giá?** — Độ sâu, chu trình, kích thước; lý do: đệ quy.
7. **Khi nào method trên từng class node thắng cả Visitor lẫn switch?** — Loại node do module khác thêm; phép toán ổn định.

## Nguồn tham khảo

- Wadler — "The Expression Problem", email java-genericity, 12/11/1998. https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt (truy cập 2026-09-23)
- Gamma, Helm, Johnson, Vlissides — *Design Patterns*, 1994 (Composite, Visitor, Iterator), chương 1 cho Intent của Visitor. https://www.cs.virginia.edu/~horton/cs494/info/gof-chap1.pdf (truy cập 2026-09-23)
- JEP 440: Record Patterns. https://openjdk.org/jeps/440 (truy cập 2026-09-23)
- JEP 441: Pattern Matching for switch. https://openjdk.org/jeps/441 (truy cập 2026-09-23)
- Project Amber — Exhaustiveness guide. https://openjdk.org/projects/amber/guides/exhaustiveness-guide (truy cập 2026-09-23)
- Javadoc `java.nio.file.FileVisitor`, `javax.lang.model.element.ElementVisitor` (JDK 21). https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/FileVisitor.html (truy cập 2026-09-23)
