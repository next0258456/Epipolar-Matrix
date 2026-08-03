# Pure RGB Geometry Reconstruction

## 1. Khung Lý Thuyết (Theoretical Framework)

Dự án này tập trung vào việc giải quyết một trong những thách thức cốt lõi nhất của Thị giác Máy tính (Computer Vision): Tái tạo lại toàn bộ cấu trúc hình học (Geometry) của một không gian đô thị phức tạp chỉ từ dữ liệu ảnh màu RGB 2D, mà hoàn toàn không cần đến sự hỗ trợ của các cảm biến chuyên dụng đo chiều sâu như LiDAR hay Radar.

Bằng cách sử dụng lý thuyết **Ray Casting (Phóng tia)**, hệ thống mô phỏng lại nguyên lý thị giác để bóc tách khối không gian 3D, từ đó tính toán chính xác độ sâu (Depth) của từng tòa nhà, mái tôn, hay thậm chí là các chi tiết nhỏ như cột ăng-ten từ nhiều góc nhìn khác nhau. 

Việc chuyển hóa hoàn toàn dữ liệu ảnh 2D thành một thế giới 3D liền mạch là nền tảng để hệ thống có thể kết xuất ra những góc nhìn hoàn toàn mới (Novel Views) chưa từng tồn tại trên thực tế.

---

## 2. Thách Thức của Dữ Liệu Hạn Chế (The 2-Camera Limitation)

Khi giới hạn dữ liệu đầu vào chỉ với 2 góc nhìn (Cameras), không gian bị thiếu hụt thông tin hình học trầm trọng do giới hạn vật lý của góc chiếu.

![Góc nhìn kết hợp từ 2 Camera](assets/media__1785730172239.jpg)
*(Hình 1: Góc nhìn kết xuất từ 2 camera. Sự che khuất tạo ra các lỗ hổng không gian)*

![Bản đồ độ sâu từ 2 Camera](assets/media__1785730172199.jpg)
*(Hình 2: Bản đồ độ sâu tương ứng từ 2 camera. Cấu trúc hình học bị đứt gãy và nhiễu bề mặt)*

Hiện tượng che khuất (Occlusion) xảy ra khi các tia chiếu không tìm được điểm giao cắt tương đồng trong không gian, dẫn đến việc không thể xác định được bề mặt vật thể. Kết quả là cấu trúc hình học bị sụp đổ ở những vùng khuất tầm nhìn, biểu hiện thành các điểm mù trên ảnh.

---

## 3. Tái Tạo Không Gian Đa Hướng (Multi-Camera Geometry Reconstruction)

Để khôi phục lại không gian chân thực nhất, thuật toán mở rộng biên độ Ray Casting để tổng hợp dữ liệu từ một mạng lưới góc nhìn diện rộng (ví dụ: 28 cameras) bao quát xung quanh mục tiêu. 

![Bản đồ độ sâu tổng hợp 28 Camera](assets/media__1785730172194.jpg)
*(Hình 3: Bản đồ độ sâu tổng hợp từ 28 camera. Khối không gian 3D được bóc tách hoàn hảo và sắc nét)*

Việc tích hợp dữ liệu không gian mật độ cao giúp các tia chiếu tự động xác thực và bù trừ điểm mù cho nhau. Thay vì nội suy mù mờ, hệ thống trích xuất được độ sâu (Depth) của từng pixel một cách chính xác. Các cấu trúc phức tạp như gờ tường, mái nhà xếp lớp, hay cột ăng-ten đều được định vị rõ ràng trong không gian ba chiều, bất chấp sự sai lệch do nhiễu loạn quang học.

![Góc nhìn tổng hợp 28 Camera](assets/media__1785730172198.jpg)
*(Hình 4: Góc nhìn hoàn thiện kết xuất từ 28 camera)*

**Tổng kết:** Phương pháp tiếp cận dựa trên Khung Lý Thuyết Ray Casting này minh chứng cho khả năng dựng lại toàn bộ bản chất vật lý và hình học của thực tế chỉ bằng một cụm ảnh RGB. Hệ thống mang lại những góc nhìn ảo (Novel Views) với chất lượng quang học hoàn mỹ, không tồn tại đứt gãy không gian.
