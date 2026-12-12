# Câu lệnh mẫu cho Claude Code trên máy PGD

Dán nguyên văn vào ô nhập của Claude Code (đã mở đúng thư mục). Mỗi việc nên mở **phiên mới**.

---

## Lệnh 1 – Điền phần mô tả dự án vào CLAUDE.md (làm 1 lần, sau khi chép CLAUDE.md vào thư mục)

```
Đọc file CLAUDE.md trong thư mục này. Sau đó đọc toàn bộ thư mục (trừ thư mục _backup,
__pycache__, .git, dữ liệu .db chỉ xem cấu trúc bảng, không đọc dữ liệu khách hàng).
Điền đầy đủ các mục có ghi [TỰ ĐIỀN] trong CLAUDE.md: danh sách phần mềm/file, cấu trúc,
trạng thái, lệnh chạy thử. Chỉ ghi điều đã thấy trong file, không suy đoán.
Không sửa file nào khác ngoài CLAUDE.md. Sao lưu CLAUDE.md trước khi ghi.
Xong thì tóm tắt cho tôi những gì đã điền.
```

## Lệnh 2 – Mở đầu mỗi phiên làm việc

```
Đọc CLAUDE.md. Việc hôm nay: <mô tả việc>.
Làm theo quy trình: (1) rà soát hiện trạng liên quan, (2) báo cáo và đề xuất cách làm,
(3) CHỜ TÔI DUYỆT, (4) sao lưu rồi sửa, (5) chạy thử trên bản sao dữ liệu,
(6) báo file đã sửa, chỗ sửa, kết quả chạy thử. Cuối phiên cập nhật mục "Trạng thái" trong CLAUDE.md.
```

## Lệnh 3 – Rà soát hiệu năng phần mềm (thư mục MỚI NEW)

```
Đọc CLAUDE.md. Rà soát hiệu năng phần mềm <tên phần mềm> theo mục 4 của CLAUDE.md:
- Đo thời gian khởi động và thời gian các thao tác chậm nhất (trên bản sao dữ liệu).
- Tìm: truy vấn trong vòng lặp, thiếu chỉ mục, commit từng dòng, đọc Excel không ở chế độ
  read_only, đọc lại file nhiều lần, trang tải toàn bộ dữ liệu.
- Lập bảng: TT | File:dòng | Vấn đề | Ảnh hưởng (ước tính) | Cách sửa | Mức rủi ro.
CHƯA SỬA GÌ. Báo cáo xong chờ tôi chọn mục cần sửa.
```

## Lệnh 4 – Kiểm tra quyết toán (thư mục QUYẾT TOÁN)

```
Đọc CLAUDE.md. Kiểm tra toàn bộ file quyết toán theo mục 2 của CLAUDE.md: tổng cộng,
công thức, khớp giữa các biểu, khớp kỳ trước - kỳ này, định dạng số và ngày.
Lập bảng chênh lệch: Vị trí (file!sheet!ô) | Số đang ghi | Số tính lại | Chênh lệch | Nhận định.
Không sửa file gốc. Ghi kết quả ra file KIEM_TRA_QT_<ngày giờ>.xlsx trong thư mục này.
```

## Lệnh 5 – Kết thúc phiên

```
Cập nhật mục "Trạng thái" trong CLAUDE.md: việc đã xong hôm nay, việc còn dở,
lỗi đã biết, việc tiếp theo. Liệt kê toàn bộ file đã sửa trong phiên và vị trí bản sao lưu.
```

---

## Mẹo tăng hiệu suất làm việc với Claude Code

1. **Một phiên – một việc.** Phiên dài, nhiều việc thì Claude dễ nhầm và chậm. Xong việc thì mở phiên mới;
   CLAUDE.md giúp phiên mới không phải dò lại từ đầu.
2. **Luôn cập nhật CLAUDE.md cuối phiên** (Lệnh 5). Đây là "sổ bàn giao" giữa các phiên.
3. **Giao việc cụ thể**: nêu tên file, tên chức năng, kết quả mong muốn. Tránh "sửa cho tốt hơn".
4. **Duyệt kế hoạch trước khi cho sửa** với việc lớn. Có thể bấm Shift+Tab để chuyển sang chế độ
   lập kế hoạch (plan mode) nếu phiên bản đang dùng có hỗ trợ.
5. **Giảm hỏi quyền lặp lại**: cho phép sẵn các lệnh chỉ đọc (xem file, liệt kê thư mục, chạy
   python kiểm tra) trong cài đặt quyền của dự án; giữ hỏi quyền với lệnh xóa, ghi đè.
6. **Không để dữ liệu thật trong thư mục mã nguồn** nếu được: tách thư mục `data\` riêng,
   và làm thử trên `data_test\` (bản sao).
