# Lịch sử phiên bản PDF2TeX Offline

## v1.6
- **Xem nhanh tức thì (KaTeX offline):** Hiển thị trực tiếp công thức Toán, đáp án, bảng số liệu và hình cắt ngay khi chỉnh sửa mà không cần cài TeX.
- **Khoanh vùng PDF trực quan & Thư viện hình vẽ:** Kéo khung ngay trên trang PDF để OCR lại, cắt hình (tự cắt viền trắng) hoặc nhận diện bảng biến thiên sang `tkz-tab`; quản lý thumbnail, đổi nhanh `width` và dọn ảnh rác.
- **Tự động nhận diện đáp án:** Bắt đáp án từ bảng đáp án cuối đề hoặc phương án tô màu, gạch chân, in đậm trong PDF gốc.
- **Chuyển đổi `baitap` ↔ `ex_test` & Gợi ý ID6 nâng cao:** Chuyển 2 chiều tức thì giữa `baitap` và gói `ex_test`, kèm gợi ý đổi mã ID6 kèm độ tin cậy.
- **Trộn đề thi nhiều mã đề (`.zip`):** Xáo trộn câu hỏi theo phần và phương án A–D (tự khóa các câu *"Cả A và B"*, *"Tất cả đều đúng"*...), xuất kèm bảng đáp án `.xlsx`/`.csv`.
- **Mở rộng xuất LMS & Xử lý hàng loạt (Batch Queue):** Xuất thêm Word chuẩn Azota (`.docx`), Excel (`.xlsx`), Moodle Quiz XML (`.xml`), JSON (`.json`); xếp hàng xử lý tuần tự nhiều file PDF kèm gói `.zip` tổng hợp & báo cáo CSV.
- **Quy tắc cá nhân & Bảo mật cập nhật:** Tùy biến header/footer bỏ qua, từ điển sửa lỗi OCR, mẫu tiêu đề; bổ sung xác thực chữ ký số Ed25519 cho manifest cập nhật delta.
- **Giao diện & Icon mới:** Làm mới biểu tượng ứng dụng cho macOS/Windows và gỡ bỏ hoàn toàn thông tin giá khỏi hộp thoại xin cấp bản quyền.

## v1.1
- Bổ sung 4 chế độ xuất công thức toán Word (`.docx`): Word Equation mặc định, Word Equation cỡ lớn giống MathType gốc, MathType Toggle-TeX (`$...$`), và MathType Toggle-TeX cỡ lớn (`\displaystyle`).
- Thêm cơ chế cập nhật nhanh (Delta Update): tái sử dụng toàn bộ model AI offline và thư viện đã cài, chỉ tải phần mã & giao diện thay đổi.
- Hiển thị trạng thái bản quyền & số ngày dùng thử ngay trên màn hình chính.
- Sửa lỗi hiển thị ngắt dòng ở hộp thông báo bảo mật dữ liệu.

## v1.0.1
- Thêm nút liên hệ xin cấp bản quyền gửi email trực tiếp tới `hocbaicungcon@gmail.com` kèm sẵn ID máy.
- Sửa lỗi cache tài nguyên tĩnh trên WKWebView (macOS).
- Đóng gói bảo vệ mã nguồn (Cython + UPX) cho bản thương mại Windows & macOS.

## v1.0.0
- Phát hành bản thương mại đầu tiên cho Windows 10/11 (x64) và macOS Apple Silicon (arm64).
- Hỗ trợ chuyển PDF/ảnh sang LaTeX GDPT 2018 & Word (`.docx`), gán mã ID6 offline, kiểm định QA và xem trước `XeLaTeX`.
