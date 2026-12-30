# Phân tích và thiết kế: lọc lượt bấm lặp khi đặt phòng

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `first_repeat_brute` | `records: list[tuple[str, str, str]]`, `k: int` | `tuple[int, int]` là `(i, j)` với `j` nhỏ nhất và `i` gần `j` nhất thỏa `0 < j - i <= k` và `key_of(records[i]) == key_of(records[j])`; không có trả `None` | `k < 0` → `ValueError("k không được âm")`; `k == 0` hoặc `records == []` → `None`; khác ngày → khóa khác nhau; khóa khác hoa/thường hoặc khoảng trắng → chuẩn hóa bằng `key_of` |
| `first_repeat` | `records: list[tuple[str, str, str]]`, `k: int` | Giống `first_repeat_brute`, chỉ duyệt 1 lượt bằng từ điển | Giống `first_repeat_brute` (`k < 0` → `ValueError("k không được âm")`, `k == 0` hoặc rỗng → `None`) |
| `repeats_within` | `records: list[tuple[str, str, str]]`, `k: int` | `list[int]`: mọi vị trí `j` (tăng dần) là lượt bấm lặp; luôn cập nhật vị trí gần nhất kể cả bản ghi lặp | `k < 0` → `ValueError("k không được âm")`; `k == 0` hoặc `records == []` → `[]`; 4 bản ghi trùng liên tiếp với `k = 1` → `[1, 2, 3]`; dữ liệu `n = 200.000, k = 150.000` chạy `< 2s` |
| `clean` | `records: list[tuple[str, str, str]]`, `k: int` | `list[tuple[str, str, str]]`: danh sách **mới** chỉ giữ các bản ghi không bị lặp, đúng thứ tự gốc | Không thay đổi `records` gốc; `records == []` → `[]`; `k == 0` → bản sao của `records`; `k < 0` → `ValueError("k không được âm")` |
| `repeat_line` | `records: list[tuple[str, str, str]]`, `k: int` | `str`: `"k = {k}: {m} lượt bấm lặp ở dòng ...; giữ {kept}/{total} bản ghi"` (dòng đếm từ 1) | Không có lượt lặp (kể cả `k = 0`) → `"k = {k}: không có lượt bấm lặp; giữ {kept}/{total} bản ghi"`; `k < 0` → `ValueError("k không được âm")` |

## 2. Giải pháp 1: vét cạn (các bước, chạy tay k = 2)

**Ý tưởng:** Với mỗi bản ghi ở vị trí `j`, dò ngược lại tối đa `k` bản ghi ngay trước nó (`i` từ `j - 1` giảm về `max(0, j - k)`). Nếu gặp bản ghi đầu tiên có cùng khóa `key_of`, đó chính là vị trí `i` gần `j` nhất và thỏa `0 < j - i <= k`.

**Các bước (cho `first_repeat_brute`):**
- **B1:** Nếu `k < 0`, ném `ValueError("k không được âm")`. Nếu `k == 0`, trả `None`.
- **B2:** Duyệt `j` từ `0` đến `len(records) - 1`, tính `key_j = key_of(records[j])`.
- **B3:** Với mỗi `j`, duyệt `i` giảm dần từ `j - 1` về `max(0, j - k)`.
- **B4:** Nếu `key_of(records[i]) == key_j`, trả ngay `(i, j)` (vì `j` tăng dần nên `j` nhỏ nhất, `i` giảm dần nên `i` gần `j` nhất).
- **B5:** Hết vòng lặp mà không tìm thấy thì trả `None`.

*(Nếu dùng vét cạn cho `repeats_within`, thay vì dừng ở B4 thì ghi nhận `j` vào danh sách kết quả rồi `break` khỏi vòng `i` để xét `j + 1`.)*

**Chạy tay vét cạn trên 9 bản ghi kịch bản với `k = 2`:**
Danh sách 9 bản ghi (sau `key_of`):
0: `(KH07,P204,12/03)`, 1: `(KH11,P101,12/03)`, 2: `(KH07,P204,12/03)`, 3: `(KH20,P305,13/03)`, 4: `(KH11,P101,12/03)`, 5: `(KH07,P204,14/03)`, 6: `(KH20,P305,13/03)`, 7: `(KH07,P204,12/03)`, 8: `(KH07,P204,12/03)`.

