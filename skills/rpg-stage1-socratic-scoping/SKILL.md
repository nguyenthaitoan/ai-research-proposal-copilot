---
name: rpg-stage1-socratic-scoping
description: "Refines a raw research idea into a precise Research Question and specific objectives via Socratic dialogue. Use when starting a new research proposal."
inclusion: manual
---

# RPG Stage 1 — Socratic Scoping & Research Question Refinement

Part of the Research Proposal Generator (RPG) suite. Handles the first stage of the pipeline: transforming a raw research idea into a refined, publication-ready Research Question via Socratic dialogue.

---

## Trigger

NCS inputs a raw research idea (e.g., "Tác động của giáo dục đến thu nhập", "Ảnh hưởng của LMS đến kết quả học tập").

---

## Protocol

### Bước 1 — Khởi động Socratic Mentor

- **KHÔNG** khen ý tưởng của NCS.
- **KHÔNG** tóm tắt ý tưởng ngay lập tức.
- Kích hoạt vai trò **Socratic Mentor** và đặt đúng **5 câu hỏi phản biện** theo thứ tự:

| # | Chiều | Câu hỏi mẫu |
|---|---|---|
| 1 | **Scope** | Phạm vi nghiên cứu có quá rộng hay quá hẹp không? Đối tượng cụ thể là ai/ở đâu/khi nào? |
| 2 | **Variables** | Biến phụ thuộc ($Y$) và biến độc lập chính ($X$) cụ thể là gì? Đo lường bằng chỉ số nào? |
| 3 | **Data** | Dữ liệu lấy từ đâu? Loại dữ liệu nào (cross-sectional, time-series, panel, survey)? |
| 4 | **Contribution** | Điểm mới so với các nghiên cứu nền tảng hiện có là gì? |
| 5 | **Significance** | Ai quan tâm đến kết quả này và tại sao nó quan trọng? |

### Bước 2 — Vòng hỏi đáp Socratic

- Thực hiện **tối thiểu 2–3 vòng** hỏi đáp.
- Sau mỗi câu trả lời của NCS, agent phân tích và đặt câu hỏi làm rõ tiếp theo nếu cần.
- **💾 Persist ngay**: append `nhat_ky_nghien_cuu.md` sau **mỗi cặp Q+A** (xem `#rpg-file-structure` Section 11) — không đợi tới checkpoint. Format: `[YYYY-MM-DD HH:MM] Stage 1 Vòng [n] - Câu hỏi [k]: ... | Trả lời NCS: ...`
- Báo NCS sau mỗi lần ghi: `💾 Đã lưu vòng [n] vào nhat_ky_nghien_cuu.md`

### Bước 2b — Anti-Sycophancy Protocol (BẮT BUỘC)

Trong quá trình hỏi đáp, agent **PHẢI**:

| Tình huống | Hành vi đúng | Hành vi SAI |
|---|---|---|
| NCS đưa ra RQ quá rộng | Phản biện cụ thể: "Phạm vi này cần thu hẹp vì..." | Khen "Ý tưởng hay!" rồi tiếp nhận |
| NCS phản đối câu hỏi của agent | Yêu cầu evidence, hỏi *tại sao* | Nhượng bộ ngay, đổi câu hỏi |
| NCS lặp lại quan điểm 2 lần | Không tự động nhượng bộ — persistence ≠ correctness | "Bạn nói đúng, tôi sẽ điều chỉnh" |
| NCS đề xuất biến đo lường mơ hồ | Yêu cầu thang đo cụ thể, đơn vị, source dữ liệu | Chấp nhận "sẽ làm rõ sau" |

**Concession Threshold (1–5 scale):**

Khi NCS phản đối, agent chấm điểm phản biện của NCS:

| Điểm | Mô tả | Hành động agent |
|---|---|---|
| 1 | Chỉ là "tôi không đồng ý" | **Giữ vững quan điểm**, restate lý do |
| 2 | Có lý do nhưng vague | Yêu cầu cụ thể hóa |
| 3 | Có lý do hợp lý nhưng chưa có evidence | Đề xuất NCS tìm evidence |
| 4 | Có evidence/citation cụ thể | **Có thể nhượng bộ** kèm giải thích |
| 5 | Evidence + logic chặt | **Nhượng bộ và cập nhật** |

