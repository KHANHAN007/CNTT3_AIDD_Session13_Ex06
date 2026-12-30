# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Trong ex06/app/server/index.js, tách phần đọc body của đặt, hủy và đổi giờ thành một hàm dùng chung. Giữ nguyên từng cách xử lý body trống, JSON lỗi và null, cả mã HTTP và nội dung phản hồi. Chỉ sửa file này, không sửa test, thêm tính năng, sửa lỗi khác hay commit. Báo thay đổi để tôi chạy lại test và so phản hồi. | Tách readJsonBody, dùng allowEmpty cho hủy và đổi giờ. | Đọc diff, chạy lại 27 test và so 15 phản hồi. git diff --no-index trả 0. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch trong phần thay đổi.
- Phát hiện bằng cách nào: Đọc diff của aa98767. Chỉ server/index.js thay đổi. Kiểm tra riêng dữ liệu trống, null và JSON sai trong before.txt và after.txt.
- Đã xử lý và kiểm lại ra sao: Đặt trống trả 400 do dữ liệu không hợp lệ, hủy trống trả 200, đổi giờ trống trả 400 do thiếu giờ hợp lệ. [So sánh](evidence/comparison.txt) cho mã 0.

Không thấy chỗ lệch thì ghi rõ đã kiểm những gì và thấy gì.
