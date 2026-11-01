---
title: Khám phá domain bằng EventStorming và Event Modeling
chapter: 3
status: final
updated: 2026-10-09
---

# 3. Khám phá domain bằng EventStorming và Event Modeling

> **Tóm tắt** — Danh sách event tốt không đến từ việc nhìn schema database rồi thêm hậu tố `Created/Updated/Deleted`. Nó đến từ việc hỏi người hiểu nghiệp vụ "chuyện gì xảy ra, theo thứ tự nào, và chỗ nào hay hỏng". Chương này trình bày hai kỹ thuật khám phá xoay quanh event — EventStorming và Event Modeling — đủ để bạn tự chạy một phiên và đọc ra bounded context, aggregate, policy và read model từ kết quả. Luận điểm: bỏ qua bước khám phá thì hệ thống gần như chắc chắn phát CRUD events.
>
> **Tiền đề** — [Chương 1](./01-event-centric-thinking.md), [Chương 2](./02-bounded-context-and-events.md)
>
> **Câu hỏi chương này trả lời**
> - Làm sao tìm ra event có ý nghĩa nghiệp vụ thay vì event phản chiếu bảng dữ liệu?
> - Đọc ranh giới bounded context từ bức tường sticky note như thế nào?
> - EventStorming và Event Modeling khác nhau ở đâu, dùng khi nào?

## 3.1 Khái niệm & bài toán gốc

Hãy thử thiết kế event cho *Ăn Liền* bằng cách nhìn database: bảng `orders`, `order_items`, `deliveries`, `payments`. Kết quả gần như chắc chắn là `OrderCreated`, `OrderUpdated`, `DeliveryUpdated`, `PaymentUpdated`. Những event này phản chiếu thao tác lưu trữ, không phản chiếu nghiệp vụ: `OrderUpdated` có thể là khách thêm món, nhà hàng xác nhận, hay hệ thống tự huỷ vì quá hạn — consumer phải đoán từ diff của các field. Đây là anti-pattern CRUD events mà [chương 5](./05-domain-event-design.md) phân tích kỹ.

Gốc của vấn đề không phải kỹ thuật mà là *thông tin*: schema database được thiết kế để lưu trạng thái, nên nó không chứa ý định nghiệp vụ. Ý định nằm trong đầu domain expert — người vận hành, chăm sóc khách hàng, kế toán. Kỹ thuật khám phá là cách lôi thông tin đó ra theo một cấu trúc mà developer dùng được.

Cả hai kỹ thuật trong chương này dùng event làm đơn vị trung tâm vì một lý do thực dụng: domain expert kể chuyện bằng sự việc đã xảy ra ("khách đặt, nhà hàng nhận, tài xế tới") dễ hơn nhiều so với mô tả cấu trúc dữ liệu. Sắp các sự việc theo thời gian buộc mọi người đối mặt với thứ tự, nhánh rẽ và chỗ không ai biết rõ.

## 3.2 Cơ chế hoạt động

### 3.2.1 EventStorming: ba mức zoom

