---
name: rpg-stage4-econometrics
description: "Designs econometric models, identification strategies, and generates Stata/R code. Use after gaps and hypotheses are defined."
inclusion: manual
---

# RPG Stage 4 — Econometrics & Data Blueprint

Part of the Research Proposal Generator (RPG) suite. Handles Stage 4: thiết kế mô hình kinh tế lượng, xác định chiến lược nhận dạng nhân quả, và viết mã lệnh ước lượng dự kiến.

---

## Trigger

Mô tả dữ liệu, research gaps **và mục tiêu cụ thể + hypotheses** đã được phê duyệt từ Stage 3 (`rpg-stage3-lit-matrix`).

> ⚠️ Mỗi specification kinh tế lượng (baseline / IV / mediator / heterogeneity) phải **trace ngược về 1 mục tiêu cụ thể**. Nếu specification không phục vụ mục tiêu nào → loại.

---

## Protocol

### Bước 1 — Thiết kế mô hình baseline

Viết mô hình hồi quy chính bằng **LaTeX notation**. **Mỗi specification phải gắn với 1 mục tiêu**:

| Specification | Phục vụ mục tiêu | Trả lời hypothesis |
|---|---|---|
| Baseline (OLS/FE) | 🎯1 (đo lường tác động chính) | H1 |
| IV/2SLS | 🎯1 (xử lý nội sinh để có causal estimate) | H1 (causal) |
| Mediation analysis (Baron-Kenny / Sobel) | 🎯2 (cơ chế truyền dẫn) | H2 |
| Subgroup / interaction | 🎯3 (heterogeneity) | H3 |

```latex
% Mô hình baseline (OLS/FE/RE)
Y_i = \alpha + \beta_1 X_i + \gamma Controls_i + \epsilon_i

% Trong đó:
% Y_i    = [Tên biến phụ thuộc, đơn vị đo]
% X_i    = [Tên biến độc lập chính, đơn vị đo]
% Controls_i = [Danh sách biến kiểm soát]
% \epsilon_i = sai số ngẫu nhiên
% i      = [đơn vị quan sát: cá nhân/doanh nghiệp/tỉnh/...]
```

Nếu dữ liệu panel, bổ sung:
```latex
Y_{it} = \alpha_i + \lambda_t + \beta_1 X_{it} + \gamma Controls_{it} + \epsilon_{it}
% \alpha_i = fixed effects đơn vị
% \lambda_t = fixed effects thời gian
```

### Bước 2 — Phân tích nội sinh (Endogeneity Analysis)

Xác định **nguồn nội sinh** và thiết kế chiến lược xử lý:

```
**Nguồn nội sinh tiềm ẩn:**
1. Omitted Variable Bias: [Biến bị bỏ sót, ví dụ: ability, motivation]
2. Measurement Error: [Biến đo lường không chính xác]
3. Reverse Causality: [Y có thể tác động ngược lại X]

**Chiến lược nhận dạng nhân quả đề xuất:**
□ IV/2SLS — nếu có biến công cụ phù hợp
□ Difference-in-Differences (DiD) — nếu có chính sách/sự kiện ngoại sinh
□ Regression Discontinuity Design (RDD) — nếu có ngưỡng cắt
□ Propensity Score Matching (PSM) — nếu có nhóm so sánh
□ Fixed Effects — nếu có panel data
```

**Nếu dùng IV/2SLS**, viết đầy đủ 2 phương trình:

```latex
% First Stage:
X_i = \pi_0 + \pi_1 Z_i + \delta Controls_i + v_i
% Z_i = biến công cụ (instrument)
% Điều kiện: Cov(Z_i, X_i) ≠ 0 (relevance) và Cov(Z_i, \epsilon_i) = 0 (exclusion restriction)

% Second Stage:
Y_i = \alpha + \beta_1 \hat{X}_i + \gamma Controls_i + \epsilon_i
% \hat{X}_i = giá trị dự báo từ First Stage
```

### Bước 3 — Bảng mã hóa biến (Variable Codebook)

