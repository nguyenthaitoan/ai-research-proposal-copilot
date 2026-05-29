---
name: rpg-stage3-lit-matrix
description: "Builds a structured literature matrix and identifies research gaps and hypotheses. Use after seed papers are verified."
inclusion: manual
---

# RPG Stage 3 — Literature Matrix & Gap Analysis

Part of the Research Proposal Generator (RPG) suite. Handles Stage 3: xây dựng ma trận tài liệu có cấu trúc và xác định khoảng trống nghiên cứu.

---

## Trigger

Seed papers đã xác minh từ Stage 2 (`rpg-stage2-lit-search`) **và** RQ + 3-4 Mục tiêu cụ thể từ Stage 1.

> ⚠️ Mọi bài trong Lit Matrix phải gán được vào **ít nhất 1 mục tiêu cụ thể**. Bài không phục vụ mục tiêu nào → cân nhắc loại.

---

## Protocol

### Bước 1 — Xây dựng Literature Matrix

Tạo bảng **Ma trận Tài liệu** (Literature Matrix) với schema chuẩn — **7 cột** (thêm cột mapping mục tiêu):

```markdown
| Nghiên cứu (Tác giả, Năm) | Phục vụ Mục tiêu | Mục tiêu NC của bài | Phương pháp KTL | Mẫu & Dữ liệu | Kết quả chính | Hạn chế tự nhận |
|---|---|---|---|---|---|---|
| Tác giả (Năm) | 🎯1, 🎯2 | ... | OLS / IV / DiD / FE / RE | N=..., Quốc gia, Năm | Hệ số β=..., p<... | ... |
```

**Các cột bắt buộc:**
- **Nghiên cứu**: Tác giả (Năm) — dạng APA in-text
- **Phục vụ Mục tiêu** (mới): bài này hỗ trợ mục tiêu cụ thể nào của NCS — dùng ký hiệu 🎯1 / 🎯2 / 🎯3 (1 bài có thể phục vụ ≥1 mục tiêu)
- **Mục tiêu NC của bài**: câu hỏi nghiên cứu chính của bài đó (không phải mục tiêu của NCS)
- **Phương pháp KTL**: Tên estimator cụ thể (OLS, FE, RE, IV/2SLS, DiD, PSM, RDD, GMM...)
- **Mẫu & Dữ liệu**: Số quan sát, quốc gia/vùng, khung thời gian
- **Kết quả chính**: Hệ số ước lượng + mức ý nghĩa thống kê
- **Hạn chế tự nhận**: Những gì chính tác giả thừa nhận là giới hạn

> 💡 **Audit nhanh**: nếu mục tiêu nào có <2 bài hỗ trợ → quay lại Stage 2 tìm bổ sung trước khi sang Bước 2.

> 💾 **Persist sau mỗi entry mới vào Matrix**: overwrite section `## Literature Matrix` của `03_tong_quan_tai_lieu.md` (xem `#rpg-file-structure` Section 11). Báo NCS: `💾 Đã cập nhật Lit Matrix (N bài) vào 03_tong_quan_tai_lieu.md`.

### Bước 2 — Phân tích xu hướng phương pháp

Sau khi hoàn thành matrix, tóm tắt:

```
**Xu hướng phương pháp trong lĩnh vực:**
- Phương pháp phổ biến nhất: ...
- Xu hướng mới nổi (≤3 năm): ...
- Vấn đề nội sinh được xử lý bằng: ...

**Phân bố bối cảnh nghiên cứu:**
- Các quốc gia/vùng đã nghiên cứu: ...
- Bối cảnh chưa được nghiên cứu: ...
```

### Bước 3 — Xác định Research Gaps

Xác định **đúng 3 khoảng trống nghiên cứu** theo 3 loại khác nhau, và **link mỗi gap với mục tiêu cụ thể** mà gap đó motivate:

