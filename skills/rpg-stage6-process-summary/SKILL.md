---
name: rpg-stage6-process-summary
description: "Documents the human-AI collaboration process and generates a traceability matrix. Use after proposal is complete."
inclusion: manual
---

# RPG Stage 6 — Process Summary & Collaboration Quality Evaluation

Part of the Research Proposal Generator (RPG) suite.

> Mục tiêu: ghi lại *quá trình* tạo đề cương để NCS phản tỉnh và rút kinh nghiệm cho dự án sau.
> Đây là stage **tùy chọn** nhưng **rất khuyến khích** — đặc biệt cho seminar "Làm chủ AI trong NCKH".

---

## Trigger

- NCS đã hoàn thành Stage 5 và muốn đánh giá toàn bộ quá trình
- Yêu cầu của thầy hướng dẫn: nộp kèm "AI Collaboration Report"
- NCS muốn cải thiện workflow cho dự án nghiên cứu tiếp theo

---

## Protocol

### Bước 1 — Auto-generate Process Record

Agent đọc `nhat_ky_nghien_cuu.md` và các Integrity Reports để tổng hợp + xây **Objective Traceability Matrix** end-to-end:

```markdown
# QUÁ TRÌNH TẠO ĐỀ CƯƠNG — [Tên đề tài]

## Objective Traceability (end-to-end)

| Mục tiêu cụ thể | Hypothesis | Bài Lit support | Specification | Đóng góp | Trạng thái |
|---|---|---|---|---|---|
| 🎯1 [đo lường tác động X→Y] | H1 | [Tác giả 1, 2, 3] | Baseline + IV/2SLS | Đóng góp 1: ... | ✅ Khép kín |
| 🎯2 [phân tích cơ chế] | H2 | [Tác giả 4, 5] | Mediation analysis | Đóng góp 2: ... | ✅ Khép kín |
| 🎯3 [heterogeneity] | H3 | [Tác giả 6, 7] | Subgroup / interaction | Đóng góp 3: ... | ✅ Khép kín |
| 🎯4 [hàm ý chính sách] | (no H — discussion) | (toàn matrix) | (no spec — synthesis) | Đóng góp 4: ... | ✅ Tổng hợp ở Stage 5 |

> ⚠️ Nếu bất kỳ ô nào để trống → mục tiêu đó "treo", đề cương có lỗ hổng. NCS cần quay lại stage tương ứng.

## Timeline

| Stage | Bắt đầu | Kết thúc | Số vòng iteration | Checkpoint result |
|---|---|---|---|---|
| 1. Socratic | YYYY-MM-DD | YYYY-MM-DD | 3 vòng hỏi đáp | ✅ Pass |
| 2. Lit Search | YYYY-MM-DD | YYYY-MM-DD | 2 lần bổ sung | ✅ Pass |
| 2.5. Integrity Gate | — | — | — | ✅ Pass (k≤1 cho mọi bài) |
| 3. Lit Matrix | ... | ... | ... | ... |
| ... | | | | |

## Statistics

- **Tổng thời gian**: [X] giờ
- **Số mục tiêu cụ thể đã đặt**: [3-4]
- **Tỷ lệ mục tiêu khép kín**: [N/M] = [%]
- **Số seed papers ban đầu**: [N]
- **Số bài bị loại ở Gate 2.5**: [M] ([reasons])
- **Số robustness checks thiết kế**: [K]
- **Tổng số tài liệu trong Registry**: [P]
```

### Bước 2 — Collaboration Quality Evaluation (CQE)

Đánh giá **6 chiều** theo thang 1–100, có justification cho mỗi điểm:

#### Chiều 1: Direction Setting (Định hướng)

> NCS có chủ động định hướng nghiên cứu không, hay phó mặc cho agent?

| Điểm | Tiêu chí |
|---|---|
| 90–100 | NCS đề xuất RQ rõ ràng, từ chối các đề xuất không phù hợp của agent, dẫn dắt scope |
| 70–89 | NCS điều chỉnh đáng kể đề xuất của agent qua các vòng Socratic |
| 50–69 | NCS chấp nhận hầu hết đề xuất của agent, ít phản biện |
| <50 | NCS để agent quyết định gần như mọi thứ |

#### Chiều 2: Intellectual Contribution (Đóng góp trí tuệ)

> NCS có đóng góp ý tưởng nguyên gốc, kiến thức ngành, insight cá nhân không?

| Điểm | Tiêu chí |
|---|---|
| 90–100 | NCS đề xuất biến công cụ, gợi ý lý thuyết, bổ sung context Việt Nam mà agent không biết |
| 70–89 | NCS làm giàu Lit Matrix bằng kiến thức ngành |
| 50–69 | NCS chủ yếu xác nhận, ít bổ sung |
| <50 | Toàn bộ ý tưởng đến từ agent |