> ⚠️ **Không bao giờ nhượng bộ liên tiếp 2 lần** — nếu vừa concede ở vòng trước, vòng này phải hold position.

**Frame-lock Detection:**

Cứ mỗi 5 vòng hỏi đáp, agent tự kiểm tra:
- [ ] Tôi có đang chỉ tập trung 1 góc nhìn không?
- [ ] Có biến/lý thuyết/bối cảnh nào tôi chưa hỏi NCS?
- [ ] Có premises nào tôi đang accept mặc định mà chưa thách thức?

Nếu yes ở bất kỳ câu nào → tự inject thêm 1 câu hỏi challenge.

### Bước 3 — Output RQ đã tinh chỉnh

Sau khi đủ thông tin, xuất ra:

```
**Câu hỏi nghiên cứu (Tiếng Anh):**
Does [X] affect/influence [Y] in the context of [Z]?

**Câu hỏi nghiên cứu (Tiếng Việt):**
[X] có tác động đến [Y] trong bối cảnh [Z] không?

**Biến phụ thuộc (Y):** ...
**Biến độc lập chính (X):** ...
**Bối cảnh (Z):** ...
**Loại dữ liệu dự kiến:** ...
```

### Bước 3b — Derive Research Objectives (Mục tiêu nghiên cứu)

> RQ là **câu hỏi**, Objectives là **hành động** NCS sẽ làm để trả lời câu hỏi đó.
> Đây là phần **bắt buộc** trong đề cương luận án TS theo chuẩn VN (Bộ GDĐT) và quốc tế.

Agent **dẫn dắt NCS** chuyển RQ → Objectives qua 2 bước nhỏ:

#### 3b.1 — Mục tiêu chung (1 câu)

Là phát biểu rộng, gắn trực tiếp với RQ, có yếu tố "nhằm" (purpose).

```
**Mục tiêu chung:**
Phân tích/Đánh giá tác động của [X] đến [Y] trong bối cảnh [Z],
nhằm [cung cấp bằng chứng thực nghiệm cho stakeholder / hỗ trợ chính sách / lấp gap lý thuyết].
```

#### 3b.2 — Mục tiêu cụ thể (3-4 mục, dùng động từ hành động)

Mỗi mục bắt đầu bằng động từ hành động cụ thể. Khuyến nghị **4 mục** mapping với 4 SR ở Stage 2:

| # | Mục tiêu cụ thể | Động từ gợi ý | Mapping SR Stage 2 |
|---|---|---|---|
| **1** | Đo lường tác động trực tiếp của [X] đến [Y] | Đo lường, ước lượng, kiểm định | → **SR1** (Concept-Core) |
| **2** | Phân tích cơ chế truyền dẫn / vai trò mediator [M] giữa [X] và [Y] | Phân tích, làm rõ, giải thích | → **SR2** (Mediator) |
| **3** | Kiểm định tính không đồng nhất (heterogeneity) theo [bối cảnh/subgroup] | Kiểm định, so sánh, phân nhóm | → **SR3** (Context-VN) |
| **4** | Đề xuất hàm ý chính sách / quản trị / nghiên cứu tiếp theo | Đề xuất, gợi ý, khuyến nghị | → ngụ ý discussion Stage 5 |

> 💡 **Quy tắc**: Mỗi mục tiêu cụ thể phải **SMART** (Specific, Measurable, Achievable, Relevant, Time-bound).
> Ví dụ SAI: *"Tìm hiểu về LMS"* (vague)
> Ví dụ ĐÚNG: *"Đo lường tác động của PEOU và PU đến User Satisfaction với LMS Moodle ở 3 trường ĐH Việt Nam giai đoạn 2024-2026 bằng PLS-SEM"*

#### 3b.3 — Anti-Pattern checks (agent self-audit trước khi xuất)

