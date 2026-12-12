# CLAUDE.md – Thư mục MỚI NEW (phần mềm nội bộ PGD NHCSXH Đức Trọng)

> Cách dùng: chép file này vào `C:\Users\USER1\Desktop\MỚI NEW\`, đổi tên thành `CLAUDE.md`.
> Claude Code tự đọc file này mỗi khi mở phiên trong thư mục. Phần [TỰ ĐIỀN] do Claude Code
> điền sau khi đọc mã nguồn (xem file `CAU_LENH_MAU.md`, Lệnh 1).

## 1. Người dùng và bối cảnh

- Người dùng: Thủ quỹ kiêm Thủ kho tiền, Phòng giao dịch NHCSXH Đức Trọng, NHCSXH tỉnh Lâm Đồng.
  Làm kế toán - ngân quỹ, kho quỹ, tín dụng chính sách, văn thư - lưu trữ, tiền lương, mua sắm.
- Luôn trả lời bằng tiếng Việt. Ưu tiên CHÍNH XÁC hơn nhanh.
- Không tự bịa số liệu, điều khoản, số hiệu văn bản. Chưa chắc thì nói rõ là chưa chắc.

## 2. Quy tắc bắt buộc khi sửa phần mềm

1. **Sao lưu trước khi sửa**: chép file/thư mục sắp sửa sang `_backup\<tên>_YYYYMMDD_HHMMSS`.
   Cơ sở dữ liệu `.db/.sqlite` và file `.xlsm` luôn sao lưu riêng trước mọi thay đổi.
2. **Giữ nguyên dữ liệu và macro đang chạy.** Không xóa bảng, cột, không đổi tên trường CSDL khi
   chưa có kịch bản chuyển đổi dữ liệu (migration) và chưa được người dùng duyệt.
3. **Không làm hỏng phần mềm khác trong Cổng phần mềm PGD**: không đổi cổng (port) đang dùng,
   không sửa file dùng chung khi chưa liệt kê ảnh hưởng.
4. **Chạy thử trên BẢN SAO dữ liệu**, không chạy thử trên dữ liệu thật.
5. **Báo cáo sau khi sửa**: liệt kê từng file đã sửa, chỗ sửa (hàm/dòng), lý do, kết quả chạy thử.
6. Việc lớn (nhiều file, đổi cấu trúc CSDL): **trình bày kế hoạch trước, chờ duyệt rồi mới làm.**

## 3. Chuẩn kỹ thuật

- Python + Flask + SQLite; openpyxl cho Excel; Excel VBA (`.xlsm`).
- Chạy hoàn toàn không cần Internet, chỉ trên máy PGD tại `127.0.0.1`. Không gọi dịch vụ ngoài,
  không dùng CDN (CSS/JS phải để sẵn trong thư mục `static`).
- Khởi động bằng file `.bat` bấm đúp. Tên file, tên thư mục mới: **không dấu, không khoảng trắng**.
- Số liệu kiểu Việt Nam: dấu chấm ngăn hàng nghìn (1.234.567), dấu phẩy thập phân, ngày `dd/mm/yyyy`.
- File Word/Excel/PDF xuất ra phải **khớp 100% với mẫu**: bố cục, font, cỡ chữ, lề, kẻ bảng, độ rộng
  cột, ô gộp, công thức, khổ giấy. Đọc mẫu trước, đối chiếu sau khi xuất.
- Văn bản hành chính: thể thức theo Quyết định số 4888/QĐ-NHCS ngày 30/10/2026; tiêu đề
  "NHCSXH TỈNH LÂM ĐỒNG / PHÒNG GIAO DỊCH NHCSXH ĐỨC TRỌNG"; địa danh "Đức Trọng"; ký hiệu có "PGD".

## 4. Hiệu năng – kiểm tra mỗi khi thêm chức năng

- SQLite: bật `PRAGMA journal_mode=WAL;` và `PRAGMA foreign_keys=ON;` khi mở kết nối;
  tạo chỉ mục (INDEX) cho cột dùng trong WHERE/JOIN/ORDER BY thường xuyên (mã KH, ngày, mã tổ, mã xã).
- Không truy vấn trong vòng lặp (lỗi N+1): gom thành 1 truy vấn JOIN hoặc `WHERE ... IN (...)`.
- Ghi nhiều dòng: dùng `executemany` trong 1 giao dịch (transaction), không commit từng dòng.
- openpyxl: đọc file lớn bằng `load_workbook(..., read_only=True, data_only=True)`;
  ghi file lớn dùng `write_only=True` khi không cần giữ định dạng mẫu.
  Khi phải giữ định dạng mẫu: mở mẫu 1 lần, ghi dữ liệu, lưu 1 lần.
- Không đọc lại cả file Excel/CSDL mỗi lần bấm nút: lưu kết quả tra cứu tạm (cache) nếu dữ liệu không đổi.
- Trang danh sách dài: phân trang hoặc lọc phía máy chủ, không tải hết lên trình duyệt.
- Đo trước – sửa sau: ghi lại thời gian chạy trước và sau khi tối ưu, báo cáo con số cụ thể.

## 5. Mô tả dự án [TỰ ĐIỀN – Claude Code điền sau khi đọc mã]

### 5.1. Danh sách phần mềm trong thư mục
| Thư mục con | Tên phần mềm | Chức năng chính | File chạy (.bat) | Cổng | CSDL |
|---|---|---|---|---|---|
| | | | | | |

### 5.2. Cấu trúc từng phần mềm
<!-- file chính, các module, bảng CSDL chính, mẫu biểu xuất ra -->

### 5.3. Trạng thái
- Đã xong:
- Đang làm dở:
- Lỗi đã biết:
- Việc tiếp theo:

### 5.4. Lệnh chạy thử
<!-- cách chạy, cách tạo bản sao dữ liệu để thử -->
