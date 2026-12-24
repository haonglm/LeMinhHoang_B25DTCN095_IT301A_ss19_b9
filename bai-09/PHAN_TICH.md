
# Phân tích và thiết kế: bộ sắp xếp kết quả tìm chuyến

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `merge_sort_by` | `items: list`, `key: callable` | `list` mới được xếp tăng theo `key(phần tử)`, ổn định, không sửa `items` | List rỗng hoặc 1 phần tử → trả `list` mới giống hệt; phần tử bằng `key` → giữ thứ tự gốc |
| `sort_trips` | `trips: list[tuple[str, str, int, float]]`, `criterion: str` | `list` mới đã xếp tăng (`giá tăng`, `giờ sớm`) hoặc giảm (`đánh giá cao`), ổn định | Tiêu chí khác hoa/thường/khoảng trắng → chuẩn hóa bằng `normalize()`; tiêu chí sai → `"Tiêu chí không hợp lệ: <tên đã chuẩn hóa>"`; list rỗng/1 chuyến → trả `list` mới tương ứng |
| `summary` | `trips: list[tuple[str, str, int, float]]`, `criterion: str` | Chuỗi `"<tiêu chí đã chuẩn hóa>: <mã 1>, <mã 2>, ..."` | List rỗng → `"Không có chuyến"`; tiêu chí sai → `"Tiêu chí không hợp lệ: <tên đã chuẩn hóa>"` |

## 2. Giải thuật merge_sort_by và lưu đồ

**Các bước thực hiện:**

- B1: Nếu `len(items) <= 1`, trả về bản sao `list(items)`.
- B2: Chia đôi danh sách tại `mid = len(items) // 2` thành `left = items[:mid]` và `right = items[mid:]`.
- B3: Gọi đệ quy `left = merge_sort_by(left, key)` và `right = merge_sort_by(right, key)`.
- B4: Trộn hai nửa đã sắp xếp bằng hai chỉ số `left_index = 0`, `right_index = 0`:
  - So sánh `key(left[left_index]) <= key(right[right_index])`.
  - Dấu `<=` bảo đảm tính ổn định: khi hai phần tử có cùng giá trị `key`, phần tử ở nửa trái (xuất hiện trước trong danh sách gốc) luôn được đưa vào `merged` trước.
- B5: Nối phần còn lại của `left` hoặc `right` vào `merged` và trả về `merged`.

**Lưu đồ:**

```text
          [items, key]
                |
         len(items) <= 1?
           /          \
         Có           Không
         |               |
 return list(items)   mid = len(items) // 2
                         |
                ┌────────┴────────┐
                |                 |
       left = merge_sort_by   right = merge_sort_by
          (items[:mid])         (items[mid:])
                |                 |
                └────────┬────────┘
                         |
                 _merge(left, right, key)
                         |
             Ưu tiên left khi key(left[i])
                    <= key(right[j])
                         |
                  return merged
```

## 3. Chiều giảm mà vẫn ổn định

Xét 3 chuyến cùng điểm 4.6 theo thứ tự mở bán: FT105 (4.6), FT103 (4.6), FT110 (4.6).

**Cách cũ (xếp tăng rồi đảo ngược):**

- Xếp tăng theo 4.6 giữ thứ tự: `[FT105, FT103, FT110]`.
- Đảo ngược list: `[FT110, FT103, FT105]`.
- Kết quả sai vì làm ngược thứ tự mở bán của các chuyến có cùng điểm đánh giá.

**Cách mới (đổi dấu khóa `-trip[3]` và xếp tăng ổn định):**

- Khóa tương ứng:
  - FT105 → -4.6
  - FT103 → -4.6
  - FT110 → -4.6
- Vì `merge_sort_by` dùng `<=` khi trộn hai nửa, cả ba chuyến giữ đúng thứ tự mở bán: `[FT105, FT103, FT110]`.

**Kết luận:** Sử dụng khóa âm để sắp xếp giảm dần nhưng vẫn giữ được tính ổn định, không cần đảo ngược danh sách sau khi sắp xếp.

## 4. Cây chia và các lần trộn (giá tăng)

**Dữ liệu 6 chuyến (mã - giá):**

