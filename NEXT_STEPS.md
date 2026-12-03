# Tiếp tục bài lab

Đã chốt test tại commit 716b131. Hoàn tất baseline và round0/round1, mỗi vòng train 50 epoch trên Apple M5/MPS từ yolo26n.pt. mAP50 lần lượt: 0,673 / 0,723 / 0,711. Model cuối hiện là bản sao round1, sẽ thay bằng round2 sau khi hoàn tất.

## Bạn cần làm

1. Mở `out/label/round2.html` trong Chrome.
2. Rà 15 ảnh, sửa lớp/cạnh box, thêm vật sót, bỏ box thừa và đối tượng không thuộc guideline. Không gán người trong cabin; chỉ giữ vật cao ít nhất 16 px.
3. Đánh dấu Đã duyệt từng ảnh, bấm Tải XML và lưu `round2.xml` vào Downloads. Báo Codex khi đã tải.

Codex sẽ import, ghi thống kê chỉnh sửa, commit/push, train round2, tổng hợp báo cáo và chạy kiểm tra bài đầy đủ. Không sửa bộ test đã chốt. Người học cần xác nhận nhận xét cá nhân trong REPORT.md và nộp URL repo lên LMS.