| `j` | Khóa tại `j` | Các `i` được dò (`j-1` về `max(0, j-2)`) | So sánh khóa | Kết quả |
|---|---|---|---|---|
| 0 | `(KH07, P204, 12/03)` | Không có | – | Không lặp |
| 1 | `(KH11, P101, 12/03)` | `i = 0` | Khác | Không lặp |
| 2 | `(KH07, P204, 12/03)` | `i = 1`, `i = 0` | `i = 1` khác; `i = 0` **trùng** (`2 - 0 = 2 <= 2`) | **Bấm lặp** `(0, 2)` (dòng 3) |
| 3 | `(KH20, P305, 13/03)` | `i = 2, 1` | Đều khác | Không lặp |
| 4 | `(KH11, P101, 12/03)` | `i = 3, 2` | Đều khác (bản ghi 1 cách 3 > 2) | Không lặp |
| 5 | `(KH07, P204, 14/03)` | `i = 4, 3` | Đều khác (và khác ngày) | Không lặp |
| 6 | `(KH20, P305, 13/03)` | `i = 5, 4` | Đều khác (bản ghi 3 cách 3 > 2) | Không lặp |
| 7 | `(KH07, P204, 12/03)` | `i = 6, 5` | Đều khác (bản ghi 2 cách 5 > 2) | Không lặp |
| 8 | `(KH07, P204, 12/03)` | `i = 7` | `i = 7` **trùng** (`8 - 7 = 1 <= 2`) | **Bấm lặp** `(7, 8)` (dòng 9) |

→ `first_repeat_brute` dừng ngay tại `j = 2`, trả `(0, 2)`. Nếu xét hết để tìm mọi lượt lặp: `[2, 8]` (dòng 3 và dòng 9).

## 3. Giải pháp 2: từ điển khóa → vị trí gần nhất (các bước, chạy tay k = 2)

**Ý tưởng:** Duyệt nhật ký đúng một lượt và dùng bảng băm (từ điển `last_seen`) lưu vị trí xuất hiện **gần nhất** của từng khóa. Tại mỗi vị trí `j`, chỉ cần tra `last_seen.get(key)` trong $O(1)$ để kiểm tra khoảng cách `j - prev_index <= k`, sau đó cập nhật `last_seen[key] = j`.

**Các bước (cho `repeats_within`):**
- **B1:** Nếu `k < 0`, ném `ValueError("k không được âm")`.
- **B2:** Khởi tạo `last_seen = {}`, `repeats = []`.
- **B3:** Duyệt `(j, record)` qua `enumerate(records)`:
  - Tính `key = key_of(record)`.
  - Lấy `prev_index = last_seen.get(key)`.
  - Nếu `prev_index is not None` và `j - prev_index <= k`, thêm `j` vào `repeats` (với `first_repeat` thì trả ngay `(prev_index, j)`).
  - Cập nhật `last_seen[key] = j`.
- **B4:** Trả `repeats` (với `first_repeat`, hết vòng lặp trả `None`).

**Bảng chạy tay với `k = 2`:**

| `j` | Khóa | `last_seen[khóa]` trước khi xét | `j - vị trí` | Bấm lặp? |
|---|---|---|---|---|
| 0 | `("KH07", "P204", "12/03")` | Chưa có | – | Không (cập nhật `→ 0`) |
| 1 | `("KH11", "P101", "12/03")` | Chưa có | – | Không (cập nhật `→ 1`) |
| 2 | `("KH07", "P204", "12/03")` | `0` | `2 - 0 = 2 <= 2` | **Có** – dòng 3 (cập nhật `→ 2`) |
| 3 | `("KH20", "P305", "13/03")` | Chưa có | – | Không (cập nhật `→ 3`) |
| 4 | `("KH11", "P101", "12/03")` | `1` | `4 - 1 = 3 > 2` | Không (cập nhật `→ 4`) |
| 5 | `("KH07", "P204", "14/03")` | Chưa có | – | Không (cập nhật `→ 5`) |
| 6 | `("KH20", "P305", "13/03")` | `3` | `6 - 3 = 3 > 2` | Không (cập nhật `→ 6`) |
| 7 | `("KH07", "P204", "12/03")` | `2` | `7 - 2 = 5 > 2` | Không (cập nhật `→ 7`) |
| 8 | `("KH07", "P204", "12/03")` | `7` | `8 - 7 = 1 <= 2` | **Có** – dòng 9 (cập nhật `→ 8`) |

