---
name: rpg-file-structure
description: "Defines the standard project directory structure, checkpoint files, and reference registry. Use as reference for file organization."
inclusion: manual
---

# RPG File Structure — Project Directory, Checkpoints & Reference Registry

Part of the Research Proposal Generator (RPG) suite. Defines the standard project directory structure, checkpoint protocol, and reference registry management used across all RPG stages.

---

## 1. Thời điểm tạo thư mục dự án

- **Khi nào:** Ngay sau khi hoàn thành **Stage 1** và NCS phê duyệt RQ tại Checkpoint GĐ1→GĐ2.
- **Vị trí:** Trong workspace của NCS. Dùng `ask_question` để xác nhận đường dẫn nếu chưa rõ.
- **Tên thư mục:** `de_cuong_<ten_viet_tat>/` — dạng `snake_case`, ví dụ: `de_cuong_lms_dh_tra_vinh/`.

---

## 2. Cấu trúc thư mục chuẩn

```
de_cuong_<ten_viet_tat>/
├── 00_tong_quan.md              ← File tổng hợp đề cương (tạo ở Stage 5)
├── 01_tieu_de.md                ← Mục 1: Tiêu đề đề tài (Việt + Anh)
├── 01b_muc_tieu_nghien_cuu.md   ← Mục tiêu chung + 3-4 mục tiêu cụ thể (Stage 1 Bước 3b)
├── 02_gioi_thieu.md             ← Mục 2: Giới thiệu & Lý do chọn đề tài
├── 02a_search_log.md            ← (mới) Log chi tiết mọi SR ở Stage 2 — raw + parsed + verify
├── 03_tong_quan_tai_lieu.md     ← Mục 3: Tổng quan tài liệu & Khoảng trống
├── 04_khung_ly_thuyet.md        ← Mục 4: Khung lý thuyết & Giả thuyết
├── 05_phuong_phap.md            ← Mục 5: Phương pháp NC & Thiết kế dữ liệu
├── 06_ma_lenh.md                ← Mục 6: Mã lệnh ước lượng dự kiến
├── 07_dong_gop_va_tltk.md       ← Mục 7: Đóng góp kỳ vọng & TLTK
├── peer_review_report.md        ← (mới) Stage 5 — review report 7-Agent
├── process_summary.md           ← (mới) Stage 6 — Process record + CQE
├── material_passport.md         ← Single source of truth giữa các phiên
├── nhat_ky_nghien_cuu.md        ← Nhật ký: ghi lại quá trình hỏi đáp & quyết định
└── tai_lieu_tham_khao/
    ├── nhom_nen_tang.md          ← 🏛️ Seminal papers (>100 citations, lý thuyết cốt lõi)
    ├── nhom_tien_phong.md        ← 🔬 Cutting-edge papers (≤3 năm gần nhất)
    ├── nhom_goc_nhin_khac.md     ← 🔄 Alternative perspective (PP/bối cảnh/kết quả khác)
    ├── so_dang_ky_tltk.md        ← 📋 Reference Registry tổng hợp
    ├── references.bib            ← (mới) Export từ Zotero collection `_Verified`
    └── enrichment_log.json       ← (mới) Raw API responses (Crossref/OpenAlex/S2/Unpaywall)
```

---

## 3. Quy tắc tạo file

| Quy tắc | Chi tiết |
|---|---|
| **Encoding** | UTF-8 |
| **Format** | Markdown (`.md`) |
| **Header** | YAML frontmatter: `title`, `stage`, `status` (draft/in-progress/completed), `last_updated` |
| **Nội dung ban đầu** | Tiêu đề section + mô tả mục đích + placeholder `<!-- Nội dung sẽ được bổ sung ở Giai đoạn X -->` |
| **Sau khi hoàn thành** | Xóa placeholder, điền nội dung thực |

**Mẫu YAML frontmatter:**
```yaml
---
title: "Tổng quan tài liệu & Khoảng trống nghiên cứu"
stage: 3
status: in-progress
last_updated: YYYY-MM-DD
---
```

---

## 4. Lịch trình cập nhật file theo Pipeline

