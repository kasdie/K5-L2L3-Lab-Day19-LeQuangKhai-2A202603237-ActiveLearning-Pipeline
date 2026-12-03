# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt`; cấu hình chuẩn: 50 epoch, imgsz=640, freeze=23.
- **Số ảnh test và số box theo từng lớp**: 30 ảnh, 82 `car`, 8 `truck`, 13 `pedestrian` (103 box). Chốt tại commit `716b131`, trước baseline/train.
- **Cách chọn 20 ảnh vòng 0 và lý do**: dùng `al.py init --seed 42`, chọn luân phiên từ 7 đoạn ghi, giữ khoảng cách ít nhất 3 giây trong cùng đoạn để giảm trùng lặp và có nhiều bối cảnh. R01/R02/R03/R07/R08/R09 mỗi đoạn 3 ảnh, R10 có 2 ảnh. Sau khi duyệt có 33 car, 7 truck, 5 pedestrian.
- **Quy trình nhãn**: AI tạo nháp theo sự cho phép của Coach do người học xác nhận; người học kiểm tra, sửa và duyệt. Theo yêu cầu của người học, đã bỏ hai box người trong cabin ở `d19_037.jpg` và `d19_070.jpg` trước khi chốt test, đúng guideline. Quy ước ngoài guideline: cần người học xác nhận nếu có.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.673 | 0.802 | 0.748 | 0.774 | 0.838 | 0.426 | 0.755 |
| round0 | 20 | 0.723 | 0.837 | 0.796 | 0.816 | 0.913 | 0.503 | 0.753 |
| round1 | 35 | 0.711 | 0.824 | 0.816 | 0.820 | 0.918 | 0.395 | 0.821 |


AP50 dùng IoU=0,50; precision/recall/F1 trong bảng dùng confidence từ 0,25. Đây là kết quả tạm thời đến vòng 1; vòng 2 chưa train.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu |
|---|---:|---|---|
| round1 | 15 / 15 | 43 / 16 / 1 / 3 / 11 | d19_051.jpg: uncertainty 0,9661; rơ-moóc che xe kéo, xe ở xa và vùng bóng râm là giả thuyết gây phân vân |
| round2 | 0 / 15 | N/A: đang chờ duyệt | N/A: chưa đối chiếu |

## 4. Phân tích

- Sau vòng 0, mAP50 tăng từ 0,673 lên 0,723 (khoảng 5,0 điểm phần trăm). AP50 car tăng 0,838 → 0,913; truck tăng 0,426 → 0,503; pedestrian giảm nhẹ 0,755 → 0,753. Truck tăng nhiều nhất theo AP50 nhưng vẫn là lớp có AP50 thấp nhất. Chỉ có 7 box truck và 5 box pedestrian ở tập train vòng 0, nên một giả thuyết là ví dụ chưa đủ đa dạng; chưa thể kết luận nguyên nhân chỉ từ một lần chạy.
- AP50 truck tăng nhưng recall ở confidence 0,25 giảm từ 0,750 xuống 0,625. AP50 tích hợp trên nhiều ngưỡng confidence, vì vậy không đồng nghĩa mọi chỉ số ở một ngưỡng đều tăng.
- Ví dụ bỏ sót ở round0: `d19_084.jpg`, người bên phải xe buýt có nhãn test tại (387,137)–(399,164) nhưng không có dự đoán pedestrian khớp IoU≥0,5 ở confidence≥0,25. Giả thuyết: người nhỏ và bị che khiến model khó phát hiện.
- Ví dụ nhận nhầm ở round0: cùng ảnh `d19_084.jpg`, model dự đoán `truck` confidence 0,2999 tại (245,73)–(422,192), trên xe buýt mà guideline yêu cầu bỏ. Giả thuyết: hình dạng xe lớn tương tự truck trong dữ liệu huấn luyện ban đầu.
- Vòng 0 dùng lựa chọn theo seed và trải đều đoạn ghi; vòng 1 dùng độ bất định do model tính, cùng bộ lọc khoảng cách thời gian và độ giống ảnh. Ở vòng 1, người học đã thêm 3 box và xóa 11 box so với gợi ý, cho thấy vẫn cần kiểm tra vật sót và box thừa. Ảnh d19_051.jpg có rơ-moóc ngay trước xe ghi hình, che xe kéo, là trường hợp khó hơn lựa chọn thuần ngẫu nhiên. Nhận xét này là phân tích của trợ lý, cần người học xác nhận.

- Sau vòng 1, mAP50 giảm 0,723 → 0,711 (khoảng 1,2 điểm phần trăm), vẫn cao hơn baseline 0,673. AP50 car tăng nhẹ 0,913 → 0,918; pedestrian tăng 0,753 → 0,821; truck giảm 0,503 → 0,395 và thấp hơn baseline 0,426. Đây là bằng chứng active learning không bảo đảm mọi lớp hay mAP đều tăng ở mỗi vòng. Chỉ có 8 box truck trong test; độ khó mẫu mới, nhãn và biến thiên huấn luyện đều có thể góp phần, chưa đủ dữ liệu để kết luận nguyên nhân. Recall tổng tăng 0,796 → 0,816 trong khi precision giảm 0,837 → 0,824.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi và số box giữa các lớp không cân bằng (82/8/13). Một vài lỗi có thể làm thay đổi mạnh điểm lớp ít mẫu; kết quả không đại diện mọi tình huống giao thông. Không dùng điểm test để chọn cấu hình hoặc sửa nhãn sau khi đã đo.
- Chạy cục bộ trên Apple M5/MPS, Ultralytics 8.4.215, PyTorch 2.15.0; giữ seed=19 và cấu hình chuẩn. PyTorch cảnh báo một phép toán MPS chưa có triển khai deterministic, nên không đảm bảo tái lập chính xác từng bit dù bật deterministic.
- Hiện hoàn tất vòng 1, tạm chờ người học duyệt 15 ảnh vòng 2; chưa phải bài đầy đủ đến vòng 2. Nếu có thêm thời gian, ưu tiên soát nhãn vòng 2, train lại từ cùng weight COCO trên dữ liệu tích lũy, so sánh trên test đã chốt.
- Phần phân tích trên được trợ lý tổng hợp từ số liệu thực tế; người học cần đọc, xác nhận và bổ sung nhận xét cá nhân trước khi nộp.