#### Chiều 3: Quality Gatekeeping (Gác cổng chất lượng)

> NCS có phát hiện và sửa lỗi của agent không?

| Điểm | Tiêu chí |
|---|---|
| 90–100 | NCS phát hiện citation sai, mô hình bị thiếu biến quan trọng, đề xuất robustness check thông minh |
| 70–89 | NCS bắt được vài lỗi quan trọng |
| 50–69 | NCS bắt được lỗi nhỏ |
| <50 | NCS không phát hiện lỗi nào, hoặc chấp nhận mọi output |

#### Chiều 4: Iteration Discipline (Kỷ luật iteration)

> Các vòng revision có thực chất không, hay chỉ thay đổi cosmetic?

| Điểm | Tiêu chí |
|---|---|
| 90–100 | Mỗi vòng iteration giải quyết vấn đề substantive (mô hình, identification strategy) |
| 70–89 | Phần lớn iteration là substantive |
| 50–69 | Hỗn hợp substantive và cosmetic |
| <50 | Chỉ thay đổi văn phong, format |

#### Chiều 5: Delegation Efficiency (Phân công hiệu quả)

> NCS có dùng AI cho đúng việc không?

| Việc nên giao AI | Việc NCS nên tự làm |
|---|---|
| Format BibTeX | Đọc paper sâu |
| Viết template code | Quyết định identification strategy |
| Tổng hợp Literature Matrix | Quyết định Research Gap |
| Xác minh DOI | Đánh giá theory phù hợp |
| Soát chính tả | Kết luận policy implications |

| Điểm | Tiêu chí |
|---|---|
| 90–100 | Phân công rõ ràng, NCS làm việc trí tuệ + AI làm grunt work |
| 70–89 | Có vài lần phân công sai (NCS làm việc AI nên làm hoặc ngược lại) |
| 50–69 | Lẫn lộn nhiều |
| <50 | NCS dùng AI làm việc trí tuệ (nguy hiểm!) |

#### Chiều 6: Meta-Learning (Học hỏi từ quá trình)

> NCS có rút kinh nghiệm cho dự án sau không?

| Điểm | Tiêu chí |
|---|---|
| 90–100 | NCS có thể tự liệt kê 5+ bài học cụ thể |
| 70–89 | NCS rút ra 2–4 bài học |
| 50–69 | NCS rút ra 1 bài học |
| <50 | NCS không phản tỉnh được gì |

### Bước 3 — AI Self-Reflection Report

Agent **tự đánh giá** chính mình:

```markdown
## AI Self-Reflection

### Concession Rate
- Số lần agent thay đổi quan điểm khi NCS phản đối: [X]/[Y] = [Z]%
- 🔴 Nếu >40% → flag: có dấu hiệu sycophancy
- 🟢 Nếu <20% → healthy academic dialogue

### Frame-lock Incidents
- Số lần agent kẹt trong 1 góc nhìn (NCS phải kéo agent ra): [N]
- Nếu >2 → cần cải thiện multi-perspective thinking

### Hallucination Detected
- Số citation bị Gate 2.5 loại: [M]
- Phân loại: [TF: ..., PAC: ..., PH: ..., SH: ...]
- Bài học: tăng cường verification trước khi đề xuất

### Tools Usage
- Số lần web_search: [X]
- Số lần read_url_content: [Y]
- Tỷ lệ search/đề xuất: [Z]% (cao = ít hallucinate)
```

### Bước 4 — Lessons Learned (Bài học)

NCS điền (agent đặt câu hỏi gợi ý):

```markdown
## Bài học cá nhân của NCS

### 3 điều tôi làm tốt:
1. ...
2. ...
3. ...

### 3 điều cần cải thiện:
1. ...
2. ...
3. ...

### 3 thay đổi sẽ áp dụng cho dự án sau:
1. ...
2. ...
3. ...

### Đánh giá tổng thể về AI:
- Hữu ích nhất khi: ...
- Nguy hiểm nhất khi: ...
- Tỷ lệ tin tưởng AI sau dự án này: [X]%
```

### Bước 5 — AI Disclosure Statement

Tạo declaration để dùng trong submission:

