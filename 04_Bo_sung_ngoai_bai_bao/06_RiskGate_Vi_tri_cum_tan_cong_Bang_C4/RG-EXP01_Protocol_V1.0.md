# RG-EXP01 — BudgetBank Temporal Burst Sensitivity (v1.0)

## 1. Mục tiêu và căn cứ
Trả lời nhận xét của TS. Nguyễn Đại Thọ, trang 4, mục 7: phát lại cùng cụm lưu lượng cần kiểm tra sâu ở đầu và ở vị trí muộn hơn; giữ nguyên mô hình và hạn mức; so sánh Fixed per-batch Top-B; báo cáo số lượt kiểm tra thực tế và tỷ lệ luồng tấn công được chọn. Đây là stress test phản thực tế về thứ tự các khối, không phải một dòng lưu lượng tự nhiên mới và không phải phương pháp IDS mới.

RQ: Khi di chuyển cùng một cụm tấn công, BudgetBank có thay đổi khả năng đưa các luồng tấn công trong cụm vào Stage-2, khả năng chọn tấn công toàn stream và mức sử dụng ngân sách hay không? Giải thích bằng số dư ngay trước cụm, giới hạn cục bộ và số ứng viên. Không giả định trước hướng kết quả.

## 2. Dữ liệu và kiểm soát
- NF-UNSW-NB15-v3 → NF-CICIDS2018-v3; sử dụng file điểm Tiny-Gate đã lưu `target_scores_cross_tiny_gate_no_port_UNSW_to_CICIDS2018_1m.csv.gz`. File hiện kiểm tra có 1.000.000 hàng (330.960 attack), `y_true`, `p_attack`, hai cột dự đoán cũ; chỉ dùng hai cột đầu. SHA-256: `6f2fdda361a86e2fd2b5b0ff6745ddeb326048c22952c7a37c782accbde4e7fd`.
- Notebook RiskGate hiện có cho thấy raw target được lấy 1 triệu dòng đầu theo thứ tự tệp, sắp xếp theo `FLOW_START_MILLISECONDS`, sau đó xuất điểm theo thứ tự đó. CSV không chứa timestamp hoặc ID dòng nên không tự chứng minh được thứ tự thời gian hay ánh xạ điểm đến flow. Notebook mới giữ thứ tự hàng hiện có; có tùy chọn đối chiếu nhãn raw sau cùng quy trình sắp xếp, nhưng đối chiếu nhãn không xác minh độc lập đầy đủ ánh xạ điểm-flow. Nếu không xác minh được, chỉ gọi là block-order replay trên file điểm lưu.
- 10 seed [11,22,33,42,55,66,77,88,99,123]; stratified calibration 0,1% (1.000 flow), tách khỏi eval (999.000 flow, 330.629 attack). Sắp xếp lại chỉ số eval tăng dần. XGB risk-only ranker 80 cây, depth 2, learning rate 0,05, subsample/colsample 0,90, hist, random_state=seed. Tái tạo bảy risk features đúng notebook trước đây. Huấn luyện ranker một lần mỗi seed; Tiny-Gate không huấn luyện lại. Threshold tau = quantile(r_calib,1-rho), không điều chỉnh theo scenario hoặc nhãn eval.
- rho ∈ {0,10;0,20;0,30}; lambda=2,5; batch 10.000; bank khởi tạo bằng 0; 99 batch đầy và một batch cuối 9.000. Fixed dùng ceil(rho*N_t), BudgetBank dùng candidate risk >= tau, local cap floor(min(1,lambda*rho)*N_t), ngân sách tích lũy không âm. Stable mergesort cho tie. Không vay ngân sách, không thay đổi chính sách.

