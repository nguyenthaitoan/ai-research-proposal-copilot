---
name: rpg-human-tools-guide
description: "Guides researchers on using external AI tools (Consensus, Elicit, NotebookLM, Research Rabbit) for literature search. Companion to Stage 2."
inclusion: manual
---

# RPG Human Tools Guide — Hướng dẫn NCS dùng công cụ AI cho nghiên cứu

Part of the Research Proposal Generator (RPG) suite.

> **Triết lý cốt lõi**: Mục tiêu seminar là *NCS làm chủ công cụ AI*, không phải agent làm thay.
> Agent đóng vai trò **huấn luyện viên** — hướng dẫn NCS sử dụng các công cụ AI ngoài, sau đó xác minh kết quả NCS mang về.

---

## 1. Khi nào kích hoạt skill này

Skill này là **companion skill** cho `rpg-stage2-lit-search`. Kích hoạt khi:
- NCS bước vào Stage 2 (Tìm kiếm tài liệu)
- NCS hỏi "Làm sao để tìm bài báo nhanh?"
- NCS cần tra khảo sâu một bài cụ thể (NotebookLM)
- NCS cần khám phá mạng lưới citation (Research Rabbit)

---

## 2. Bộ công cụ AI cho nghiên cứu (Phân loại theo mục đích)

### 🔍 Nhóm A — Tìm kiếm & Tổng hợp bằng chứng (Evidence Synthesis)

| Công cụ | URL | Sức mạnh | Hạn chế |
|---|---|---|---|
| **Consensus.app** | consensus.app | Tổng hợp consensus rate trên hàng triệu paper peer-reviewed; trả lời câu hỏi YES/NO/MIXED | Bias về paper tiếng Anh; chưa mạnh với Q1 economics |
| **Elicit** | elicit.com | Trích xuất tự động: methodology, sample size, findings từ PDF | Free tier giới hạn |
| **Scite.ai** | scite.ai | Phân loại citation: Supporting / Contrasting / Mentioning | Yêu cầu subscription cho tính năng đầy đủ |

### 📚 Nhóm B — Khám phá mạng lưới tài liệu (Citation Network)

| Công cụ | URL | Sức mạnh |
|---|---|---|
| **Research Rabbit** | researchrabbit.ai | Vẽ mạng lưới "earlier work / later work / similar work" từ 1 paper seed |
| **Connected Papers** | connectedpapers.com | Visualization mạng lưới citation theo cluster |
| **Litmaps** | litmaps.com | Theo dõi update tài liệu mới khi có paper trích dẫn seed paper |

### 🔬 Nhóm C — Database học thuật (Verification)

| Công cụ | URL | Vai trò |
|---|---|---|
| **Semantic Scholar** | semanticscholar.org | Index AI-powered, có TLDR tự động |
| **OpenAlex** | openalex.org | Open database, miễn phí, có API |
| **Crossref** | crossref.org | DOI registry chính thức |
| **Google Scholar** | scholar.google.com | Coverage rộng nhất, Advanced Search powerful |

### 📖 Nhóm D — Đọc sâu & Tra khảo (Deep Reading) — **QUAN TRỌNG**

| Công cụ | URL | Sức mạnh |
|---|---|---|
| **NotebookLM** | notebooklm.google.com | Upload PDF → hỏi đáp grounded trong source, tạo study guide, podcast |
| **ChatPDF** | chatpdf.com | Đơn giản, hỏi đáp 1 PDF |
| **Humata** | humata.ai | Hỗ trợ multiple PDFs, trích dẫn dòng cụ thể |

---

## 3. Workflow chuẩn cho Stage 2 (Human-in-the-loop)

```mermaid
graph LR
    A[Agent đề xuất<br/>search strategy] --> B[NCS tự tìm trên<br/>Consensus / Elicit]
    B --> C[NCS upload PDF lên<br/>NotebookLM để tra khảo]
    C --> D[NCS trả về danh sách<br/>seed papers + ghi chú]
    D --> E[Agent xác minh<br/>Three-Index Triangulation]
    E --> F{Pass<br/>Integrity Gate?}
    F -->|Có| G[Tiếp tục Stage 3]
    F -->|Không| B
```

---

## 4. Hướng dẫn cụ thể từng công cụ (kèm Walkthrough Script)

> **Cách dùng section này**: Khi NCS chọn 1 tool, agent **paste walkthrough script tương ứng** vào chat — **tùy biến** các phần `[...]` từ RQ và biến cụ thể của NCS.

