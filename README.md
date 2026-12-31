# PDF2TeX Offline — Chuyển Đề Thi Toán PDF & Ảnh Sang LaTeX / Word

> **100% Offline · Bảo mật dữ liệu tuyệt đối · Chuẩn GDPT 2018 · Xuất Word OMML & MathType**

**PDF2TeX Offline** là ứng dụng desktop dành riêng cho giáo viên Toán THPT và người biên soạn tài liệu, giúp chuyển đổi đề thi Toán từ file `.pdf` (PDF xuất từ LaTeX/Word, PDF chứa công thức MathType, PDF lỗi font CMap, hoặc PDF scan) và ảnh chụp sang mã nguồn **LaTeX** chuẩn `baitap` và file **Microsoft Word (`.docx`)** chỉnh sửa được — **chạy hoàn toàn cục bộ trên máy tính, không dùng LLM/API trả phí**.

---

## Tải xuống trực tiếp (Tự động cập nhật bản mới nhất)

| Hệ điều hành | Phiên bản | Link tải trực tiếp | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (64-bit)** | Bản mới nhất | [**Tải PDF2TeX-Setup-x64.exe**](https://github.com/hocbaicungcon/pdf2tex-releases/releases/latest/download/PDF2TeX-Setup-x64.exe) | Bộ cài offline 100%, đóng gói sẵn toàn bộ AI OCR, Poppler & Pandoc. |
| **macOS (Apple Silicon M1/M2/M3/M4)** | Bản mới nhất | [**Tải PDF2TeX-macOS-arm64.dmg**](https://github.com/hocbaicungcon/pdf2tex-releases/releases/latest/download/PDF2TeX-macOS-arm64.dmg) | Tối ưu Apple Vision ANE + MPS, kéo thả vào `Applications`. |

> Xem tất cả các phiên bản & ghi chú phát hành tại: [**Releases**](https://github.com/hocbaicungcon/pdf2tex-releases/releases)

---

## Điểm nổi bật của PDF2TeX Offline

### 1. Bảo mật dữ liệu tuyệt đối (100% Offline)
- Toàn bộ quá trình nhận diện chữ tiếng Việt, tách công thức Toán, cắt hình vẽ và phân loại câu hỏi diễn ra **ngay trên máy tính cá nhân**.
- Đề thi thử, đề kiểm tra nội bộ và đáp án **không bao giờ được tải lên đám mây** hay gửi qua máy chủ bên thứ ba.

### 2. Nhận diện chính xác cả Toán lẫn Tiếng Việt
- Xử lý tốt **PDF text**, **PDF lỗi bảng mã CMap**, **PDF chứa công thức MathType**, **PDF scan** và **ảnh chụp màn hình / dán từ Clipboard (`Ctrl+V` / `⌘V`)**.
- Tự động cắt hình vẽ, đồ thị; chuyển bảng số liệu có kẻ ô sang `\begin{tabular}` và bảng biến thiên sang `tkz-tab`.
- **Khoanh vùng PDF trực quan:** Kéo khung trực tiếp trên trang PDF để **OCR lại**, **Cắt hình** (tự cắt viền trắng) hoặc **Nhận diện bảng biến thiên**, kèm tab **Hình vẽ** quản lý thumbnail & đổi nhanh kích thước.

### 3. Chuẩn hóa đề thi theo Chương trình GDPT 2018 & Xem nhanh tức thì
- Phân tách rõ 4 phần thi (`%TN`, `%DS`, `%TLN`, `%TL`), tự chia cột phương án tối ưu (`multicols` 4 cột / 2 cột / 1 cột theo độ rộng thực tế), tự động bắt đáp án từ bảng đáp án hoặc phương án tô màu/gạch chân/in đậm.
- Chuẩn hóa ký hiệu Toán Việt Nam: `\mathrm{C}_n^k`, `\mathrm{A}_n^k`, `\mathrm{P}_n`, `\mathrm{P}(A)`, `\overrightarrow{AB}`, `\frac`, `\limits`, dấu phẩy thập phân `$7{,}35$`.
- Tích hợp mô hình gán **mã ID6 + 5 trường metadata** offline (kèm gợi ý độ tin cậy), chuyển đổi 2 chiều **`baitap` ↔ `ex_test`**, kiểm định lỗi QA theo dòng + nút **Tự động sửa lỗi**, **Xem nhanh KaTeX offline** ngay khi gõ sửa và xem trước PDF bằng `XeLaTeX` (nếu máy có cài MiKTeX / TeX Live / MacTeX).
- **Trộn đề thi nhiều mã đề (`.zip`) & Xử lý hàng loạt (Batch Queue):** Xáo trộn câu hỏi và phương án (tự khóa các phương án phụ thuộc), xuất kèm bảng đáp án `.xlsx`/`.csv`; xếp hàng nhiều file PDF xử lý tuần tự kèm báo cáo CSV.
- **Tùy biến quy tắc cá nhân:** Cấu hình danh sách header/footer cần bỏ, từ điển sửa lỗi OCR và mẫu tiêu đề đề thi.

### 4. Xuất file Word (`.docx`) & Định dạng LMS chuyên nghiệp
Trong **Cấu hình chuyển đổi (⚙) → Công thức toán Word (`.docx`)**, hỗ trợ đầy đủ 4 chế độ công thức:
1. **Word Equation (Mặc định):** Công thức OMML chuẩn Word, mở ra sửa trực tiếp không cần cài thêm phần mềm.
2. **Word Equation cỡ lớn (Giống MathType gốc):** Giãn cỡ tích phân/tổng, giữ cỡ chữ 12pt cho tử số/mẫu số phân số, đặt cận dưới cho `lim`/`min`/`max`.
3. **MathType Toggle-TeX (`$...$`, mặc định):** Giữ `$...$` để dùng lệnh **Toggle TeX** (`Alt + \`) trong MathType.
4. **MathType Toggle-TeX (`$...$`, cỡ lớn `\displaystyle`):** Tự động chuyển sang `\dfrac` và `\displaystyle` để Toggle TeX ra công thức cỡ lớn chuẩn MathType.

Ngoài `.tex`, `.docx` và `.zip`, còn hỗ trợ xuất **Word chuẩn Azota (`.docx`)**, **Excel (`.xlsx`)**, **Moodle Quiz XML (`.xml`)** và **JSON (`.json`)**.

### 5. Cơ chế cập nhật siêu nhanh (Delta Update)
- Khi có phiên bản mới, ứng dụng **tận dụng lại toàn bộ bộ model AI offline (~600 MB), Poppler, Pandoc và runtime đã cài**, chỉ tải gói cập nhật lõi & giao diện (~vài MB) trực tiếp ngay trong app, có hỗ trợ xác thực chữ ký số Ed25519 cho manifest cập nhật.

---

## Hướng dẫn sử dụng nhanh

1. Mở ứng dụng **PDF2TeX Offline**.
2. Kéo thả file `.pdf` / hình ảnh vào cửa sổ (hoặc bấm **Chọn tệp**, hoặc nhấn `Ctrl+V` / `⌘V` để dán ảnh từ Clipboard).
3. Chọn phạm vi trang cần chuyển đổi (hoặc để **Tất cả**), điều chỉnh tùy chọn ở biểu tượng bánh răng (**⚙**), rồi bấm **Chuyển đổi**.
4. Đối chiếu trực tiếp PDF gốc bên trái và mã LaTeX bên phải; bấm **ID6**, **QA**, **Biên dịch** (nếu cần), sau đó bấm **Xuất** để tải `.tex`, `.docx` (Word) hoặc `.zip` (kèm ảnh).

---

## Thông tin bản quyền

- Cho phép dùng thử đầy đủ tính năng trước khi xin cấp bản quyền.
- **Cách kích hoạt:**
  1. Mở app → bấm **Dùng thử** (hoặc **Kích hoạt / Xin cấp bản quyền**) để lấy **ID máy** dạng `XXXX-XXXX-XXXX-XXXX`.
  2. Bấm nút liên hệ trong hộp thoại bản quyền hoặc gửi email kèm **ID máy** tới **hocbaicungcon@gmail.com** để xin cấp mã Serial bản quyền.
  3. Dán mã Serial nhận được vào hộp thoại bản quyền và bấm **Kích hoạt bản quyền** (xác thực hoàn toàn offline).
