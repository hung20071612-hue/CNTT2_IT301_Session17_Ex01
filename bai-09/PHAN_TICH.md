# Phân tích và thiết kế: bộ sắp xếp kết quả tìm chuyến

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `merge_sort_by` | `items` (`list`), `key` (hàm lấy khóa so sánh) | `list` mới xếp tăng dần theo `key(x)`, ổn định | Bẫy 2: bằng khóa giữ thứ tự gốc. Bẫy 3: không sửa `items`, luôn trả `list` mới. Bẫy 4: `[]` → `[]`, 1 phần tử → bản sao list 1 phần tử. Bẫy 5: 20.000 phần tử chạy < 2s |
| `sort_trips` | `trips` (`list[tuple(str, str, int, float)]`), `criterion` (`str`) | `list` mới đã xếp (`giá tăng`/`giờ sớm`: tăng; `đánh giá cao`: giảm) | Bẫy 1: chuẩn hóa qua `normalize`; sai tiêu chí trả `"Tiêu chí không hợp lệ: <tên chuẩn hóa>"`. Bẫy 2–5: giữ ổn định (kể cả chiều giảm), không sửa `trips`, trả list mới cho 0/1 chuyến, 20.000 chuyến < 2s |
| `summary` | `trips` (`list[tuple]`), `criterion` (`str`) | `str` dạng `"<tiêu chí chuẩn hóa>: <mã1>, <mã2>, ..."` | Bẫy 1: tiêu chí hoa/dư khoảng trắng vẫn chuẩn hóa; sai trả `"Tiêu chí không hợp lệ: <tên chuẩn hóa>"`. Bẫy 4: `trips` rỗng trả `"Không có chuyến"`. Bẫy 2, 3, 5: kế thừa `sort_trips` |

## 2. Giải thuật `merge_sort_by` và lưu đồ

**Các bước:**
- **B1.** Nếu `len(items) <= 1`, trả về bản sao `list(items)` (dừng đệ quy, bảo đảm list mới).
- **B2.** Chia đôi tại `mid = len(items) // 2`: gọi đệ quy `left = merge_sort_by(items[:mid], key)` và `right = merge_sort_by(items[mid:], key)`.
- **B3.** Trộn hai nửa đã có thứ tự bằng `_merge(left, right, key)`: đặt `i = 0`, `j = 0`, `result = []`.
- **B4.** Trong khi `i < len(left)` và `j < len(right)`: nếu `key(left[i]) <= key(right[j])` thì thêm `left[i]`, tăng `i`; ngược lại thêm `right[j]`, tăng `j`.
- **B5.** Nối phần còn lại `left[i:]` và `right[j:]` vào `result`, rồi trả `result`.

**Dòng bảo đảm tính ổn định:** điều kiện `if key(left[i]) <= key(right[j]):` trong `_merge`. Dùng `<=` khiến khi hai phần tử bằng khóa, phần tử thuộc nửa trái (xuất hiện trước trong dữ liệu gốc) luôn được lấy ra trước.

**Lưu đồ:**
```text
[Bắt đầu merge_sort_by(items, key)]
                |
        len(items) <= 1 ? --(Có)--> [Trả list(items)]
                | (Không)
     [mid = len(items) // 2]
     [left = đệ quy nửa trái]
     [right = đệ quy nửa phải]
                |
        [_merge(left, right)]
        i = 0, j = 0, result = []
                |
  (i < len(left) và j < len(right))? --(Không)--> [Nối left[i:], right[j:] -> Trả result]
                | (Có)
      key(left[i]) <= key(right[j]) ?
        /                      \
     (Có)                    (Không)
[result.append(left[i]);     [result.append(right[j]);
 i += 1]                      j += 1]
        \                      /
       (Quay lại điều kiện vòng lặp)
```

## 3. Chiều giảm mà vẫn ổn định

- **Cách cũ (xếp tăng rồi đảo ngược):** với 3 chuyến cùng `4.6` điểm `[FT105, FT103, FT110]`:
  1. Xếp tăng theo điểm (ổn định): `[FT105, FT103, FT110]`.
  2. Đảo ngược toàn bộ list: `[FT110, FT103, FT105]` → **sai** vì làm ngược thứ tự mở bán.
- **Cách chọn (đổi dấu khóa `-trip[3]`):** với `[FT105, FT103, FT110]`:
  1. Khóa tương ứng đều là `-4.6` (và điểm cao hơn như `4.9` có khóa `-4.9 < -4.6`, tự động đứng trước).
  2. Merge sort xếp tăng theo khóa âm, gặp `-4.6 <= -4.6` lấy nửa trái trước → `[FT105, FT103, FT110]` → **đúng** thứ tự mở bán, không cần đảo list.

