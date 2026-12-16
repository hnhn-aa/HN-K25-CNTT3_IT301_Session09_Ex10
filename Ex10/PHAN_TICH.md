
# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm           | Đầu vào (kiểu dữ liệu)    | Trả về khi hợp lệ                                  | Trả về trong các bẫy                                                                                                                                                                                                                                                                                                                                         |
| -------------- | ------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| check_tags     | text (str): mô tả sản phẩm. | None                                                   | str (lỗi đầu tiên): Bẫy 1 trả về lỗi không khớp vị trí 14 và 8; Bẫy 2 trả về lỗi thiếu thẻ mở vị trí 12; Bẫy 3a trả về lỗi không khớp vị trí 28 và 15; Bẫy 3b trả về lỗi thẻ mở vị trí 7 chưa đóng; Bẫy 4 (thẻ tự đóng, chữ hoa) trả về None; Bẫy 5 (20.000 thẻ lồng sâu) dùng vòng lặp, trả về None. |
| review_message | text (str): mô tả sản phẩm. | str: "Hợp lệ (k thẻ)." (tính cả thẻ tự đóng). | str: "Từ chối: " kèm dòng lỗi từ check_tags (tương ứng các bẫy 1, 2, 3a, 3b).                                                                                                                                                                                                                                                                         |

## 2. Ngăn xếp lưu gì; chạy tay

Ngăn xếp lưu bộ (ten_the_thuong, vi_tri) của thẻ mở (tên thẻ chuyển về chữ thường để đối chiếu và báo lỗi, vị trí là chỉ số dấu mở ngoặc nhọn). Thẻ tự đóng bỏ qua; thẻ đóng giữ nguyên dạng gốc để in lỗi.

Chạy tay chuỗi gồm thẻ mở b, chữ "Giảm ", thẻ mở i, chữ "50%", thẻ đóng b, thẻ đóng i:

| Thẻ (vị trí)    | Ngăn xếp sau thẻ                                                                                                   |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| thẻ mở b (0)     | [('b', 0)]                                                                                                            |
| thẻ mở i (8)     | [('b', 0), ('i', 8)]                                                                                                  |
| thẻ đóng b (14) | Không khớp đỉnh ('i', 8), dừng và báo lỗi thẻ đóng b ở vị trí 14 không khớp thẻ mở i ở vị trí 8. |

## 3. Ba kiểu sai và ba thông báo

- Thừa ngoặc đóng (ngăn xếp rỗng): gặp thẻ đóng khi stack rỗng, báo thẻ đóng ở vị trí X không có thẻ mở.
- Ngoặc đóng không khớp đỉnh (lồng sai thứ tự): gặp thẻ đóng khác tên đỉnh stack, báo thẻ đóng ở vị trí X không khớp thẻ mở ở vị trí Y.
- Thiếu ngoặc đóng (ngăn xếp còn phần tử): duyệt hết chuỗi nhưng stack chưa rỗng, báo thẻ mở ở vị trí Y chưa đóng.

## 4. Thẻ chưa đóng: báo thẻ nào

- Báo thẻ mở sau cùng (đỉnh ngăn xếp): theo nguyên tắc LIFO, thẻ mở sau cùng ở lớp lồng sâu nhất phải đóng trước tiên, giúp chỉ đúng điểm thiếu đầu tiên để sửa.
- Phản ví dụ đếm số lượng: chuỗi mở b, mở i, đóng b, đóng i có số thẻ mở và đóng bằng nhau nhưng vẫn sai thứ tự lồng.
- Mở rộng thuộc tính (như thẻ mở a có href): sửa hàm find_tags để nhận diện thuộc tính và chỉ trích xuất tên thẻ trước khoảng trắng để đưa vào stack; giữ nguyên logic ngăn xếp và mẫu thông báo lỗi.

## 5. Bộ dữ liệu thử

| Mô tả                                                                  | Kết quả mong đợi                                                             | Kết quả chạy thật                                                            |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Chuỗi hợp lệ gồm cặp b, cặp i, cặp ul và li (7 thẻ)             | Hợp lệ (7 thẻ).                                                               | Hợp lệ (7 thẻ).                                                               |
| Chuỗi lồng sai thứ tự (mở b, mở i, đóng b, đóng i)             | Từ chối: Thẻ đóng b ở vị trí 14 không khớp thẻ mở i ở vị trí 8    | Từ chối: Thẻ đóng b ở vị trí 14 không khớp thẻ mở i ở vị trí 8    |
| Chuỗi chứa dấu nhỏ hơn "Giá < 100k" và thẻ đóng u thừa        | Từ chối: Thẻ đóng u ở vị trí 12 không có thẻ mở                      | Từ chối: Thẻ đóng u ở vị trí 12 không có thẻ mở                      |
| Chuỗi có thẻ mở B hoa, thẻ tự đóng br và thẻ đóng b thường | Hợp lệ (3 thẻ).                                                               | Hợp lệ (3 thẻ).                                                               |
| Chuỗi mở ul, mở hai thẻ li liên tiếp không đóng rồi đóng ul  | Từ chối: Thẻ đóng ul ở vị trí 28 không khớp thẻ mở li ở vị trí 15 | Từ chối: Thẻ đóng ul ở vị trí 28 không khớp thẻ mở li ở vị trí 15 |
| Chuỗi mở thẻ b, mở thẻ i rồi kết thúc không đóng              | Từ chối: Thẻ mở i ở vị trí 7 chưa đóng                                 | Từ chối: Thẻ mở i ở vị trí 7 chưa đóng                                 |
| Chuỗi 20.000 thẻ mở b nối tiếp 20.000 thẻ đóng b                 | Hợp lệ (40000 thẻ).                                                           | Hợp lệ (40000 thẻ).                                                           |

## 6. Độ phức tạp

Gọi n là độ dài text và t là số thẻ (t <= n/3):

- Thời gian: O(n). Hàm find_tags quét chuỗi mất O(n), vòng lặp xử lý t thẻ với thao tác ngăn xếp O(1) mất O(t), tổng O(n + t) = O(n).
- Bộ nhớ phụ: O(t) (xấu nhất O(n)) để lưu danh sách thẻ và ngăn xếp chứa tối đa t thẻ mở.
