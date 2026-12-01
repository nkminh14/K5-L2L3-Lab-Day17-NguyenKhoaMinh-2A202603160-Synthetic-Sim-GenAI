# Ảnh sinh bằng AI

- Model / công cụ: **Google Flow** (model **Nano Banana 2.1**), tỉ lệ 16:9, kích thước xuất `1376×768` (PNG).
- Prompt (ghi các prompt đã dùng):
  - **G1 (`g1_01.png` – `g1_05.png` — Trẻ em xuất hiện từ sau xe buýt đang đỗ):**
    `realistic dashcam photo from inside a car, Vietnamese residential street in daytime, a school child stepping out from behind a parked city bus, natural lighting, 16:9`
  - **G2 (`g2_01.png` – `g2_05.png` — Đêm mưa, người băng qua đường):**
    `realistic dashcam photo from inside a car, Hanoi street at night in heavy rain, visible falling rain streaks, pedestrian with umbrella crossing road, bus and cars with headlights, wet asphalt reflections, 16:9`
  - **G3 (`g3_01.png` – `g3_05.png` — Ngõ hẹp ban ngày, nhiều người và xe đỗ):**
    `realistic dashcam photo from inside a car, narrow Vietnamese residential alley in daytime, parked cars on the side, several people walking ahead, tube houses and overhead wires, 16:9`
  - **G4 (`g4_01.png` – `g4_02.png` ngược sáng; `g4_03.png` – `g4_05.png` sương mù — Sương mù hoặc ngược sáng):**
    - Ngược sáng: `realistic dashcam photo from inside a car, Vietnamese city road facing harsh low blinding sunset glare, strong backlight, silhouetted bus and cars ahead, pedestrian on roadside, 16:9`
    - Sương mù: `realistic dashcam photo from inside a car, Vietnamese road in dense white morning fog, low visibility, a bus and cars ahead with glowing headlights, a pedestrian on the roadside, 16:9`
  - **G5 (`g5_01.png` – `g5_05.png` — Giờ tan tầm đông đúc):**
    `realistic dashcam photo from inside a car, crowded Vietnamese city street at late afternoon rush hour, city bus, cars in slow traffic, pedestrians crossing and motorbike riders, 16:9`
- Số ảnh sinh ra: 25            Số ảnh giữ lại: 25 (5 ảnh/nhóm × 5 nhóm G1–G5; không có ảnh biến dạng nặng phải loại).
- Lỗi thường gặp ở ảnh AI:
  - **Chữ nhỏ, bảng hiệu và biển số bị méo hoặc lặp chữ:** Bảng LED tuyến trên xe buýt, biển số xe và chữ nhỏ trên biển quảng cáo thường bị nhòe hoặc ghép sai tiếng Việt (ví dụ bảng hiệu *"TẠP HÓA TẠP HÓA"* ở `g1_05.png`, *"SỬA HÓA XE"* ở `g5_04.png`, *"CÀ PHÊ Ê NARE"* ở `g5_05.png`).
  - **Timestamp camera hành trình (dashcam overlay) bị nhân đôi hoặc vô nghĩa:** Một số ảnh xuất hiện dòng ngày giờ `REC` ở cả góc trên phải lẫn góc dưới phải (`g1_01.png`, `g1_05.png`), hoặc chuỗi thông số camera vô nghĩa (`Camera: 13987 mtn3 3000` ở `g3_02.png`, `2 sp/se` ở `g4_04.png`), đôi khi còn kèm biểu tượng watermark `AI` / ngôi sao nhỏ ở góc dưới phải (`g1_05.png`, `g2_05.png`).
  - **Lặp motif nhân vật và bối cảnh trong cùng một nhóm:** Cả 5 ảnh G1 đều sinh trẻ em mặc đồng phục áo trắng + khăn quàng đỏ đứng sát sau xe buýt; cả 3 ảnh sương mù G4 (`g4_03`–`g4_05`) đều có một người đội nón lá đi sát lề phải; các biển hiệu *Tạp hóa, Cơm bình dân, Phở, Cà phê, Sửa xe* lặp lại dày đặc.
  - **Chi tiết ở xa trong cảnh đông đúc bị nhòe/hòa nhẹ:** Ở nhóm G5 (giờ tan tầm) và nền xa của G2, G3, các xe máy và người đi bộ ở khoảng cách xa đôi chỗ bị hòa nét hoặc thiếu sắc nét tay chân/mũ bảo hiểm.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Ảnh AI hơn CARLA ở điểm:**
    - **Độ chân thực hình ảnh và ánh sáng/thời tiết vượt trội:** Mưa rơi có vệt hạt mưa rõ cùng cần gạt nước trên kính lái (G2), sương mù dày và nắng ngược sáng chói lóa (G4) tự nhiên hơn nhiều so với lô CARLA (vốn gần như không thấy hạt mưa rơi và hay lộ lỗi ô vuông tiling trên mặt đường ẩm).
    - **Sát bối cảnh đường phố Việt Nam:** Thể hiện đúng kiến trúc nhà ống, ngõ hẹp, dây điện, bảng hiệu tiếng Việt, xe buýt Việt Nam và giao thông hỗn hợp đông xe máy giờ tan tầm — điều bản đồ Town03 kiểu Âu–Mỹ của CARLA hoàn toàn không có.
    - **Bố cục giao thông hợp lý, đa dạng nhân vật và không lỗi xuyên vật thể:** Xe buýt đỗ/chạy đúng làn đường, người đi bộ đa dạng (trẻ em, người cầm ô/áo mưa, người đội nón lá, người đi xe máy), không bị các lỗi vật lý phi lý như xe buýt chắn ngang 90° xuyên cây/cột/tường hay lặp đúng 1 model nhân vật kaki nâu 30/30 ảnh như CARLA.
  - **Ảnh AI kém CARLA ở điểm:**
    - **Không có nhãn tự động (ground truth):** CARLA sinh sẵn miễn phí và chính xác đến từng pixel cả bounding box 2D, instance/semantic segmentation mask và tỉ lệ `visibility`; còn ảnh AI phải **gán nhãn thủ công** tốn công (đặc biệt rất dễ sót đối tượng ở nhóm G5 đông đúc) và không có mask/depth/LiDAR.
    - **Khó kiểm soát chính xác tham số vật lý và kịch bản chuỗi thời gian:** Không đặt chính xác được tọa độ mét, góc camera (FOV, pitch, chiều cao), tốc độ hay chuỗi frame liên tiếp theo thời gian như trong mô phỏng CARLA; đôi khi vẫn xuất hiện artifact chữ sai chính tả, watermark AI hoặc timestamp giả.
