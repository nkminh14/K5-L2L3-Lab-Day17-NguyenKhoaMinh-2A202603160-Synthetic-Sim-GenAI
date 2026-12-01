# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh đêm/chập tối (khớp góc mặt trời −8°), có đèn đường phía sau nóc xe buýt, đèn pha xe ego và đèn pha xe buýt chiếu sáng mặt đường ướt bóng; tuy nhiên không thấy hạt mưa rơi rõ (chưa đạt cảm giác mưa 42) và sương mù rất nhẹ. Đường rộng nhiều làn gần ngã tư (trái có tòa nhà đỏ 6 tầng góc bo tròn và cây cọ, phải có nhà thấp tầng lan can trắng). Xe buýt trắng sọc xanh–đen chữ CARLA đỗ vuông góc chắn ngang toàn bộ các làn đường (kể cả vạch vàng đôi) khá phi thực tế và bánh trước trông hơi nổi/thiếu bóng tiếp xúc; người đi bộ (`person #3`) mặc bộ kaki nâu có đệm đen bước sang trái ngay trước thân xe buýt. Đường hoàn toàn vắng xe khác (chỉ 2 vật thể hiển thị, 14 đối tượng còn lại bị che khuất/ngoài khung hình), chưa đạt mật độ giao thông và không có người đi bộ ẩn sau xe buýt như kịch bản S-01.
- Nhận xét nhãn: Mask và bounding box của `bus #1` (`vis=0.99`, `579×242`) và `person #3` (`vis=1.00`, `42×128`) bám sát đường viền vật thể, phần mask xe buýt trừ khuyết người đi bộ sạch sẽ; lưu ý cạnh phải box `bus #1` kéo dài để bao cả cần gương chiếu hậu nhô ra nên để lại khoảng nền trống nhỏ bên phải mũi xe. Không có vật thể nào thấy rõ bị thiếu nhãn hay nhãn quá nhỏ cần lọc; cả 2 nhãn đều nên giữ.
- Cần cải thiện kịch bản: Tăng hiệu ứng hạt mưa hiển thị trong không khí (`precipitation` lên 60–75 và thêm giọt mưa/sương trên kính camera); kiểm tra tiếp xúc mặt đường/bóng đổ bánh xe buýt; xoay góc xe buýt tự nhiên hơn (ví dụ 20°–60° khi đang rẽ/tấp lề thay vì 90° chắn giữa đường thẳng) và đặt thêm xe chạy làn kế bên + người đi bộ ló một phần từ sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bối cảnh đêm có đèn đường tạo quầng sáng sương nhẹ trên nóc xe buýt, mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa rơi rõ. Đường 2 làn kẹp giữa dải phân cách bê tông rộng bên trái (có hàng cây) và bức tường chắn bê tông ghép khối lục giác bên phải. Ảnh mắc **lỗi vật lý/clipping rất nặng**: đuôi và bánh sau xe buýt leo thẳng lên dải phân cách trái (lốp sau hơi lún xuống bề mặt bê tông) và một thân cây lớn mọc **xuyên thẳng qua thân, cửa kính và nóc sau xe buýt**, trong khi mũi xe dí sát tường đá phải. Người đi bộ (`person #3`) trùng hệt model/trang phục ảnh 01, bước sang phải trước bánh trước xe buýt. Dù có tới 39 đối tượng `null` trong metadata nhưng khung hình chỉ thấy 2 vật thể, sai nặng so với tính chân thực của kịch bản S-01.
- Nhận xét nhãn: Mask `bus #1` (`vis=0.94`) bám đúng phần thân xe lộ ra và tự trừ vùng thân cây/tán lá mọc xuyên qua cửa kính góc trên trái; box và mask `person #3` (`vis=1.00`) sát khít. Không thiếu nhãn và không có nhãn siêu nhỏ, nhưng **nên loại bỏ cả khung hình này khỏi tập huấn luyện** vì lỗi xe xuyên thân cây làm sai lệch hình dạng thật của lớp `bus`.
- Cần cải thiện kịch bản: Bổ sung bước kiểm tra va chạm (`collision/overlap check`) trước khi spawn xe buýt để cấm đặt xe đè lên dải phân cách, cây xanh hoặc sát tường chắn; giới hạn điểm spawn kịch bản ở khu vực có lòng đường đủ rộng (như ngã tư hoặc làn rộng không có cây giữa đường).

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Trời đêm/chập tối đúng góc mặt trời −8°, có 2 cột đèn đường bật sáng và đèn giao thông bên phải sáng đỏ; mặt đường ướt phản chiếu đèn pha ego, chỉ thoáng vài vệt mưa siêu mảnh ở vùng tối trái nên chưa rõ cảm giác mưa 42; sương mù nhẹ che mờ tòa nhà xa. Bối cảnh ngã tư rộng thoáng (2 vạch vàng đôi chéo bên trái, cột đèn tín hiệu 2 bên, chung cư xám trắng bên phải). Xe buýt đỗ chắn ngang ngay trước ngã tư, tiếp đất sạch và không xuyên vật thể; tuy nhiên `person #3` vẫn trùng hệt 100% ngoại hình và bộ đồ kaki nâu như ảnh 01–02 (chỉ đổi sang bước về trái ngay trên vạch vàng đôi), đường vẫn hoàn toàn trống không có xe con hay người đi bộ khác như S-01 kỳ vọng.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, `569×240`) và `person #3` (`vis=1.00`, `40×120`) rất chuẩn và sát khít (box `bus #1` vẫn kéo rộng sang phải theo gương chiếu hậu). Không có vật thể bị thiếu nhãn hay đối tượng `visibility` thấp cần lọc; nên giữ cả ảnh và nhãn này.
- Cần cải thiện kịch bản: Ngẫu nhiên hóa blueprint người đi bộ (tuổi, giới tính, màu áo sáng/tối, tư thế cầm ô/mặc áo mưa) và màu/mẫu xe buýt; tăng mật độ xe lưu thông gần camera trong bán kính 15–40 m để khung hình ngã tư không bị trống trải; tăng cường hiệu ứng hạt mưa hiển thị.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cảnh đêm khá tối (`mean_rgb=69.5`), đèn đường trên nóc xe buýt tạo quầng sương mờ, hai đèn hắt chiếu vệt sáng rõ lên tường chắn bê tông lục giác bên phải; mặt đường ướt phản chiếu ánh đèn nhưng gần như không thấy hạt mưa rơi. Bối cảnh ngã ba có nhánh dốc lên bên phải và dải phân cách rộng trồng cây bên trái. Xe buýt đặt sai thực tế: bánh sau và đuôi xe leo hẳn lên dải phân cách cứng bên trái (thân cây tiền cảnh che khuất một phần mép đuôi xe buýt khiến `vis=0.926`); `person #3` (vẫn trùng hệt model kaki nâu) lại đứng ngay trên dải phân cách sát bánh sau, quay sang phải. Điểm cộng là có thêm `car #16` (xe thể thao màu đỏ bật đèn pha/đèn hậu) đang chạy lên dốc bên phải, đúng tinh thần có xe giao thông khác của S-01 (dù 34 đối tượng khác vẫn bị khuất hoàn toàn).
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`, `129×39`) đều có mask và box ôm cực sát; riêng mask `bus #1` loại trừ chính xác phần thân cây và tán lá che mép trái đuôi xe. Không thiếu nhãn và không có vật quá nhỏ cần lọc — cả 3 nhãn đều đáng giữ (nếu chấp nhận mức lỗi nhẹ xe leo dải phân cách).
- Cần cải thiện kịch bản: Ràng buộc tọa độ spawn `bus` và `person` chỉ nằm trên làn đường hợp lệ (`lane_type == Driving` cho xe buýt, vạch sang đường/lề đường cho người đi bộ) để tránh xe leo dải phân cách và người đứng trên bục dải phân cách; đổi đa dạng ngoại hình người đi bộ.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Trời đêm có sương mù khá rõ phủ mờ dãy chung cư cao tầng xa bên phải; đường ướt bóng phản xạ mạnh và có ánh đèn hậu đỏ mờ hắt dưới gầm xe buýt (từ `car #4` khuất phía sau), chỉ thoáng vài vệt mưa siêu mảnh bên nền gạch phải. Đường 2 chiều khá hẹp cạnh quảng trường lát gạch cam có nhiều chậu hoa tròn đen bên phải. Do camera ở khá gần và lòng đường hẹp hơn chiều dài xe, **xe buýt bị lỗi vị trí**: bánh trước leo và hơi lún vào mép bó vỉa hè phải (mũi xe dí sát chậu hoa), đuôi xe thò vượt ra ngoài lề trái. `person #3` tiếp tục trùng hệt bộ kaki nâu, bước sang phải ngay giữa đường; không thấy xe khác rõ ràng ngoài ánh đèn gầm. So với S-01, cự ly xe buýt hơi quá gần (~7–8 m thay vì 10–12 m) và lòng đường quá hẹp để đặt xe chắn ngang.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, `713×316`) và `person #3` (`vis=1.00`, `46×156`) bám rất sát (không gán nhầm ki-ốt đỏ tĩnh trên quảng trường). Tuy nhiên **`car #4` (`[444, 295, 77×5]`, `55 px`, `vis=0.012`) là nhãn nhiễu siêu mỏng cần lọc bỏ**, vì bị che tới 98,8% sau xe buýt, mắt thường chỉ thấy vạch tối cao 5 px dưới gầm, giữ lại sẽ gây nhiễu nặng khi huấn luyện detector.
- Cần cải thiện kịch bản: Áp bộ lọc hậu kỳ loại bỏ nhãn có `visibility < 0.15` hoặc cạnh nhỏ nhất `< 15–20 px` (`area < 200 px`); kiểm tra bề rộng làn đường trước khi đặt xe buýt chắn ngang và giữ đúng khoảng cách camera–bus 10–12 m; đa dạng hóa người đi bộ.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Trời đêm khá tối (`mean_rgb=71.5`), sương mù nhẹ, đèn đường ánh ấm ở xa bên trái và đèn pha xe buýt chiếu vệt sáng thấp bên phải; mặt đường chỉ ẩm bóng nhẹ ở góc trái và không thấy hạt mưa rơi rõ. Bối cảnh khúc cua tiếp giáp vòng xuyến (lộ vạch cong bên trái, hàng rào đen và 2 ngôi nhà mái ngói đỏ sẫm bên phải). Xe buýt đỗ chắn ngang ngay trên đoạn cua — tuy hơi bất thường về luật giao thông nhưng tiếp đất sạch, không xuyên vật thể hay leo vỉa hè. `person #3` vẫn trùng hệt model kaki nâu, bước sang phải gần bánh trước xe buýt. Khung hình hoàn toàn vắng bóng xe khác và người đi bộ thứ hai (10 đối tượng khác đều `null`), mật độ thực tế thấp hơn nhiều so với S-01.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`, `628×255`) và `person #3` (`vis=1.00`, `44×138`) bám khít, không thiếu nhãn và không có vật bị che sâu cần lọc; cả 2 nhãn đều đạt chất lượng tốt để giữ lại.
- Cần cải thiện kịch bản: Bổ sung thêm các xe chạy quanh vòng xuyến trong tầm nhìn camera và đặt thêm tình huống người đi bộ mới ló một phần từ sau đuôi/đầu xe buýt (`vis` khoảng 0.3–0.7); tăng cường hiệu ứng mưa rơi + độ ướt mặt đường (`wetness` 60–80) và đổi mẫu/trang phục người đi bộ.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Trời đêm có 2 đèn đường trên nóc trái xe buýt và đèn giao thông bên trái bật đỏ; mặt đường ướt bóng phản xạ rõ ánh đèn hậu đỏ dưới gầm xe buýt (từ `car #7`) và đèn pha xe buýt bên phải, nhưng vẫn thiếu hạt mưa rơi rõ. Đường nhiều làn có dải phân cách bê tông rộng bên trái, mũi tên chỉ hướng trắng trên mặt đường và tòa nhà gạch đỏ sọc bê tông bên phải (lặp lại kiểu kiến trúc ảnh 01). Xe buýt chắn ngang 2 làn nhưng **đuôi xe bị lỗi vị trí khi chồm hẳn lên trên dải phân cách bên trái**. `person #3` (trùng model kaki nâu) bước sang phải trước giữa thân xe. Khung hình có mật độ tốt hơn mặt bằng chung với `car #12` (sedan xanh đậm ở làn ngược chiều mép trái) và `car #7` lấp ló gầm/bánh xe phía dưới gầm xe buýt, gần sát ý đồ S-01 hơn dù vẫn thiếu người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, `207×71`) có box và mask cực kỳ sát khít, nên giữ cả 3. Riêng **`car #7` (`[428, 283, 82×18]`, `885 px`, `vis=0.183`)** chỉ lộ dải gầm và mép dưới 2 bánh xe ở khe hở cao 18 px dưới gầm xe buýt (bị che >81%, box còn chạm nhẹ chân `person #3`) — **nên lọc bỏ hoặc gắn cờ `ignore/occluded`** tùy mục đích vì không đủ đặc trưng hình dáng thân xe để detector học nhận diện ô tô. Không có vật thể rõ nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Dịch chuyển vị trí ngang của xe buýt vào hẳn lòng đường để đuôi không đè lên dải phân cách; áp ngưỡng lọc nhãn cho các ca chỉ lộ gầm xe (`vis < 0.20` hoặc `height < 20 px`); đa dạng hóa blueprint người đi bộ và màu xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh chụp **hoàn toàn bên trong đường hầm kín** (không có bầu trời đêm, không thể hiện mưa hay sương mù ngoài trời), ánh sáng khá gắt (`mean_rgb=98.2`) do đèn máng trần và đèn pha xe buýt dội chói vào tường gạch men trắng bên phải. **Hai lỗi phi thực tế rất nặng:** (1) xe buýt quay vuông góc 90° kẹt kín hoàn toàn giữa cột trụ bê tông khổng lồ bên trái và tường gạch bên phải, kèm người đi bộ (`person #3` trùng model kaki nâu) băng ngang trong đường hầm ô tô — gần như bất khả thi ngoài đời; (2) mặt đường **bên trong hầm kín lại ướt đẫm vũng nước lớn** phản chiếu thân xe buýt như đang mưa ngoài trời. Sai hoàn toàn bối cảnh "đêm mưa ngoài phố" của S-01.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám sát; không thiếu nhãn. Tuy nhiên **`car #2` (`[240, 286, 38×9]`, `185 px`, `vis=0.031`) là nhãn nhiễu siêu nhỏ cần lọc bỏ** vì chỉ là khe tối cao 9 px dưới gầm đuôi xe buýt, mắt người không thể nhận ra ô tô. Hơn nữa, **nên cân nhắc loại cả khung hình này** vì bối cảnh hầm kín + xe buýt kẹt ngang + đường hầm ngập nước sai kịch bản S-01.
- Cần cải thiện kịch bản: Loại trừ các waypoint nằm trong đường hầm (`tunnel` / có mái che phía trên qua raycast lên trục Z) khỏi danh sách điểm spawn của kịch bản S-01; đồng thời tách biệt quy tắc mặt đường ướt trong hầm nếu về sau có kịch bản hầm riêng; lọc tự động các nhãn `vis < 0.15`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Trời đêm có sương mù nhẹ ở dãy nhà xa bên trái, nhưng toàn khung hình khá sáng (`mean_rgb=100.3`) do đèn đường và bề mặt tòa nhà ốp gạch trắng bóng gắn nhiều cục nóng điều hòa bên phải phản xạ ánh sáng mạnh; mặt đường ướt bóng phản chiếu đèn nhưng hầu như không thấy hạt mưa rơi (chỉ thoáng vệt siêu mảnh bên trái). Đường rộng gần khu vòng xuyến/ngã rẽ. Xe buýt chắn ngang vuông góc hết lòng đường với phần mũi xe hơi thò sát lên mép bó vỉa hè phải; `person #3` vẫn trùng hệt model kaki nâu, bước sang phải ngay trên vạch trắng liền bên phải. Không thấy ô tô khác hay người đi bộ thứ hai (6 đối tượng khác đều `null`), đường quá vắng so với S-01.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, `614×275`) và `person #3` (`vis=1.00`, `43×133`) khớp rất chính xác, không thiếu nhãn và không có đối tượng `visibility` thấp cần lọc; nên giữ cả 2 nhãn.
- Cần cải thiện kịch bản: Giảm độ bóng phản xạ (specular/roughness) trên tường gạch tòa nhà để cảnh đêm trông tự nhiên hơn; điều chỉnh khoảng cách ngang để mũi xe buýt không thò lên vỉa hè; bổ sung traffic ở các làn lân cận và thay đổi người đi bộ + góc xoay xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Cảnh đêm tối (`mean_rgb=68.0`), sương mù nhẹ, mặt đường nhựa cong chỉ hơi ẩm chứ không có vũng nước phản chiếu rõ và không thấy hạt mưa rơi. Bối cảnh khúc cua hẹp khu dân cư ngoại ô có đảo cỏ cong bên trái và nhà dân tường gạch nâu bên phải. **Lỗi vị trí & đồ họa rõ:** đầu và bánh trước xe buýt leo hẳn lên bãi cỏ/lề đường bên phải (đáy lốp trước bị cắt phẳng/lún nhẹ vào nền cỏ), mũi xe dí sát nhà dân; mặt đường cong ở góc dưới bên trái còn lộ rõ các mảng bóng đa giác tam giác (mesh/texture seam) trông rất giả. `person #3` vẫn trùng hệt model kaki nâu, bước sang trái sát trước bánh sau xe buýt; hoàn toàn không có xe khác hay người thứ hai.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`, `604×255`) và `person #3` (`vis=1.00`, `45×129`) bám sát phần nhìn thấy (đáy mask lốp trước phẳng nhẹ theo đúng chỗ lún cỏ). Không thiếu nhãn và không có nhãn siêu nhỏ, nhưng do lỗi xe buýt leo bãi cỏ + artifact mặt đường góc dưới trái nên chỉ ở mức cân nhắc lọc bớt hoặc sửa scene.
- Cần cải thiện kịch bản: Cấm spawn kịch bản trên các khúc cua dân cư hẹp không đủ bề rộng cho thân xe buýt (~7–8 m) để tránh xe leo cỏ/đâm sát nhà; tăng `puddle_amount` / `wetness` đồng bộ với mưa 42 và kiểm tra lại mesh mặt đường tại các khúc cua Town03.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Trời đêm xám tối, có 2 cột đèn đường bật sáng và đèn pha ego rọi tiền cảnh, sương mù nhẹ che mờ tòa nhà nâu đỏ xa bên trái; mặt đường ẩm bóng loang lổ nhưng không thấy hạt mưa rơi và **lộ rất rõ lỗi ô vuông phản xạ lặp (checkerboard/tiling)** ở nửa dưới trái mặt đường. Đường thẳng rộng có dải cỏ hẹp, tường gạch đỏ thấp và hàng cây bên phải. Xe buýt chắn ngang vuông góc giữa đường thẳng (đuôi chạm vạch vàng đôi, mũi sát mép cỏ phải) khá vô lý về mặt giao thông; `person #3` tiếp tục lặp lại đúng model kaki nâu bước sang trái trước thân xe. Toàn khung hình chỉ có 2 vật thể (chỉ 1 `car #2` bị `null`), quá thưa so với yêu cầu 40 xe/20 người của S-01.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, `544×239`) và `person #3` (`vis=1.00`, `38×115`) bám sát khít, trừ vùng giao giữa người và xe chuẩn xác; không thiếu nhãn và không có nhãn nhiễu. Về chất lượng nhãn có thể giữ lại, dù ảnh nền bị lỗi tiling mặt đường.
- Cần cải thiện kịch bản: Khắc phục shader/texture wetness trên mặt đường Town03 (tăng noise/ngẫu nhiên hóa roughness để xóa vết ô vuông lặp); tránh đặt xe buýt chắn ngang 90° giữa đoạn đường thẳng vắng vẻ; tăng mạnh mật độ xe và người quanh khu vực camera.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Trời đêm nhưng ảnh khá sáng (`mean_rgb=100.1`) do camera ở rất gần xe buýt, đèn pha ego rọi mạnh vào thân xe và có bóng đèn đường sáng ngay trên nóc đầu xe; chỉ có vài vệt mưa siêu mờ ở vùng tối phải, sương mù rất nhẹ, mặt đường ẩm bóng còn vương nhẹ vết tiling. Phía sau bên phải là tòa chung cư màu be có ban công bo cong và dãy cửa cuốn gara xám. `bus #1` ở quá gần (`680×302`), bánh sau đè lên vạch đôi vàng, **bánh trước bị lún/cắt phẳng nhẹ xuống mặt đường**. `person #3` (trùng model kaki nâu) bước sang trái ngay trước bánh sau xe buýt. Dù có tới 34 đối tượng `null`, toàn khung hình chỉ thấy đúng 2 vật thể, chưa đạt độ đông đúc và khoảng cách 10–12 m của S-01.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `52×146`) sát khít, không bỏ sót vật thể và không có nhãn siêu nhỏ; chất lượng nhãn tốt để giữ lại.
- Cần cải thiện kịch bản: Chuẩn hóa khoảng cách spawn xe buýt về đúng dải 10–15 m và kiểm tra cao độ trục Z của xe khi spawn để bánh trước không lún xuống mặt đường; phân bố traffic về cả hai phía trái/phải tầm nhìn thay vì dồn toàn bộ ra phía sau thân xe buýt bị che khuất.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đây là một trong số ít ảnh thể hiện rõ sương mù đêm (quầng halo tỏa rõ quanh cột đèn đôi hình chữ Y bên trái, dãy nhà mái nhọn mờ trong sương) và đèn pha xe buýt bật rất sáng rọi thẳng thành quầng trắng lên tường bê tông; tuy nhiên vẫn không thấy hạt mưa rơi rõ. Đường 3 làn có mũi tên rẽ trái dưới chân người đi bộ và bức tường chắn bê tông ghép khối cao dựng đứng sát lề phải. **Lỗi bố cục nghiêm trọng:** xe buýt dí mũi và đèn pha gần như đâm trực diện vào bức tường bê tông phải (chỉ cách vài chục cm), đuôi nhô sang dải phân cách trái. `person #3` (trùng kaki nâu) bước sang trái trên mũi tên rẽ trái. Có thêm `car #17` bật đèn pha ló góc đầu xe ở làn đối diện sát đuôi trái xe buýt, và `car #2` bị xe buýt che gần hết dưới gầm đuôi.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát khít, nên giữ. **`car #2` (`[256, 284, 80×6]`, `144 px`, `vis=0.028`) bắt buộc nên lọc bỏ** vì chỉ là vệt tối cao 6 px lẫn dưới gầm đuôi xe buýt, mắt thường hoàn toàn không nhận diện được ô tô. Riêng **`car #17` (`[222, 235, 23×29]`, `410 px`, `vis=0.265`) là ca ranh giới (borderline)**: nhìn thấy rõ chóa đèn pha và góc đầu xe nhưng kích thước nhỏ và bị che >73% — nên giữ nếu muốn huấn luyện ca che khuất một phần (`occluded`), hoặc lọc nếu đặt ngưỡng `vis >= 0.30`. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cấm đặt xe buýt hướng vuông góc dí mũi sát tường chắn bê tông (kiểm tra khoảng trống tối thiểu >= 4–5 m phía trước mũi xe); áp bộ lọc tự động bỏ nhãn có `vis < 0.15` hoặc `h < 15 px`; giữ mức sương mù/halo tốt như ảnh này nhưng bổ sung thêm hạt mưa rơi.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Trời đêm tối (`mean_rgb=72.3`) có sương mù nhẹ hậu cảnh, dãy đèn trên đỉnh tường bê tông bên phải rọi xuống tường và đèn pha xe buýt chiếu sáng mặt đường bên phải; mặt đường ẩm bóng phản xạ ánh đèn nhưng vẫn thiếu hạt mưa rơi rõ. Bối cảnh gần ảnh 13 nhưng dịch tới đoạn nhánh dốc lên bên phải. Xe buýt chắn ngang lòng đường từ sát vỉa hè trái sang làn giữa, mũi thò ra đoạn giao nhánh phải; `person #3` (trùng kaki nâu) bước sang trái ở khoảng giữa-trái thân xe (đế giày hơi thiếu bóng tiếp xúc nên trông hơi nổi nhẹ). Điểm tốt là có `car #14` (coupe thể thao màu đỏ đậm bật đèn hậu và đèn biển số) chạy rõ ràng lên nhánh dốc bên phải, tăng tính chân thực về giao thông so với đa số ảnh khác (dù 30 đối tượng khác vẫn bị khuất).
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.99`, `615×263`), `person #3` (`vis=1.00`, `48×140`) và `car #14` (`vis=0.97`, `181×59`) đều có box và mask cực kỳ sát khít, rõ nét, không có vật nhỏ/che sâu cần lọc và không thiếu nhãn; nên giữ trọn cả 3.
- Cần cải thiện kịch bản: Tăng bóng tiếp xúc (ambient occlusion/contact shadow) dưới chân người đi bộ để tránh cảm giác nổi khỏi mặt đường; đa dạng hóa nhân vật `person #3` và góc tiếp cận của xe buýt; bổ sung thêm hạt mưa hiển thị.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Trời đêm có sương mù nhẹ hậu cảnh trái, cột đèn sáng đứng sau xe buýt, đèn pha xe buýt hắt vệt sáng thấp về chân tường phải; mặt đường ẩm bóng phản chiếu đèn nhưng không thấy hạt mưa rơi rõ. Bối cảnh tuyến đường kẹp giữa dải phân cách bê tông nổi màu xám rộng bên trái và bức tường chắn ghép khối xám bên phải. **Lỗi vật lý/clipping rất rõ:** bánh sau xe buýt leo hẳn lên dải phân cách nổi bên trái và **bị cắt phẳng/lún sâu vào mặt bê tông dải phân cách** (lộ thêm mẩu chân cột đen sát lốp), trong khi đầu xe hướng thẳng vào bức tường đá bên phải. `person #3` (trùng kaki nâu) bước sang trái ngay trước mũi/bánh trước xe buýt. Dù có tới **41 đối tượng `null`** trong metadata, khung hình chỉ hiện đúng 2 vật thể — lãng phí cực lớn traffic đã spawn.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`, `564×230`) và `person #3` (`vis=1.00`, `38×122`) sát khít theo hình ảnh render, không thiếu nhãn và không có nhãn nhiễu. Tuy nhiên vì lỗi bánh sau lún sâu vào dải phân cách và xe chĩa mũi vào tường nên ảnh kém giá trị thực tế, cần cân nhắc lọc khỏi tập sạch.
- Cần cải thiện kịch bản: Thêm kiểm tra ranh giới làn đường và va chạm vật tĩnh (dải phân cách nổi, tường chắn) khi spawn xe buýt; điều chỉnh cách spawn traffic gần camera hơn và ở các góc không bị xe buýt che kín (tránh tình trạng 41 vật thể đều bị `vis=0`).

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Trời đêm nhưng cảnh khá sáng (`mean_rgb=93.3`) nhờ đèn xe ego và ánh sáng đô thị rọi rõ dãy bụi cây bên phải; mặt đường ẩm bóng phản chiếu đốm sáng, có vài vệt mưa siêu mờ góc dưới trái và lộ nhẹ vết tiling. Bối cảnh khu dân cư (bên trái nhà 2–3 tầng ốp đá xám, bên phải vỉa hè có hàng rào cây tỉa, ghế băng và một **thùng rác đen bị nghiêng lệch góc rất bất thường**). Xe buýt chắn kín từ sát vỉa hè trái tới sát bó vỉa phải, mũi xe chĩa về vỉa hè phải. Điểm khác biệt tích cực là có **2 người đi bộ rõ ràng**: `person #3` (trùng kaki nâu, bước sang phải trước bánh trước xe buýt) và `person #7` (một phụ nữ khác hẳn — da sáng, tóc ngắn, áo xanh lá đậm, quần đen — đứng trên vỉa hè phải). Dù vậy `person #7` đứng công khai trên vỉa hè chứ không phải tình huống người thứ hai khuất sau xe buýt theo mô tả S-01.
- Nhận xét nhãn: Mask và box của cả 3 đối tượng `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`, `48×145`) và `person #7` (`vis=1.00`, `53×187`) đều cực kỳ sát khít và rõ ràng, không thiếu nhãn hay có nhãn nhiễu; nên giữ toàn bộ.
- Cần cải thiện kịch bản: Tận dụng các blueprint người đi bộ đa dạng như `person #7` để thay cho `person #3` đang bị cố định một mẫu duy nhất; thiết kế vị trí người thứ hai đứng khuất một phần sau đuôi/mũi xe buýt (`vis` 0.3–0.7) đúng kịch bản S-01; sửa lỗi vật thể tĩnh (thùng rác bị nghiêng) và bổ sung ô tô giao thông.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trời đêm, đèn pha ego chiếu sáng mạnh hông xe buýt và mặt đường, sương mù nhẹ làm mờ hậu cảnh trái; không thấy hạt mưa rơi rõ, nhưng **lỗi ô vuông phản xạ lặp (checkerboard/tiling) trên mặt đường ẩm lộ rất nặng** ở toàn bộ nửa dưới trái và giữa ảnh. Bối cảnh đoạn đường thẳng có tường gạch đỏ thấp hai bên và cầu cạn/đường ray thép màu đỏ sẫm ở phía sau bên trái (khá giống khu vực ảnh 11). Xe buýt ở cự ly gần (`656×298`), chắn ngang toàn bộ lòng đường từ làn ngược chiều qua vạch đôi vàng đến sát bó vỉa phải (mũi hướng thẳng vào tường gạch). `person #3` (trùng kaki nâu) bước sang trái ngay trước bánh sau xe buýt trên vạch đôi vàng; không có xe khác hay người thứ hai (chỉ 1 đối tượng `null`).
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, `53×148`) bám sát chuẩn xác, không bỏ sót vật thể và không có nhãn siêu nhỏ; về mặt nhãn đạt yêu cầu để giữ.
- Cần cải thiện kịch bản: Sửa lỗi tiling độ ẩm mặt đường của bản đồ Town03; tăng khoảng cách giữa các điểm chụp/waypoint để giảm lặp nền cảnh giữa ảnh 11 và 17; bổ sung mật độ xe/người trong tầm nhìn và thay đổi hướng/góc đặt xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Trời đêm khá sáng (`mean_rgb=94.2`) nhờ đèn đường trên nóc xe buýt và đèn pha ego chiếu ở cự ly cực gần; mặt đường ẩm bóng có vài vết vuông phản xạ nhỏ, chỉ 1–2 vệt mưa dọc cực mờ bên trái, sương mù rất nhẹ. Bối cảnh đường khu công viên/dân cư có vỉa hè lát gạch nâu đỏ bên trái, hàng rào gỗ trắng + bụi cây bên phải và mũi tên trắng rẽ phải trên mặt đường. **Lỗi vị trí & cự ly:** `bus #1` quá gần camera (`726×292`, gần nhất trong nhóm 11–20), chắn kín toàn bộ lòng đường tới mức **đuôi xe vươn hẳn lên trên vỉa hè lát gạch bên trái**, còn mũi xe dí sát hàng rào gỗ trắng bên phải. `person #3` (trùng kaki nâu, lớn `52×163`) bước sang trái trước thân xe; hoàn toàn trống xe khác dù có 26 đối tượng `null`.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát khít, không thiếu nhãn hay nhãn nhiễu; về nhãn đạt chuẩn nhưng ảnh bị điểm trừ về bố cục xe buýt leo vỉa hè và dí sát hàng rào.
- Cần cải thiện kịch bản: Giữ đúng khoảng cách camera–bus 10–12 m (hoặc mở rộng phạm vi đa dạng khoảng cách 10–25 m) và ràng buộc thân xe buýt không vượt ra ngoài mép bó vỉa hè 2 bên; tăng mật độ xe lưu thông hiển thị được trong khung hình.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Trời đêm tối khá chân thực (`mean_rgb=71.1`), đèn giao thông bật rõ cả hai hướng (đỏ hướng đi thẳng, xanh hướng cắt ngang nhìn xuyên qua cửa kính xe buýt), đèn mặt tiền nhà vàng ấm và đèn pha xe buýt chiếu sáng sang phải. Mặt đường có vũng nước ẩm phản chiếu màu đỏ tòa nhà ở góc dưới phải khá tự nhiên (dù hạt mưa rơi vẫn rất mờ và còn một ô phản xạ vuông nhẹ trước chân người đi bộ). Bối cảnh ngã tư đô thị lớn có vạch dừng trắng; đây là **khung hình hiếm hoi trong lô mà vị trí xe buýt nằm ngang giao lộ có logic giao thông hợp lý** (đang đi qua ngã tư theo đèn xanh hướng ngang). Tuy nhiên `person #3` vẫn trùng hệt model kaki nâu (bước sang trái ngay trên vạch dừng), không có xe nào khác chạy cùng ngã tư và không có người đi bộ khuất sau xe buýt.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, `582×237`) và `person #3` (`vis=1.00`, `27×126`) bám cực kỳ chính xác; không thiếu nhãn và không có nhãn rác. Đây là một trong những mẫu chất lượng cao nhất để giữ lại.
- Cần cải thiện kịch bản: Nhân rộng kiểu bố cục ngã tư có đèn tín hiệu như ảnh này cho các điểm spawn khác thay vì đặt xe chắn ngang giữa đường thẳng; bổ sung thêm xe dừng chờ đèn đỏ ở làn cạnh ego/làn đối diện, tăng hạt mưa rơi và đa dạng hóa người đi bộ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Trời đêm sáng vừa (`mean_rgb=88.2`), ánh đèn chiếu rõ mặt dưới hệ dầm cầu cạn phía trên nóc xe buýt, mặt đường ẩm phản chiếu mạnh (lộ nhẹ vân ô lưới ở tiền cảnh), không thấy hạt mưa rơi rõ và sương mù rất yếu. Bối cảnh ngay dưới gầm cầu cạn/đường ray trên cao với một trụ cột bê tông tròn lớn đứng sát lề phải; cửa sổ kính tòa nhà góc trên phải có vân phản chiếu loang lổ hơi giả. **Lỗi bố cục rõ:** `bus #1` chắn ngang dưới gầm cầu và **dí mũi xe cực sát trực diện vào trụ cột bê tông bên phải** (gương chiếu hậu phải gần như chạm sát trụ cột). `person #3` (trùng kaki nâu) bước sang trái sát trước bánh trước xe buýt; không thấy xe khác dù có 14 đối tượng `null`.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, `594×258`) và `person #3` (`vis=1.00`, `41×128`) sát khít (gương chiếu hậu phải của xe buýt được tách sạch trên nền trụ cột); không thiếu nhãn và không có vật thể nhỏ cần lọc.
- Cần cải thiện kịch bản: Thêm vùng đệm an toàn quanh trụ cầu cạn và cột đèn khi đặt xe buýt (cấm spawn khi mũi xe hướng trực diện vào trụ cột ở khoảng cách < 3 m); tăng hạt mưa rơi, giảm lỗi tiling mặt đường và bổ sung xe/người ở làn đường dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Trời đêm/chập tối có sương mờ nhẹ ở tòa nhà cao tầng xa bên phải, nhưng tổng thể khá sáng (`mean_rgb=92.4`) nhờ đèn đường và đèn pha ego; mặt đường ẩm bóng phản chiếu tốt (có một vệt phản xạ hình tam giác hơi sắc cạnh bên trái người đi bộ), không thấy hạt mưa rơi rõ. Bối cảnh ngã tư rộng có cầu sắt thép gỉ màu vàng nâu chạy ngang phía sau và đèn giao thông bên phải bật đỏ. Xe buýt chắn ngang vạch đôi vàng và làn thẳng nhưng không xuyên vật thể hay leo vỉa hè; `person #3` (vẫn trùng model kaki nâu) bước sang phải gần bánh sau. Điểm tốt là có `car #4` (sedan xanh đậm bật đèn pha sáng ở phía sau bên trái đuôi xe buýt, `vis=0.58`) tạo được tình huống che khuất tự nhiên hơn; ngoài ra có `car #2` bị che gần như hoàn toàn sau xe buýt. Vẫn thiếu người đi bộ thứ hai khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, `129×77`) có box và mask cực kỳ sát khít, đặc biệt `car #4` là ca che khuất một phần rất tốt để giữ lại. Ngược lại, **`car #2` (`[307, 294, 6×2]`, `9 px`, `vis=0.001`) là nhãn nhiễu cực nhỏ cần lọc bỏ tuyệt đối** vì chỉ là chấm 9 pixel ngay trước bánh sau xe buýt, không thể nhận diện bằng mắt thường. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tự động loại bỏ mọi nhãn có `visible_pixels < 150–200` hoặc `vis < 0.15` trong pipeline xuất ground truth; bổ sung hiệu ứng hạt mưa rơi và đa dạng hóa người đi bộ + góc xoay xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Ảnh nằm **hoàn toàn trong đường hầm kín** (`mean_rgb=67.8`), chiếu sáng bằng đèn tuýp gắn tường gạch trắng bên phải, không thấy bầu trời, không có mưa hay sương mù (mặt đường trong hầm trông khô hơn các ảnh ngoài trời). Ở tiền cảnh bên trái có cột trụ bê tông rất lớn che khuất một phần đuôi xe buýt (`vis=0.862`). **Lỗi kịch bản nghiêm trọng:** xe buýt nằm xoay ngang vuông góc chắn kín lòng đường hầm hẹp (đuôi khuất ngay sau cột bê tông trái, mũi sát tường gạch phải), còn `person #3` (trùng model kaki nâu) đi bộ băng ngang giữa lòng đường hầm ô tô — hoàn toàn phi thực tế và sai mục tiêu "đêm mưa ngoài đường phố" của S-01. Có tới 19 đối tượng `null`, khung hình chỉ hiện 2 vật thể.
- Nhận xét nhãn: Mask và box `bus #1` (`vis=0.86`, `552×249`) cắt bám chuẩn theo đường biên nghiêng của cột trụ bê tông bên trái; `person #3` (`vis=1.00`, `44×137`) sát khít. Không thiếu nhãn và không có nhãn siêu nhỏ, nhưng **nên cân nhắc loại bỏ ảnh này** vì sai hoàn toàn bối cảnh đường hầm kín và tình huống phi vật lý.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ các đoạn đường hầm/mái che kín khỏi tập điểm spawn của kịch bản S-01 (tương tự ảnh 08 và 24); chỉ giữ các đoạn đường ngoài trời có vỉa hè/ngã tư cho phép tương tác thực tế giữa xe buýt và người đi bộ.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh **sáng nhất cả lô 30 ảnh** (`mean_rgb=110.4`) — dù nền xa dưới gầm cầu vượt là buổi tối nhưng ánh đèn đường và đèn ego rọi quá mạnh làm thân xe buýt, tường gạch đỏ bên phải và mặt đường sáng gắt như ban ngày có đèn pha; mặt đường ẩm bóng nhưng không thấy hạt mưa rơi hay sương mù rõ. Bối cảnh đường 2 làn hẹp ngay cạnh cầu vượt thép gỉ bên trái (vỉa hè trái có ghế băng gỗ, bên phải sát tòa nhà gạch đỏ). **Lỗi vật lý/clipping rõ:** do đường quá hẹp, **bánh trước xe buýt leo thẳng lên vỉa hè bên phải và đáy lốp bị cắt cụt/lún vào bề mặt bê tông vỉa hè**, trong khi đuôi xe chồm sát mép vỉa hè trái. `person #3` (trùng kaki nâu) bước sang phải ở chính giữa khung hình; không có xe hay người nào khác (chỉ 1 đối tượng `null`).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`, `683×282`) và `person #3` (`vis=1.00`, `49×153`) bám sát khít đúng hình ảnh render (mép đáy bánh trước cụt theo vết lún vỉa hè); không thiếu nhãn hay nhãn rác. Tuy nhiên do lỗi lún lốp leo vỉa hè và phơi sáng quá gắt nên chất lượng thực tế thấp.
- Cần cải thiện kịch bản: Giảm cường độ đèn pha ego / chỉnh auto-exposure của camera CARLA để giữ đúng tông tối chập tối −8°; chỉ spawn xe buýt chắn ngang ở đoạn đường có bề rộng lớn hơn chiều dài xe buýt + khoảng trống an toàn hai đầu (>= 10–12 m); tăng cường hiệu ứng mưa và traffic.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh **tối và nằm trong đường hầm cong kín** (`mean_rgb=49.1`), không có bầu trời, mưa hay sương mù ngoài trời. Ở chính giữa–lệch trái khung hình là một cột trụ bê tông đen khổng lồ của đường hầm. Ảnh mắc **lỗi xuyên vật thể (clipping) nặng nhất lô**: toàn bộ thân `bus #1` **đâm xuyên thẳng qua giữa cột bê tông** — đuôi xe thò ra bên trái cột (trông như lơ lửng vì bánh sau nằm lọt bên trong khối bê tông), đầu và bánh trước thò ra bên phải cột (`vis=0.660`). Tệ hơn nữa, `person #3` (trùng kaki nâu, quay mặt sang trái) đứng áp sát ngay trước mặt cột trụ tối đen nên trong ảnh RGB **gần như chìm hẳn vào bóng tối**, mắt người cực kỳ khó thấy dù `vis=1.000`. Sai hoàn toàn kịch bản S-01.
- Nhận xét nhãn: Mask `bus #1` tách đúng thành 2 mảnh trái–phải theo biên cột bê tông (`vis=0.66`), còn 2D bounding box kéo liền ngang qua cả khối cột tạo vùng box chứa rất nhiều nền cột chắn giữa. Mask và box `person #3` (`vis=1.00`) đúng vị trí hình học nhưng độ tương phản trong RGB gần như bằng 0. **Bắt buộc loại bỏ ảnh này khỏi tập huấn luyện** do lỗi vật lý xe xuyên cột cực nặng.
- Cần cải thiện kịch bản: Bắt buộc bật kiểm tra va chạm (`collision check`) với mọi công trình tĩnh trước khi ghi frame và cấm hoàn toàn việc spawn trong đường hầm; thêm bước kiểm tra tự động độ tương phản/độ sáng vùng bbox người đi bộ để tránh mẫu gần như tàng hình trong bóng tối.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh **đêm tối tự nhiên đúng chất chập tối/đêm nhất trong lô** (`mean_rgb=40.0`), có sương mờ nhẹ ở dãy nhà ngoại ô xa bên phải và mặt đường nhựa đen ướt bóng phản chiếu rõ đèn hậu đỏ dưới gầm sau cùng chùm đèn pha trắng sáng của `car #6` (dù vẫn thiếu vệt hạt mưa rơi rõ). Bối cảnh ngã tư/vòng xuyến có **vạch kẻ sang đường (zebra crossing)** chạy ngang ngay tiền cảnh và bồn cỏ bo tròn góc dưới phải. Xe buýt nằm ngang ngay sau vạch sang đường, không xuyên vật thể hay leo vỉa hè; `person #3` (vẫn trùng kaki nâu) đi đúng trên vạch sang đường ngay trước thân xe (hơi tối và tiệp màu với sọc đen xe buýt — đúng dạng ca khó thực tế ban đêm). Có thêm `car #6` màu đỏ bật đèn pha lộ đầu phía sau mũi xe buýt (`vis=0.457`) và `car #2` bị che gần như tuyệt đối dưới đuôi xe. Đây là khung hình bám sát tinh thần S-01 tốt nhất cả lô (chỉ thiếu mưa rơi rõ và đa dạng nhân vật).
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`, `33×117`) và `car #6` (`vis=0.46`, `57×36`) có box và mask cực kỳ chính xác — đặc biệt `car #6` là ca bị che một nửa rất giá trị nên giữ lại. Riêng **`car #2` (`[294, 283, 3×3]`, `7 px`, `vis=0.002`) là nhãn rác siêu nhỏ cần lọc bỏ tuyệt đối** vì chỉ có 7 pixel bên cạnh lốp sau xe buýt, hoàn toàn vô hình trong RGB. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lấy điều kiện ánh sáng đêm và bối cảnh ngã tư có vạch sang đường như ảnh này làm chuẩn cho kịch bản S-01; lọc tự động nhãn `< 15–20 px` hoặc `vis < 0.15`; bổ sung hiệu ứng hạt mưa hiển thị, thêm người đi bộ mặc áo tối/sáng khác nhau và thêm người thứ hai ló ra sau xe buýt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Trời đêm/chập tối nhưng khung hình khá sáng (`mean_rgb=94.9`) nhờ dãy đèn vàng sáng rực dưới gầm cầu vượt chạy dọc bên trái; mặt đường ướt bóng phản xạ đèn vàng rõ nhưng **lộ vân ô vuông (tiling/roughness squares)** ở tiền cảnh, không thấy hạt mưa rơi rõ và sương mù rất nhẹ. Đường 2 làn kẹp giữa hàng trụ cầu vượt bên trái và dãy nhà 2 tầng tường vữa xám chân gạch đỏ bên phải (cửa kính phản xạ loang lổ). Xe buýt chắn ngang toàn bộ đường 2 làn, bánh trước bên phải chạm/đè nhẹ lên mép bó vỉa hè phải. `person #3` (trùng kaki nâu) bước sang trái trước giữa thân xe. Ở tít cuối con đường xa dưới gầm cầu bên trái có một chấm rất nhỏ là `car #4`, ngoài ra đường hoàn toàn vắng.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, `48×146`) bám rất sát khít, nên giữ. Riêng **`car #4` (`[113, 230, 9×4]`, `27 px`, `vis=1.000`)** tuy không bị che khuất nhưng nằm quá xa nên chỉ lớn 9×4 px (27 pixel), mắt thường không phân biệt được là ô tô — **nên lọc bỏ theo ngưỡng kích thước tối thiểu (`< 20×20 px`)** để tránh tạo dương tính giả/nhiễu cho detector. Không thiếu nhãn.
- Cần cải thiện kịch bản: Áp đồng thời cả 2 ngưỡng lọc nhãn: theo `visibility` (ví dụ `>= 0.15–0.20`) và theo kích thước pixel tối thiểu (ví dụ cạnh nhỏ nhất `>= 16–20 px` hoặc diện tích `>= 250 px`); khắc phục vân ô vuông mặt đường ướt và bổ sung traffic gần hơn trong tầm 15–40 m.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh **tối nhất cả lô 30 ảnh** (`mean_rgb=30.7`), bối cảnh dốc cửa hầm hẹp kẹp giữa hai bức tường chắn cao, gần như không có đèn đường (chỉ có vệt đèn mờ hắt lên tường phải và đốm phản xạ nhỏ dưới chân người đi bộ); mặt đường nhựa đen ướt bóng rõ nhưng không thấy hạt mưa rơi. Ảnh mắc **lỗi xuyên vật thể (clipping) rất nặng**: toàn bộ phần đuôi `bus #1` **cắm sâu xuyên thẳng vào bức tường bê tông đen bên trái** (mép tường cắt sát chữ CARLA, `vis=0.797`), còn mũi xe áp sát lề tường đá bên phải. `person #3` (trùng kaki nâu, quay sang trái) đứng ngay trước bánh sau xe buýt sát mép tường tối trái nên trong ảnh RGB **gần như tàng hình hoàn toàn** dù `vis=1.000`. Không có xe khác nào nhìn thấy (12 đối tượng `null`).
- Nhận xét nhãn: Mask và box `bus #1` (`vis=0.80`, `492×243`) cắt sát đúng biên bức tường bên trái; box và mask `person #3` (`vis=1.00`, `29×131`) đúng tọa độ nhưng gần như không thể nhìn ra bằng mắt người trong ảnh RGB quá tối. **Bắt buộc loại bỏ ảnh này khỏi tập huấn luyện** do cả hai lỗi: xe xuyên tường nặng và người đi bộ chìm hẳn trong bóng tối.
- Cần cải thiện kịch bản: Cấm spawn kịch bản trên đường dốc cửa hầm hẹp có tường chắn hai bên và bắt buộc bật kiểm tra va chạm với tường chắn; đảm bảo đèn pha xe ego (chiếu góc chuẩn xuống làn đường phía trước) và đèn đường hoạt động đủ để nhận diện người đi bộ ban đêm.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Trời đêm/chập tối chiếu sáng đều và khá rõ (`mean_rgb=93.5`), có quầng sáng đèn đường trên nóc xe buýt và sương mờ nhẹ che các cao ốc tối bên trái; mặt đường ẩm bóng phản xạ tốt ánh đèn nhưng không thấy hạt mưa rơi rõ. Bối cảnh đại lộ nhiều làn khu trung tâm Town03, bên phải là tòa nhà văn phòng hiện đại màu be có dải kính đen và cửa cuốn. Xe buýt nằm ngang chắn đại lộ rộng, không xuyên cột/tường (chỉ đáy lốp trước hơi phẳng/lún nhẹ vài pixel). Điểm tích cực là có **2 người đi bộ khác nhau về ngoại hình**: `person #3` (vẫn model kaki nâu quen thuộc, bước sang phải trước mũi xe buýt) và `person #29` (nam giới tóc ngắn, mặc áo sơ mi kẻ caro tối, quần jean xanh đậm đứng trên vỉa hè mép phải). Tuy nhiên vẫn không có ô tô nào khác hiện ra dù metadata có tới 35 đối tượng `null`, và `person #29` đứng trên vỉa hè chứ không phải ca khuất sau xe buýt.
- Nhận xét nhãn: Mask và box của cả 3 đối tượng `bus #1` (`vis=0.98`, `670×274`), `person #3` (`vis=1.00`, `53×152`) và `person #29` (`vis=1.00`, `40×92`) đều bám cực kỳ sát khít và sạch sẽ; không thiếu nhãn và không có vật quá nhỏ cần lọc. Cả 3 nhãn đều đáng giữ lại.
- Cần cải thiện kịch bản: Sử dụng đa dạng model người đi bộ như `person #29` cho cả vai trò người đi bộ chính đang băng qua đường; tăng mật độ ô tô chạy trong vùng nhìn thấy của camera trên đại lộ rộng (thay vì 35 đối tượng đều bị khuất sau xe buýt/ngoài khung); thêm hạt mưa rơi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Trời đêm/chập tối sáng vừa (`mean_rgb=84.4`), có đèn đường và hệ đèn giao thông bật rõ (đèn đỏ phía trên nóc phải xe buýt, đèn vàng/xanh bên trái), sương mờ nhẹ ở dãy nhà xa; mặt đường ẩm bóng nhẹ, có ánh đèn hậu đỏ mờ phản chiếu dưới gầm sau trái từ xe khuất hoàn toàn phía sau, không thấy hạt mưa rơi rõ. Bối cảnh ngã tư có đảo phân cách bê tông bo tròn bên trái, vạch dừng ngang và cột đèn giao thông trắng bên phải. Xe buýt đỗ chắn ngang 2 làn ngay sát vạch dừng, gương chiếu hậu bên phải nằm sát cột đèn trắng và bánh trước sát mép bó vỉa phải (không xuyên vật thể nặng, nhưng có hiệu ứng quầng sáng `bloom` hơi dày dọc nóc xe và vân lưới nhẹ trên vỉa hè phải). `person #3` (trùng kaki nâu) bước sang phải trước bánh sau xe buýt; không thấy ô tô khác hiển thị (10 đối tượng `null`).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`, `598×245`) và `person #3` (`vis=1.00`, `40×131`) bám sát chuẩn xác, không bỏ sót vật thể và không có nhãn siêu nhỏ; nên giữ lại.
- Cần cải thiện kịch bản: Giảm nhẹ hiệu ứng bloom ở đèn đường/nóc xe và sửa vân phản xạ lưới trên vỉa hè; dịch xe buýt sang trái hoặc xoay góc hợp lý hơn tại ngã tư để đầu xe không áp sát cột đèn giao thông; bổ sung thêm xe dừng/chạy quanh ngã tư và đa dạng hóa người đi bộ.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Trời đêm có sương mờ nhẹ che hàng cây thông/nhà xa bên trái (`mean_rgb=83.6`), nổi bật là **đèn pha xe buýt bật sáng chói** rọi quầng sáng trắng trực tiếp lên bức tường đá xám xếp sole bên phải; mặt đường ướt bóng phản xạ ánh đèn hậu đỏ dưới gầm sau và thoáng vài vệt dọc siêu mảnh góc dưới trái (có thể là vệt mưa rất nhẹ, đồng thời tiền cảnh phải có vân ô vuông nhẹ). Bối cảnh đường 2 làn một chiều kẹp giữa dải phân cách có cột đèn bên trái và tường chắn đá cao bên phải. **Lỗi bố cục phi thực tế:** xe buýt chắn ngang từ dải phân cách trái đến **đâm sát rạt trực diện vào bức tường đá cao bên phải** (gương chiếu hậu gần chạm tường). `person #3` (trùng kaki nâu) bước sang phải trước đầu xe buýt; `car #2` bị che >90% phía sau đuôi xe buýt, chỉ hở dải gầm và đáy 2 bánh xe sát mặt đường (cùng 34 đối tượng khác bị `null`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `539×226`) và `person #3` (`vis=1.00`, `38×117`) có box và mask rất sát khít. Riêng **`car #2` (`[295, 278, 81×11]`, `428 px`, `vis=0.094`)** tuy bám đúng phần gầm và đáy 2 bánh xe ló ra dưới cản sau xe buýt, nhưng bị che tới 90,6% và chiều cao chỉ 11 px (không thấy thân xe) nên **nên lọc bỏ hoặc đánh dấu `ignore/occluded`** để tránh gây nhiễu cho mô hình nhận diện ô tô. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cấm spawn kịch bản sát tường chắn cao khi không có lối thoát phía trước mũi xe buýt (lặp lại lỗi như ảnh 02, 13, 15); áp bộ lọc hậu kỳ loại các nhãn ô tô có `vis < 0.15` hoặc `h < 15–20 px`; tăng mật độ xe hiển thị trong khung hình và đổi đa dạng người đi bộ.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Trùng lặp tài sản (asset) và bố cục gần như 100% ở đối tượng chính:** Cả 30/30 ảnh đều dùng duy nhất 1 mẫu xe buýt Mitsubishi Fuso Rosa trắng sọc xanh–đen chữ CARLA, 100% quay mũi sang phải chắn ngang vuông góc; và 30/30 ảnh `person #3` đều lặp lại **đúng 1 model nhân vật và 1 bộ trang phục duy nhất** (đồ kaki nâu có đệm đen), luôn ở trạng thái `vis=1.00` (hoàn toàn không che khuất). Điều này dễ khiến mô hình học lệch (overfit) vào đúng 1 dáng xe buýt ngang và 1 màu trang phục người đi bộ.
  2. **Lỗi vật lý / đặt vị trí spawn nghiêm trọng và sai bối cảnh S-01:** Có 3 ảnh xuyên vật thể nặng bắt buộc loại (ảnh `02` cây mọc xuyên thân xe buýt, ảnh `24` xe buýt xuyên thẳng cột trụ bê tông hầm, ảnh `27` đuôi xe cắm xuyên tường dốc hầm); 3 ảnh nằm kín trong đường hầm mất hoàn toàn thời tiết trời đêm/mưa (`08`, `22`, `24`, trong đó `08` còn vô lý khi mặt đường trong hầm ướt đẫm phản chiếu); và gần nửa lô còn lại có xe buýt leo dải phân cách/vỉa hè/bãi cỏ hoặc dí mũi trực diện vào tường đá/trụ cầu (`04`, `05`, `07`, `09`, `10`, `13`, `15`, `18`, `20`, `23`, `30`).
  3. **Mật độ giao thông hiển thị cực thấp, hiệu ứng mưa yếu và nhãn siêu nhỏ/nhiễu dưới gầm xe buýt:** Dù kịch bản yêu cầu tối đa 40 xe và 20 người đi bộ, thống kê `objects.json` cho thấy có tới **457 bản ghi `null` (`vis=0`: 308 `car`, 149 `person`)** nằm khuất sau xe buýt hoặc ngoài khung hình, khiến **19/30 ảnh chỉ thấy đúng 2 vật thể (`bus #1` + `person #3`)** và chỉ 5 ảnh có ô tô lộ rõ (`04`, `07`, `14`, `21`, `25`). Về thời tiết, `rain=42` hầu như không hiện hạt mưa rơi rõ mà chủ yếu chỉ làm ướt mặt đường (nhiều ảnh lộ lỗi ô vuông tiling như `11`, `17`, `20`, `26`, `30`). Về nhãn, dù mask/box các vật rõ rất chuẩn, lô có **7 nhãn siêu nhỏ/che >90% cần lọc bỏ** (`car #4` ảnh `05`, `car #2` ảnh `08`, `car #2` ảnh `13`, `car #2` ảnh `21`, `car #2` ảnh `25`, `car #4` ảnh `26` ở quá xa `9×4 px`, `car #2` ảnh `30`) và 2 ca ranh giới (`car #7` ảnh `07` `vis=0.183`, `car #17` ảnh `13` `vis=0.265`).

