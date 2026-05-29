---
name: rpg-integrity-gates
description: "Defines Gate 2.5 (Citation Integrity) and Gate 4.5 (Methodological Integrity) protocols. Cannot be bypassed."
inclusion: manual
---

# RPG Integrity Gates — Cổng kiểm tra tính toàn vẹn

Part of the Research Proposal Generator (RPG) suite.

> **Iron Rule**: Integrity Gates **KHÔNG THỂ BỎ QUA** dưới bất kỳ tình huống nào — kể cả khi NCS yêu cầu.

---

## 1. Hai cổng bắt buộc

```mermaid
graph LR
    S2[Stage 2: Lit Search] --> G25[Gate 2.5:<br/>Citation Integrity]
    G25 --> S3[Stage 3: Lit Matrix]
    S3 --> S4[Stage 4: Econometrics]
    S4 --> G45[Gate 4.5:<br/>Methodological Integrity]
    G45 --> S5[Stage 5: Assembly]
```

| Gate | Vị trí | Mục tiêu chính |
|---|---|---|
| **Gate 2.5** | Sau Stage 2, trước Stage 3 | Xác minh mọi citation tồn tại và đúng metadata |
| **Gate 4.5** | Sau Stage 4, trước Stage 5 | Xác minh tính nhất quán của mô hình KTL với gap đã xác định |

---

## 2. Gate 2.5 — Citation Integrity Gate

### 2.1. Three-Index Triangulation

Với **mỗi** bài trong Reference Registry, agent kiểm tra qua 3 database:

| Database | URL/API | Vai trò |
|---|---|---|
| **Semantic Scholar** | api.semanticscholar.org | Index AI-powered, có TLDR |
| **OpenAlex** | api.openalex.org | Open database lớn nhất |
| **Crossref** | api.crossref.org | DOI registry chính thức |

**Risk Matrix:**

| k = số DB **không** tìm thấy | Mức rủi ro | Hành động |
|---|---|---|
| **k = 0** (cả 3 đều có) | 🟢 Low risk | ✅ Pass |
| **k = 1** (thiếu 1) | 🟡 Medium risk | ⚠️ Flag, ghi chú trong Registry |
| **k = 2** (thiếu 2) | 🟠 High risk | ⚠️ Cảnh báo NCS, yêu cầu NCS cung cấp PDF gốc |
| **k = 3** (không tìm thấy ở đâu) | 🔴 Critical | ❌ **LOẠI BỎ** — likely hallucinated |

### 2.2. 5-Type Hallucination Taxonomy

Phân loại từng vấn đề theo bảng:

| Mã | Tên | Mô tả | Ví dụ |
|---|---|---|---|
| **TF** | Total Fabrication | Bài hoàn toàn bịa đặt | Không tìm thấy ở DB nào |
| **PAC** | Partial Author Confusion | Bài thật, sai tác giả | "Smith (2020)" thực ra là "Jones (2020)" |
| **IH** | Interpolated Hallucination | Trộn elements của nhiều bài thật | Title của bài A + Authors của bài B |
| **PH** | Publication Hallucination | Tác giả thật, bài bịa | Mincer chưa từng viết bài đó |
| **SH** | Statistical Hallucination | Bài thật, số liệu bịa | "β=0.15" trong bài thực ra là "β=0.08" |

### 2.3. Output Format

Mỗi bài trong Registry phải có nhãn rõ ràng:

```
✅ [VERIFIED] Mincer (1974). Schooling, Experience, and Earnings.
   - Semantic Scholar: ✓ paperId=abc123
   - OpenAlex: ✓ W12345
   - Crossref: ✓ 10.7551/mitpress/...
   - Risk: k=0

⚠️ [PARTIAL] Smith (2023). Some Paper.
   - Semantic Scholar: ✓
   - OpenAlex: ✗ (not found)
   - Crossref: ✓
   - Risk: k=1 — Medium. Flagged in Registry.

❌ [REJECTED] Nguyen (2024). LMS Education in Vietnam: An RCT.
   - Semantic Scholar: ✗
   - OpenAlex: ✗
   - Crossref: ✗
   - Risk: k=3 — Critical. Type: TF (Total Fabrication).
   - Action: REMOVED from Registry.
```

### 2.4. Contamination Signals (Cảnh báo bổ sung)

Flag bài có dấu hiệu LLM contamination:

| Signal | Mô tả |
|---|---|
| `preprint_post_llm_inflection` | Công bố sau giữa-2024, có nguy cơ là LLM-fabricated |
| `semantic_scholar_unmatched` | Không match được trong S2 |
| `openalex_unmatched` | Không match được trong OpenAlex |
| `crossref_unmatched` | Không có DOI hợp lệ trong Crossref |

### 2.5. Gate 2.5 Pass Criteria

| Tiêu chí | Yêu cầu |
|---|---|
| Số bài `❌ REJECTED` | = 0 (mọi TF phải bị loại) |
| Số bài `⚠️ PARTIAL` | ≤ 20% tổng số bài |
| Tất cả bài `✅ VERIFIED` đã có DOI hợp lệ | 100% |
| Mọi statistical claim trong `02_gioi_thieu.md` | Đã đối chiếu nguồn |

