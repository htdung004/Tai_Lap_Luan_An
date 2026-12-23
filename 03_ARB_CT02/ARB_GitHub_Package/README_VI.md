# Gói tái lập Adaptive Risk Budgeting

Notebook nên chạy là:

`notebooks/ARB_Canonical_PB37_V01.ipynb`

Giao thức canonical:

- split seed 42;
- năm model seed: 11, 22, 33, 42, 55;
- chỉ tuning trên validation;
- test không dùng để chọn tham số;
- không bật latency cap;
- run ID `20260719_070721`.

Kết quả ARB: recall 0,964070 ± 0,000690 và inference ratio
0,599619 ± 0,000175.

Thư mục `legacy` chỉ giữ notebook hội nghị cũ để truy vết, không dùng làm
notebook tái lập chính.
