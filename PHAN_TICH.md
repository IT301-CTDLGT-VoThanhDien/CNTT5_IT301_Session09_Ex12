# Phân tích và thiết kế mục Sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về và tác dụng | Trường hợp biên |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit` kiểu `int`, lớn hơn 0 | Tạo đối tượng với lịch sử rỗng | Giới hạn `1` hợp lệ. `0`, `-1`, `2.5`, `"3"` và `bool` gây `ValueError("Giới hạn phải là số nguyên dương")`. |
| `view(product)` | `product` kiểu `str` | Trả về `None` và ghi mã đã chuẩn hóa vào đầu lịch sử | Mã đã có được đưa lên đầu với độ dài lịch sử giữ nguyên. Mã rỗng hoặc chỉ có khoảng trắng được bỏ qua. Với giới hạn `1`, mã hợp lệ vừa xem là phần tử duy nhất. |
| `items()` | Không có tham số | Trả về một `list[str]` mới, từ mã mới nhất đến cũ nhất | Trả về `[]` khi lịch sử rỗng. Sửa danh sách trả về không ảnh hưởng lịch sử. |
| `set_limit(limit)` | `limit` kiểu `int`, lớn hơn 0 | Trả về `None` và cập nhật sức chứa | Khi giảm, chỉ giữ tối đa `limit` mã mới nhất. Khi tăng, giữ mọi mã hiện có. Giới hạn sai gây `ValueError("Giới hạn phải là số nguyên dương")` và lịch sử vẫn giữ nguyên cả nội dung lẫn sức chứa. |
| `clear()` | Không có tham số | Trả về `None` và xóa toàn bộ mã đã lưu | Có thể gọi khi lịch sử đã rỗng. Lượt xem tiếp theo sử dụng giới hạn hiện tại. |

## 2. Thứ tự lưu và cơ chế tự loại bỏ

Deque lưu mã mới nhất bên trái và mã cũ nhất bên phải. Khi đã đầy, `appendleft()` thêm mã bên trái và `maxlen` tự loại mã ở đầu phải. Dùng nhầm `append()` khi đầy sẽ đẩy mã mới nhất hiện có ra khỏi đầu trái và đặt mã vừa xem vào đầu cũ nhất.

## 3. Ghi nhận lượt xem và chạy tay ví dụ

1. Gọi `strip().upper()` để bỏ khoảng trắng ở hai đầu và đổi mã sang chữ hoa. Nếu mã rỗng sau khi chuẩn hóa, kết thúc lượt xem ngay.
2. Gọi `remove(product)` để tìm và xóa bản ghi cũ trong một lần duyệt. Nếu deque không chứa mã, xử lý `ValueError` và tiếp tục.
3. Gọi `appendleft(product)` để đưa mã vừa xem lên đầu. Khi xem lại mã đã có, bước xóa tạo sẵn một chỗ nên độ dài cuối cùng giữ nguyên. Khi xem mã mới lúc deque đầy, mã cũ nhất bị loại tự động.

Chạy tay với giới hạn `3`, bắt đầu từ `[]`.

| Lượt xem | Danh sách sau lượt |
|---|---|
| `"SP01"` | `['SP01']` |
| `"sp02"` | `['SP02', 'SP01']` |
| `" SP03 "` | `['SP03', 'SP02', 'SP01']` |
| `"SP04"` | `['SP04', 'SP03', 'SP02']` |
| `"SP02"` | `['SP02', 'SP04', 'SP03']` |

Ở lượt cuối, xóa `SP02` ở đầu phải để còn `['SP04', 'SP03']`, rồi thêm `SP02` vào đầu trái.

## 4. Thay đổi giới hạn

