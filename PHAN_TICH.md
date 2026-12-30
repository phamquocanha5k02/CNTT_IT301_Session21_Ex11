# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `window_totals` | `nightly: list[int]`, `k: int` | `list[int]` dài `len(nightly) - k + 1`, phần tử `d` là tổng `k` đêm từ ngày `d` | `k <= 0`: `ValueError("số đêm phải lớn hơn 0")`; `k > len(nightly)` hoặc `nightly == []`: `[]`; `k == 1`: bản sao giá từng đêm; `k == n`: `[sum(nightly)]` |
| `cheapest_stay` | `nightly: list[int]`, `k: int` | `tuple[int, int]` `(best_day, best_total)` của kỳ nghỉ rẻ nhất | Bằng giá: trả `best_day` **nhỏ nhất (sớm nhất)**; `k > len(nightly)` hoặc rỗng: `None`; `k <= 0`: `ValueError("số đêm phải lớn hơn 0")` |
| `stays_within` | `nightly: list[int]`, `k: int`, `budget: int` | `list[int]` các ngày nhận phòng tăng dần có `total <= budget` | Không kỳ nào đạt hoặc `k > len(nightly)`: `[]`; đúng bằng `budget` vẫn lấy; `k <= 0`: `ValueError("số đêm phải lớn hơn 0")` |
| `stay_report` | `nightly: list[int]`, `k: int`, `budget: int` | `list[str]` 2 dòng: `<k> đêm rẻ nhất: ...` và `Vừa ngân sách <budget>: ...` | Không đủ đêm (`k > len(nightly)`): `["<k> đêm: bảng giá chỉ có <n> đêm"]`; không kỳ nào vừa ngân sách: dòng 2 ghi `nhận ngày không có ngày nào`; `k <= 0`: `ValueError` |

## 2. Quy trình bốn bước

1. **Lời giải tính lại từ đầu (vét cạn):** Với mỗi ngày nhận phòng `d` từ `0` đến `n - k`, cộng lại toàn bộ `k` đêm `nightly[d] + ... + nightly[d + k - 1]` mất $O(k)$ mỗi cửa sổ.
2. **Nhận diện phần việc lặp thừa:** Hai kỳ nghỉ liền nhau `[d .. d + k - 1]` và `[d + 1 .. d + k]` có chung `k - 1` đêm ở giữa (`d + 1 .. d + k - 1`); cộng lại toàn bộ `k - 1` đêm này ở mỗi bước là dư thừa.
3. **Kỹ thuật bỏ phần lặp:** Dùng **cửa sổ trượt kích thước cố định `k`**: tính tổng `k` đêm đầu một lần, sau đó mỗi lần trượt sang phải chỉ cộng thêm 1 đêm mới vào (`nightly[i]`) và trừ đi 1 đêm cũ vừa rời cửa sổ (`nightly[i - k]`).
4. **Cách đối chiếu:** Viết kiểm thử tự động so sánh kết quả của `window_totals`, `cheapest_stay`, `stays_within` với công thức cộng trực tiếp `sum(a[i:i+k])` trên hàng trăm bộ dữ liệu ngẫu nhiên và kiểm tra tay các biên (`k = 1`, `k = n`, `k > n`, bằng giá).

## 3. Giải thuật window_totals và lưu đồ

- **B1:** Nếu `k <= 0`, ném `ValueError("số đêm phải lớn hơn 0")`.
- **B2:** Nếu `k > len(nightly)`, trả về `[]`.
- **B3:** Tính tổng cửa sổ đầu tiên `current_total = sum(nightly[:k])`, khởi tạo `totals = [current_total]`.
- **B4:** Duyệt `i` từ `k` đến `len(nightly) - 1`:
  - Cập nhật `current_total = current_total + nightly[i] - nightly[i - k]`.
  - Đưa `current_total` vào `totals`.
- **B5:** Trả về `totals`.