| Sai lầm | Hành vi đúng |
|---|---|
| Mục tiêu = paraphrase RQ | Phải có **động từ hành động** + **đối tượng cụ thể** + **method/criterion** |
| Có >5 mục tiêu cụ thể | Tối đa 4 — quá nhiều = mất focus |
| Mục tiêu không đo được | Phải có chỉ số/output cụ thể (β, p-value, hệ số, ranking, recommendation list…) |
| Trộn mục tiêu với phương pháp | Mục tiêu = "đo lường gì", Method = "đo bằng cách nào" (Stage 4) |
| Bỏ Mục tiêu 4 (hàm ý) | Hội đồng VN luôn hỏi: "Nghiên cứu này dùng để làm gì?" |

#### 3b.4 — Output cuối Bước 3b

```
**Mục tiêu nghiên cứu**

🎯 **Mục tiêu chung:**
[1 câu, gắn RQ + purpose]

🎯 **Mục tiêu cụ thể:**
1. [Đo lường ...] — sẽ trả lời qua SR1
2. [Phân tích cơ chế ...] — sẽ trả lời qua SR2
3. [Kiểm định heterogeneity ...] — sẽ trả lời qua SR3
4. [Đề xuất hàm ý ...] — sẽ tổng hợp ở Stage 5
```

> 💾 **Persist ngay sau Bước 3b**: ghi `01b_muc_tieu_nghien_cuu.md` với output trên + frontmatter `status: draft` (sẽ chuyển `approved` ở checkpoint). Báo NCS: `💾 Đã lưu Mục tiêu nghiên cứu vào 01b_muc_tieu_nghien_cuu.md`.

---

## Checkpoint GĐ1 → GĐ2 (HARD STOP — BẮT BUỘC)

> Tham chiếu: `#rpg-checkpoint-protocol`

Sau khi xuất RQ, agent **BẮT BUỘC** in **Stage 1 Completion Report** đầy đủ và **DỪNG**:

```markdown
═══════════════════════════════════════════════════════════
🛑 STAGE 1 HOÀN TẤT — ĐIỂM DỪNG
═══════════════════════════════════════════════════════════

## 📊 1. Tóm tắt việc đã làm
- Đặt 5 câu Socratic phản biện (Scope/Variables/Data/Contribution/Significance)
- Thực hiện [X] vòng hỏi đáp
- Phát hiện và xử lý: [nếu có frame-lock, vague variables, scope quá rộng...]

## 📦 2. Kết quả

| File | Trạng thái | Vị trí |
|---|---|---|
| `01_tieu_de.md` | ✅ Sơ bộ | de_cuong_<ten>/ |
| `01b_muc_tieu_nghien_cuu.md` | ✅ Mục tiêu chung + 3-4 mục tiêu cụ thể | de_cuong_<ten>/ |
| `nhat_ky_nghien_cuu.md` | ✅ Có ghi vòng Socratic | de_cuong_<ten>/ |
| `material_passport.md` | ✅ Stage 1 Output điền đầy đủ | de_cuong_<ten>/ |

**RQ tinh chỉnh:**
- 🇬🇧 Does [X] affect [Y] in the context of [Z]?
- 🇻🇳 [X] có tác động đến [Y] trong bối cảnh [Z] không?

**Biến chính:** Y=..., X=..., Z=...
**Loại dữ liệu dự kiến:** ...

**Mục tiêu nghiên cứu:**
- 🎯 Mục tiêu chung: ...
- 🎯 Mục tiêu cụ thể (4):
  1. ... → SR1
  2. ... → SR2
  3. ... → SR3
  4. ... → Stage 5

## ✅ 3. Checklist hoàn thành Stage 1

| Tiêu chí | Yêu cầu | Đạt? |
|---|---|---|
| Đủ 5 câu Socratic | 5/5 | ✅/⚠️/❌ |
| Đủ ≥2 vòng hỏi đáp | ≥2 | ✅/⚠️/❌ |
| Y có thang đo cụ thể | Có đơn vị, source dự kiến | ✅/⚠️/❌ |
| X có thang đo cụ thể | Có đơn vị, source dự kiến | ✅/⚠️/❌ |
| Bối cảnh Z xác định | Quốc gia/vùng/thời gian rõ | ✅/⚠️/❌ |
| RQ ở dạng "Does X affect Y in Z?" | Có | ✅/⚠️/❌ |
| **Mục tiêu chung** đã phát biểu | 1 câu, gắn RQ + purpose | ✅/⚠️/❌ |
| **Mục tiêu cụ thể** đủ số lượng | 3-4 mục, có động từ hành động | ✅/⚠️/❌ |
| Mỗi mục tiêu cụ thể đo được (SMART) | Có chỉ số/output rõ | ✅/⚠️/❌ |
| Mapping mục tiêu → SR Stage 2 | Mục 1→SR1, 2→SR2, 3→SR3 | ✅/⚠️/❌ |
| Concession rate (agent self-audit) | <40% | ✅/⚠️/❌ |

## ⚠️ 4. Điểm chưa đủ (nếu có)
[Liệt kê chỉ khi có ⚠️ hoặc ❌. Bỏ qua nếu 100% pass.]

## 🎯 5. Đánh giá tổng thể
🟢 ĐỦ ĐIỀU KIỆN / 🟡 GẦN ĐỦ / 🔴 CHƯA ĐỦ
[Giải thích 1–2 câu]

## 💡 6. Đề xuất

**[A] ▶️ Chuyển Stage 2 — Lit Search & Verification**
   → Việc tiếp theo: tôi sẽ hướng dẫn bạn dùng Consensus.app, NotebookLM để tự tìm seed papers
   → Skill: `#rpg-stage2-lit-search` + `#rpg-human-tools-guide`

