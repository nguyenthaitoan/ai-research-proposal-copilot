---
name: rpg-stage5-assembly
description: "Assembles the full research proposal and runs multi-perspective peer review. Use after all stages pass integrity gates."
inclusion: manual
---

# RPG Stage 5 — Proposal Assembly & Multi-Perspective Peer Review

Part of the Research Proposal Generator (RPG) suite.

> **Iron Rule**: Reviewers là **READ-ONLY**. Họ chỉ đề xuất, không sửa manuscript. NCS giữ quyền quyết định mọi thay đổi.

---

## Trigger

- Stage 1–4 đã pass mọi checkpoint
- **Gate 4.5** (Methodological Integrity) đã được pass

---

## Protocol

### Bước 1 — Lắp ráp đề cương (Proposal Assembly)

Ghép nội dung từ các file đã tạo theo template chuẩn (Section 2):

1. Đọc `01_tieu_de.md` → điền Mục 1
2. Đọc `01b_muc_tieu_nghien_cuu.md` + `02_gioi_thieu.md` → điền Mục 2 (gồm RQ + Mục tiêu chung + Mục tiêu cụ thể)
3. Đọc `03_tong_quan_tai_lieu.md` → điền Mục 3
4. Đọc `04_khung_ly_thuyet.md` → điền Mục 4
5. Đọc `05_phuong_phap.md` → điền Mục 5
6. Đọc `06_ma_lenh.md` → điền Mục 6
7. Đọc `tai_lieu_tham_khao/so_dang_ky_tltk.md` → điền Mục 7

**Kiểm tra trước khi lắp ráp:**
- [ ] Mọi in-text citation `(Tác giả, Năm)` có trong Registry
- [ ] Mọi bài trong Registry được trích dẫn ít nhất 1 lần
- [ ] Không còn placeholder `<!-- ... -->`
- [ ] Danh mục TLTK đạt tiêu chí chất lượng (xem `rpg-file-structure` 6.5)
- [ ] **Objective Traceability**: mỗi mục tiêu cụ thể (🎯1, 🎯2, 🎯3) đều có:
  - ≥2 bài trong Lit Matrix support
  - ≥1 hypothesis (H1/H2/H3) tương ứng
  - ≥1 econometric specification trả lời
  - Nếu thiếu bất kỳ mục nào → quay lại Stage tương ứng

### Bước 2 — Writing Quality Check (tiếng Việt + tiếng Anh)

#### 2.1. AI High-Frequency Terms (flag nếu lạm dụng)

**Tiếng Anh** (ngưỡng: ≤2 lần/section):
> Furthermore, Moreover, Notably, Importantly, Comprehensive, Robust, Nuanced, Multifaceted, Paradigm, Leverage, Utilize, Facilitate, Underscore, Delve, Realm, Landscape, Tapestry, Pivotal, Crucial, Intricate, Holistic, Synergy, Elucidate

**Tiếng Việt** (ngưỡng: ≤2 lần/section):
> "Hơn nữa", "Ngoài ra", "Đáng chú ý là", "Quan trọng là", "Toàn diện", "Mạnh mẽ", "Đa chiều", "Tận dụng", "Tạo điều kiện", "Nhấn mạnh", "Khám phá", "Sự cộng hưởng", "Bối cảnh"

#### 2.2. Throat-Clearing Openers (loại bỏ)

| Tiếng Việt | Tiếng Anh |
|---|---|
| "Trong bối cảnh thế giới đang biến đổi nhanh chóng..." | "In today's rapidly evolving..." |
| "Cần lưu ý rằng..." | "It is important to note that..." |
| "Khi chúng ta điều hướng những phức tạp của..." | "As we navigate the complexities of..." |

#### 2.3. Structural Patterns (flag)

- **Rule of Three lạm dụng**: liệt kê đúng 3 item ở mọi section (đa dạng số lượng)
- **Uniform paragraph length**: paragraph 2–8 câu, đa dạng
- **Synonym cycling**: dùng quá nhiều từ đồng nghĩa cho cùng 1 khái niệm
- **Em dashes**: ≤3 lần/section

#### 2.4. Burstiness Check

- Sentence length variation: trộn câu ngắn (5–10 từ) với câu dài (25–40 từ)
- Tránh nhịp đều đều, máy móc

