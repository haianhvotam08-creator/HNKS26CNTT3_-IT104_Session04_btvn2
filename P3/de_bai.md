## P3. Ba bản trang lịch chiếu của câu lạc bộ Rạp Nhỏ Tầng Hai

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: thẻ ngữ nghĩa, vùng trong cây trợ năng, giới hạn của trình kiểm (Lesson 03)

**Bối cảnh.** Ba thành viên câu lạc bộ điện ảnh mỗi người dựng một bản trang "Tuần phim hoạt hình". Ba bản trông như nhau, cả nhóm định chọn bản nào cũng được. Câu lạc bộ có thành viên dùng trình đọc màn hình nên trưởng ban muốn biết ba bản khác nhau ở đâu.

**Yêu cầu.** Không sửa tệp khi đo.

1. Đọc mã, dự đoán cho từng bản: số vùng trong cây trợ năng của Chrome, tên các vùng; trình kiểm W3C có báo gì không.
không
2. Đo: F12, thẻ Elements, chọn từng thẻ bao vùng, xem vai trò ở ngăn Accessibility; gửi từng tệp cho trình kiểm. So ảnh ba bản ở 390 px.
3. Giải thích vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ, và vì sao trình kiểm không giúp chọn.
4. Chọn bản giữ lại; sửa bản C thành `ban-c-da-sua.html` đủ vùng, chỉ di chuyển thẻ, không đổi chữ.

Tệp phát: `P3.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `ban-a.html`, `ban-b.html`, `ban-c.html`.

**Đầu ra.** `tra_loi.md` với bảng dưới (dòng đầu đã điền mẫu) và câu trả lời ý 3, 4; tệp `ban-c-da-sua.html`.

| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | ... | ... | ... |
| B | ... | ... | ... | Gốc để so |
| C | ... | ... | ... | ... |
