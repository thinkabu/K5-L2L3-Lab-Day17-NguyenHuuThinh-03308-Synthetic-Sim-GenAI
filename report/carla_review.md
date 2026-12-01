# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh chập tối trên đường phố có tòa nhà gạch đỏ bên trái, mặt đường ẩm phản chiếu đèn pha nhưng hầu như không thấy hạt mưa rơi hay sương mù (chưa đạt mức mưa 42, sương 12 của S-01). Xe buýt `bus #1` đỗ chắn ngang vạch vàng kép giữa đường và phần gầm hơi hở, bánh trước trông như nhấc nhẹ khỏi mặt đường; người đi bộ `person #3` (mặc đồ bảo hộ màu be) đi ngang phía trước mặt xe buýt chứ không bị xe buýt che khuất. Không có xe con hay người đi bộ nào khác xuất hiện trong khung hình (dù metadata có 14 object bị che khuất hoàn toàn).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.986`, `[224, 73, 579, 242]`) và `person #3` (`vis=1.00`, `[528, 208, 42, 128]`) ôm rất sát thân vật thể, không sót đối tượng nào nhìn thấy. Các xe/người ở xa bị che hoàn toàn (`bbox_xywh: null`) được bỏ qua hợp lý.
- Cần cải thiện kịch bản: Bật hiệu ứng hạt mưa rơi rõ hơn trên camera (`rain >= 60` hoặc thêm giọt nước trên kính), đặt `person #3` đi từ phía sau hoặc vòng qua đầu/đuôi xe buýt để tạo pha bị che khuất một phần thay vì đi lộ hoàn toàn phía trước thân xe, và tăng thêm 2–3 xe/người đi bộ ở làn đối diện.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt `bus #1` nằm chắn ngang đường sát bức tường chắn bê tông bên phải, phần đuôi leo lên vỉa hè bên trái và bị một thân cây xanh xuyên thẳng vào khoang hành khách (lỗi va chạm vật thể nghiêm trọng). Ánh sáng chập tối, mặt đường ướt bóng nhưng thiếu vệt mưa rơi và sương mù so với S-01; `person #3` vẫn là cùng một mẫu nhân vật áo be đi bộ hoàn toàn lộ thiên ngay trước bánh trước xe buýt, xung quanh trống trải dù metadata ghi nhận tới 39 object khác bị che khuất.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.938`) tách khá chính xác phần tán lá và thân cây đè lên thân xe, nhưng box `[96, 52, 659, 271]` vẫn bao trùm cả vùng bị cây che; `person #3` (`vis=1.00`) được gán box sát người, không thiếu nhãn vật thể nhìn thấy.
- Cần cải thiện kịch bản: Kiểm tra vùng trống/va chạm (collision check) trước khi spawn xe buýt để tránh đâm xuyên cây và tường chắn; đặt lại hướng xe buýt chạy song song hoặc hơi chéo làn đường thay vì chắn vuông góc lên vỉa hè.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư rộng ban đêm, có thể thấy vài vệt mưa mờ thẳng đứng ở góc trái và mặt đường ẩm phản sáng, tuy nhiên sương mù rất nhạt so với mức 12. `bus #1` chắn ngang vạch vàng kép giữa giao lộ; `person #3` (vẫn cùng model mặc đồ be) đi ngay chính diện trước hông xe buýt (`vis=0.999`) nên không có tình huống che khuất tầm nhìn; giao lộ hoàn toàn vắng bóng xe con phía trước hay xe tự do như mô tả trong S-01.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.987`, `[133, 75, 569, 240]`) và `person #3` (`vis=0.999`, `[394, 210, 40, 120]`) rất chuẩn xác, mask tách sạch nền và vạch đường. Không phát hiện vật thể bị bỏ sót.
- Cần cải thiện kịch bản: Tăng mật độ giao thông quanh ngã tư (thêm xe dừng đèn đỏ hoặc rẽ ở làn đối diện), đồng thời dịch chuyển vị trí người đi bộ ra sau mũi/đuôi xe buýt để tạo các frame ló nửa người (`visibility` khoảng 0.3–0.7).

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đuôi xe buýt `bus #1` nằm hẳn trên vỉa hè sát thân cây bên trái, cành lá chạm nhẹ vào góc trên bên trái nóc xe; phía xa bên phải có một xe con màu đỏ `car #16` đang chạy ngang qua. Thời tiết ẩm ướt ban đêm nhưng mưa hầu như không nhìn thấy; `person #3` đứng sát mép vỉa hè ngay trước đuôi xe buýt (lộ thiên hoàn toàn), chưa thể hiện tình huống người bất ngờ băng qua từ phía khuất của xe buýt.
- Nhận xét nhãn: Cả 3 đối tượng nhìn thấy đều được gán nhãn tốt: `bus #1` (`vis=0.926`, phần tán lá che được loại khỏi mask), `person #3` (`vis=1.00`), và `car #16` (`vis=1.00`, `[774, 227, 129, 39]`) có box vừa khít thân xe.
- Cần cải thiện kịch bản: Giữ lại bối cảnh có xe khác (`car #16`) làm nền giao thông thực tế hơn, nhưng cần dịch xe buýt xuống lòng đường (không leo vỉa hè) và bố trí người đi bộ bước từ sau thân cây hoặc từ sau đuôi xe buýt xuống lòng đường.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt `bus #1` tiến gần camera hơn, đầu xe đâm lên vỉa hè lát gạch bên phải còn bánh sau bên trái hơi lơ lửng trên mặt đường; góc nhìn khá gần nên không thấy đầu/đuôi xe thoáng. Ánh sáng tối vừa, mặt đường phản chiếu mờ, mưa không rõ; `person #3` đi giữa lòng đường trước thân xe buýt. Ngoài ra phía xa sau đầu xe buýt bên phải có một khối đỏ nhỏ giống xe buýt/ki-ốt.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=0.999`) chuẩn, nhưng **`car #4`** (`[444, 295, 77, 5]`, `vis=0.012`) chỉ là một vệt rất mỏng cao 5 px lọt dưới gầm xe buýt, mắt thường gần như không nhận ra đó là ô tô — **nên lọc bỏ** nhãn này vì `visibility` quá thấp và box quá dẹt, dễ gây nhiễu khi huấn luyện.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc hậu kỳ (`visibility >= 0.15` hoặc `min_area` / chiều cao tối thiểu) cho nhãn xe bị che dưới gầm xe buýt; giữ khoảng cách xe buýt ổn định 10–12 m để không tràn sát mép trái ảnh.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bối cảnh đoạn đường cong có tường bê tông bên trái và dãy nhà bên phải; `bus #1` dừng chắn ngang đường với đầu xe chạm mép vỉa hè. Độ sáng hơi cao so với "đêm mưa", không thấy vệt mưa rơi hay sương mù; `person #3` (vẫn là nhân vật đồ be quen thuộc) đi bộ lộ thiên trước cửa lên xuống xe buýt. Chỉ có 1 xe buýt và 1 người đi bộ, không có xe con nào khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.985`, `[180, 69, 628, 255]`) và `person #3` (`vis=1.00`, `[560, 208, 44, 138]`) chính xác, gương chiếu hậu bên phải của xe buýt cũng được bao vào box đầy đủ.
- Cần cải thiện kịch bản: Giảm độ sáng tổng thể của đèn đường/môi trường hoặc hạ thêm góc mặt trời để đúng chất chập tối, bổ sung đa dạng trang phục và vóc dáng người đi bộ (thay vì lặp lại đúng 1 model nhân vật).

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có thêm 2 xe con tham gia cảnh: `car #12` (sedan xanh đậm) đang chạy trên phần đường/vỉa hè bên trái và `car #7` nằm khuất phía sau xe buýt, lộ gầm dưới thân xe buýt. Mưa nhẹ gần như không thấy, mặt đường ướt bóng; `bus #1` vẫn đặt ngang đường với bánh sau sát mép dải phân cách; `person #3` đi bộ lộ thiên phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.986`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.935`, `[0, 233, 207, 71]`) đều gán nhãn tốt. Riêng **`car #7`** (`[428, 283, 82, 18]`, `vis=0.183`) chỉ thấy phần lốp và gầm xe dưới bụng xe buýt, lại giao cắt với chân của `person #3` — đây là ca che khuất rất nặng, nên cân nhắc **lọc bỏ** nếu đặt ngưỡng `visibility >= 0.2` (hoặc giữ riêng cho tập test occlusion khó).
- Cần cải thiện kịch bản: Đảm bảo `car #12` bám đúng làn đường thay vì chạy sát mép dải phân cách rộng như vỉa hè; đẩy `car #7` lùi ra phía sau hoặc lệch sang ngang một chút để lộ thân xe tự nhiên hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Khung cảnh nằm **bên trong hầm chui** sáng đèn huỳnh quang (hoàn toàn không có mưa, không phản ánh điều kiện chập tối/đêm mưa của S-01). Xe buýt `bus #1` bị đặt chắn ngang lọt thỏm giữa trụ bê tông lớn bên trái và tường gạch men trắng bên phải (vị trí phi thực tế, ngoài đời xe không thể quay ngang trong hầm hẹp như vậy); `person #3` đi ngay trước đuôi xe buýt trong bóng tối gần trụ hầm.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.00`) ôm sát vật, nhưng **`car #2`** (`[240, 286, 38, 9]`, `vis=0.031`) chỉ là dải pixel cao 9 px dưới gầm xe buýt bị chân `person #3` che một phần — **cần lọc bỏ** vì không thể nhận dạng được là ô tô.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn nằm bên trong đường hầm (tunnel) khi sinh kịch bản S-01 đêm mưa ngoài trời, và thêm ràng buộc kiểm tra bề rộng làn đường đủ cho chiều dài xe buýt.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt `bus #1` nằm chắn ngang đường trước tòa nhà tường gạch trắng gắn nhiều cục nóng điều hòa, hai bánh trước đỗ hẳn lên vỉa hè bên phải. Mặt đường ướt phản chiếu nhẹ nhưng hầu như không thấy giọt mưa hay sương mù; `person #3` đi bộ ngay trước vạch liền bên phải, hoàn toàn không bị che khuất; vắng hoàn toàn xe con và người đi bộ khác.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.988`, `[107, 52, 614, 275]`) và `person #3` (`vis=1.00`, `[506, 209, 43, 133]`) rất sạch và khớp mask. Không có vật thể bị bỏ sót.
- Cần cải thiện kịch bản: Tránh để xe buýt leo lên vỉa hè (chỉnh tọa độ spawn theo tâm làn đường), bổ sung thêm xe chạy phía sau/bên cạnh và thêm người đi bộ thứ hai bước ra từ đầu hoặc đuôi xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Bối cảnh đoạn đường cong khu dân cư ít nhà, bánh trước xe buýt hơi ăn vào thảm cỏ bên phải còn bánh sau gần mép đường cong; bề mặt nhựa đường góc dưới trái lộ rõ các mảng lưới texture hình vuông lặp lại khá giả. Trời tối nhưng không thấy mưa rơi rõ; `person #3` đi ngay cạnh bánh sau xe buýt, không bị che khuất; không có xe khác trong cảnh.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.980`, `[122, 67, 604, 255]`) và `person #3` (`vis=1.00`, `[318, 210, 45, 129]`) sát vật thể, không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Giảm độ bóng đồng nhất hoặc chỉnh roughness vật liệu mặt đường để bớt lộ ô vuông lặp lại trên Town03; dịch xe buýt khỏi thảm cỏ lề đường và thêm phương tiện lưu thông ở đường nhánh.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng có tường gạch thấp hai bên; mặt đường ướt lộ rất rõ các ô vuông ghép texture (tiling) chạy dọc khung hình, ánh sáng hơi sáng và thiếu hẳn hạt mưa hay hiệu ứng sương mù. `bus #1` nằm chắn ngang từ vạch vàng kép qua hết làn phải, mũi xe sát lề cỏ; `person #3` đi bộ lộ thiên trước thân xe buýt; không có xe khác hay người khác.
- Nhận xét nhãn: `bus #1` (`vis=0.989`) và `person #3` (`vis=1.00`) được gán box và mask chính xác, không sót nhãn nào.
- Cần cải thiện kịch bản: Điều chỉnh thời tiết tăng `rain_intensity` và `fog_density` để hạt mưa và độ mờ khí quyển rõ rệt hơn (đồng thời che bớt lỗi tiling thô trên mặt đường), và thêm người đi bộ phía sau xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt `bus #1` nằm rất gần trước mũi xe gắn camera (chiếm phần lớn bề ngang khung hình `[46, 32, 680, 302]`), chắn ngang cả hai làn đường trước khu chung cư. Mưa rất nhẹ (gần như không thấy), mặt đường vẫn lộ ô vuông texture; `person #3` đứng ngay trước bánh sau bên chữ "CARLA", hoàn toàn lộ thiên; không thấy thêm bất kỳ xe nào dù metadata có 34 object bị che.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.978`) và `person #3` (`vis=1.00`) ôm khít vật thể, không bị lem sang nền hay cửa cuốn tòa nhà phía sau.
- Cần cải thiện kịch bản: Giữ khoảng cách spawn xe buýt đúng 10–12 m ổn định hơn, đa dạng hóa góc nghiêng của xe buýt (không lúc nào cũng xoay ngang 90°) và thêm các xe đi cùng/ngược chiều trong tầm nhìn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đúng vị trí bức tường chắn bê tông như ảnh 02 (`097fbf54.png`): đầu xe buýt rọi đèn pha thẳng vào tường chắn bên phải, đuôi xe vắt ngang mép vỉa hè. Có một xe con phía sau xe buýt ló nhẹ ở đuôi xe (`car #17`) và ánh đèn hậu đỏ dưới gầm; `person #3` vẫn đi lộ thiên phía trước xe buýt; thiếu vệt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.989`) và `person #3` (`vis=1.00`) chuẩn. **`car #17`** (`[222, 235, 23, 29]`, `vis=0.265`) là ca xe bị che một phần khá hay (nên giữ làm mẫu occlusion), ngược lại **`car #2`** (`[256, 284, 80, 6]`, `vis=0.028`) chỉ là vệt gầm xe cao 6 px — **nên lọc bỏ**.
- Cần cải thiện kịch bản: Tránh spawn lặp lại tại cùng một khúc cua tường chắn; xoay xe buýt theo chiều dọc làn đường để đầu xe không rọi thẳng vào tường và lọc các nhãn `visibility < 0.1`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Vẫn ở khu vực tường chắn bê tông quen thuộc (tương tự ảnh 02 và 13), nhưng lần này góc đường thoáng hơn về bên phải nên thấy thêm xe con màu đỏ `car #14` đang chạy trên làn giao nhau. Đuôi xe buýt `bus #1` chồm lên mép vỉa hè; `person #3` đi lộ thiên ở giữa đường; hiệu ứng mưa và sương mù vẫn rất mờ nhạt.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.987`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.968`, `[779, 227, 181, 59]`) đều rất sạch và sát biên, đây là một trong số ít ảnh có nhãn `car` rõ ràng, chất lượng tốt.
- Cần cải thiện kịch bản: Đưa xe buýt ra đúng phần lòng đường (tránh leo vỉa hè), tăng cường hạt mưa/sương mù cho đúng S-01 và thêm người đi bộ thứ hai ở phía khuất của xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lặp lại gần như y hệt cảnh ở ảnh 02 và 13 tại bức tường chắn bê tông; bánh sau xe buýt hơi lún vào mép vỉa hè/dải phân cách, đầu xe sát tường. `person #3` đi ngay trước bánh trước bên phải, không bị che khuất; ánh sáng đèn đường làm nền khá sáng, chưa thấy mưa rơi rõ và không có xe khác xuất hiện (dù có tới 41 object bị che hoàn toàn trong metadata).
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.981`) và `person #3` (`vis=0.999`) sát vật, không thiếu nhãn vật thể nào nhìn thấy.
- Cần cải thiện kịch bản: Đặt khoảng cách tối thiểu giữa các điểm spawn trên Town03 để không bị trùng lặp cùng một góc tường chắn nhiều lần; đưa các xe tự do vào đúng vùng camera quan sát được.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Cảnh đường phố hai làn xe sạch đẹp hơn, cuối cùng đã xuất hiện thêm **người đi bộ thứ hai** (`person #7`, nữ mặc áo hai dây xanh đứng trên vỉa hè bên phải). Tuy nhiên xe buýt `bus #1` vẫn chắn ngang vuông góc qua cả hai làn đường, `person #3` đi trước bánh trước xe buýt không bị che khuất; mưa và sương mù rất yếu, không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.978`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`, `[759, 187, 53, 187]`) được gán nhãn chuẩn xác, không chồng lấn nhầm.
- Cần cải thiện kịch bản: Cho `person #7` di chuyển xuống lòng đường hoặc đứng lấp sau đầu/đuôi xe buýt để tạo ca che khuất tự nhiên, tăng hiệu ứng mưa và bổ sung xe con trong cảnh.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bối cảnh cạnh cầu vượt/tường gạch thấp rất giống ảnh 11 (`5b7d2bfe.png`). Xe buýt `bus #1` chắn ngang đường, phần đuôi bên trái hơi lơ lửng không có bóng tiếp xúc rõ dưới bánh sau; mặt đường lộ rõ các ô vuông texture lặp lại. `person #3` đi trước bánh sau xe buýt, không bị che; không có mưa rõ hay xe con khác.
- Nhận xét nhãn: `bus #1` (`vis=0.984`, `[139, 39, 656, 298]`) và `person #3` (`vis=1.00`, `[278, 206, 53, 148]`) có mask và box rất chính xác, không sót vật thể.
- Cần cải thiện kịch bản: Chỉnh độ cao spawn xe buýt bám sát mặt đường (ground snapping), tăng cường hiệu ứng mưa/sương mù và đa dạng hóa hướng xe buýt cũng như mẫu người đi bộ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Hai bên có hàng rào trắng và vỉa hè gạch đỏ; `bus #1` đỗ chắn ngang cả lòng đường với đuôi xe gác lên vỉa hè trái và đầu xe sát lề phải. Vẫn chỉ có `person #3` đi bộ lộ thiên giữa đường trước thân xe buýt; mặt đường bóng ướt nhưng gần như không thấy mưa rơi và vắng bóng các xe khác (dù metadata ghi 26 object bị che).
- Nhận xét nhãn: `bus #1` (`vis=0.986`, `[102, 46, 726, 292]`) và `person #3` (`vis=1.00`, `[530, 205, 52, 163]`) có nhãn chuẩn xác, tách rõ phần mũi tên rẽ trên mặt đường.
- Cần cải thiện kịch bản: Giảm chiều ngang chiếm đường phi thực tế của xe buýt bằng cách đặt xe buýt đỗ song song sát lề phải (như xe buýt dừng đón trả khách) rồi cho người đi bộ bước ra từ phía trước/sau xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư đèn đỏ ban đêm khá chân thực về ánh sáng tòa nhà và đèn tín hiệu, nhưng `bus #1` vẫn nằm chắn ngang ngay trên vạch dừng và `person #3` đi bộ trước thân xe ở tư thế nhìn nghiêng hoàn toàn (`27×126` px). Không thấy xe con nào dừng chờ đèn đỏ, vệt mưa rơi và sương mù hầu như không nhận ra.
- Nhận xét nhãn: `bus #1` (`vis=0.988`) và `person #3` (`vis=1.00`, `[501, 210, 27, 126]`) được gán sát, box người đi bộ mảnh nhưng khớp đúng tư thế đi nghiêng.
- Cần cải thiện kịch bản: Tại giao lộ đèn tín hiệu cần có thêm 2–4 xe con dừng chờ đèn hoặc đi ngang để đúng mật độ tối đa 40 xe của S-01, và thêm mưa rơi rõ hơn dưới ánh đèn đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới gầm cầu vượt thép; đầu xe buýt `bus #1` chạm/cắm sát vào trụ cột bê tông lớn bên phải, đuôi xe vắt ngang vạch vàng kép. Mặt đường phản chiếu sáng nhưng vẫn lộ ô vuông texture nhẹ và thiếu mưa rơi; `person #3` đi bộ trước bánh trước xe buýt, hoàn toàn lộ thiên; không có xe hay người khác.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.00`) ôm sát vật thể, không bị lẫn trụ cầu vào mask của xe buýt.
- Cần cải thiện kịch bản: Tránh đặt xe buýt đâm sát trụ cầu vượt; tận dụng chính trụ cầu vượt hoặc thân xe buýt để tạo các frame người đi bộ bị che một phần (`visibility` khoảng 0.4–0.7) thay vì lộ 100%.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bối cảnh dưới cầu vượt tương tự ảnh 20, nhưng có thêm xe con màu xanh đậm `car #4` ló phần đầu khá tự nhiên từ phía sau đuôi xe buýt bên trái. Xe buýt `bus #1` vẫn chắn ngang đường, `person #3` đi ngang trước chữ "CARLA" hoàn toàn lộ thiên; mặt đường ẩm nhưng thiếu hạt mưa rơi và sương mù.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.580`, `[49, 234, 129, 77]`) đều tốt (riêng `car #4` là ca xe bị che một nửa rất hữu ích). Tuy nhiên **`car #2`** (`[307, 294, 6, 2]`, `vis=0.001`) chỉ là một chấm 6×2 px ngay mũi chân người đi bộ — **lỗi nhiễu nặng cần lọc bỏ ngay**.
- Cần cải thiện kịch bản: Bắt buộc bật lọc `min_area` và `min_visibility` để loại bỏ các box rác vài pixel như `car #2`; bổ sung thêm tình huống người bị xe buýt che khuất tương tự cách `car #4` bị che.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh **trong đường hầm** (lặp lại lỗi tương tự ảnh 08): đèn hầm sáng rõ, không có mưa/sương hay bầu trời chập tối như S-01. Phần đuôi xe buýt `bus #1` bị cột trụ bê tông lớn bên trái che/cắm xuyên vào thân xe, đầu xe sát vỉa hè tường gạch trắng; `person #3` đi lộ thiên trước cửa xe buýt.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.862`) tách sạch theo mép trụ hầm, nhưng box `[230, 74, 552, 249]` thực chất bị kéo tới phần xe đang cắm vào khối bê tông; `person #3` (`vis=1.00`) khớp sát.
- Cần cải thiện kịch bản: Loại đường hầm khỏi danh sách waypoint sinh dữ liệu S-01 (hoặc chỉ cho phép chạy dọc làn trong hầm chứ không quay ngang đâm vào cột trụ).

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới cầu vượt thép vào ban đêm; bánh trước xe buýt `bus #1` nằm sát mép vỉa hè cạnh dãy ki-ốt cửa kính xanh, đầu xe hơi chếch lên lề. `person #3` đi bộ ngay trước bánh trước, không bị che khuất; mặt đường phản sáng nhưng không thấy mưa rơi và vắng hoàn toàn các phương tiện khác.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.984`, `[159, 51, 683, 282]`) và `person #3` (`vis=1.00`, `[485, 206, 49, 153]`) chuẩn xác, không bị sót hay lem mask.
- Cần cải thiện kịch bản: Dịch xe buýt lùi lại đúng lòng đường để không đè lên vỉa hè, đồng thời thêm xe đang di chuyển ở làn dưới cầu vượt và tăng cường mưa/sương mù.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi hình học nặng nhất trong lô:** bên trong hầm chui, một trụ bê tông lớn đâm xuyên qua chính giữa thân xe buýt `bus #1`, chia xe buýt thành hai mảnh rời ở hai bên cột trụ. `person #3` đi sát ngay trước trụ tối nên độ tương phản rất kém (chìm vào bóng trụ hầm), sai hoàn toàn tinh thần S-01 (đêm mưa ngoài trời, xe buýt chắn ngang đường).
- Nhận xét nhãn: Dù mask `bus #1` (`vis=0.660`) loại đúng phần trụ bê tông ở giữa và `person #3` (`vis=1.00`) ôm đúng người, nhưng bounding box của `bus #1` nối liền qua cả cột trụ (chứa vùng che khuất phi vật lý) nên ảnh này **nên loại khỏi tập dữ liệu**.
- Cần cải thiện kịch bản: Cấm spawn kịch bản cắt ngang trong hầm có trụ giữa đường, và kiểm tra va chạm (bounding box overlap với static mesh) trước khi ghi frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh ngã tư ban đêm có vạch qua đường (zebra crossing) khá hợp lý với kịch bản S-01, ánh sáng tối và có vài vệt mưa mờ. Xe buýt `bus #1` dừng ngay sát phía sau vạch sang đường, `person #3` đi trên vạch kẻ đường trước đầu xe buýt; phía sau đầu xe buýt có xe con đỏ `car #6` ló phần đầu khá tự nhiên. Tuy nhiên `person #3` vẫn đi lộ thiên hoàn toàn phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.457`, `[664, 235, 57, 36]`) được gán rất tốt. Nhưng **`car #2`** (`[294, 283, 3, 3]`, `vis=0.002`) chỉ là một điểm nhiễu 3×3 px dưới trục sau xe buýt — **cần lọc bỏ**.
- Cần cải thiện kịch bản: Giữ bối cảnh vạch sang đường như ảnh này làm chuẩn, nhưng cho thêm người đi bộ thứ hai xuất hiện từ phía sau đuôi/đầu xe buýt và lọc bỏ box dưới ngưỡng diện tích tối thiểu.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới gầm cầu vượt thép; bánh sau xe buýt `bus #1` hơi hở khỏi mặt đường, đầu xe chạm sát mép vỉa hè phải. Mặt đường ướt lộ rõ ô vuông texture ở tiền cảnh; `person #3` đi lộ thiên trước thân xe buýt. Ở rất xa dọc theo gầm cầu vượt bên trái có một chấm xe nhỏ (`car #4`).
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=1.00`) chuẩn. Riêng **`car #4`** (`[113, 230, 9, 4]`, `vis=1.00`) chỉ có kích thước 9×4 px (36 px²) ở quá xa — tuy không bị che (`vis=1.00`) nhưng **quá nhỏ để nhận diện bằng mắt hay mô hình**, nên lọc bỏ theo ngưỡng diện tích tối thiểu (`min_area_px2`).
- Cần cải thiện kịch bản: Đặt xe buýt hạ sát mặt đường, thêm người đi bộ khác giới tính/trang phục và lọc các nhãn ở quá xa có kích thước box dưới 20×20 px.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh đường dẫn lên/xuống hầm có tường cao hai bên; phần đuôi xe buýt `bus #1` bị vách tường tối bên trái che/ăn sâu vào trong (`vis=0.797`), còn đầu xe sát vỉa hè tường chắn bên phải. `person #3` đứng sát vùng tối bên vách tường trái nên rất tối và khó nhìn thấy bằng mắt thường; ánh sáng thiếu đồng đều, không thấy mưa rơi.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.797`) tách đúng phần thân xe nhìn thấy ngoài vách tường, `person #3` (`vis=1.00`) ôm đúng dáng người dù rất tối. Tuy vậy cảnh xe buýt xuyên tường này không hợp lệ về mặt vật lý.
- Cần cải thiện kịch bản: Tránh spawn tại lối ra/vào hầm hẹp có tường chắn sát hai bên đường khiến xe buýt bị cắt xuyên vào vách.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Cảnh đường phố ban đêm rộng rãi trước tòa nhà cao tầng, có thêm người đi bộ thứ hai `person #29` (nam mặc áo kẻ ca rô, quần jean) đứng trên vỉa hè mép phải — giúp đa dạng hóa mẫu người hơn. `bus #1` vẫn đỗ chắn ngang với bánh sau hơi hở mặt đường và bánh trước sát lề phải; `person #3` đi lộ thiên trước mũi xe buýt; không thấy mưa rơi rõ và thiếu xe con khác.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.980`), `person #3` (`vis=1.00`) và `person #29` (`vis=0.999`, `[904, 207, 40, 92]`) đều chính xác, không bỏ sót.
- Cần cải thiện kịch bản: Tận dụng các model người đi bộ đa dạng như `person #29` làm người chính băng qua đường (thay vì luôn dùng 1 model áo be `person #3`), kết hợp thêm xe con chạy trên đường và tăng hạt mưa.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ đèn đỏ ban đêm, đầu xe buýt `bus #1` gác lên mép vỉa hè sát cột đèn tín hiệu bên phải; `person #3` đi bộ lộ thiên trước thân xe buýt; mặt đường ẩm phản chiếu ánh đèn nhưng thiếu mưa rơi rõ và không có xe con nào khác ở ngã tư.
- Nhận xét nhãn: `bus #1` (`vis=0.982`, `[227, 75, 598, 245]`) và `person #3` (`vis=1.00`, `[404, 209, 40, 131]`) được gán sạch, phần gương và đầu xe sát cột đèn tách bạch rõ ràng.
- Cần cải thiện kịch bản: Giữ xe buýt trong phạm vi lòng đường (không leo vỉa hè đâm sát cột đèn), tăng mật độ xe ở các nhánh ngã tư và thêm hiệu ứng mưa/sương rõ hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đúng vị trí tường chắn bê tông lần thứ 5 trong lô (cùng chỗ với ảnh 02, 13, 14, 15): đầu xe buýt rọi đèn pha vào tường bên phải, đuôi xe sát mép đường bên trái. `person #3` đi lộ thiên trước bánh trước xe buýt; có ánh đèn hậu đỏ dưới gầm xe buýt của một xe khuất phía sau (`car #2`); mưa và sương mù rất mờ.
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.00`) rất chuẩn. Riêng **`car #2`** (`[295, 278, 81, 11]`, `vis=0.094`) chỉ là khe mỏng 11 px dưới gầm đuôi xe buýt — độ nhìn thấy dưới 10% nên **cần lọc bỏ** để tránh dạy mô hình đoán mò qua vệt bánh xe.
- Cần cải thiện kịch bản: Bổ sung cơ chế chống trùng lặp tọa độ/góc nhìn trên bản đồ Town03, tăng đa dạng xe buýt/người đi bộ và lọc bỏ toàn bộ nhãn có `visibility < 0.15`.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:**
  1. **Đặt xe buýt và người đi bộ sai tinh thần kịch bản S-01:** Ở gần như toàn bộ 30 ảnh, chiếc xe buýt `Mitsubishi Fuso Rosa` bị đặt chắn vuông góc ngang qua cả 2 làn đường (nhiều ảnh còn leo vỉa hè, hở bánh hoặc đâm xuyên cây/cột hầm như ảnh 02, 08, 22, 24, 27), còn người đi bộ `person #3` lại dùng lặp đi lặp lại đúng 1 model mặc đồ bảo hộ màu be và luôn đi **phía trước** thân xe buýt (`vis=1.00`) chứ không hề bị xe buýt che khuất một phần như mục tiêu của S-01.
  2. **Mật độ giao thông, thời tiết và bối cảnh chưa đạt & bị lặp:** Dù kịch bản đặt tối đa 40 xe và 20 người, đa số ảnh chỉ có 1 xe buýt và 1 người đi bộ (thậm chí nhiều frame ghi nhận 20–41 object bị che hoàn toàn `null` nhưng không lộ ra màn hình); mưa `42` và sương `12` thể hiện quá mờ (nhất là trong 3 ảnh đường hầm 08, 22, 24 hoàn toàn không có mưa); nhiều vị trí trên Town03 bị lặp lại (như đoạn tường chắn bê tông ở ảnh 02, 13, 14, 15, 30) và mặt đường lộ ô vuông tiling (ảnh 10, 11, 12, 17, 26).
  3. **Nhiễu nhãn ở các xe quá nhỏ hoặc lọt gầm xe buýt:** Xuất hiện nhiều nhãn `car` có `visibility` cực thấp dưới gầm xe buýt như `car #4` ảnh 05 (`vis=0.012`, cao 5 px), `car #2` ảnh 08 (`vis=0.031`), `car #2` ảnh 13 (`vis=0.028`), `car #2` ảnh 21 (`vis=0.001`, 6×2 px), `car #2` ảnh 25 (`vis=0.002`, 3×3 px), `car #2` ảnh 30 (`vis=0.094`), hoặc quá xa như `car #4` ảnh 26 (9×4 px).
