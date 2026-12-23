# Bàn giao Scientific Strengthening — S02-A0 / S03-B1 / S04-C1–C3 V1.0

NCS phê duyệt S01 có bảo lưu và thiết kế hữu hạn S02/S03/S04 V1.0. Thực hiện A0, chưa chạy A1, chuẩn bị mã cho NCS tự chạy Colab. Không huấn luyện lại, không mở rộng, không sửa luận án, SD-A giữ nguyên, không tạo CS15, không mở lại AEP.

## Chạy
1. Tải runtime ZIP và hai notebook. Giữ ZIP nguyên trạng; không giải nén rồi nén lại.
2. Mở từng notebook trên Colab (CPU), chạy 3 ô theo thứ tự. Upload runtime ZIP ở ô 1. Có thể đặt ZIP_ON_DRIVE nếu đã mount Drive.
3. Ô 2 kiểm hash toàn bộ tệp và mã, chưa chạy. Ô 3 thực thi phạm vi được duyệt. Tải ZIP kết quả tự động; nếu tải không thành công, mở thanh Files Colab, chọn /content/strengthening_results/<run_id>.zip. Đặt OUTPUT_PARENT trên Drive nếu cần lưu ngoài máy tạm.
4. Gửi hai ZIP kết quả để kiểm toán. Không tự đổi điều kiện gate nếu STOP/PARTIAL_STOP. Không chạy A1.

Runtime ZIP SHA-256: `02f6e1cfa12d237fd8e63869ad9b882c27b4c82fc0ed4cb9156223b2251dc714`
Input manifest SHA-256: `6f0090c59b8a00a050cb22748210839af7c7406d9b2983d69018a8ad18d4a0f2`

## Kiểm soát
- S03: 5 policy x 3 budget, 99 lô 10000 + 1 lô 9000. Exact rational quota/cap; ngưỡng nguyên từ log; kiểm hash, ID/label/split, membership, quota, bank, count. F/TB lệch TP/FP vì tie mới có thể xảy ra; ghi từng lô, không nhận là tái lập bài báo. Nếu count/threshold/bank gate fail thì dừng. Global offline, khác actual cost được ghi. Không sử dụng nhãn trong policy.
- S04: 14 nhóm x 5 K; C1 baseline phải khớp cả set/rank và metric (1e-10) trước C2 của nhóm; các group fail không chạy đối chứng mới. Pareto exact, tie ID như PATCH V2. C2 Joint-Pareto và Equal-weight additive chỉ khi C/r đã chuẩn hóa [0,1] theo hồ sơ và range; không fit scaling. C3 dùng C gốc, ACR/BRR, attack-only và mixed relations, T_min/G. Không loại kết quả bất lợi. Mọi C1 không khớp lưu để chẩn đoán, không tính kết luận từ nhóm fail.
- Baseline gate là kiểm tra kỹ thuật, không phải yêu cầu IG thắng. Không kết luận thiệt hại thực tế, không nhân quả, không thống kê suy luận đa seed.
- Input raw đã hash so inventory S01, 9/9 input PATCH khớp manifest; tệp nguồn giữ nguyên. Chỉ kiểm cú pháp, cấu trúc notebook, CRC và SHA tại bàn giao; chưa chạy selector trên dữ liệu thật, chưa kiểm tính tương thích thực tế với runtime Colab và chưa biết gate có đạt. Tolerance dominance nguồn chưa xác minh từ notebook gốc, cố định exact theo hợp đồng đã duyệt, mismatch dừng.
- A0 là tổng hợp từ CSV V02, không phải reranking. Tệp báo cáo và CSV mô tả đi riêng.
