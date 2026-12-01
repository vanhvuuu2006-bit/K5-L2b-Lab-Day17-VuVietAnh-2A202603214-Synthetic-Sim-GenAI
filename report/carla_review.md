# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng:  Đúng bố cục xe buýt chắn ngang đường và người đi bộ băng qua trước thân xe; mặt đường ướt phản chiếu đèn nhưng không thấy mưa, thiếu xe cộ xung quanh như mật độ yêu cầu
- Nhận xét nhãn:  bus #1 và person #3 đều gán đúng lớp, box và mask ôm sát trọn vẹn vật thể không sót nhãn.
- Cần cải thiện kịch bản: tăng mật độ xe lưu thông xung quanh.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: phần đuôi xe buýt đâm xuyên thẳng qua gốc cây và đè lên vỉa hè bên trái, đường trống, thiếu hạt mưa rơi, thiếu xe cộ xung quanh
- Nhận xét nhãn:  bus #1 và person #3 đều đúng lớp, box ôm sát vật thể; vùng mask của xe buýt tự động trừ đúng phần  cây đè phía trước
- Cần cải thiện kịch bản: dịch chuyển tọa độ xe buýt ra giữa lòng đường

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

• Hiện trạng: Khung cảnh đường phố rộng gần tòa nhà trắng và cầu vượt sắt bên phải; xe buýt đỗ vuông góc 90° chắn ngang đường, người đi bộ áo đỏ, mặt đường ướt nhưng không thấy hạt mưa rơi
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, khung box và vùng phủ mask ôm sát trọn vẹn từng vật thể; không sót nhãn
• Cần cải thiện kịch bản: tăng mật độ xe lưu thông xung quanh và tăng tham số Mưa kèm giảm góc ánh sáng đêm


## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

• Hiện trạng: Đuôi xe buýt đè hẳn lên vỉa hè trái ngay sát gốc cây và người đi bộ person #3 bước từ vỉa hè xuống lòng đường; có thêm car #16 ở làn bên phải 
• Nhận xét nhãn: bus #1, person #3 và car #16 đều gán đúng lớp, box và mask ôm sát từng đối tượng (vùng mask xe buýt tự động trừ đúng phần thân cây che khuất phía trước).
• Cần cải thiện kịch bản: Chỉnh lại vị trí spawn xe buýt ra giữa lòng đường để bánh xe không leo lên vỉa hè; đa dạng hóa nhân vật người đi bộ và tăng mức Mưa kèm giảm ánh sáng đêm.


## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

• Hiện trạng: Đầu xe buýt đâm sát vào vỉa hè lát gạch bên phải và chạm vào chậu hoa; có một chiếc xe con bị che khuất hoàn toàn phía sau thân xe buýt; trời còn khá sáng và chưa thấy hạt mưa rơi trong không khí
• Nhận xét nhãn: bus #1 và person #3 gán đúng lớp, ôm sát vật thể; tuy nhiên có nhãn rác bị che khuất  car #14, vis=0.01, chỉ ló một vệt xanh dương mảnh ở dưới gầm xe buýt gây nhiễu dữ liệu huấn luyện
• Cần cải thiện kịch bản: Lọc bỏ các nhãn có độ hiển thị quá thấp (vis < 0.25); kiểm tra va chạm để xe buýt không đâm lên vỉa hè/chậu hoa bên phải và tăng mức Mưa kèm giảm ánh sáng đêm


## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

• Hiện trạng: Xe buýt đỗ chắn ngang mặt đường trước ngôi nhà mái đỏ và hàng rào xám bên phải, đầu xe chạm sát mép vỉa hè phải; nhân vật person #3 vẫn lặp lại tư thế, đường phố thiếu xe cộ xung quanh và không thấy hạt mưa rơi
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, khung box và vùng mask ôm sát trọn vẹn vật thể; không sót nhãn.
• Cần cải thiện kịch bản: Dịch chuyển spawn xe buýt lùi vào giữa lòng đường để tránh chạm vỉa hè, thay đổi tư thế/trang phục người đi bộ, tăng mật độ xe lưu thông và tăng tham số Mưa kèm giảm ánh sáng đêm

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

• Hiện trạng: Có thêm car #12  và một chiếc car #7 bị kẹt phía sau gầm xe buýt; chưa thấy hạt mưa rơi
• Nhận xét nhãn: bus #1, person #3, car #12 gán chuẩn; riêng car #7 bị xe buýt che khuất gần hết nên gây nhiễu nếu giữ lại để huấn luyện
• Cần cải thiện kịch bản: Lọc bỏ các nhãn bị che khuất nặng,  tăng tham số mưa


## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

• Hiện trạng: Xe buýt nằm bên trong hầm chui, đỗ chắn bít toàn bộ chiều rộng lòng đường; mặt đường hầm có vũng nước phản chiếu nhưng không thấy hạt mưa rơi và sai bối cảnh đường phố mở của kịch bản
• Nhận xét nhãn: bus #1 và person #3 gán đúng lớp, ôm sát vật thể; tuy nhiên có nhãn rác bị che khuất nặng car #2 chỉ ló một vệt ống xả/gầm nhỏ phía sau đuôi xe buýt gây nhiễu dữ liệu huấn luyện.
• Cần cải thiện kịch bản: Loại bỏ điểm spawn trong hầm chui để đưa về đường phố ngoài trời đúng kịch bản đêm mưa; lọc bỏ các nhãn có vis < 0.25 và đa dạng hóa góc đặt xe buýt.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

• Hiện trạng:  đường trống và không thấy mưa rơi
• Nhận xét nhãn: bus #1 và person #3 ôm sát vật thể, đúng lớp, không sót nhãn
• Cần cải thiện kịch bản: Kiểm tra khoảng trống mặt đường trước khi spawn xe buýt để tránh đâm vào nhà dân; giảm góc ánh sáng đêm


## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

• Hiện trạng: Khung cảnh đoạn đường cong khu dân cư; bánh trước xe buýt đè hẳn lên vỉa hè và bãi cỏ bên phải, đường phố trống trơn và không thấy hạt mưa rơi.
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, khung box và vùng mask ôm sát trọn vẹn vật thể; không sót nhãn.
• Cần cải thiện kịch bản: Sửa tọa độ spawn để xe buýt nằm gọn trên mặt đường cong thay vì leo lên vỉa hè cỏ; thay đổi tư thế/trang phục người đi bộ, tăng mật độ xe lưu thông

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

• Hiện trạng: Đúng bố cục xe buýt chắn ngang đường và người đi bộ phía trước, nhưng vẫn lặp lại y hệt dáng người và góc xe buýt vuông góc, thiếu mưa.
• Nhận xét nhãn: bus #1 và person #3  gán đúng lớp, box và mask ôm gọn vật thể
• Cần cải thiện kịch bản: Đổi góc nghiêng xe buýt, đa dạng hóa nhân vật/dáng đi bộ và tăng mức Mưa lên 70–80


## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

• Hiện trạng: Người đi bộ person #3 dịch về phía đuôi xe buýt nhưng vẫn giữ nguyên một tư thế cứng nhắc; đường phố trống trơn và thiếu hạt mưa.
• Nhận xét nhãn: bus #1 và person #3 gán đúng lớp, box và mask ôm sát vật thể dù hai khung hộp chồng lên nhau.
• Cần cải thiện kịch bản: Tạo chuyển động tự nhiên cho người đi bộ, thêm xe cộ xung quanh và tăng tham số mưa

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

• Hiện trạng: Đầu xe buýt đâm sát vào bức tường đá bên phải và bánh xe đè lên vỉa hè, chắn bít toàn bộ chiều ngang lòng đường; mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa rơi
• Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) gán đúng lớp, ôm sát vật thể; tuy nhiên xuất hiện tới hai nhãn rác bị che khuất nặng sau xe buýt car #2 chỉ ló vệt gầm xe và car #17 chỉ ló một mẩu đèn hậu ở mép đuôi xe buýt dễ gây nhiễu mô hình huấn luyện
• Cần cải thiện kịch bản: Lọc bỏ các nhãn có độ hiển thị thấp (vis < 0.30); kiểm tra va chạm để xe buýt không đâm vào tường bên phải và tăng mức Mưa kèm giảm góc ánh sáng đêm.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

• Hiện trạng: Có thêm car #14 ở làn bên phải, xe buýt đè lên vỉa hè bên trái và thiếu hạt mưa đêm.
• Nhận xét nhãn: bus #1, person #3 và car #14 đều đúng lớp, box ôm sát cả phần xe bị cắt ở mép khung hình
• Cần cải thiện kịch bản: tăng mật độ xe lưu thông và giảm ánh sáng môi trường.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

• Hiện trạng: Đuôi xe buýt đè lên vỉa hè trái, đầu xe sát tường phải làm bít kín mặt đường; người đi bộ đứng ngay sát mũi xe buýt nhưng vẫn lặp tư thế cũ và thiếu mưa.
• Nhận xét nhãn: bus #1 và person #3  gán đúng lớp, box ôm trọn vật thể.
• Cần cải thiện kịch bản: Chọn đoạn đường rộng hơn để xe buýt không chắn bít lối đi, đa dạng hóa nhân vật 

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