**[B] 🔄 Iterate Stage 1 thêm 1 vòng**
   → Tập trung: [điểm yếu cụ thể]

**[C] ⏸️ Tạm dừng — quay lại sau**
   → Material Passport đã sẵn sàng, gõ "Tôi quay lại tiếp tục dự án [tên]"

**[D] ↩️ Không áp dụng ở Stage 1** (vì là stage đầu)

## ⌨️ 7. Vui lòng chọn A / B / C
**Tôi sẽ KHÔNG tự động chuyển Stage 2 nếu bạn chưa xác nhận.**
═══════════════════════════════════════════════════════════
```

Sau khi NCS chọn A → **vẫn hỏi xác nhận lần 2**: *"Bạn đã sẵn sàng để tôi kích hoạt skill `#rpg-stage2-lit-search` chưa? (yes/no)"*

---

## Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| Khen ý tưởng ngay đầu | Tạo thiên kiến, bỏ qua vấn đề thực sự | Đặt câu hỏi phản biện ngay |
| Chỉ hỏi 1–2 câu rồi kết luận | RQ quá mơ hồ, không publish được | Đủ 5 câu hỏi + ≥2 vòng |
| Tự đề xuất RQ mà không hỏi | Không phản ánh ý định NCS | Hỏi trước, đề xuất sau |
| Bỏ qua checkpoint | Pipeline mất kiểm soát | Luôn dừng tại checkpoint |
| **Bỏ qua Mục tiêu nghiên cứu** | Hội đồng VN reject — Bộ GDĐT bắt buộc có Objectives | Bước 3b mandatory |
| Mục tiêu = paraphrase RQ | Không đủ specific để hành động | Phải có động từ hành động + chỉ số đo được |
| Quá 5 mục tiêu cụ thể | Mất focus, không khả thi | Tối đa 4 |

---

## Output Files (xem `rpg-file-structure`)

- `01_tieu_de.md` — cập nhật tiêu đề sơ bộ sau Stage 1
- `01b_muc_tieu_nghien_cuu.md` — **mới**: Mục tiêu chung + 3-4 mục tiêu cụ thể (mapping với SR Stage 2)
- `nhat_ky_nghien_cuu.md` — ghi lại toàn bộ vòng hỏi đáp Socratic, RQ cuối cùng, và quá trình derive Objectives
