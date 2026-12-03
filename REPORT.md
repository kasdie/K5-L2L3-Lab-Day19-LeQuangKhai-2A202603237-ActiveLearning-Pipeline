# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (COCO), giữ cùng một tệp cho mọi vòng. Mỗi vòng train lại từ weight này trên nhãn tích lũy; không tiếp tục từ weight vòng trước. Cấu hình chuẩn: 50 epoch, imgsz=640, batch=8, freeze=23, AdamW, seed=19.
- **Test:** 30 ảnh từ R04/R05/R06; 82 box `car`, 8 `truck`, 13 `pedestrian` (103 box). Chốt tại commit `716b131` trước baseline/train; SHA-256 `4608faff40d0621a9270ad8abf755bc02ac48798bf0b280e9b65d0b5c5ca9639`. Nhãn test được giữ nguyên sau khi đo.
- **Chọn 20 ảnh vòng 0:** dùng `al.py init --seed 42`, chọn luân phiên từ 7 đoạn ghi và giữ khoảng cách ít nhất 3 giây trong cùng đoạn. R01/R02/R03/R07/R08/R09 mỗi đoạn 3 ảnh, R10 có 2 ảnh. Cách chọn này trải bối cảnh và giảm trùng lặp theo thời gian, không dựa trên điểm test.
- **Ảnh và box train:** round0 có 20 ảnh (33 car/7 truck/5 pedestrian); round1 thêm 15 ảnh (53/7/3); round2 thêm 15 ảnh (40/2/5). Tổng cộng 50 ảnh, 126 car, 16 truck, 13 pedestrian (155 box).
- **Quy ước tự thêm:** N/A — không có quy ước bổ sung do người học cung cấp; áp dụng `docs/GUIDELINE.md`. Pickup thường là car; người trong cabin, xe buýt và rơ-moóc đứng riêng không gán. Chỉ gán box cao ít nhất 16 px, ôm phần nhìn thấy.
- **Hỗ trợ AI:** theo xác nhận của người học, Coach cho phép AI tạo nháp. Người học đã kiểm tra, sửa và duyệt các lô. Hai box người trong cabin ở d19_037.jpg/d19_070.jpg được trợ lý xóa theo yêu cầu trực tiếp của người học trước khi chốt test. Báo cáo được trợ lý tổng hợp từ kết quả thực tế để người học đọc lại trước khi nộp.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.673 | 0.802 | 0.748 | 0.774 | 0.838 | 0.426 | 0.755 |
| round0 | 20 | 0.723 | 0.837 | 0.796 | 0.816 | 0.913 | 0.503 | 0.753 |
| round1 | 35 | 0.711 | 0.824 | 0.816 | 0.820 | 0.918 | 0.395 | 0.821 |
| round2 | 50 | 0.758 | 0.835 | 0.835 | 0.835 | 0.915 | 0.494 | 0.864 |

AP50 dùng IoU=0,50 và xét các dự đoán từ confidence 0,001 trong phép đo của lab. Precision/recall/F1 và CSV ví dụ lỗi dùng confidence ≥0,25. Vì vậy AP50 tăng không buộc recall ở một ngưỡng cố định phải tăng. Tất cả các phase dùng cùng bộ test đã chốt và cùng phiên bản công cụ.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và giả thuyết |
|---|---:|---|---|
| round1 | 15 / 15 | 43 / 16 / 1 / 3 / 11 | d19_051.jpg: uncertainty 0,9661; rơ-moóc che xe kéo, xe nhỏ ở xa và bóng râm có thể làm model phân vân. |
| round2 | 15 / 15 | 34 / 9 / 0 / 4 / 3 | d19_129.jpg: uncertainty 0,8481; nhiều xe đỗ chồng nhau trong vùng tối, khó tách từng xe và phân lớp. |

Số liệu chỉnh sửa lấy nguyên từ `labels/round1.edits.json` và `labels/round2.edits.json`. Không còn ảnh chưa duyệt ở hai vòng. Model tính bất định gần confidence 0,5, ưu tiên ảnh khó sau khi lọc khoảng cách thời gian và độ giống ảnh. Việc thêm box ở cả hai vòng cho thấy vẫn phải rà toàn ảnh thay vì chỉ kiểm các box gợi ý.

## 4. Phân tích

