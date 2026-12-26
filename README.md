# URSim | Điều phối hai trạm cấp phôi

**Nhóm 04 · PolyScope 3.15.6 · URScript**  
[Video mô phỏng](https://youtu.be/tA51STbRsU8) · [Trang dự án](https://nhatshine.github.io/projects/ursim-dual-station/)

Một robot phục vụ hai trạm A và B, mỗi trạm cấp bốn phôi. Hai luồng theo dõi nhu cầu của từng trạm, còn chương trình chính quyết định thứ tự gắp và điều khiển cánh tay.

![Chương trình và mô hình robot trong URSim](media/ursim.webp)

## Cách điều phối

1. Hai luồng đặt `req_A` và `req_B` khi trạm tương ứng chưa cấp đủ bốn phôi.
2. Nếu chỉ một trạm yêu cầu, robot chọn trạm đó. Nếu cả hai cùng yêu cầu, robot chọn trạm khác với `last_served`. Giá trị khởi tạo là 2 nên A được chọn trước khi hai yêu cầu cùng xuất hiện.
3. Robot tiếp cận bằng MoveJ, hạ đầu gắp bằng MoveL và đặt phôi vào vị trí `total_count + 1`. Chỉ chương trình chính phát lệnh chuyển động.
4. Sau mỗi lượt, chương trình tăng bộ đếm và gửi xác nhận `ack`. Luồng tương ứng hạ yêu cầu để kết thúc lượt. Nếu sau 3 giây yêu cầu vẫn còn, chương trình báo lỗi và dừng.

## Chạy trong URSim

1. Chép toàn bộ thư mục [program](program/) vào vùng chương trình của URSim dòng 3.x. Giữ các tệp cùng tên trong cùng thư mục.
2. Mở `Nhom4_HaiTramCapPhoi.urp` trong PolyScope cùng cấu hình `.installation` và tệp `.variables` đi kèm.
3. Chạy ở chế độ mô phỏng. Quan sát các biến trong bảng Variables và tín hiệu trong bảng I/O. Các luồng tự tạo yêu cầu theo bộ đếm.

| Tình huống | Kết quả mong đợi |
| --- | --- |
| A và B cùng yêu cầu | Hai trạm luân phiên được phục vụ |
| Một trạm đã đủ bốn phôi | Chỉ trạm còn lại tiếp tục gửi yêu cầu |
| Hoàn thành đúng 4 + 4 | Robot về HOME, DO[2] bật |
| Yêu cầu không hạ sau xác nhận | DO[1] bật, chương trình dừng |

DO[0] điều khiển đầu gắp. Có thể đọc [cây chương trình](program/Nhom4_HaiTramCapPhoi.txt) hoặc [URScript xuất từ PolyScope](program/Nhom4_HaiTramCapPhoi.script) trực tiếp trên GitHub. Các điểm dạy trong dự án dành cho mô hình mô phỏng.
