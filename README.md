# Hồ sơ tái lập luận án

Luận án: Cải thiện an toàn thông tin dựa vào các phương pháp học máy tiên tiến
Nghiên cứu sinh: Hà Thanh Dũng
Cập nhật: 23/12/2026

## Cây thư mục

```
Tai_Lap_Luan_An/
├── README.md
├── 01_TAN_IDS_CT01/
│   └── 01_Ket_qua_32_cau_hinh_Bang_A1_A2/
├── 02_RiskGate_IDS_CT03/
│   ├── 01_Ket_qua_chinh_Bang_3.4_3.8_3.11_3.12_3.13_C1/
│   ├── 02_BudgetBank_va_Spark_Bang_3.5_Hinh_3.4/
│   ├── 03_Hieu_chinh_theo_thoi_gian_Muc_3.9.2/
│   └── 04_ToN_IoT_Muc_3.7.4_3.9.2/
├── 03_ARB_CT02/
│   ├── ARB_GitHub_Package/
│   └── Canonical_run_20260719_070721_Bang_B1/
└── 04_Bo_sung_ngoai_bai_bao/
    ├── 01_TAN_Doi_chung_nhan_dich_Bang_A3/
    ├── 02_TAN_Truy_nguyen_S13_Muc_2.3.3/
    ├── 03_RiskGate_lambda_va_kich_thuoc_lo_Bang_3.6_3.7_C2/
    ├── 04_RiskGate_Thoi_gian_suy_luan_Bang_3.9_3.10/
    ├── 05_RiskGate_Thanh_phan_BudgetBank_Bang_C3/
    └── 06_RiskGate_Vi_tri_cum_tan_cong_Bang_C4/
```

## Mã và kết quả của từng bảng

| Bảng, hình, mục | Notebook | Tệp kết quả | Thư mục |
|---|---|---|---|
| Bảng 2.3–2.7, A.1, A.2 | TAN-IDS_Last.ipynb | table_all_scenarios_S1_S32.csv và bốn bảng theo kịch bản | 01/01 |
| Bảng 3.4 | RiskGate-IDS.ipynb | paper_ready_main_cross_dataset_comparison.csv | 02/01 |
| Bảng 3.8 | RiskGate-IDS.ipynb | table7_end_to_end_stage2_xgboost_mlp_cicids2018.csv | 02/01 |
| Bảng 3.11, nhóm đối chứng tại đích và RiskGate | RiskGate-IDS.ipynb | table9_additional_baseline_comparison.csv | 02/01 |
| Bảng 3.11, ba dòng đối chứng chuyển miền | RiskGate-IDS_V03_temporal_high_budget.ipynb | transfer_oriented_baselines_summary_no_port.csv | 02/01 |
| Bảng 3.12 | RiskGate-IDS.ipynb | table10_risk_evidence_ablation.csv | 02/01 |
| Bảng 3.13, C.1 | RiskGate-IDS.ipynb | table11_statistical_summary_ci.csv, table12_wilcoxon_tests.csv | 02/01 |
| Bảng 3.5, Hình 3.4 | RiskGate-IDS.ipynb | paper_ready_fixed_vs_adaptive_microbatch_CICIDS2018_1m.csv và các tệp spark | 02/02 |
| Mục 3.9.2, hiệu chỉnh theo thời gian | RiskGate-IDS_V05_min_attack_feedback.ipynb | table_min_attack_feedback_temporal_paper_ready.csv | 02/03 |
| Mục 3.7.4, 3.9.2, ToN-IoT | RiskGate-IDS.ipynb | các tệp ToN_IoT | 02/04 |
| Bảng B.1, Mục 3.3 | ARB_Canonical_PB37_V01.ipynb | aggregate_mean_sd.csv, all_seed_batch_logs.csv | 03 |
| Bảng A.3 | TAN_IDS_LabelBudget_FTvsTO_XGB_Seed42_V2.ipynb | summary.csv | 04/01 |
| Mục 2.3.3, cấu hình S13 | TAN_IDS_S13_Phase1 đến Phase4 | kết quả lưu trong notebook | 04/02 |
| Bảng 3.6 | RiskGate_BudgetBank_lambda_va_kich_thuoc_lo.ipynb | budgetbank_lambda_multiseed_summary.csv, budgetbank_lambda_multiseed_raw.csv | 04/03 |
| Bảng 3.7, C.2 | RiskGate_BudgetBank_lambda_va_kich_thuoc_lo.ipynb | budgetbank_vs_fixed_robustness_final.csv, budgetbank_vs_fixed_150_paired_runs.csv | 04/03 |
| Bảng 3.9, 3.10 | RiskGate_PB34_Runtime_Benchmark_V04_Automatic.ipynb | PB34_thesis_ready_summary.csv, PB34_stability_summary.csv | 04/04 |
| Bảng C.3 | S03_B1_V1.0.ipynb, S03_S04_Runtime_V1.0.zip | S03_B1_20261205T093206_112302Z.zip | 04/05 |
| Bảng C.4 | RG-EXP01_BudgetBank_Temporal_Burst_Sensitivity.ipynb | summary.csv, raw_runs.csv | 04/06 |

