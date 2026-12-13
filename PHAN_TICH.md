# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái sang phải) | Trả về |
|---|---|---|
| add("YC01") | [YC01] | Không |
| add("YC02") | [YC01, YC02] | Không |
| add("YC03") | [YC01, YC02, YC03] | Không |
| add_urgent("GAP1") | [YC01, YC02, YC03, GAP1] | Không |
| serve() lần 1 | [YC01, YC02, YC03] | GAP1 |
| serve() lần 2 | [YC01, YC02] | YC03 |
| serve() lần 3 | [YC01] | YC02 |
| add("YC04") | [YC01, YC04] | Không |
| serve() lần 4 | [YC01] | YC04 |
| serve() lần 5 | [] | YC01 |
| serve() lần 6 | [] | Lỗi IndexError: pop from an empty deque |

ADT đang hoạt động: Ngăn xếp (Stack, vào sau ra trước LIFO) vì cả thêm và lấy đều thao tác ở cùng đầu phải (append và pop).

## 2. Vì sao GAP1 vẫn ra đầu tiên

Vì trong kịch bản mẫu, GAP1 tình cờ được thêm sau cùng ngay trước khi gọi serve(), nên nằm ở đầu phải của deque và bị pop() lấy ra trước. Nếu thêm một yêu cầu thường (như YC04) sau GAP1 ở mã cũ thì YC04 sẽ nằm sau GAP1 ở bên phải và bị phục vụ trước, còn GAP1 phải chờ.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

Sửa add_urgent thành self.waiting.appendleft(code) (thêm vào đầu trái) và serve thành self.waiting.popleft() (lấy ở đầu trái).
Với hai yêu cầu gấp G1 rồi G2: G1 vào đầu trái trước, sau đó G2 vào đầu trái đứng trước G1 ([G2, G1, ...]), nên G2 được phục vụ trước G1. Cách này đúng đặc tả (nhiều yêu cầu gấp thì cái đến sau đứng trước).

## 4. Hàng rỗng

Trong serve(), kiểm tra if not self.waiting: return None trước khi gọi popleft().
Không nên ghi None vào recent vì None nghĩa là không có khách nào được phục vụ; nếu ghi vào sẽ đẩy mất các mã yêu cầu thật ra khỏi danh sách 3 yêu cầu gần nhất.

## 5. recent với maxlen

Khi recent (deque với maxlen = 3) đã đủ 3 mã và gọi appendleft(code) thêm mã mới nhất vào đầu trái, mã nằm ở đầu phải (mã cũ nhất trong 3 mã) sẽ tự động bị đẩy ra và loại bỏ.
Nếu đổi sang dùng append(code) (thêm mã mới nhất vào cuối phải), để recent_list() vẫn trả về thứ tự mới nhất trước thì phải đảo ngược lại, ví dụ return list(reversed(self.recent)).

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: serve(), recent_list() | Trả None, recent_list là [] | Trả None, recent_list là [] |
| Chỉ yêu cầu gấp: add_urgent(G1, G2), serve() 2 lần | Phục vụ [G2, G1], recent_list [G1, G2] | Phục vụ [G2, G1], recent_list [G1, G2] |
| Phục vụ 5 lượt: add(A..E), serve() 5 lần | recent_list là [E, D, C] | recent_list là [E, D, C] |
| Xen kẽ: add(A, B), serve(), add_urgent(G1), add(C), serve() 3 lần | Phục vụ [A, G1, B, C], recent_list [C, B, G1] | Phục vụ [A, G1, B, C], recent_list [C, B, G1] |

## 7. Big-O sau khi sửa

| Thao tác | Big-O thời gian | Lý do |
|---|---|---|
| add(code) | O(1) | Thêm vào đầu phải của deque bằng append |
| add_urgent(code) | O(1) | Thêm vào đầu trái của deque bằng appendleft |
| serve() | O(1) | Kiểm tra rỗng, lấy đầu trái bằng popleft và ghi recent bằng appendleft |
| recent_list() | O(1) | Chuyển deque có tối đa 3 phần tử cố định (maxlen = 3) sang list |
