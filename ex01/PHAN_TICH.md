# Phân tích lỗi: danh bạ tài xế

Với mã cũ, `h` chỉ cộng mã ký tự: `TX1001` lần lượt là 84, 172, 221, 269, 317, 366; `TX1010` cũng có tổng 366 nên hai mã trùng ô. Mã `TX` + 5 chữ số có `h` từ 412 đến 457, vì vậy chỉ có thể dùng 8 ô. `return h % 8` là lỗi; phải lấy dư cho `self._capacity`.

Hàm đúng cho `TX1001` có các số dư `4, 4, 13, 3, 13, 4`; `TX1010`: `4, 4, 13, 3, 14, 2`. Ô cuối khác nhau. Với 20.000 mã `TX%05d` và bảng 32.768 ô, chạy thử cho kết quả: mã cũ dùng 8 ô, dài nhất 2.506 cặp (trung bình 1.250,50 so sánh khi tra mã có thật); mã sửa dùng 7.982 ô, dài nhất 7 (trung bình 2,24 so sánh). `put` và `get` vẫn đúng vì vẫn so sánh cả mã trong ô; hàm băm kém làm giảm tốc độ. Nếu tăng bảng lên 32 nhưng vẫn `% 8`, 24 ô cuối luôn rỗng (khi nói tăng từ 16 lên 32 thì 16 ô mới rỗng).

Các ca thử: `TX1001`/`TX1010` phải khác ô; `TX1009` ở ô 12 của bảng 16; tìm `TX9999` trả mặc định; cập nhật `TX1001` thành tên mới thì `get` trả tên mới và `_size` không tăng. Phép dư ở 16 ô lần lượt cho ba mã mẫu là `4, 2, 3`.