## 3. Tạo kịch bản (chốt trước khi chạy toàn bộ)
Mỗi seed: từ 99 batch đầy của eval gốc, chọn 3 batch liên tiếp (30.000 flow) có tổng số attack lớn nhất; nếu hòa, lấy vị trí sớm nhất. Đây là một cụm stress do nhà nghiên cứu chọn từ nhãn ground truth offline, không phải phát hiện burst online; nhãn eval chỉ dùng xây dựng kịch bản và đo kết quả, không cấp cho selector/ranker/threshold. Chọn một lần mỗi seed, độc lập rho và policy. Vì các calibration subset khác nhau, cụm có thể khác nhẹ giữa seed; không xem 10 seed là 10 môi trường độc lập.

- Original: thứ tự gốc, có cùng cụm được đánh dấu.
- Early: đưa nguyên khối 3 batch lên trước mọi batch đầy khác.
- Middle: chèn khối sau 48/96 batch đầy còn lại.
- Late: đưa khối xuống sau 96 batch đầy còn lại, trước batch cuối 9.000 flow.

Giữ nguyên tập flow, điểm, nhãn, thành phần từng batch, thứ tự nội bộ và thứ tự tương đối của mọi batch nền. Không thay đổi prevalence, không resampling, không đảo lẻ từng flow, không tạo timestamp giả. Lưu replay_order.csv để kiểm toán. Không điều chỉnh độ dài cụm dựa trên kết quả; không diễn giải late là chắc chắn có nhiều credits hơn early.

## 4. Đánh giá
2 policy × 4 scenario × 3 budget × 10 seed = 240 lượt replay, dùng chung 10 ranker. Các so sánh ghép cặp cùng seed/rho/scenario hoặc cùng seed/rho/policy. Chỉ số chính: burst recall = số attack được chọn trong cụm / tổng attack của cụm; global capture recall = attack được chọn / tổng attack eval; actual selected, utilization = selected/(rho*N). Chỉ số phụ: background recall, precision of selection, benign selection rate, final bank, bank trước/sau cụm, per-batch candidate count/cap/selected. Đây là chỉ số chọn flow trước Stage-2, không phải chất lượng cảnh báo sau Stage-2. Oracle global upper bound min(1,rho*N/A); actual-count upper bound min(1,selected/A). Không đánh đồng ngân sách danh nghĩa với số flow thực dùng.

Kiểm tra bắt buộc: đủ 999.000 flow mỗi replay; không trùng/mất batch; không chồng calibration/eval; threshold giữ nguyên; không vượt credit tích lũy/cap; Fixed phải bất biến chính xác về tổng và burst selected/captured qua hoán vị batch; Original tại rho=.30 phải khớp recall bài báo trong dung sai tuyệt đối 1e-4 (BudgetBank .904788, Fixed .549752). Tùy chọn kiểm tra từng seed với CSV 150-run trước đó. Nếu mismatch, dừng xuất kết luận và điều tra version/order/tie. Dung sai tái lập không phải kiểm định tương đương thống kê.

## 5. Tổng hợp và cách diễn giải
Báo cáo mean ± SD, min/max qua 10 seed; delta BB−Fixed tại mỗi scenario và delta Middle−Early/Late−Early của BB theo seed. Không thực hiện kiểm định giả định IID của các mạng khác nhau; 10 seed chia cùng một cohort. Trình bày trace seed 42 cố định từ trước. Global recall có thể gần như không đổi vì cơ chế bù bằng các attack nền và vì oracle bound; phải xem burst recall đồng thời với background recall. Số dư có thể đã cạn trước late burst. Không kết luận ưu thế phổ quát hay causal generalization ngoài phép hoán vị đã thử.

## 6. Sản phẩm
Notebook standalone chạy CPU Colab; kết quả lưu vào thư mục mới dưới RG-EXP01, có timestamp UTC. Xuất raw_runs.csv, batch_trace.csv, replay_order.csv, summary.csv, paired_policy_deltas.csv, paired_position_deltas.csv, baseline_check.csv, calibration_indices.npz, run_manifest.json, các biểu đồ PNG, SHA256SUMS.txt. Giữ nguyên dữ liệu và kết quả cũ. Cấu hình kiểm thử seed 42 đã chạy được trên bản score hiện có; toàn bộ 10 seed dành cho người dùng chạy Colab. Không coi kiểm thử một seed là kết quả chính thức.
