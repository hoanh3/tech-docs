# A. Thuật ngữ

Thuật ngữ giữ nguyên tiếng Anh trong toàn bộ tài liệu. Mỗi mục ghi dạng dùng chuẩn, định nghĩa ngắn, chương giải thích kỹ, và khái niệm dễ nhầm.

## Abstract Factory

**Dạng dùng**: Abstract Factory  
**Định nghĩa**: Interface tạo ra một họ object liên quan, đảm bảo chúng đi cùng nhau.  
**Xem**: [Chương 4](./04-object-creation.md)  
**Dễ nhầm với**: Factory Method

## abstraction

**Dạng dùng**: abstraction  
**Định nghĩa**: Một hợp đồng mô tả *cái gì* mà không ràng buộc *thế nào*; trong Java thường là interface hoặc sealed interface.  
**Xem**: [Chương 1](./01-forces-and-indirection.md)  
**Dễ nhầm với**: abstract class (một cơ chế cụ thể để khai báo abstraction, kèm coupling của inheritance)

## Adapter

**Dạng dùng**: Adapter  
**Định nghĩa**: Object chuyển interface có sẵn thành interface mà bên gọi mong đợi.  
**Xem**: [Chương 7](./07-boundaries-adapter-facade-bridge.md)  
**Dễ nhầm với**: Facade (Facade tạo interface mới đơn giản hơn cho một cụm class; Adapter khớp với một interface đã có)

## anemic abstraction

**Dạng dùng**: anemic abstraction ("abstraction thiếu máu")  
**Định nghĩa**: Interface sao chép nguyên danh sách method của class duy nhất implement nó, không giấu quyết định nào.  
**Xem**: [Chương 11](./11-when-patterns-hurt.md)  
**Dễ nhầm với**: interface ở ranh giới module theo DIP (giấu hướng phụ thuộc)

## anti-pattern

**Dạng dùng**: anti-pattern  
**Định nghĩa**: Lời giải lặp lại trông hợp lý nhưng hệ quả xấu hơn lợi ích.  
**Xem**: [Chương 3](./03-dependency-direction.md)  
**Dễ nhầm với**: code smell (dấu hiệu có thể có vấn đề, chưa chắc là lỗi)

## AOP

**Dạng dùng**: AOP (aspect-oriented programming); advice, pointcut giữ nguyên tiếng Anh  
**Định nghĩa**: Cách áp cross-cutting concern (transaction, log, security) lên nhiều method bằng khai báo. Spring AOP hiện thực bằng dynamic proxy.  
**Xem**: [Chương 6](./06-wrapping-behavior.md)  
**Dễ nhầm với**: AspectJ (một hiện thực AOP bằng weaving, không cần proxy)

## axis of change

**Dạng dùng**: "trục thay đổi" (axis of change)  
**Định nghĩa**: Một chiều mà code thực tế thay đổi theo thời gian, độc lập với các chiều khác — ví dụ "loại khách hàng" và "kênh gửi thông báo" là hai trục.  
**Xem**: [Chương 1](./01-forces-and-indirection.md)  
**Dễ nhầm với**: variation point (chỗ trong code nơi trục thay đổi được hiện thực)

## Bridge

**Dạng dùng**: Bridge  
**Định nghĩa**: Tách hai trục thay đổi độc lập thành hai hierarchy nối nhau bằng composition, tránh N×M subclass.  
**Xem**: [Chương 7](./07-boundaries-adapter-facade-bridge.md)  
**Dễ nhầm với**: Strategy (Bridge về cấu trúc là Strategy áp cho cả hierarchy, với hai phía cùng tiến hóa)

## Builder

**Dạng dùng**: Builder  
**Định nghĩa**: Object tích lũy tham số từng bước rồi tạo ra object đích bất biến trong một lần gọi `build()`.  
**Xem**: [Chương 4](./04-object-creation.md)  
**Dễ nhầm với**: fluent interface (phong cách API; Builder là một ứng dụng)

## Chain of Responsibility

