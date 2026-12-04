# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                    | Thông báo trong các bẫy                          |
|-----------|---------------------|---------------------------------------------|--------------------------------------------------|
|1          |Không nhập           |Số dư: (tiền) (tính bằng (cách), n giao dịch)|Không có khoản chi: Chưa có khoản chi nào         |
|2          |Loại, Số tiền        |Đã ghi (mã). Số dư: (tiền)                   |Lỗi: Loại phải là NAP hoặc CHI                    |
|           |                     |                                             |Lỗi: Số tiền phải là số nguyên dương              |
|3          |Không nhập           |Đã nạp lịch sử <n> giao dịch                 |không                                             |
|4          |Không nhập           |Bảng n | đệ quy (ms) | vòng lặp (ms)         |không                                             |
|Menu       |Lựa chọn             |Chức năng từ 1-5                             |Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5|


## 2. Luồng chương trình
txs = bản sao lịch sử mẫu
lặp mãi:
    in menu, đọc lựa chọn (bỏ khoảng trắng hai đầu)
    "1": balance (chọn đệ quy hoặc vòng lặp theo độ dài); nếu dùng đệ quy thì in thêm khoản chi lớn nhất
    "2": đọc loại, số tiền; add_tx; ValueError thì in "Lỗi: ..."; không thì in số dư mới
    "3": thêm 20.000 giao dịch giả lập, in tổng số giao dịch
    "4": benchmark(200, 400, 800), in bảng, rồi recursion_fails(5000)
    "5": in lời chào, thoát vòng lặp
    ngược lại: in "Lựa chọn không hợp lệ..." rồi lặp lại

## 3. Call stack của net_rec

Hình call stack với 3 giao dịch:
net_rec(txs, 0)            <- đáy stack, chờ kết quả của i = 1
  net_rec(txs, 1)          <- chờ kết quả của i = 2
    net_rec(txs, 2)        <- chờ kết quả của i = 3
      net_rec(txs, 3)      <- cơ sở, trả 0 (đỉnh stack)
Quay lên: 0 -> cộng giao dịch 2 -> cộng giao dịch 1 -> cộng giao dịch 0

Số khung cùng lúc với n giao dịch, bộ nhớ phụ: Với n giao dịch có n + 1 khung nằm trên stack cùng lúc, nên bộ nhớ phụ là O(n)

sys.getrecursionlimit() trên máy của bạn:sys.getrecursionlimit() mặc định của Python là 1000. 5.000 giao dịch cần khoảng 5.000 khung, vượt giới hạn nên Python báo RecursionError

## 4. Đệ quy và vòng lặp

Phiên bản Python, máy đo:

| n   | Đệ quy (ms) | Vòng lặp (ms) |
|-----|-------------|---------------|
| 200 |0.026        |0.008          |
| 400 |0.053        |0.016          |
| 800 |0.109        |0.032          |

| Tiêu chí                | Đệ quy                                               | Vòng lặp                      |
|-------------------------|------------------------------------------------------|-------------------------------|
| Thời gian               |O(n), chậm hơn khoảng 3 đến 4 lần do tốn công gọi hàm | O(n)                          |
| Bộ nhớ phụ              |O(n) (n khung trên stack)                             | O(1)                          |
| An toàn với lịch sử dài |Không: quá khoảng 1.000 tầng thì RecursionError       | Có: 100.000 giao dịch vẫn chạy|

Vì sao không tăng giới hạn đệ quy:sys.setrecursionlimit chỉ nâng con số Python chấp nhận, còn stack thật của tiến trình vẫn hữu hạn. Đặt quá cao thì thay vì RecursionError có thể xảy ra tràn stack làm sập cả chương trình