| Giai đoạn hoàn thành | File được cập nhật |
|---|---|
| **Stage 1** | `01_tieu_de.md`, `01b_muc_tieu_nghien_cuu.md` (mới — RQ + Mục tiêu chung + 3-4 cụ thể), `nhat_ky_nghien_cuu.md` |
| **Stage 2** | `02_gioi_thieu.md`, **`02a_search_log.md` (append mỗi SR)**, `tai_lieu_tham_khao/nhom_nen_tang.md`, `tai_lieu_tham_khao/so_dang_ky_tltk.md`, `tai_lieu_tham_khao/enrichment_log.json` (nếu chạy 2E), `nhat_ky_nghien_cuu.md` |
| **Stage 3** | `03_tong_quan_tai_lieu.md`, `04_khung_ly_thuyet.md`, `tai_lieu_tham_khao/nhom_tien_phong.md`, `tai_lieu_tham_khao/nhom_goc_nhin_khac.md`, `tai_lieu_tham_khao/so_dang_ky_tltk.md` |
| **Stage 4** | `05_phuong_phap.md`, `06_ma_lenh.md` |
| **Stage 5** | `07_dong_gop_va_tltk.md`, `00_tong_quan.md`, `tai_lieu_tham_khao/so_dang_ky_tltk.md` (xác minh lần cuối) |

---

## 5. Checkpoint Protocol

Checkpoint **BẮT BUỘC** tại 3 điểm chuyển giai đoạn:

| Checkpoint | Điều kiện chuyển | Nếu NCS không đồng ý |
|---|---|---|
| **GĐ1 → GĐ2** | NCS phê duyệt RQ tinh chỉnh | Lặp lại Socratic dialog |
| **GĐ3 → GĐ4** | NCS đồng ý với 3 Research Gaps | Điều chỉnh Literature Matrix |
| **GĐ4 → GĐ5** | NCS phê duyệt mô hình KTL + mã lệnh | Điều chỉnh econometric specs |

---

## 6. Reference Registry — Phân nhóm tài liệu

### 6.1. Ba nhóm phân loại

| Nhóm | Ký hiệu | File | Tiêu chí |
|---|---|---|---|
| **Nền tảng** | 🏛️ | `nhom_nen_tang.md` | Bài cổ điển, >100 citations, xây dựng lý thuyết cốt lõi |
| **Tiên phong** | 🔬 | `nhom_tien_phong.md` | Công bố ≤3 năm, phương pháp/dữ liệu/bối cảnh mới |
| **Khác góc nhìn** | 🔄 | `nhom_goc_nhin_khac.md` | PP khác, bối cảnh khác, kết quả trái chiều |

### 6.2. Cấu trúc mỗi file nhóm

```markdown
| # | Tác giả | Năm | Tên bài báo | Tạp chí | DOI/URL | Xác minh | Đã trích dẫn |
|---|---|---|---|---|---|---|---|
| 1 | ... | ... | ... | ... | https://doi.org/... | ✅ | Có |
```

### 6.3. Nhãn xác minh

| Nhãn | Ý nghĩa | Đưa vào đề cương? |
|---|---|---|
| `✅ Đã xác minh` | DOI resolve đúng, metadata khớp | **CÓ** |
| `⚠️ Xác minh một phần` | Tìm thấy nhưng thiếu DOI hoặc không đọc toàn văn | **CÓ** (kèm ghi chú) |
| `❌ Chưa xác minh` | Không tìm thấy bằng chứng tồn tại | **KHÔNG — LOẠI BỎ** |

### 6.4. Sổ đăng ký tổng hợp `so_dang_ky_tltk.md`

```markdown
| # | Tác giả (Năm) | Nhóm | Xác minh | Giai đoạn tìm thấy | Trích dẫn tại section | Ghi chú |
|---|---|---|---|---|---|---|
| 1 | Tác giả (Năm) | 🏛️ | ✅ | Stage 2 | §2, §3 | Lý thuyết chính |
```

**Quy tắc cập nhật Registry:**
- Tìm được bài mới đã xác minh → thêm vào Registry + file nhóm ngay
- Trích dẫn bài trong đề cương → cập nhật cột "Trích dẫn tại section"
- Stage 5: lọc chỉ giữ `✅` và `⚠️` → format thành Danh mục TLTK

### 6.5. Tiêu chí chất lượng TLTK (kiểm tra trước Stage 5)

| Tiêu chí | Yêu cầu tối thiểu |
|---|---|
| Số lượng | ≥15 bài (lý tưởng 20–30) |
| Đa dạng nhóm | Có đủ cả 3 nhóm |
| Uy tín | ≥50% từ tạp chí Scopus/WoS |
| Cập nhật | ≥5 bài trong 3 năm gần nhất |
| Cân bằng | Có cả bài ủng hộ lẫn trái chiều |
| Nhất quán | In-text ↔ Registry khớp 100% |