**Dạng dùng**: Chain of Responsibility  
**Định nghĩa**: Chuỗi handler, mỗi handler xử lý rồi quyết định có chuyển tiếp cho handler kế tiếp không. Servlet Filter, middleware là dạng phổ biến.  
**Xem**: [Chương 6](./06-wrapping-behavior.md)  
**Dễ nhầm với**: Decorator xếp chồng (decorator luôn forward; handler trong chain có thể dừng chuỗi)

## closure

**Dạng dùng**: closure  
**Định nghĩa**: Function kèm theo các biến nó bắt (capture) từ scope bao quanh. Về bản chất tương đương một object có một method và vài field bất biến.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: lambda (cú pháp; một lambda không bắt biến nào không có trạng thái)

## cohesion

**Dạng dùng**: cohesion  
**Định nghĩa**: Mức độ các phần trong một module cùng phục vụ một mục đích và thay đổi cùng nhau.  
**Xem**: [Chương 1](./01-forces-and-indirection.md)  
**Dễ nhầm với**: kích thước module (module nhỏ vẫn có thể cohesion thấp)

## Command

**Dạng dùng**: Command  
**Định nghĩa**: Biến một yêu cầu/hành động thành object, để có thể xếp hàng, log, retry, undo hoặc gửi đi.  
**Xem**: [Chương 5](./05-varying-behavior.md)  
**Dễ nhầm với**: Strategy (strategy là *cách làm*; command là *việc cần làm* kèm dữ liệu của nó)

## Composite

**Dạng dùng**: Composite  
**Định nghĩa**: Lá và nút nhánh cùng implement một interface, để bên dùng xử lý cả cây như một phần tử.  
**Xem**: [Chương 9](./09-trees-composite-visitor.md)  
**Dễ nhầm với**: composition (kỹ thuật chung; Composite là pattern cụ thể cho cấu trúc cây)

## composition

**Dạng dùng**: composition  
**Định nghĩa**: Một object giữ tham chiếu tới object khác và dùng nó qua interface, thay vì nhận cài đặt qua inheritance.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: delegation (composition kèm việc forward lời gọi — một dạng cụ thể của composition)

## composition root

**Dạng dùng**: composition root  
**Định nghĩa**: Nơi duy nhất trong ứng dụng biết mọi class cụ thể và nối chúng lại (hàm `main`, hoặc cấu hình container).  
**Xem**: [Chương 3](./03-dependency-direction.md)  

## contract test

**Dạng dùng**: contract test  
**Định nghĩa**: Test kiểm tra hợp đồng giữa code của ta và API thật của bên kia (thường chạy với sandbox), đặt ở Adapter.  
**Xem**: [Chương 7](./07-boundaries-adapter-facade-bridge.md)  
**Dễ nhầm với**: unit test với mock (không phát hiện được breaking change của bên kia)

## coupling

**Dạng dùng**: coupling  
**Định nghĩa**: Mức độ một module phải biết về module khác. Đo thực dụng: khi A đổi, B có phải sửa hoặc build lại không.  
**Xem**: [Chương 1](./01-forces-and-indirection.md)  
**Dễ nhầm với**: dependency (một dependency là một đường coupling; coupling là độ mạnh của đường đó)

## Decorator

**Dạng dùng**: Decorator  
**Định nghĩa**: Object cùng interface với object nó bọc, forward lời gọi và thêm hành vi trước/sau. Có thể xếp chồng.  
**Xem**: [Chương 6](./06-wrapping-behavior.md)  
**Dễ nhầm với**: Proxy (cùng cấu trúc; Proxy nhằm kiểm soát truy cập)

## delegation

**Dạng dùng**: delegation  
**Định nghĩa**: Object chuyển tiếp (forward) lời gọi sang object khác nó đang giữ. Kotlin hỗ trợ ở mức cú pháp với `by`.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: composition

## dependency direction

**Dạng dùng**: "hướng phụ thuộc" (dependency direction)  
**Định nghĩa**: Chiều mũi tên "A biết về B" trong code nguồn: import, tham chiếu kiểu. Là thứ quyết định thay đổi lan theo hướng nào.  
**Xem**: [Chương 3](./03-dependency-direction.md)  
**Dễ nhầm với**: luồng điều khiển (runtime A gọi B — có thể ngược với hướng phụ thuộc)

