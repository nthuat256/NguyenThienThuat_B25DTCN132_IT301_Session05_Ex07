# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Ban đầu:
- `_data = ["A", "B", "C"]`
- `_size = 3`

Gọi `pop(0)`, vòng lặp chạy:
- j = 0: gán `_data[0] = _data[1]`, mảng thành `["B", "B", "C"]`.
- j = 1: gán `_data[1] = _data[2]`, mảng thành `["B", "C", "C"]`.

Sau vòng dịch:
- `_data = ["B", "C", "C"]`
- `_size = 3` (không thay đổi).

Thiếu hai bước: giảm `_size` đi 1 và gán `None` vào ô cuối mới bỏ trống. Vì vậy phần tử cũ vẫn được tính là phần tử của giỏ và tham chiếu cuối bị giữ lại.

## 2. Vì sao lần gọi pop() đầu tiên trả đúng "Chè" nhưng giỏ vẫn còn "Chè"?

`pop()` mặc định dùng chỉ số -1. Hàm chuẩn hóa chỉ số thành vị trí cuối và lưu "Chè" vào biến `value`, nên giá trị trả về đúng. Vòng dịch không chạy vì đây là phần tử cuối. Tuy nhiên, mã cũ không giảm `_size` và không gán `None` vào ô cuối, nên "Chè" vẫn nằm trong phạm vi giỏ.

## 3. Chạy tay remove("Trà đá") trên giỏ sau hai lần pop của mã hiện tại

Sau hai lần pop lỗi, trạng thái là `_size = 5`, `_data = ["Trà đá", "Bánh mì", "Trà đá", "Chè", "Chè"]`.

| j | Giá trị được so sánh | _size sau vòng | _data sau vòng |
|---|---|---:|---|
| 0 | "Trà đá" (khớp), pop(0) dịch 4 lần | 5 | ["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"] |
| 1 | "Trà đá" (khớp), pop(1) dịch 3 lần | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 2 | "Chè" (không khớp) | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 3 | "Chè" (không khớp) | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 4 | "Chè" (không khớp) | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |

Vòng lặp không dừng sau lần khớp đầu vì sau khi gọi `self.pop(j)`, hàm không có `return` hoặc `break`. Chỉ số j tiếp tục tăng. Mã pop cũ cũng không giảm size nên hai lần xóa chỉ ghi đè dữ liệu, không thực sự làm giỏ ngắn đi.

## 4. Nếu pop đã sửa nhưng remove vẫn không dừng sau lần khớp đầu

Với hai món "Trà đá" liền nhau, lần đầu xóa ở vị trí j sẽ dịch món thứ hai lên đúng vị trí j. Nếu vòng lặp vẫn tăng j, món vừa dịch lên sẽ bị bỏ qua. Hàm có thể tiếp tục và xóa một món khác ở vị trí sau, hoặc kết thúc mà vẫn còn "Trà đá". Vì vậy phải `return` ngay sau `self.pop(j)`.

## 5. checks, moves và Big-O

Bảng dưới đây xét `remove` trên giỏ có n món, giả sử món cần xóa ở vị trí đầu/cuối hoặc không tồn tại. `moves` là số tham chiếu được dịch bởi pop.

| Vị trí món | checks | moves |
|---|---:|---:|
| Đầu (vị trí 0) | 1 | n - 1 |
| Cuối (vị trí n - 1) | n | 0 |
| Không có | n | 0 |

- Tốt nhất: O(n) thời gian nếu tính cả việc dịch mảng khi món nằm đầu; riêng số lượt so sánh là O(1).
- Trung bình và xấu nhất: O(n) thời gian.
- Bộ nhớ phụ: O(1).
- `pop(i)` dịch n - i - 1 tham chiếu, nên thời gian là O(n - i); pop phần tử cuối là O(1).

## 6. Bốn bộ dữ liệu thử

| Dữ liệu thử | Kết quả mong đợi |
|---|---|
| Giỏ một món: `Basket(["A"]) ; pop()` | Trả về "A", giỏ `[]`, size = 0, ô vừa bỏ là `None`. |
| Pop trên giỏ rỗng: `Basket() ; pop()` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")`. |
| Hai món trùng liền nhau: `Basket(["Trà", "Trà", "Chè"]) ; remove("Trà")` | Giỏ còn `["Trà", "Chè"]`, chỉ xóa lần đầu. |
| Bỏ món không có: `Basket(["Phở"]) ; remove("Cơm")` | Báo `ValueError("không tìm thấy món")`, giỏ không đổi. |
