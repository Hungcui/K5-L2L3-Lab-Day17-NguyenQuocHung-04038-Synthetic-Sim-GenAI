# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ảnh ở ngã tư thoáng (bên trái tòa nhà gạch đỏ, bên phải nhà dân), ánh sáng khá rõ chứ chưa tối như mặt trời −8°; mặt đường chỉ hơi ẩm bóng, hầu như không thấy hạt mưa hay sương mù. Xe buýt Fuso nằm ngang vạch vàng kép nhưng phần đầu hơi nhấc nhẹ/lơ lửng khỏi mặt đường; người đi bộ `person#3` mặc đồng phục vàng nâu đi ngay phía trước thân xe buýt (`vis=1.00`), hoàn toàn không bị che khuất nên chưa đạt ý đồ ca khuất tầm nhìn; không có xe khác xuất hiện quanh đó (dù `objects.json` có 14 object bị che hoàn toàn `vis=0.0`).
- Nhận xét nhãn: Mask và box `bus#1` (579×242, `vis=0.99`) và `person#3` (42×128, `vis=1.00`) ôm sát vật, đúng lớp; box xe buýt rộng sang phải một chút để bao cả gương chiếu hậu nhô ra. Không phát hiện vật thể nhìn thấy bị sót nhãn; 14 đối tượng ẩn (`vis=0.0`) đã được đặt `bbox_xywh: null` hợp lý.
- Cần cải thiện kịch bản: Bật/tăng hiệu ứng hạt mưa rơi và độ tối bầu trời đúng −8°, hiệu chỉnh tiếp xúc bánh xe với mặt đường (`physics/snap to ground`), cho người đi bộ xuất phát khuất sau đuôi hoặc đầu xe buýt rồi mới bước ra để tạo ca `visibility` 0.3–0.7, đồng thời tăng mật độ xe lưu thông trong tầm nhìn camera.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cảnh đường cạnh tường chắn bê tông bên phải và vỉa hè có cây xanh bên trái; mặt đường ướt phản chiếu ánh đèn nhưng không thấy tia mưa hay sương mù rõ. Xe buýt đỗ chắn ngang đường ở khoảng cách gần hơn (~8–9 m), đuôi xe đè lên mép vỉa hè và xuyên thẳng qua thân/tán cây bên trái (`bus#1 vis=0.94`). `person#3` (vẫn cùng model mặc đồ vàng nâu) đi phía trước đầu xe buýt, lộ hoàn toàn; không thấy xe con phía trước hay giao thông xung quanh.
- Nhận xét nhãn: Mask `bus#1` (659×271, `vis=0.94`) tách chuẩn phần thân cây và tán lá che phía trước xe, không tô nhầm lên cây; box và mask `person#3` (48×145, `vis=1.00`) khớp sát. Không có vật thể nhìn thấy bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm/khoảng trống (`collision/navmesh check`) khi đặt xe buýt để tránh đâm xuyên cây và leo lề đường, đa dạng hóa ngoại hình người đi bộ, và đặt xe con chạy ở làn đối diện hoặc phía sau xe buýt đúng mô tả S-01.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng có cột đèn đường hai bên và tòa nhà trắng phía sau bên phải; nhìn kỹ bên trái có vài tia mưa rất mảnh, mặt đường hơi ẩm, bầu trời xám nhẹ. Xe buýt nằm gần như vuông góc ngang vạch vàng kép; `person#3` đi ngay trước trục sau xe buýt với `vis=1.00` nên không có độ bất ngờ che khuất. Không thấy xe con nào khác trong khung hình (chỉ có 5 object ẩn phía sau).
- Nhận xét nhãn: Nhãn `bus#1` (569×240, `vis=0.99`) và `person#3` (40×120, `vis=1.00`) chính xác và ôm sát đối tượng; phần gương chiếu hậu phải kéo rộng nhẹ cạnh phải của box `bus#1`. Không sót nhãn nào trên ảnh.
- Cần cải thiện kịch bản: Thay vì luôn đặt xe buýt xoay ngang 90° giữa ngã tư, nên cho xe buýt dừng song song hoặc hơi chéo làn đường theo đúng luồng giao thông thực tế, đồng thời bố trí người đi bộ ló dần từ mép xe buýt và thêm xe cộ đi cùng/ngược chiều.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Góc đường có vỉa hè cây xanh bên trái và đường nhánh bên phải sát tường chắn; ánh sáng hơi tối hơn các frame đầu (`lum=69.5`), mặt đường ướt bóng nhưng chưa thấy rõ mưa rơi. Xe buýt nằm ngang đường với phần đuôi chồm lên vỉa hè trái; `person#3` đi sát mép vỉa hè trước bánh sau (`vis=1.00`). Khá hơn ở chỗ có thêm một xe coupe màu đỏ sẫm (`car#16`) đang chạy trên nhánh đường bên phải với đèn pha sáng.
- Nhận xét nhãn: Cả 3 nhãn `bus#1` (533×230, `vis=0.93`), `person#3` (44×123, `vis=1.00`) và `car#16` (129×39, `vis=1.00`) đều có mask sạch, box sát cạnh và phân loại đúng. Cây bên trái che một phần nhỏ góc trên trái xe buýt nên `vis=0.93` là hợp lý. Không thấy sót nhãn.
- Cần cải thiện kịch bản: Chỉnh vị trí spawn xe buýt lùi khỏi vỉa hè để không đè lên lề, di chuyển người đi bộ sang vùng có che khuất một phần bởi xe buýt hoặc thân cây, và tăng lượng mưa hiển thị để đúng mức mưa 42.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường cạnh quảng trường lát gạch có các chậu hoa bên phải; xe buýt đặt rất gần camera (`713×316 px`), phần đầu xe lao hẳn lên vỉa hè và sát chậu hoa, trong khi `person#3` bước ngay trước thân xe (`vis=1.00`). Mặt đường bóng loáng nhưng không thấy hạt mưa. Ngoài ra góc dưới gầm xe buýt thoáng lộ một dải rất mảnh của xe phía sau, và xa phía sau chậu hoa bên phải có vật thể/xe buýt đỏ rất nhỏ mờ.
- Nhận xét nhãn: `bus#1` (713×316, `vis=0.99`) và `person#3` (46×156, `vis=1.00`) bám sát vật. Đáng chú ý nhãn `car#4` (77×5, `vis=0.01`, chỉ 55 px) chỉ là một vệt rất mỏng dưới gầm xe buýt, mắt thường gần như không thể nhận ra là ô tô — nên lọc bỏ theo ngưỡng `min_visible`/`min_area`. Vật thể màu đỏ ở rất xa bên phải không có nhãn (hoặc là prop/ngoài tầm).
- Cần cải thiện kịch bản: Ngăn xe buýt leo lên vỉa hè quảng trường, thiết lập ngưỡng lọc nhãn bị che quá nặng (`vis < 0.1` hoặc cao < 10 px) để tránh nhiễu ground-truth dưới gầm xe, và dịch camera lùi hoặc giảm kích thước để xe buýt nằm đúng khoảng 10–12 m.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường hai làn cạnh tường chắn bên trái và nhà dân mái đỏ bên phải; mặt đường ướt nhưng không thấy hạt mưa, độ sáng trung bình (`lum=71.5`). Xe buýt nằm chắn ngang vạch nét đứt, `person#3` đi ngang ngay trước cửa lên xuống của xe buýt (`vis=1.00`), hoàn toàn lộ thiên. Không có xe con hay người đi bộ nào khác hiện diện trong cảnh.
- Nhận xét nhãn: Box và mask cho `bus#1` (628×255, `vis=0.98`) và `person#3` (44×138, `vis=1.00`) sắc nét, khớp chuẩn đường bao; không bỏ sót đối tượng nào.
- Cần cải thiện kịch bản: Bổ sung thêm xe con và người đi bộ thứ hai ở phía sau hoặc cạnh xe buýt (thay vì khung cảnh trống trải chỉ có 2 đối tượng), thay đổi góc xoay xe buýt theo đúng hướng làn xe thay vì đỗ ngang đường.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường rộng có dải phân cách/vỉa hè xám bên trái và tòa nhà gạch nhiều tầng bên phải. Xe buýt chắn ngang đường với bánh sau chạm mép vỉa hè; `person#3` đi ngay trước xe (`vis=1.00`). Khung hình này có thêm xe sedan xanh đậm `car#12` đi từ bên trái tới và một xe khác (`car#7`) bị che phía sau xe buýt, chỉ hắt ánh đèn phanh đỏ xuống mặt đường ướt dưới gầm.
- Nhận xét nhãn: `bus#1` (`vis=0.99`), `person#3` (`vis=1.00`) và `car#12` (207×71, `vis=0.94`, cắt nhẹ ở mép trái ảnh) đều được gán box/mask chuẩn. Riêng `car#7` (82×18, `vis=0.18`, 885 px) chỉ lộ dải lốp/gầm dưới gầm xe buýt: đây là ca che khuất rất nặng, tùy bài toán có thể lọc nếu đặt ngưỡng `min_visible >= 0.25` vì thiếu đặc trưng thân xe.
- Cần cải thiện kịch bản: Giữ mật độ nhiều xe như khung hình này nhưng điều chỉnh vị trí xe bị che (`car#7`) lệch sang mép trước/sau xe buýt thay vì bị che 82% dưới gầm, đồng thời cho người đi bộ ló từ sau xe buýt thay vì đứng trước thân xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Bối cảnh nằm trong hầm chui** (tường gạch trắng bên phải, cột bê tông lớn bên trái, đèn trần chiếu sáng rực) nên **sai hoàn toàn bối cảnh đêm mưa S-01** (không thấy trời tối −8°, mưa hay sương). Xe buýt quay ngang bít kín cả lòng hầm, đuôi xe sát cột trụ, đầu xe sát tường; `person#3` đi sát phía trước bánh sau (`vis=1.00`).
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (`vis=1.00`) bám sát vật. Tuy nhiên nhãn `car#2` (38×9, `vis=0.03`, 185 px) chỉ là một vệt xanh mảnh dưới gầm đuôi xe buýt bị chân `person#3` che một phần, hoàn toàn không thể nhận diện là ô tô bằng mắt thường — cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các waypoint/điểm spawn trong hầm ngầm khỏi kịch bản thời tiết mưa đêm (`S-01`), và áp dụng lọc nhãn khi `visibility < 0.1` hoặc chiều cao box < 15 px.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu giao lộ có tòa nhà trắng gắn nhiều cục nóng điều hòa ở bên phải; nhìn kỹ nền tối có vài tia mưa mảnh và mặt đường hơi ẩm. Xe buýt nằm ngang giao lộ và bánh trước bên phải leo hẳn lên vỉa hè; `person#3` bước ngay trước thân xe (`vis=1.00`). Không thấy xe con hay người đi bộ nào khác xuất hiện.
- Nhận xét nhãn: Mask và box của `bus#1` (614×275, `vis=0.99`) và `person#3` (43×133, `vis=1.00`) chuẩn xác, ôm sát; không có lỗi sót nhãn hay nhãn ảo.
- Cần cải thiện kịch bản: Kiểm tra ranh giới làn đường khi đặt xe buýt để đầu xe không trèo lên lề, tăng mật độ xe lưu thông xung quanh và thay đổi vị trí người đi bộ để có che khuất thực sự với xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong cạnh tường chắn bên trái và nhà gỗ hai tầng có bãi cỏ bên phải; ánh sáng tối hơn nhẹ (`lum=68.0`), không thấy mưa rơi rõ. Xe buýt nằm cắt ngang đoạn cua và phần đầu xe ăn sát vào vỉa hè/bãi cỏ bên phải; `person#3` đi ngay phía trước bánh sau (`vis=1.00`), không bị che. Đường hoàn toàn vắng, không có xe khác.
- Nhận xét nhãn: `bus#1` (604×255, `vis=0.98`) và `person#3` (45×129, `vis=1.00`) có mask phủ khít, box gọn (chỉ dư phần không gian quanh gương chiếu hậu phải). Không sót nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt cắt ngang giữa đoạn đường cong hẹp khiến đầu xe leo lề; tăng số lượng phương tiện tự do và thêm người đi bộ thứ hai ở vùng bị che khuất.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường thẳng có tường gạch thấp và cây lá vàng bên phải, mặt đường lộ vân gạch lặp lại (`tiling artifact`) tạo cảm giác hơi giả, không thấy tia mưa rơi. Đầu xe buýt chồm hẳn lên thảm cỏ/vỉa hè bên phải; `person#3` đi phía trước thân xe (`vis=1.00`). Không có xe con hay người đi bộ khác trong khung hình.
- Nhận xét nhãn: `bus#1` (544×239, `vis=0.99`) và `person#3` (38×115, `vis=1.00`) bám sát mask và đúng lớp; không có vật thể thừa/thiếu.
- Cần cải thiện kịch bản: Khắc phục lỗi xe buýt đỗ trèo lên thảm cỏ, cải thiện độ ngẫu nhiên vật liệu mặt đường ẩm để giảm vân vuông lặp lại, và bổ sung xe cộ/người đi bộ để đạt mật độ giao thông như S-01.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố trước tòa chung cư màu be có cửa gara bên phải; độ sáng tổng thể khá cao (`lum=100.1`), không thấy rõ mưa rơi, nền đường có các ô vuông lặp lại. Xe buýt đỗ rất gần và cắt ngang vạch vàng kép; `person#3` đi ngang trước bánh sau (`vis=1.00`), lộ hoàn toàn. Không thấy phương tiện nào khác (dù `objects.json` ghi nhận 34 object ở phía khuất/ngoài góc nhìn).
- Nhận xét nhãn: Mask và box của `bus#1` (680×302, `vis=0.98`) và `person#3` (52×146, `vis=1.00`) chính xác, không bị lệch; không có nhãn nhiễu.
- Cần cải thiện kịch bản: Đặt xe buýt theo làn thay vì chặn ngang vạch vàng kép, giảm độ sáng môi trường xuống đúng mức chập tối −8° và bố trí người đi bộ mới bước ló ra từ sau đuôi/đầu xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường một chiều hai làn sát tường đá bên phải; đèn pha xe buýt rọi thẳng một vệt sáng tròn rất gắt lên bức tường sát mũi xe, còn phần đuôi xe lại chồm lên vỉa hè trái. `person#3` bước trước cửa xe (`vis=1.00`). Sau đuôi xe buýt bên trái ló ra một góc đầu xe con đen (`car#17`), đồng thời dưới gầm xe buýt lộ vệt nhỏ của xe khác (`car#2`).
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (`vis=1.00`) chính xác. `car#17` (23×29, `vis=0.27`, 410 px) là ca bị che khuất 73% rất có giá trị để giữ làm mẫu khó vì vẫn nhận ra đèn pha và mũi xe. Ngược lại `car#2` (80×6, `vis=0.03`, 144 px) dưới gầm xe quá mảnh, gần như vô hình nên cần lọc bỏ.
- Cần cải thiện kịch bản: Đặt xe buýt quay dọc hoặc chếch làn đường để đèn pha không chiếu thẳng vào tường sát bên; giữ các ca xe ló 25–50% như `car#17` và bổ sung thêm người đi bộ bị xe buýt che một phần.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Ngã ba cạnh tường chắn bê tông; mặt đường ẩm bóng, hầu như không thấy hạt mưa. Xe buýt nằm ngang đường với đuôi xe sát mép vỉa hè trái; `person#3` đi ngang trước thân xe (`vis=1.00`); phía bên phải trên đường nhánh có một xe coupe đỏ (`car#14`) đang di chuyển rõ nét. Bố cục khá sạch nhưng người đi bộ chính vẫn không bị che khuất.
- Nhận xét nhãn: Cả 3 nhãn `bus#1` (615×263, `vis=0.99`), `person#3` (48×140, `vis=1.00`) và `car#14` (181×59, `vis=0.97`, cắt nhẹ ở mép phải) đều có mask mịn, box sát biên và đúng lớp.
- Cần cải thiện kịch bản: Tăng cường hiệu ứng mưa và vệt nước bắn trên kính/mặt đường, đồng thời di chuyển `person#3` sang vị trí vừa bước ra từ sau xe buýt hoặc từ hướng mũi xe `car#14` để tăng tính thử thách của tình huống nguy hiểm.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường thẳng giữa dải phân cách/vỉa hè bên trái và tường chắn bên phải; bánh sau xe buýt đè sát mép vỉa hè trái, đầu xe hướng sát vào tường chắn. `person#3` bước ngay trước bánh trước xe buýt (`vis=1.00`). Không có xe con hay người đi bộ nào khác xuất hiện trong tầm nhìn (dù `objects.json` có tới 41 object bị che phía sau).
- Nhận xét nhãn: Mask và box `bus#1` (564×230, `vis=0.98`) và `person#3` (38×122, `vis=1.00`) khớp chuẩn; không bỏ sót đối tượng nào nhìn thấy được.
- Cần cải thiện kịch bản: Tránh lặp lại cảnh kẹp giữa tường chắn và vỉa hè khiến xe buýt chắn ngang sát tường; đặt thêm xe cộ trên phần đường bên trái còn trống và điều chỉnh vị trí người đi bộ để có che khuất một phần.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư có nhà đá bên trái và hàng rào cây, ghế công viên, thùng rác nghiêng trên vỉa hè bên phải. Xe buýt nằm ngang đường (đuôi chạm vỉa hè trái). Frame này có 2 người: `person#3` đi trước bánh trước xe buýt (`vis=1.00`) và `person#7` (nữ mặc áo xanh, quần tối) đứng cứng đờ trên vỉa hè phải; không có xe khác và vẫn không thấy mưa rơi rõ.
- Nhận xét nhãn: `bus#1` (`vis=0.98`), `person#3` (48×145, `vis=1.00`) và `person#7` (53×187, `vis=1.00`) đều được vẽ box và mask rất sát, đúng lớp. Không có lỗi sót nhãn.
- Cần cải thiện kịch bản: Cho người trên vỉa hè di chuyển tự nhiên thay vì đứng yên nhìn thẳng một chỗ, đa dạng hóa trang phục/tư thế người đi bộ chính, và đưa thêm xe con phía trước hoặc người đi bộ khuất sau đầu xe buýt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng cạnh tường gạch thấp bên phải, phía xa bên trái thấy cầu vượt sắt đỏ. Bề mặt đường ướt lộ rõ các ô vuông texture lặp lại thiếu tự nhiên; không thấy giọt mưa. Xe buýt chắn ngang đường, `person#3` đi trước bánh sau (`vis=1.00`), hoàn toàn vắng bóng các xe khác.
- Nhận xét nhãn: `bus#1` (656×298, `vis=0.98`) và `person#3` (53×148, `vis=1.00`) được gán nhãn chính xác, ôm sát phần thân và lốp xe; không sót nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm phương tiện chạy trên đoạn đường rộng phía sau, tăng hiệu ứng mưa/sương để che bớt lỗi texture mặt đường lặp lại, và đặt xe buýt lệch góc tự nhiên hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đoạn đường rẽ phải có vỉa hè gạch nâu bên trái và hàng rào gỗ trắng cùng cây xanh bên phải; có vài tia mưa rất mảnh ở vùng tối phía trên, mặt đường bóng ướt. Xe buýt đứng gần như hết chiều ngang lòng đường (đuôi chồm lên lề trái), `person#3` bước ngay trước thân xe (`vis=1.00`). Không có xe khác.
- Nhận xét nhãn: Box và mask cho `bus#1` (726×292, `vis=0.99`) và `person#3` (52×163, `vis=1.00`) rất sát và chuẩn xác; không có đối tượng thừa hoặc thiếu.
- Cần cải thiện kịch bản: Điều chỉnh khoảng cách xe buýt ra xa hơn (đúng 10–12 m thay vì chiếm gần hết khung hình) và tránh để đuôi xe chồm lên vỉa hè; thêm người đi bộ ló ra từ phía sau hàng rào hoặc mép xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn có đèn giao thông đỏ ở cả hai phía và các dãy nhà gạch phía sau; độ sáng hơi thấp hơn ban ngày (`lum=71.1`), mặt đường hơi ướt nhưng không thấy rõ mưa. Xe buýt nằm vuông góc giữa giao lộ, `person#3` đi ngay trước cửa lên xuống (`vis=1.00`). Dù là ngã tư lớn nhưng không có bất kỳ xe hay người nào khác.
- Nhận xét nhãn: `bus#1` (582×237, `vis=0.99`) và `person#3` (27×126, `vis=1.00`) có mask ôm sát, box chính xác (box người đi bộ hẹp do bước nghiêng tay ép sát người); không sót nhãn.
- Cần cải thiện kịch bản: Tại giao lộ đèn đỏ cần có xe dừng chờ và người đi bộ qua vạch, đồng thời đặt xe buýt theo đúng hướng rẽ/lưu thông chứ không đứng ngang ngã tư trống trơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường nằm ngay dưới gầm cầu vượt có dầm thép phía trên và trụ bê tông tròn lớn bên phải; phần đầu xe buýt và gương chiếu hậu áp sát/chạm nhẹ vào trụ cầu bê tông bên phải. `person#3` đi phía trước bánh trước xe buýt (`vis=1.00`). Không thấy mưa do đứng dưới gầm cầu và không có xe cộ nào khác.
- Nhận xét nhãn: Mask và box của `bus#1` (594×258, `vis=0.99`) và `person#3` (41×128, `vis=1.00`) chuẩn xác, phần gương phải lọt vào sau trụ một chút nhưng vẫn tách mask đúng. Không sót nhãn.
- Cần cải thiện kịch bản: Thêm vùng đệm an toàn quanh trụ cầu để xe buýt không spawn sát/va chạm cột cầu vượt, hạn chế spawn dưới gầm cầu khi đang kiểm thử điều kiện mưa đêm, và bổ sung người/xe phía xa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đoạn đường dưới cầu vượt, có đèn tín hiệu đỏ phía bên phải. Xe buýt nằm chắn ngang vạch vàng kép; `person#3` đi ngay trước bánh sau (`vis=1.00`). Điểm tích cực là bên trái có xe con xanh đậm (`car#4`) bật đèn pha đang chạy tới và bị đuôi xe buýt che một phần (`vis=0.58`), tạo ra tình huống giao thông thật hơn.
- Nhận xét nhãn: `bus#1` (`vis=0.98`), `person#3` (`vis=1.00`) và `car#4` (129×77, `vis=0.58`) đều được gán nhãn chuẩn, sát biên; rất nên giữ `car#4` làm mẫu che khuất bán phần. Riêng `car#2` (6×2, `vis=0.00`, chỉ 9 px gần bàn chân `person#3`) là nhãn nhiễu hoàn toàn không nhìn thấy được — bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ mọi annotation có diện tích nhỏ hơn ngưỡng (ví dụ `< 150 px²` hoặc `vis < 0.1` như `car#2`), đồng thời đặt thêm người đi bộ đang ló ra phía trước mũi xe `car#4` hoặc sau đuôi xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Bên trong hầm chui** với tường gạch trắng bên phải, đèn huỳnh quang trần hầm và cột bê tông lớn bên trái. Cột bê tông chắn ngang che mất phần đuôi xe buýt (`bus#1 vis=0.86`), còn `person#3` đi trước bánh trước (`vis=1.00`). Bối cảnh hoàn toàn không có mưa, sương hay ánh sáng chập tối như S-01; không có xe khác.
- Nhận xét nhãn: Nhãn `bus#1` (552×249, `vis=0.86`) cắt mask chính xác theo cạnh cột hầm, giữ box bao phần nhìn thấy của xe buýt; `person#3` (44×137, `vis=1.00`) ôm sát. Không sót nhãn.
- Cần cải thiện kịch bản: Loại bỏ khu vực hầm ngầm khỏi tập spawn của kịch bản mưa đêm S-01; nếu muốn giữ cảnh hầm để kiểm thử độ tối/che khuất thì cần tách thành một kịch bản riêng không yêu cầu mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu vượt dầm thép vàng, bên trái có hàng cây/ghế công viên, bên phải có tòa nhà gạch kính sáng (`lum=110.4` — sáng nhất cả lô). Đầu xe buýt và bánh trước trèo hẳn lên vỉa hè phải; `person#3` đi ngang giữa thân xe (`vis=1.00`). Khung cảnh quá sáng so với mô tả −8° chập tối, không có mưa hay phương tiện khác.
- Nhận xét nhãn: Mask và box của `bus#1` (683×282, `vis=0.98`) và `person#3` (49×153, `vis=1.00`) khớp chuẩn; không có lỗi thừa/thiếu nhãn.
- Cần cải thiện kịch bản: Giảm nguồn sáng nhân tạo dưới gầm cầu hoặc tránh khu vực có độ rọi quá cao khi mô phỏng chập tối, chặn vị trí spawn đè lên vỉa hè phải và tăng mật độ xe lưu thông.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Trong đường hầm tối (`lum=49.1`)**, trụ bê tông cực lớn ở giữa khung hình chia cắt xe buýt làm hai phần rời nhau (`bus#1 vis=0.66`). Đặc biệt `person#3` đứng ngay sát vùng bóng tối trước chân trụ bê tông nên người rất tối, khó phân biệt trên ảnh RGB. Bối cảnh hầm tiếp tục sai điều kiện mưa đêm ngoài trời.
- Nhận xét nhãn: Mask `bus#1` tách đúng hai mảnh thân xe ở hai bên trụ hầm, dùng chung một `instance_id` và một bounding box lớn bao trùm cả phần trụ ở giữa (`vis=0.66`) — đây là ca split-occlusion điển hình (nên giữ để kiểm thử nhưng cần lưu ý khi đánh giá IoU). `person#3` (53×150, `vis=1.00`) ôm sát dù ảnh tối.
- Cần cải thiện kịch bản: Loại bỏ điểm spawn trong hầm đối với S-01; tăng độ tương phản (đèn xe/đèn đường/áo sáng màu hơn) hoặc kiểm tra mức độ che khuất hợp lý thay vì đặt xe buýt kẹt sau trụ lớn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch qua đường (zebra crosswalk) và mức sáng tối hơn (`lum=40.0`), sát với cảm giác chập tối/đêm nhất trong lô; mặt đường ẩm bóng nhưng vẫn ít tia mưa. Xe buýt dừng chắn ngang ngay sau vạch qua đường; `person#3` đi bộ trên vạch nhưng vẫn ở phía trước mũi/thân xe buýt (`vis=1.00`). Phía đầu xe buýt có xe con đỏ `car#6` bật đèn pha tiến tới (`vis=0.46`).
- Nhận xét nhãn: `bus#1` (`vis=0.99`), `person#3` (`vis=1.00`) và `car#6` (57×36, `vis=0.46`) được gán mask/box chính xác; `car#6` là ca che khuất bán phần tốt nên giữ. Riêng `car#2` (3×3, `vis=0.00`, 7 px sát bánh sau xe buýt) là nhãn rác cần lọc bỏ hoàn toàn.
- Cần cải thiện kịch bản: Dùng mức chiếu sáng đêm như frame này làm chuẩn nhưng tăng cường hạt mưa, lọc nhãn dưới ngưỡng diện tích tối thiểu, và cho `person#3` xuất phát từ phía sau đầu xe buýt (gần `car#6`) để tạo tình huống khuất tầm nhìn đúng nghĩa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới cầu vượt thép dài bên trái, nhà hai tầng bên phải. Xe buýt nằm chắn ngang vạch vàng kép và bánh trước chạm mép vỉa hè phải; `person#3` đi trước thân xe (`vis=1.00`). Phía rất xa dọc lòng đường bên trái dưới cầu vượt có một chấm sáng nhỏ của xe con `car#4`.
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (`vis=1.00`) chuẩn xác. Nhãn `car#4` (9×4, `vis=1.00`, 27 px) ở quá xa, chỉ là một vệt sáng 9×4 px không rõ hình dạng xe — nên lọc bỏ theo `min_area` (~20×20 px hoặc tương đương) khi huấn luyện.
- Cần cải thiện kịch bản: Đưa các xe tự do tiến gần hơn vào vùng 15–40 m trước camera, đặt ngưỡng lọc kích thước tối thiểu cho đối tượng ở quá xa, và tránh để bánh xe buýt đè lên mép lề phải.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Frame tối nhất cả lô (`lum=30.7`), nằm sát cửa hầm/mố cầu tối om bên trái che khuất khoảng 20% phần đuôi xe buýt (`bus#1 vis=0.80`). `person#3` đứng ngay rìa vùng tối sát bức tường phía trước bánh sau xe buýt, quần áo tối hòa vào bóng tường khiến mắt thường rất khó nhận ra ngay lập tức; không thấy xe khác hay mưa rơi.
- Nhận xét nhãn: `bus#1` (492×243, `vis=0.80`) cắt mask đúng tại mép tường chắn bên trái; `person#3` (29×131, `vis=1.00`) ôm sát phần nhìn thấy dù thiếu sáng nghiêm trọng. Không sót nhãn.
- Cần cải thiện kịch bản: Cần bật đèn pha xe chủ (ego vehicle) để chiếu sáng vùng tối, tránh đặt xe buýt và người đi bộ dính sát vào mố cầu tối, đồng thời đa dạng màu trang phục người đi bộ để kiểm tra cả trường hợp sáng và tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố trước tòa nhà bo cong có cửa gara bên phải (cùng khu vực với ảnh 12); độ sáng cao (`lum=93.5`), không thấy mưa. Xe buýt chắn ngang vạch vàng kép; `person#3` đi phía trước bánh trước (`vis=1.00`). Bên phải trên vỉa hè có thêm `person#29` (nam mặc áo kẻ, quần jean) đứng quay lưng vào tòa nhà. Xa góc trái có một ki-ốt nhỏ màu vàng.
- Nhận xét nhãn: Cả 3 nhãn `bus#1` (`vis=0.98`), `person#3` (`vis=1.00`) và `person#29` (40×92, `vis=1.00`) đều chính xác và ôm sát đối tượng; ki-ốt bên trái không phải phương tiện/người nên không bị gán nhầm. Không sót nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe con trên đường, cho người đi bộ trên vỉa hè đi lại hoặc hướng vào lòng đường, và tránh lặp lại cùng một góc phố/bối cảnh quá nhiều lần trong cùng một lô 30 ảnh.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đảo giao thông bên trái, cột đèn tín hiệu màu trắng dựng ngay sát mũi xe buýt bên phải, và quảng trường phía sau. Bánh trước xe buýt leo lên vỉa hè sát chân cột đèn; `person#3` bước ngay phía trước thân xe (`vis=1.00`). Mặt đường chỉ hơi ướt nhẹ, không có mưa hay xe cộ khác.
- Nhận xét nhãn: Mask và box `bus#1` (598×245, `vis=0.98`) và `person#3` (40×131, `vis=1.00`) chuẩn xác, ôm sát phần nhìn thấy; không sót nhãn.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm với cột đèn và lề đường khi đặt xe buýt, thêm xe chờ đèn đỏ ở làn bên kia và bố trí người đi bộ ló từ sau xe buýt thay vì đứng trước thân xe.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường cạnh tường chắn bê tông bên phải (giống khu vực ảnh 02 và 15); đèn pha xe buýt chiếu gắt vào tường, bánh trước leo sát mép lề phải. `person#3` bước trước bánh trước xe buýt (`vis=1.00`). Dưới gầm phần đuôi xe buýt lộ vệt nhỏ và ánh đèn hậu đỏ của một xe con phía sau (`car#2`).
- Nhận xét nhãn: `bus#1` (`vis=0.98`) và `person#3` (`vis=1.00`) chuẩn xác. Riêng `car#2` (81×11, `vis=0.09`, 428 px) chỉ lộ một dải rất hẹp gồm mép gầm/lốp dưới đuôi xe buýt, quá ít đặc trưng hình học của xe con nên nên lọc bỏ theo ngưỡng `min_visible >= 0.15–0.20`.
- Cần cải thiện kịch bản: Đổi hướng xe buýt chạy đúng chiều làn đường, lọc bỏ các ground-truth có `visibility` quá thấp dưới gầm xe, và thay đổi bản đồ/vị trí để không lặp lại đoạn tường chắn bê tông ở nhiều frame liên tiếp.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Sai lệch kịch bản che khuất và bố cục vật lý của xe buýt:** Ở toàn bộ 30 ảnh, người đi bộ chính (`person#3`) luôn là cùng một nhân vật mặc đồng phục vàng nâu đi ngay **trước mặt** xe buýt với `visibility = 1.00`, hoàn toàn không có frame nào người đi bộ bị xe buýt che khuất một phần như kịch bản "khuất sau xe buýt / bất ngờ ló ra". Xe buýt luôn xoay ngang 90° chắn vạch vàng kép và thường xuyên lỗi vật lý: leo lên vỉa hè/bãi cỏ (ảnh 02, 05, 09, 10, 11, 13, 23, 29, 30), đâm xuyên cây/cận cột (ảnh 02, 20), hoặc hơi hẫng bánh (ảnh 01).
  2. **Điều kiện thời tiết, ánh sáng và bối cảnh không đạt S-01:** Dù cấu hình yêu cầu mặt trời −8°, mưa 42, sương 12, đa số ảnh lại quá sáng (nhiều ảnh `lum` 85–110), hầu như không thấy hạt mưa rơi hay sương mù rõ, mặt đường ẩm lộ vân vuông lặp lại (ảnh 11, 17). Đặc biệt có tới 3 ảnh (08, 22, 24) sinh bên trong hầm chui và 5 ảnh (20, 21, 23, 26, 27) dưới/sát cầu vượt, làm mất hoàn toàn bối cảnh mưa đêm ngoài trời.
  3. **Mật độ giao thông thưa và nhiễu nhãn bị che quá nặng:** Dù thông số cho phép tối đa 40 xe và 20 người, thực tế 21/30 ảnh chỉ có đúng 2 nhãn nhìn thấy (`bus#1` + `person#3`), trong khi 457/533 đối tượng trong `objects.json` bị che hoàn toàn (`vis=0.0`). Đồng thời xuất hiện các nhãn `car` quá nhỏ hoặc bị che tới 91–99% dưới gầm xe buýt hay ở rất xa (ảnh 05, 08, 13, 21, 25, 26, 30) như `6×2 px` (`vis=0.00`), `3×3 px` (`vis=0.00`), `9×4 px` hay dải gầm `vis=0.01–0.09`.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em, người cao tuổi, người mặc đồ tối hoặc mang ô/áo mưa) mới ló 30–70% thân người từ sau đuôi hoặc đầu xe buýt đang dừng đúng làn.
  - Xe con chạy ngược/cùng chiều ở làn kế bên và người đi xe hai bánh trong đêm mưa có đèn pha/đèn đường hắt sáng, phản chiếu mặt đường ướt rõ rệt.
  - Bối cảnh đường hẹp khu dân cư, ngã tư đông giờ cao điểm, điều kiện sương mù dày hoặc ngược sáng gây chói camera, và bối cảnh giao thông Việt Nam.