## dependency injection

**Dạng dùng**: dependency injection (DI)  
**Định nghĩa**: Object nhận collaborator từ bên ngoài (qua constructor, setter, field) thay vì tự tạo hoặc tự đi tìm.  
**Xem**: [Chương 3](./03-dependency-direction.md)  
**Dễ nhầm với**: DI container (công cụ tự động hóa DI; DI làm tay vẫn là DI)

## Dependency Inversion Principle

**Dạng dùng**: Dependency Inversion Principle (DIP)  
**Định nghĩa**: Module mức cao và mức thấp cùng phụ thuộc vào abstraction; abstraction không phụ thuộc chi tiết. Abstraction thuộc về phía module mức cao.  
**Xem**: [Chương 3](./03-dependency-direction.md)  
**Dễ nhầm với**: dependency injection (kỹ thuật nối object; DIP là quy tắc về hướng phụ thuộc)

## design pattern

**Dạng dùng**: design pattern; gọi tắt "pattern"  
**Định nghĩa**: Tên gọi cho một lời giải lặp lại cho một vấn đề thiết kế trong một bối cảnh, kèm hệ quả của lời giải đó. Theo GoF gồm bốn yếu tố: name, problem, solution, consequences.  
**Xem**: [Chương 1](./01-forces-and-indirection.md)  
**Dễ nhầm với**: idiom (lời giải gắn với một ngôn ngữ cụ thể, ví dụ holder idiom); architectural pattern (phạm vi toàn hệ thống — ngoài bộ này)

## DI container

**Dạng dùng**: DI container (trong Spring: `ApplicationContext`)  
**Định nghĩa**: Thư viện tự tạo object, nối dependency và quản lý lifecycle/scope theo khai báo.  
**Xem**: [Chương 3](./03-dependency-direction.md)  
**Dễ nhầm với**: Service Locator (khi code ứng dụng tự gọi `getBean`, container bị dùng như locator)

## double dispatch

**Dạng dùng**: double dispatch  
**Định nghĩa**: Chọn cài đặt dựa trên kiểu runtime của *hai* object. Java chỉ có single dispatch, nên Visitor giả lập bằng hai lời gọi dynamic dispatch nối nhau.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: multiple dispatch/multimethods (ngôn ngữ hỗ trợ trực tiếp, ví dụ CLOS)

## dynamic dispatch

**Dạng dùng**: dynamic dispatch  
**Định nghĩa**: Việc chọn cài đặt method nào để chạy dựa trên kiểu runtime của receiver.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: overloading (chọn theo kiểu compile-time của tham số — static dispatch)

## dynamic proxy

**Dạng dùng**: dynamic proxy  
**Định nghĩa**: Proxy sinh lúc runtime thay vì viết tay. Hai cách trong Java: JDK dynamic proxy (`java.lang.reflect.Proxy`, chỉ cho interface) và subclass proxy (CGLIB — sinh class con).  
**Xem**: [Chương 6](./06-wrapping-behavior.md)  
**Dễ nhầm với**: bytecode weaving (AspectJ sửa bytecode của chính class — không có object bọc)

## event bus

**Dạng dùng**: event bus (in-process); trong Spring: `ApplicationEventPublisher`  
**Định nghĩa**: Kênh trung gian trong cùng process: publisher đẩy event, bus chuyển cho mọi listener đăng ký loại event đó.  
**Xem**: [Chương 10](./10-events-observer-mediator.md)  
**Dễ nhầm với**: message broker

## exhaustiveness

**Dạng dùng**: exhaustiveness (switch exhaustive)  
**Định nghĩa**: Yêu cầu compiler: `switch` dùng pattern phải phủ hết mọi case có thể; với sealed type, thêm subtype mới làm switch cũ ngừng compile.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: default branch (phủ hết bằng cách nuốt mọi case — làm mất lợi ích của exhaustiveness)

## expression problem