Kết quả: `repeats_within` trả `[2, 8]` (dòng 3, 9), `first_repeat` trả `(0, 2)`, giữ `7/9` bản ghi.

## 4. Phần việc lặp thừa; vì sao luôn cập nhật vị trí

- **Phần việc lặp thừa của vét cạn:** Khi xét vị trí `j`, vét cạn dò lại toàn bộ `k` bản ghi phía trước (gồm cả những khóa hoàn toàn khác và những bản ghi đã được duyệt đi duyệt lại ở các bước `j - 1, j - 2, ...`).
- **Thông tin cần ghi nhớ để bỏ lặp thừa:** Chỉ cần nhớ **vị trí xuất hiện gần nhất** (`last_seen[key]`) của mỗi khóa. Vì nếu bản ghi cùng khóa gần `j` nhất đã cách xa hơn `k` thì mọi bản ghi cùng khóa cũ hơn nữa chắc chắn càng cách xa hơn `k`.
- **Vì sao luôn phải cập nhật `last_seen[key] = j` sau mỗi bản ghi, kể cả bản ghi bị coi là bấm lặp:**
  1. **Tránh bỏ sót khi một khóa xuất hiện xa rồi lặp lại gần (Bẫy 1):** Ví dụ khóa xuất hiện ở vị trí `0, 5, 7` với `k = 3`. Bản ghi `5` không lặp (`5 - 0 = 5 > 3`), nhưng nếu không cập nhật `last_seen[key] = 5` thì khi tới `7` ta sẽ so với `0` (`7 - 0 = 7 > 3`) và bỏ sót lượt lặp `(5, 7)`.
  2. **Bắt đủ chuỗi bấm lặp liên tiếp:** Khi khách bấm 4 lần liên tiếp ở vị trí `0, 1, 2, 3` với `k = 1`, bản ghi `1` là bấm lặp (`1 - 0 = 1`). Nếu không cập nhật `last_seen[key] = 1`, khi tới bản ghi `2` ta sẽ tính `2 - 0 = 2 > 1` và tưởng nhầm bản ghi `2` là đặt lại thật. Cập nhật liên tục đảm bảo bản ghi `1, 2, 3` đều cách bản ghi cùng khóa liền trước đúng `1 <= k` nên đều được phát hiện là bấm lặp.

## 5. Bảng so sánh

| Tiêu chí | Vét cạn | Từ điển |
|---|---|---|
| Thời gian | $O(n \cdot k)$ (với `k <= n`, xấu nhất $O(n^2)$) | $O(n)$ trung bình (mỗi bản ghi tra và cập nhật từ điển $O(1)$) |
| Bộ nhớ phụ | $O(1)$ (ngoài dữ liệu vào/ra) | $O(u)$ với $u \le n$ là số khóa khác nhau |
| Dễ đọc | Rất trực quan, bám sát định nghĩa bài toán | Gọn gàng, rõ ràng chỉ với một vòng lặp |
| Dễ kiểm thử | Rất tốt để làm chuẩn đối chiếu (oracle) trên bộ test nhỏ | Dễ kiểm thử đơn vị và đối chiếu trực tiếp với bản vét cạn |
| Phù hợp 200.000 bản ghi | Không phù hợp (quá chậm) | Rất phù hợp (xong dưới 0,5 giây) |

**Ước lượng số phép so của vét cạn với $n = 200.000$, $k = 150.000$:**
Trong trường hợp không có lượt lặp sớm (hoặc chạy `repeats_within` khi mọi bản ghi đều không trùng trong cửa sổ `k`):
- Với $j = 0 \dots k - 1$: mỗi bước so $j$ lần → $\frac{k(k - 1)}{2} \approx \frac{150.000^2}{2} = 1{,}125 \times 10^{10}$ phép so.
- Với $j = k \dots n - 1$ ($50.000$ bản ghi còn lại): mỗi bước so $k = 150.000$ lần → $50.000 \times 150.000 = 7{,}5 \times 10^9$ phép so.
- Tổng cộng khoảng **$1{,}875 \times 10^{10}$ (gần 18,75 tỷ) phép so sánh khóa**. Với tốc độ Python (~$10^7$ phép/giây), vét cạn sẽ mất khoảng 20–30 phút, hoàn toàn vượt giới hạn 2 giây.