- Tình huống còn thiếu:
  - **Người đi bộ bị che khuất một phần (partial occlusion) ló ra từ sau xe buýt:** Đúng ra đây là ca cốt lõi và nguy hiểm nhất của S-01, nhưng cả 30/30 ảnh `person #3` đều đứng trọn phía trước (`vis=1.00`) và **0/30 ảnh** có người đi bộ thứ hai nấp/bước ló ra từ phía sau mũi hoặc đuôi xe buýt (2 ảnh có người thứ hai là `16` và `28` nhưng họ đứng công khai trên vỉa hè).
  - **Đa dạng nhóm người và hành vi băng qua đường:** Thiếu trẻ em, người cao tuổi, nhóm 2–3 người đi cùng nhau, người cầm ô/mặc áo mưa trong đêm mưa, người mặc đồ tối khó thấy hoặc đang chạy/cúi người, và hoàn toàn thiếu người đi xe máy/xe đạp (rất phổ biến ở bối cảnh đường phố Việt Nam).
  - **Đa dạng góc nhìn, hướng và khoảng cách xe buýt:** Thiếu cảnh xe buýt đỗ song song sát lề đường (như tại trạm dừng xe buýt thật, thay vì xoay ngang 90° chắn đường), xe buýt quay đầu sang trái, góc nghiêng 30°–60°, khoảng cách trung bình–xa (15–35 m) và các mẫu/màu xe buýt khác nhau.
  - **Điều kiện thời tiết & ánh sáng khó thực tế:** Thiếu mưa lớn thấy rõ hạt mưa/nhòe giọt nước trên kính lái, sương mù dày hơn, ánh đèn pha ngược chiều gây chói lóa (glare), và giờ tan tầm đông đúc nhiều lớp phương tiện xen kẽ.
  - **Bối cảnh đường phố đặc thù (đặc biệt Việt Nam):** Toàn bộ lô chỉ xoay quanh bản đồ Town03 kiểu Âu–Mỹ vắng vẻ, thiếu ngõ hẹp, vỉa hè đông đúc, hàng quán, biển báo tiếng Việt và dòng xe hỗn hợp.

