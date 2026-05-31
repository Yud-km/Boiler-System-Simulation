# Boiler Control System Simulation

## Giới thiệu
Dự án này mô phỏng hệ thống Boiler trong công nghiệp sử dụng phần mềm TIA Portal. Hệ thống được xây dựng dựa trên mô hình nồi hơi ống lửa đốt dầu, có nhiệm vụ tạo hơi nước áp suất cao phục vụ cho các quá trình sản xuất công nghiệp.
Project tập trung vào việc thiết kế chương trình PLC, xây dựng giao diện HMI và mô phỏng các vòng điều khiển chính của nồi hơi như mực nước, áp suất hơi và nhiệt độ. Ngoài ra, hệ thống còn tích hợp các chức năng cảnh báo, bảo vệ và chế độ vận hành tự động/thủ công.

## Chức năng
* Mô phỏng hệ thống nồi hơi ống lửa đốt dầu trong công nghiệp.
* Giám sát các thông số chính:
  * Mực nước trong nồi hơi.
  * Mức nước bể cấp.
  * Mức dầu.
  * Áp suất boiler.
  * Áp suất steam.
  * Nhiệt độ hơi.
* Điều khiển các cơ cấu chấp hành:
  * Bơm nước.
  * Bơm dầu.
  * Quạt gió.
  * Van lọc chính/phụ.
  * Van xả đáy.
  * Van an toàn.
  * Van xả hơi.
* Hỗ trợ 2 chế độ vận hành:
  * Auto.
  * Manual.
* Thiết kế giao diện HMI để giám sát và điều khiển hệ thống.
* Cho phép cài đặt thông số vận hành như:
  * Setpoint áp suất.
  * Giới hạn mực nước.
  * Giới hạn mức dầu.
  * Thông số bộ điều khiển PI/PID.
* Thiết kế bộ điều khiển PI/PID bằng khối `PID_Compact`.
* Mô phỏng các điều kiện an toàn:
  * Mức nước thấp.
  * Mức dầu thấp.
  * Áp suất vượt ngưỡng.
  * Lỗi bộ lọc.
  * Dừng khẩn cấp.
* Kiểm thử hệ thống bằng các test case vận hành.

## Công nghệ sử dụng
* TIA Portal: PLC Siemens S7-1200
* HMI/WinCC
* Ladder Logic
* Function Block / Function Call
* PID_Compact
* Tín hiệu analog 4–20 mA
* Mô phỏng hệ thống công nghiệp
* Điều khiển mức nước
* Điều khiển áp suất
* Điều khiển nhiệt độ

## Phần cứng / Mô hình mô phỏng
| Thành phần             | Mô tả                                       |
| ---------------------- | ------------------------------------------- |
| PLC S7-1200            | Bộ điều khiển trung tâm                     |
| HMI                    | Giao diện giám sát và điều khiển            |
| Cảm biến áp suất       | Đo áp suất boiler và áp suất steam          |
| Cảm biến nhiệt độ      | Đo nhiệt độ nước, nhiệt độ hơi và khí thải  |
| Cảm biến lưu lượng/mức | Giám sát mực nước, mức dầu và mức trong bồn |
| Bơm nước               | Cấp nước vào hệ thống nồi hơi               |
| Bơm dầu                | Cấp nhiên liệu cho đầu đốt                  |
| Quạt gió               | Cấp không khí cho quá trình cháy            |
| Van điều khiển         | Điều khiển lưu lượng nước, hơi và dầu       |
| Van an toàn            | Xả áp khi áp suất vượt giới hạn             |
| Bộ lọc                 | Lọc nước trước khi cấp vào nồi hơi          |
| Bình tích áp           | Lưu trữ hơi nước bão hòa                    |

## Nguyên lý hoạt động
Hệ thống nồi hơi sử dụng dầu làm nhiên liệu đốt. Khi hệ thống khởi động, PLC kiểm tra các điều kiện an toàn như mức nước, mức dầu, áp suất và trạng thái thiết bị. Nếu các điều kiện đạt yêu cầu, hệ thống cho phép bơm dầu, quạt gió và đầu đốt hoạt động để tạo nhiệt.
Nước từ bể cấp được bơm qua bộ lọc và bộ hâm nước trước khi đi vào nồi hơi. Trong quá trình đốt, nước được gia nhiệt và chuyển thành hơi nước bão hòa. Hơi nước được đưa sang bình tích áp để lưu trữ và cấp cho hệ thống sử dụng.
PLC liên tục đọc tín hiệu từ các cảm biến và điều khiển cơ cấu chấp hành để duy trì hệ thống trong vùng làm việc an toàn. Khi áp suất vượt quá giới hạn, bơm dầu và quạt gió sẽ dừng, đồng thời van an toàn được kích hoạt để giảm áp. Khi mực nước thấp, hệ thống ưu tiên cấp nước và ngăn quá trình đốt nếu chưa đủ điều kiện an toàn.