```markdown
| Tên biến | Ký hiệu | Loại | Đo lường | Nguồn dữ liệu | Kỳ vọng dấu |
|---|---|---|---|---|---|
| [Tên đầy đủ] | Y / X / Z / Control | Phụ thuộc / Độc lập / Công cụ / Kiểm soát | [Đơn vị, thang đo] | [Tên dataset, năm] | +/- |
```

### Bước 4 — Kế hoạch kiểm định độ vững (Robustness Plan)

Đề xuất **tối thiểu 3 kiểm định độ vững**:

| # | Loại kiểm định | Mô tả | Lệnh Stata |
|---|---|---|---|
| R1 | Alternative DV | Dùng biến phụ thuộc thay thế | `reg Y_alt X controls` |
| R2 | Subsample check | Chạy lại trên nhóm con (ví dụ: chỉ nữ, chỉ khu vực thành thị) | `reg Y X controls if female==1` |
| R3 | Alternative estimator | Dùng estimator khác (Tobit, Probit, GMM) | `xtabond2 Y X controls` |

### Bước 5 — Mã lệnh Stata dự kiến

Viết **khung mã lệnh Stata đầy đủ** (hoặc R nếu NCS yêu cầu):

```stata
*============================================================
* [Tên đề tài] — Mã lệnh ước lượng dự kiến
* Tác giả: [NCS]
* Ngày: [Date]
*============================================================

* --- 1. Chuẩn bị dữ liệu ---
use "[tên_dataset].dta", clear
describe
summarize

* Tạo biến mới nếu cần
gen log_Y = log(Y)
label variable log_Y "[Mô tả biến]"

* --- 2. Thống kê mô tả ---
estpost summarize Y X controls
esttab using "table1_descriptive.rtf", replace

* --- 3. Mô hình baseline (OLS) ---
reg Y X controls, robust
outreg2 using "table2_baseline.doc", replace

* --- 4. Fixed Effects (nếu panel) ---
xtset id year
xtreg Y X controls, fe robust
outreg2 using "table2_baseline.doc", append

* --- 5. IV/2SLS (nếu có biến công cụ) ---
* First stage
reg X Z controls, robust
* Kiểm định weak instrument
estat firststage

* Second stage
ivregress 2sls Y (X = Z) controls, robust
outreg2 using "table3_iv.doc", replace

* --- 6. Kiểm định chẩn đoán ---
* Hausman test (FE vs RE)
hausman fe_model re_model

* Weak IV test (F-statistic > 10)
estat firststage

* Overidentification test (nếu có nhiều IV)
estat overid

* --- 7. Robustness checks ---
* R1: Alternative DV
reg Y_alt X controls, robust
outreg2 using "table4_robust.doc", replace

* R2: Subsample
reg Y X controls if subgroup==1, robust
outreg2 using "table4_robust.doc", append

* R3: Alternative estimator
* [Thêm lệnh phù hợp]
```

---

## Checkpoint GĐ4 → GĐ5 (HARD STOP — BẮT BUỘC)

> Tham chiếu: `#rpg-checkpoint-protocol`

Sau khi Gate 4.5 pass, agent **BẮT BUỘC** in **Stage 4 Completion Report** và **DỪNG**:

```markdown
═══════════════════════════════════════════════════════════
🛑 STAGE 4 HOÀN TẤT — ĐIỂM DỪNG
═══════════════════════════════════════════════════════════

## 📊 1. Tóm tắt việc đã làm
- Thiết kế baseline model (LaTeX)
- Phân tích nguồn nội sinh: [list]
- Đề xuất identification strategy: [OLS/FE/IV-2SLS/DiD/RDD/PSM]
- Lập Bảng mã hóa biến với [N] biến
- Thiết kế [K] robustness checks
- Viết khung Stata code [M] dòng
- Gate 4.5 đã chạy: [X] failure modes phát hiện và xử lý

## 📦 2. Kết quả

| File | Trạng thái |
|---|---|
| `05_phuong_phap.md` | ✅ Model + Codebook + Robustness |
| `06_ma_lenh.md` | ✅ Khung Stata/R đầy đủ |
| `integrity_reports/gate_45_*.md` | ✅ Pass |
| `material_passport.md` | ✅ Stage 4 Output |

**Tóm tắt thiết kế:**
- Identification strategy: ...
- Instrument (nếu IV): ... — Exclusion restriction: ...
- Robustness: R1=..., R2=..., R3=...

## ✅ 3. Checklist Stage 4

| Tiêu chí | Yêu cầu | Đạt? |
|---|---|---|
| Baseline model có LaTeX rõ | ✓ | ✅/⚠️/❌ |
| Phân tích nội sinh đầy đủ | ≥2 nguồn | ✅/⚠️/❌ |
| Identification strategy phù hợp gap | Match Gap 1 (methodological) | ✅/⚠️/❌ |
| Bảng mã hóa biến đầy đủ | Y, X, Z, controls | ✅/⚠️/❌ |
| ≥3 robustness checks đa dạng | Alt DV / subsample / alt estimator | ✅/⚠️/❌ |
| Stata code có syntax đúng | Không lỗi cú pháp | ✅/⚠️/❌ |
| Diagnostic tests đầy đủ | Hausman + Weak IV + Overid | ✅/⚠️/❌ |
| Gate 4.5 pass | 7 failure modes = 0 critical | ✅/⚠️/❌ |
| Mọi giả thuyết có specification | H₁, H₂... đều có model tương ứng | ✅/⚠️/❌ |
| **Mọi mục tiêu cụ thể có specification** | 🎯1, 🎯2, 🎯3 đều có ≥1 model trace tới | ✅/⚠️/❌ |

## ⚠️ 4. Điểm chưa đủ
[Liệt kê nếu có]

## 🎯 5. Đánh giá tổng thể
🟢 / 🟡 / 🔴

## 💡 6. Đề xuất

**[A] ▶️ Chuyển Stage 5 — Assembly & Peer Review**
   → Việc tiếp theo: lắp ráp 7 mục thành đề cương hoàn chỉnh, peer review 7 dimensions
   → Skill: `#rpg-stage5-assembly`

**[B] 🔄 Iterate Stage 4**
   → Tập trung: [IV chưa đủ exclusion restriction / robustness chưa đa dạng / code có lỗi]

**[C] ⏸️ Tạm dừng**

**[D] ↩️ Quay lại Stage 3**
   → Lý do: nếu phát hiện gap không thể giải quyết bằng method nào khả thi

## ⌨️ 7. Vui lòng chọn A / B / C / D
**Tôi sẽ KHÔNG tự chuyển Stage 5 nếu bạn chưa xác nhận.**
═══════════════════════════════════════════════════════════
```

---

## Output Files (xem `rpg-file-structure`)

- `05_phuong_phap.md` — Mô hình KTL + Bảng mã hóa biến + Robustness Plan
- `06_ma_lenh.md` — Khung mã lệnh Stata/R đầy đủ
- `nhat_ky_nghien_cuu.md` — ghi lại quyết định về phương pháp

---

## Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| Bỏ qua phân tích nội sinh | Reviewer từ chối ngay | Luôn thảo luận endogeneity, dù không có IV |
| Biến công cụ không có lý luận kinh tế | Exclusion restriction không thuyết phục | Giải thích rõ tại sao Z không trực tiếp ảnh hưởng Y |
| Mã lệnh không chạy được | NCS mất thời gian debug | Kiểm tra syntax Stata trước khi xuất |
| Chỉ 1 robustness check | Không đủ thuyết phục | Tối thiểu 3 kiểm định độ vững |
| Không có diagnostic tests | Không biết IV có yếu không | Luôn bao gồm `estat firststage`, Hausman test |
| **Specification không trace tới mục tiêu nào** | Mô hình thừa, scope drift | Mỗi spec phải gán 🎯; nếu không → loại |
| **Mục tiêu thiếu specification** | Không trả lời được mục tiêu đó | Bổ sung mediation/heterogeneity model |
| **Viết code Stata xong mới persist** | NCS phải xem lại trong chat lúc agent gửi, dễ mất | Append `06_ma_lenh.md` ngay sau mỗi block code agreed |
