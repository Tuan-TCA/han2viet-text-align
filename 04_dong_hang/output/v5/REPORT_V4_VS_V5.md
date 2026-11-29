# Báo cáo Kết quả Thực nghiệm & Đối chiếu Gióng hàng Câu Song ngữ Hán – Việt (`v4` vs `v5`)

- **Dự án**: NLP Midterm `CV16` — Tác phẩm *Phủ biên tạp lục* (Lê Quý Đôn)
- **Dữ liệu đầu vào**: `03_text_sach/output/v3/` (gồm **2.804 câu Hán cổ OCR** và **2.966 câu dịch tiếng Việt**, giữ nguyên 100% văn bản thô sau làm sạch, không dùng LLM can thiệp sửa văn bản)
- **Mô hình đánh giá độc lập (`LLM-as-a-Judge`)**: `gemini-3.5-flash-lite` (`temperature = 0.0`, cùng prompt & schema `CLEAN / PARTIAL / MISMATCH` trên cả hai phiên bản)

---

## 1. Tóm tắt cải tiến thuật toán ở `v5` (`run_align_v5.py`)

So với `v4` (Bertalign chuẩn hóa số Hán + dịch biên cục bộ 3 pha), phiên bản `v5` nâng cấp toàn diện thuật toán gióng hàng theo kiến trúc **2 lượt kết hợp làm mịn biên có kiểm soát**:

1. **Lượt 1 — Khai thác Neo Từ vựng / Số học & Tự học Từ điển Song ngữ (Moore / Hunalign Two-Pass)**:
   - Kết hợp tương đồng ngữ nghĩa `LaBSE` câu đơn với **từ điển neo chuyên biệt miền *Phủ biên tạp lục*** (chức quan, địa danh, đơn vị tiền tệ/gạo/đo lường, mốc năm Can Chi, hư từ biên câu) và đối sánh **giá trị số đặc trưng $\ge 10$** (xử lý đồng nhất số Hán cổ, dạng `"1 vạn 4349"`, `"10.285"`, và chữ số tiếng Việt).
   - Trích xuất được **665 cặp neo 1–1 độ tin cậy cao** (`Cap_01`: 404, `Cap_02_V`: 106, `Cap_02_VI`: 155) và tự động cảm ứng thêm **2.058 cặp liên kết từ vựng song ngữ** (`Cap_01`: 1.160, `Cap_02_V`: 284, `Cap_02_VI`: 614) theo hệ số Dice/Moore ngay trên văn bản đích để bắt các tên thuyền, tên gỗ, tên riêng bị biến âm hoặc nhiễu OCR.
   - Khóa hành lang tìm kiếm đồng bộ (`Anchor-Guided Search Corridor`), triệt tiêu hiện tượng trượt dây chuyền dài (`cascade drift`).

2. **Lượt 2 — Quy hoạch động Chồng lấp Đa mức & Chống vụn câu (Vecalign-style Overlap + Controlled Smoothing)**:
   - Tổng hợp vector nhúng đa mức chồng lấp (`max_overlap = 5`) có trọng số độ dài chuẩn hóa L2 kèm khử nhiễu lân cận `CSLS margin`.
   - Phạt tự động các dòng phiên âm Hán–Việt rò rỉ đứng lẻ trong khối thơ văn (`Cap_02_V`) để không chiếm nhầm câu Hán kế tiếp.
   - Làm mịn biên 3 bước: (S1) hấp thụ các mảnh khuyết vế `0-1` / `1-0`, (S2) dịch chuyển biên câu cục bộ dựa trên hàm chi phí lai (Cosine + Từ điển neo + Số trị + Tỷ lệ độ dài), và (S3) gộp chống vụn câu (`anti-fragmentation`) cho các câu quá ngắn hoặc đứt lửng giữa dấu phẩy `,` / chấm phẩy `;` trong cùng trang và cùng thể loại.

---

## 2. Bảng đối chiếu kết quả định lượng `v4` vs `v5`

### Bảng 2.1. So sánh trên toàn bộ tập dữ liệu (All Pairs)

