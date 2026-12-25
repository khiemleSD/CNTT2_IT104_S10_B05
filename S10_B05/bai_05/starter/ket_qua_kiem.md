# Phiếu kết quả kiểm

Họ tên: Lê Hoàng Anh Khiêm
Lớp: CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Google Chrome 159.0.8154.113

| Việc kiểm | Kết quả em thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không phải cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng (`#ffffff`), vì `.footer-col h2` gồm 1 lớp và 1 thẻ nên độ ưu tiên cao hơn `h2` trong `h1, h2, h3` (0 lớp và 1 thẻ), đặt lên đầu tệp vẫn thắng |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa (`#1f5f8b`), vì cả hai bộ chọn `h2` đều có 0 lớp và 1 thẻ, độ ưu tiên bằng nhau nên quy tắc `h1, h2, h3` viết sau sẽ thắng |
