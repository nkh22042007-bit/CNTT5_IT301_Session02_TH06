# PHÂN TÍCH VÀ THIẾT KẾ — CIRCLE K CASH BOOK CLI

## 1. Mô hình dữ liệu

- `OPENING = 2000000` là số tiền đầu ca, không phải một giao dịch THU.
- `book` là list các list con `[mã giao dịch, loại, số tiền]`, xếp theo thời gian ghi; giao dịch mới được thêm cuối sổ.
- Loại chuẩn là `THU` hoặc `CHI`; số tiền là số nguyên dương tính bằng đồng. Mã sinh tự động theo `len(book) + 1`, ít nhất ba chữ số.
- `make_book()` trả về bản sao cả list ngoài và list con; thao tác trên sổ không làm thay đổi dữ liệu mẫu. `money()` định dạng tiền bằng dấu chấm và hậu tố `đ`.
- Dữ liệu chỉ lưu trong bộ nhớ trong ca chạy chương trình; đề không yêu cầu lưu tệp hay cơ sở dữ liệu.

## 2. Input/Output và các trường hợp biên

| Chức năng | Input | Output bình thường | Trường hợp biên / lỗi |
|---|---|---|---|
| 1. Xem sổ (toàn bộ) | `1` ở menu phụ; book | Các dòng theo thứ tự sổ: `GD001 \| THU \| 450.000đ \| số dư 2.450.000đ` | Sổ rỗng không có dòng giao dịch; `running_balances([])` trả `[]`. Tính số dư trong một lượt, 40.000 giao dịch phải dưới 1 giây. |
| 1. Xem gần nhất | `2` ở menu phụ; k | Tối đa k dòng, mới nhất trước, không in số dư | k lớn hơn n: in tất cả theo thứ tự ngược; k không nguyên dương: `Lỗi: Số giao dịch phải là số nguyên dương`. |
| 2. Ghi giao dịch | Loại, số tiền | Chuẩn hóa loại, sinh mã, thêm cuối sổ; ví dụ `Đã ghi GD007. Số dư: 2.650.000đ` khi chi 500000 từ sổ mẫu | Loại sai: `Lỗi: Loại giao dịch phải là THU hoặc CHI`. Tiền 0, âm, thập phân, chữ: `Lỗi: Số tiền phải là số nguyên dương`. Chi quá quỹ: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>`. Mọi lỗi giữ nguyên sổ; chi đúng số dư được phép, số dư về 0. |
| 3. Báo cáo tổng | `1` ở menu phụ; book | `Tổng thu: 1.645.000đ \| Tổng chi: 495.000đ \| Số dư: 3.150.000đ` trên sổ mẫu | Sổ rỗng: tổng thu và chi là 0, số dư 2.000.000đ. |
| 3. Top khoản chi | `2` ở menu phụ; book | Top 3 khoản CHI giảm dần, đánh số từ 1; mẫu: GD004, GD002, GD006 | Bằng tiền: giữ thứ tự sổ; ít hơn 3 khoản: in số khoản hiện có; không có khoản chi: `Chưa có khoản chi nào.`. Không thay đổi sổ. |
| 4. Đo hiệu năng | Các kích thước 20000, 40000, 80000; mặc định 10 lần đo | Bảng n, ms/lần tính số dư cuối, kích thước list ngoài (byte); thêm tỉ lệ thời gian từ dòng thứ hai | Số đo thời gian thay đổi theo máy và tải hệ thống. Dùng sổ giả lập riêng, không ảnh hưởng sổ ca. |
| 5. Thoát | `5` | `Chốt ca với số dư <tiền>. Tạm biệt!` | Nếu sổ rỗng, số dư bằng quỹ đầu ca. |

Menu chính nhập sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`. Menu phụ nhập sai: `Lựa chọn không hợp lệ.`. Sau lỗi nhập liệu, chương trình quay lại menu chính; không phát sinh traceback. Giao diện luôn đọc cả loại và số tiền trước khi gọi `add_tx`, kể cả loại sai.