[EventStorming](./appendix-a-glossary.md#eventstorming) là kỹ thuật workshop do Alberto Brandolini phát triển. Cuốn sách của ông trên Leanpub vẫn đang được viết dở [Brandolini, Leanpub], nên phần lớn mô tả chi tiết đến từ cộng đồng thực hành và trang chính thức. Các nguồn kinh điển mô tả ba định dạng [EventStorming.com; ThreeDots]:

| Định dạng | Mục đích | Người tham gia | Đầu ra chính |
|---|---|---|---|
| Big Picture | Hiểu toàn bộ domain, tìm vấn đề và ranh giới | Đông, nhiều bộ phận | Timeline event, [hotspot](./appendix-a-glossary.md#hotspot), [pivotal event](./appendix-a-glossary.md#pivotal-event), ứng viên bounded context |
| Process Modelling | Mô hình hoá một quy trình cụ thể | Nhóm nhỏ hơn quanh một quy trình | Chuỗi command → event → [policy](./appendix-a-glossary.md#policy) → command, read model |
| Software Design | Thiết kế phần mềm cho một context | Developer + domain expert | Aggregate, command, event, read model đủ để viết code |

Trang chính thức hiện còn trình bày bốn "style" (Improve, Envision, Explore, Design) theo mục đích workshop [EventStorming.com]. Bộ tài liệu này dùng ba tên kinh điển ở trên vì chúng ánh xạ trực tiếp sang mức chi tiết của thiết kế.

Ký hiệu dùng sticky note màu. Màu là **quy ước, không phải chuẩn**: các nguồn thực hành phổ biến (ví dụ ThreeDots) dùng màu cam cho event, xanh dương cho command, tím nhạt cho policy, xanh lá cho read model; màu hồng là hotspot — sticky đánh dấu chỗ tranh cãi, câu hỏi mở hoặc rủi ro — ở nguồn này và external system ở nguồn khác, và Big Picture thường chỉ dùng vài màu [ThreeDots]. Tôi không tìm được chú giải gốc đầy đủ của Brandolini. Điều quan trọng là thống nhất chú giải ở đầu phiên, không phải nhớ đúng màu.

Trình tự tối thiểu để tự chạy một phiên Big Picture: (1) mời domain expert của mọi bộ phận chạm vào luồng, cùng developer; (2) mọi người tự dán event, viết ở thì quá khứ, không thảo luận; (3) cùng sắp theo thời gian, gộp sticky trùng; (4) đánh dấu hotspot và pivotal event; (5) với từng đoạn quan trọng, thêm actor, command, read model và policy — đây là lúc chuyển sang Process Modelling. Dừng khi timeline chạy được từ đầu tới cuối luồng và các hotspot còn lại đều đã có người chịu trách nhiệm.

### 3.2.2 Từ bức tường tới ranh giới

Cơ chế cho phép EventStorming tìm ranh giới là **ngôn ngữ thay đổi dọc theo timeline**. Khi những người khác nhau dán event vào cùng một bức tường, những chỗ cùng một từ được dùng với nghĩa khác nhau, hoặc chỗ nhóm người "sở hữu" các sticky note thay đổi, là ứng viên ranh giới.

Ba tín hiệu cụ thể:

1. **Pivotal event**: event đánh dấu chuyển pha lớn, sau nó các câu hỏi và người quan tâm thay đổi. Ở *Ăn Liền*, `OrderPlaced` và `OrderPickedUp` là pivotal: trước `OrderPlaced` là thế giới chọn món và giá; giữa hai event là thế giới bếp; sau `OrderPickedUp` là thế giới giao hàng. Lưu ý pivotal event đánh dấu chuyển *pha* của quy trình, không phải chỗ một context bắt đầu nghe event: Dispatch bắt đầu tìm tài xế từ trước `OrderPickedUp`.
2. **Swimlane theo người/bộ phận**: khi bức tường tự chia thành làn theo bộ phận, các làn thường trùng với bounded context, vì mỗi bộ phận dùng và bảo vệ ngôn ngữ riêng (Conway, [chương 2](./02-bounded-context-and-events.md)). Ngoại lệ: một bộ phận vận hành nhiều quy trình khác ngôn ngữ (chăm sóc khách hàng vừa xử lý hoàn tiền vừa xử lý khiếu nại) thì một làn có thể chứa hai context.
3. **Cùng từ, khác nghĩa**: khi người bếp và người điều phối cùng nói "đơn đã sẵn sàng" nhưng nghĩa khác nhau (món nấu xong vs. có thể giao), đó là ranh giới ngôn ngữ.
4. **Đổi nhóm người sở hữu sticky**: đoạn timeline mà chỉ một nhóm người hiểu và sửa được thường thuộc một context.

### 3.2.3 Từ Process Modelling tới aggregate

Ở mức Process Modelling và Software Design, bức tường có cấu trúc lặp lại: actor dùng read model (dữ liệu actor cần nhìn để ra quyết định, ví dụ danh sách phiếu chờ xác nhận của bếp; khái niệm này được bàn đầy đủ ở [chương 11](./11-cqrs-read-models.md)) để quyết định → phát command → một thứ gì đó kiểm tra quy tắc rồi phát event → policy phản ứng với event và phát command tiếp theo. Cái "thứ gì đó kiểm tra quy tắc" chính là ứng viên [aggregate](./appendix-a-glossary.md#aggregate): nó nhận command, giữ dữ liệu cần để quyết định, và phát event.

Policy có dạng "**khi** event X **thì** command Y". Khi cài đặt, policy trong cùng context thành event handler ([chương 5](./05-domain-event-design.md)); policy vượt context hoặc có trạng thái (chờ, đếm, hết hạn) thành [process manager](./appendix-a-glossary.md#process-manager) ([chương 9](./09-saga-process-manager.md)).

### 3.2.4 Event Modeling

[Event Modeling](./appendix-a-glossary.md#event-modeling) là phương pháp của Adam Dymitruk, được giới thiệu trong một bài trên eventmodeling.org năm 2019 [Dymitruk 2019]. Nó mô tả hệ thống thành một timeline gồm các lát cắt dọc (slice), mỗi slice là một trong bốn pattern [Dymitruk 2019]:

| Pattern | Chuỗi | Ý nghĩa |
|---|---|---|
| Command | UI → command → event | Người dùng thay đổi trạng thái |
| View | event → read model → UI | Hệ thống hiển thị trạng thái |
| Automation | event → read model → processor → command → event | Hệ thống tự phản ứng (tương đương policy) |
| Translation | event bên ngoài → command/event nội bộ | Dữ liệu đi vào từ hệ khác (tương đương ACL) |

Cột "tương đương policy/ACL" là ánh xạ của bộ tài liệu này, không phải của Dymitruk.

Điểm khác biệt cốt lõi với EventStorming: Event Modeling đặt wireframe UI và schema dữ liệu ngay trên timeline, nên đầu ra gần với đặc tả triển khai hơn. Mỗi slice có thể giao cho một developer làm độc lập vì nó tự đủ: biết input, output và dữ liệu.

## 3.3 Ví dụ thực tế

Kết quả rút gọn của một phiên Process Modelling cho luồng chính của *Ăn Liền*, biểu diễn bằng Mermaid để có thể giữ trong git:

```mermaid
flowchart LR
  subgraph Ordering
    C1[/PlaceOrder/] --> A1{{Order}} --> E1([OrderPlaced])
  end
  subgraph Restaurant
    E1 --> P1[[policy: khi OrderPlaced<br/>thì OpenTicket]]
    P1 --> C1b[/OpenTicket/] --> A2{{KitchenTicket}} --> E1b([KitchenTicketOpened])
    E1b --> R1[(read model:<br/>phiếu chờ xác nhận)]
    R1 --> U1((Nhân viên bếp))
    U1 --> C2[/ConfirmOrder/] --> A2b{{KitchenTicket}} --> E2([OrderConfirmedByRestaurant])
    A2b --> E2b([OrderRejectedByRestaurant])
    E2 -.-> E4([OrderPickedUp — pivotal])
  end
  subgraph Dispatch
    E2 --> P2[[policy: khi đã xác nhận<br/>thì FindCourier]]
    P2 --> C3[/FindCourier/] --> A3{{DeliveryJob}} --> E3([CourierAssigned])
  end
  H1>hotspot: nhà hàng không trả lời trong 5 phút thì sao?]
  E1 -.-> H1
```

Ba quyết định thiết kế đọc ra được từ hình này. Thứ nhất, `OrderConfirmedByRestaurant` và `OrderRejectedByRestaurant` là hai event riêng, không phải `OrderUpdated` với một field `accepted` — vì hai nhánh dẫn tới hai chuỗi phản ứng khác nhau, và người bếp nói về chúng như hai sự việc khác nhau. Thứ hai, aggregate ở Restaurant là `KitchenTicket` chứ không phải `Order`: trong ngôn ngữ của bếp, thứ họ quản lý là phiếu nấu, xác nhận ranh giới đã đoán ở [chương 2](./02-bounded-context-and-events.md). Thứ ba, hotspot "không trả lời trong 5 phút" là một deadline nghiệp vụ, tức là policy có trạng thái thời gian — tín hiệu rõ cho process manager ở chương 9.

Để chuyển kết quả workshop thành backlog, mỗi tổ hợp command → aggregate → event thành một user story có tiêu chí chấp nhận viết dưới dạng Given-When-Then, đúng hình dạng test aggregate ở [chương 14](./14-testing-observability.md):

```text
Given  KitchenTicketOpened(ticketId=T42, orderId=42, restaurant=R7, openedAt=12:00)
When   ConfirmOrder(ticketId=T42, estimatedReadyIn=15m)
Then   OrderConfirmedByRestaurant(orderId=42, readyBy=12:15)
```

## 3.4 Trade-off & so sánh

Trục đánh đổi: **độ rộng khám phá** (tìm vấn đề và ranh giới) với **độ chính xác đặc tả** (đủ để code), và **chi phí thời gian của domain expert**.

| Kỹ thuật | Cơ chế | Khi nào thắng | Khi nào thua | Chi phí |
|---|---|---|---|---|
| EventStorming Big Picture | Dán event tự do, sắp theo thời gian, đánh dấu hotspot | Domain lớn, chưa rõ ranh giới, nhiều bộ phận hiểu khác nhau | Cần đặc tả để code ngay; người tham gia không đại diện đủ bộ phận | Cao: nhiều người cùng lúc, thường kéo dài nhiều giờ (ước lượng của tôi, không phải số đo) |
| EventStorming Process/Design | Chuỗi command–aggregate–event–policy cho một quy trình | Đã biết quy trình cần làm, cần tìm aggregate và policy | Chưa biết ranh giới tổng thể: dễ tối ưu cục bộ | Trung bình |
| Event Modeling | Timeline slice có UI và schema | Cần đặc tả triển khai chia việc được; hệ thống nhiều màn hình | Khám phá vấn đề tổ chức, xung đột giữa bộ phận | Trung bình; đầu ra dùng lâu dài |
| Thiết kế từ schema DB | Suy event từ bảng | Hệ thống CRUD thuần, không có ý định nghiệp vụ đáng ghi | Mọi domain có quy trình: cho ra CRUD events | Thấp lúc đầu, cao khi phải sửa event công khai |
| Domain Storytelling, Example Mapping | Kể chuyện bằng hình / ví dụ cụ thể | Bổ trợ: làm rõ một quy tắc hoặc kịch bản | Không thay được timeline event cho thiết kế EDA | Thấp |

**Khuyến nghị**: với hệ thống mới hoặc khi tách monolith, chạy một phiên Big Picture để tìm ranh giới, rồi Process Modelling cho từng quy trình core. Dùng Event Modeling khi bắt đầu triển khai một context có nhiều màn hình và cần chia việc song song. Điều sẽ làm tôi đổi ý: nếu không thể có domain expert thật trong phòng, mọi kỹ thuật ở đây thoái hoá thành developer đoán nghiệp vụ, và khi đó nên ưu tiên phỏng vấn từng người trước.

## 3.5 Best practices

- **Bắt đầu bằng event, không bằng command hay aggregate** → vì event là thứ domain expert kể được tự nhiên; bắt đầu bằng aggregate kéo cuộc thảo luận về cấu trúc dữ liệu → không áp dụng ở mức Software Design khi event đã ổn định và mục tiêu là tìm aggregate.
- **Ghi hotspot ngay khi có tranh cãi, đừng cố giải trong phiên** → vì mục tiêu của phiên là lộ ra chỗ chưa rõ; giải quyết tại chỗ làm chậm cả nhóm và thường cho kết luận vội → không áp dụng khi hotspot chặn toàn bộ phần sau của timeline.
- **Coi màu sticky là chú giải cục bộ của phiên** → vì các nguồn dùng màu khác nhau, và tranh luận về màu lãng phí thời gian của domain expert → không áp dụng khi kết quả nhiều phiên được lưu chung trên một board số và nhiều team cùng đọc; khi đó cần một chú giải cố định cho cả tổ chức.
- **Chuyển mỗi command → event thành một kịch bản Given-When-Then** → vì đó vừa là tiêu chí chấp nhận vừa là test aggregate, nối thẳng workshop với code → không áp dụng cho slice View thuần (chỉ hiển thị), nơi test là test projection.

## 3.6 Lỗi thường gặp trong production

Các lỗi của chương này xuất hiện muộn — khi hệ thống đã chạy — nhưng gốc rễ nằm ở bước khám phá.

**Event công khai không ai dùng, event cần thì không có.** Triệu chứng: topic có hàng chục event type nhưng consumer chỉ dùng hai; team khác phải gọi API để biết đơn bị nhà hàng từ chối. Nguyên nhân gốc: event được thiết kế từ schema, không từ câu hỏi của bên phản ứng. Phát hiện: so danh sách event type với consumer thực tế (event catalog, [chương 14](./14-testing-observability.md)). Khắc phục: phiên Process Modelling với team consumer, thêm event có ý định rõ, deprecate event CRUD ([chương 13](./13-event-versioning.md)).

**Ranh giới context vẽ sai, mọi tính năng chạm ba service.** Triệu chứng: gần như mọi user story cần thay đổi đồng bộ ở nhiều service. Nguyên nhân gốc: ranh giới đặt theo danh từ (Order service, Customer service) thay vì theo pivotal event và ngôn ngữ. Phát hiện: tỉ lệ pull request chạm nhiều repository; số event mà một service vừa phát vừa phải nghe lại để tự hoàn thành việc của mình. Khắc phục: Big Picture lại với timeline thật, tìm pivotal event, gộp hoặc cắt lại context.

**Deadline nghiệp vụ không ai cài.** Triệu chứng: đơn treo vì nhà hàng không trả lời, không có gì tự huỷ. Nguyên nhân gốc: hotspot về thời gian được ghi nhưng không trở thành yêu cầu. Phát hiện: rà các hotspot còn mở của phiên gần nhất; metric đơn quá hạn ở một trạng thái. Khắc phục: mô hình hoá deadline thành process manager có timeout ([chương 9](./09-saga-process-manager.md)).

## 3.7 Câu hỏi Senior/Architect

1. Vì sao EventStorming bắt đầu từ event chứ không từ entity? — *Ý chính: domain expert kể bằng sự việc; trục thời gian lộ thứ tự và nhánh; entity kéo về cấu trúc dữ liệu.*
2. Bạn nhận ra ranh giới bounded context trên bức tường bằng những tín hiệu nào? — *Ý chính: pivotal event; đổi người sở hữu sticky; cùng từ khác nghĩa; swimlane.*
3. Policy "khi X thì Y" sẽ thành gì trong code? Khi nào nó cần trạng thái? — *Ý chính: handler trong context vs process manager; deadline, đếm, chờ nhiều event.*
4. Event Modeling khác EventStorming ở điểm nào khiến nó hợp cho giai đoạn triển khai? — *Ý chính: UI và schema trên timeline; slice tự đủ; chia việc song song.*
5. Một team nói "chúng tôi không có thời gian làm workshop, cứ suy event từ database". Bạn đánh giá rủi ro thế nào? — *Ý chính: CRUD events; event là hợp đồng khó đổi; chi phí sửa về sau.*
6. Một hotspot không giải được trong phiên thì xử lý thế nào để nó không biến mất? — *Ý chính: thành câu hỏi có chủ sở hữu; thành yêu cầu hoặc deadline; theo dõi trong backlog.*

## Nguồn tham khảo

- [Brandolini, Leanpub] Alberto Brandolini, *Introducing EventStorming*, Leanpub (đang viết). https://leanpub.com/introducing_eventstorming — truy cập 2026-10-08.
- [EventStorming.com] Trang chính thức EventStorming. https://www.eventstorming.com/ — truy cập 2026-10-08.
- [ThreeDots] ThreeDots Academy, "Process Level Event Storming". https://academy.threedots.tech/knowledge/process-level-event-storming/ — truy cập 2026-10-08.
- [Dymitruk 2019] Adam Dymitruk, "What is Event Modeling?", 23/06/2019. https://eventmodeling.org/posts/what-is-event-modeling/ — truy cập 2026-10-08.