- **Tình huống còn thiếu:**
  - Người đi bộ (đặc biệt là trẻ em, người mặc áo mưa/cầm ô, người đẩy xe hoặc đi xe máy) **thực sự xuất hiện từ phía sau/trước đầu xe buýt** với mức che khuất trung bình (`visibility` 0.3–0.8).
  - Giao thông hỗn hợp đông đúc (nhiều ô tô, xe buýt khác nhau, xe hai bánh), ngõ hẹp có xe đỗ che tầm nhìn, điều kiện thời tiết khắc nghiệt hơn (mưa nặng hạt làm nhòe kính, sương mù dày, ngược sáng/chói đèn pha ban đêm) và bối cảnh đường phố Việt Nam.
- **Đề xuất kịch bản cho lần chạy sau:**
  - **Vị trí & va chạm:** Cấm spawn trong hầm chui và kiểm tra collision với cây/tường/cột; đặt xe buýt đỗ hoặc di chuyển **dọc theo làn phải** (hơi chéo hoặc song song làn) thay vì quay ngang 90° chắn cả đường, giữ khoảng cách camera 10–15 m ổn định.
  - **Nhân vật & che khuất:** Random nhiều blueprint người đi bộ (trẻ em, người lớn, trang phục tối/sáng màu khác nhau) và nhiều mẫu xe buýt/ô tô; bố trí chuỗi frame (hoặc các pha) người đi bộ bước từ phía bị xe buýt che ra để thu được các mẫu `visibility` trong khoảng `0.3–0.8`.
  - **Thời tiết & hậu lọc nhãn:** Tăng cường độ mưa và sương (`rain >= 65`, `fog >= 30`), thêm giọt nước/hiệu ứng chói đèn trên kính lái, phân bố xe tự do vào đúng vùng FOV của camera, đồng thời áp dụng quy tắc lọc nhãn tự động (`visibility >= 0.15` và kích thước box tối thiểu `>= 20×20` px) trước khi xuất dữ liệu huấn luyện.