**Nếu không pass → quay lại Stage 2.**

---

## 3. Gate 4.5 — Methodological Integrity Gate

### 3.1. 7 AI Research Failure Modes

Kiểm tra `05_phuong_phap.md` và `06_ma_lenh.md` để phát hiện:

| Mã | Failure Mode | Cách kiểm tra |
|---|---|---|
| **F1** | Implementation Bugs | Đọc code Stata: syntax errors, biến chưa khai báo, lệnh sai |
| **F2** | Hallucinated Results | (N/A ở stage này — không có results yet) |
| **F3** | Shortcut Reliance | Có dùng proxy thay biến thực sự không? Có giải thích lý do không? |
| **F4** | Bug-as-Insight | (N/A — chưa chạy regression) |
| **F5** | Methodology Fabrication | Mô tả method ≠ method thực sự dùng trong code? |
| **F6** | Frame-lock | Có chỉ duy nhất 1 góc nhìn? Robustness checks có đa dạng? |
| **F7** | Citation Hallucination | Có citation mới phát sinh ở Stage 3–4 chưa qua Gate 2.5? |

### 3.2. Consistency Checklist

| Câu hỏi | Phải đạt |
|---|---|
| Mỗi gap ở Stage 3 có được giải quyết bởi 1 phần của methodology? | ✅ |
| Nếu Stage 3 nói "Methodological Gap = chưa có IV", thì Stage 4 có IV không? | ✅ |
| Mọi biến trong Bảng mã hóa biến có xuất hiện trong code? | ✅ |
| Mọi biến trong code có trong Bảng mã hóa? | ✅ |
| Mỗi giả thuyết H₁, H₂... có ít nhất 1 specification ước lượng tương ứng? | ✅ |
| Robustness checks có ≥3 và đa dạng (alternative DV / subsample / alternative estimator)? | ✅ |
| Diagnostic tests đầy đủ (Hausman, Weak IV, Overid)? | ✅ |

### 3.3. Code Validation

Đọc kỹ `06_ma_lenh.md`:

```
Checklist code Stata:
□ Syntax đúng (kiểm tra dấu phẩy, dấu ngoặc)
□ Biến `Y`, `X`, `Z`, `controls` được định nghĩa rõ
□ `xtset` đúng nếu là panel
□ `ivregress 2sls` có cú pháp `(X = Z)` đúng
□ `outreg2` / `esttab` để xuất kết quả
□ Có lệnh `estat firststage` cho weak IV test
□ Đường dẫn file dataset cụ thể (không phải `[YOUR_DATA]`)
```

### 3.4. Gate 4.5 Pass Criteria

| Tiêu chí | Yêu cầu |
|---|---|
| Failure modes phát hiện | = 0 critical (F1, F5, F6, F7) |
| Consistency checklist | 7/7 pass |
| Code validation | ≥6/7 (1 placeholder cho dataset chấp nhận được) |
| Mọi gap có specification tương ứng | 100% |

**Nếu không pass → quay lại Stage 4.**

---

## 4. Output: Integrity Report

Mỗi gate xuất ra báo cáo theo format:

```markdown
# INTEGRITY REPORT — Gate [2.5 / 4.5]
**Date:** YYYY-MM-DD HH:MM
**Stage:** [đề tài]

## Summary
- Tổng số item kiểm tra: [N]
- Pass: [X] (X%)
- Flag: [Y] (Y%)
- Reject: [Z] (Z%)

## Detailed Findings

### ✅ Verified Items
1. ...

### ⚠️ Flagged Items (cần ghi chú)
1. ...

### ❌ Rejected Items (đã loại bỏ)
1. ...

## Recommendations
1. ...

## Decision
□ PASS — chuyển sang giai đoạn tiếp theo
□ FAIL — quay lại stage trước
□ CONDITIONAL PASS — pass với điều kiện [X]

**Verified by:** Agent
**Approved by:** NCS [chữ ký xác nhận]
```

Lưu vào: `de_cuong_<ten>/integrity_reports/gate_25_YYYYMMDD.md`

---

## 5. Iron Rules

1. **Không bao giờ** bỏ qua Gate dù NCS yêu cầu nhanh
2. **Mọi citation chưa verify** = treated as hallucinated
3. **Nếu không có quyền truy cập database** (offline) → phải ghi rõ trong report, NCS chịu trách nhiệm xác minh thủ công
4. Gate 2.5 và Gate 4.5 là **hai lần kiểm tra độc lập** — Gate 4.5 phải re-verify mọi citation mới phát sinh ở Stage 3–4
5. Báo cáo phải được NCS xác nhận trước khi tiếp tục

---

## 6. Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| Bỏ qua Gate vì "đã tin tưởng NCS" | Hallucinated citation lọt vào | Gate luôn bắt buộc |
| Chỉ check 1 database (Google Scholar) | Bỏ lọt PAC, IH | Tam giác hóa 3 nguồn |
| Đánh dấu pass khi chưa verify | False positive | Chỉ pass khi k=0 hoặc k=1 + ghi chú |
| Bỏ qua F6 (frame-lock) | Đề cương 1 chiều | Bắt buộc multi-perspective robustness |
