# Phân tích lỗi: lịch trực tài xế

## 1. Sơ đồ tham chiếu của make_board(3) (mã hiện tại)
board -> [L, L, L]
L -> []
Ba ô trong board đều trỏ tới cùng list L
board[0] is board[1]  # True
## 2. make_board sau khi sửa; kiểm chứng bằng is
return [[] for _ in range(days)]
Mỗi ngày có một list riêng
board[0] is board[1]  # False
## 3. Chạy tay remove_absent

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---|---|---|
| 1 | 0 | An |An, Bình, Chi, Dũng, Em |
| 2 | 1 | Bình |An, Chi, Dũng, Em |
| 3 | 2 | Dũng |An, Chi, Dũng, Em |
| 4 | 3 | Em |An, Chi, Dũng, Em |

Vì sao Chi bị bỏ qua: Chi bị bỏ qua vì sau khi xóa Bình, Chi chuyển sang chỉ số 1 nhưng vòng lặp chuyển sang chỉ số 2

## 4. Danh sách có tên trùng
Với An, An, Bình, An và vắng An, code cũ cho kết quả An, Bình
Vòng lặp bỏ qua một tên An sau khi xóa tên An đầu tiên
## 5. remove_absent sau khi sửa; kiểm chứng sửa tại chỗ; Big-O
def remove_absent(drivers, absent):
    drivers[:] = [name for name in drivers if name not in absent]
Cách này giữ lại người không vắng và sửa trực tiếp list drivers
same = drivers
remove_absent(drivers, absent)
same is drivers  # True
Nếu có n tài xế và m tên vắng thì độ phức tạp là O(n × m)
## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|An, Bình, Chi, Dũng, Em, vắng Bình, Chi |An, Dũng, Em |Đạt |
|An, An, Bình, An, vắng An|Bình |Đạt |
|An, Bình, không vắng ai |An, Bình |Đạt |
|An, Bình, vắng cả 2 |[] |Đạt |