| Chỉ số đánh giá | `v4` ($N = 1.951$ cặp) | `v5` ($N = 1.742$ cặp) | Chênh lệch (`v5 - v4`) |
| :--- | :---: | :---: | :---: |
| **`CLEAN`** *(Khớp trọn vẹn nghĩa & ranh giới)* | 1.323 (**67.81%**) | 1.360 (**78.07%**) | **+10.26%p** *(+37 cặp tuyệt đối)* |
| **`PARTIAL`** *(Khớp lõi nghĩa, lệch nhẹ biên/OCR)* | 497 (**25.47%**) | 362 (**20.78%**) | **-4.69%p** *(-135 cặp)* |
| **`MISMATCH`** *(Lệch câu / Khuyết vế)* | 131 (**6.71%**) | 20 (**1.15%**) | **-5.57%p** *(giảm 84.7% lỗi)* |
| **`USABLE` (`CLEAN + PARTIAL`)** | 1.820 (**93.29%**) | 1.722 (**98.85%**) | **+5.57%p** |
| Số dòng khuyết vế (`MISSING = 1`) | 28 (1.44%) | 2 (0.11%) | **-26 dòng** |
| Khớp dấu câu / số neo (`Punct_Anchor_Match = 1`) | 800 (41.00%) | 790 (45.35%) | **+4.35%p** |
| Tỷ lệ đạt chuẩn lọc tự động (`Label_Target = 1`) | 1.774 (90.93%) | 1.614 (92.65%) | **+1.72%p** |

---

### Bảng 2.2. So sánh trong nhóm đạt chuẩn lọc tự động (`Label_Target == 1`)

| Chỉ số đánh giá | `v4` (`LT=1`: $N = 1.774$) | `v5` (`LT=1`: $N = 1.614$) | Chênh lệch (`v5 - v4`) |
| :--- | :---: | :---: | :---: |
| **`CLEAN`** | 1.240 (**69.90%**) | 1.285 (**79.62%**) | **+9.72%p** *(+45 cặp tuyệt đối)* |
| **`PARTIAL`** | 446 (**25.14%**) | 315 (**19.52%**) | **-5.62%p** |
| **`MISMATCH`** *(Lỗi lọt lưới bộ lọc tự động)* | 88 (**4.96%**) | 14 (**0.87%**) | **-4.09%p** *(giảm 84.1% lỗi lọt lưới)* |
| **`USABLE` (`CLEAN + PARTIAL`)** | 1.686 (**95.04%**) | 1.600 (**99.13%**) | **+4.09%p** |

---

### Bảng 2.3. Phân rã kết quả theo từng khối văn bản (Block Breakdown)

