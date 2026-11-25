# CR04–CR07 · Giai đoạn B (nhánh `cr04-07-golive`, 25/11/2026)

Nền: nhánh `cr03-ke-hoach` (`cc83385`). Phạm vi theo phê duyệt Giai đoạn B: 5 P0 + 15 P1. Quyết định áp dụng: QĐ-1 → QĐ-4.

Không đổi: Phân tích nhu cầu (CR02), không đối trừ PO (CR01), công thức Tồn / Cần đặt / NVL, nghiệp vụ ERP.

## Nhóm 1 · P0

| Mục | Nội dung | File |
|---|---|---|
| P0-01 · QĐ-2 | **Chốt nhận thiếu đơn mua NVL** (`/api/nvl/ds-op` `chot-thieu`). Chỉ quản lý sản xuất phụ trách mọi mã của đơn mua (hoặc Admin) được chốt, bắt buộc ghi lý do. Server ghi người, giờ, lý do và số đặt / thực nhận / thiếu của từng dòng vào `shortClose`, rồi đưa đơn về `da-nhan`, phần thiếu thôi tính đang về. Không tăng tồn, không tự xác nhận KHTL, không tự tạo đơn mua bổ sung. Bị chặn khi còn hàng NCC giao chưa kiểm nhận, và chặn chốt trùng (409). Giao diện: khung "Chốt nhận thiếu…" (quản lý), nút "Báo NCC giao thiếu…" (nhân viên, mở form vướng mắc có sẵn nội dung), ô / chip / lọc "Giao thiếu" | server.ps1, nvl-trang.js |
| P0-02 · QĐ-1 | **Hẹn gốc và lịch sử đổi hẹn.** `dueFirst` được ghi khi nhập ngày hẹn lần đầu; đơn thêu / phôi ghi lúc chốt. Đổi hẹn phải ghi lý do, lưu vào `dueLog`. Server chặn sửa / xoá hẹn gốc, sửa / xoá lịch sử, và đổi hẹn mà không có dòng lịch sử kèm lý do (`DueErrors`). Đơn cũ không tự tạo hẹn gốc. KPI tính đúng hạn theo hẹn gốc; số theo hẹn hiện hành chỉ để so sánh | don-hang.html, don.js, ke-hoach.html, kpi.html, server.ps1 |
| QĐ-3 | **Không dùng tài khoản Kho.** Việc trước đây của Kho chuyển sang người sản xuất, ánh xạ ở bảng bên dưới. Tạo / sửa tài khoản chỉ còn vai trò Nhân viên sản xuất / Admin; tài khoản Kho cũ, nếu có, giữ quyền như trước | server.ps1 (`IsQlsx`, `BuyRecvOk`), khung.js (`isQlsx`), nvl-trang.js, tai-khoan.html, nvl.html |
| P0-03 | Danh sách 38 dòng NVL chưa khai báo tồn + script nhập có kiểm tra. Mặc định chạy thử; ô để trống giữ nguyên "chưa khai báo"; ghi sổ tồn có lý do | (ngoài repo) P0-03-*.csv / .ps1 |
| P0-04 | Gói rollback = code V5.4 của bản chính, vá 3 chỗ đọc xưởng trống (don.js, ke-hoach.html, nvl-trang.js). **Không xoá KHTL** | (ngoài repo) goi-rollback |
| P0-05 | Diễn tập sao lưu → nâng cấp → rollback → khôi phục trên bản sao dữ liệu thật | (kiểm thử) |

### Ánh xạ quyền Kho (QĐ-3)

| Việc (trước: Kho / Admin) | Sau |
|---|---|
| Ghi NCC giao, kiểm nhận đạt / lỗi đơn mua (nhập kho), kg thực cân | Nhân viên thực thi đơn mua (đã tiếp nhận) **hoặc** quản lý sản xuất phụ trách mọi mã của đơn mua |
| Xuất NVL theo phiếu khi gửi xưởng | Quản lý sản xuất phụ trách mã **hoặc** nhân viên thực thi đơn (đã tiếp nhận). Trước đây server chặn nhân viên thực thi |
| Xác nhận xưởng đã nhận NVL (theo phiếu xuất) | Nhân viên thực thi gửi đề nghị kèm bằng chứng; **quản lý sản xuất phụ trách mã** ghi xác nhận / từ chối (giữ 2 người kiểm) |
| Điều chỉnh tồn (kiểm kê), xử lý báo sai lệch, nhận NVL xưởng trả, xác nhận dư dùng được | Quản lý sản xuất (Admin hoặc nhân viên phụ trách ≥ 1 mã). Nhân viên khác vẫn chỉ "Báo sai lệch" |
| Nhận hàng đơn mua kiểu cũ (trước V5.3) | Giữ như cũ (Admin) |

## Nhóm 2 · P1

| Mục | Nội dung | File |
|---|---|---|
| P1-01 | Tổng quan nhân viên: ô "Chờ tạo PO" (chưa nhập mã PO nào) | tong-quan.html |
| P1-02 | Quản lý đơn: "Sẵn sàng · chờ gửi xưởng" là đơn chưa gửi; "Đang sản xuất" là đơn đã gửi xưởng hoặc đang giao. 2 ô không còn đếm trùng (`Don.waitSend`, `Don.running`) | theo-doi.html, don.js |
| P1-03 | Nhãn "Đã duyệt · chờ gửi xưởng" thay cho "Đang sản xuất" khi chưa gửi. Chỉ đổi chữ (`Don.phaseText`), mã trạng thái giữ nguyên | don.js, theo-doi.html, don-hang.html, tong-quan.html |
| P1-04 | Danh sách đơn tách cột "Sản phẩm · loại hình · xưởng · số lượng" và cột "Người thực thi". Tiến trình gộp dưới trạng thái để vẫn vừa màn 1366 | theo-doi.html |
| P1-05 | Tồn kho NVL: thêm cột "Đang về" (không cộng vào khả dụng) và "Kế hoạch / đơn liên quan" ở cả 2 chế độ xem | nvl-trang.js |
| P1-06 → P1-11 | Trang Báo cáo & giám sát, 3 mục: Sản xuất & xưởng · Nhu cầu & kế hoạch (số hiện tại) · NVL (theo đơn vị riêng). Lọc theo khoảng ngày, xưởng, loại hình, người. Mọi ô / dòng mở danh sách nguồn. Ghi rõ cách tính, mẫu số, giới hạn dữ liệu và bên chịu thời gian từng bước | kpi.html, khung.js (tên menu) |
| P1-12 → P1-15 | Tổng quan quản lý: ô KHTL đủ ĐK / KHTL thiếu NVL chưa có đơn mua (cùng quy tắc `khtlRd`, qua `Don.khtlState`), ô Chờ gửi xưởng, ô Đang sản xuất, nhóm Đơn mua NVL (cùng trạng thái tab Đang mua, qua `Don.buyStage`), Lịch hàng về Thành phẩm / NVL × 4 nhóm thời gian. Kế hoạch tương lai nhận `?kf=` để mở đúng lọc | tong-quan.html, don.js, ke-hoach.html |

## Kiểm thử

Xem báo cáo Giai đoạn B / C (ngoài repo).
