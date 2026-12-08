# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh sách đơn** | Không cần nhập thêm | In từng đơn `<i>. <mã> \| <trạng thái> \| <tiền>`, cuối cùng in `Tổng: <n> đơn` | **Bẫy 3 (danh sách rỗng)**: in `Chưa có đơn nào.` (không lỗi). |
| **2. Nhận đơn** | `code` (`str`, dạng `PC` + 4 chữ số, không phân biệt hoa thường/khoảng trắng hai đầu), `amount_text` (`str` số nguyên dương) | Thêm `[mã_chuẩn, "MOI", số_tiền]` vào cuối `orders`, in `Đã nhận <MÃ> (<tiền>). Có <n> đơn.` | **Bẫy 5**: mã sai dạng → `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`; số tiền `<= 0` hoặc không phải số nguyên → `Lỗi: Số tiền phải là số nguyên dương` (danh sách giữ nguyên). |
| **3. Hủy đơn** | `code` (`str`, chuẩn hóa `strip().upper()`) | Chuyển mọi đơn trùng mã đang `"MOI"` sang `"HUY"`, in `Đã hủy <k> đơn.` | **Bẫy 5 (mã không tồn tại hoặc tất cả đơn mã đó đã `"HUY"`)**: `Lỗi: Không có đơn <MÃ> đang chờ`. |
| **4.1. Bỏ đơn hủy** | `sub_choice = "1"` (`str`) | Dồn đơn `"MOI"` lên đầu tại chỗ rồi cắt đuôi 1 lần; in `Đã bỏ <k> đơn hủy. Còn <n> đơn.` | **Bẫy 1**: giữ nguyên thứ tự các đơn `"MOI"`.<br>**Bẫy 3**: danh sách rỗng hoặc không có đơn hủy → `Đã bỏ 0 đơn hủy. Còn <n> đơn.`<br>**Bẫy 4**: 200.000 đơn (100.000 đơn hủy) chạy trong < 2 giây. |
| **4.2. Gộp đơn trùng liền nhau** | `sub_choice = "2"` (`str`) | Giữ đơn đầu của mỗi nhóm cùng mã đứng liền nhau tại chỗ; in `Đã gộp <k> đơn trùng. Còn <n> đơn.` | **Bẫy 2 (`A, B, A`)**: chỉ gộp đơn **liền nhau**, nên không gộp gì (`0`).<br>**Bẫy 3**: rỗng / 1 đơn → trả `0`, không lỗi. |
| **4.3. Đảo thứ tự** | `sub_choice = "3"` (`str`) | Đảo tại chỗ bằng 2 chỉ số (`left_idx`, `right_idx`); in `Đã đảo thứ tự danh sách.` | **Bẫy 3**: rỗng hoặc 1 đơn giữ nguyên, không lỗi. |
| **4 (Menu phụ sai)** | `sub_choice` khác `"1"`, `"2"`, `"3"` (`str`) | — | **Bẫy 5**: `Lựa chọn không hợp lệ.` |
| **5. Thoát** | `choice = "5"` (`str`) | `Đã chốt danh sách đơn. Tạm biệt!` và thoát vòng lặp | — |
| **Menu chính sai** | `choice` ngoài `"1"`..`"5"` (`str`) | — | **Bẫy 5**: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (quay lại menu chính, không dừng chương trình). |

## 2. Luồng chương trình

```text
Khởi tạo:
    orders ← make_orders()   // 9 đơn mẫu (có đơn HUY và đơn trùng liền nhau)

Lặp vô hạn (while True):
    1. Gọi show_menu() để in menu chính 1..5.
    2. Đọc choice ← input("Chọn chức năng (1-5): ").strip()
       (Nếu gặp EOF thì thoát vòng lặp).
    3. Trong khối try:
        - Nếu choice == "1":
            Gọi show_orders(orders):
                Nếu orders rỗng: in "Chưa có đơn nào."
                Ngược lại: in từng dòng "<i>. <mã> | <trạng thái> | <money(tiền)>", rồi in "Tổng: <len(orders)> đơn"

        - Nếu choice == "2":
            Đọc code, amount_text
            new_order ← add_order(orders, code, amount_text)
            In "Đã nhận <new_order[0]> (<money(new_order[2])>). Có <len(orders)> đơn."

        - Nếu choice == "3":
            Đọc code
            cancelled_count ← cancel_order(orders, code)
            In "Đã hủy <cancelled_count> đơn."

        - Nếu choice == "4":
            Gọi clean_menu(orders):
                In "1. Bỏ đơn hủy  2. Gộp đơn trùng liền nhau  3. Đảo thứ tự"
                Đọc sub_choice ← input("Chọn thao tác: ").strip()
                + "1": k ← drop_cancelled(orders); in "Đã bỏ <k> đơn hủy. Còn <len(orders)> đơn."
                + "2": k ← merge_duplicates(orders); in "Đã gộp <k> đơn trùng. Còn <len(orders)> đơn."
                + "3": reverse_in_place(orders); in "Đã đảo thứ tự danh sách."
                + Khác: in "Lựa chọn không hợp lệ."

        - Nếu choice == "5":
            In "Đã chốt danh sách đơn. Tạm biệt!"
            Thoát vòng lặp (break)

        - Ngược lại:
            In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."

    4. Khối except ValueError as error:
        In "Lỗi: <error>" và tiếp tục vòng lặp.
```

