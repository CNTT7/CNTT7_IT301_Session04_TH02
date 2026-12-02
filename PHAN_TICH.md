# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Chuỗi tiền gửi, chuỗi lãi suất | `Đã lưu: gửi <tiền>, lãi <lãi>%/năm.` | Tiền sai; lãi sai |
| 2. Số dư sau n tháng | Số tháng nguyên 1-600 | `Sau <n> tháng: <tiền>` | `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| 3. Số tháng đạt mục tiêu | Số tiền mục tiêu, nguyên 1.000.000-10.000.000.000 | `Cần <k> tháng để đạt <tiền>.` | Tiền mục tiêu sai dùng thông báo tiền gửi; mục tiêu không tăng; quá 600 tháng; mục tiêu đã đạt |
| 4. Bảng số dư theo năm | Số năm nguyên 1-50 | Mỗi dòng `Năm <i>: <tiền>` | `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| 5. Thoát | Chọn `5` | `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. In menu và đọc lựa chọn.
2. Chức năng 1 nhập và xác thực tiền gửi, lãi suất, sau đó lưu vào bộ nhớ phiên.
3. Chức năng 2-4 nếu chưa nhập thì báo yêu cầu chức năng 1.
4. Chức năng 2 đọc số tháng 1-600 và tính số dư đệ quy.
5. Chức năng 3 đọc mục tiêu, xử lý mục tiêu đã đạt, lãi bằng 0 và giới hạn 600 tháng.
6. Chức năng 4 đọc số năm 1-50 và tạo bảng đệ quy theo từng năm.
7. Chọn 5 thì thoát; dữ liệu sai hoặc menu sai được báo và quay lại menu.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after | `months == 0`, trả `principal` | Tính lãi tháng, cộng vào gốc rồi gọi với `months - 1` | Số tháng giảm 1 sau mỗi lời gọi |
| months_to_reach | Mục tiêu đã đạt, trả 0 | Tính lãi, cộng gốc, tăng đếm tháng và gọi lại | Tiến về mục tiêu hoặc phát hiện lãi 0/gioi han 600 |
| yearly_table | `years == 0`, trả list rỗng | Tính số dư sau 12 tháng, thêm vào đầu kết quả và gọi với số năm còn lại | Số năm giảm 1 sau mỗi lời gọi |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

`months_to_reach` cần tối đa 600 tầng nếu mục tiêu đòi nhiều nhất, vì mỗi tầng tương ứng một tháng đã tính và hàm dừng khi `months >= 600`. Giới hạn 600 nhỏ hơn giới hạn đệ quy mặc định khoảng 1.000 tầng của Python, đồng thời `balance_after` còn có thể được dùng để kiểm tra trước khi đệ quy tìm từng tháng. Khi lãi tháng bằng 0, hàm báo lỗi ngay thay vì gọi lại vô hạn. Nếu tính được số dư sau 600 tháng vẫn chưa đạt mục tiêu, hàm báo mục tiêu cần hơn 600 tháng.