- **So với baseline COCO:** model cuối round2 tăng mAP50 từ 0,673 lên 0,758, khoảng 8,5 điểm phần trăm. Precision tăng 0,802 → 0,835, recall tăng 0,748 → 0,835, F1 tăng 0,774 → 0,835.
- **Theo từng lớp:** car tăng AP50 0,838 → 0,915 (+7,7 điểm phần trăm); truck tăng 0,426 → 0,494 (+6,8); pedestrian tăng 0,755 → 0,864 (+10,9). Pedestrian cải thiện AP50 nhiều nhất so với baseline. Truck vẫn thấp nhất, precision chỉ 0,385 và recall 0,625. Giả thuyết: lớp này ít mẫu, hình dạng đa dạng và dễ nhầm với pickup/xe buýt; chưa có phép thử kiểm soát để kết luận nguyên nhân.
- **So giữa các vòng:** round1 giảm mAP50 từ 0,723 xuống 0,711 vì AP50 truck giảm 0,503 → 0,395, dù car và pedestrian tăng. Round2 phục hồi lên 0,758: truck 0,494 và pedestrian 0,864, trong khi car giảm nhẹ 0,918 → 0,915. Thêm dữ liệu qua active learning không bảo đảm mọi chỉ số tăng sau mỗi vòng.
- **Giới hạn của AP50:** pedestrian ở round2 không có FP tại confidence ≥0,25 nhưng còn FN=7/13, recall=0,462. AP50 cao không có nghĩa đã phát hiện đủ người ở ngưỡng vận hành này. Với truck, AP50 cuối cao hơn baseline nhưng recall giảm 0,750 → 0,625.
- **Ví dụ bỏ sót ở model cuối:** d19_084.jpg, người cạnh xe buýt bên phải có nhãn (387,137)–(399,164) nhưng không có dự đoán pedestrian khớp IoU≥0,5 ở confidence ≥0,25. Giả thuyết: người nhỏ, bị che và nằm trong vùng tối.
- **Ví dụ nhận nhầm ở model cuối:** d19_084.jpg, dự đoán truck confidence 0,3268 tại (250,74)–(427,186) bao xe buýt mà guideline yêu cầu bỏ. Model cũng dự đoán pickup đen là truck (0,6797), trong khi nhãn là car. Giả thuyết: ranh giới car/truck trong lab khác một số đặc điểm model học từ COCO, và 16 box truck trong tập train tích lũy còn ít. Tọa độ lấy từ `results/round2/test_predictions.csv`, làm tròn để trình bày; đối chiếu với ảnh gốc và test đã chốt.
- **Ảnh model chọn khác vòng 0:** vòng 0 trải các đoạn ghi theo seed, còn các ví dụ được model chọn có che khuất, bóng tối, nhiều vật chồng nhau hoặc dự đoán sát ngưỡng bất định. Hai ví dụ d19_051.jpg/d19_129.jpg minh họa khác biệt này, nhưng chưa đủ để khái quát mọi ảnh được chọn.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, lệch số lượng box giữa lớp (82/8/13), nên vài lỗi có thể làm biến động mạnh AP50 của truck/pedestrian. Chưa thể suy rộng kết quả cho mọi đường phố, thời tiết hoặc camera.
- Không có nhánh chọn ngẫu nhiên cùng ngân sách sau round0 và không lặp nhiều seed, nên mức cải thiện chưa chứng minh active learning tốt hơn chọn ngẫu nhiên. Nhãn do người học duyệt vẫn có thể còn sai/sót hoặc lệch biên.
- Chạy trên Apple M5/MPS, Ultralytics 8.4.215, PyTorch 2.15.0. PyTorch cảnh báo một phép toán MPS chưa có triển khai deterministic; bật seed/deterministic vẫn không bảo đảm tái lập chính xác từng bit.
- Dừng sau round2 vì đã hoàn thành hai vòng active learning bắt buộc và tổng cộng 50 ảnh train. `models/final.pt` là bản sao model round2, đúng vòng cuối đã train; không chọn weight theo điểm test. Giữ danh sách/prelabel round3 do công cụ sinh, chưa thực hiện vòng tự chọn này.
- Nếu có thêm hai giờ: ưu tiên kiểm tra tính nhất quán nhãn train cho truck/người bị che, xem các ảnh round3 rồi duyệt/train nếu thời gian cho phép; xây phép so sánh chọn ngẫu nhiên cùng ngân sách và nhiều seed trong thí nghiệm riêng. Giữ nguyên test, weight và cấu hình của bài so sánh hiện tại.