## 3. Luồng chương trình (mã giả)

```text
book = make_book()
Lặp:
    In menu chính và đọc lựa chọn
    1: Đọc cách xem
        1: Tính running_balances(book), ghép với book rồi in
        2: Đọc k; nếu hợp lệ, duyệt tối đa k dòng từ cuối về đầu
        Khác: In lỗi menu phụ
    2: Đọc loại và tiền
        Gọi add_tx(book, loại, tiền)
        Nếu ValueError: in "Lỗi: " + thông báo
        Nếu thành công: in mã và số dư cuối
    3: Đọc cách báo cáo
        1: Gọi totals(book) và in
        2: Gọi top_expenses(book, 3) và in hoặc báo chưa có khoản chi
        Khác: In lỗi menu phụ
    4: Gọi benchmark((20000, 40000, 80000)), in bảng
    5: Thoát vòng lặp
    Khác: In lỗi menu chính
In lời chốt ca cùng balance(book)
```

Hàm nghiệp vụ không gọi `input()` hoặc `print()`; `main.py` phụ trách nhập/xuất và bắt `ValueError`. Các hàm có sẵn và chữ ký hàm được giữ nguyên.

## 4. So sánh hai thuật toán tính số dư từng dòng

### 4.1. Cách cộng lại từ đầu

```text
result = []
Với i từ 0 đến n-1:
    current_balance = OPENING
    Với j từ 0 đến i:
        Nếu book[j] là THU: cộng số tiền
        Nếu book[j] là CHI: trừ số tiền
    Thêm current_balance vào result
Trả result
```

Số lần cập nhật số dư (mỗi lần là một phép cộng hoặc trừ): `1 + 2 + ... + n = n(n+1)/2`. Thời gian O(n²). Nếu không tạo lát cắt list ở vòng trong, bộ nhớ phụ ngoài kết quả là O(1).

### 4.2. Cách một lượt duyệt (đã triển khai)

```text
current_balance = OPENING
result = []
Với mỗi giao dịch trong book:
    Nếu THU: cộng số tiền vào current_balance
    Nếu CHI: trừ số tiền khỏi current_balance
    Thêm current_balance vào result
Trả result
```

Bất biến vòng lặp: sau khi xử lý i giao dịch, `current_balance` bằng OPENING cộng tổng thu và trừ tổng chi của đúng i giao dịch đầu. Ban đầu đúng với i = 0; mỗi bước cộng/trừ đúng một giao dịch nên bất biến được bảo toàn. Vì vậy các số dư trong result đều chính xác.

| n | Cộng lại từ đầu | Một lượt duyệt | Tỉ số số phép toán |
|---:|---:|---:|---:|
| 20000 | 200010000 | 20000 | 10000,5 |
| 40000 | 800020000 | 40000 | 20000,5 |
| 80000 | 3200040000 | 80000 | 40000,5 |

Cách mới O(n) thời gian; bộ nhớ phụ ngoài list kết quả O(1), list kết quả O(n). Không gọi `balance(book[:i])` cho từng dòng. `balance(book)` chỉ tính số dư cuối nên không cần list kết quả: O(n) thời gian, O(1) bộ nhớ phụ.

### 4.3. Ước tính thời gian với 40.000 giao dịch

Đo `running_balances(make_big_book(40000))` (tạo sổ trước khi đo, 20 lần gọi) cho kết quả trung bình **2.1367 ms/lần**, dưới 1 giây. Không tính thời gian in ra terminal.

Lấy thời gian `balance` trên 40.000 giao dịch là 1.3513 ms làm chuẩn cho một lượt cộng/trừ, cách cũ ước tính mất `1.3513 × 20000,5` ms, tức khoảng **27.03 giây**. Đây là phép ngoại suy theo số phép toán, không phải số đo trực tiếp thuật toán bậc hai; chi phí vòng lặp, truy cập chỉ số và môi trường có thể làm thời gian thực tế khác đi.

