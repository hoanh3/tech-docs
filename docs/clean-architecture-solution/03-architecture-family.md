---
title: "Một lõi, nhiều tên: Hexagonal, Onion, Clean, BCE — và trường phái phản biện"
chapter: 3
status: final
updated: 2026-10-11
---

# 3. Một lõi, nhiều tên: Hexagonal, Onion, Clean, BCE — và trường phái phản biện

> **Tóm tắt** — Team tranh luận nên dùng [Hexagonal Architecture](./appendix-a-glossary.md#hexagonal-architecture) hay [Clean Architecture](./appendix-a-glossary.md#clean-architecture) thường đang tranh luận về tên thư mục, trong khi cả hai cùng một bất biến: lõi nghiệp vụ không biết I/O. Chương này đọc lại từng kiến trúc từ văn bản gốc để tách bất biến chung khỏi ý định riêng mà mỗi kiến trúc được sinh ra để phục vụ. Sau đó, chương đặt họ kiến trúc này cạnh hai trường phái phản biện mạnh nhất: [Vertical Slice Architecture](./appendix-a-glossary.md#vertical-slice-architecture) và [Functional Core, Imperative Shell](./appendix-a-glossary.md#functional-core-imperative-shell). Đọc xong, bạn có thể dịch qua lại giữa các bộ thuật ngữ và biết điểm bất đồng nào là thật.
>
> **Tiền đề** — [Chương 1](./01-what-architecture-optimizes.md), [Chương 2](./02-dependency-rule.md).
>
> **Câu hỏi chương này trả lời**
> - Điều gì bất biến giữa BCE, Hexagonal, Onion và Clean?
> - Mỗi kiến trúc được sinh ra để giải quyết vấn đề gì, và điều đó ảnh hưởng quyết định thiết kế ra sao?
> - Những hiểu sai phổ biến nào khiến team áp dụng sai?
> - Vertical Slice và FC/IS phản biện điều gì, và đúng ở đâu?

**Luận điểm của chương**: Hexagonal, Onion và Clean là một họ, cùng bất biến "lõi không biết I/O", nhưng sinh ra từ ý định khác nhau (testability, domain model, use case); hiểu ý định mới chọn đúng chỗ cần chặt chẽ.

## 3.1 Khái niệm & bài toán gốc

Một kỹ sư mở template "Clean Architecture" cho .NET và thấy bốn project: `Domain`, `Application`, `Infrastructure`, `Web`. Một kỹ sư khác đọc bài Hexagonal và thấy hình lục giác với các port. Người thứ ba nghe về Onion với các vòng tròn đồng tâm. Cả ba bắt đầu tranh luận nên đặt `UserRepository` ở đâu và có cần interface `IUserService` không. Chi phí thật của cuộc tranh luận này không nằm ở thời gian họp, mà ở chỗ team áp hình thức của một kiến trúc trong khi bỏ quên bất biến của nó.

Bài toán của chương là tìm ra điểm bất biến. Robert C. Martin tự nói rõ điểm này: bài "The Clean Architecture" (2012) liệt kê Hexagonal, Onion, Screaming Architecture, DCI và BCE như những kiến trúc đi trước có cùng mục tiêu, đó là tách concern, cụ thể là tách nghiệp vụ khỏi hạ tầng. Vì phần lớn hình thức của Clean (port, vòng domain, tách use case) là vay mượn từ các kiến trúc này, học Clean như một thứ độc lập khiến người học coi hình thức là định nghĩa và bỏ qua bất biến chung, đúng lỗi của cuộc tranh luận ở đoạn trên.

## 3.2 Cơ chế hoạt động

### 3.2.1 BCE (1992): use case thành object

Ivar Jacobson, trong cuốn *Object-Oriented Software Engineering: A Use Case Driven Approach* (1992), chia object thành ba loại. Ban đầu chúng có tên Entity–Interface–Control, sau này thường gọi là Boundary–Control–Entity ([Wikipedia](#nguồn-tham-khảo), nguồn thứ cấp). *Boundary* giao tiếp với actor bên ngoài. *Control* điều phối một use case và sống ngắn. *Entity* giữ dữ liệu cùng hành vi bền vững. Đóng góp lâu dài của [BCE](./appendix-a-glossary.md#bce) là ý tưởng rằng mỗi use case xứng đáng là một object riêng, tách khỏi entity. Ý tưởng này quay lại nguyên vẹn trong vòng use case của Clean Architecture. Martin cũng dẫn trực tiếp cuốn sách của Jacobson khi lập luận rằng kiến trúc phải "hét lên" use case.

### 3.2.2 Hexagonal (2005): chạy được không cần UI và database

Alistair Cockburn công bố "Hexagonal Architecture" ngày 2005-09-04 ([alistair.cockburn.us](#nguồn-tham-khảo)). Ý định ban đầu rất cụ thể: cho phép ứng dụng được điều khiển bởi người dùng, bởi chương trình khác hay bởi test tự động một cách như nhau, và chạy được khi không có UI hay database thật. Mọi thứ khác trong kiến trúc đều phục vụ ý định này.

Cơ chế xoay quanh hai khái niệm. [Port](./appendix-a-glossary.md#port) là một cuộc hội thoại có mục đích, được định nghĩa bằng API. [Adapter](./appendix-a-glossary.md#adapter) chuyển đổi giữa API đó và một công nghệ cụ thể. Có hai loại actor: *primary actor* chủ động điều khiển ứng dụng (người dùng, test, hệ thống gọi vào), và *secondary actor* bị ứng dụng điều khiển (database, dịch vụ email). Điểm đặc trưng của Hexagonal là *tính đối xứng*: không có "trên" hay "dưới", chỉ có "trong" và "ngoài". Test tự động chỉ là một primary adapter khác, còn mock database chỉ là một secondary adapter khác.

Hình lục giác chỉ là công cụ vẽ. Cockburn chọn nó để thoát khỏi hình ảnh một chiều trên–dưới của layered và để có đủ chỗ vẽ nhiều port. Sáu cạnh không có nghĩa là sáu port. Năm 2024, Cockburn và Juan Manuel Garrido de Paz xuất bản cuốn *Hexagonal Architecture Explained*. Theo mô tả sách, cuốn này đưa ra khái niệm "configurator", bên chịu trách nhiệm lắp adapter vào port. Bộ tài liệu này chưa đối chiếu nội dung sách nên không trình bày chi tiết các định nghĩa trong đó.

### 3.2.3 Onion (2008): domain model ở tâm

Jeffrey Palermo viết "The Onion Architecture" thành bốn phần, phần đầu đăng ngày 2008-07-29 ([jeffreypalermo.com](#nguồn-tham-khảo)). Đối tượng phản biện của Palermo là kiến trúc n-tier, nơi UI phụ thuộc business và business phụ thuộc data access. [Onion Architecture](./appendix-a-glossary.md#onion-architecture) đặt domain model ở tâm, bao quanh là domain service rồi application service, còn infrastructure (database, UI, file, test) nằm ngoài cùng. Mọi phụ thuộc hướng vào tâm, dựa trên Dependency Inversion.

So với Hexagonal, Onion thêm *cấu trúc bên trong lõi*. Hexagonal coi ứng dụng là một khối và chỉ nói về ranh giới với bên ngoài, còn Onion chia lõi thành các vòng có hướng phụ thuộc. Điểm nhấn của Onion là domain model, và nó dùng từ vựng của DDD (domain service, application service).

### 3.2.4 Clean (2012–2017): use case làm trung tâm của vòng giữa

Clean Architecture (blog 2012, sách 2017) vẽ bốn vòng: [entity](./appendix-a-glossary.md#entity) (enterprise business rules; không phải JPA `@Entity`), use case (application business rules), interface adapter (controller, presenter, gateway), framework & driver. Ràng buộc duy nhất là Dependency Rule. So với Onion, khác biệt chính là vòng use case: Clean nhấn mạnh rằng *hành động của ứng dụng* mới là đơn vị kiến trúc, đúng tinh thần BCE, và thêm hình thức input port, output port và [presenter](./appendix-a-glossary.md#presenter) (adapter chuyển kết quả của use case thành dữ liệu hiển thị) để giữ hướng phụ thuộc cả khi trả kết quả ra ngoài. Class hiện thực một use case được gọi là [interactor](./appendix-a-glossary.md#interactor). Chương 4 bàn liệu hình thức đó có cần thiết không.

### 3.2.5 DCI (2009): một nhánh khác

DCI (Data, Context, Interaction) của Trygve Reenskaug và James Coplien ([Artima, 2009](#nguồn-tham-khảo)) có mặt trong danh sách tiền thân của Martin. DCI tách dữ liệu "ngốc" (Data) khỏi các vai trò mà object đóng trong một use case (Context, Interaction). Nó chia sẻ với BCE ý tưởng tách use case khỏi entity nhưng giải bằng cơ chế ngôn ngữ (gán role lúc runtime). DCI ít phổ biến trong hệ sinh thái Java/Spring, nên bộ tài liệu chỉ nhắc nó để hoàn chỉnh bản đồ.

### 3.2.6 Bất biến chung

```mermaid
flowchart TB
  subgraph inv["Bất biến chung"]
    CORE["Lõi: rule nghiệp vụ"]
    OUT["Ngoài: UI, DB, broker, framework, test"]
    OUT -->|phụ thuộc vào| CORE
  end
  BCE["BCE: use case thành object control"] -. "ý tưởng vòng use case" .-> CLEAN
  HEX["Hexagonal: application"] -.-> CORE
  ONION["Onion: domain model + domain/app service"] -.-> CORE
  CLEAN["Clean: entity + use case"] -.-> CORE
```

Herberto Graça, trong bài "Explicit Architecture" (2017), ghép Hexagonal, Onion và Clean vào một sơ đồ và cho thấy chúng hội tụ về việc cô lập application core khỏi cơ chế giao tiếp và hạ tầng ([herbertograca.com](#nguồn-tham-khảo)). Từ ba văn bản gốc (Hexagonal, Onion, Clean) có thể rút ra ba bất biến; BCE chỉ đóng góp ý tưởng use case thành object. Thứ nhất, source-code dependency hướng vào lõi. Thứ hai, lõi định nghĩa interface cho thứ nó cần, tức port hay gateway. Thứ ba, lõi phải chạy và test được khi thiếu hạ tầng thật. Mọi thứ khác (số vòng, tên thư mục, có presenter hay không) là lựa chọn hiện thực phụ thuộc vào ý định.

### 3.2.7 Trường phái phản biện

**Vertical Slice Architecture.** Jimmy Bogard viết bài này ngày 2018-04-19 ([jimmybogard.com](#nguồn-tham-khảo)), đề xuất tổ chức code theo từng request: mỗi slice là một tính năng xuyên từ UI đến database. Nguyên tắc của nó là *tối thiểu coupling giữa các slice, tối đa coupling trong một slice*. Phản biện của Bogard nhắm vào cách layered và Clean thường bị áp dụng: các luật về hướng phụ thuộc áp cứng nhắc, ống controller → service → repository bắt buộc cho mọi request, và test dày đặc mock. Theo bài viết của Bogard, mỗi slice được tự chọn cách làm: bắt đầu bằng transaction script (một thủ tục xử lý trọn một request, đọc ghi DB trực tiếp; thuật ngữ của Fowler trong *PoEAA*), rồi refactor về domain model khi code bắt đầu có mùi. Bogard cũng ghi nhận cái giá: team phải đủ giỏi để nhận ra mùi code và refactor kịp.

**Functional Core, Imperative Shell.** Gary Bernhardt trình bày ý tưởng này qua screencast cùng tên trên Destroy All Software và bài talk "Boundaries" (2012). Hệ thống chia thành lõi gồm hàm thuần chứa mọi quyết định, và vỏ mỏng làm I/O rồi gọi lõi. Mark Seemann, trong bài viết năm 2016, lập luận rằng kiến trúc functional *chính là* Ports & Adapters: trong Haskell, kiểu `IO` khiến code thuần không thể gọi code có side effect, nên Dependency Rule được compiler enforce thay vì dựa vào kỷ luật ([blog.ploeh.dk](#nguồn-tham-khảo)). FC/IS không phản đối bất biến của họ Clean. Nó đề xuất một cơ chế enforce khác, là tính thuần thay cho interface.

Điểm bất đồng thật giữa Vertical Slice và họ Clean nằm ở *trục chia code*. Họ Clean chia theo level của policy (lõi và ngoài), còn Vertical Slice chia theo tính năng. Hai trục này không loại trừ nhau. Một slice có thể có lõi riêng không biết I/O, và một module Clean có thể đóng gói theo tính năng (chương 8). Cái Vertical Slice thực sự bác bỏ là *áp cùng một cấu trúc cho mọi tính năng*.

### 3.2.8 Những hiểu sai phổ biến

"Hexagon nghĩa là sáu port": sai, đã bàn ở mục 3.2.2. "Clean Architecture là bốn project": sai, Martin nói rõ số vòng không cố định, và project hay assembly chỉ là một cách enforce ranh giới. Các template phổ biến như của Jason Taylor (nhắm .NET 10 trên nhánh chính) hay của Steve Smith (Ardalis) ([GitHub](#nguồn-tham-khảo)) là một cách hiện thực hợp lý, không phải định nghĩa. "Hexagonal là layered vẽ khác": sai về tinh thần, vì Hexagonal xóa trục trên–dưới và coi test là một primary adapter. "Phải có interface cho mọi class": sai, vì interface chỉ cần ở boundary, nơi hướng phụ thuộc phải đảo (chương 2).

## 3.3 Ví dụ thực tế

Cùng use case "hủy lịch hẹn" (rule: hủy trước 24 giờ hoàn 100%, sau đó hoàn 70%) viết theo ba phong cách. Mục đích của ví dụ là cho thấy chỗ khác biệt thật, không phải chỗ khác tên.

```java
// (A) Hexagonal: driving port + application, driven port cho persistence
package com.clinic.scheduling.application;

public interface CancelAppointment {                 // driving (primary) port
    CancellationResult cancel(AppointmentId id, Instant now);
}

final class CancelAppointmentService implements CancelAppointment {
    private final Appointments appointments;          // driven (secondary) port
    CancelAppointmentService(Appointments appointments) { this.appointments = appointments; }

    @Override
    public CancellationResult cancel(AppointmentId id, Instant now) {
        Appointment a = appointments.byId(id);
        Refund refund = a.cancel(now);                // rule 24h nằm trong entity
        appointments.save(a);
        return new CancellationResult(id, refund.percent());
    }
}
```

```java
// (B) Clean (hình thức đầy đủ): input boundary + interactor + output boundary (presenter)
package com.clinic.scheduling.usecase.cancel;

// CancelInputBoundary.java
public interface CancelInputBoundary { void cancel(CancelRequest request); }
// CancelOutputBoundary.java
public interface CancelOutputBoundary { void present(CancelResponse response); }

final class CancelInteractor implements CancelInputBoundary {
    private final Appointments appointments;
    private final CancelOutputBoundary presenter;
    private final Clock clock;
    // constructor ...
    @Override
    public void cancel(CancelRequest req) {
        Appointment a = appointments.byId(req.appointmentId());
        Refund refund = a.cancel(clock.instant());
        appointments.save(a);
        presenter.present(new CancelResponse(req.appointmentId(), refund.percent()));
    }
}
```

```java
// (C) Vertical slice: một handler cho một request, truy cập dữ liệu trực tiếp
package com.clinic.features.cancelappointment;

@Component
class CancelAppointmentHandler {
    private final JdbcClient jdbc;   // không có port: slice này chọn transaction script
    CancelAppointmentHandler(JdbcClient jdbc) { this.jdbc = jdbc; }

    @Transactional
    CancelResponse handle(CancelCommand cmd, Instant now) {
        var startAt = jdbc.sql("select start_at from appointments where id = ?")
                .param(cmd.id()).query(Instant.class).single();
        int percent = Duration.between(now, startAt).toHours() >= 24 ? 100 : 70;
        jdbc.sql("update appointments set status = 'CANCELLED' where id = ?")
                .param(cmd.id()).update();
        return new CancelResponse(cmd.id(), percent);
    }
}
```

(A) và (B) giống nhau về bất biến: rule nằm ngoài tầm với của hạ tầng và test được không cần DB. Khác biệt về kiến trúc là (B) đẩy kết quả qua presenter thay vì trả về giá trị, và dùng request/response model riêng. Việc (A) nhận `Instant now` còn (B) inject `Clock` chỉ là hai cách đưa thời gian vào, không phải khác biệt kiến trúc. Đó là lựa chọn hình thức, chương 4 sẽ đánh giá. (C) khác về bản chất: rule 24 giờ nằm cạnh SQL, nên muốn test rule phải có database hoặc tách hàm. Với một phòng khám chỉ có đúng một rule hủy, (C) ngắn hơn và dễ đọc hơn. Khi rule hủy bắt đầu phụ thuộc loại bác sĩ, gói bảo hiểm và ngày lễ, theo chính cách làm Bogard đề xuất, slice đó sẽ được refactor về domain model, tức tiến dần về phía (A).

## 3.4 Trade-off & so sánh

| Kiến trúc | Ý định gốc | Điểm nhấn | Khi nào thắng | Khi nào thua |
|---|---|---|---|---|
| BCE (1992) | Thiết kế hướng use case | Use case thành object control | Phân tích yêu cầu, mô hình hóa ban đầu | Không nói gì về hạ tầng hiện đại hay hướng phụ thuộc |
| Hexagonal (2005) | Chạy và test không cần UI/DB | Port, adapter, tính đối xứng primary/secondary | Nhiều kênh vào ra, cần test tự động toàn ứng dụng ở mức port | Không hướng dẫn cấu trúc bên trong lõi, nên lõi lớn dễ thành khối |
| Onion (2008) | Thay thế n-tier, domain ở tâm | Vòng domain model, domain service, app service | Domain phong phú, team theo DDD | Domain mỏng: các vòng trống rỗng |
| Clean (2012–2017) | Tổng hợp các kiến trúc trên | Use case, Dependency Rule, presenter | Nhiều use case, cần ranh giới rõ cả chiều trả kết quả | Áp hình thức đầy đủ cho CRUD: boilerplate lớn |
| Vertical Slice (2018) | Giảm nghi thức, coupling theo tính năng | Mỗi slice tự chọn cách làm | Nhiều tính năng độc lập, ít rule dùng chung | Rule dùng chung giữa slice bị nhân bản; cần team giỏi refactor |
| FC/IS (talk "Boundaries", 2012) | Tách quyết định khỏi side effect | Hàm thuần, vỏ mỏng | Logic tính toán, ngôn ngữ hỗ trợ tính thuần | Java không enforce tính thuần; lõi stateful khó ép thành hàm thuần |

Khuyến nghị: lấy ba bất biến ở mục 3.2.6 làm hợp đồng của team. Mượn từ vựng của Hexagonal (port, adapter, driving, driven) vì nó trung lập và đối xứng nhất. Chỉ dùng hình thức đầy đủ của Clean (presenter, output boundary) khi một use case phải trả kết quả cho từ hai kênh trở lên với định dạng khác nhau, vì đó là ý định mà hình thức này phục vụ; nếu chỉ có REST thì trả về giá trị là đủ. Trong lõi, ưu tiên viết rule dưới dạng hàm thuần theo tinh thần FC/IS. Với các tính năng gần như CRUD, chấp nhận kiểu vertical slice ngay trong cùng codebase. Điều sẽ làm thay đổi khuyến nghị này là một team đã có quy ước khác và đang chạy tốt. Đổi từ vựng không đáng chi phí tranh cãi.

## 3.5 Best practices

**Chốt bất biến, không chốt tên thư mục.** Cơ chế: tên thư mục là hình thức; review code nên hỏi "lõi có import hạ tầng không" thay vì "file này có nằm trong `Application` không". Không áp dụng khi team cần một quy ước đặt tên để tool enforce, như ArchUnit hay Spring Modulith ở chương 8. Lúc đó tên phải cố định, nhưng vẫn phải xuất phát từ bất biến.

**Coi test tự động là một primary adapter.** Cơ chế: đây là ý định gốc của Hexagonal; nếu test phải dựng web server mới gọi được use case, ranh giới chưa thật sự tồn tại. Không áp dụng cho test của chính adapter, vốn phải chạm công nghệ thật.

**Cho phép tính năng đơn giản dùng kiểu vertical slice.** Cơ chế: theo chương 1, chi phí tách policy chỉ đáng khi có policy để tách. Không áp dụng khi "tính năng đơn giản" thực ra chạm vào rule dùng chung, ví dụ kiểm tra chồng giờ. Rule đó phải nằm trong lõi để không bị nhân bản.

## 3.6 Lỗi thường gặp trong production

**Bốn project cho mỗi microservice nhỏ.** Triệu chứng: service 800 dòng nghiệp vụ nhưng có bốn module build, ba lớp mapping, và mỗi field mới phải sửa năm file. Nguyên nhân gốc: áp template như định nghĩa thay vì xuất phát từ ý định. Phát hiện: tỷ lệ dòng code mapping trên dòng code rule; số file chạm mỗi PR thêm field. Khắc phục: gộp về một module với package được enforce; dùng partial boundary (chương 13).

**Port theo bảng, không theo hội thoại.** Triệu chứng: mỗi bảng có một `XxxRepository` port với đủ CRUD, và use case gọi năm repository rồi tự join trong bộ nhớ. Nguyên nhân gốc: hiểu port là "interface bọc DAO" thay vì "cuộc hội thoại có mục đích" như Cockburn định nghĩa. Phát hiện: port có method `findAll` hoặc `findById` cho mọi bảng; use case dài vì phải lắp ghép dữ liệu. Khắc phục: định nghĩa port theo nhu cầu của use case, ví dụ `scheduleOf(doctor, day)`.

**Mock ở mọi tầng, test xanh nhưng production đỏ.** Triệu chứng: unit test mock repository trả về dữ liệu không thể tồn tại trong DB thật. Nguyên nhân gốc: chỉ có test qua port với mock, không có test cho adapter, đúng điểm Bogard phê phán. Phát hiện: lỗi production nằm ở query hoặc mapping mà không test nào chạm tới. Khắc phục: mỗi adapter có test tích hợp với công nghệ thật; dùng fake in-memory có contract test chung với adapter thật (chương 8).

## 3.7 Câu hỏi Senior/Architect

1. Nêu ba bất biến chung của Hexagonal, Onion và Clean. Cái gì *không* thuộc bất biến? *Ý chính: hướng phụ thuộc, lõi sở hữu interface, chạy được khi thiếu hạ tầng; số vòng và tên thì không.*
2. Ý định gốc của Hexagonal là gì, và nó giải thích tính đối xứng primary/secondary ra sao? *Ý chính: test như một actor.*
3. Onion thêm gì so với Hexagonal? Clean thêm gì so với Onion? *Ý chính: cấu trúc trong lõi; vòng use case và presenter.*
4. Vertical Slice phản biện điều gì ở Clean, và điều đó đúng trong điều kiện nào? *Ý chính: cấu trúc đồng phục cho mọi tính năng; đúng khi tính năng độc lập và ít rule chung.*
5. Vì sao Seemann nói functional architecture là Ports & Adapters? Java thiếu gì để có được lợi ích tương tự? *Ý chính: tính thuần được compiler enforce.*
6. Một đồng nghiệp nói "hexagonal nghĩa là tối đa sáu adapter". Bạn phản hồi thế nào, dựa vào nguồn nào? *Ý chính: bài gốc 2005; hình lục giác là công cụ vẽ.*
7. Bạn sẽ chọn từ vựng nào làm chuẩn cho team, và vì sao? *Ý chính: lập luận theo tính trung lập và đối xứng, không theo độ phổ biến.*

## Nguồn tham khảo

- Robert C. Martin, "The Clean Architecture", 2012-08-13 — https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html (truy cập 2026-10-07)
- Robert C. Martin, *Clean Architecture*, Pearson, 2017 — https://www.pearson.com/store/en-us/p/clean-architecture-a-craftsman-s-guide-to-software-structure-and-design/P200000009528/9780134494166 (truy cập 2026-10-07)
- Alistair Cockburn, "Hexagonal Architecture", 2005 — https://alistair.cockburn.us/hexagonal-architecture/ (truy cập 2026-10-07)
- Cockburn & Garrido de Paz, *Hexagonal Architecture Explained*, 2024 — https://www.goodreads.com/en/book/show/213172609-hexagonal-architecture-explained (truy cập 2026-10-07)
- Jeffrey Palermo, "The Onion Architecture: part 1", 2008-07-29 — https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/ (truy cập 2026-10-07)
- Entity–control–boundary — https://en.wikipedia.org/wiki/Entity%E2%80%93control%E2%80%93boundary (truy cập 2026-10-07)
- Reenskaug & Coplien, "The DCI Architecture", Artima, 2009 — https://www.artima.com/articles/the-dci-architecture-a-new-vision-of-object-oriented-programming (truy cập 2026-10-07)
- Jimmy Bogard, "Vertical Slice Architecture", 2018-04-19 — https://www.jimmybogard.com/vertical-slice-architecture/ (truy cập 2026-10-07)
- Gary Bernhardt, "Functional Core, Imperative Shell" — https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell (truy cập 2026-10-07)
- Gary Bernhardt, "Boundaries", 2012 — https://www.destroyallsoftware.com/talks/boundaries (truy cập 2026-10-07)
- Mark Seemann, "Functional architecture is Ports and Adapters", 2016 — https://blog.ploeh.dk/2016/03/18/functional-architecture-is-ports-and-adapters/ (truy cập 2026-10-07)
- Herberto Graça, "Explicit Architecture", 2017 — https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-cqrs-how-i-put-it-all-together/ (truy cập 2026-10-07)
- jasontaylordev/CleanArchitecture — https://github.com/jasontaylordev/CleanArchitecture (truy cập 2026-10-07)
- ardalis/CleanArchitecture — https://github.com/ardalis/CleanArchitecture (truy cập 2026-10-07)
