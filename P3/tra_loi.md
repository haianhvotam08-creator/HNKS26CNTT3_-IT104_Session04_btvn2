# Trả lời bài P3: Ba bản trang lịch chiếu của câu lạc bộ Rạp Nhỏ Tầng Hai

## 1 & 2. Bảng tổng hợp dự đoán, kết quả và kiểm tra


| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | 0 vùng (tất cả `div` đều có vai trò `generic`) | 0 lỗi, 0 cảnh báo | Giống hệt bản B |
| B | 5 vùng (`banner`, `navigation`, `main`, `complementary`, `contentinfo`) | 5 vùng: `<header>` (`banner`), `<nav>` (`navigation`), `<main>` (`main`), `<aside>` (`complementary`), `<footer>` (`contentinfo`). Lưu ý: `<article>` có vai trò `article` (không phải vùng landmark); 2 thẻ `<section>` không có tên trợ năng nên có vai trò `generic`. | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng (`banner`, `navigation`, `main`) | 3 vùng: `<header>` (`banner`), `<nav>` (`navigation`), `<main>` (`main`). `<aside>` (nằm trong `<article>`, không có tên trợ năng) và `<footer>` (nằm trong `<main>`) đều bị hạ xuống `generic`. | 0 lỗi, 0 cảnh báo | Giống hệt bản B |

---

## 3. Giải thích

### Vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ?
Trong đặc tả **HTML-AAM** (HTML Accessibility API Mappings) mà Chrome sử dụng để dựng cây trợ năng, một số thẻ ngữ nghĩa chỉ tự động ánh xạ thành vùng landmark khi đặt đúng ngữ cảnh phân cấp (thường là con trực tiếp của `<body>`, không bị lồng bên trong các thẻ phân đoạn nội dung hoặc `<main>`):
- **`<footer>`**: Chỉ mang vai trò `contentinfo` khi **không** nằm bên trong `<article>`, `<aside>`, `<main>`, `<nav>`, hoặc `<section>`. Ở bản C, `<footer>` bị đặt bên trong `<main>` nên mất vai trò `contentinfo` và trở thành `generic`.
- **`<aside>`**: Khi nằm trong một thẻ phân đoạn nội dung như `<article>` (ở bản C, `<aside>` nằm trong `<article>`) và không được gắn tên trợ năng (`aria-label` hoặc `aria-labelledby`), vai trò của nó bị hạ xuống `generic` thay vì `complementary`, nhằm tránh các khối phụ nhỏ bên trong bài viết làm nhiễu danh sách vùng chính của trang.

Do đó, dù bản B và bản C dùng cùng tập thẻ HTML, bản C chỉ tạo ra **3 vùng** (`banner`, `navigation`, `main`) thay vì **5 vùng** như bản B.

### Vì sao trình kiểm W3C không giúp chọn?
- Trình kiểm W3C (Nu HTML Checker) chỉ kiểm tra **tính hợp lệ về cú pháp và mô hình nội dung HTML** (ví dụ: thẻ đóng mở đúng, `<footer>` hợp lệ bên trong `<main>`, `<aside>` hợp lệ bên trong `<article>`, `<div>` dùng thoải mái ở bản A).
- Cả ba bản A, B, C đều **hợp lệ hoàn toàn (0 lỗi, 0 cảnh báo)** theo chuẩn cú pháp HTML5.
- Trình kiểm W3C không đánh giá **cấu trúc cây trợ năng (accessibility landmarks)** hay trải nghiệm điều hướng theo vùng của người dùng trình đọc màn hình, nên không thể chỉ ra bản nào tốt hơn cho thành viên dùng trình đọc màn hình.

---

## 4. Chọn bản giữ lại và sửa bản C

- **Bản chọn giữ lại:** **Bản B** (`ban-b.html`), vì có đầy đủ 5 vùng landmark chính (`banner`, `navigation`, `main`, `complementary`, `contentinfo`) với phân cấp đúng chuẩn ngữ nghĩa, giúp người dùng trình đọc màn hình nhảy nhanh tới từng khu vực trên trang.
- **Sửa bản C thành `ban-c-da-sua.html`:** Đã di chuyển thẻ `<aside>...</aside>` ra khỏi `<article>` và `<main>`, đồng thời di chuyển thẻ `<footer>...</footer>` ra khỏi `<main>`, đặt cả hai làm con trực tiếp của `<body>` ngay sau `</main>` (giữ nguyên toàn bộ chữ và thứ tự hiển thị). Sau khi sửa, `ban-c-da-sua.html` có đủ 5 vùng landmark giống bản B và vẫn đạt 0 lỗi, 0 cảnh báo trên trình kiểm W3C.