---

## 7. File nhật ký `nhat_ky_nghien_cuu.md`

Ghi lại **toàn bộ quá trình tương tác** giữa Agent và NCS:

```markdown
---
title: "Nhật ký nghiên cứu"
project: "[Tên đề tài]"
---

## [YYYY-MM-DD HH:MM] Stage 1 — Socratic Scoping

**Câu hỏi 1 (Scope):** ...
**Trả lời NCS:** ...
**Câu hỏi 2 (Variables):** ...
...

**RQ cuối cùng được phê duyệt:**
- EN: Does X affect Y in the context of Z?
- VN: X có tác động đến Y trong bối cảnh Z không?

**Checkpoint GĐ1→GĐ2:** ✅ NCS đồng ý lúc HH:MM

---

## [YYYY-MM-DD HH:MM] Stage 2 — Lit Search

**Seed papers đã xác minh:**
1. Tác giả (Năm) — ✅
...

**Checkpoint GĐ2→GĐ3:** ✅ NCS đồng ý lúc HH:MM
```

---

## 8. Zotero Integration

Khi NCS yêu cầu, xuất metadata dạng **BibTeX** cho mỗi bài đã xác minh:

```bibtex
@article{AuthorYear,
  author  = {Last, First and Last2, First2},
  title   = {Title of the Paper},
  journal = {Journal Name},
  year    = {YYYY},
  volume  = {XX},
  number  = {X},
  pages   = {XXX--XXX},
  doi     = {10.XXXX/XXXXX}
}
```


---

## 9. Material Passport — Document Handoff giữa các Stages

> **Mục đích**: đảm bảo *thông tin không bị mất* khi chuyển giao giữa các giai đoạn, đặc biệt khi NCS quay lại sau nhiều ngày.

### 9.1. Vị trí

Tạo file: `de_cuong_<ten>/material_passport.md`

### 9.2. Cấu trúc

Material Passport được **cập nhật ở mỗi checkpoint** (sau mỗi stage):

```markdown
---
title: "Material Passport — [Tên đề tài]"
last_updated: YYYY-MM-DD HH:MM
current_stage: [1/2/3/4/5/6]
---

# MATERIAL PASSPORT

## Stage 1 Output (Socratic Scoping)
- **RQ tiếng Anh**: ...
- **RQ tiếng Việt**: ...
- **Y (DV)**: ...
- **X (IV chính)**: ...
- **Z (bối cảnh)**: ...
- **Loại dữ liệu**: ...
- **Mục tiêu chung**: ...
- **Mục tiêu cụ thể** (3-4):
  - 🎯1: ... → SR1
  - 🎯2: ... → SR2
  - 🎯3: ... → SR3
  - 🎯4: ... → tổng hợp Stage 5
- **Checkpoint GĐ1→GĐ2**: ✅ Pass [HH:MM YYYY-MM-DD]

## Stage 2 Output (Lit Search)
- **Số seed papers verified**: [N]
- **Phân nhóm**: 🏛️ [a] | 🔬 [b] | 🔄 [c]
- **Consensus Rate**: [%] YES, [%] NO
- **Average Effect Size**: [...]
- **Tools NCS đã dùng**: [Consensus/Elicit/NotebookLM/...]
- **Gate 2.5**: ✅ Pass — [N] verified, [M] rejected (TF/PAC/PH)
- **Checkpoint GĐ2→GĐ3**: ✅ Pass [HH:MM YYYY-MM-DD]

## Stage 3 Output (Lit Matrix & Gaps)
- **Số bài trong Matrix**: [N]
- **Coverage mục tiêu**: 🎯1 [a] bài, 🎯2 [b] bài, 🎯3 [c] bài (mỗi mục tiêu ≥2 bài)
- **3 Research Gaps**:
  1. **Methodological** (→ 🎯1): ...
  2. **Context** (→ 🎯3): ...
  3. **Variable/Mediator** (→ 🎯2): ...
- **Theoretical Foundation**: ...
- **Hypotheses** (mỗi H ↔ 1 mục tiêu): H1 (🎯1), H2 (🎯2), H3 (🎯3)
- **Checkpoint GĐ3→GĐ4**: ✅ Pass [HH:MM YYYY-MM-DD]

## Stage 4 Output (Econometrics)
- **Specifications mapping**:
  - Baseline (OLS/FE) → 🎯1
  - IV/2SLS → 🎯1 (causal)
  - Mediation → 🎯2
  - Subgroup/Interaction → 🎯3
- **Identification Strategy**: OLS / FE / IV-2SLS / DiD / RDD / PSM
- **Instruments (nếu IV)**: [Z biến công cụ]
- **Robustness Checks**: [R1, R2, R3, ...]
- **Stata code lines**: [N] dòng, [M] sections
- **Gate 4.5**: ✅ Pass — Failure modes detected: [0]
- **Checkpoint GĐ4→GĐ5**: ✅ Pass [HH:MM YYYY-MM-DD]

## Stage 5 Output (Assembly & Review)
- **Final Score**: [X]/100
- **Decision**: Accept / Minor / Major / Reject
- **Top 3 Strengths**: ...
- **Top 3 Weaknesses (must-fix)**: ...
- **DA Concession Rate**: [Z]% (target <40%)

## Stage 6 Output (Process Summary)
- **CQE Total**: [X]/600
- **AI Disclosure**: ✅ Generated

---

## Decision Log
- [HH:MM YYYY-MM-DD] [Stage X]: [Quyết định gì, NCS approve hay reject]
- ...

## Outstanding Issues / Carry-overs
- [ ] [Vấn đề chưa giải quyết, sẽ xử lý ở stage nào]
```