**Dạng dùng**: expression problem  
**Định nghĩa**: Bài toán của Wadler (1998): thêm được cả case mới lẫn operation mới cho một kiểu dữ liệu mà không sửa/biên dịch lại code cũ, vẫn giữ kiểm tra kiểu tĩnh.  
**Xem**: [Chương 9](./09-trees-composite-visitor.md)  

## Facade

**Dạng dùng**: Facade  
**Định nghĩa**: Một interface đơn giản đặt trước một subsystem phức tạp.  
**Xem**: [Chương 7](./07-boundaries-adapter-facade-bridge.md)  
**Dễ nhầm với**: Mediator; god object (Facade tự phình logic thành god object)

## Factory Method

**Dạng dùng**: Factory Method  
**Định nghĩa**: Pattern GoF: class cha định nghĩa method tạo object, class con override để quyết định tạo loại nào.  
**Xem**: [Chương 4](./04-object-creation.md)  
**Dễ nhầm với**: static factory method; Template Method (Factory Method là Template Method mà bước được override là bước tạo object)

## first-class function

**Dạng dùng**: first-class function  
**Định nghĩa**: Function là một giá trị: truyền được, trả về được, lưu được. Trong Java hiện thực qua lambda + functional interface.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: method reference (một cú pháp tạo ra function value)

## force

**Dạng dùng**: "lực thiết kế" hoặc "lực" (giữ "force" trong ngoặc ở lần đầu)  
**Định nghĩa**: Một yêu cầu hoặc ràng buộc kéo thiết kế về một hướng — ví dụ "phải thêm được cổng thanh toán mới mà không deploy lại module đơn hàng". Pattern là cách cân bằng các lực mâu thuẫn nhau.  
**Xem**: [Chương 1](./01-forces-and-indirection.md)  
**Dễ nhầm với**: requirement (yêu cầu chức năng; lực có thể là yêu cầu phi chức năng hoặc dự đoán thay đổi)

## fragile base class

**Dạng dùng**: fragile base class  
**Định nghĩa**: Sửa cài đặt nội bộ của class cha (dù không đổi signature) làm hỏng class con, vì class con phụ thuộc vào chi tiết đó.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: breaking change của API public

## god object

**Dạng dùng**: god object  
**Định nghĩa**: Một class biết và làm quá nhiều việc; mọi thay đổi đều đi qua nó.  
**Xem**: [Chương 7](./07-boundaries-adapter-facade-bridge.md)  
**Dễ nhầm với**: Facade (Facade mỏng, chỉ chuyển tiếp)

## guarded pattern

**Dạng dùng**: guarded pattern (`case X x when <điều kiện>`)  
**Định nghĩa**: Nhánh switch chỉ khớp khi kiểu đúng và điều kiện đúng; nếu điều kiện sai, switch xét tiếp các nhánh sau. JEP 441.  
**Xem**: [Chương 8](./08-state-and-state-machines.md)  
**Dễ nhầm với**: `if` bên trong nhánh (không chuyển sang nhánh khác khi sai)

## hook method

**Dạng dùng**: hook method  
**Định nghĩa**: Method trong class cha có cài đặt mặc định (thường rỗng) để class con tùy chọn override.  
**Xem**: [Chương 5](./05-varying-behavior.md)  
**Dễ nhầm với**: abstract method (bắt buộc override)

## idempotency key

**Dạng dùng**: idempotency key; idempotency  
**Định nghĩa**: Id gắn với một yêu cầu, để phía nhận nhận ra lần gửi lại và không thực hiện hai lần. Idempotency: xử lý lại cùng một yêu cầu không gây tác dụng hai lần.  
**Xem**: [Chương 4](./04-object-creation.md)  
**Dễ nhầm với**: id của entity (một đơn có thể có nhiều lần thử thanh toán, mỗi lần một key)

## indirection

**Dạng dùng**: indirection  
**Định nghĩa**: Một tầng trung gian giữa bên gọi và bên thực thi (interface, object bọc, lời gọi qua function). Mang lại khả năng thay thế, trả giá bằng độ khó đọc và debug.  
**Xem**: [Chương 1](./01-forces-and-indirection.md)  
**Dễ nhầm với**: abstraction (abstraction là việc giấu chi tiết; indirection là cơ chế, có thể có indirection mà không có abstraction nào tốt)