## 3. Chạy tay compact

`compact(orders)` dùng hai chỉ số `read_idx` (duyệt `0..n-1`) và `write_idx` (khởi đầu `0`). Khi gặp đơn `"MOI"`, nếu `read_idx != write_idx` thì hoán đổi `orders[write_idx]` với `orders[read_idx]` (tính 2 lần gán vào list), rồi tăng `write_idx += 1`. Cách này giữ nguyên thứ tự các đơn `"MOI"` ở đầu và đẩy toàn bộ đơn `"HUY"` về cuối mà không đổi độ dài list.

Chạy tay trên 9 đơn mẫu (`PC1002` và `PC1004` có trạng thái `"HUY"`, 7 đơn còn lại `"MOI"`):

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| Ban đầu | `0` | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | `0` |
| `0` (`PC1001` MOI) | `0 → 1` | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` *(không đổi vì `read == write`)* | `0` |
| `1` (`PC1002` HUY) | `1` | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | `0` |
| `2` (`PC1003` MOI) | `1 → 2` | `[PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` *(đổi `1 ↔ 2`)* | `2` |
| `3` (`PC1003` MOI) | `2 → 3` | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` *(đổi `2 ↔ 3`)* | `4` |
| `4` (`PC1004` HUY) | `3` | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | `4` |
| `5` (`PC1005` MOI) | `3 → 4` | `[PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006]` *(đổi `3 ↔ 5`)* | `6` |
| `6` (`PC1005` MOI) | `4 → 5` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006]` *(đổi `4 ↔ 6`)* | `8` |
| `7` (`PC1005` MOI) | `5 → 6` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006]` *(đổi `5 ↔ 7`)* | `10` |
| `8` (`PC1006` MOI) | `6 → 7` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004]` *(đổi `6 ↔ 8`)* | `12` |

**Kết quả:** trả về `(7, 12)` — 7 đơn `"MOI"` đứng đầu đúng thứ tự ban đầu (`PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006`), 2 đơn `"HUY"` (`PC1002, PC1004`) dồn về cuối, tổng `12` lần gán vào list.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần xóa 1 đơn hủy phải tìm từ đầu và dồn trái toàn bộ phần sau (trung bình $\approx n/2$ phần tử). Với $n = 200{,}000$ và $m = 100{,}000$ đơn hủy xen kẽ, tổng số phần tử bị dịch lên tới $\approx \frac{m \cdot n}{2} \approx \mathbf{5 \times 10^9}$ lượt dịch (hàng tỉ lượt, gây treo chương trình). | Thời gian: **$O(n^2)$**<br>Bộ nhớ phụ: **$O(1)$** |
| Dồn tại chỗ (`compact` + `del orders[k:]`) | Duyệt đúng 1 lượt; mỗi đơn `"MOI"` tối đa 1 lần đổi chỗ (2 lần gán, tối đa $2n$ phép gán — với $200{,}000$ đơn là $\le 200{,}000$ phép gán). Lệnh `del orders[k:]` ở cuối dịch **0** phần tử phía sau. | Thời gian: **$O(n)$**<br>Bộ nhớ phụ: **$O(1)$** |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**

- Lệnh `del orders[k:]` xóa một đoạn nằm ở **tận cùng bên phải (đuôi list)**, nên **không có bất kỳ phần tử nào phía sau cần dịch trái** (0 lượt dịch chuyển).
- Python chỉ cần giải phóng tham chiếu của $m = n - k$ phần tử bị bỏ và cập nhật lại kích thước list — tốn $O(m)$ thao tác một lần duy nhất sau khi vòng lặp kết thúc.
- Vì $m \le n$ và vòng lặp dồn trước đó đã tốn $\Theta(n)$, tổng thời gian của `drop_cancelled` là $\Theta(n) + O(m) = \mathbf{O(n)}$ (vẫn tuyến tính, chạy 200.000 đơn trong vài chục mili-giây).