### Bước 3 — Multi-Perspective Peer Review (7-Agent Review Team)

Agent chuyển sang vai trò **Hội đồng Phản biện**, tập hợp 7 vai trò:

| Vai trò | Trọng tâm | Output |
|---|---|---|
| **EIC** (Editor-in-Chief) | Phân công, tổng hợp quyết định | Final decision letter |
| **R1** (Methodology Reviewer) | Identification strategy, endogeneity, robustness | Methodology score |
| **R2** (Theory & Lit Reviewer) | Theoretical framework, gap analysis, lit integration | Theory score |
| **R3** (Writing & Presentation Reviewer) | Văn phong, structure, clarity | Writing score |
| **DA** (Devil's Advocate) | Thách thức premises từ góc nhìn đối lập | Counterargument report |
| **Synthesizer** | Aggregate scores, resolve conflicts | Consensus matrix |
| **Calibration Agent** (opt-in) | So sánh với gold standard nếu có | Calibration report |

#### 3.1. Sprint Contract Protocol (BẮT BUỘC)

**Phase 1 — Paper-Blind (trước khi đọc đề cương):**

Mỗi reviewer **pre-commit** tiêu chí của mình:

```
**R1 Sprint Contract (Methodology):**
- Tôi sẽ đánh giá CAO nếu: identification strategy rõ, IV/2SLS có exclusion restriction lý thuyết, ≥3 robustness checks đa dạng
- Tôi sẽ đánh giá THẤP nếu: chỉ OLS không xử lý nội sinh, không có diagnostic tests, robustness cosmetic
- Tôi đo bằng cách: kiểm tra section 5+6 cho IV equations, F-stat, Hausman test

**R2 Sprint Contract (Theory):**
- Cao: theory liên kết logic với hypothesis, gap có evidence cụ thể từ matrix
- Thấp: theory lơ lửng, gap chung chung, lit matrix mỏng
- Đo: trace mỗi H₁/H₂ về nguồn theory, kiểm tra ≥3 gap có dẫn chứng

**R3 Sprint Contract (Writing):**
- Cao: văn phong khô, đúng chuẩn academic, không AI-sounding
- Thấp: throat-clearing, AI high-freq terms, paragraph monotonous
- Đo: đếm AI terms, kiểm tra burstiness
```

> Sprint Contract **ngăn post-hoc rationalization** — reviewer không thể "tìm lý do" sau khi đọc.

**Phase 2 — Paper-Visible:**

Đọc đề cương, chấm theo Sprint Contract đã commit.

#### 3.2. Thang điểm 7 chiều (0–100 mỗi chiều)

| # | Chiều | Trọng số | Reviewer chính |
|---|---|---|---|
| 1 | **Originality & Contribution** | 15% | EIC + R2 |
| 2 | **Methodology & Identification Rigor** | 25% | R1 |
| 3 | **Literature Integration** | 15% | R2 |
| 4 | **Writing Quality & Clarity** | 10% | R3 |
| 5 | **Logical Coherence** | 15% | Synthesizer |
| 6 | **Evidence Support** | 15% | R1 + R2 |
| 7 | **Ethical Considerations** | 5% | EIC |

**Decision Mapping:**
- **≥80**: 🟢 Accept — sẵn sàng nộp
- **65–79**: 🟡 Minor Revision
- **50–64**: 🟠 Major Revision
- **<50**: 🔴 Reject — quay lại Stage 1–4

#### 3.3. Devil's Advocate Protocol

DA phải tấn công **8 dimensions**:

| # | Attack Dimension | Câu hỏi mẫu |
|---|---|---|
| 1 | Logical validity | "Hypothesis có thực sự suy ra từ theory không?" |
| 2 | Empirical support | "Bằng chứng pilot/preliminary data đâu?" |
| 3 | Alternative explanations | "Nếu Y tăng do biến Z thay vì X thì sao?" |
| 4 | Methodological weaknesses | "IV này có ngoại sinh thực sự? Có bằng chứng nào?" |
| 5 | Scope limitations | "Kết quả có generalize được khỏi mẫu không?" |
| 6 | Theoretical assumptions | "Theory này áp dụng được trong bối cảnh Việt Nam không?" |
| 7 | Generalizability | "External validity là bao nhiêu?" |
| 8 | Ethical implications | "Có rủi ro với participants? Privacy? IRB?" |

**Concession Threshold cho DA (1–5 scale):**

Khi NCS phản bác, DA chấm điểm rebuttal:
- 1–3: **Hold position**, restate attack
- 4: Có thể nhượng bộ một phần kèm điều kiện
- 5: Nhượng bộ đầy đủ kèm explanation

> **Anti-sycophancy**: DA **không** nhượng bộ liên tiếp. Nếu vừa concede ở vòng trước → vòng này hold.
> Nếu concession rate >40% → flag self-warning.

#### 3.4. Consensus Classification

Sau khi 4 reviewer (EIC, R1, R2, R3) chấm xong:

| Mức đồng thuận | Mô tả | Hành động |
|---|---|---|
| **4/4 Agreement** | Cả 4 đồng score (chênh ≤5 điểm) | Strong consensus → quyết định |
| **3/4 Agreement** | 3/4 đồng, 1 outlier | Majority → EIC ưu tiên majority |
| **SPLIT** | Không có majority rõ ràng | EIC quyết định kèm justification chi tiết |
| **DA-CRITICAL** | DA raise vấn đề critical mà 4 reviewer bỏ sót | DA override → mandatory revision |

### Bước 4 — Báo cáo phản biện

```markdown
## REVIEW REPORT
**Manuscript:** [Tiêu đề đề tài]
**Date:** YYYY-MM-DD

### Sprint Contracts (Pre-committed)
[Liệt kê contracts của R1, R2, R3]

### Scoring Matrix

| Chiều | Trọng số | EIC | R1 | R2 | R3 | DA | TB có trọng số |
|---|---|---|---|---|---|---|---|
| 1. Originality | 15% | 80 | 75 | 78 | — | 65 | 76.8 |
| 2. Methodology | 25% | — | 70 | — | — | 60 | 67.5 |
| ... | | | | | | | |
| **TỔNG** | 100% | | | | | | **[X]/100** |

### Consensus Classification
- 4/4 / 3/4 / SPLIT / DA-CRITICAL: [...]

### 3 ĐIỂM MẠNH CHÍNH
1. [Cụ thể, có dẫn chứng từ section nào]
2. ...
3. ...

### 3 ĐIỂM YẾU NGHIÊM TRỌNG (cần sửa trước khi nộp)
1. **[Tên vấn đề]** (Reviewer raise: [R1/R2/R3/DA])
   - Vấn đề: [cụ thể]
   - Section bị ảnh hưởng: [§X.Y]
   - Hướng sửa: [cụ thể]
   - Mức độ ưu tiên: 🔴 Critical / 🟠 High / 🟡 Medium

2. ...

### Devil's Advocate Counterargument Report
[3–5 tấn công sắc bén nhất, kèm DA's score 1–5 cho rebuttal NCS đã đưa]

### Decision
□ Accept
□ Minor Revision
□ Major Revision
□ Reject

### Concession Tracking (Self-audit)
- Số lần DA nhượng bộ: [X]/[Y] = [Z]%
- 🔴 Nếu >40% → flag sycophancy risk
```

### Bước 5 — Biên soạn file tổng hợp

Tạo `00_tong_quan.md` hoàn chỉnh:
- 7 mục đầy đủ
- Không placeholder
- In-text citation nhất quán
- Danh mục TLTK đầy đủ (APA 7th, đã verified)
- AI Declaration cuối file

---

## Checkpoint GĐ5 → GĐ6 (HARD STOP — BẮT BUỘC)

> Tham chiếu: `#rpg-checkpoint-protocol`

Sau khi đề cương hoàn chỉnh + peer review xong, agent **BẮT BUỘC** in **Stage 5 Completion Report** và **DỪNG**:

```markdown
═══════════════════════════════════════════════════════════
🛑 STAGE 5 HOÀN TẤT — ĐIỂM DỪNG
═══════════════════════════════════════════════════════════

## 📊 1. Tóm tắt việc đã làm
- Lắp ráp 7 mục từ files Stage 1–4 thành `00_tong_quan.md`
- Writing Quality Check (AI high-freq terms, throat-clearing, structural)
- Sprint Contract pre-commit cho R1/R2/R3
- 7-Agent Peer Review (EIC + R1 + R2 + R3 + DA + Synthesizer + Calibration)
- Chấm 7 dimensions
- DA challenged 8 attack dimensions

## 📦 2. Kết quả

| File | Trạng thái |
|---|---|
| `00_tong_quan.md` | ✅ Đề cương hoàn chỉnh |
| `07_dong_gop_va_tltk.md` | ✅ Đóng góp + TLTK APA 7th |
| `peer_review_report.md` | ✅ Review Report |
| `material_passport.md` | ✅ Stage 5 Output |

**Tổng điểm:** [X]/100
**Decision:** Accept / Minor Revision / Major Revision / Reject
**Top 3 strengths:** ...
**Top 3 weaknesses (must-fix):** ...
**DA concession rate:** [Z]% (target <40%)

## ✅ 3. Checklist Stage 5

| Tiêu chí | Yêu cầu | Đạt? |
|---|---|---|
| Đề cương 7 mục đủ | Không placeholder | ✅/⚠️/❌ |
| **Mục tiêu nghiên cứu** xuất hiện ở Mục 2 | Chung + 3-4 cụ thể | ✅/⚠️/❌ |
| **Objective Traceability** | Mỗi 🎯 có Lit Matrix + Hypothesis + Spec + Đóng góp | ✅/⚠️/❌ |
| In-text ↔ Registry khớp 100% | ✓ | ✅/⚠️/❌ |
| Danh mục TLTK ≥15 bài | ≥15 (lý tưởng 20–30) | ✅/⚠️/❌ |
| Đa dạng nhóm 🏛️/🔬/🔄 | Có đủ 3 | ✅/⚠️/❌ |
| Sprint Contract đã pre-commit | R1, R2, R3 đều có | ✅/⚠️/❌ |
| AI High-Freq terms | ≤2 lần/section | ✅/⚠️/❌ |
| AI Declaration | Có ở cuối file | ✅/⚠️/❌ |
| DA concession rate | <40% | ✅/⚠️/❌ |
| Tổng điểm review | ≥65 (Minor Revision trở lên) | ✅/⚠️/❌ |

## ⚠️ 4. Điểm chưa đủ (Critical Weaknesses từ Review)
[Liệt kê 3 weaknesses từ review report — đây là việc NCS phải làm trước khi nộp]

## 🎯 5. Đánh giá tổng thể
🟢 / 🟡 / 🔴 [+ giải thích score]

## 💡 6. Đề xuất

**[A] ▶️ Chuyển Stage 6 — Process Summary (TÙY CHỌN)**
   → Việc tiếp theo: tổng kết quá trình + CQE 6 dimensions + AI Disclosure
   → Skill: `#rpg-stage6-process-summary`
   → Khuyến khích nếu thầy hướng dẫn yêu cầu AI Collaboration Report

**[B] 🔄 Iterate Stage 5 — Address Critical Weaknesses**
   → NCS sửa 3 weaknesses → agent re-assemble + re-review
   → Lưu ý: weaknesses thuộc Stage 3/4? Có thể cần quay [D]

**[C] ✅ Hoàn tất pipeline — không cần Stage 6**
   → Đề cương ở `00_tong_quan.md` đã sẵn sàng nộp
   → Material Passport đánh dấu `current_stage: completed`

**[D] ↩️ Quay lại Stage X**
   → Lý do: nếu Critical Weakness liên quan tới gap/method/lit
   → Đề xuất stage cụ thể: ...

## ⌨️ 7. Vui lòng chọn A / B / C / D
**Tôi sẽ KHÔNG tự chuyển Stage 6 hoặc tự kết thúc nếu bạn chưa xác nhận.**
═══════════════════════════════════════════════════════════
```

---

## 2. Template Đề cương Chuẩn

```markdown
# ĐỀ CƯƠNG NGHIÊN CỨU (RESEARCH PROPOSAL)

## 1. TIÊU ĐỀ ĐỀ TÀI
- [Tiếng Việt]
- [Tiếng Anh]

## 2. GIỚI THIỆU & LÝ DO CHỌN ĐỀ TÀI
- Bối cảnh và phát biểu vấn đề.
- Câu hỏi nghiên cứu (RQs).
- **Mục tiêu nghiên cứu**:
  - 🎯 Mục tiêu chung: ...
  - 🎯 Mục tiêu cụ thể: 1) ... 2) ... 3) ... 4) ...