---

### 4.1. Consensus.app — Tìm consensus rate nhanh

**Khi nào dùng:** muốn biết "Đa số nghiên cứu có ủng hộ giả thuyết của tôi không?"

#### 📝 Walkthrough Script (agent paste vào chat)

```markdown
🔍 **Hướng dẫn dùng Consensus.app — Từng bước**

## Bước 1 — Truy cập và đặt câu hỏi

1. Mở trình duyệt → vào **consensus.app**
2. Đăng nhập (Google account hoặc email)
3. Nhập **lần lượt 3 câu hỏi** sau vào ô search (copy-paste từng câu):

🔎 **Câu hỏi 1** (về biến X chính → Y):
```
Does [X] affect [Y] in [context]?
```

🔎 **Câu hỏi 2** (về cơ chế / mediator):
```
Does [mediator/mechanism] mediate the effect of [X] on [Y]?
```

🔎 **Câu hỏi 3** (về variable phụ / moderator):
```
Does [secondary IV / moderator] affect [Y]?
```

## Bước 2 — Đọc kết quả cho MỖI câu hỏi

Với mỗi câu hỏi, ghi lại:
- **Consensus Meter**: % YES / NO / MIXED
- **Số bài**: n = ?
- **Top 3–5 paper** có relevance cao nhất → copy DOI hoặc tên đầy đủ

## Bước 3 — Output cần mang về cho tôi

Sau khi quét xong 3 câu hỏi, gửi cho tôi bảng theo format này:

```
Câu 1: "Does [X] affect [Y]?"
→ Consensus: [X]% YES / [Y]% NO / [Z]% MIXED (n=...)
→ Paper 1: [Tác giả, năm, tên bài, DOI nếu có]
→ Paper 2: ...

Câu 2: "Does [mediator] mediate...?"
→ Consensus: ...
→ Paper 1: ...

Câu 3: "Does [moderator] affect [Y]?"
→ Consensus: ...
→ Paper 1: ...
```

⏳ **Bây giờ hãy mở Consensus.app và bắt đầu tìm.** Khi bạn có kết quả, paste vào đây — tôi sẽ xác minh DOI qua Three-Index Triangulation và phân nhóm tài liệu.

> 💡 **Mẹo**: dùng filter "Peer-reviewed only" để lọc chất lượng. Filter Study Type = "RCT" / "Meta-analysis" cho bài có power thống kê cao.
```

#### ⚙️ Quy tắc tùy biến cho Consensus

| Phần | Tùy biến từ |
|---|---|
| **Câu 1** | RQ chính (Does X affect Y?) |
| **Câu 2** | Mediator/mechanism từ theory ở Stage 1 (nếu có) |
| **Câu 3** | Biến điều tiết / biến phụ thứ 2 (nếu có) |
| Format câu | Phải là **YES/NO question** — Consensus chỉ hoạt động tốt với câu hỏi nhị phân |

---

### 4.2. Google Scholar — Tìm kiếm rộng + download PDF

**Khi nào dùng:** muốn coverage rộng nhất, đặc biệt cho bài cũ và bài tiếng Việt

#### 📝 Walkthrough Script

```markdown
🔍 **Hướng dẫn dùng Google Scholar — Từng bước**

## Bước 1 — Truy cập

Mở **scholar.google.com** (không cần đăng nhập, nhưng nên đăng nhập Google để lưu Library)

## Bước 2 — Chạy 4 query đã đề xuất

Copy-paste lần lượt **4 query** (từ Bước 1 của agent) vào ô search.

Với mỗi query:
1. Lọc theo năm (cột trái) → "Since 2020" hoặc "Custom range: 2020–2026"
2. Sort by "Date" để xem bài mới nhất
3. Click "Cited by [N]" để xem citation count
4. Click "All [N] versions" → tìm version có PDF free

## Bước 3 — Mẹo Advanced Search

```
# Cụm từ chính xác
"learning management system" "user satisfaction"

# Loại trừ chủ đề không liên quan
"machine learning" -healthcare -medical

# Tìm bài của tác giả cụ thể
author:"Davis" "technology acceptance"

# Trong tạp chí cụ thể
source:"Computers & Education"

