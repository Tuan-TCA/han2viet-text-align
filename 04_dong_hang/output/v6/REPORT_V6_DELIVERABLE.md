# Báo cáo Kết quả Thực nghiệm & Bộ Bàn Giao Cuối (`v4` $\rightarrow$ `v5` $\rightarrow$ `v6` — `CV16_PhuBienTapLuc`)

Tất cả các phiên bản dưới đây đều được đánh giá độc lập mù 100% (`Blind Independent Evaluation`) bằng cùng một script `04_dong_hang/scripts/eval/judge_real_label.py` (`gemini-3.5-flash-lite`, `temperature = 0.0`).

---

## 1. Bảng đối chiếu xuyên suốt `v4` vs `v5` vs `v6` (Independent Blind Judge)

### A. Trên toàn bộ tập dữ liệu

| Phiên bản | Cơ chế xử lý chính | Tổng dòng | Cặp hợp lệ 2 vế | `CLEAN` | `PARTIAL` | `MISMATCH` *(Lỗi)* | `USABLE` (`CLEAN + PARTIAL`) | Chuẩn $\ge 2.000$ cặp |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`v4`** | Bertalign chuẩn hóa số Hán + Re-aligner 3 pha | 1.951 | 1.923 | 1.323 (67.81%) | 497 (25.47%) | 131 (6.71%) | 1.820 (93.29%) | Chưa đạt |
| **`v5`** | **Two-Pass Moore/Hunalign Anchor + Overlap Smoothing** | 1.742 | 1.740 | 1.360 (**78.07%**) | 362 (20.78%) | **20 (1.15%)** | 1.722 (**98.85%**) | Chưa đạt (ưu tiên gộp mượt) |
| **`v6` (Bàn giao)** | **`v5` + KimHanNom API (475 cụm `N-M`) + LaBSE + Lossless Clause Split** | **2.024** | **2.023** | **1.375** (67.93%) | 587 (29.00%) | **62 (3.06%)** | **1.962 (96.94%)** | **ĐẠT (2.023 cặp, lỗi 3.06% $\ll$ 20%)** |

### B. Trong nhóm đạt chuẩn lọc tự động (`Label_Target == 1`)

| Phiên bản | Số cặp `Label_Target == 1` | `CLEAN` | `PARTIAL` | `MISMATCH` *(Lọt lưới)* | `USABLE` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`v4`** | 1.774 / 1.951 (90.93%) | 1.240 (69.90%) | 446 (25.14%) | 88 (4.96%) | 1.686 (95.04%) |
| **`v5`** | 1.614 / 1.742 (92.65%) | 1.285 (**79.62%**) | 315 (19.52%) | **14 (0.87%)** | 1.600 (**99.13%**) |
| **`v6` (Bàn giao)** | **1.858 / 2.024 (91.80%)** | **1.304** (70.18%) | 507 (27.29%) | **47 (2.53%)** | **1.811 (97.47%)** |

### C. Phân tích theo từng khối của `v6` (`2.024` dòng)
- **`Cap_01` (Thuế khóa / Binh chế)**: `CLEAN = 56.03%`, `PARTIAL = 37.93%`, `MISMATCH = 6.03%` (`USABLE = 93.97%`) — do tách chi tiết danh sách tên đội thuyền bị lỗi OCR chữ Hán cổ (`銃` $\to$ `說/視/鏡`).
- **`Cap_02_V` (Thơ văn / Tiểu truyện)**: **`CLEAN = 75.10%`**, `PARTIAL = 23.67%`, **`MISMATCH = 1.22%`** (**`USABLE = 98.78%`**, tăng **+16.42%p `CLEAN`** so với `v4`!).
- **`Cap_02_VI` (Vật sản / Phong tục)**: **`CLEAN = 77.15%`**, `PARTIAL = 22.01%`, **`MISMATCH = 0.84%`** (**`USABLE = 99.16%`**).

### D. Độ chính xác riêng của các cặp tách mịn mới ở `v6`
- **435 cặp mới từ tách cụm `N-M` (`KimHanNom API + LaBSE`)**: `CLEAN = 68.05%`, `PARTIAL = 30.57%`, `MISMATCH = 1.38%` (**`USABLE = 98.62%`**).
- **116 cặp mới từ tách chỉ số mệnh đề ghép (`Lossless Clause Split`)**: `CLEAN = 66.38%`, `PARTIAL = 31.90%`, `MISMATCH = 1.72%` (**`USABLE = 98.28%`**).

---

## 2. Danh mục file bàn giao đã sẵn sàng

- `03_text_sach/han.txt` (**2.804 dòng** chữ Hán cổ sạch)
- `03_text_sach/viet.txt` (**2.966 dòng** tiếng Việt sạch)
- `04_dong_hang/CV16_PhuBienTapLuc_parallel.tsv` (**2.023 cặp hợp lệ**, chuẩn `<CÂU_HÁN>\t<CÂU_VIỆT>`)
- `04_dong_hang/CV16_PhuBienTapLuc_parallel.xlsx` (Sheet `DONG_HANG` 2 cột `Hán`/`Việt` khớp 100% `.tsv` + Sheet `Alignment_Dataset` format chuẩn Template)
- `04_dong_hang/output/v6/PhuBienTapLuc_Alignment_V6.xlsx` (**2.024 dòng** ID liên tiếp `P0001..P2024`, format chuẩn Template, đã đồng bộ nhãn chấm độc lập)
- `04_dong_hang/output/v6/PhuBienTapLuc_Alignment_V6_Independent_Judged.xlsx` (Bản xuất gốc từ `judge_real_label.py`)
