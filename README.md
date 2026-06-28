# Phần 1: Báo cáo phân tích

## 1. Input của bài toán là gì?

API nhận 2 **Query Parameters**:

* `keyword` (string, không bắt buộc): dùng để tìm kiếm sản phẩm theo tên.
* `max_price` (float, không bắt buộc): dùng để lọc sản phẩm có giá nhỏ hơn hoặc bằng giá trị truyền vào.

Dữ liệu ban đầu:

```python
products = [
    {"id": 1, "name": "Laptop", "price": 15000000},
    {"id": 2, "name": "Mouse", "price": 200000},
    {"id": 3, "name": "Keyboard", "price": 500000},
    {"id": 4, "name": "Monitor", "price": 3000000}
]
```

---

## 2. Output mong muốn là gì?

* Nếu không truyền Query Parameter → trả về toàn bộ danh sách sản phẩm.
* Nếu truyền `keyword` → trả về các sản phẩm có tên chứa từ khóa (không phân biệt chữ hoa, chữ thường).
* Nếu truyền `max_price` → trả về các sản phẩm có giá nhỏ hơn hoặc bằng giá trị truyền vào.
* Nếu truyền cả `keyword` và `max_price` → chỉ trả về sản phẩm thỏa mãn cả hai điều kiện.
* Nếu `max_price < 0` → trả về:

```json
{
    "detail": "max_price không được âm"
}
```

---

## 3. Đề xuất giải pháp xử lý

* Tạo API `GET /products`.
* Khai báo `keyword` và `max_price` là Query Parameters.
* Kiểm tra nếu `max_price < 0` thì trả về lỗi.
* Khởi tạo danh sách kết quả bằng toàn bộ `products`.
* Nếu có `keyword`, lọc theo tên sản phẩm.
* Nếu có `max_price`, tiếp tục lọc theo giá.
* Trả về danh sách kết quả.

---

## 4. Thiết kế các bước xử lý

1. Khởi tạo ứng dụng FastAPI.
2. Tạo danh sách `products`.
3. Khai báo API `GET /products`.
4. Nhận Query Parameters `keyword` và `max_price`.
5. Kiểm tra `max_price` có âm hay không.
6. Lọc dữ liệu theo `keyword` (nếu có).
7. Lọc dữ liệu theo `max_price` (nếu có).
8. Trả về kết quả.

---

# Phần 2: Triển khai code

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

products = [
    {"id": 1, "name": "Laptop", "price": 15000000},
    {"id": 2, "name": "Mouse", "price": 200000},
    {"id": 3, "name": "Keyboard", "price": 500000},
    {"id": 4, "name": "Monitor", "price": 3000000}
]

@app.get("/products")
def get_products(keyword: str = None, max_price: float = None):

    if max_price is not None and max_price < 0:
        raise HTTPException(
            status_code=400,
            detail="max_price không được âm"
        )

    result = products

    if keyword is not None:
        result = [
            product
            for product in result
            if keyword.lower() in product["name"].lower()
        ]

    if max_price is not None:
        result = [
            product
            for product in result
            if product["price"] <= max_price
        ]

    return result
```

---

# Test các trường hợp

| Request                                          | Kết quả mong muốn                                 |
| ------------------------------------------------ | ------------------------------------------------- |
| `GET /products`                                  | Trả về toàn bộ sản phẩm                           |
| `GET /products?keyword=mouse`                    | Trả về sản phẩm Mouse                             |
| `GET /products?keyword=key`                      | Trả về sản phẩm Keyboard                          |
| `GET /products?max_price=1000000`                | Trả về Mouse và Keyboard                          |
| `GET /products?keyword=mouse&max_price=300000`   | Trả về Mouse                                      |
| `GET /products?keyword=laptop&max_price=1000000` | Trả về danh sách rỗng `[]`                        |
| `GET /products?max_price=-1`                     | Trả về lỗi `{"detail":"max_price không được âm"}` |