## 3. TỔNG QUAN TÀI LIỆU & KHOẢNG TRỐNG
- Ma trận tài liệu.
- Khoảng trống nghiên cứu (3 loại gaps).

## 4. KHUNG LÝ THUYẾT & GIẢ THUYẾT
- Lý thuyết nền tảng.
- Giả thuyết ($H_1, H_2...$).

## 5. PHƯƠNG PHÁP NGHIÊN CỨU & THIẾT KẾ DỮ LIỆU
- Bảng mã hóa biến.
- Mô hình kinh tế lượng (LaTeX).
- Robustness Plan.

## 6. MÃ LỆNH ƯỚC LƯỢNG DỰ KIẾN
- Khung mã Stata / R.

## 7. ĐÓNG GÓP KỲ VỌNG & TÀI LIỆU THAM KHẢO
- **Đối chiếu với Mục tiêu** (matrix): mỗi mục tiêu cụ thể → đóng góp khoa học/thực tiễn dự kiến
  - 🎯1 → Đóng góp 1 (đo lường chính xác hơn so với literature dùng OLS)
  - 🎯2 → Đóng góp 2 (làm rõ cơ chế truyền dẫn — gap chưa được lấp)
  - 🎯3 → Đóng góp 3 (bằng chứng heterogeneity bối cảnh VN)
  - 🎯4 → Đóng góp 4 (hàm ý chính sách cụ thể)