```text
[nightly, k]
     |
     v
 k <= 0 ? ---(Đúng)---> ValueError("số đêm phải lớn hơn 0")
     | (Sai)
     v
k > len(nightly)? ---(Đúng)---> Trả về []
     | (Sai)
     v
current_total = sum(nightly[:k])
totals = [current_total], i = k
     |
     v
i < len(nightly)? ---(Sai)---> Trả về totals
     | (Đúng)
     v
current_total += nightly[i] - nightly[i - k]
totals.append(current_total); i += 1
     |______________________________^
```

## 4. Chạy tay k = 3

Bảng giá 14 đêm: `nightly = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]`.
Khởi tạo cửa sổ đầu (`0..2`, ngày nhận phòng `0`): `800 + 800 + 950 = 2550`.

| i | Thêm nightly[i] | Bớt nightly[i - 3] | Tổng mới | Ngày nhận phòng |
|---|---|---|---|---|
| `3` | `1200` | `800` (`nightly[0]`) | `2550 + 1200 - 800 = 2950` | `1` |
| `4` | `1200` | `800` (`nightly[1]`) | `2950 + 1200 - 800 = 3350` | `2` |
| `5` | `800` | `950` (`nightly[2]`) | `3350 + 800 - 950 = 3200` | `3` |
| `6` | `750` | `1200` (`nightly[3]`) | `3200 + 750 - 1200 = 2750` | `4` |
| `7` | `750` | `1200` (`nightly[4]`) | `2750 + 750 - 1200 = 2300` | `5` |
| `8` | `800` | `800` (`nightly[5]`) | `2300 + 800 - 800 = 2300` | `6` |

*(Ngày `5` và ngày `6` cùng đạt mức thấp nhất `2300`; nhờ phép so sánh `<` nghiêm ngặt, `cheapest_stay` giữ ngày sớm nhất là `5`.)*

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bẫy 1 (bằng giá): `cheapest_stay([500, 300, 300, 500, 300, 300], 2)` | `(1, 600)` (chọn ngày 1 sớm hơn ngày 4) | `(1, 600)` |
| Bẫy 2 (`k > n`): `stay_report(NIGHTLY_14, 15, 9999)` | `["15 đêm: bảng giá chỉ có 14 đêm"]` | `["15 đêm: bảng giá chỉ có 14 đêm"]` |
| Bẫy 2 (rỗng): `window_totals([], 2)` và `cheapest_stay([], 2)` | `[]` và `None` | `[]` và `None` |
| Bẫy 3 (`k <= 0`): `window_totals(NIGHTLY_14, 0)` | `ValueError("số đêm phải lớn hơn 0")` | `ValueError("số đêm phải lớn hơn 0")` |
| Bẫy 4 (`k = 1` & `k = n`): `cheapest_stay(NIGHTLY_14, 14)` | `(0, 13150)` | `(0, 13150)` |
| Bẫy 5 (dữ liệu lớn): `cheapest_stay(a_365000, 90000)` | Hoàn thành `< 2s`, trả `(day, total)` hợp lệ | Xong trong `< 0.1s` (pytest xanh `6 passed in 0.08s`) |

## 6. Độ phức tạp, số phép cộng

- **Cách tính lại từ đầu:** Thời gian $O((n - k + 1) \cdot k)$. Với $n = 365\,000, k = 90\,000$: có $365\,000 - 90\,000 + 1 = 275\,001$ kỳ nghỉ, mỗi kỳ cộng $k - 1 = 89\,999$ lần $\Rightarrow$ cần $275\,001 \times 89\,999 = 24\,749\,814\,999 \approx 2{,}475 \times 10^{10}$ phép cộng.
- **Cửa sổ trượt (`window_totals`):** Thời gian $O(n)$, không gian lưu danh sách tổng $O(n - k + 1)$. Với $n = 365\,000, k = 90\,000$: cửa sổ đầu cần $89\,999$ phép cộng, $275\,000$ bước trượt tiếp theo mỗi bước chỉ cần `1` phép cộng (và `1` phép trừ) $\Rightarrow$ tổng cộng chỉ **$364\,999$ phép cộng** (giảm hơn **67.800 lần**).