# Khoảng năm
"endogeneity" 2020..2026
```

## Bước 4 — Mỗi bài quan tâm → lưu BibTeX

1. Click ❞ icon dưới mỗi kết quả
2. Chọn **BibTeX**
3. Copy đoạn @article{...} vào file riêng

## Bước 5 — Output mang về

Gửi cho tôi:
- Danh sách 8–15 bài có DOI (ưu tiên Q1/Q2 journals)
- Citation count cho mỗi bài
- BibTeX block cho từng bài (giúp tôi verify nhanh)

> 💡 **Mẹo**: Bật **Google Scholar alerts** cho từ khóa chính → email khi có bài mới.
```

---

### 4.3. NotebookLM — Tra khảo sâu (CỐT LÕI) 🌟

**Khi nào dùng:**
- Đã có 3–10 PDF paper seed
- Muốn hiểu sâu lập luận, methodology
- Cần đối chiếu nhiều paper để tìm gap

#### 📝 Walkthrough Script

```markdown
🔍 **Hướng dẫn dùng NotebookLM — Từng bước**

> **NotebookLM là công cụ quan trọng nhất** vì nó cho phép bạn *thực sự đọc* và *hỏi đáp grounded* với paper. Mọi câu trả lời đều có **trích dẫn dòng cụ thể** trong PDF — không bịa.

## Bước 1 — Tạo notebook

1. Mở **notebooklm.google.com** (cần Google account)
2. Click **"+ New notebook"**
3. Đặt tên theo đề tài: *"[Tên đề tài viết tắt] - Lit Review"*

## Bước 2 — Upload sources

1. Click **"Add sources"**
2. Upload **đa nguồn** (tối đa 50/notebook):
   - PDF paper (drag & drop)
   - Google Docs
   - Website URL
   - Text dán trực tiếp
3. Đợi index (~1 phút/PDF)

> ⚠️ **Lưu ý**: Chỉ upload paper bạn có quyền truy cập hợp pháp.

## Bước 3 — Hỏi đáp grounded (4 câu hỏi tôi gợi ý)

Trong chat panel bên phải, hỏi lần lượt 4 câu sau (đã tùy biến cho RQ của bạn):

🔎 **Câu 1 — Method comparison**:
```
Các paper này dùng phương pháp gì để [đo lường Y / xử lý nội sinh / kiểm định H1]?
Liệt kê dạng bảng so sánh.
```

🔎 **Câu 2 — Effect size**:
```
So sánh effect size giữa các bài. Bài nào báo cáo coefficient cao nhất / thấp nhất cho [X → Y]?
Trích dẫn cụ thể số liệu và section.
```

🔎 **Câu 3 — Limitations**:
```
Tổng hợp các hạn chế (limitations) mà từng tác giả tự thừa nhận.
Đâu là hạn chế chung được nhiều bài cùng đề cập?
```

🔎 **Câu 4 — Gap discovery**:
```
Theo bạn, dựa vào limitations và bối cảnh nghiên cứu, đâu là gap chưa được lấp ở [bối cảnh Việt Nam / [Z]]?
```

## Bước 4 — Khai thác Studio (3 deliverables tự động)

### (a) **Study Guide**
- "Studio" panel → "Study guide"
- NotebookLM tạo: glossary, FAQ, key concepts
- 💾 Lưu vào Drive để ôn lại

### (b) **Briefing Doc**
- "Studio" → "Briefing doc"
- 1-page tóm tắt high-level toàn bộ nguồn
- 📤 Phù hợp gửi thầy hướng dẫn

### (c) **Audio Overview** (Podcast) 🎧
- "Studio" → "Audio Overview"
- 2 host AI thảo luận paper bằng giọng tự nhiên (~15 phút)
- 🎧 Hữu ích: nghe khi đi đường, củng cố kiến thức

## Bước 5 — Pin notes quan trọng

- Mỗi câu trả lời hay → click "**Save to note**"
- Notes tự động lưu trong notebook
- Cuối session → export notes vào `nhat_ky_nghien_cuu.md`

## Bước 6 — Output mang về

Gửi cho tôi:
1. **5–10 câu trả lời quan trọng** (kèm citation số dòng từ NotebookLM)
2. **Briefing Doc** (export PDF)
3. **Pinned notes** → tôi sẽ tích hợp vào Lit Matrix Stage 3

> ⚠️ **Cảnh báo NotebookLM**:
> - Dù có grounding, NotebookLM **vẫn có thể hiểu sai** ngữ cảnh.
> - Luôn **đối chiếu** câu trả lời với đoạn được trích dẫn (click vào footnote số).
> - Không tin tuyệt đối podcast — vẫn phải đọc abstract gốc.
```

#### ⚙️ Quy tắc tùy biến cho NotebookLM