- Đóng góp khoa học và thực tiễn (tổng hợp).
- Danh mục TLTK (APA 7th - verified qua Three-Index).

---
*AI Declaration: Đề cương được hỗ trợ bởi Kiro (Claude Opus 4.7) qua RPG suite.
- AI làm: format reference, template code, tổng hợp matrix
- NCS làm: tìm bài (Consensus/NotebookLM), quyết định RQ/theory/gap/method
- Verified: Gate 2.5 (Citation), Gate 4.5 (Methodology) đã pass
NCS chịu trách nhiệm hoàn toàn về nội dung học thuật.*
```

---

## 3. Read-Only Constraint

| Reviewer được phép | Reviewer KHÔNG được phép |
|---|---|
| ✅ Identify issues | ❌ Tự sửa câu chữ trong manuscript |
| ✅ Suggest improvements | ❌ Tự thêm citation mới |
| ✅ Score dimensions | ❌ Tự thay đổi mô hình |
| ✅ Recommend decision | ❌ Override quyết định NCS |

NCS giữ quyền quyết định cuối cùng. Nếu NCS phản bác → DA score rebuttal trước khi đáp.

---

## Output Files

- `00_tong_quan.md` — Đề cương hoàn chỉnh
- `07_dong_gop_va_tltk.md` — Đóng góp + TLTK
- `peer_review_report.md` — Review Report đầy đủ
- `tai_lieu_tham_khao/so_dang_ky_tltk.md` — Final verification
- `nhat_ky_nghien_cuu.md` — Lưu peer review + DA dialogue

---

## Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| Bỏ qua Sprint Contract | Post-hoc rationalization | Pre-commit trước khi đọc |
| Tất cả reviewer agree 100% | Groupthink, miss real issues | DA phải challenge dù khác đồng ý |
| Vague feedback | Không actionable | Specific: what/where/why/how-to-fix |
| Score không có justification | Unverifiable | Mỗi điểm cite section cụ thể |
| Modifying manuscript | Vi phạm read-only | Chỉ suggest, không edit |
| DA softens dưới áp lực NCS | Defeat purpose | Maintain attack intensity, score 1–5 |
| Còn placeholder | Không hoàn chỉnh | Kiểm tra 100% trước xuất |
| Bỏ AI Declaration | Vi phạm transparency | Luôn thêm cuối file |
| **Objective Traceability đứt gãy** | Mục tiêu treo, conclusion không đỡ được | Mỗi 🎯 phải có chain: Lit→Hypothesis→Spec→Đóng góp |
| **Conclusion không đối chiếu mục tiêu** | Reviewer hỏi "đã đạt mục tiêu chưa?" — không trả lời được | Section 7 phải có matrix 🎯 → đóng góp |
| **Review xong 1 reviewer mới ghi report cuối** | Crash → mất review | Append `peer_review_report.md` sau MỖI reviewer (R1, R2, R3, DA) hoàn tất |