- Đề xuất kịch bản cho lần chạy sau:
  - **Ràng buộc vị trí spawn & kiểm tra vật lý tự động:** Loại bỏ toàn bộ waypoint trong đường hầm/dốc hầm kín (dùng raycast hướng lên kiểm tra mái che) và khúc cua/đường 2 làn hẹp; chỉ chọn ngã tư rộng, đoạn có vạch sang đường (như ảnh `19`, `25`) hoặc điểm dừng xe buýt có lề rộng. Bật kiểm tra va chạm (`collision/overlap check`) và khoảng trống tối thiểu `>= 4 m` trước mũi xe buýt để loại triệt để lỗi xuyên cây, xuyên cột, cắm tường, leo dải phân cách/vỉa hè.
  - **Sửa bố cục cốt lõi `bus` + `person` cho sát thực tế:** Đa dạng góc đặt xe buýt (đỗ song song lề phải 0°–15° tại trạm dừng chiếm ~60% lô, đang rẽ qua ngã tư 30°–75° chiếm ~40%, tránh 90° chắn giữa đường thẳng); đa dạng hướng mũi xe (trái/phải) và cự ly camera–bus (8–25 m). Thiết kế **chuỗi frame liên tiếp** cho tình huống người đi bộ ló dần ra từ sau mũi/đuôi xe buýt với `visibility` tăng dần (`0.25 → 0.5 → 0.8 → 1.0`) thay vì chỉ chụp lúc đã đứng trọn trước xe.
  - **Ngẫu nhiên hóa tài sản & tăng mật độ traffic hiển thị:** Randomize blueprint xe buýt/xe khách (màu sắc, kích cỡ) và đa dạng hóa ít nhất 15–20 blueprint người đi bộ (trẻ em, người lớn, màu áo tối/sáng, tư thế chạy/đi bộ/đứng). Thay vì thả traffic rải rác toàn bản đồ Town03 (khiến hàng chục xe bị `null`), spawn chủ động 4–8 xe và 3–6 người đi bộ trong vùng bán kính 15–50 m phía trước và 2 bên tầm nhìn camera (cả làn ngược chiều và vỉa hè).
  - **Tinh chỉnh thời tiết, ánh sáng và hậu xử lý nhãn:** Tăng `precipitation` lên 60–80, `fog_density` đa dạng 15–40, thêm hiệu ứng giọt mưa/nhòe nhẹ trên kính chắn gió và tinh chỉnh `sun_altitude` dải rộng hơn (`-15°` đêm sâu đến `-2°` chạng vạng + vài ca ngược sáng/đèn pha đối diện); cân bằng auto-exposure camera (tránh quá sáng như ảnh `23` hoặc tối đen mất người như `24`, `27`) và giảm lỗi tiling độ ẩm mặt đường. Cuối cùng, thêm bước hậu xử lý tự động cho nhãn: lọc bỏ đối tượng `visibility < 0.15` hoặc `min(w, h) < 16 px` (`visible_pixels < 200`), gắn cờ `occluded` cho dải `0.15 <= vis < 0.70`, và loại trừ phần gương chiếu hậu quá mảnh hoặc ghi chú rõ quy ước bbox khi xuất dataset.
