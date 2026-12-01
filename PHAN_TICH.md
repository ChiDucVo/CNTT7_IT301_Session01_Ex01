# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với danh sách 4 đơn (`len(orders) = 4`), điều kiện `i < len(orders) - 1` tương đương `i < 3`, nên biến `i` chỉ chạy qua các giá trị: `0`, `1`, `2`.
- Đơn ở vị trí cuối cùng (`i = 3`, mã `DH1004`) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | DH0901 (`Đã giao`) | Không khớp mã `DH0903`, tăng `i` lên `1` |
| 2 | 1 | 1 | DH0902 (`Đã hủy`) | Gặp `continue`, bỏ qua `checked += 1` và `i += 1` |
| 3 | 1 | 1 | DH0902 (`Đã hủy`) | `i` vẫn là `1`, tiếp tục lặp y hệt lượt 2 |

Vì sao vòng lặp không dừng: Từ lượt thứ 2 trở đi, `i` bị giữ nguyên ở giá trị `1` và không bao giờ tăng. Do `1 < len(week) - 1` (`1 < 2`) luôn đúng, vòng lặp chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua `i += 1` là lệnh `continue` nằm trong nhánh `if orders[i]["status"] == "Đã hủy":`.
- Viết lại thân vòng lặp sao cho mọi lượt `i` đều tăng (và sửa cả điều kiện dừng `i < len(orders)`):

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

- Trong mã hiện tại: **Không**, vì lệnh `continue` nằm trước `checked += 1` nên khi gặp đơn `"Đã hủy"`, biến `checked` không được tăng (trái với quy ước).
- Sau khi sửa: đưa `checked += 1` lên đầu thân vòng lặp nên mọi đơn được đọc (kể cả đơn đã hủy) đều được cộng vào `checked`.

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` phải trả về `(None, 3)`.
- Không được trả về vị trí `1` vì theo quy tắc nghiệp vụ, đơn có trạng thái `"Đã hủy"` coi như không tồn tại (phải trả về `None`). Vì `DH0902` bị bỏ qua nên hàm tiếp tục duyệt hết đơn thứ 3 (`DH0903`), tổng cộng xét `3` đơn rồi mới trả về `(None, 3)`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi khách có `n` đơn (`n > 0`):
- **Trường hợp tốt nhất**: `1` đơn (đơn ở vị trí đầu tiên `i = 0` không bị hủy và có mã trùng với `code`). Nếu danh sách rỗng (`n = 0`) thì xét `0` đơn.
- **Trường hợp xấu nhất**: `n` đơn — xảy ra khi mã cần tìm nằm ở vị trí cuối cùng (`n - 1`), hoặc mã không tồn tại trong danh sách, hoặc mã cần tìm thuộc về một đơn `"Đã hủy"` (khiến hàm vẫn phải duyệt đến hết danh sách mới kết luận `None`).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `find_order(today, "DH1004")` | `(3, 4)` | `(3, 4)` |
| Mã không có | `find_order(today, "DH9999")` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `find_order([], "DH1001")` | `(None, 0)` | `(None, 0)` |
