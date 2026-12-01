# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5` qua thư viện Hugging Face `diffusers`, chạy trên GPU T4 của Google Colab ở độ phân giải `768×432`, `torch.float16`).
- Prompt (ghi các prompt đã dùng):
  - `g1`: `"dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus"`
  - `g2`: `"dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections"`
  - `g3`: `"dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime"`
  - `g4`: `"dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside"`
  - `g5`: `"dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians"`
- Số ảnh sinh ra: 25           Số ảnh giữ lại: 17
- Lỗi thường gặp ở ảnh AI: 
  - biến dạng hình học của các phương tiện, các xe bị bóp méo trong cảnh đông đúc
  - ảnh tạo ra ở cảnh buổi tối trời mưa quá nhòe và mờ, không thể nhìn thấy phương tiện
  - biến dạng vật thể người, không rõ có phải người hay không
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Ảnh AI hơn gì: Bối cảnh và chất liệu hình ảnh chân thực hơn hẳn về mặt thị giác, tái hiện được đặc trưng đường phố Việt Nam và sự đa dạng về trang phục, dáng người thay vì lặp lại một nhân vật cứng nhắc như CARLA.
  - Ảnh AI kém gì: Không có nhãn tự động chính xác tuyệt đối (2D/3D box, segmentation mask, độ sâu, mức độ che khuất `visibility`) như CARLA; không kiểm soát được chính xác vị trí, kích thước vật lý hay quy luật giao thông nên dễ sinh ra vật thể biến dạng phi thực tế.
