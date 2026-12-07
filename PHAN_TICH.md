# Phân tích và thiết kế: phát hiện danh sách phát bị lặp vòng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `has_loop_v1(head)` | `head`: `Node \| None` (node đầu danh sách liên kết đơn, không bị sửa đổi) | `bool`: `True` nếu danh sách bị lặp vòng, `False` nếu duyệt tới `None` | - **Bẫy 1 (cuối trỏ về đầu)**: `True`<br>- **Bẫy 2 (node trỏ về chính nó)**: `True`<br>- **Bẫy 3 (`head = None` hoặc 1 node `next = None`)**: `False`<br>- **Bẫy 4 (trùng `value` nhưng không lặp node)**: `False` |
| `has_loop_v2(head)` | `head`: `Node \| None` (không bị sửa đổi) | `bool`: giống hệt `has_loop_v1(head)` | - **Bẫy 1, 2, 3, 4**: giống hệt `has_loop_v1(head)` |
| `count_message(head)` | `head`: `Node \| None` | `str`: `"Danh sách phát có <n> bài."` | - **Bẫy 3 (`head = None`)**: `"Danh sách phát đang trống."`<br>- **Bẫy 3 (1 bài)**: `"Danh sách phát có 1 bài."`<br>- **Bẫy 5 (bị lặp vòng)**: `"Danh sách phát bị lặp vòng, không thể đếm."` |

## 2. Giải pháp 1

Ý tưởng:
Dùng một tập hợp `visited = set()` để lưu **chính đối tượng `Node`** đã đi qua (không lưu `value` nên không nhầm khi hai bài khác node có cùng mã). Khi duyệt từ `head`, nếu gặp một node đã nằm trong `visited` thì kết luận bị lặp vòng (`True`); nếu duyệt tới `None` thì không lặp (`False`).

Hình minh họa (trên ví dụ mục 1 bị lặp về `ZM003`):

```text
ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 --+
                    ^                       |
                    +-----------------------+
visited: {ZM001} -> {ZM001, ZM002} -> ... -> {ZM001..ZM005}
Bước tiếp theo: current = ZM003 đã có trong visited -> trả về True!
```

Mã giả:

```text
HÀM has_loop_v1(head):
    visited <- tập hợp rỗng
    current <- head
    TRONG KHI current KHÁC None:
        NẾU current NẰM TRONG visited:
            TRẢ VỀ True
        thêm current vào visited
        current <- current.next
    TRẢ VỀ False
```

Vì sao giải pháp này luôn dừng:
Danh sách có hữu hạn $n$ node. Ở mỗi bước lặp, `current` hoặc là `None` (dừng trả `False`), hoặc đã có trong `visited` (dừng trả `True`), hoặc là node mới được thêm vào `visited`. Vì chỉ có $n$ node phân biệt, vòng lặp thực hiện tối đa $n + 1$ bước rồi chắc chắn dừng.

## 3. Giải pháp 2

Ý tưởng:
Dùng **hai con trỏ nhanh – chậm (thuật toán Floyd)**: `slow` mỗi bước tiến 1 node (`slow.next`), còn `fast` mỗi bước tiến 2 node (`fast.next.next`). Nếu danh sách không lặp vòng thì `fast` sẽ chạm `None` trước; nếu có vòng lặp thì khi cả hai đã vào trong vòng, `fast` tiến gần `slow` thêm 1 bước sau mỗi lượt và chắc chắn bắt kịp (`slow is fast`).

Hình minh họa (trên ví dụ mục 1 bị lặp về `ZM003`):

```text
Bước 0: slow=ZM001, fast=ZM001
Bước 1: slow=ZM002, fast=ZM003
Bước 2: slow=ZM003, fast=ZM005
Bước 3: slow=ZM004, fast=ZM004  (vì ZM005 -> ZM003 -> ZM004) -> slow is fast -> True!
```

Mã giả:

```text
HÀM has_loop_v2(head):
    slow <- head
    fast <- head
    TRONG KHI fast KHÁC None VÀ fast.next KHÁC None:
        slow <- slow.next
        fast <- fast.next.next
        NẾU slow IS fast:
            TRẢ VỀ True
    TRẢ VỀ False
```