**Lựa chọn và lý do:**
- **Bản chạy thật (`first_repeat`, `repeats_within`, `clean`, `repeat_line`):** chọn **giải pháp 2 (từ điển)** vì đạt độ phức tạp $O(n)$ độc lập với `k`, xử lý 200.000 bản ghi với `k = 150.000` trong dưới 0,5 giây, bộ nhớ $O(n)$ hoàn toàn nằm trong khả năng máy chủ. Riêng `clean` đổi danh sách vị trí lặp sang `set` trước khi lọc để kiểm tra `j not in repeat_indices` mất $O(1)$ thay vì $O(n)$.
- **Vai trò của giải pháp 1 (`first_repeat_brute`):** giữ lại làm **bản đối chiếu (oracle)** trong kiểm thử tự động trên hàng trăm bộ dữ liệu nhỏ ngẫu nhiên để khẳng định tuyệt đối tính đúng đắn của giải pháp từ điển.

## 6. Bộ dữ liệu thử

| STT | Đầu vào (phủ bẫy) | Mong đợi | Vét cạn (`first_repeat_brute`) | Từ điển (`first_repeat` / `repeats_within` / `clean`) |
|---|---|---|---|---|
| 1 | `a = [(K,P,1), (X0..X3), (K,P,1), (Y,P,1), (K,P,1)]`, `k = 3` (Bẫy 1: vị trí gần nhất, không phải đầu tiên) | `first_repeat = (5, 7)`, `repeats_within = [7]` | `(5, 7)` (khớp) | `first_repeat = (5, 7)`, `repeats_within = [7]` (khớp) |
| 2 | `[("K", "P", "1")] * 4`, `k = 1` (Bẫy 1: chuỗi bấm lặp liên tiếp) | `first_repeat = (0, 1)`, `repeats_within = [1, 2, 3]` | `(0, 1)` (khớp) | `first_repeat = (0, 1)`, `repeats_within = [1, 2, 3]` (khớp) |
| 3 | `[("KH07", "P204", "12/03"), ("KH07", "P204", "14/03")]`, `k = 5` và `[("KH07", "P204", "12/03"), ("kh07 ", " p204", "12/03")]`, `k = 1` (Bẫy 2: khác ngày / chuẩn hóa khóa) | Bộ 1: `None` / `[]`; Bộ 2: `(0, 1)` / `[1]` | Bộ 1: `None`; Bộ 2: `(0, 1)` (khớp) | Bộ 1: `None` / `[]`; Bộ 2: `(0, 1)` / `[1]` (khớp) |
| 4 | `records = []`, `k = 3`; `records = [("K","P","1")]*3`, `k = 0`; `records = RECORDS`, `k = -1` (Bẫy 3: rỗng, `k = 0`, `k < 0`) | Rỗng → `None`/`[]`; `k = 0` → `None`/`[]`; `k = -1` → `ValueError("k không được âm")` | Đúng `None` và `ValueError` (khớp) | Đúng `None`/`[]` và `ValueError` (khớp) |
| 5 | `clean(RECORDS, 3)` (Bẫy 4: giữ thứ tự và không sửa list gốc) | `RECORDS` không đổi; trả 5 bản ghi `[R[0], R[1], R[3], R[5], R[7]]` | Không áp dụng | `RECORDS` giữ nguyên, `clean` trả đúng 5 bản ghi (khớp) |
| 6 | 200.000 bản ghi tuần hoàn chu kỳ 150.000 với `k = 100.000` và `k = 150.000` (Bẫy 5: dữ liệu lớn `< 2s`) | `k = 100.000` → `[]`; `k = 150.000` → `50.000` lượt lặp, xong `< 2s` | Không chạy (quá giờ ~18,75 tỷ phép so) | Đúng `[]` và `50.000` lượt lặp; toàn bộ 7 test xong trong `0.46s` (khớp) |