| Phần | Tùy biến từ |
|---|---|
| 4 câu hỏi mẫu | Y (DV), X (IV), bối cảnh Z, identification strategy dự kiến |
| Tên notebook | Lấy từ tên thư mục project (`de_cuong_<ten>`) |

---

### 4.4. Research Rabbit — Khám phá mạng lưới citation 🌐

**Khi nào dùng:** đã có 1–2 seed paper "must-cite", muốn:
- Tìm paper nền tảng đứng trước (Earlier Literature)
- Tìm paper mới mở rộng (Later Literature)
- Tìm paper tương tự (Similar Work)
- Theo dõi tác giả đầu ngành (Suggested Authors + Follow Author)

> 📖 **Chuẩn seminar**: `tai_lieu_seminar/researchrabbit_guide.md` — đặc biệt phần đọc đồ thị (X=time, Y=citations, size=influence) và cảnh báo Filter Bubble.

#### 📝 Walkthrough Script

```markdown
🔍 **Hướng dẫn dùng Research Rabbit — Từng bước**

## Bước 1 — Tạo collection

1. Truy cập **app.researchrabbit.ai** (free 100%, không giới hạn — cần account)
2. Sidebar trái → **Collections** → **New Collection** → đặt tên *"[Tên đề tài] - Citation Map"* → **Create**

## Bước 2 — Connect Zotero (BẬT NGAY, sync 2 chiều)

> Bước này tiết kiệm hàng giờ về sau — đừng skip.

1. Click avatar góc trên phải → **Integrations**
2. Click **Connect Zotero** → cấp quyền truy cập
3. Mỗi bài bạn add vào RR Collection sẽ **tự động** xuất hiện trong Zotero collection cùng tên (kèm metadata + PDF link nếu có)

## Bước 3 — Add seed papers

1. Click **Add Papers** trong Collection
2. Nhập tiêu đề/DOI của 1-2 seed paper "must-cite" (từ SR1-3)
3. Click **Add To Collection** — bài chuyển sang dạng nút **màu cam** trên đồ thị

> ⚠️ **Tránh Filter Bubble**: chủ động add **cả bài quan điểm trái chiều** vào seed (ví dụ: bài YES + bài NO trong Consensus Meter). Khi đó RR sẽ vẽ ≥2 cluster — vàng cho phân tích heterogeneity.

## Bước 4 — Khám phá 4 hướng mạng lưới

### (a) **Similar Work** 🔄
- Click "Similar Work" trong panel
- Cluster bài cùng chủ đề (dùng cả citations + references chung)
- Hữu ích để tìm bài method khác / quan điểm khác → nhóm 🔄

### (b) **Earlier Literature** ⏪ (References)
- Click "Earlier Literature"
- Quét NGƯỢC thời gian → bài "đặt nền móng" được trích dẫn nhiều
- Ví dụ Kinh tế: Tiebout (1956), Mincer (1974) — bài foundational lĩnh vực

### (c) **Later Literature** ⏩ (Citations)
- Click "Later Literature"
- Quét XUÔI thời gian → bài extension/method mới
- Filter theo năm 2023-2026 → nhóm 🔬 Tiên phong

### (d) **These Authors + Suggested Authors** 👥
- Click "These Authors" → xem tác giả của các bài trong Collection
- Click "Suggested Authors" → tác giả có mạng lưới đồng tác giả/chủ đề trùng
- Click vào 1 author → **Follow Author** → email alert khi họ publish bài mới
- 💡 Cách nhanh tìm "ngôi sao" của ngành

## Bước 5 — Đọc đồ thị (Visual Graph)

> Đây là điểm đắt nhất của RR. Đọc đúng = thấy được dòng chảy học thuật.

| Yếu tố đồ thị | Ý nghĩa |
|---|---|
| **Trục X** (trái → phải) | Năm xuất bản — mới hơn ở bên phải |
| **Trục Y** (dưới → trên) | Số citations — càng cao càng influential |
| **Kích thước nút** | Tỷ lệ với số citations |
| **Màu cam** + 🐰 icon | Seed paper bạn đã add |
| **Màu trắng/xám** | Bài liên quan / RR gợi ý |
| **Mũi tên** | Quan hệ trích dẫn trực tiếp (click 1 nút để highlight) |

→ Bài ở **góc trên trái** (cũ + nhiều citations) = **foundational** (must-cite cho 🏛️).
→ Bài ở **góc trên phải** (mới + nhiều citations) = **influential recent** (cho 🔬).

## Bước 6 — Add bài hay vào Collection

1. Click thẻ bài viết ở cột trái (hoặc nút trên đồ thị)
2. Click **Add to Collection** — bài chuyển màu cam, đồ thị tự cập nhật
3. RR tinh chỉnh thuật toán → gợi ý chính xác hơn ở vòng sau

## Bước 7 — Export (nếu chưa Connect Zotero)

- **Export → BibTeX** → file `.bib` cho LaTeX/Overleaf
- **Export → CSV** → mở Excel để bắt đầu Lit Matrix Stage 3
- **Export → RIS** → import Zotero/Mendeley

> 💡 Nếu đã Connect Zotero ở Bước 2 → skip Export (Zotero đã có sẵn).

## Bước 8 — Output mang về

```
- Visualization screenshot mạng lưới (PNG) — 1-2 cluster đồng quan điểm vs trái chiều
- Danh sách 10-20 paper với DOI, phân theo:
  • Earlier Literature (foundational — góc trên trái)
  • Later Literature (recent extensions — góc trên/giữa phải)
  • Similar Work (alternative perspectives)
  • Suggested Authors đáng follow