Vì sao giải pháp này luôn dừng:
- Nếu không có vòng: `fast` đi 2 bước mỗi lượt nên chạm `None` sau tối đa $\lceil n / 2 \rceil$ bước.
- Nếu có vòng độ dài $C \ge 1$: khi `slow` vừa bước vào vòng, `fast` đã ở sẵn trong vòng và cách `slow` một khoảng $d < C$. Sau mỗi bước lặp, `fast` tiến 2, `slow` tiến 1 nên khoảng cách theo chiều vòng giảm đi $1$ ($d \to d - 1 \to \dots \to 0$). Do đó sau tối đa $C$ bước kể từ khi `slow` vào vòng, `fast` chắc chắn gặp `slow`.

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | $O(n)$ trung bình | $O(n)$ |
| Bộ nhớ dùng thêm (Big-O) | $O(n)$ | $O(1)$ |
| Luôn dừng? | Luôn dừng (tối đa $n + 1$ bước) | Luôn dừng (tối đa $n$ bước) |
| Dễ đọc, dễ bảo trì | Rất trực quan, dễ hiểu ngay | Ngắn gọn, chuẩn mực |
| Phù hợp với bối cảnh | Tốn thêm RAM để lưu tới `10.000` tham chiếu node trên điện thoại | Rất phù hợp: chỉ tốn 2 biến con trỏ, không tốn thêm bộ nhớ theo `n` |

Với 10.000 bài, số phần tử phải ghi nhớ của từng giải pháp:
- **Giải pháp 1:** phải ghi nhớ **`10.000` phần tử** (10.000 tham chiếu `Node` trong `visited`).
- **Giải pháp 2:** chỉ ghi nhớ **`2` phần tử** (2 biến con trỏ `slow` và `fast`).

Giải pháp được chọn cho `count_message` và lý do:
Chọn **Giải pháp 2 (`has_loop_v2`)** cho `count_message`. Lý do: cả hai giải pháp đều có tốc độ $O(n)$ và luôn dừng, nhưng hàm chạy trực tiếp trên điện thoại mỗi lần mở danh sách phát có thể tới 10.000 bài; Giải pháp 2 chỉ dùng $O(1)$ bộ nhớ phụ (2 con trỏ) thay vì tốn thêm bộ nhớ cho 10.000 node như Giải pháp 1, đồng thời không làm thay đổi danh sách.

## 5. Chạy tay

### Giải pháp 1, danh sách bình thường

Danh sách: `ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> None`.

| Bước | Giá trị các biến |
|---|---|
| Khởi tạo | `visited = {}`, `current = ZM001` |
| 1 | `ZM001` chưa có trong `visited` → `visited = {ZM001}`, `current = ZM002` |
| 2 | `ZM002` chưa có trong `visited` → `visited = {ZM001, ZM002}`, `current = ZM003` |
| 3 | `ZM003` chưa có trong `visited` → `visited = {ZM001, ZM002, ZM003}`, `current = ZM004` |
| 4 | `ZM004` chưa có trong `visited` → `visited = {ZM001, ZM002, ZM003, ZM004}`, `current = ZM005` |
| 5 | `ZM005` chưa có trong `visited` → `visited = {ZM001, ZM002, ZM003, ZM004, ZM005}`, `current = None` → thoát vòng lặp, trả về `False` |

### Giải pháp 1, danh sách bị lặp vòng về ZM003

Danh sách: `ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> ZM003 ...`.

| Bước | Giá trị các biến |
|---|---|
| Khởi tạo | `visited = {}`, `current = ZM001` |
| 1 | `visited = {ZM001}`, `current = ZM002` |
| 2 | `visited = {ZM001, ZM002}`, `current = ZM003` |
| 3 | `visited = {ZM001, ZM002, ZM003}`, `current = ZM004` |
| 4 | `visited = {ZM001, ZM002, ZM003, ZM004}`, `current = ZM005` |
| 5 | `visited = {ZM001, ZM002, ZM003, ZM004, ZM005}`, `current = ZM003` |
| 6 | `current = ZM003` **đã có trong `visited`** → trả về `True` |

### Giải pháp 2, danh sách bình thường

Danh sách: `ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> None`.

| Bước | Giá trị các biến |
|---|---|
| Khởi tạo | `slow = ZM001`, `fast = ZM001` |
| 1 | `slow = ZM002`, `fast = ZM003`, `slow is fast` = `False` |
| 2 | `slow = ZM003`, `fast = ZM005`, `slow is fast` = `False` |
| Kết thúc | `fast.next` là `None` → điều kiện `while` sai → trả về `False` |

### Giải pháp 2, danh sách bị lặp vòng về ZM003

Danh sách: `ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> ZM003 ...`.

| Bước | Giá trị các biến |
|---|---|
| Khởi tạo | `slow = ZM001`, `fast = ZM001` |
| 1 | `slow = ZM002`, `fast = ZM003`, `slow is fast` = `False` |
| 2 | `slow = ZM003`, `fast = ZM005`, `slow is fast` = `False` |
| 3 | `slow = ZM004`, `fast = ZM004` (`ZM005 -> ZM003 -> ZM004`), `slow is fast` = **`True`** → trả về `True` |