- Đề xuất kịch bản cho lần chạy sau:
  - **Lọc địa điểm & kiểm tra va chạm:** Chỉ lấy các waypoint ngoài trời (cấm spawn trong hầm ngầm và sát trụ cầu), kiểm tra navmesh/bounding-box clearance trước khi đặt xe để tránh leo lề hay xuyên cây, đồng thời giảm tần suất lặp lại cùng một đoạn tường chắn ở `Town03` (có thể kết hợp thêm `Town05`, `Town10HD` và nhiều seed khác nhau).
  - **Chỉnh vị trí xe buýt & pha xuất hiện của người đi bộ:** Đặt xe buýt dừng dọc hoặc hơi chếch lề đường/trạm buýt ở khoảng 10–15 m; tạo chuỗi frame người đi bộ di chuyển từ phía sau xe buýt bước ra lòng đường để thu được dải `visibility` từ `0.2` đến `0.8`, kèm đa dạng blueprint người (trẻ em, áo tối/sáng, mang balo/ô) và nhiều mẫu xe buýt/ô tô khác nhau.
  - **Tinh chỉnh thời tiết, đèn & ngưỡng lọc nhãn:** Tăng cường hiệu ứng hạt mưa (`precipitation` 60–80, bật mưa kính/sương `fog` 25–40), bật đèn pha xe chủ và đèn các xe khác khi sun `−8°`; spawn thêm xe/người trong bán kính 15–50 m phía trước camera; và cấu hình pipeline lọc nhãn (`min_area >= 225–400 px²`, `min_visible >= 0.15`) để loại bỏ các mảnh gầm xe `vis < 0.1` và các đốm xa `< 10 px`.