## information hiding

**Dạng dùng**: information hiding  
**Định nghĩa**: Nguyên tắc của Parnas: mỗi module giấu một quyết định thiết kế dễ thay đổi sau interface của nó.  
**Xem**: [Chương 1](./01-forces-and-indirection.md)  
**Dễ nhầm với**: encapsulation (cơ chế ngôn ngữ như `private`; information hiding là tiêu chí phân rã)

## inheritance

**Dạng dùng**: inheritance  
**Định nghĩa**: Class con nhận cả interface lẫn cài đặt của class cha (implementation inheritance). Khi chỉ nhận interface thì gọi là "implement interface".  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: subtyping (quan hệ thay thế được; có thể có mà không cần inheritance cài đặt)

## inversion of control

**Dạng dùng**: inversion of control (IoC)  
**Định nghĩa**: Framework gọi code của bạn thay vì code của bạn gọi thư viện. DI là một dạng IoC áp dụng cho việc nối dependency; Template Method là một dạng khác.  
**Xem**: [Chương 3](./03-dependency-direction.md)  
**Dễ nhầm với**: DIP

## Iterator

**Dạng dùng**: Iterator; internal iteration / external iteration  
**Định nghĩa**: Tách việc duyệt khỏi cấu trúc dữ liệu. External: bên dùng kéo từng phần tử (`Iterator.next()`); internal: cấu trúc tự duyệt và gọi function của bên dùng (`forEach`).  
**Xem**: [Chương 9](./09-trees-composite-visitor.md)  
**Dễ nhầm với**: Stream (pipeline xử lý lazy, dựa trên internal iteration)

## Mediator

**Dạng dùng**: Mediator  
**Định nghĩa**: Object trung tâm điều phối tương tác giữa nhiều object, để chúng không tham chiếu trực tiếp lẫn nhau (N×N → N×1).  
**Xem**: [Chương 10](./10-events-observer-mediator.md)  
**Dễ nhầm với**: Facade; event bus (mediator có logic điều phối; bus chỉ chuyển sự kiện)

## nominal typing

**Dạng dùng**: nominal typing  
**Định nghĩa**: Kiểu tương thích khi được khai báo rõ quan hệ (`implements`, `extends`). Java là nominal.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: structural typing

## Observer

**Dạng dùng**: Observer; publisher / subscriber (listener)  
**Định nghĩa**: Object (subject) giữ danh sách listener và thông báo cho họ khi có thay đổi; subject không biết listener cụ thể.  
**Xem**: [Chương 10](./10-events-observer-mediator.md)  
**Dễ nhầm với**: pub/sub qua message broker (vượt process, có buffer — ngoài bộ)

## outbox

**Dạng dùng**: outbox (bảng outbox)  
**Định nghĩa**: Bảng trong cùng database nơi lệnh hoặc sự kiện được ghi cùng transaction với thay đổi nghiệp vụ, để worker gửi đi sau khi commit; hoặc cả hai được lưu, hoặc không cái nào.  
**Xem**: [Chương 5](./05-varying-behavior.md)  
**Dễ nhầm với**: message broker (hạ tầng chuyển message; outbox là cách đưa message vào đó mà không mất)

## over-engineering

**Dạng dùng**: over-engineering  
**Định nghĩa**: Indirection hoặc tính linh hoạt được dựng cho một trục thay đổi không tồn tại hoặc chưa xuất hiện.  
**Xem**: [Chương 11](./11-when-patterns-hurt.md)  
**Dễ nhầm với**: thiết kế tốt cho thay đổi đã quan sát được

## pattern matching

**Dạng dùng**: pattern matching  
**Định nghĩa**: Kiểm tra cấu trúc/kiểu của giá trị và bóc tách nó trong một biểu thức (`instanceof` pattern, `switch` pattern, record pattern).  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: design pattern (không liên quan — trùng từ "pattern")

## polymorphism