### 9.3. Ai cập nhật khi nào?

| Stage hoàn thành | Cập nhật mục |
|---|---|
| Stage 1 | Mục "Stage 1 Output" |
| Stage 2 + Gate 2.5 | "Stage 2 Output" |
| Stage 3 | "Stage 3 Output" |
| Stage 4 + Gate 4.5 | "Stage 4 Output" |
| Stage 5 | "Stage 5 Output" + cập nhật `current_stage: 5` |
| Stage 6 | "Stage 6 Output" + đánh dấu `current_stage: completed` |

### 9.4. Mid-Entry Recovery

Khi NCS quay lại sau nhiều ngày hoặc vào pipeline ở stage giữa:
1. Agent **đọc Material Passport ĐẦU TIÊN**
2. Xác định `current_stage` để biết đang ở đâu
3. Đọc các "Outstanding Issues" để biết việc còn dang dở
4. Hỏi NCS xác nhận trước khi tiếp tục: *"Theo Passport, bạn đang ở Stage [X]. Có thay đổi nào kể từ lần làm việc trước không?"*

---

## 10. Iron Rules

1. **Material Passport là single source of truth** giữa các phiên làm việc
2. Mỗi checkpoint **bắt buộc** cập nhật Passport
3. Khi NCS quay lại sau >24h → agent đọc Passport trước, không hỏi NCS lại từ đầu
4. Không xóa entries cũ — append decisions vào Decision Log
5. **Persist mọi tương tác substantial ngay lập tức** — xem Section 11

---

## 11. Persistence Protocol — Lưu kết quả tức thời (ANTI-AMNESIA)

> **Vấn đề thường gặp**: agent hỏi NCS nhiều thông tin (Socratic, search results, parsed papers...), parse và phân tích, **nhưng không lưu file** → đóng phiên là mất. NCS quay lại phải làm lại từ đầu.

### 11.1. Quy tắc cứng — When to persist

Agent **PHẢI** ghi file ngay sau khi (không đợi tới checkpoint):

| Trigger | Persist vào | Format |
|---|---|---|
| NCS trả lời 1 câu Socratic | `nhat_ky_nghien_cuu.md` (append) | Q + A + timestamp |
| Agent đề xuất RQ candidate | `01_tieu_de.md` + nhật ký | Markdown section |
| NCS approve RQ | `01_tieu_de.md` + `01b_muc_tieu_nghien_cuu.md` | Frontmatter `status: approved` |
| Stage 2 — NCS paste raw Consensus output | `02a_search_log.md` (append entry SR{N}) | Raw block + parsed table |
| Agent verify DOI (Three-Index) | `02a_search_log.md` cùng entry | Verification report inline |
| Agent enrich qua API (Crossref/OpenAlex…) | `tai_lieu_tham_khao/enrichment_log.json` | JSON append |
| Lit Matrix có ≥1 entry | `03_tong_quan_tai_lieu.md` (overwrite section Matrix) | Markdown table |
| Mỗi gap được xác định | `03_tong_quan_tai_lieu.md` (append) | Section gap + link bài |
| Specification mô hình mới | `05_phuong_phap.md` (append) | LaTeX block + diễn giải |
| Code snippet được agreed | `06_ma_lenh.md` (append) | Stata/R block |
| Review report 1 reviewer xong | `peer_review_report.md` (append) | Section reviewer |
| Decision của NCS (chọn A/B/C/D ở checkpoint) | `material_passport.md` Decision Log | Timestamp + decision + reason |