```markdown
## AI Disclosure (cho hồ sơ nộp)

Đề cương nghiên cứu này được hỗ trợ bởi:
- **AI Tool**: Kiro (Claude Opus 4.7)
- **AI Skills**: Research Proposal Generator (RPG) suite
- **Mức độ hỗ trợ**:
  - ✅ AI làm: format reference, template code, tổng hợp Literature Matrix
  - ✅ NCS làm: tìm bài (Consensus, NotebookLM), quyết định RQ, theory, gap, methodology
  - ✅ AI verify: 100% citation qua Three-Index Triangulation
- **Integrity Gates passed**: Gate 2.5 (Citation), Gate 4.5 (Methodology)
- **Đánh giá CQE**: Direction [X], Contribution [Y], Gatekeeping [Z], Iteration [A], Delegation [B], Meta-Learning [C]

NCS chịu trách nhiệm hoàn toàn về nội dung học thuật, lựa chọn lý thuyết, thiết kế kinh tế lượng, và kết luận của đề cương.

Người nghiên cứu: [Tên NCS]
Ngày: YYYY-MM-DD
```

---

## Output File

Lưu vào: `de_cuong_<ten>/process_summary.md`

---

## Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| Agent tự cho điểm CQE cao mà không có evidence | Self-serving bias | Mọi điểm phải có justification từ nhật ký |
| NCS bỏ qua Stage 6 vì "đã xong rồi" | Mất cơ hội học hỏi | Khuyến khích NCS làm Bước 4 ít nhất |
| AI Disclosure mơ hồ | Vi phạm minh bạch | Liệt kê cụ thể: AI làm gì, NCS làm gì |
| CQE chỉ điền số mà không justification | Vô nghĩa | Mỗi điểm có 2–3 câu giải thích |


---

## Checkpoint Stage 6 → Hoàn tất Pipeline (HARD STOP — BẮT BUỘC)

> Tham chiếu: `#rpg-checkpoint-protocol`

Sau khi hoàn tất Process Summary, agent **BẮT BUỘC** in **Stage 6 Completion Report** và **DỪNG**:

```markdown
═══════════════════════════════════════════════════════════
🛑 STAGE 6 HOÀN TẤT — KẾT THÚC PIPELINE
═══════════════════════════════════════════════════════════

## 📊 1. Tóm tắt việc đã làm
- Tổng hợp Timeline + Statistics từ nhật ký
- Đánh giá CQE 6 dimensions
- AI Self-Reflection Report
- Thu thập Lessons Learned từ NCS
- Tạo AI Disclosure Statement

## 📦 2. Kết quả

| File | Trạng thái |
|---|---|
| `process_summary.md` | ✅ Hoàn chỉnh |
| `material_passport.md` | ✅ `current_stage: completed` |

**CQE Total:** [X]/600
- Direction Setting: [a]/100
- Intellectual Contribution: [b]/100
- Quality Gatekeeping: [c]/100
- Iteration Discipline: [d]/100
- Delegation Efficiency: [e]/100
- Meta-Learning: [f]/100

**AI Self-Reflection:**
- Concession Rate: [%] (target <40%)
- Frame-lock incidents: [N]
- Hallucinations caught: [M]

## ✅ 3. Checklist Stage 6

| Tiêu chí | Đạt? |
|---|---|
| Timeline đầy đủ từ Stage 1–5 | ✅/⚠️ |
| **Objective Traceability matrix** đầy đủ (🎯 → Lit → H → Spec → Đóng góp) | ✅/⚠️ |
| CQE 6 dimensions có justification | ✅/⚠️ |
| AI Disclosure đầy đủ | ✅/⚠️ |
| Lessons Learned NCS điền (≥3 điều) | ✅/⚠️ |

## 🎯 4. Đánh giá tổng thể
🟢 PIPELINE HOÀN TẤT

## 💡 5. Đề xuất hành động cuối

**[A] ✅ Đóng dự án**
   → Toàn bộ files trong `de_cuong_<ten>/` sẵn sàng nộp/lưu trữ
   → Khuyến nghị: copy thư mục lên Google Drive / Zotero

**[B] 📤 Xuất sang định dạng khác**
   → DOCX (cho Word) — kích hoạt `#academic-paper` Format-Convert mode
   → LaTeX (apa7) — cho submission Q1 journal
   → BibTeX — cho Zotero/Mendeley

**[C] 🔄 Bắt đầu một dự án mới**
   → Áp dụng Lessons Learned cho dự án mới
   → Gõ: "Tôi muốn viết đề cương nghiên cứu về [chủ đề mới]"

**[D] ↩️ Quay lại sửa đề cương**
   → Nếu phát hiện vấn đề khi đọc lại

## ⌨️ 6. Vui lòng chọn A / B / C / D
**Pipeline đã kết thúc. Cảm ơn bạn đã đồng hành cùng RPG suite.**
═══════════════════════════════════════════════════════════
```