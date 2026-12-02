# Phân tích và thiết kế: check-in Vietjet
## 1. Input / Output
| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | Lựa chọn (chuỗi), số lượng k (chuỗi số nguyên dương) | In toàn bộ danh sách, k người đầu hoặc k người cuối | `Lựa chọn không hợp lệ.` hoặc `Lỗi: Số hành khách phải là số nguyên dương` |
| 2 | Mã đặt chỗ (chuỗi), họ tên (chuỗi), hành lý (chuỗi số) | Thông báo check-in thành công và vị trí trong danh sách | `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số`; `Lỗi: Mã đặt chỗ ... đã check-in`; `Lỗi: Họ tên không được để trống`; `Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg` |
| 3 (2 cách tìm) | Lựa chọn cách tìm (chuỗi), mã đặt chỗ (chuỗi) | In thông tin hành khách tìm được và số lần so sánh, hoặc thông báo không tìm thấy | `Lựa chọn không hợp lệ.` hoặc `Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số` |
| 4 | Không có | In tổng kg hành lý và số hành khách vượt 20 kg | Không có |
| Menu chính, menu phụ | Lựa chọn (chuỗi) | Chuyển đến chức năng tương ứng hoặc thoát chương trình | Menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu phụ: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách 6 hành khách mẫu bằng `make_passengers()`.
2. Hiển thị menu chính và yêu cầu người dùng nhập lựa chọn.
3. Nếu chọn 1:
   - Hiển thị menu xem danh sách.
   - Chọn xem toàn bộ, k người đầu hoặc k người cuối.
   - Nếu nhập k thì kiểm tra k phải là số nguyên dương.
4. Nếu chọn 2:
   - Nhập mã đặt chỗ, họ tên và số kg hành lý.
   - Kiểm tra dữ liệu hợp lệ và mã chưa tồn tại.
   - Chèn hành khách vào đúng vị trí để danh sách vẫn tăng dần theo mã.
   - Nếu dữ liệu sai thì thông báo lỗi và giữ nguyên danh sách.
5. Nếu chọn 3:
   - Chọn tìm tuần tự hoặc tìm có dừng sớm.
   - Nhập mã đặt chỗ và tìm trong danh sách.
   - In kết quả cùng số lần so sánh.
6. Nếu chọn 4:
   - Tính tổng kg hành lý.
   - Đếm số hành khách có hành lý vượt 20 kg.
7. Nếu chọn 5:
   - In `Đóng quầy check-in. Chúc chuyến bay tốt đẹp!`
   - Kết thúc chương trình.
8. Nếu lựa chọn không hợp lệ thì thông báo lỗi và hiển thị lại menu.

## 3. Số lần so sánh của hai cách tìm
Danh sách ban đầu đã được sắp xếp theo mã:
`AB123, BK207, CK310, DN452, HV518, QT609`
| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---:|---:|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |
**Nhận xét và Big-O:**
- Tìm tuần tự duyệt từ đầu đến khi tìm thấy mã hoặc hết danh sách.
- Tìm có dừng sớm tận dụng danh sách đã sắp xếp. Khi mã hiện tại lớn hơn mã cần tìm thì có thể dừng ngay.
- Với `AA000` và `CA000`, tìm có dừng sớm giảm số lần so sánh.
- Với `DN452`, cả hai cách đều cần 4 lần so sánh.
- Với `ZZ999`, cả hai cách đều phải duyệt hết danh sách.
Độ phức tạp thời gian của cả hai thuật toán trong trường hợp xấu nhất là **O(n)**, vì có thể phải duyệt toàn bộ danh sách.

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê
**Chi phí check-in giữ thứ tự:**
- Kiểm tra mã đặt chỗ đã tồn tại: O(n).
- Tìm vị trí cần chèn: O(n) trong trường hợp xấu nhất.
- Chèn hành khách vào danh sách: O(n) do các phần tử phía sau phải dịch chuyển.
- Tổng độ phức tạp thời gian: **O(n)**.
**Bộ nhớ phụ của thống kê:**
- Hàm `baggage_stats()` duyệt danh sách một lần để tính tổng kg hành lý và đếm số hành khách vượt giới hạn.
- Chỉ sử dụng hai biến để lưu tổng và số lượng.
- Không tạo thêm danh sách phụ.
- Độ phức tạp thời gian: **O(n)**.
- Độ phức tạp bộ nhớ phụ: **O(1)**.