### 11.2. Quy tắc cứng — Format khi persist

| Quy tắc | Lý do |
|---|---|
| **Append, không overwrite** với log files (nhật ký, search log, decision log) | Giữ history đầy đủ |
| **Overwrite có version comment** cho deliverable files (Lit Matrix, mô hình) | Tránh nhân bản nội dung |
| Mỗi append có **timestamp** `[YYYY-MM-DD HH:MM]` | Audit trail |
| Mỗi append có **nguồn** (NCS / Agent / Tool name) | Phân định trách nhiệm |
| Raw input của NCS giữ **nguyên xi** trong block `> raw` hoặc fenced code | Verify lại được khi cần |
| Parsed/derived output đi kèm raw, không thay thế | Recover nếu parse sai |

### 11.3. File `02a_search_log.md` — Schema bắt buộc cho Stage 2

Đây là file mới, được agent tạo ngay khi bắt đầu Stage 2 SR1, append entry mỗi SR:

```markdown
---
title: "Search Log — [Tên đề tài]"
stage: 2
last_updated: YYYY-MM-DD HH:MM
---

# Search Log

## SR1 — Concept-Core (broad) | Tool: Consensus.app
**Timestamp:** [YYYY-MM-DD HH:MM]
**Phục vụ mục tiêu:** 🎯1
**Filter:** Economics + Q1
**Query đã chạy:** "Does PEOU and PU affect User Satisfaction with LMS in higher education?"
**Consensus Meter:** YES 62% | POSSIBLY 8% | MIXED 25% | NO 5% (n=20)

### Raw output từ NCS (paste-block, giữ nguyên)
```
[Toàn bộ khối text NCS paste vào, không edit]
```

### Parsed References (agent extract)
| # | Tác giả (Năm) | DOI | Three-Index |
|---|---|---|---|
| 1 | Alkhateeb & Abdalla (2021) | 10.4018/ijicte.2021010109 | ✅ 3/3 |
| ... | ... | ... | ... |

### Verification report
- Tổng: N bài | ✅ VERIFIED: [a] | ⚠️ PARTIAL: [b] | ❌ REJECTED: [c]
- Lý do reject: ...

### Enrichment (nếu chạy 2E)
- Crossref + OpenAlex: bổ sung Q-rank cho [N] bài
- Chi tiết: xem `tai_lieu_tham_khao/enrichment_log.json` entry SR1

---

## SR2 — Mediator/Mechanism | Tool: Consensus.app
[Cùng schema, append xuống dưới]

---

## SR3 — Context-VN | Tool: Google Scholar
[...]

---

## SR4 — Citation Network | Tool: Research Rabbit
[...]
```

### 11.4. Recovery sau crash / đóng phiên

Khi NCS quay lại giữa stage (chưa tới checkpoint), agent **PHẢI**:

1. Đọc `material_passport.md` — biết `current_stage`
2. Đọc `nhat_ky_nghien_cuu.md` — đọc 5 entries cuối để recover context conversation
3. Đọc file deliverable đang làm dở (ví dụ `02a_search_log.md` nếu đang Stage 2)
4. Tóm tắt cho NCS: *"Theo log, bạn đang ở SR{N}, đã verify {X} bài, còn dang dở {Y}. Tiếp tục từ đó nhé?"*
5. Hỏi xác nhận trước khi tiếp

### 11.5. Anti-Patterns Persistence

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| Agent parse Consensus output xong, chỉ in ra chat, không ghi file | Đóng phiên là mất, NCS phải paste lại | Ngay sau parse → append vào `02a_search_log.md` |
| Chỉ cập nhật Material Passport ở checkpoint cuối stage | Recovery giữa stage không có data | Persist sau MỖI substantial interaction |
| Overwrite log files | Mất history | Append-only cho log |
| Persist xong nhưng không báo NCS | NCS không biết đã save | Mỗi lần ghi → 1 dòng `💾 Đã lưu vào [file]` |
| Lưu parsed data mà bỏ raw | Không verify lại được khi parse sai | Luôn giữ cả raw + parsed |