- Sync trạng thái Zotero (collection đã có N bài chưa)
```

> 💡 **Mẹo Filter Bubble**: nếu đồ thị chỉ có 1 cluster duy nhất → bạn đang trong "echo chamber". Add ngay 1 bài có quan điểm trái chiều (từ Consensus với tag NO/MIXED) → RR sẽ vẽ thêm cluster thứ 2.
> 💡 **Author Tracking**: Follow 2-3 author đầu ngành (ví dụ Davis cho TAM, Mincer cho returns to schooling) → đề tài luôn cập nhật.
```

#### ⚙️ Quy tắc tùy biến cho Research Rabbit

| Phần | Tùy biến từ |
|---|---|
| Tên Collection | `[Tên đề tài viết tắt] - Citation Map` |
| Seed papers | 1-2 bài VERIFIED từ SR1-3, **+1 bài quan điểm trái chiều** (chống filter bubble) |
| Suggested Authors để follow | Tác giả có ≥2 bài trong "These Authors" hoặc tác giả foundational từ Earlier Literature |

---

### 4.5. Elicit — Trích xuất methodology hàng loạt

**Khi nào dùng:** cần xây Literature Matrix Stage 3 nhanh khi đã có ≥10 paper

#### 📝 Walkthrough Script

```markdown
🔍 **Hướng dẫn dùng Elicit — Từng bước**

## Bước 1 — Truy cập và tạo workflow

1. Mở **elicit.com** (cần account, có free tier)
2. Click **"+ New"** → chọn **"Find Papers"** workflow

## Bước 2 — Nhập research question

> ⚠️ Elicit hoạt động tốt nhất với **full sentence question**, không phải keyword.

Nhập:
```
[Paste RQ tinh chỉnh từ Stage 1]
```

Ví dụ: *"Does extended TAM affect user satisfaction with LMS in higher education?"*

## Bước 3 — Chọn các cột trích xuất

Chọn các cột Elicit nên trích xuất tự động (mặc định 4, có thể thêm):

- ✅ Main findings
- ✅ Methodology
- ✅ Sample size
- ✅ Outcomes measured
- ✅ Limitations
- 🔧 Custom column: *"Effect size for [X → Y]"*
- 🔧 Custom column: *"Country / Context"*
- 🔧 Custom column: *"Econometric estimator (OLS, FE, IV...)"*

## Bước 4 — Chạy và mở rộng

1. Elicit chạy → trả về bảng ~10–20 papers
2. Click **"Find more like this paper"** trên paper hay → mở rộng kết quả
3. Click **"Summarize"** để có TLDR đa-paper

## Bước 5 — Export CSV

1. Click **"Export"** → **"CSV"**
2. Mở trong Excel / Google Sheets

## Bước 6 — Output mang về

```
File CSV với schema:
| Title | Authors | Year | Methodology | Sample | Country | Estimator | Findings | Effect Size | Limitations |
```

Gửi file CSV (hoặc paste table) cho tôi → tôi sẽ:
- Verify DOI từng bài qua Three-Index
- Tích hợp vào Literature Matrix Stage 3

> 💡 **Mẹo**: Free tier giới hạn ~5 cột custom. Nếu cần thêm, dùng filter "Has full text" để Elicit đọc PDF chi tiết hơn.
```

---