`deque.maxlen` chỉ đọc. `set_limit` kiểm tra giá trị trước, tạo deque mới với `maxlen=limit`, rồi dùng `islice` để sao chép tối đa `limit` mã đầu tiên từ deque hiện tại. `extend()` giữ nguyên thứ tự của các mã được sao chép. Gán deque mới cho lịch sử sau khi sao chép xong. Ví dụ, giảm `['D', 'C', 'B', 'A']` xuống `2` giữ `['D', 'C']`. Tăng giới hạn lên `3` vẫn giữ `['D', 'C']` và chừa một chỗ cho lượt xem tiếp theo.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Giới hạn `3`, xem `A`, `B`, `C`, `A` | `['A', 'C', 'B']`, dài 3 (bẫy 1) | `['A', 'C', 'B']`, dài 3 |
| Giới hạn `3`, xem `"sp01"`, `" SP01 "`, `"   "`, `""` | `['SP01']` (bẫy 2) | `['SP01']` |
| Giới hạn `1`, xem `A`, `B` | `['B']` (bẫy 3) | `['B']` |
| Giới hạn `4`, xem `A`, `B`, `C`, `D`. Giảm xuống `2`, tăng lên `3`, rồi xem `E`, `F` | Sau khi giảm `['D', 'C']`, sau khi tăng `['D', 'C']`, sau `E` là `['E', 'D', 'C']`, sau `F` là `['F', 'E', 'D']` (bẫy 4) | Lần lượt là `['D', 'C']`, `['D', 'C']`, `['E', 'D', 'C']`, `['F', 'E', 'D']` |
| Khởi tạo với từng giá trị `0`, `-1`, `2.5`, `"3"` | Cả bốn lần đều gây `ValueError` với thông báo `Giới hạn phải là số nguyên dương` (bẫy 5) | Bốn lần nhận `ValueError('Giới hạn phải là số nguyên dương')` |
| Giới hạn `2`, xem `A`, `B`. Thử đổi sang từng giá trị `0`, `-1`, `2.5`, `"3"`, rồi xem `C` | Bốn lỗi `ValueError` với thông báo `Giới hạn phải là số nguyên dương`. Sau mỗi lỗi vẫn là `['B', 'A']`. Sau `C` là `['C', 'B']` (bẫy 5) | Bốn lần nhận `ValueError('Giới hạn phải là số nguyên dương')`, mỗi lần danh sách là `['B', 'A']`. Sau `C` là `['C', 'B']`. |
| Giới hạn `20`, xem 200.000 mã `SP{k % 50}` với `k` từ `0` đến `199999` | Dài `20`, hai mã đầu là `['SP49', 'SP48']`, mã cuối là `SP30`. Thời gian dưới 2 giây (bẫy 5) | Dài `20`, hai mã đầu là `['SP49', 'SP48']`, mã cuối là `SP30`. Đo vòng lặp bằng `perf_counter()` được `0,205` giây. |
| Giới hạn `2`, xem `A`, gọi `clear()`, rồi xem `B`, `C`, `D` | Sau khi xóa là `[]`, sau khi xem tiếp là `['D', 'C']` | `[]`, sau đó `['D', 'C']` |

## 6. Độ phức tạp

Gọi `N` là giới hạn hiện tại, `m` là số mã đang lưu với `m ≤ N`, `L` là độ dài mã đầu vào và `K` là giới hạn mới.

| Phương thức | Thời gian | Giải thích |
|---|---|---|
| `view` | `O(N)` theo số mã, với độ dài mã được xem là cố định | Chuẩn hóa tốn `O(L)`. `remove` tìm tuyến tính và có thể dịch các phần tử để xóa mã ở giữa. `appendleft` và tự loại phần tử ở đầu đối diện tốn `O(1)`. |
| `items` | `O(m)`, tối đa `O(N)` | Sao chép `m` mã theo thứ tự duyệt từ trái sang phải. |
| `set_limit` | `O(m)`, tối đa `O(N)` theo giới hạn trước khi đổi | Chép `min(m, K)` mã vào deque mới. Khi deque cũ được giải phóng, nó nhả `m` tham chiếu. |
| `clear` | `O(m)`, tối đa `O(N)` | Nhả tham chiếu tới từng mã đang lưu. |

Nếu mã nằm ở vị trí thứ `i` tính từ đầu trái, `remove` kiểm tra tối đa `i` phần tử. Nếu mã vắng mặt, nó kiểm tra cả `m` phần tử. Với giới hạn `20`, 200.000 lượt xem cần tối đa 4.000.000 lần kiểm tra mã trong deque. Test quay vòng qua 50 mã, nên sau khi lịch sử đầy, mã sắp xem đã bị loại khỏi nhóm 20 mã gần nhất. Như vậy test chạy được trường hợp quét đủ 20 phần tử trong hầu hết các lượt, với cùng giới hạn mặc định nêu trong đề. Lịch sử nhỏ và mã ngắn giúp chi phí mỗi lượt xem thấp.

Nếu lưu bằng list theo thứ tự mới nhất trước, `insert(0, product)` phải dịch `m` tham chiếu kể cả khi thêm mã mới, nên tốn `O(m)`. Nếu dùng `pop(0)`, thao tác đó cũng dịch các phần tử còn lại. Vì các thao tác ở hai đầu `deque` có chi phí `O(1)`, deque phù hợp với thao tác thêm mới nhất và bỏ cũ nhất. Cả hai cấu trúc vẫn có chi phí `O(N)` trong trường hợp xấu nhất khi phải tìm mã trùng. Lịch sử lưu tối đa `N` mã.