Thư mục 01–03 là mã và kết quả gắn với ba bài báo. Thư mục 04 là thực nghiệm bổ sung, không có trong bài báo.

RiskGate_IDS_MultiSeed_BudgetBank.ipynb trong thư mục 04/03 là mã tham khảo về BudgetBank qua nhiều hạt giống, không phải nơi lưu kết quả của Bảng 3.6.

## Thông tin lượt chạy

### TAN-IDS

- Lượt chính: 20251221_091036, hạt giống 42.
- Notebook: TAN-IDS(Last).ipynb, 79 ô, SHA-256 a51a4cdd4e6eac1d7321f1bf76e0991f8beb26da4506942425a69210e36b18dd.
- Mốc chạy lưu trong notebook ngày 21/12/2025: FlowTransformer-lite 16:14–19:03, MLP 19:03–19:58, XGBoost 20:56–21:01.
- Ô Random Forest được chạy lại ngày 24/12/2025 nên không còn hiển thị kết quả của lượt chính. Kết quả Random Forest của lượt chính nằm trong các tệp CSV.

### RiskGate-IDS

- Mười hạt giống hiệu chỉnh: 11, 22, 33, 42, 55, 66, 77, 88, 99, 123.
- Bảng C.3 dùng hạt giống 42.
- Độ lệch chuẩn ở Bảng 3.7 là độ lệch chuẩn mẫu, tính từ mười hạt giống trong budgetbank_vs_fixed_150_paired_runs.csv.

### ARB

- Tệp cần chạy: notebooks/ARB_Canonical_PB37_V01.ipynb trong thư mục ARB_GitHub_Package.
- Lượt chạy: 20260719_070721. Hạt giống phân chia: 42. Hạt giống mô hình: 11, 22, 33, 42, 55.
- Tham số chọn trên tập xác thực.
- Kết quả ARB: recall 0,964070 ± 0,000690; Macro-F1 0,912618 ± 0,000170; tỷ lệ suy luận 0,599619 ± 0,000175.
- Lượt này dùng cấu hình riêng và là kiểm chứng bổ sung. Số liệu công bố của [CT02] trích theo bài báo.

## Dữ liệu đầu vào (không chép vì dung lượng lớn)

- TAN-IDS: UNSW-NB15 và NF-CSE-CIC-IDS2018.
- RiskGate-IDS: NF-UNSW-NB15-v3, NF-CICIDS2018-v3, NF-ToN-IoT-v3, tài liệu [94].
- ARB: UNSW-NB15, tài liệu [50]. Mã băm SHA-256 nằm trong DATA.md của gói ARB.

Đường dẫn trong các notebook bắt đầu bằng ./data_root. Đặt dữ liệu vào thư mục data_root theo cấu trúc con ghi trong notebook trước khi chạy.

## Ghi chú về bản công bố

- Đường dẫn lưu trữ, liên kết và thông tin tài khoản của tác giả đã được thay. Số liệu không đổi.
- BANG_THAY_DOI.csv ghi SHA-256 của từng tệp trước và sau khi thay. SHA-256 của notebook TAN-IDS nêu ở trên là của tệp gốc.
- Giấy phép: MIT, xem tệp LICENSE. Các bộ dữ liệu theo điều khoản của nơi cung cấp.