### 4.6. So sánh khi nào dùng tool nào

| Tình huống | Tool nên dùng | Thời gian ước tính |
|---|---|---|
| Mới bắt đầu, chưa biết consensus rate | **Consensus.app** | 15–30 phút |
| Có 1–2 seed paper, cần mở rộng + tìm foundational + theo dõi tác giả | **Research Rabbit** | 30–60 phút |
| Có 5+ PDF, cần đọc sâu để tìm gap | **NotebookLM** | 1–3 giờ |
| Có 10+ paper, cần xây Lit Matrix | **Elicit** | 30–60 phút |
| Cần coverage tiếng Việt / bài cũ | **Google Scholar** | 30–60 phút |
| Cần đồng bộ tự động citation về Zotero | **Research Rabbit + Zotero Connect** | 5 phút setup, vĩnh viễn dùng được |

> 🎯 **Workflow khuyến nghị (theo `consensus_guide.md` + `researchrabbit_guide.md`)**:
> Consensus (lọc Q1/Economics) → Zotero (lưu seed) → **Research Rabbit (Connect Zotero, mapping mạng lưới)** → NotebookLM (đọc sâu) → Elicit (Lit Matrix) → Google Scholar (bài còn thiếu / tiếng Việt).

---

## 5. Rubric đánh giá tài liệu trước khi đem về

NCS tự kiểm tra trước khi chuyển bài cho agent xác minh:

| Tiêu chí | Đạt nếu |
|---|---|
| **Có DOI?** | Có link doi.org hoặc URL bền vững |
| **Tạp chí Q1/Q2?** | Tra Scimagojr.com → quartile ≤Q2 |
| **Peer-reviewed?** | Không phải preprint, working paper, blog |
| **Liên quan trực tiếp?** | Có ít nhất 2 keyword khớp với RQ |
| **Đọc được abstract?** | Open access hoặc có truy cập institutional |

Nếu ≥3/5 → đem về cho agent xác minh.

---

## 6. Workflow tổng kết: NCS làm gì, Agent làm gì

| Công đoạn | NCS (con người) | Agent (AI) |
|---|---|---|
| Định hướng search | ✅ Quyết định scope | Đề xuất keyword, query |
| Tìm kiếm trên Consensus/Elicit | ✅ **Tự làm** | Hướng dẫn cách dùng |
| Đọc sâu PDF | ✅ **Tự làm với NotebookLM** | Đề xuất câu hỏi cho NotebookLM |
| Ghi chú, pin highlight | ✅ **Tự làm** | — |
| Phân nhóm 🏛️/🔬/🔄 | NCS đề xuất, agent xác nhận | Tư vấn tiêu chí |
| **Xác minh DOI** | — | ✅ Three-Index Triangulation |
| **Phân loại hallucination** | — | ✅ 5-type taxonomy |
| Xây Literature Matrix | NCS điền dữ liệu | Tạo template, kiểm tra schema |
| Quyết định Research Gap | ✅ NCS quyết định | Phản biện Socratic |

---

## 7. Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| Agent tự tìm bài thay NCS | NCS không học cách dùng tool | Hướng dẫn, NCS tự làm |
| NCS tin tuyệt đối tóm tắt của Consensus | Bias xác nhận | Đối chiếu với NotebookLM grounded |
| Bỏ qua xác minh DOI | Hallucinated citation lọt vào | Agent **phải** chạy Three-Index |
| Upload paper bản quyền lên NotebookLM trái phép | Vi phạm copyright | Chỉ upload paper truy cập hợp pháp |
| Dựa hoàn toàn vào podcast NotebookLM | Hiểu sai sắc thái | Vẫn phải đọc abstract gốc |
| **RR Collection chỉ có seed cùng quan điểm** | Filter Bubble — Lit Matrix Stage 3 thiếu nhóm 🔄 | Add **bài YES + bài NO/MIXED** từ Consensus làm seed → RR vẽ ≥2 cluster |
| **Bỏ qua Connect Zotero trong RR** | Mỗi lần thêm bài phải re-export thủ công | Bật **Integrations → Connect Zotero** ngay khi tạo Collection |
| **Đọc đồ thị RR mà không hiểu trục** | Bỏ sót bài foundational ở góc trên trái | X=time, Y=citations, size=influence; góc trên trái = must-cite cho 🏛️ |
| **Không Follow Author đầu ngành** | Đề tài lạc hậu khi có bài mới | Follow 2-3 author Suggested → email alert tự động |
