# Phân tích lỗi: gom chuyến theo quận

Mã cũ dùng chung một list cho ba quận: sau CX101, CX102, CX103, CX105, CX106 list chung lần lượt chứa các mã đó; sau CX104, `"Khác"` là `[CX104]`, rồi sau CX107 thành `[CX107]`. Cuối cùng có hai list khác nhau; `id` của ba quận theo dõi bằng nhau, còn `id` của `"Khác"` khác. Dùng `{district: [] for district in districts}` tạo list riêng. `setdefault("Khác", []).append(code)` không ghi đè chuyến cũ; cách này và `if` kiểm tra khóa đều O(1) trung bình.

`max(groups, key=len)` so độ dài tên quận nên chọn `"Hai Bà Trưng"`. Duyệt các cặp quận/list và chỉ thay kết quả khi `len(list)` lớn hơn sẽ giữ quận trước khi hòa; dùng `>=` sẽ lấy quận sau. Tổng thời gian gom là O(n+k) trung bình: `district in groups` trung bình O(1), còn dò `districts` là O(k). Dict giữ thứ tự quận đầu vào; `"Khác"` chỉ được thêm khi gặp chuyến ngoài nên đứng cuối.

Ca kiểm tra: `trips=[]`, districts `["A","B"]` → `{"A":[],"B":[]}`; hai chuyến ngoài `X,Y` → `{"Khác":["X","Y"]}`; districts rỗng và có chuyến → chỉ có `"Khác"`; `{"A":["1"],"B":["2"]}` → `"A"`; `{"Quận tên rất dài":["1"],"Q":["2","3"]}` → `"Q"`. Khi không có quận nào trong groups, `busiest` trả `None`.
