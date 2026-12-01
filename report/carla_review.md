# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh phố chập tối (mặt trời −8°), mặt đường bóng ướt nhưng không thấy hạt mưa rơi hay sương mù rõ như kịch bản S-01 (mưa 42, sương 12). Xe buýt Mitsubishi Fuso Rosa chắn ngang gần hết chiều rộng đường ở cự ly gần, phần đầu tiến sát lề phải; chỉ thấy 1 người đi bộ (`person #3`) đi ngang phía trước xe buýt, không có người khuất sau xe buýt hay xe cộ xung quanh dù kịch bản yêu cầu tối đa 40 xe và 20 người.
- Nhận xét nhãn: `bus #1` (579×242 px, vis=0.986) và `person #3` (42×128 px, vis=1.00) có mask và bounding box bám rất sát vật thể, không bị thiếu nhãn cho vật nhìn thấy. Trong `objects.json` còn 14 vật thể khác nhưng đều bị che hoàn toàn (`vis=0.0`, `bbox_xywh=null`), nên giữ nguyên 2 nhãn hiển thị này.
- Cần cải thiện kịch bản: Xoay góc đặt xe buýt lệch theo làn đường (song song hoặc chéo 15–30° thay vì ngang 90°), tăng cường hiệu ứng hạt mưa/sương mù hiển thị trên camera và bố trí thêm xe lưu thông ở làn đối diện để đúng mật độ S-01.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường có tường chắn bê tông cao bên phải và dải phân cách có cây bên trái; ánh sáng tối kèm phản chiếu đèn đường trên mặt đường ướt nhưng không thấy mưa rơi. Lỗi vật lý rất rõ: thân xe buýt đâm xuyên qua gốc cây trên dải phân cách bên trái, tán cây đè lên nóc xe buýt, còn đầu xe sát tường bê tông bên phải. Người đi bộ (`person #3`) đi phía trước đầu xe buýt, không có xe khác xuất hiện.
- Nhận xét nhãn: `bus #1` (659×271 px, vis=0.938) bị tán và thân cây che một phần phía trên bên trái, mask cắt đúng phần cây che nên độ chính xác nhãn tốt; `person #3` (48×145 px, vis=1.00) sát người. Không thiếu nhãn, tuy nhiên ảnh lỗi vật lý nặng (xe xuyên cây) không nên đưa vào tập huấn luyện chất lượng cao.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm (collision check) và ràng buộc spawn xe buýt nằm gọn trong làn đường, không đè lên dải phân cách, vỉa hè hay cây xanh.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng chập tối có đèn đường và đèn giao thông đỏ ở nền sau, mặt đường ẩm bóng nhưng thiếu hạt mưa rơi. Xe buýt nằm chắn ngang toàn bộ giữa ngã tư; `person #3` đi phía trước thân xe buýt (lộ toàn thân, không phải ca bước ra từ phía sau xe buýt như mục tiêu nguy hiểm của S-01). Toàn khung hình trống trải, không có xe con hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (569×240 px, vis=0.987) và `person #3` (40×120 px, vis=0.999) đều có box và mask chính xác, bám sát viền vật thể (gồm cả gương chiếu hậu xe buýt). Không phát hiện vật thể bị sót nhãn; cả 2 nhãn đều nên giữ.
- Cần cải thiện kịch bản: Đặt thêm 1–2 người đi bộ ở trạng thái mới ló ra từ sau đầu/đuôi xe buýt (visibility 0.3–0.7) và bổ sung các xe đang dừng chờ đèn đỏ tại ngã tư để tăng tính chân thực.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cùng đoạn đường tường bê tông bên phải như ảnh 02; mặt đường ẩm bóng đèn nhưng không có vệt mưa. Đuôi xe buýt đè hẳn lên dải phân cách bên trái sát gốc cây, tán cây che góc trên trái xe buýt; `person #3` đứng ngay mép dải phân cách phía trước đuôi xe buýt. Điểm cộng so với các ảnh trước là có thêm một xe con (`car #16`) đang chạy ở lối rẽ bên phải.
- Nhận xét nhãn: `bus #1` (533×230 px, vis=0.926) bị lá cây che góc trên trái nhưng mask vẫn tách chính xác; `person #3` (44×123 px, vis=1.00) và `car #16` (129×39 px, vis=1.00) đều có box sát vật, dễ nhận diện. Cả 3 nhãn đều đạt chuẩn để giữ lại.
- Cần cải thiện kịch bản: Ràng buộc vị trí xe buýt chỉ spawn trên mặt đường có thể lưu thông (không leo dải phân cách) và thay đổi tọa độ sinh ảnh để tránh lặp lại cùng một đoạn tường bê tông.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đoạn phố gần quảng trường lát gạch có bồn hoa bên phải, mặt đường ẩm ướt nhưng không thấy hạt mưa. Xe buýt đặt quá gần camera (chiếm gần kín chiều ngang khung hình) và bánh trước chồm lên mép vỉa hè lát gạch cạnh bồn hoa; `person #3` đi phía trước thân xe. Phía sau xa bên phải góc đầu xe buýt thấp thoáng phần thân một phương tiện/cấu trúc màu đỏ nhưng quá nhỏ và bị che.
- Nhận xét nhãn: `bus #1` (713×316 px, vis=0.987) và `person #3` (46×156 px, vis=0.999) bám sát vật. Đáng chú ý có nhãn `car #4` (77×5 px, 55 px, vis=0.012) chỉ là một vệt mỏng cao 5 px lấp ló dưới gầm xe buýt — mắt người không thể nhận ra đây là ô tô; nên lọc bỏ nhãn `car #4` khi huấn luyện để tránh gây nhiễu (false positive / nhiễu loss).
- Cần cải thiện kịch bản: Tăng khoảng cách camera tới xe buýt (từ ~8–9 m lên 12–18 m) để không bị chiếm kín khung hình, và áp dụng bộ lọc nhãn tự động loại bỏ các object có `visibility < 0.1` hoặc chiều cao/rộng quá nhỏ (< 15 px).

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu phố chập tối có nhà dân và hàng rào bên phải, đường ướt phản chiếu đèn nhưng không thấy mưa rơi rõ. Xe buýt chắn ngang toàn bộ lòng đường, đầu xe sát lề phải; `person #3` (vẫn là cùng một nhân vật nam mặc đồ giống các ảnh trước) đi phía trước bánh trước xe buýt. Mật độ giao thông rất thưa, chỉ có đúng 2 đối tượng trong cảnh.
- Nhận xét nhãn: `bus #1` (628×255 px, vis=0.985) và `person #3` (44×138 px, vis=1.00) có mask và box rất khít, không bị sót nhãn. Cả hai nhãn đều sạch và có thể giữ lại.
- Cần cải thiện kịch bản: Đa dạng hóa model người đi bộ (tuổi tác, giới tính, trang phục, tư thế, kích thước như trẻ em) và bổ sung các phương tiện chạy cùng/ngược chiều để tránh tập dữ liệu bị đơn điệu.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường phố gần tòa nhà gạch đỏ bên phải, mặt đường ướt bóng nhưng thiếu hiệu ứng mưa rơi. Xe buýt chắn ngang làn đường; điểm bất hợp lý là `car #12` ở bên trái đang đỗ/chạy nửa thân trên vỉa hè/dải phân cách rộng. Dưới gầm xe buýt có ánh đèn đỏ và gầm của một xe con phía sau (`car #7`). `person #3` đi ngang ngay phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (554×228 px, vis=0.986), `person #3` (38×119 px, vis=1.00) và `car #12` (207×71 px, vis=0.935) có box và mask chuẩn xác, nên giữ. Riêng `car #7` (82×18 px, 885 px, vis=0.183) chỉ lộ một dải gầm và cản trước rất hẹp dưới bụng xe buýt, rất khó nhận diện là ô tô nếu không có ngữ cảnh 3D — nên cân nhắc lọc bỏ hoặc gắn cờ `occluded`/`ignore` khi train detector 2D.
- Cần cải thiện kịch bản: Kiểm tra waypoint khi spawn xe nền (`car #12`) để không xuất hiện trên vỉa hè, đồng thời thay đổi vị trí xe con phía sau sao cho ló ra ở bên hông xe buýt thay vì bị che gần hết dưới gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Lỗi bối cảnh nghiêm trọng so với kịch bản S-01:** Ảnh chụp bên trong đường hầm (có cột bê tông bên trái và tường gạch trắng bên phải), hoàn toàn không có trời tối hay mưa rơi ngoài trời (mặt đường chỉ bị làm bóng giả). Xe buýt nằm chắn ngang kẹt cứng giữa cột hầm và tường hầm — tình huống bất khả thi ngoài thực tế; `person #3` đi bộ ngay giữa đường hầm trước xe buýt.
- Nhận xét nhãn: `bus #1` (606×260 px, vis=0.986) và `person #3` (49×138 px, vis=1.00) bám sát vật thể. Tuy nhiên `car #2` (38×9 px, 185 px, vis=0.031) chỉ là một dải 9 px cực mảnh dưới đuôi xe buýt, hoàn toàn không nhận diện được và cần lọc bỏ. Ngoài ra cả frame này nên cân nhắc loại do bối cảnh đường hầm sai kịch bản.
- Cần cải thiện kịch bản: Loại trừ các waypoint nằm trong đường hầm (`tunnel`) khỏi danh sách điểm spawn của kịch bản S-01 (vì kịch bản yêu cầu đêm mưa ngoài trời và xe buýt chắn ngang đường phố).

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố buổi tối cạnh tòa nhà trắng có nhiều cục nóng điều hòa bên phải, mặt đường bóng ướt nhưng không thấy hạt mưa. Bánh trước xe buýt leo hẳn lên vỉa hè bên phải và đầu xe gần đâm vào tường tòa nhà; `person #3` vẫn giữ nguyên dáng đi và trang phục quen thuộc, băng ngang phía trước xe buýt. Không có xe hay người nào khác trong khung hình.
- Nhận xét nhãn: `bus #1` (614×275 px, vis=0.988) và `person #3` (43×133 px, vis=1.00) có mask và box chính xác, không bị sót nhãn. Có thể giữ nhãn nhưng cảnh xe buýt leo vỉa hè làm giảm độ chân thực.
- Cần cải thiện kịch bản: Giới hạn góc yaw và vị trí đặt xe buýt để toàn bộ 4 bánh nằm trong lòng đường, đồng thời tăng khoảng cách an toàn với vỉa hè/tòa nhà ít nhất 1–2 m.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua khu dân cư tối, mặt đường hơi ẩm nhưng không thấy mưa hay sương mù rõ; ánh sáng hơi tối và đều. Xe buýt đặt chắn ngang khúc cua, đầu xe sát mép cỏ và nhà dân bên phải; `person #3` đi ngang trước bánh sau xe buýt. Mật độ giao thông bằng 0 ngoài 2 đối tượng kịch bản.
- Nhận xét nhãn: `bus #1` (604×255 px, vis=0.98) và `person #3` (45×129 px, vis=1.00) có box và mask sát viền, rõ ràng, không thiếu nhãn. Cả hai nhãn đều đạt chất lượng tốt để giữ lại.
- Cần cải thiện kịch bản: Bổ sung xe chạy theo khúc cua ở làn đối diện, thêm đèn pha/đèn hậu chiếu sáng mặt đường ướt và tạo biến thể góc nhìn xe buýt chéo theo đường cong thay vì vuông góc cố định.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố tối cạnh tường gạch và hàng cây bên phải; mặt đường phản chiếu nhẹ ánh đèn pha, không thấy mưa rơi. Xe buýt nằm ngang chiếm toàn bộ hai làn đường, đầu xe sát mép cỏ bên phải; `person #3` đi ngang phía trước giữa thân xe buýt. Trong cảnh chỉ có đúng 3 actor trong toàn vùng và 2 actor hiển thị, quá thưa so với yêu cầu S-01.
- Nhận xét nhãn: `bus #1` (544×239 px, vis=0.989) và `person #3` (38×115 px, vis=1.00) có box và mask khớp chính xác, không thiếu nhãn. Hai nhãn này sạch và dùng được.
- Cần cải thiện kịch bản: Tăng mật độ traffic xung quanh vị trí camera (spawn tập trung trong bán kính 40–60 m quanh ego vehicle thay vì rải đều toàn bản đồ Town03) để khung hình thực sự có nhiều xe và người.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đoạn phố gần chung cư có nhiều ban công và cửa gara bên phải, mặt đường ẩm nhưng thiếu hiệu ứng mưa rơi. Xe buýt ở rất gần camera (chiếm phần lớn diện tích khung hình), chắn kín tầm nhìn phía trước; `person #3` đi sát phía trước bánh sau xe buýt. Dù trong scene có tới 36 actor nhưng 34 actor còn lại bị che khuất hoàn toàn hoặc ở ngoài khung hình.
- Nhận xét nhãn: `bus #1` (680×302 px, vis=0.978) và `person #3` (52×146 px, vis=1.00) bám rất sát vật thể, không sót nhãn. Cả 2 nhãn đều chuẩn, nên giữ.
- Cần cải thiện kịch bản: Mở rộng dải khoảng cách từ camera tới xe buýt (ví dụ 10–25 m thay vì cố định ~10–12 m) để xe buýt không che kín toàn bộ hậu cảnh, giúp các xe/người khác phía sau có cơ hội xuất hiện.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đúng đoạn đường tường bê tông cao bên phải như các ảnh 02 và 04; đèn pha xe buýt chiếu thẳng vào tường bê tông tạo vệt sáng gắt khá giả. Đuôi xe buýt sát dải phân cách trái, `person #3` đi phía trước xe buýt. Phía sau đuôi xe buýt ló ra một góc nhỏ của `car #17` và phần gầm rất mảnh của `car #2`.
- Nhận xét nhãn: `bus #1` (533×216 px, vis=0.989) và `person #3` (36×113 px, vis=1.00) chính xác. `car #17` (23×29 px, 410 px, vis=0.265) bị che ~73% nhưng vẫn thấy rõ góc đầu xe và đèn pha — có thể giữ làm ca che khuất khó (hard example). Ngược lại, `car #2` (80×6 px, 144 px, vis=0.028) chỉ là khe hẹp 6 px dưới gầm xe buýt, nên lọc bỏ.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí lấy mẫu trên bản đồ (hoặc dùng thêm Town05/Town10HD) để tránh lặp đi lặp lại đoạn tường bê tông, và lọc bỏ các nhãn có `visibility < 0.1`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Lại là đoạn đường tường bê tông bên phải giống ảnh 04 (chỉ dịch góc máy nhẹ về phía trước), cho thấy nền cảnh bị lặp rõ rệt. Đuôi xe buýt chồm qua mép dải phân cách bên trái, `person #3` băng ngang phía trước xe buýt; bên phải có `car #14` chạy rõ ràng, giúp khung hình tự nhiên hơn các frame trống. Vẫn thiếu hạt mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (615×263 px, vis=0.987), `person #3` (48×140 px, vis=1.00) và `car #14` (181×59 px, vis=0.968) đều có mask và box ôm sát, không thiếu nhãn nào. Cả 3 nhãn đều có chất lượng tốt để giữ lại.
- Cần cải thiện kịch bản: Tăng khoảng cách không gian tối thiểu giữa các lần lấy mẫu (ví dụ cách nhau > 50 m) hoặc đổi bản đồ để tránh trùng lặp góc cảnh, và chỉnh vị trí xe buýt không đè vỉa hè.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường tường bê tông (ảnh thứ 5 trùng khu vực này); bánh sau xe buýt trèo lên dải phân cách bên trái, đầu xe sát tường bê tông bên phải. `person #3` đi ngang trước bánh trước xe buýt. Dù có tới 43 actor trong dữ liệu nhưng chỉ 2 actor hiển thị trong ảnh.
- Nhận xét nhãn: `bus #1` (564×230 px, vis=0.981) và `person #3` (38×122 px, vis=0.999) có box và mask sát vật, không thiếu nhãn. Tuy nhiên do trùng lặp nền cảnh nhiều lần, giá trị thông tin tăng thêm cho tập train thấp.
- Cần cải thiện kịch bản: Khử trùng lặp vị trí spawn theo lưới không gian, đổi sang các kịch bản đường có nhiều làn/giao lộ thoáng hơn và bật thêm mưa rơi/nhiễu nước trên ống kính.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu dân cư tối có nhà bên trái, hàng rào cây, ghế đá và thùng rác bên phải; mặt đường hơi ẩm nhưng không thấy mưa. Xe buýt chắn ngang đường, đầu xe tiến sát vỉa hè và gương chiếu hậu chĩa sát vào người đi bộ trên vỉa hè. Điểm tích cực là có thêm người đi bộ thứ hai (`person #7` — nữ, trang phục khác `person #3`) đứng trên vỉa hè bên phải.
- Nhận xét nhãn: `bus #1` (629×271 px, vis=0.978), `person #3` (48×145 px, vis=0.999) và `person #7` (53×187 px, vis=1.00) đều có mask và box rất sát, chính xác; lưu ý box của `bus #1` (phần gương chiếu hậu bên phải) hơi chồng mép lên box `person #7` nhưng hoàn toàn đúng về mặt hình học 2D. Nên giữ cả 3 nhãn.
- Cần cải thiện kịch bản: Đây là một trong các frame có tính đa dạng người tốt hơn — nên nhân rộng việc dùng nhiều blueprint người đi bộ khác nhau và cho họ di chuyển/xuất hiện ở nhiều vị trí (trên vỉa hè, khuất sau đầu/đuôi xe buýt).

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng tối cạnh tường gạch bên phải và cầu vượt ở nền xa bên trái; mặt đường bóng đèn nhưng thiếu hạt mưa rơi. Xe buýt chắn ngang gần hết khung hình, đầu xe sát mép cỏ bên phải; `person #3` đi ngang trước bánh sau xe buýt. Cảnh rất vắng (chỉ có tổng 3 actor trong danh sách).
- Nhận xét nhãn: `bus #1` (656×298 px, vis=0.984) và `person #3` (53×148 px, vis=1.00) bám sát vật, không thiếu nhãn. Cả hai nhãn đều sạch và nên giữ.
- Cần cải thiện kịch bản: Thay đổi góc tiếp cận của ego vehicle (xe đi thẳng hoặc rẽ), tăng lượng xe nền xung quanh camera và thêm người đi bộ thứ hai đang ló ra từ sau xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường khu dân cư có hàng rào gỗ trắng bên phải và vỉa hè bên trái; mặt đường ẩm bóng nhưng không thấy mưa rơi rõ. Xe buýt đặt quá sát camera (rộng 726/960 px), đầu xe gần chạm hàng rào bên phải, đuôi xe chạm mép vỉa hè bên trái; `person #3` đi phía trước thân xe. Toàn bộ 26 actor khác đều không xuất hiện trong khung hình.
- Nhận xét nhãn: `bus #1` (726×292 px, vis=0.986) và `person #3` (52×163 px, vis=1.00) có mask và box chính xác, không sót nhãn. Cả 2 nhãn đều giữ được.
- Cần cải thiện kịch bản: Tăng khoảng cách tối thiểu giữa camera và xe buýt, đồng thời cho xe buýt đỗ song song sát lề đường (như xe buýt thật đang đón/trả khách) thay vì chắn ngang từ lề trái sang lề phải.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông (đỏ ở hai phía, xanh nhìn xuyên qua kính xe buýt) và dãy nhà gạch phía sau; mặt đường ẩm bóng đèn nhưng không thấy mưa rơi. Xe buýt chắn ngang ngay trên vạch dừng của ngã tư; `person #3` đi ngang phía trước xe buýt với góc nghiêng thân hẹp. Không có xe nào khác dừng chờ đèn hay băng qua ngã tư.
- Nhận xét nhãn: `bus #1` (582×237 px, vis=0.988) và `person #3` (27×126 px, vis=1.00) có box và mask bám rất sát, không thiếu nhãn. Cả hai nhãn đều chuẩn để giữ lại.
- Cần cải thiện kịch bản: Với bối cảnh ngã tư có đèn tín hiệu, cần đồng bộ trạng thái đèn giao thông với dòng xe đang dừng/chạy để tạo cảnh giao thông tự nhiên, thêm vạch kẻ đường cho người đi bộ và nhiều người băng qua cùng lúc.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt bằng thép/bê tông; mặt đường ẩm nhưng không có mưa rơi. Xe buýt đặt chắn ngang ngay dưới gầm cầu, đầu xe và gương chiếu hậu bên phải gần như đâm trực diện vào trụ cầu bê tông lớn; `person #3` đi ngang trước bánh trước xe buýt. Mật độ giao thông vẫn quá thưa (chỉ 2 vật thể hiển thị).
- Nhận xét nhãn: `bus #1` (594×258 px, vis=0.986) và `person #3` (41×128 px, vis=1.00) bám sát vật, không thiếu nhãn. Tuy nhiên vị trí xe buýt đâm sát trụ cầu làm giảm tính hợp lý của cảnh.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách an toàn với trụ cầu/vật cản tĩnh trước khi đặt xe buýt và bổ sung các xe đang chạy dọc theo làn dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư gần cầu vượt có đèn giao thông đỏ bên phải; ánh sáng chập tối, mặt đường ướt nhưng không thấy hạt mưa. Xe buýt chắn ngang đường, phía sau đuôi xe buýt bên trái có `car #4` đang bật đèn pha và bị che gần một nửa thân xe (tình huống che khuất tốt và tự nhiên). `person #3` đi phía trước đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (687×271 px, vis=0.985), `person #3` (54×154 px, vis=1.00) và `car #4` (129×77 px, vis=0.58) có box và mask rất sát, đặc biệt `car #4` là ca che khuất chất lượng cao nên giữ. Riêng `car #2` (6×2 px, chỉ 9 pixel, vis=0.001) là một chấm cực nhỏ không thể nhìn thấy dưới bánh sau xe buýt — **bắt buộc lọc bỏ** vì sẽ gây nhiễu nặng khi huấn luyện.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc nhãn hậu kỳ (ví dụ loại bỏ object có `visible_pixels < 100` hoặc `visibility < 0.05` hoặc kích thước box < 15 px) và tăng thêm nhiều ca xe/người bị che khuất một nửa tương tự `car #4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Lỗi bối cảnh đường hầm (tương tự ảnh 08):** Camera và xe buýt nằm bên trong đường hầm tối, không có mưa ngoài trời. Đuôi xe buýt bị cột bê tông hầm bên trái che mất một phần (và gần như kẹt vào cột), đầu xe sát tường gạch trắng bên phải; `person #3` đi bộ ngang trong đường hầm — tình huống rất phi thực tế và sai lệch với kịch bản S-01.
- Nhận xét nhãn: `bus #1` (552×249 px, vis=0.862) bị cột bê tông che cạnh trái, mask và box cắt đúng phần nhìn thấy; `person #3` (44×137 px, vis=1.00) chính xác. Dù nhãn đúng về mặt hình học, ảnh này nên loại khỏi lô S-01 do sai bối cảnh và đặt xe bất hợp lý trong hầm.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ các đoạn đường có mái che/đường hầm khi sinh dữ liệu kịch bản thời tiết đêm mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường phố dưới cầu vượt thép, bên trái có ghế đá và hàng rào cây, bên phải là vỉa hè trước cửa hàng; mặt đường ẩm bóng nhưng không thấy mưa rơi. Xe buýt nằm ngang quá sát camera, bánh trước leo hẳn lên vỉa hè bên phải sát mặt tiền cửa hàng; `person #3` đi ngang trước giữa thân xe. Không có xe cộ hay người nào khác (tổng chỉ 3 actor).
- Nhận xét nhãn: `bus #1` (683×282 px, vis=0.984) và `person #3` (49×153 px, vis=1.00) bám sát vật, không sót nhãn. Nhãn sạch nhưng bố cục xe buýt leo vỉa hè thiếu tự nhiên.
- Cần cải thiện kịch bản: Đảm bảo kiểm tra biên lòng đường (road boundary) để xe buýt không leo vỉa hè, tăng khoảng cách camera và sinh thêm phương tiện lưu thông hai chiều.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi vật lý và bối cảnh nặng nhất trong lô:** Cảnh trong đường hầm cong, không có mưa; thân xe buýt đâm xuyên thẳng qua một cột bê tông khổng lồ nằm giữa hầm, khiến xe buýt bị cắt đôi làm hai mảnh tách rời! `person #3` lại đi ngay phía trước cột bê tông đó giữa lòng đường hầm.
- Nhận xét nhãn: `bus #1` (628×274 px, vis=0.66) có mask bị chia làm hai mảng rời nhau do cột bê tông xuyên giữa thân xe, trong khi bounding box vẫn bao trọn cả cột bê tông ở giữa — gây sai lệch nghiêm trọng về phân bố đặc trưng của lớp `bus`. `person #3` (53×150 px, vis=1.00) bám sát nhưng nằm trong bối cảnh lỗi. **Cần loại bỏ hoàn toàn ảnh này** khỏi tập dữ liệu.
- Cần cải thiện kịch bản: Bắt buộc cấm spawn trong đường hầm và bật kiểm tra va chạm 3D (bounding volume overlap check) với mọi vật thể tĩnh (cột, tường, cây) trước khi chụp frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đây là một trong số ít ảnh có vạch kẻ đường dành cho người đi bộ (zebra crossing) rõ ràng tại giao lộ, ánh sáng tối hơn các ảnh khác, mặt đường ẩm bóng (vẫn thiếu hạt mưa rơi). `person #3` đang băng qua ngay trên vạch kẻ đường phía trước xe buýt; phía trước đầu xe buýt bên phải có `car #6` ló đầu ra với đèn pha sáng — bố cục sát tinh thần kịch bản S-01 hơn hẳn nhiều ảnh khác.
- Nhận xét nhãn: `bus #1` (547×248 px, vis=0.987), `person #3` (33×117 px, vis=1.00) và `car #6` (57×36 px, vis=0.457) đều có mask và box chuẩn, nên giữ (đặc biệt `car #6` là ca che khuất một nửa rất hữu ích). Riêng `car #2` (3×3 px, chỉ 7 pixel, vis=0.002) là chấm cực nhỏ bên cạnh bánh sau xe buýt, mắt thường không thấy — **cần lọc bỏ**.
- Cần cải thiện kịch bản: Ưu tiên sinh nhiều cảnh tại các giao lộ có vạch kẻ đường cho người đi bộ như frame này, đồng thời lọc tự động các nhãn có diện tích quá nhỏ (< 20×20 px hoặc `vis < 0.05`) và bổ sung hạt mưa rơi.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt (trùng khu vực với ảnh 20), mặt đường ướt nhưng không thấy mưa rơi. Xe buýt chắn ngang đường, bánh trước bên phải leo lên mép vỉa hè sát nhà dân; `person #3` đi ngang trước giữa thân xe. Xa tít phía sau bên trái dưới gầm cầu có một xe con rất nhỏ (`car #4`).
- Nhận xét nhãn: `bus #1` (654×279 px, vis=0.987) và `person #3` (48×146 px, vis=1.00) chính xác, nên giữ. Riêng `car #4` (9×4 px, 27 pixel, vis=1.00) dù không bị che nhưng ở quá xa nên chỉ như một vệt mờ 9×4 px, nhỏ hơn nhiều ngưỡng 20×20 px — nên lọc bỏ hoặc đánh dấu `ignore` để không làm giảm độ chính xác nhận diện ô tô.
- Cần cải thiện kịch bản: Thêm ngưỡng lọc theo kích thước pixel tối thiểu (không chỉ theo `visibility`) cho các vật thể ở quá xa, và tránh đặt xe buýt leo vỉa hè.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn đường dốc cửa hầm rất tối, bị kẹp giữa bức tường đen lớn bên trái và tường chắn bê tông bên phải; không thấy mưa rơi. Phần đuôi xe buýt bị tường bên trái che mất ~20% (và gần như cắm vào tường), đầu xe chạm sát tường bên phải; `person #3` đứng sát mép tường tối bên trái phía trước xe buýt. Bối cảnh hẹp, tối và phi thực tế.
- Nhận xét nhãn: `bus #1` (492×243 px, vis=0.797) bị tường trái che mất phần đuôi, box và mask cắt đúng phần lộ ra; `person #3` (29×131 px, vis=1.00) bám sát người. Nhãn đúng về kỹ thuật nhưng do vị trí đặt xe buýt kẹt giữa hai tường dốc quá bất hợp lý, nên loại ảnh này.
- Cần cải thiện kịch bản: Không đặt kịch bản chắn ngang đường ở các đoạn đường dốc cửa hầm hẹp hoặc khu vực thiếu đèn đường; chỉ chọn các đoạn phố đủ rộng để xe buýt xoay/dừng hợp lý.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đoạn phố tối cạnh tòa nhà chung cư góc cong (tương tự ảnh 12), mặt đường bóng ướt nhưng không có hạt mưa. Xe buýt chắn ngang làn đường, đầu xe sát mép vỉa hè bên phải. Điểm tốt là có 2 người đi bộ với ngoại hình khác nhau: `person #3` băng ngang trước đầu xe buýt và `person #29` (áo sơ mi kẻ) đi trên vỉa hè sát rìa phải khung hình. Tuy nhiên không có xe con nào xuất hiện dù scene có 38 actor.
- Nhận xét nhãn: `bus #1` (670×274 px, vis=0.98), `person #3` (53×152 px, vis=1.00) và `person #29` (40×92 px, vis=0.999) đều có mask và box chính xác, không thiếu nhãn; cả 3 nhãn đều nên giữ.
- Cần cải thiện kịch bản: Kết hợp thêm xe lưu thông phía sau hoặc bên cạnh xe buýt và tạo thêm trạng thái người đi bộ bị xe buýt che một phần (thay vì cả hai người đều lộ 100%).

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư buổi tối có đèn giao thông (đèn xanh bên trái, đèn đỏ phía sau nóc xe buýt), mặt đường ẩm bóng nhưng không thấy mưa rơi. Xe buýt chắn ngang giao lộ, gương chiếu hậu phải gần như chạm thẳng vào cột đèn giao thông trên vỉa hè; `person #3` đi ngang phía trước xe buýt. Giao lộ hoàn toàn vắng xe cộ khác.
- Nhận xét nhãn: `bus #1` (598×245 px, vis=0.982) và `person #3` (40×131 px, vis=1.00) bám sát vật thể, không thiếu nhãn. Hai nhãn này sạch và có thể giữ lại.
- Cần cải thiện kịch bản: Chỉnh vị trí dừng của xe buýt cách cột đèn/vỉa hè một khoảng an toàn, thêm dòng xe chờ đèn đỏ ở các nhánh ngã tư và thêm mưa/sương mù rõ rệt hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường tường bê tông bên phải (ảnh thứ 6 ở cùng một vị trí đường!), đèn pha xe buýt rọi thẳng vào tường bê tông tạo đốm sáng trắng mạnh; không thấy mưa rơi. Xe buýt chắn ngang đường, `person #3` đi phía trước bánh trước xe buýt; dưới gầm đuôi xe buýt lấp ló một dải hẹp phần gầm và ánh đèn hậu đỏ của `car #2`.
- Nhận xét nhãn: `bus #1` (539×226 px, vis=0.985) và `person #3` (38×117 px, vis=1.00) bám sát vật, nên giữ. Riêng `car #2` (81×11 px, 428 px, vis=0.094) chỉ lộ một dải rất mảnh cao 11 px dưới gầm xe buýt (visibility < 10%), khó nhận dạng là ô tô — nên lọc bỏ khi huấn luyện.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí sinh cảnh trên nhiều bản đồ/tuyến đường khác nhau, tự động lọc các nhãn có `visibility < 0.1` và sửa tư thế đỗ xe buýt để không đâm thẳng đèn pha vào tường chắn.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Cách đặt xe buýt phi thực tế và lỗi vật lý/bối cảnh:** Xe buýt luôn bị đặt vuông góc gần 90° chắn kín lòng đường ở cự ly quá gần (~10–12 m), dẫn đến hàng loạt lỗi nghiêm trọng: đâm xuyên cột bê tông đường hầm (ảnh 24), đâm xuyên cây (ảnh 02), kẹt ngang trong đường hầm/cửa hầm sai kịch bản ngoài trời (ảnh 08, 22, 27), và liên tục leo vỉa hè/sát tường nhà (ảnh 04, 05, 09, 15, 20, 23, 26).
  2. **Thiếu đa dạng nghiêm trọng và không đạt đúng mục tiêu "che khuất" của S-01:** Toàn bộ 30/30 ảnh đều dùng đúng 1 mẫu xe buýt, 1 góc nhìn ngang duy nhất và gần như chỉ 1 nhân vật đi bộ (`person #3`) luôn đi **phía trước** xe buýt với `visibility ≈ 1.00` (không có ảnh nào người đi bộ mới ló ra từ phía sau xe buýt). Mật độ giao thông cực thấp (20/30 ảnh chỉ thấy đúng 2 vật thể) và nền cảnh bị lặp nhiều lần (riêng đoạn tường bê tông lặp tới 6 lần: ảnh 02, 04, 13, 14, 15, 30).
  3. **Thời tiết chưa đạt và nhiễu nhãn siêu nhỏ/bị che gần hết:** Dù kịch bản đặt mưa 42 và sương 12, toàn bộ lô chỉ có mặt đường bóng ướt mà hầu như không thấy hạt mưa rơi hay sương mù. Về nhãn, dù mask/box của vật lớn rất sát, `objects.json` giữ lại nhiều nhãn ô tô bị che > 90% dưới gầm xe buýt hoặc quá xa (`car #4` 77×5 px vis=0.012 ở ảnh 05; `car #2` 38×9 px vis=0.031 ở ảnh 08; `car #2` 80×6 px vis=0.028 ở ảnh 13; `car #2` 6×2 px vis=0.001 ở ảnh 21; `car #2` 3×3 px vis=0.002 ở ảnh 25; `car #4` 9×4 px ở ảnh 26; `car #2` 81×11 px vis=0.094 ở ảnh 30) cần phải lọc bỏ trước khi train.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em, người cầm ô/mặc áo mưa, người đi theo nhóm) bị xe buýt che khuất một phần (`visibility` khoảng 0.25–0.75) khi mới bước ra từ đầu hoặc đuôi xe buýt.
  - Xe buýt đỗ song song/chéo góc sát lề đường hoặc đang di chuyển cùng/ngược chiều ở nhiều cự ly khác nhau (10–30 m).
  - Giao thông đông đúc giờ cao điểm, ngõ/đường hẹp, xe máy/xe đạp (rất phổ biến ở bối cảnh Việt Nam), và các điều kiện thời tiết khó như mưa lớn thấy rõ vệt mưa, sương mù dày, ngược sáng đèn pha/hoàng hôn hoặc ban ngày.
- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa hình học & chống lỗi vật lý:** Chặn toàn bộ waypoint trong đường hầm (`tunnel`), thêm kiểm tra va chạm 3D với cây/cột/tường/vỉa hè; đổi góc đặt xe buýt thành đỗ song song hoặc chéo 0°–35° dọc làn đường ở khoảng cách đa dạng 12–25 m.
  - **Đúng kịch bản che khuất & đa dạng hóa đối tượng:** Spawn đa dạng blueprint người đi bộ (nhiều giới tính, lứa tuổi, quần áo tối/sáng màu) theo chuỗi nhiều frame liên tiếp từ lúc mới ló đầu/nửa thân sau xe buýt (`vis` 0.3 → 0.6 → 1.0); spawn xe nền tập trung trong bán kính 50 m quanh camera để mật độ giao thông thực sự đạt yêu cầu; mở rộng sang nhiều bản đồ (Town03, Town05, Town10HD) và khoảng cách tối thiểu > 50 m giữa các điểm chụp.
  - **Cải thiện thời tiết & hậu xử lý nhãn:** Tăng cường hiệu ứng mưa rơi/sương mù/độ ẩm (ví dụ mưa 70–90, sương 30–50, thêm biến thể ngày/chạng vạng/đêm), đồng thời áp dụng quy tắc lọc nhãn tự động loại bỏ các box có `visibility < 0.1` hoặc kích thước nhỏ hơn 20×20 px (trừ các ca hard-example có chủ đích).
