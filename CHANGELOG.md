# Lịch sử phiên bản PDF2TeX Offline

## v1.1
- Bổ sung 4 chế độ xuất công thức toán Word (`.docx`): Word Equation mặc định, Word Equation cỡ lớn giống MathType gốc, MathType Toggle-TeX (`$...$`), và MathType Toggle-TeX cỡ lớn (`\displaystyle`).
- Thêm cơ chế cập nhật nhanh (Delta Update): tái sử dụng toàn bộ model AI offline và thư viện đã cài, chỉ tải phần mã & giao diện thay đổi.
- Hiển thị trạng thái bản quyền & số ngày dùng thử ngay trên màn hình chính.
- Sửa lỗi hiển thị ngắt dòng ở hộp thông báo bảo mật dữ liệu.

## v1.0.1
- Thêm nút liên hệ xin cấp bản quyền (200k) gửi email trực tiếp tới `hocbaicungcon@gmail.com` kèm sẵn ID máy.
- Sửa lỗi cache tài nguyên tĩnh trên WKWebView (macOS).
- Đóng gói bảo vệ mã nguồn (Cython + UPX) cho bản thương mại Windows & macOS.

## v1.0.0
- Phát hành bản thương mại đầu tiên cho Windows 10/11 (x64) và macOS Apple Silicon (arm64).
- Hỗ trợ chuyển PDF/ảnh sang LaTeX GDPT 2018 & Word (`.docx`), gán mã ID6 offline, kiểm định QA và xem trước `XeLaTeX`.
