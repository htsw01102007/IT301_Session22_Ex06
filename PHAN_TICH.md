# Phân tích và thiết kế: tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bưu gửi trong kho | Không nhập | Mỗi dòng `"<vị trí>. <số hiệu>"` (từ `0`), đã xếp tăng dần | Kho rỗng → không in dòng nào |
| 2. Nhận bưu gửi | `text: str` (không phân biệt hoa thường) | `"Đã nhận <số hiệu> ở vị trí <i>"`, chèn đồng bộ vào `codes` và `code_set` (Bẫy 3) | Nhỏ hơn/lớn hơn mọi mã → chèn vị trí `0` hoặc cuối (Bẫy 2); sai dạng → `"Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN"`; trùng → `"Lỗi: Số hiệu đã có: <số hiệu>"` |
| 3. Phát xong bưu gửi | `text: str` | `"Đã phát <số hiệu>"`, bỏ khỏi cả `codes` và `code_set` (Bẫy 3) | Sai dạng → `"Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN"`; không có → `"Lỗi: Không có số hiệu: <số hiệu>"` |
| 4. Kiểm tra hàng loạt | `text: str` (cách nhau `,` hoặc dấu cách) | `"Có <k>/<n> số hiệu trong kho"` và nếu thiếu thêm `"Không có: <ds>"` (dùng `has_list`) | Chuỗi rỗng/chỉ dấu phẩy → `"Lỗi: Chưa nhập số hiệu nào"`; 1 số hiệu sai làm cả lượt báo lỗi (Bẫy 4) |
| 5. Đo so sánh list và set | Không nhập (`sizes=(100000, 200000, 400000)`, `queries=20000`) | Bảng `n \| list nhị phân (ms) \| set (ms) \| list (KB) \| set (KB)` | `60.000` lần tra trên `300.000` số hiệu xong trong `< 2s` (Bẫy 5) |
| 6. Thoát | Không nhập | `"Kho còn <n> bưu gửi. Tạm biệt!"` | Lựa chọn ngoài `1–6` → `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6."` |

## 2. Luồng chương trình

```text
1. Khởi tạo tracker = Tracker(make_codes())   # 8 mã mẫu, codes và code_set luôn khớp
2. Lặp vô hạn:
   - Gọi show_menu(), đọc choice (1-6)
   - Bọc xử lý trong try ... except ValueError as error -> in "Lỗi: <error>"
   - 1: duyệt enumerate(tracker.codes) -> in "<i >. <code>"
   - 2: code, pos = tracker.add(input("Số hiệu: ")) -> in "Đã nhận <code> ở vị trí <pos>"
   - 3: code = tracker.deliver(input("Số hiệu: ")) -> in "Đã phát <code>"
   - 4: found, missing = tracker.batch(input("Các số hiệu: ")) -> in "Có k/n ..." và "Không có: ..." (nếu thiếu)
   - 5: in tiêu đề và chạy benchmark()
   - 6: in "Kho còn <len> bưu gửi. Tạm biệt!" rồi break
   - khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6."
```

## 3. has_list và deliver: giải thuật, chạy tay

- **`has_list(code)`:**
  - **B1:** Tính `pos = bisect_left(self.codes, code)`.
  - **B2:** Kiểm tra `pos < len(self.codes)` **trước** (tránh `IndexError` khi lớn hơn mọi phần tử — Bẫy 1 & 2) **và** `self.codes[pos] == code`.
  - **B3:** Trả `True` / `False` (không dùng `in`, không vòng lặp).
- **`deliver(text)`:**
  - **B1:** Chuẩn hoá và kiểm tra `code = check_code(text)`.
  - **B2:** Nếu `not self.has_set(code)` → báo `ValueError("Không có số hiệu: <code>")`.
  - **B3:** Tìm `pos = bisect_left(self.codes, code)`.
  - **B4:** Xoá `self.codes.pop(pos)` và `self.code_set.remove(code)` để hai cấu trúc luôn khớp.
  - **B5:** Trả `code`.
- **Chạy tay `has_list` trên `make_codes()` (8 phần tử, chỉ số `0..7`):**
  - Với mã có trong kho **`"EE100200410VN"`**: `bisect_left` trả `pos = 4` (`< 8`), so `codes[4] == "EE100200410VN"` → **`True`**.
  - Với mã lớn hơn mọi số hiệu **`"EE100200999VN"`**: `bisect_left` trả `pos = 8` (`== len(codes)`). Điều kiện `pos < len(self.codes)` sai ngay → dừng ngắn mạch, không truy cập `codes[8]` → **`False`**.

## 4. Số đo và Big-O

Phiên bản Python, máy đo: Python 3.13.12, Windows 11 (NT 10.0.26200), hạt giống `random.Random(20)`, `queries = 20000`.

| n | list nhị phân (ms) | set (ms) | list (KB) | set (KB) |
|---|---|---|---|---|
| 100.000 | 17.7 | 4.1 | 782 | 4096 |
| 200.000 | 32.8 | 6.3 | 1586 | 8192 |
| 400.000 | 32.7 | 5.3 | 3215 | 16384 |

| Thao tác | `list` xếp sẵn (`codes`) | `set` (`code_set`) |
|---|---|---|
| Tra (`has_list` / `has_set`) | `O(log n)` | **`O(1)` trung bình** |
| Nhận (`add` / chèn) | `O(n)` (`insert` dịch phần tử) | **`O(1)` trung bình** |
| Phát xong (`deliver` / xoá) | `O(n)` (`pop` dịch phần tử) | **`O(1)` trung bình** |
| Bộ nhớ cấu trúc (`getsizeof`) | Nhỏ hơn **~5,1 lần** (`3.215 KB` ở 400k) | Lớn hơn (`16.384 KB` ở 400k) |

## 5. Chọn list hay set

- **Khi nào nên chọn `list` xếp sẵn dù tra chậm hơn `set`?** Khi hệ thống cần **in danh sách theo thứ tự tăng dần** mà không phải `sorted()` lại, cần **tìm số hiệu kế tiếp / khoảng giá trị** bằng `bisect`, hoặc khi thiết bị **hạn chế bộ nhớ** (tiết kiệm ~5× RAM).
- **Đề xuất cho bưu cục VNPost:** Ở bưu cục thực tế có nhận, phát, kiểm tra liên tục hàng trăm nghìn mã mỗi ngày, nên chọn **`set`** làm cấu trúc chính vì tra cứu, nhận và phát đều **`O(1)` trung bình** (nhanh hơn `list` nhị phân ~4–6× khi tra và nhanh hơn hàng nghìn lần khi thêm/xoá), còn chi phí RAM thêm khoảng ~13 MB cho 400.000 mã hoàn toàn không đáng kể trên máy tính hiện đại.
