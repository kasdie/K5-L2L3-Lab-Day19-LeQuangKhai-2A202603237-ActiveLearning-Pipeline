# Tiếp tục bài lab

Đã chốt test tại commit 716b131, nhập đủ 20 ảnh vòng 0, train đủ 50 epoch trên Apple M5/MPS và kiểm tra ZIP kết quả. Baseline mAP50=0,673; round0=0,723. Model cuối hiện là bản sao vòng 0, sẽ thay bằng vòng cuối sau khi hoàn thành các vòng tiếp theo.

## Bạn cần làm

1. Mở `out/label/round1.html` trong Chrome.
2. Rà đủ 15 ảnh: ẩn box tìm vật sót; sửa lớp, cạnh box; bỏ xe buýt, người trong cabin, xe máy và box dưới 16 px. Ảnh có 0 box vẫn cần kiểm tra.
3. Đánh dấu Đã duyệt từng ảnh, bấm Tải XML, lưu `round1.xml` trong Downloads và báo Codex.

Codex sẽ import nhãn, tạo thống kê chỉnh sửa, commit/push, train vòng 1 rồi chuẩn bị trang duyệt vòng 2. Không cần chạy Colab ở thời điểm này. Không sửa bộ test đã chốt.

Bài chưa hoàn thành đến vòng 2. `REPORT.md` là báo cáo tiến độ có số liệu thật; còn cần nhận xét cá nhân của người học. Tên repo hiện tại khác mẫu trong SUBMISSION.md; kiểm tra yêu cầu Coach trước khi nộp LMS.