| Khối văn bản | Phiên bản | Tổng cặp | `CLEAN` | `PARTIAL` | `MISMATCH` | `USABLE` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Cap_01`** *(Sổ thuế / Binh chế — Quyển IV)* | `v4` | 776 | 532 (68.56%) | 191 (24.61%) | 53 (6.83%) | 723 (93.17%) |
| **`Cap_01`** *(Sổ thuế / Binh chế — Quyển IV)* | **`v5`** | **703** | **532 (75.68%)** | **162 (23.04%)** | **9 (1.28%)** | **694 (98.72%)** |
| *Chênh lệch `Cap_01` (`v5 - v4`)* | — | *-73* | ***+7.12%p*** | *-1.57%p* | ***-5.55%p*** | ***+5.55%p*** |
| **`Cap_02_V`** *(Nhân tài / Thơ văn — Quyển V)* | `v4` | 743 | 436 (58.68%) | 235 (31.63%) | 72 (9.69%) | 671 (90.31%) |
| **`Cap_02_V`** *(Nhân tài / Thơ văn — Quyển V)* | **`v5`** | **642** | **462 (71.96%)** | **171 (26.64%)** | **9 (1.40%)** | **633 (98.60%)** |
| *Chênh lệch `Cap_02_V` (`v5 - v4`)* | — | *-101* | ***+13.28%p*** | *-4.99%p* | ***-8.29%p*** | ***+8.29%p*** |
| **`Cap_02_VI`** *(Vật sản / Phong tục — Quyển VI)* | `v4` | 432 | 355 (82.18%) | 71 (16.44%) | 6 (1.39%) | 426 (98.61%) |
| **`Cap_02_VI`** *(Vật sản / Phong tục — Quyển VI)* | **`v5`** | **397** | **366 (92.19%)** | **29 (7.30%)** | **2 (0.50%)** | **395 (99.50%)** |
| *Chênh lệch `Cap_02_VI` (`v5 - v4`)* | — | *-35* | ***+10.02%p*** | *-9.14%p* | ***-0.89%p*** | ***+0.89%p*** |

---

### Bảng 2.4. Kiểm chứng độ phủ quy đổi theo đơn vị câu gốc (Sentence-Level Coverage)

Do tổng số cặp thay đổi khi gộp chống vụn câu (`1.951` -> `1.742` cặp), bảng dưới kiểm chứng trực tiếp trên **tổng số câu gốc cố định (2.804 câu Hán / 2.966 câu Việt)** để chứng minh `v5` thực sự tăng số câu được gióng đúng chứ không chỉ giảm mẫu số:

| Đơn vị câu gốc | Tổng câu bảo toàn | Tỷ lệ câu nằm trong cặp `CLEAN` (`v4` $\rightarrow$ `v5`) | Tỷ lệ câu nằm trong cặp `USABLE` (`v4` $\rightarrow$ `v5`) |
| :--- | :---: | :---: | :---: |
| **Câu chữ Hán gốc** | 2.804 / 2.804 (100%) | 68.01% $\rightarrow$ **76.60%** (**+8.59%p**) | 94.72% $\rightarrow$ **98.57%** (**+3.85%p**) |
| **Câu tiếng Việt gốc** | 2.966 / 2.966 (100%) | 62.41% $\rightarrow$ **72.12%** (**+9.71%p**) | 92.21% $\rightarrow$ **98.58%** (**+6.37%p**) |

---

## 3. Đường dẫn các file phục vụ viết báo cáo / LaTeX

- Script gióng hàng `v5`: `04_dong_hang/scripts/run_align_v5.py`
- Script chấm nhãn tổng quát CLI: `04_dong_hang/scripts/judge_real_label.py`
- Bộ dữ liệu gióng hàng `v5` (12 cột chuẩn): `04_dong_hang/output/v5/PhuBienTapLuc_Alignment_V5.xlsx`
- Bộ dữ liệu `v5` kèm nhãn `Real_Label` & `Judge_Reason`: `04_dong_hang/output/v5/PhuBienTapLuc_Alignment_V5_Judged.xlsx`
- Thống kê cấu trúc JSON của `v5`: `04_dong_hang/output/v5/alignment_summary.json`
- Thống kê đối chiếu JSON `v4` vs `v5`: `04_dong_hang/output/v5/comparison_v4_vs_v5.json`

---

## 4. Bảng LaTeX dựng sẵn (có thể dán trực tiếp vào `doc/main.tex`)

```latex
\begin{table}[htbp]
\centering
\caption{So sánh chất lượng gióng hàng câu Hán -- Việt giữa phiên bản \texttt{v4} và \texttt{v5} (đánh giá độc lập bằng \texttt{gemini-3.5-flash-lite})}
\label{tab:align_v4_vs_v5}
\begin{tabular}{lrrr}
\toprule
\textbf{Chỉ số đánh giá} & \textbf{Version 4 ($N=1.951$)} & \textbf{Version 5 ($N=1.742$)} & \textbf{Chênh lệch} \\
\midrule
\multicolumn{4}{l}{\textit{\textbf{A. Trên toàn bộ tập dữ liệu}}} \\
\texttt{CLEAN} (Khớp sạch) & 1.323 (67,81\%) & \textbf{1.360 (78,07\%)} & \textbf{+10,26\%p} \\
\texttt{PARTIAL} (Trượt biên nhẹ) & 497 (25,47\%) & 362 (20,78\%) & -4,69\%p \\
\texttt{MISMATCH} (Ghép sai / Khuyết vế) & 131 (6,71\%) & \textbf{20 (1,15\%)} & \textbf{-5,57\%p} \\
\texttt{USABLE} (\texttt{CLEAN + PARTIAL}) & 1.820 (93,29\%) & \textbf{1.722 (98,85\%)} & \textbf{+5,57\%p} \\
\midrule
\multicolumn{4}{l}{\textit{\textbf{B. Trong nhóm đạt chuẩn \texttt{Label\_Target == 1} (\texttt{v4}: 1.774 cặp; \texttt{v5}: 1.614 cặp)}}} \\
\texttt{CLEAN} & 1.240 (69,90\%) & \textbf{1.285 (79,62\%)} & \textbf{+9,72\%p} \\
\texttt{PARTIAL} & 446 (25,14\%) & 315 (19,52\%) & -5,62\%p \\
\texttt{MISMATCH} (Lỗi lọt lưới) & 88 (4,96\%) & \textbf{14 (0,87\%)} & \textbf{-4,09\%p} \\
\texttt{USABLE} (\texttt{CLEAN + PARTIAL}) & 1.686 (95,04\%) & \textbf{1.600 (99,13\%)} & \textbf{+4,09\%p} \\
\bottomrule
\end{tabular}
\end{table}
```
