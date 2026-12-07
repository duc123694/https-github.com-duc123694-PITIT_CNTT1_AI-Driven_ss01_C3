# C3. Bảng trường hợp cho bộ lọc sắp đến hạn

| Tên hàng | Thời điểm | Mong đợi | Lý do chọn |
|---|---|---|---|
| A 09:00 07/12 | `new Date(2026, 11, 7, 9, 0)` | `'T2,T4,T6'` | Kiểm tra trường hợp chuẩn trong ngày có đủ việc quá hạn (T1), việc đã xong (T5), việc chưa xong hôm nay (T2) và ngày mai (T4, T6). |
| B 02:00 07/12 | `new Date(2026, 11, 7, 2, 0)` | `'T2,T4,T6'` | Thử vào lúc sáng sớm trước 07:00 theo giờ máy để bắt lỗi lấy ngày theo giờ UTC (bị lùi về 06/12 và trả sai thành `'T1,T2'`). |
| C 10:00 31/12 | `new Date(2026, 11, 31, 10, 0)` | `'T7'` | Thử vào ngày cuối tháng/cuối năm (31/12) có việc T7 đến hạn 01/01/2027 để bắt lỗi cộng 1 thẳng vào số ngày thành `'2026-12-32'`. |
| D 10:00 05/12 | `new Date(2026, 11, 5, 10, 0)` | `'T1'` | Kiểm tra trường hợp hôm nay (05/12) không có việc nhưng ngày mai (06/12) có cả việc chưa xong (T1) lẫn đã xong (T3). |
| E 10:00 10/12 | `new Date(2026, 11, 10, 10, 0)` | `''` | Kiểm tra trường hợp cả hôm nay lẫn ngày mai đều không có việc nào đến hạn (trả về chuỗi rỗng) và việc chưa có hạn (`T8`) không bị tính nhầm. |