• Hiện trạng: Bối cảnh có thêm người đi bộ thứ hai (person #7) đứng trên vỉa hè bên phải, nhưng nhân vật person #3 vẫn lặp lại cùng một tư thế, trang phục đỏ y hệt các ảnh trước và thiếu mưa rơi.
• Nhận xét nhãn: bus #1 (vis=0.98), person #3 và person #7 đều gán đúng lớp, box và mask ôm sát từng người.
• Cần cải thiện kịch bản: Thay đổi trang phục/tư thế của người băng qua đường để tránh lặp mẫu, tăng độ rõ vệt mưa.


## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

• Hiện trạng: Khung cảnh đường đôi có cầu vượt sắt ở phía xa bên trái và tường gạch bên phải; xe buýt vẫn đỗ vuông góc 90° chắn ngang đường, người đi bộ áo đỏ ở phía đuôi xe, đường phố trống trơn (thiếu xe cộ xung quanh) và không thấy hạt mưa rơi.
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, khung box và vùng mask ôm sát trọn vẹn từng vật thể; không sót nhãn.
• Cần cải thiện kịch bản: Đổi góc nghiêng xe buýt và tư thế/trang phục người đi bộ để tránh lặp dữ liệu; tăng mật độ xe lưu thông và tăng tham số Mưa kèm giảm ánh sáng đêm.


## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

• Hiện trạng: Lặp lại cấu trúc y hệt các frame khác, mặt đường ướt nhưng không có hạt mưa
• Nhận xét nhãn: bus #1 và person #3  gán chuẩn xác, box và mask khớp hoàn toàn với vật thể
• Cần cải thiện kịch bản: Thay đổi góc quay camera, bổ sung thêm nhiều loại xe, người đi bộ và chỉnh ánh sáng tối hơn cho đúng kịch bản đêm mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

• Hiện trạng: Bối cảnh ngã tư có đèn giao thông nhưng xe buýt đỗ chắn ngang giữa giao lộ một cách phi thực tế; thiếu hạt mưa rơi 
• Nhận xét nhãn: bus #1  và person #3 gán chuẩn xác, không bị sót nhãn.
• Cần cải thiện kịch bản: Ràng buộc vị trí spawn xe buýt theo đúng làn đường trước vạch dừng thay vì chắn ngang giữa ngã tư.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

• Hiện trạng: Khung cảnh dưới gầm cầu vượt có trụ bê tông lớn bên phải; phần đầu và gương chiếu hậu xe buýt đâm sát vào trụ cầu bê tông và leo lên vỉa hè bên phải, không thấy hạt mưa rơi
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, khung box và vùng mask ôm sát vật thể, không sót nhãn.
• Cần cải thiện kịch bản: Kiểm tra khoảng trống mặt đường để xe buýt không đâm vào trụ cầu vượt và vỉa hè; đa dạng hóa tư thế/trang phục người đi bộ và tăng tham số Mưa kèm giảm ánh sáng đêm

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

• Hiện trạng: Khung cảnh ngã tư gần cầu vượt sắt; xe buýt vẫn đỗ vuông góc 90° chắn ngang qua vạch dừng giao lộ một cách phi thực tế, có một xe con màu xanh (car #4) ở làn đối diện phía sau đuôi xe buýt
• Nhận xét nhãn: bus #1, person #3  và car #4 gán đúng lớp, ôm sát vật thể; tuy nhiên có nhãn rác bị che khuất hoàn toàn dưới gầm xe buýt car #2, vis=0.00, không nhìn thấy hình dáng xe gây nhiễu dữ liệu huấn luyện
• Cần cải thiện kịch bản: Lọc bỏ tuyệt đối các nhãn có độ hiển thị bằng không hoặc quá thấp (vis < 0.25); ràng buộc điểm spawn xe buýt nằm đúng làn đường thay vì chắn giữa ngã tư và tăng tham số Mưa

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

• Hiện trạng: Khung cảnh bên trong đường hầm kín có tường gạch trắng bên phải và cột bê tông lớn bên trái (lệch hoàn toàn bối cảnh đường phố ngoài trời của kịch bản đêm mưa); đuôi xe buýt đâm xuyên vào vách cột bê tông trái
• Nhận xét nhãn: bus #1và person #3 đều gán đúng lớp, vùng mask và khung box ôm sát phần xe buýt lộ diện cũng như trọn vẹn người đi bộ; không sót nhãn.
• Cần cải thiện kịch bản: Loại bỏ điểm spawn trong đường hầm kín để đưa về đường phố ngoài trời rộng rãi, kiểm tra va chạm để xe buýt không đâm xuyên cột bê tông 

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

• Hiện trạng: Khung cảnh đường phố dưới gầm cầu vượt có hàng rào cây xanh và ghế đá bên trái, tòa nhà gạch đỏ bên phải; xe buýt đỗ chắn ngang bít toàn bộ chiều rộng mặt đường với đầu xe sát mép vỉa hè phải, không thấy hạt mưa rơi.
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, khung box và vùng mask ôm sát trọn vẹn từng vật thể, không sót nhãn.
• Cần cải thiện kịch bản: Ràng buộc góc đặt và vị trí spawn xe buýt để không đỗ chắn bít ngang đường, tăng mật độ xe lưu thông và tăng tham số Mưa kèm giảm ánh sáng đêm.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

• Hiện trạng: Gặp lỗi vật lý nghiêm trọng và sai bối cảnh: khung cảnh nằm bên trong đường hầm ngầm có hàng cột bê tông lớn (lệch kịch bản), đồng thời thân xe buýt đâm xuyên thẳng qua trụ bê tông khổng lồ giữa hầm và người đi bộ person #3 đi xuyên sát vào chân trụ
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, vùng phủ mask của xe buýt tự động cắt đúng phần bị trụ bê tông che khuất; tuy nhiên dữ liệu bị biến dạng vật lý nặng nên không phù hợp dùng để huấn luyện
• Cần cải thiện kịch bản: Loại bỏ hoàn toàn điểm spawn bên trong đường hầm ngầm để đưa về đường phố ngoài trời, kiểm tra va chạm (collision check) để xe không đâm xuyên cột trụ

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

• Hiện trạng: Khung cảnh ngã tư có vạch kẻ người đi bộ và trời sương mù tối, không thấy hạt mưa rơi trong không khí.
• Nhận xét nhãn: bus #1, person #3 và car #4 gán đúng lớp, ôm sát vật thể; tuy nhiên có nhãn rác bị che khuất hoàn toàn dưới gầm xe buýt (car #2, chỉ ló một điểm xanh cực nhỏ dưới bánh sau) gây nhiễu dữ liệu huấn luyện.
• Cần cải thiện kịch bản: Lọc bỏ tuyệt đối các nhãn có độ hiển thị bằng không hoặc quá thấp (vis < 0.25); ràng buộc vị trí spawn xe buýt nằm đúng trên làn đường trước vạch dừng thay vì chắn ngang giữa giao lộ và tăng tham số Mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

• Hiện trạng: Khung cảnh đường phố dưới gầm cầu sắt; bánh trước xe buýt leo hẳn lên vỉa hè bên phải ngay sát tường nhà, người đi bộ person #3 lặp lại tư thế áo đỏ cứng nhắc và không thấy hạt mưa rơi trong không khí.
• Nhận xét nhãn: bus #1 và person #3 gán đúng lớp, ôm sát vật thể; tuy nhiên có nhãn rác ở quá xa car #4,  chỉ là một đốm xanh dương cực nhỏ dưới gầm cầu phía bên trái nên cần lọc bỏ để tránh nhiễu mô hình huấn luyện.
• Cần cải thiện kịch bản: Lọc bỏ các nhãn có diện tích quá nhỏ hoặc ở quá xa (> 50 m); dịch chuyển vị trí spawn xe buýt ra giữa lòng đường để không leo vỉa hè và tăng tham số Mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

• Hiện trạng: Khung cảnh đường hầm dốc tối (lệch bối cảnh đường phố mở của kịch bản); phần đuôi xe buýt bị cắt khuất sau vách tường bên trái và đầu xe đâm sát vào vỉa hè tường đá bên phải làm bít kín lối đi, thiếu hạt mưa rơi.
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, vùng mask và khung box ôm sát phần xe buýt lộ diện cũng như người đi bộ; không sót nhãn.
• Cần cải thiện kịch bản: Loại bỏ điểm spawn trong đường hầm dốc để đưa về đường phố ngoài trời rộng rãi, kiểm tra va chạm để xe buýt không đâm tường và tăng tham số Mưa.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

• Hiện trạng: Khung cảnh ngã tư khu cao ốc hiện đại; xe buýt đỗ chắn ngang qua giao lộ một cách phi thực tế, người đi bộ person #3 ở sát đầu xe buýt, có thêm một người đi bộ đứng trên vỉa hè bên phải và không thấy hạt mưa rơi.
• Nhận xét nhãn: bus #1,  person #3 và người đi bộ bên vỉa hè phải đều gán đúng lớp, khung box và vùng mask ôm sát trọn vẹn từng vật thể, không sót nhãn.
• Cần cải thiện kịch bản: Ràng buộc điểm spawn xe buýt nằm đúng trên làn đường trước vạch dừng thay vì chắn ngang giữa ngã tư; đa dạng hóa tư thế/trang phục người đi bộ và tăng mức Mưa kèm giảm ánh sáng đêm.


## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

• Hiện trạng: Khung cảnh ngã tư có đèn tín hiệu bên trái; đầu xe buýt đâm sát vào cột đèn trắng trên vỉa hè phải và chắn ngang qua giao lộ một cách phi thực tế,  không thấy hạt mưa rơi.
• Nhận xét nhãn: bus #1 và person #3 đều gán đúng lớp, khung box và vùng mask ôm sát trọn vẹn từng vật thể 
• Cần cải thiện kịch bản: Ràng buộc điểm spawn xe buýt nằm đúng trên làn đường trước vạch dừng để không đâm vào cột đèn trên vỉa hè; đa dạng hóa tư thế/trang phục người đi bộ và tăng mức Mưa kèm giảm ánh sáng đêm.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

• Hiện trạng: Đầu xe buýt đâm sát vào bức tường đá và vỉa hè bên phải, có thấy nhẹ vệt mưa rơi nhưng đường phố xung quanh vẫn trống trơn
• Nhận xét nhãn: bus #1 và person #3 gán đúng lớp, ôm sát vật thể; tuy nhiên xuất hiện nhãn rác bị che khuất nặng car #2, vis=0.09, chỉ ló một vệt gầm xe mảnh phía sau đuôi xe buýt gây nhiễu dữ liệu huấn luyện.
• Cần cải thiện kịch bản: Lọc bỏ các nhãn có độ hiển thị thấp (vis < 0.25); kiểm tra khoảng trống mặt đường để xe buýt không đâm vào tường bên phải và tăng mật độ xe lưu thông.


## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
1. Lỗi vật lý va chạm & sai bối cảnh (`spawn` không kiểm tra va chạm): Xe buýt (`bus #1`) thường xuyên đặt vuông góc 90° chắn bít ngang đường, đâm xuyên qua cột bê tông/gốc cây/tường nhà, leo lên vỉa hè, hoặc xuất hiện bên trong đường hầm kín thay vì đường phố ngoài trời.
  2. **Thiếu tính đa dạng & sai thời tiết so với kịch bản S-01:** Toàn bộ 30 ảnh đều lặp lại duy nhất một mẫu người đi bộ áo đỏ (`person #3`) với cùng một tư thế cứng nhắc; đường phố quá trống trải (thiếu mật độ 40 xe / 20 người), bầu trời còn khá sáng và hoàn toàn không thấy hạt mưa rơi.
  3. **Nhiễu nhãn do che khuất cực nặng (`visibility` quá thấp):** Bộ xuất nhãn tự động giữ lại nhiều xe bị thân xe buýt che khuất gần như hoàn toàn (`vis` từ `0.00` đến `0.15`, chỉ ló một mẩu gầm/bánh xe) hoặc đốm xe quá nhỏ ở xa, dễ làm sai lệch quá trình huấn luyện mô hình.
- Tình huống còn thiếu: 
Người đi bộ bất ngờ bước ra từ góc khuất phía đầu hoặc đuôi xe buýt đang đỗ/chạy dọc theo làn đường (thay vì xe buýt nằm chắn ngang 90° như bức tường)
 Các đối tượng người đi bộ đa dạng (trẻ em, người mặc áo mưa/cầm ô, người chạy bộ) và xe máy/xe đạp di chuyển đan xen trong điều kiện đêm mưa thật sự 
- Đề xuất kịch bản cho lần chạy sau: 
Chỉnh vị trí & vật lý: Ràng buộc điểm `spawn` theo hướng tiếp tuyến của làn đường ngoài trời (loại bỏ tọa độ trong đường hầm), bật kiểm tra va chạm (`collision check`) để không đâm vào cây/cột/vỉa hè, và đặt góc xe buýt nghiêng tự nhiên dọc làn đường để tạo góc khuất thực tế.
Chỉnh môi trường & mật độ: Giảm góc mặt trời xuống `-12°` đến `-15°`, tăng tham số `Mưa` lên `70–85` kèm vũng nước rõ rệt, và bổ sung đúng mật độ 40 phương tiện cùng 20 người đi bộ đa dạng trang phục/tư thế.
Hậu xử lý bộ lọc nhãn:** Thêm ngưỡng lọc tự động loại bỏ toàn bộ bounding box có `visibility < 0.25` hoặc diện tích quá nhỏ (< 15×15 pixel) trước khi xuất dữ liệu huấn luyện.