## Thiết kế điều khiển
Hệ thống sử dụng bộ điều khiển PI/PID để điều khiển hai đối tượng chính:
### 1. Điều khiển mực nước
* Biến phản hồi: mực nước trong nồi hơi.
* Biến điều khiển: tần số bơm nước.
* Mục tiêu: duy trì mực nước trong vùng an toàn, khoảng 50–70% thể tích nồi hơi.
Thông số sau khi hiệu chỉnh:
```text
Kp = 1.5
Ki = 20
```
### 2. Điều khiển áp suất hơi
* Biến phản hồi: áp suất hơi trong boiler.
* Biến điều khiển: tần số bơm dầu / đầu phun dầu.
* Mục tiêu: duy trì áp suất hơi gần giá trị đặt, hạn chế dao động và đảm bảo an toàn.
Thông số sau khi hiệu chỉnh:
```text
Kp = 1
Ki = 1
```
Trong mô hình, khối `PID_Compact` được sử dụng để tính toán tín hiệu điều khiển. Do đối tượng nồi hơi có quán tính lớn và biến thiên chậm, bộ điều khiển PI được ưu tiên sử dụng để tránh khuếch đại nhiễu và giảm dao động.

## Kết quả thu được
* Xây dựng được mô hình mô phỏng hệ thống boiler công nghiệp trên TIA Portal.
* Thiết kế được chương trình PLC điều khiển nồi hơi ở hai chế độ Auto và Manual.
* Xây dựng được giao diện HMI trực quan để giám sát và điều khiển hệ thống.
* Mô phỏng được các vòng điều khiển chính:
  * Mực nước.
  * Áp suất.
  * Nhiệt độ.
* Tuning được bộ điều khiển PI cho bơm nước và bơm dầu.
* Mô phỏng được các cơ chế liên động an toàn.
* Xây dựng được các test case để kiểm tra logic vận hành.
* Hệ thống có khả năng hiển thị trạng thái thiết bị, cảnh báo và giá trị quá trình theo thời gian thực.

## Đánh giá kết quả
Hệ thống mô phỏng đáp ứng được mục tiêu nghiên cứu ban đầu: mô phỏng quá trình vận hành của nồi hơi công nghiệp, xây dựng logic điều khiển PLC và thiết kế giao diện HMI phục vụ giám sát. Các vòng điều khiển mực nước và áp suất hoạt động ổn định trong môi trường mô phỏng, giúp duy trì hệ thống trong vùng vận hành an toàn.
Ưu điểm của project là dễ thay đổi thông số, dễ kiểm thử nhiều tình huống vận hành và phù hợp cho mục đích nghiên cứu, học tập. Giao diện HMI trực quan, hỗ trợ quan sát nhanh trạng thái của bơm, van, quạt, áp suất, nhiệt độ và mực nước.
Tuy nhiên, mô hình vẫn còn một số hạn chế do chưa mô phỏng đầy đủ độ trễ vật lý, nhiễu thực tế và quá trình cháy phi tuyến trong công nghiệp. Các thông số mô phỏng chủ yếu dựa trên lý thuyết và giả định, vì vậy cần được kiểm chứng thêm nếu triển khai trên hệ thống thực tế.

## Hướng phát triển
* Bổ sung thêm các tình huống lỗi thực tế để đánh giá độ an toàn của hệ thống.
* Mở rộng giao diện SCADA để lưu trữ dữ liệu vận hành.
* Tích hợp biểu đồ trend cho áp suất, nhiệt độ và mực nước.
* Thêm thuật toán tối ưu tiêu hao nhiên liệu.
* Kết nối với thiết bị thực tế như PLC, HMI, biến tần, cảm biến và cơ cấu chấp hành công nghiệp.
* Phát triển chức năng cảnh báo bảo trì và giám sát dài hạn.
