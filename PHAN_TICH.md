# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ
tự niêm yết trog ' top_prices'
`prices.sort(reverse=True)` sắp xếp tại chỗ trên chính `prices`, làm thay đổi thứ tự ban đầu của danh sách.
viết lại:
def top_prices(prices, k):
      ranked = sorted(prices, reverse=True)
      return ranked[:k]

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
sẽ xảy ra lỗi
phương thức list.sort() sửa trực tiếp danh sách gốc và trả về None, nên ranked nhận giá trị None. Khi thực hiện ranked[:k], Python cố gắng cắt lát trên None và báo lỗi.

## 3. Bản sao trong average_price
Với gian hàng 100.000 sản phẩm, `copy = prices[:]` tạo thêm 100.000 ptu trong một danh sách mới.
Hàm ko cần bản sao này vì chỉ đọc từng phần tử để tính tổng trung bình, không sửa `prices`.
Bộ nhớ phụ: trước khi sửa là O(n), sau khi sửa là O(1).
## 4. ZeroDivisionError và cách sửa
khi prices rỗng độ dài bằng 0 nên phép chia cho độ dài gây ra lỗi chia cho 0
kiểm tra danh sách rỗng ở đâu hàm trả về ' None':
if not prices:
    return None
## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết
không tạo list mới mà chỉ tạo thêm một tên tham chiếu tới cùng một list trong bộ nhớ.
dòng discounted[i] = discounted[i] * (100 - percent) // 100
## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)
def cheapest_after_discount(prices, percent):
    if not prices:
        return None
    min_p = prices[0]
    for p in prices:
        if p < min_p:
            min_p = p
    return min_p * (100 - percent) // 100

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |
