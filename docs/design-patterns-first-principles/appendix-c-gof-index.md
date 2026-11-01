# C. Bảng tra 23 pattern GoF

Mỗi pattern một dòng: vấn đề nó giải quyết, và chương phân tích nó. Bốn pattern không được phân tích sâu có lý do một dòng.

| Pattern | Nhóm GoF | Vấn đề | Ở đâu |
|---|---|---|---|
| Abstract Factory | Creational | Tạo một họ object phải đi cùng nhau | [4.2.3](./04-object-creation.md) |
| Builder | Creational | Dựng object nhiều tham số, có ràng buộc chéo | [4.2.4](./04-object-creation.md) |
| Factory Method | Creational | Để subclass quyết định tạo loại nào | [4.2.2](./04-object-creation.md) |
| Prototype | Creational | Tạo object bằng cách clone một object mẫu | Không đi sâu: trong Java, `clone()` có nhiều bẫy, còn copy constructor hoặc record đủ cho phần lớn nhu cầu |
| Singleton | Creational | Một instance, truy cập toàn cục | [4.2.5](./04-object-creation.md) |
| Adapter | Structural | Khớp interface có sẵn với interface bên dùng cần | [7.2.1](./07-boundaries-adapter-facade-bridge.md) |
| Bridge | Structural | Hai trục thay đổi độc lập, tránh N×M subclass | [7.2.4](./07-boundaries-adapter-facade-bridge.md) |
| Composite | Structural | Xử lý lá và nhánh của cây như nhau | [9.2.1](./09-trees-composite-visitor.md) |
| Decorator | Structural | Thêm hành vi quanh object, xếp chồng được | [6.2.1](./06-wrapping-behavior.md) |
| Facade | Structural | Interface đơn giản trước subsystem phức tạp | [7.2.3](./07-boundaries-adapter-facade-bridge.md) |
| Flyweight | Structural | Chia sẻ object để tiết kiệm bộ nhớ | Không đi sâu: là tối ưu bộ nhớ, hiếm khi là quyết định thiết kế trong backend nghiệp vụ |
| Proxy | Structural | Kiểm soát truy cập tới object thật | [6.2.2](./06-wrapping-behavior.md) |
| Chain of Responsibility | Behavioral | Chuỗi handler có quyền dừng | [6.2.5](./06-wrapping-behavior.md) |
| Command | Behavioral | Hành động thành dữ liệu: xếp hàng, lưu, retry | [5.2.5](./05-varying-behavior.md) |
| Interpreter | Behavioral | Biểu diễn và đánh giá một ngôn ngữ nhỏ | Không đi sâu: cây điều kiện ở 9.3 là dạng gần nhất; ngôn ngữ thật nên dùng parser generator |
| Iterator | Behavioral | Tách việc duyệt khỏi cấu trúc | [9.2.5](./09-trees-composite-visitor.md) |
| Mediator | Behavioral | Gom tương tác N×N về một chỗ điều phối | [10.2.3](./10-events-observer-mediator.md) |
| Memento | Behavioral | Chụp và khôi phục trạng thái (undo) | Không đi sâu: chủ yếu cho ứng dụng có undo; backend thường dùng bản ghi lịch sử trong database |
| Observer | Behavioral | Thông báo nhiều bên mà không biết họ | [10.2.1](./10-events-observer-mediator.md) |
| State | Behavioral | Hành vi phụ thuộc trạng thái, có transition | [8.2.1](./08-state-and-state-machines.md) |
| Strategy | Behavioral | Thay thuật toán từ bên ngoài | [5.2.1](./05-varying-behavior.md) |
| Template Method | Behavioral | Khung cố định, bước thay đổi trong subclass | [5.2.2](./05-varying-behavior.md) |
| Visitor | Behavioral | Thêm operation mà không sửa class của element | [9.2.3](./09-trees-composite-visitor.md) |