**Dạng dùng**: polymorphism  
**Định nghĩa**: Một lời gọi trên cùng kiểu khai báo cho ra hành vi khác nhau tùy object thật. Trong tài liệu này mặc định là subtype polymorphism.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: generics (parametric polymorphism — cùng code cho nhiều kiểu)

## port

**Dạng dùng**: port  
**Định nghĩa**: Interface do module mức cao sở hữu, để module khác implement (DIP). Dùng ở chương 10 để gọi trực tiếp mà không import module ngoại vi.  
**Xem**: [Chương 10](./10-events-observer-mediator.md)  
**Dễ nhầm với**: hexagonal architecture (kiến trúc toàn hệ thống — ngoài bộ này)

## Proxy

**Dạng dùng**: Proxy  
**Định nghĩa**: Object đứng thay object thật cùng interface để kiểm soát truy cập: trì hoãn tạo, gọi từ xa, kiểm quyền, thêm cross-cutting concern.  
**Xem**: [Chương 6](./06-wrapping-behavior.md)  
**Dễ nhầm với**: Decorator; Adapter (Adapter đổi interface)

## receiver

**Dạng dùng**: receiver  
**Định nghĩa**: Object mà method được gọi trên nó (`policy` trong `policy.discountCents(order)`); kiểu runtime của nó quyết định dynamic dispatch.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: tham số (chỉ tham gia qua kiểu compile-time)

## record

**Dạng dùng**: record  
**Định nghĩa**: Class dữ liệu bất biến, compiler sinh constructor, accessor, `equals`/`hashCode`/`toString`. JEP 395, GA JDK 16.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: value object (khái niệm thiết kế; record là một cách cài)

## refactoring

**Dạng dùng**: refactoring  
**Định nghĩa**: Thay đổi cấu trúc code mà không đổi hành vi quan sát được, thực hiện bằng các bước nhỏ an toàn.  
**Xem**: [Chương 11](./11-when-patterns-hurt.md)  
**Dễ nhầm với**: rewrite

## scope

**Dạng dùng**: scope (bean scope)  
**Định nghĩa**: Quy tắc container dùng để quyết định bao lâu thì tạo instance mới: singleton (một instance mỗi container), prototype (mỗi lần xin), request…  
**Xem**: [Chương 3](./03-dependency-direction.md)  
**Dễ nhầm với**: Singleton pattern (một instance mỗi classloader, do chính class ép)

## sealed type

**Dạng dùng**: sealed type (sealed interface / sealed class)  
**Định nghĩa**: Kiểu chỉ cho phép một danh sách subtype khai báo trong `permits` (hoặc cùng file), giúp compiler biết tập case là đóng. JEP 409, GA JDK 17.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: final class (cấm hoàn toàn subtype)

## self-invocation

**Dạng dùng**: self-invocation  
**Định nghĩa**: Method gọi method khác trên chính `this`. Với proxy-based AOP, lời gọi này không đi qua proxy nên advice không chạy.  
**Xem**: [Chương 6](./06-wrapping-behavior.md)  
**Dễ nhầm với**: recursion

## self-use

**Dạng dùng**: self-use  
**Định nghĩa**: Method của một class gọi method khác (có thể override) của chính class đó. Là kênh để thay đổi cài đặt của class cha lan xuống class con.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: self-invocation (cùng hiện tượng gọi `this`, nhưng nhìn từ góc proxy — chương 6)

## Service Locator

**Dạng dùng**: Service Locator  
**Định nghĩa**: Object mà code gọi tới để xin dependency lúc runtime. Dependency không hiện trên API public của class dùng nó.  
**Xem**: [Chương 3](./03-dependency-direction.md)  
**Dễ nhầm với**: Abstract Factory (factory có kiểu cụ thể, chỉ tạo được thứ nó khai báo)

## Singleton

**Dạng dùng**: Singleton  
**Định nghĩa**: Pattern GoF: class tự đảm bảo chỉ có một instance và cung cấp điểm truy cập toàn cục tới nó.  
**Xem**: [Chương 4](./04-object-creation.md)  
**Dễ nhầm với**: singleton scope của container

## State

