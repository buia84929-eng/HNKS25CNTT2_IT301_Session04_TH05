Phân tích và thiết kế: lịch sử ví ZaloPay

1. Input / Output
- Chức năng 1: Xem số dư và khoản chi lớn nhất
Dữ liệu nhập (kiểu) : Danh sách giao dịch (list)
Kết quả in ra khi hợp lệ : Số dư, cách tính và khoản chi lớn nhất nếu không quá 500 giao dịch
Thông báo trong các bẫy : Lịch sử dài dùng vòng lặp, không có khoản chi trả None

- Chức năng 2: Nạp hoặc chi
Dữ liệu nhập (kiểu): Loại giao dịch (str), số tiền (int)
Kết quả in ra khi hợp lệ: Mã giao dịch mới và số dư
Thông báo trong các bẫy: Loại giao dịch sai, số tiền không hợp lệ, số dư không đủ

- Chức năng 3: Nạp lịch sử dài
Dữ liệu nhập (kiểu): Không có
Kết quả in ra khi hợp lệ: Thêm 20000 giao dịch
Thông báo trong các bẫy: Không có

- Chức năng 4: Đo hiệu năng
Dữ liệu nhập (kiểu): Kích thước lịch sử (int)
Kết quả in ra khi hợp lệ: Thời gian đệ quy và vòng lặp
Thông báo trong các bẫy: Đệ quy với 5000 giao dịch gặp RecursionError

- Chức năng 5: Thoát
Dữ liệu nhập (kiểu): Lựa chọn 5 (str)
Kết quả in ra khi hợp lệ: Kết thúc chương trình
Thông báo trong các bẫy: Không có

2. Luồng chương trình
- Khởi tạo danh sách giao dịch
- Hiển thị menu
- Nhập và kiểm tra lựa chọn
- Thực hiện chức năng tương ứng
- Báo lỗi nếu dữ liệu sai
- Quay lại menu hoặc thoát

3. Call stack của net_rec
- Hình call stack với 3 giao dịch:
net_rec(txs, 0)
    net_rec(txs, 1)
        net_rec(txs, 2)
            net_rec(txs, 3) -> 0

- Số khung cùng lúc với n giao dịch, bộ nhớ phụ: n + 1 khung, O(n)

- sys.getrecursionlimit() trên máy của bạn: 1000
Đệ quy với 5000 giao dịch gặp RecursionError vì vượt giới hạn 1000

4. Đệ quy và vòng lặp
- Phiên bản Python, máy đo: Python 3.13.14, Windows 11

- n : 200
Đệ quy (ms) : 0.037
Vòng lặp (ms) : 0.014

- n : 400
Đệ quy (ms) : 0.173
Vòng lặp (ms) : 0.033

- n : 800
Đệ quy (ms) : 0.265
Vòng lặp (ms) : 0.053
		
- Tiêu chí : Thời gian
Đệ quy : O(n), chạy chậm hơn
Vòng lặp : O(n), chạy nhanh hơn

- Tiêu chí : Bộ nhớ phụ
Đệ quy : O(n)
Vòng lặp : O(1)

- Tiêu chí : An toàn với lịch sử dài	
Đệ quy : Gặp RecursionError khi vượt giới hạn
Vòng lặp : Không gặp RecursionError

- Vì sao không tăng giới hạn đệ quy: Tốn bộ nhớ và có nguy cơ làm sập chương trình