# Ảnh sinh bằng AI

- **Model / công cụ:** Google Gemini / Imagen (sinh ảnh gốc tỉ lệ 16:9, chuẩn hóa về `960×536` PNG trong `ai_images/`). Gán nhãn 3 lớp (`person`, `car`, `bus`) bằng khởi tạo YOLO11m kết hợp rà soát trực quan toàn bộ 20 ảnh (loại bỏ 4 box nhận nhầm táp-lô/kính lái xe chủ, xóa 2 box trùng/nhiễu, gộp 1 box xe con bị tách đôi ở `g2_03.png`) và xác thực bằng `scripts/label_ai.py --resume ai_images/boxes.xml` (tổng 248 box: 152 `person`, 77 `car`, 19 `bus`).
- **Prompt (ghi các prompt đã dùng):**
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (`g1_01.png` – `g1_04.png`):**
    `dashcam photo, Vietnamese residential street, schoolchild with backpack stepping out from behind a parked city bus, realistic lighting, 16:9, no text overlay` (biến thể bối cảnh buổi sáng, trời âm u, chiều muộn cạnh quán cà phê vỉa hè, và đường ướt sau mưa với các mẫu xe buýt xanh-vàng, xanh-trắng, vàng-cam, trắng-xanh).
  - **G2 — Đêm mưa, người băng qua đường (`g2_01.png` – `g2_04.png`):**
    `dashcam photo, Hanoi street at night, heavy rain, pedestrians with umbrellas or raincoats crossing zebra crosswalk, wet road reflections, car headlights, bus nearby, 16:9, no text overlay` (biến thể ngã tư có đèn tín hiệu, đại lộ nhiều cây xanh, khu vực gần nhà chờ xe buýt, và phố thương mại đông xe máy).
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (`g3_01.png` – `g3_04.png`):**
    `dashcam photo, narrow Vietnamese residential alley in daytime, parked cars along the sides, people walking and carrying bags, tube houses, overhead power lines, realistic daylight, 16:9, no text overlay` (biến thể ngõ Hà Nội trời râm, hẻm TP.HCM nắng sáng, ngõ ẩm có người giao hàng & học sinh, và hẻm đông người đi chợ).
  - **G4 — Sương mù hoặc ngược sáng (`g4_01.png` – `g4_04.png`):**
    - Sương mù (`g4_01` – `g4_03`): `dashcam photo, Vietnamese intercity/suburban/highland road in dense morning fog, coach or city bus and cars ahead with glowing taillights, pedestrian walking on roadside, 16:9, no text overlay`.
    - Ngược sáng (`g4_04`): `dashcam photo, Vietnamese road facing strong low-sun backlight glare at sunset, silhouetted city bus and cars ahead, pedestrian walking on roadside, 16:9, no text overlay`.
  - **G5 — Giờ tan tầm đông đúc (`g5_01.png` – `g5_04.png`):**
    `dashcam photo, crowded Vietnamese city boulevard/intersection at rush hour, city buses, multiple cars, motorbike riders and pedestrians crossing street, realistic lighting, 16:9, no text overlay` (biến thể đại lộ Hà Nội buổi sáng, ngã tư trung tâm TP.HCM, giờ tan tầm chập tối có đèn đường, và phố đông có 2 xe buýt nối tiếp).
- **Số ảnh sinh ra:** 20 ảnh            **Số ảnh giữ lại:** 20 ảnh (4 ảnh/nhóm cho đủ 5 nhóm `G1`–`G5`; không có ảnh hỏng nặng về hình học người/xe hoặc sai góc nhìn dashcam nên giữ toàn bộ 20 ảnh).
- **Lỗi thường gặp ở ảnh AI:**
  1. **Sai chữ và ký tự tiếng Việt:** Biển hiệu cửa hàng, biển số xe và bảng điện tử tuyến xe buýt thường bị ghép sai chính tả hoặc méo nét (ví dụ ở `g1_02.png`, `g1_03.png`, `g5_01.png`, `g5_04.png`).
  2. **Bất hợp lý về chiều lưu thông:** Một số ảnh đông xe bị sai hướng di chuyển theo làn phải (ví dụ ở `g5_01.png`, xe buýt và nhiều xe con/xe máy ở làn bên phải lại hướng đầu trực diện về phía camera).
  3. **Khó kiểm soát chính xác mức độ che khuất (`occlusion`):** Ở nhóm `G1`, AI có xu hướng vẽ trẻ em lộ toàn thân ngay phía sau/trước xe buýt thay vì mới ló một phần đầu/thân từ sau xe buýt.
  4. **Chi tiết xa bị nhòe và dấu watermark nhỏ:** Người/xe ở xa trong cảnh tan tầm đông đúc (`g5_02`, `g5_04`) dễ bị nhòe mặt/tay; 7 ảnh tải từ giao diện web Gemini có biểu tượng nhỏ ở góc dưới phải (nằm trên phần táp-lô, không ảnh hưởng vùng đường phố).
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn ảnh CARLA:**
    - **Tính chân thực và bối cảnh Việt Nam vượt trội:** Tái tạo tự nhiên nhà ống, ngõ hẹp, dây điện, biển hiệu, xe máy, nón lá, áo mưa, quán vỉa hè — những yếu tố hoàn toàn vắng bóng trong bản đồ Town03 của CARLA.
    - **Thời tiết và ánh sáng thuyết phục hơn:** Thấy rõ hạt mưa rơi, vệt gạt mưa, ánh đèn phản chiếu trên mặt đường ướt (`G2`), sương mù dày làm mờ hậu cảnh (`G4`) và lóa ngược sáng hoàng hôn (`g4_04`), khắc phục nhược điểm "chỉ bóng đường mà không có mưa" của lô CARLA.
    - **Đa dạng đối tượng và bố cục:** Không bị lặp lại 1 mẫu xe buýt chắn ngang 90° hay 1 nhân vật đi bộ duy nhất; có đủ trẻ em, người già, người cầm ô/mặc áo mưa, nhiều loại ô tô và xe buýt ở các khoảng cách, góc nhìn tự nhiên.
  - **Kém ảnh CARLA:**
    - **Không có nhãn tự động (ground truth):** Phải gán nhãn 2D thủ công/bán tự động tốn công sức và dễ sót ở đám đông dày đặc; không có sẵn instance/semantic segmentation mask hay giá trị `visibility` chính xác theo từng pixel như CARLA.
    - **Khó kiểm soát chính xác tham số vật lý và hình học 3D:** Không chỉnh được chính xác góc camera (FOV, pitch, chiều cao), khoảng cách mét tới vật thể, hay tạo chuỗi frame liên tiếp theo thời gian (ví dụ từng bước người đi bộ ló ra từ sau xe buýt).
    - **Nguy cơ ảo giác (hallucination):** Dễ xuất hiện lỗi logic giao thông (đi ngược chiều), méo chữ/biển số hoặc chi tiết thừa ở đám đông, đòi hỏi khâu lọc ảnh thủ công kỹ lưỡng.