```text
[FT105(290), FT101(250), FT108(290), FT103(250), FT102(310), FT110(275)]
```

**Cây chia:**

```text
[FT105(290), FT101(250), FT108(290), FT103(250), FT102(310), FT110(275)]
│
├── [FT105(290), FT101(250), FT108(290)]
│   │
│   ├── [FT105(290)]
│   │
│   └── [FT101(250), FT108(290)]
│       ├── [FT101(250)]
│       └── [FT108(290)]
│
└── [FT103(250), FT102(310), FT110(275)]
    │
    ├── [FT103(250)]
    │
    └── [FT102(310), FT110(275)]
        ├── [FT102(310)]
        └── [FT110(275)]
```

**Các lần trộn:**

1. Trộn `[FT101(250)]` và `[FT108(290)]`:

   → `[FT101(250), FT108(290)]`

2. Trộn `[FT105(290)]` và `[FT101(250), FT108(290)]`:

   → `[FT101(250), FT105(290), FT108(290)]`

   (290 của FT105 và FT108 bằng nhau nên FT105 đứng trước để giữ tính ổn định).

3. Trộn `[FT102(310)]` và `[FT110(275)]`:

   → `[FT110(275), FT102(310)]`

4. Trộn `[FT103(250)]` và `[FT110(275), FT102(310)]`:

   → `[FT103(250), FT110(275), FT102(310)]`

5. Trộn cuối cùng hai nửa đã sắp xếp:

   → `[FT101(250), FT103(250), FT110(275), FT105(290), FT108(290), FT102(310)]`

**Kết quả cuối cùng:** Danh sách được sắp xếp theo giá tăng dần và giữ nguyên thứ tự ban đầu đối với các chuyến có cùng giá.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `summary(TRIPS, "giá tăng")` | `"giá tăng: FT101, FT103, FT110, FT105, FT108, FT102"` | Đúng |
| `summary(TRIPS, "  Giờ Sớm ")` | `"giờ sớm: FT101, FT108, FT102, FT103, FT110, FT105"` | Đúng |
| `summary(TRIPS, "đánh giá cao")` | `"đánh giá cao: FT108, FT101, FT102, FT105, FT103, FT110"` | Đúng |
| `summary(TRIPS, "mới nhất")` | `"Tiêu chí không hợp lệ: mới nhất"` | Đúng |
| `summary([], "giá tăng")` | `"Không có chuyến"` | Đúng |
| `sort_trips([TRIPS[0]], "đánh giá cao")` | `[TRIPS[0]]` (list mới) | Đúng |
| `sort_trips(trips, "giá tăng")` với 20.000 chuyến | Thời gian chạy dưới 2 giây, kết quả khớp `sorted(..., key=lambda t: t[2])` | Đạt |

## 6. Độ phức tạp

**Độ phức tạp thời gian:**

- `sort_trips` gọi `merge_sort_by`, thuật toán luôn chia đôi danh sách qua khoảng `log₂(n)` tầng.
- Ở mỗi tầng, thao tác trộn cần duyệt tối đa `n` phần tử, có độ phức tạp `O(n)`.
- Do đó, tổng độ phức tạp thời gian là:

  - Tốt nhất: `O(n log n)`.
  - Trung bình: `O(n log n)`.
  - Xấu nhất: `O(n log n)`.

**Độ phức tạp bộ nhớ:**

- `O(n)` do tạo các list con `left`, `right` và list kết quả `merged`.
- Thuật toán không sửa đổi danh sách ban đầu.

**Ước lượng với `n = 20.000`:**

- Merge sort: khoảng `n × log₂(n) ≈ 20.000 × 14,3 ≈ 286.000` đơn vị so sánh.
- Insertion sort (trường hợp xấu nhất): khoảng `n² / 2 ≈ 200.000.000` phép so sánh.
- Merge sort có hiệu suất tốt hơn đáng kể khi xử lý danh sách lớn.

**Kết luận:** Sử dụng Merge Sort giúp sắp xếp kết quả tìm chuyến hiệu quả với độ phức tạp `O(n log n)`, đảm bảo tính ổn định, không làm thay đổi dữ liệu gốc và đáp ứng yêu cầu xử lý 20.000 chuyến.
