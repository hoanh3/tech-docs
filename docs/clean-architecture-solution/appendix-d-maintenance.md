---
title: "Phụ lục D — Ghi chú bảo trì"
status: final
updated: 2026-10-11
---

# Phụ lục D. Ghi chú bảo trì

Phụ lục này dành cho người cập nhật bộ tài liệu. Nó trả lời câu hỏi: phần nào nhiều khả năng đã lỗi thời, và phần nào chưa từng được xác minh chắc chắn. Trạng thái làm việc (plan, glossary, claim ledger, research note) nằm trong thư mục `.techdoc/` và cần được giữ lại.

## Nội dung dễ lỗi thời nhất

| Nội dung | Ở đâu | Vì sao lỗi thời | Kiểm tra lại khi |
|---|---|---|---|
| Phiên bản Spring Boot 4.1 / Framework 7.0 / Hibernate 7.4 | 6.2.2, 0.4 | Release theo chu kỳ vài tháng | Mỗi major/minor của Spring Boot |
| Package của test slice (`@WebMvcTest`, `@DataJpaTest`), `@MockitoBean` | 1.6, 8.2.5, 8.3 | Boot 4 đã dời package một lần | Mỗi major của Spring Boot |
| Spring Modulith 2.1 API (`verify`, `@ApplicationModule`, registry) | 8.2.4, 11.2.5 | Dự án còn trẻ, API tiến hóa nhanh | Mỗi minor của Spring Modulith |
| ArchUnit 1.5 API (`onionArchitecture`, `withOptionalLayers`, `ArchitectureMetrics`) | 2.3, 8.2.3, 8.3 | API ổn định nhưng có bổ sung | Mỗi minor của ArchUnit |
| MapStruct 1.6.3 stable, 1.7 beta | 6.2.5 | 1.7 sẽ thành stable | Khi 1.7 GA |
| Mặc định rollback của `@Transactional`, `rollbackOn` | 7.2.3 | Có thể đổi mặc định ở major sau | Mỗi major của Spring Framework |
| jMolecules (không nêu phiên bản) | 8.2.4 | Nguồn mâu thuẫn về phiên bản hiện hành | Trước khi thêm ví dụ code dùng jMolecules |
| Template .NET (Jason Taylor .NET 10; Ardalis) | 3.2.8 | Theo chu kỳ .NET | Mỗi bản .NET LTS |
| Packwerk của Shopify | 9.2.3 | Release cuối kiểm tra được là 2024 | Khi nhắc lại như công cụ đang dùng |

## Claim chưa xác minh (đã viết kèm rào đón)

| Claim | Ở đâu | Cách viết hiện tại |
|---|---|---|
| Nguồn gốc component principles trên *C++ Report* và mốc năm | 2.2.4 | "thường được dẫn là…, chưa được xác minh" |
| Bài "OO Design Quality Metrics" năm 1994 | Không dùng trong chương | Đã bỏ, chỉ giữ công thức có nguồn |
| "Khó thay đổi" là lời Johnson hay diễn giải của Fowler | 1.1 | Ghi là diễn giải của Fowler |
| Định nghĩa lại port/adapter/configurator trong *Hexagonal Architecture Explained* | 3.2.2 | Chỉ nêu sự tồn tại của khái niệm configurator, không trình bày nội dung |
| Năm của screencast FC/IS | 3.2.7, 3.4 | Chỉ nêu talk "Boundaries" (SCNA 2012) |
| Phân chia context map pattern theo năm (2003 so với 2015) | 10.2.3 | Không gán năm cho từng pattern |
| Nguồn gốc sớm nhất của "persistence ignorance" | 5.2.6 | "nguồn gốc sớm nhất chưa được xác minh" |
| Cognitive load trong *Team Topologies* | 10.2.5 | Ghi rõ là tóm theo hiểu biết chung, chưa đối chiếu nguyên văn |
| Danh sách đầy đủ 9 đặc tính ISO/IEC 25010:2023 | 13.2.1 | Chỉ nêu "Interaction capability" thay "Usability" |
| Năm bài gốc và năm đổi tên Strangler Fig; năm ra đời Branch by Abstraction; năm ATAM | 14.2.4, 14.2.5, 13.2.6 | Không nêu năm |
| Nội dung chương sách *Clean Architecture* đọc qua bản dịch/tóm tắt (ch.1, 15, 18, 19, 20, 24, 27, 34) | 1, 4, 9, 13, 8 | Diễn giải, không trích nguyên văn |

## Chủ đề cố ý loại khỏi phạm vi

- **Kiến trúc frontend/mobile**: ràng buộc khác (UI state, vòng đời nền tảng); cần một bộ riêng.
- **DDD tactical (thiết kế aggregate)**: đủ lớn để thành một bộ riêng; chương 5 chỉ dùng ở mức tối thiểu.
- **Triển khai event sourcing/CQRS**: chương 12 xếp chúng là lựa chọn đắt; hướng dẫn hiện thực sẽ làm lệch trọng tâm.
- **Hạ tầng microservices**: không ảnh hưởng hướng phụ thuộc, là chủ đề vận hành.
- **Vai trò Solution Architect ngoài kỹ thuật**: nằm ngoài định nghĩa "solution architecture" đã chốt ở plan.

## Khi mở rộng bộ tài liệu

- Đọc `.techdoc/plan.md` (mục phán quyết scope) trước khi thêm chương, để không chồng lấn.
- Thuật ngữ mới thêm vào `.techdoc/glossary.md` trước khi dùng; sinh lại phụ lục A từ glossary.
- Mỗi sự kiện bên ngoài mới (phiên bản, API, năm) thêm vào `.techdoc/claims.md` kèm nguồn.
- Chạy `python .claude/scripts/check_consistency.py docs/clean-architecture-solution --strict` trước khi phát hành.
- Ứng viên cho lần mở rộng: chương về observability ở tầng kiến trúc (tracing qua boundary), chương riêng về chiến lược test xuyên service.