## 4. Cây chia và các lần trộn (giá tăng)

Dữ liệu: `(mã, giá)` = `[("FT105", 290), ("FT101", 250), ("FT108", 290), ("FT103", 250), ("FT102", 310), ("FT110", 275)]`.

```text
Chia:
[(FT105,290), (FT101,250), (FT108,290), (FT103,250), (FT102,310), (FT110,275)]
├── [(FT105,290), (FT101,250), (FT108,290)]
│   ├── [(FT105,290)]
│   └── [(FT101,250), (FT108,290)]
│       ├── [(FT101,250)]
│       └── [(FT108,290)]
└── [(FT103,250), (FT102,310), (FT110,275)]
    ├── [(FT103,250)]
    └── [(FT102,310), (FT110,275)]
        ├── [(FT102,310)]
        └── [(FT110,275)]

Trộn (từ dưới lên):
1. [(FT101,250)] + [(FT108,290)] -> [(FT101,250), (FT108,290)]
2. [(FT105,290)] + [(FT101,250), (FT108,290)] -> [(FT101,250), (FT105,290), (FT108,290)]  (290==290 lấy FT105 trước)
3. [(FT102,310)] + [(FT110,275)] -> [(FT110,275), (FT102,310)]
4. [(FT103,250)] + [(FT110,275), (FT102,310)] -> [(FT103,250), (FT110,275), (FT102,310)]
5. [(FT101,250), (FT105,290), (FT108,290)] + [(FT103,250), (FT110,275), (FT102,310)]
   -> [(FT101,250), (FT103,250), (FT110,275), (FT105,290), (FT108,290), (FT102,310)]  (250==250 lấy FT101 trước)
```

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `summary(TRIPS, "giá tăng")` (Bẫy 2) | `"giá tăng: FT101, FT103, FT110, FT105, FT108, FT102"` | `"giá tăng: FT101, FT103, FT110, FT105, FT108, FT102"` |
| `summary(TRIPS, " Giờ Sớm ")` (Bẫy 1) | `"giờ sớm: FT101, FT108, FT102, FT103, FT110, FT105"` | `"giờ sớm: FT101, FT108, FT102, FT103, FT110, FT105"` |
| `sort_trips(TRIPS, " Rẻ ")` (Bẫy 1) | `"Tiêu chí không hợp lệ: rẻ"` | `"Tiêu chí không hợp lệ: rẻ"` |
| `summary(TRIPS, "đánh giá cao")` (Bẫy 2) | `"đánh giá cao: FT108, FT101, FT102, FT105, FT103, FT110"` | `"đánh giá cao: FT108, FT101, FT102, FT105, FT103, FT110"` |
| `t = list(TRIPS); r = sort_trips(t, "giá tăng")` (Bẫy 3) | `t == TRIPS` và `r is not t` (`True`) | `True` |
| `summary([], "giờ sớm")` (Bẫy 4) | `"Không có chuyến"` | `"Không có chuyến"` |
| `sort_trips([TRIPS[0]], "đánh giá cao")` (Bẫy 4) | `[("FT105", "13:00", 290, 4.6)]`, list mới | `[("FT105", "13:00", 290, 4.6)]`, `is not` là `True` |
| `sort_trips(trips_20k, "giá tăng")` (Bẫy 5) | Khớp thứ tự tăng giá ổn định, `< 2s` | Đạt (235.1 ms, Python 3.10.16, Linux x86_64) |

## 6. Độ phức tạp

- **Thời gian của `sort_trips`:** $O(n \log n)$ ở mọi trường hợp (tốt, trung bình, xấu) vì luôn chia đôi $\log_2 n$ tầng và mỗi tầng trộn hết $n$ phần tử.
- **Bộ nhớ phụ của `sort_trips`:** $O(n)$ (các list con khi cắt lát và list `result` khi trộn; ngăn xếp đệ quy chỉ $O(\log n)$).
- **Ước lượng số phép so sánh với $n = 20{,}000$:**
  - Merge sort: $\approx n \log_2 n = 20{,}000 \times 14.29 \approx 285{,}754$ phép so sánh (thực đo: **235.1 ms**).
  - Insertion sort xấu nhất: $\frac{n(n - 1)}{2} = \frac{20{,}000 \times 19{,}999}{2} = 199{,}990{,}000$ phép so sánh (~**200 triệu**, gấp khoảng **700 lần** Merge sort).
