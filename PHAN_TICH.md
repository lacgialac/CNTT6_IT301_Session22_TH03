# Phân tích và thiết kế: số vé theo khoảng ngày Galaxy Cinema

## 1. Input / Output

Ký hiệu: `n` là số ngày hiện có. Ngày tính từ 1, khoảng ngày gồm cả hai đầu.

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem từng ngày | Không có | `Ngày <d>: <số> vé` cho từng ngày, cuối cùng `Có <n> ngày` | Ngày không bán vé in `0 vé` |
| 2. Tổng vé trong khoảng | `a`, `b` (chuỗi, đổi sang số nguyên) | `Ngày <a> đến <b>: <tổng> vé` | `Lỗi: Ngày phải là số nguyên từ 1 đến <n>`; `Lỗi: Khoảng ngày không hợp lệ: <a> - <b>` |
| 3. Trung bình trong khoảng | `a`, `b` (chuỗi, đổi sang số nguyên) | `Trung bình ngày <a> đến <b>: <x> vé/ngày` (1 chữ số thập phân) | Giống chức năng 2 |
| 4. Thêm ngày mới | Số vé (chuỗi, đổi sang số nguyên 0 đến 100000) | `Đã thêm ngày <d>: <số> vé` | `Lỗi: Số vé phải là số nguyên từ 0 đến 100000`, không thêm gì |
| 5. Thoát | Không có | `Tổng <t> vé trong <n> ngày. Tạm biệt!` | Không có |
| Menu | Lựa chọn (chuỗi) | Chạy chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Các bẫy dữ liệu:

| Bẫy | Input ví dụ | Output |
|---|---|---|
| 1. Cả hai đầu được tính | `a=5, b=7` / `a=7, b=7` | `860 vé` / `310 vé` |
| 2. Khoảng ngược | `a=9, b=3` | `Lỗi: Khoảng ngày không hợp lệ: 9 - 3` |
| 2. Ngày ngoài dữ liệu | `a=0` hoặc `a=16` khi `n=15` | `Lỗi: Ngày phải là số nguyên từ 1 đến <n>` |
| 3. Thêm ngày mới | thêm `200`, hỏi 14 đến 15 | `Đã thêm ngày 15: 200 vé`, `530 vé` |
| 3. Số vé sai | `-5`, `100001`, `12.5`, `abc`, rỗng | Báo lỗi số vé, `sales` và `prefix` giữ nguyên |
| 4. Ngày không bán vé | thêm `0` | Thêm bình thường, ô mới của `prefix` bằng ô trước |
| 5. Dữ liệu lớn | 300.000 ngày, 200.000 câu hỏi | Mỗi câu một phép trừ, không vòng lặp, không `sum` |

## 2. Luồng chương trình

```
sales  = make_sales()
prefix = build_prefix(sales)            # dựng MỘT lần
lặp:
    in menu, đọc lựa chọn
    "1": in từng ngày, in "Có n ngày"
    "2": hỏi a (kiểm tra), hỏi b (kiểm tra)
         tổng = prefix[b] - prefix[a - 1]        (a > b thì báo lỗi)
    "3": hỏi a, b; trung bình = tổng / (b - a + 1)
    "4": đọc số vé, kiểm tra
         sales.append(x); prefix.append(prefix[-1] + x)
    "5": thoát vòng lặp
    khác: báo lựa chọn không hợp lệ
    gặp ValueError: in "Lỗi: ..." rồi quay lại menu
in "Tổng prefix[-1] vé trong n ngày. Tạm biệt!"
```

## 3. Mảng cộng dồn của 14 ngày mẫu; công thức và chạy tay

`prefix[0] = 0`, `prefix[i] = prefix[i - 1] + số vé ngày i`.

| Ngày | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Số vé | - | 120 | 95 | 80 | 150 | 210 | 340 | 310 |
| prefix | 0 | 120 | 215 | 295 | 445 | 655 | 995 | 1305 |

| Ngày | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|
| Số vé | 130 | 90 | 85 | 160 | 230 | 360 | 330 |
| prefix | 1435 | 1525 | 1610 | 1770 | 2000 | 2360 | 2690 |

**Công thức:** `tổng(a, b) = prefix[b] - prefix[a - 1]`

`prefix[b]` là tổng các ngày 1 đến `b`. Ta cần bỏ các ngày đứng trước `a`, tức ngày 1 đến `a - 1`, có tổng là `prefix[a - 1]`. Nếu trừ `prefix[a]` thì trừ luôn cả ngày `a`, nên kết quả thiếu ngày đầu (đúng lỗi của bản cũ).

Chạy tay:

- Khoảng 5 đến 7: `prefix[7] - prefix[4] = 1305 - 445 = 860` (= 210 + 340 + 310). Nếu dùng `prefix[5]`: `1305 - 655 = 650`, thiếu 210 vé.
- Khoảng 7 đến 7: `prefix[7] - prefix[6] = 1305 - 995 = 310`. Nếu dùng `prefix[7]`: kết quả bằng 0, sai.

Số 0 ở đầu mảng giúp `a = 1` dùng chung công thức: `prefix[b] - prefix[0]`.

## 4. Thêm ngày mới; sửa ngày cũ

**Thêm ngày:** ngày mới nằm ở cuối, nên tổng của các ngày trước không đổi. Chỉ có thêm một tổng mới là `prefix[-1] + x`, do đó chỉ cần một lần `append`. Mảng được cập nhật tại chỗ, không dựng lại.

**Sửa ngày cũ `d`:** mọi ô từ `prefix[d]` đến cuối đều chứa ngày `d`, nên phải cập nhật tất cả:

```
chênh = số_mới - sales[d - 1]
sales[d - 1] = số_mới
với i từ d đến n: prefix[i] += chênh
```

Chi phí là O(n - d + 1), xấu nhất O(n). Đề không yêu cầu chức năng sửa nên chương trình không cài đặt. Nếu phải sửa và hỏi xen kẽ rất nhiều lần, có thể dùng cây Fenwick (O(log n) cho mỗi thao tác).

## 5. Số phép cộng và Big-O

Trường hợp xấu nhất: mỗi câu hỏi đều hỏi toàn bộ 300.000 ngày.

| | Bản cũ (cộng lại từng ngày) | Bản mới (mảng cộng dồn) |
|---|---|---|
| Chuẩn bị | 0 | 300.000 phép cộng (một lần) |
| 200.000 câu hỏi | 200.000 × 300.000 = **60.000.000.000** phép cộng | **200.000** phép trừ |

| Thao tác | Big-O (n là số ngày) |
|---|---|
| Dựng mảng | O(n) thời gian, O(n) bộ nhớ |
| Một câu hỏi (tổng hoặc trung bình) | O(1) |
| Thêm một ngày | O(1) (khấu hao, do `append`) |
| `q` câu hỏi | Bản cũ O(q × n), bản mới O(n + q) |