## 5. Bảng số đo thực tế chức năng 4

Môi trường: Python 3.13.5, Linux x86_64, 64 bit (môi trường thực thi bài làm). Hàm `benchmark` tạo từng sổ bằng `make_big_book(n)` ngoài vùng đo, gọi `timeit.timeit(lambda: balance(book), number=10)`, chia thời gian tổng cho 10 và nhân 1000 để lấy ms/lần. Sau đó gọi `sys.getsizeof(book)`.

| n | Tính số dư (ms) | getsizeof list sổ (byte) | Tỉ lệ thời gian | Tỉ lệ kích thước |
|---:|---:|---:|---:|---:|
| 20000 | 0.6543 | 173016 | — | — |
| 40000 | 1.3513 | 351064 | 2.07 lần | 2.03 lần |
| 80000 | 2.9583 | 711960 | 2.19 lần | 2.03 lần |

Khi n gấp đôi, thời gian có xu hướng tăng xấp xỉ hai lần do thuật toán O(n). Kích thước list ngoài cũng xấp xỉ gấp đôi; sai khác nhỏ do Python cấp phát dư các ô tham chiếu để hỗ trợ append. Tỉ lệ thời gian có thể dao động vì tải hệ thống, bộ nhớ đệm và phiên bản Python.

`sys.getsizeof(book)` **không tính kích thước các list con**, chuỗi mã, chuỗi loại hay số nguyên được tham chiếu. Nó chỉ tính kích thước trực tiếp của list ngoài (phần quản lý đối tượng và vùng chứa tham chiếu, bao gồm dung lượng cấp phát dư). Vì thế số byte trong bảng không phải tổng bộ nhớ sâu của toàn bộ sổ quỹ. Phép đo không bao gồm bộ nhớ list kết quả của running_balances.

## 6. Độ phức tạp các chức năng

Gọi n là số giao dịch, m là số khoản CHI, k là số phần tử cần xem.

| Hàm / chức năng | Thời gian | Bộ nhớ phụ |
|---|---|---|
| balance | O(n) | O(1) |
| running_balances | O(n) | O(n) gồm list kết quả; O(1) nếu bỏ qua kết quả |
| Xem k giao dịch gần nhất | O(min(k,n)) | O(1) |
| next_code | O(1) theo mô hình số nguyên thông thường | O(1) |
| add_tx | THU: O(1) khấu hao; CHI: O(n) vì kiểm tra số dư | O(1) ngoài phần tử được thêm |
| totals | O(n) | O(1) |
| top_expenses | O(n + m log m) xấu nhất | O(m) cho list lọc và bộ nhớ sắp xếp |
| benchmark | O(tổng n × number) với number lần đo | O(max n) cho sổ giả lập (và O(số kích thước) cho bảng) |

Sau khi thêm giao dịch, CLI gọi balance để in số dư nên toàn bộ thao tác ghi trong CLI là O(n), kể cả THU. Python sort ổn định, sắp xếp trên list khoản chi riêng với `reverse=True` giữ thứ tự của các khóa bằng nhau; không sắp xếp trực tiếp book.

## 7. Kiểm thử và cách chạy

```bash
python main.py
python kiem_tra.py
```

Kết quả kiểm thử trong môi trường thực thi bài làm: **6/6 mục đạt**, bao gồm số dư mẫu/rỗng, tốc độ 40.000 giao dịch, ghi giao dịch và lỗi, tổng thu chi/top, benchmark, và kịch bản CLI. Tệp kiểm thử được chép từ nội dung mã nguồn khởi đầu truy xuất qua web do môi trường thực thi không thể tải trực tiếp qua mạng; giữ nguyên các kiểm tra và dữ liệu thử.

Nguồn mã khởi đầu: https://github.com/cuongtm191221/it301-bai-tap-ve-nha/tree/main/session-02-thuc-hanh-cli/bai-06
