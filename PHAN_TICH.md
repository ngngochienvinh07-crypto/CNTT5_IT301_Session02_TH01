# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập thêm (dùng danh sách orders kiểu list) | In từng đơn theo dạng STT. Mã | Người nhận | Quận | Tiềnđ và dòng cuối: Tổng: n đơn, thu hộ Xđ | Nếu danh sách orders rỗng thì in: Danh sách đơn đang trống. |
| 2 | Mã đơn (str), người nhận (str), quận (str), tiền thu hộ (str chuyển sang int) | Thêm đơn vào cuối danh sách và in: Đã thêm đơn MÃ. Hiện có n đơn. | Mã trống: Lỗi: Mã đơn không được để trống. Mã trùng (kể cả chữ thường hoặc có dấu cách): Lỗi: Mã đơn MÃ đã tồn tại. Người nhận trống: Lỗi: Người nhận không được để trống. Quận trống: Lỗi: Quận không được để trống. Tiền không phải số nguyên không âm (số âm, số thập phân, chữ): Lỗi: Tiền thu hộ phải là số nguyên không âm |
| 3 | Mã đơn cần tìm (str) | Chuẩn hóa bỏ dấu cách hai đầu, viết hoa rồi tìm từ đầu danh sách; nếu thấy in: Tìm thấy: Mã | Người nhận | Quận | Tiềnđ (đã so sánh k mã). | Mã gõ chữ thường hoặc thừa dấu cách (ví dụ gh1003) vẫn tìm thấy bình thường. Mã không tồn tại thì duyệt hết danh sách và in: Không tìm thấy đơn MÃ (đã so sánh n mã). |
| 4 | Tên quận (str) | Đếm số đơn trùng quận (không phân biệt hoa thường, bỏ dấu cách hai đầu) và in: Quận TÊN có k đơn. | Nếu tên quận để trống hoặc chỉ có dấu cách thì in: Lỗi: Quận không được để trống |
| Menu và chức năng 5 | Lựa chọn chức năng (str) | Chọn 1 đến 4 gọi chức năng tương ứng; chọn 5 in: Đã lưu ca làm việc. Tạm biệt! và dừng chương trình | Nhập chữ (abc), số ngoài 1 đến 5 (7), số thập phân (2.5) hoặc bấm Enter rỗng: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và lặp lại menu |

## 2. Luồng chương trình

```text
Bước 1: Khởi tạo danh sách đơn ban đầu orders = make_orders()
Bước 2: Bắt đầu vòng lặp vô hạn của chương trình:
    - Hiển thị menu gồm 5 chức năng
    - Đọc lựa chọn từ người dùng và bỏ khoảng trắng hai đầu
    - Nếu lựa chọn là "1":
        Gọi show_orders(orders):
            Nếu orders rỗng thì in "Danh sách đơn đang trống."
            Ngược lại in từng đơn kèm số thứ tự từ 1, gọi total_cod(orders) và in dòng tổng
    - Nếu lựa chọn là "2":
        Gọi add_menu(orders):
            Nhập mã đơn, người nhận, quận, tiền thu hộ
            Gọi add_order(orders, mã, người nhận, quận, tiền)
            Nếu hợp lệ thì in "Đã thêm đơn <MÃ>. Hiện có <n> đơn."
            Nếu phát sinh ValueError thì in "Lỗi: <thông báo lỗi>" và giữ nguyên danh sách
    - Nếu lựa chọn là "3":
        Gọi find_menu(orders):
            Nhập mã đơn cần tra cứu
            Gọi find_order(orders, mã) để nhận về (đơn tìm thấy hoặc None, số lần so sánh)
            Nếu tìm thấy thì in thông tin đơn và số mã đã so sánh
            Nếu không tìm thấy thì in "Không tìm thấy đơn <MÃ> (đã so sánh <số lần> mã)."
    - Nếu lựa chọn là "4":
        Gọi district_menu(orders):
            Nhập tên quận
            Nếu tên quận sau khi bỏ khoảng trắng bị rỗng thì in "Lỗi: Quận không được để trống"
            Ngược lại gọi count_by_district(orders, quận) và in "Quận <tên> có <k> đơn."
    - Nếu lựa chọn là "5":
        In "Đã lưu ca làm việc. Tạm biệt!" và thoát vòng lặp
    - Trường hợp khác:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và quay lại đầu vòng lặp
```

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 lần (ví dụ tìm GH1001) | 1 bước (trường hợp tốt nhất) |
| Mã ở cuối | 5 lần (ví dụ tìm GH1005) | n bước (trường hợp xấu nhất) |
| Mã không có | 5 lần (ví dụ tìm GH9999) | n bước (trường hợp xấu nhất) |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tổng tiền thu hộ | O(n) | Phải duyệt qua toàn bộ n đơn hàng trong danh sách để in thông tin từng đơn và cộng dồn tổng tiền thu hộ. |
| 2. Thêm đơn mới | O(n) | Phải duyệt qua tối đa n đơn hiện có để kiểm tra xem mã đơn mới có bị trùng hay không trước khi thêm vào cuối danh sách. |
| 3. Tra cứu đơn theo mã | O(n) | Tìm kiếm tuyến tính từ đầu danh sách, trường hợp xấu nhất (mã ở cuối hoặc không tồn tại) phải so sánh đủ n lần. |
| 4. Đếm đơn theo quận | O(n) | Phải duyệt qua tất cả n đơn để đối chiếu tên quận của từng đơn và tăng biến đếm. |