**Dạng dùng**: State (State pattern)  
**Định nghĩa**: Mỗi trạng thái là một object riêng cài hành vi của trạng thái đó; context ủy thác cho state hiện tại và state có thể chuyển context sang state khác.  
**Xem**: [Chương 8](./08-state-and-state-machines.md)  
**Dễ nhầm với**: Strategy

## state machine

**Dạng dùng**: state machine  
**Định nghĩa**: Mô hình gồm tập trạng thái, tập sự kiện và bảng transition (trạng thái hiện tại + sự kiện → trạng thái mới + hành động).  
**Xem**: [Chương 8](./08-state-and-state-machines.md)  
**Dễ nhầm với**: State pattern (một cách cài state machine)

## static dispatch

**Dạng dùng**: static dispatch  
**Định nghĩa**: Việc chọn method lúc compile dựa trên kiểu khai báo; trong Java là overloading, static method, private method.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: dynamic dispatch

## static factory method

**Dạng dùng**: static factory method  
**Định nghĩa**: Method static trả về instance thay cho constructor (`List.of`, `Optional.of`). Có tên, có thể cache, có thể trả subtype. Không phải pattern Factory Method của GoF.  
**Xem**: [Chương 4](./04-object-creation.md)  
**Dễ nhầm với**: Factory Method

## Strategy

**Dạng dùng**: Strategy  
**Định nghĩa**: Đóng gói một thuật toán thay thế được sau một interface; bên dùng được cấu hình với một strategy từ bên ngoài.  
**Xem**: [Chương 5](./05-varying-behavior.md)  
**Dễ nhầm với**: State (state tự chuyển; strategy do bên ngoài chọn và không tự chuyển)

## structural typing

**Dạng dùng**: structural typing  
**Định nghĩa**: Kiểu tương thích khi có đủ member cần thiết, không cần khai báo. TypeScript structural; Go implement interface ngầm theo method set.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: duck typing (kiểm tra lúc runtime, không có kiểm tra tĩnh)

## sum type

**Dạng dùng**: sum type  
**Định nghĩa**: Kiểu có giá trị thuộc đúng một trong một tập case đóng, đã biết. Java biểu diễn bằng sealed interface + các record permitted.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  
**Dễ nhầm với**: enum (sum type mà mỗi case không mang dữ liệu riêng theo từng instance)

## Template Method

**Dạng dùng**: Template Method  
**Định nghĩa**: Class cha cố định khung thuật toán, class con override các bước (hook method).  
**Xem**: [Chương 5](./05-varying-behavior.md)  
**Dễ nhầm với**: Spring `*Template` class (như `JdbcTemplate` — thực chất dùng callback, gần Strategy hơn)

## transition

**Dạng dùng**: transition  
**Định nghĩa**: Một bước chuyển từ trạng thái này sang trạng thái khác do một sự kiện, có thể kèm guard và action.  
**Xem**: [Chương 8](./08-state-and-state-machines.md)  

## Visitor

**Dạng dùng**: Visitor  
**Định nghĩa**: Tách operation khỏi cấu trúc object: mỗi operation là một visitor, element gọi lại `visitor.visit(this)` để chọn đúng method theo kiểu của cả hai.  
**Xem**: [Chương 9](./09-trees-composite-visitor.md)  
**Dễ nhầm với**: Iterator (duyệt; Visitor là phép toán)

## vtable

**Dạng dùng**: vtable  
**Định nghĩa**: Mô hình khái niệm của dynamic dispatch: mỗi class có một bảng con trỏ tới cài đặt method; lời gọi đi qua bảng của kiểu runtime. Dùng như mô hình để hiểu, không mô tả chính xác JIT.  
**Xem**: [Chương 2](./02-language-mechanisms.md)  

## YAGNI

**Dạng dùng**: YAGNI ("You Aren't Gonna Need It")  
**Định nghĩa**: Nguyên tắc XP: không dựng tính năng dựa trên nhu cầu tưởng tượng. Không phản đối các practice giữ cho code dễ thay đổi (refactoring, test).  
**Xem**: [Chương 11](./11-when-patterns-hurt.md)  
**Dễ nhầm với**: "không thiết kế gì cả"