| # | Loại Gap | Mô tả | Đề xuất giải quyết | Phục vụ mục tiêu |
|---|---|---|---|---|
| Gap 1 | **Methodological Gap** | Các nghiên cứu trước dùng OLS đơn giản, chưa xử lý nội sinh | Đề xuất dùng IV/2SLS với biến công cụ phù hợp | 🎯1 (đo lường tác động chính xác) |
| Gap 2 | **Context Gap** | Chưa có nghiên cứu tại [bối cảnh Z] | Nghiên cứu tại [Z] với dữ liệu [nguồn] | 🎯3 (heterogeneity bối cảnh) |
| Gap 3 | **Variable/Control Gap** | Chưa kiểm soát [biến X] hoặc thiếu mediator [M] quan trọng | Bổ sung [biến X] / phân tích mediator vào mô hình | 🎯2 (cơ chế truyền dẫn) |

> Mỗi gap phải được **liên kết trực tiếp** với ít nhất 1 bài trong Literature Matrix (trích dẫn cụ thể) **và** 1 mục tiêu cụ thể của NCS.
> Nếu một mục tiêu không có gap motivate → mục tiêu đó **dư thừa**, cân nhắc loại ở Stage 1 iteration.

> 💾 **Persist sau mỗi gap**: append vào `03_tong_quan_tai_lieu.md` section `## Research Gaps` ngay khi xác định, không gộp 3 gaps thành 1 lần ghi cuối.

### Bước 4 — Khung lý thuyết sơ bộ

Đề xuất lý thuyết nền tảng phù hợp với RQ. Mỗi giả thuyết phải **link với 1 mục tiêu cụ thể**.

```
**Lý thuyết nền tảng đề xuất:**
- Lý thuyết 1: [Tên lý thuyết] — [Tác giả, Năm] — Giải thích cơ chế [X → Y] như thế nào
- Lý thuyết 2 (nếu có): ...

**Giả thuyết nghiên cứu sơ bộ (mỗi H link với 1 mục tiêu):**
- **H1** (🎯1): [X] có tác động [dương/âm] đến [Y] trong bối cảnh [Z].
- **H2** (🎯2): [Mediator M] làm trung gian quan hệ giữa [X] và [Y].
- **H3** (🎯3): Tác động của [X] đến [Y] khác biệt giữa [subgroup A vs B].
```

> 💡 Số giả thuyết = số mục tiêu cụ thể (3-4). Nếu mục tiêu 4 (hàm ý) không có giả thuyết → đó là expected vì hàm ý là output ở Stage 5, không phải hypothesis.

---

## Checkpoint GĐ3 → GĐ4 (HARD STOP — BẮT BUỘC)

> Tham chiếu: `#rpg-checkpoint-protocol`

Sau khi xác định 3 gaps + khung lý thuyết, agent **BẮT BUỘC** in **Stage 3 Completion Report** và **DỪNG**:

```markdown
═══════════════════════════════════════════════════════════
🛑 STAGE 3 HOÀN TẤT — ĐIỂM DỪNG
═══════════════════════════════════════════════════════════

## 📊 1. Tóm tắt việc đã làm
- Xây Literature Matrix với [N] bài, đủ 6 cột schema
- Phân tích xu hướng phương pháp trong lĩnh vực
- Xác định 3 Research Gaps (methodological / context / variable)
- Đề xuất khung lý thuyết + giả thuyết H₁, H₂...

## 📦 2. Kết quả

| File | Trạng thái |
|---|---|
| `03_tong_quan_tai_lieu.md` | ✅ Lit Matrix + Gap Analysis |
| `04_khung_ly_thuyet.md` | ✅ Theory + Hypotheses |
| `tai_lieu_tham_khao/*.md` | ✅ Cập nhật bài bổ sung |
| `material_passport.md` | ✅ Stage 3 Output |

**Tóm tắt nội dung:**
- 3 Gaps:
  1. **Methodological**: ...
  2. **Context**: ...
  3. **Variable**: ...
- Theoretical foundation: [Tên lý thuyết — Tác giả, Năm]
- Hypotheses: H₁, H₂, ...

## ✅ 3. Checklist Stage 3

| Tiêu chí | Yêu cầu | Đạt? |
|---|---|---|
| Lit Matrix có ≥5 bài | Đủ 7 cột schema (gồm cột Phục vụ Mục tiêu) | ✅/⚠️/❌ |
| Mỗi mục tiêu cụ thể có ≥2 bài hỗ trợ | 🎯1, 🎯2, 🎯3 đều có | ✅/⚠️/❌ |
| 3 Gaps đa dạng | Đủ 3 loại khác nhau | ✅/⚠️/❌ |
| Mỗi Gap link tới ≥1 bài + 1 mục tiêu | Có dẫn chứng cụ thể + mapping 🎯 | ✅/⚠️/❌ |
| Theory liên kết logic với H₁, H₂ | Có cơ chế X→Y | ✅/⚠️/❌ |
| Hypotheses cụ thể (có dấu kỳ vọng) | +/- rõ ràng | ✅/⚠️/❌ |

## ⚠️ 4. Điểm chưa đủ
[Liệt kê nếu có]

## 🎯 5. Đánh giá tổng thể
🟢 / 🟡 / 🔴

## 💡 6. Đề xuất

**[A] ▶️ Chuyển Stage 4 — Econometrics & Data Blueprint**
   → Việc tiếp theo: thiết kế baseline model, identification strategy (IV/2SLS/DiD/RDD), Stata code
   → Skill: `#rpg-stage4-econometrics`

**[B] 🔄 Iterate Stage 3**
   → Tập trung: [Gap chưa cụ thể / Theory yếu / Hypothesis mơ hồ]

**[C] ⏸️ Tạm dừng**

**[D] ↩️ Quay lại Stage 2**
   → Lý do: nếu Lit Matrix quá mỏng, cần tìm thêm bài

## ⌨️ 7. Vui lòng chọn A / B / C / D
**Tôi sẽ KHÔNG tự chuyển Stage 4 nếu bạn chưa xác nhận.**
═══════════════════════════════════════════════════════════
```

---

## Output Files (xem `rpg-file-structure`)

- `03_tong_quan_tai_lieu.md` — Literature Matrix + Gap Analysis
- `04_khung_ly_thuyet.md` — Khung lý thuyết + Giả thuyết sơ bộ
- `tai_lieu_tham_khao/nhom_tien_phong.md` — bổ sung nếu tìm thêm bài mới
- `tai_lieu_tham_khao/nhom_goc_nhin_khac.md` — bổ sung nếu tìm thêm bài mới
- `tai_lieu_tham_khao/so_dang_ky_tltk.md` — cập nhật Registry
- `nhat_ky_nghien_cuu.md` — ghi lại quyết định về gaps

---

## Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| Gap chung chung ("cần nghiên cứu thêm") | Không thuyết phục reviewer | Gap phải cụ thể, có dẫn chứng từ matrix |
| Chỉ liệt kê 1 loại gap | Thiếu chiều sâu | Đủ 3 loại: methodological + context + variable |
| Bỏ qua hạn chế tự nhận của tác giả | Mất nguồn gap tốt nhất | Đọc kỹ phần Limitations của mỗi bài |
| Lý thuyết không liên kết với RQ | Khung lý thuyết lơ lửng | Giải thích rõ cơ chế X → Y theo lý thuyết |
| **Bài trong Matrix không gán mục tiêu nào** | Mất focus, scope drift | Mỗi bài phải có ≥1 🎯; nếu không → loại |
| **Mục tiêu cụ thể không có gap motivate** | Mục tiêu dư thừa | Quay lại Stage 1 loại bỏ mục tiêu đó |
| **Phân tích Matrix xong rồi mới ghi file** | Crash/đóng phiên là mất | Persist sau mỗi entry mới — append/overwrite incremental |
