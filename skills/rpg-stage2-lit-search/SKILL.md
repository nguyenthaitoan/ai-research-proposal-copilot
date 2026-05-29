---
name: rpg-stage2-lit-search
description: "Coaches the researcher through human-driven literature search using Consensus, Elicit, Google Scholar, and NotebookLM. Verifies citations. Use after RQ is approved."
inclusion: manual
---

# RPG Stage 2 — Literature Search & Verification (Human-in-the-Loop)

Part of the Research Proposal Generator (RPG) suite.

> **Triết lý cốt lõi của Stage 2**: NCS **TỰ TÌM** tài liệu bằng các công cụ chuyên dụng (Consensus, Elicit, NotebookLM...), agent đóng vai trò **huấn luyện viên + người xác minh**.
> Đây là khác biệt căn bản với agent-driven approach: mục tiêu là NCS **làm chủ công cụ AI**.

---

## Trigger

RQ **và Mục tiêu nghiên cứu** (3-4 mục tiêu cụ thể từ Bước 3b) đã được tinh chỉnh và phê duyệt từ Stage 1 (`rpg-stage1-socratic-scoping`).

> ⚠️ Nếu Stage 1 chưa derive Objectives → quay lại Stage 1 Bước 3b trước khi bắt đầu Stage 2. Search không có objectives = scope drift.

---

## Phân công vai trò (RACI)

| Hoạt động | NCS | Agent |
|---|---|---|
| Đề xuất search strategy & keywords | C | **R** |
| Hướng dẫn dùng Consensus/Elicit/NotebookLM | I | **R** (active) |
| **Tìm bài** trên Consensus, Google Scholar, Elicit | **R** | C |
| **Đọc PDF sâu** với NotebookLM | **R** | C |
| **Phân loại nhóm** 🏛️/🔬/🔄 | **R** (đề xuất) | A (xác nhận) |
| **Xác minh DOI** (Three-Index Triangulation) | I | **R** |
| **Phân loại hallucination** (5-type) | I | **R** |
| Cập nhật Reference Registry | C | **R** |

> **R**=Responsible, **A**=Accountable, **C**=Consulted, **I**=Informed

---

## ⚠️ Drip-feed Protocol — Quy tắc CHỐNG QUÁ TẢI (đọc trước khi bắt đầu)

Stage 2 có nhiều thao tác (chọn venue, chạy query, lọc kết quả, copy bài, gửi về…). Nếu agent dump tất cả cùng lúc, NCS sẽ "đơ".

> 💾 **Persistence**: mọi raw output NCS gửi (Consensus paste-block, Scholar list, RR collection…), parsed references, verification results, và enrichment đều **PHẢI** được persist vào `02a_search_log.md` ngay khi nhận, không đợi tới checkpoint. Schema xem `#rpg-file-structure` Section 11.3.

**Quy tắc cứng** — agent **PHẢI** tuân thủ:

1. **Một micro-step / một turn**. Mỗi turn agent chỉ phát **1** trong 5 micro-step:
   - 📍 **Tìm ở đâu?** (venue + URL + filter)
   - 🔑 **Từ khóa tìm là gì?** (1 query đã tùy biến)
   - 📤 **Sao chép & gửi lại thế nào?** (1 template output ngắn)
   - 💾 **Lưu vào Zotero** (build thư viện cá nhân để dùng cho cả luận án)
   - 🤖 **Agent Enrichment** (optional — agent chạy public APIs để mở rộng/bổ sung metadata)
2. **Chờ NCS xác nhận** ("OK", "đã mở", "đã có kết quả") trước khi gửi micro-step kế tiếp.
3. **KHÔNG dump cả walkthrough** trong `#rpg-human-tools-guide` Section 4 — nó là tài liệu **backstage** để agent tham khảo, không phải để paste nguyên vào chat.
4. **Một Search Request (SR) trọn vẹn** = 4 micro-step bắt buộc (A→D) + 1 optional (E). Hoàn tất 1 SR → verify → mới đề nghị SR kế tiếp.
5. **Tối đa 4 SR/Stage** (broad / mechanism / context / network). Đừng "khám phá" thêm nếu đã đủ ≥10 bài VERIFIED.
6. **Micro-step 2E KHÔNG thay thế NCS tự tìm** — chỉ chạy *sau* khi NCS đã hoàn tất 2A→2D, và chỉ để mở rộng/verify, không tự sinh seed papers.

> 💡 **Phép thử nhanh**: nếu output của agent dài hơn ~25 dòng (riêng 2D có thể tới ~40 dòng vì cần setup Zotero) hoặc có ≥2 bullet "hãy làm cả X và Y không tuần tự" → đang vi phạm drip-feed. Cắt bớt.

---

## Protocol

### Bước 1 — Agent giới thiệu Search Plan (TỔNG QUAN NGẮN, KHÔNG DUMP QUERY)

Agent **chỉ** nêu danh sách tên Search Request (≤4 dòng), **map mỗi SR với 1 mục tiêu cụ thể từ Stage 1**, và hỏi NCS bắt đầu cái nào. **Tuyệt đối không** in 4 query đầy đủ + bảng synonyms + danh sách 5 tools cùng lúc.

> 💾 **Persist trước khi gửi micro-step đầu tiên**: tạo file `02a_search_log.md` với frontmatter (xem `#rpg-file-structure` 11.3). Báo NCS: `💾 Đã tạo 02a_search_log.md — sẽ append entry sau mỗi SR.`

#### 📝 Script Template — Agent nói gì ở Bước 1

```markdown
🚀 **STAGE 2 — Lit Search (Human-in-the-Loop, drip-feed)**

> Triết lý: **bạn tự tìm bài**, tôi đề xuất chiến lược và xác minh. Để không quá tải, ta đi **từng yêu cầu tìm kiếm một** (Search Request — SR).

Dựa trên RQ và **4 mục tiêu cụ thể** từ Stage 1, mỗi SR sẽ phục vụ 1 mục tiêu:

| # | Search Request | Phục vụ mục tiêu | Tool gợi ý |
|---|---|---|---|
| SR1 | **Concept-Core (broad)** | 🎯 Mục tiêu 1 — Đo lường tác động X→Y | Consensus.app |
| SR2 | **Mediator/Mechanism** | 🎯 Mục tiêu 2 — Phân tích cơ chế truyền dẫn | Consensus.app |
| SR3 | **Context-specific** (VN / Đông Nam Á) | 🎯 Mục tiêu 3 — Kiểm định heterogeneity bối cảnh | Google Scholar |
| SR4 | **Citation network** (mở rộng) | Hỗ trợ chéo cả 3 mục tiêu — tránh bỏ sót | Research Rabbit |

> 📌 Mục tiêu 4 (đề xuất hàm ý) sẽ tổng hợp ở Stage 5, không cần SR riêng.

Mỗi SR ta đi qua **4 micro-step bắt buộc**: 📍 Tìm ở đâu → 🔑 Từ khóa → 📤 Sao chép kết quả → 💾 Lưu Zotero.
Có thêm **1 micro-step optional** 🤖 Agent Enrichment (mở rộng metadata qua public APIs) — chạy *sau* 2D nếu bạn muốn.
**Tôi sẽ gửi từng micro-step một**, bạn xác nhận xong mới gửi cái kế.

▶️ **Bắt đầu SR1** nhé? (gõ "OK" hoặc "đổi thứ tự" / "bỏ SR nào")
```

#### ⚙️ Quy tắc Bước 1

| Phần | Yêu cầu |
|---|---|
| Bảng SR | **≤4 hàng**, **không** có query cụ thể, **không** có bảng synonyms |
| Tool gợi ý | 1 tool/SR (mặc định: SR1-2 = Consensus, SR3 = GScholar, SR4 = Research Rabbit) |
| Câu hỏi cuối | **1 câu** xác nhận bắt đầu SR1 — không hỏi nhiều thứ cùng lúc |

---

### Bước 2 — Drip-feed cho TỪNG Search Request (4 bắt buộc + 1 optional / SR)

Sau khi NCS xác nhận bắt đầu SR (ví dụ SR1), agent đi **tuần tự** 2A → 2B → 2C → 2D, và 2E nếu NCS muốn enrichment. **Mỗi micro-step = 1 turn riêng biệt**.

#### 🔹 Micro-step 2A — 📍 Tìm ở đâu? (Venue)

Agent **chỉ** gửi:
- Tên tool + URL
- 1 hành động cụ thể (mở, đăng nhập)
- Tối đa **2 filter** quan trọng (theo `tai_lieu_seminar/consensus_guide.md`)
- 1 câu hỏi xác nhận

```markdown
📍 **SR1 — Micro-step A: Tìm ở đâu?**

- Tool: **Consensus.app**
- URL: https://consensus.app
- Hành động: Mở tab mới → đăng nhập (Google account hoặc email).
- 2 filter cần bật **trước khi search**:
  1. **Fields of study** = `Economics` (loại bài y tế / sinh học không liên quan)
  2. **Journal Rank** = `Q1` (hoặc Q1+Q2 nếu kết quả quá ít)

▶️ Đã mở Consensus và bật xong 2 filter? Báo "**OK**" để tôi gửi keyword.
```

> 💡 **Tùy biến**: nếu RQ không thuộc Economics, agent thay `Fields of study` cho phù hợp (Education, Public Health, …) — vẫn 2 filter.

#### 🔹 Micro-step 2B — 🔑 Từ khóa tìm là gì?

Sau khi NCS xác nhận, agent gửi **đúng 1 query đã tùy biến** từ RQ. Khuyến khích **method-keyword combo** để Consensus ưu tiên bài có identification mạnh.

```markdown
🔑 **SR1 — Micro-step B: Từ khóa**

Copy-paste **chính xác** câu hỏi sau vào ô search Consensus:

> Does [X cụ thể từ RQ] affect [Y cụ thể từ RQ] in [bối cảnh]?

Sau khi có kết quả:
1. Đọc **Consensus Meter** ở đầu trang (4 nhãn: YES / POSSIBLY / MIXED / NO)
2. Click **Copilot** → bật **AI Summary** + **Context Table**
3. Xem **5–10 paper** đầu (đã được Consensus xếp theo relevance)

▶️ Đã thấy Consensus Meter và 5–10 paper? Báo "**có rồi**" để tôi gửi format gửi kết quả về.
```

> ⚙️ **Tùy biến bắt buộc**: agent thay `[X]`, `[Y]`, `[bối cảnh]` bằng giá trị thực tế từ Stage 1. Nếu để literal `[X]` → vi phạm.
> 💡 **Method-keyword combo (khi bài quá generic)**: thêm 1 trong các từ — `instrumental variables`, `difference-in-differences`, `regression discontinuity`, `meta-analysis` — để lọc bài causal-identification.
> 💡 Nếu kết quả <5 bài: agent gửi **1 synonym thay thế** ở turn kế (vẫn 1 thay đổi/turn).

#### 🔹 Micro-step 2C — 📤 Sao chép & gửi lại thế nào?

**KEY INSIGHT**: Consensus xuất hiện ở 2 dạng — **text copy được** (Synthesis + headings + table + References) và **hình ảnh** (Consensus Meter, các Figure). Vì thế chia 2C thành 2 hành động nhỏ.

```markdown
📤 **SR1 — Micro-step C: Gửi kết quả về cho tôi**

Có **2 việc** cần làm (≤2 phút):

## C1 — Copy text Synthesis + References

1. Quét chọn **toàn bộ** từ tiêu đề Synthesis (đoạn dài có inline citations) đến hết phần **References** ở cuối.
2. Copy → paste vào chat **nguyên xi** (không cần biên tập). Tôi sẽ tự parse References → trích xuất DOI.

## C2 — Báo cáo Consensus Meter (vì là hình, không copy được)

Nhìn **Consensus Meter** trên đầu trang (figure), gõ 1 dòng theo format:

```
Meter (n=__): YES __% | POSSIBLY __% | MIXED __% | NO __%
```

> 💡 Nếu Meter có ít hơn 4 nhãn (ví dụ chỉ YES/MIXED/NO), điền 0% cho nhãn thiếu.
> 💡 Optional: chụp screenshot Meter + Context Table → kéo vào chat. Tôi đọc được hình.

## C3 (optional) — Bảng quan hệ / Context Table

Nếu Copilot xuất hiện **bảng so sánh** (Context Table — bối cảnh, method, kết quả), copy nguyên bảng vào chat. Đây là vàng cho phân tích heterogeneity ở Stage 3.

▶️ Khi paste xong, tôi sẽ:
1. Parse References → trích DOI từng bài
2. Chạy Three-Index Triangulation
3. **Paraphrase** Synthesis (không quote nguyên — Consensus có copyright)
```

> ⚠️ **Copyright của Consensus**: synthesis text là `© Consensus NLP, Inc. — personal, non-commercial use only`. Agent **KHÔNG** được copy nguyên synthesis vào file `02_gioi_thieu.md` hay bất kỳ deliverable nào. Phải paraphrase và **cite Consensus là tool** (không cite như primary source) — primary source là các paper trong References.

#### 🤖 Cách agent XỬ LÝ raw text từ Consensus (backstage)

Khi NCS paste khối text Consensus, agent xử lý theo 4 bước **bên trong** (không in workflow này ra cho NCS):

1. **Persist raw ngay**: append vào `02a_search_log.md` block `### Raw output từ NCS` của entry SR{N} hiện tại — **trước khi parse**. Đây là quy tắc quan trọng nhất: nếu parse sai, vẫn recover được từ raw.
2. **Tách References** — phần dưới heading `References` chứa các entry `Author (Year). Title. Journal. DOI`. Trích xuất:
   - Authors, Year, Title, Journal
   - DOI (cả dạng `10.xxxx/...` lẫn `https://doi.org/10.xxxx/...` — normalize về `10.xxxx/...`)
3. **Cross-reference với inline citations** — synthesis có dạng `(Alkhateeb & Abdalla, 2021)`, `(Chuenyindee et al., 2022)`. Map mỗi inline citation về entry trong References.
4. **Trích quan hệ từ bảng / heading** — heading như "Ảnh hưởng trực tiếp", "Ảnh hưởng gián tiếp qua ý định" + bảng quan hệ → mỗi quan hệ X→Y kèm danh sách paper.
5. **Verify** — chạy Three-Index Triangulation cho **mọi DOI** đã trích.
6. **Persist parsed + verification**: append bảng `### Parsed References` + `### Verification report` vào cùng entry SR{N} của `02a_search_log.md`.

Sau khi parse xong, agent gửi NCS bảng tóm lược **ngắn** (≤15 dòng):

```
✅ SR1 — Đã parse N references từ Consensus output:
| # | Tác giả (Năm) | DOI | Three-Index |
|---|---|---|---|
| 1 | Alkhateeb & Abdalla (2021) | 10.4018/ijicte.2021010109 | ✅ 3/3 |
| 2 | Chuenyindee et al. (2022) | 10.3233/wor-220015 | ✅ 3/3 |
| ... | ... | ... | ... |

📊 Mối quan hệ trích được:
- PEOU → PU: tích cực (3 bài)
- PEOU → Hài lòng: tích cực, gián tiếp qua PU (2 bài)
- PU → Hài lòng: tích cực, mạnh (3 bài)

⚠️ Cần lưu ý:
- Bài [tên] có DOI không resolve qua Crossref → đã đánh ⚠️ PARTIAL
- Synthesis của Consensus đã được PARAPHRASE, không quote nguyên (copyright)

💾 Đã lưu vào `02a_search_log.md` entry SR1 (raw + parsed + verify)

▶️ Tiếp SR2 (Mediator) hay điều chỉnh trước?
```

#### � Micro-step 2D — 💾 Lưu vào Zotero

Sau khi đã có danh sách DOI (và **trong khi** chờ tôi verify), NCS lưu ngay vào **Zotero** để xây thư viện cá nhân dùng cho cả luận án — không phải chỉ cho đề cương.

> **Tại sao Zotero?** Free, open-source, sync giữa máy, có Connector tự bắt metadata, integrate trực tiếp với Word/LibreOffice/Google Docs cho việc trích dẫn (in-text + bibliography) ở Stage 5-6.

```markdown
💾 **SR1 — Micro-step D: Lưu vào Zotero**

## Lần đầu thiết lập (chỉ làm 1 lần — bỏ qua nếu đã có)

1. Tải **Zotero Desktop**: https://www.zotero.org/download/
2. Tạo account miễn phí (để sync giữa máy/cloud)
3. Cài **Zotero Connector** cho trình duyệt (Chrome/Edge/Firefox) — cùng trang download

## Mỗi SR — quy trình lưu (3 cách, chọn cách phù hợp)

### Cách 1: Paste DOI hàng loạt vào Zotero (NHANH NHẤT — ưu tiên dùng) ⚡

> Vì NCS vừa paste References của Consensus (Micro-step 2C) → **đã có sẵn list DOI**.

1. Trong Zotero Desktop: click 🪄 icon **"Add Item by Identifier"** ở thanh trên
2. Paste **toàn bộ danh sách DOI** (mỗi dòng 1 DOI, dạng `10.xxxx/xxxx`) — Zotero hỗ trợ multi-line
3. Enter → Zotero fetch metadata cho từng bài + auto-attach PDF nếu Open Access

> 💡 Lấy nhanh list DOI từ References: agent đã parse xong (xem block "🤖 Cách agent xử lý"), agent **gửi cho NCS** danh sách DOI dạng list để paste 1 phát.

### Cách 2: RIS export từ Consensus (nếu muốn lưu cả abstract chi tiết)

1. Mở Zotero Desktop (chạy ngầm)
2. Trong Consensus, click **Cite** trên paper → chọn **RIS** → file `.ris` tự download
3. Kéo-thả file `.ris` vào Zotero Desktop

### Cách 3: Connector trên publisher page (nếu cần PDF gated)

1. Mở DOI link → trang publisher (Wiley, Elsevier, ...)
2. Click icon **Zotero Connector** trên trình duyệt → save vào collection

## Tổ chức thư viện theo SR

Tạo cấu trúc collection chuẩn cho project:

```
📁 [Tên đề tài viết tắt]
├── 📁 SR1_Concept-Core
├── 📁 SR2_Mediator
├── 📁 SR3_Context-VN
├── 📁 SR4_Network
└── 📁 _Verified  (bài đã pass Three-Index)
```

→ Lưu mỗi paper SR1 vào `📁 SR1_Concept-Core`. Sau khi tôi verify pass, NCS **kéo bài** sang `_Verified`.

## Tag bắt buộc (để filter nhanh ở Stage 3)

Click chuột phải vào item → **Add Tag** (≥1 tag mỗi loại):

- **Nhóm**: `🏛️-nen-tang` / `🔬-tien-phong` / `🔄-khac-goc-nhin`
- **Consensus tag**: `YES` / `POSSIBLY` / `MIXED` / `NO`
- **Method**: `OLS` / `IV` / `DiD` / `RDD` / `meta-analysis`
- **Status**: `verified` (sau khi pass Three-Index)

## Output mang về

Không cần gửi gì thêm cho tôi ở micro-step này. Chỉ cần:

```
✅ Đã lưu N/N bài SR1 vào Zotero collection [tên]
✅ Đã tag đầy đủ
```

▶️ Báo "**Zotero done**" để tôi gợi ý SR2, hoặc "tiếp" để bỏ qua xác nhận chi tiết.
```

> 💡 **Mẹo Zotero cho cả luận án**:
> - Bật **auto-sync PDF**: Edit → Preferences → Sync → tick "Sync attachment files"
> - Cài plugin **Better BibTeX** để tự sinh citation key ổn định (ví dụ `Baskaran2016`) — dùng trong Word/Overleaf
> - Export collection → BibTeX → file `references.bib` cho Stage 6 (assembly)

#### 🔹 Micro-step 2E (OPTIONAL) — 🤖 Agent Enrichment via Public APIs

Sau khi NCS đã hoàn tất 2A→2D, agent có thể **chủ động** truy vấn các **public API học thuật** để bổ sung dữ liệu cho seed papers — không cần NCS làm gì thêm. Đây là phần **agent thực sự thay NCS làm việc**, vì 4 API dưới đây đều **miễn phí, không cần ToS bypass, không vi phạm copyright**.

> **Khi nào skip 2E?** Nếu seed papers từ Consensus đã đủ metadata (DOI + abstract + journal + citation) → bỏ qua, sang SR2.
> **Khi nào dùng 2E?** Khi muốn (a) mở rộng candidate qua related-work, (b) bổ sung field thiếu (Q-rank, abstract, citation count), (c) cross-verify Three-Index trước khi đẩy vào `_Verified`.

##### Hành động agent đề xuất với NCS

```markdown
🤖 **SR1 — Micro-step E (optional): Agent Enrichment**

Bạn vừa gửi cho tôi N seed papers. Tôi có thể chạy **4 public API miễn phí** để bổ sung dữ liệu — bạn không cần làm gì:

| API | Dùng để | Yêu cầu |
|---|---|---|
| **OpenAlex** | Concept ID, related work, journal Q-rank, citation count | Free, no key |
| **Semantic Scholar** | TLDR tự động, references, cited-by, embedding similarity | Free, 100 req/5min |
| **Crossref** | DOI metadata canonical, journal name chuẩn | Free, no key |
| **Unpaywall** | Tìm Open Access version (PDF link hợp pháp) | Free, cần email |

Bạn muốn tôi chạy những API nào? Mặc định tôi đề xuất:
- ✅ **Crossref + OpenAlex**: rẻ nhất, verify DOI và bổ sung Q-rank
- ⚪ Semantic Scholar TLDR: nếu seed paper thiếu abstract
- ⚪ OpenAlex related-work: mở rộng từ N → 2N candidates (bạn xem có giữ không)
- ⚪ Unpaywall: tìm PDF Open Access (cần email của bạn)

▶️ Trả lời "chạy mặc định", "chạy hết", "skip", hoặc chọn cụ thể.
```

##### Backstage — agent thực thi thế nào

Sau khi NCS confirm, agent dùng `web_fetch` (HTTPS GET) gọi các endpoint sau **per DOI**:

| API | Endpoint mẫu | Rate limit |
|---|---|---|
| Crossref | `https://api.crossref.org/works/{doi}` | Polite pool: gửi `mailto=` trong UA |
| OpenAlex | `https://api.openalex.org/works/doi:{doi}` | 100k req/day, dùng `mailto=` để vào polite pool |
| Semantic Scholar | `https://api.semanticscholar.org/graph/v1/paper/DOI:{doi}?fields=tldr,references,citationCount,openAccessPdf` | 100 req/5min (no key) |
| Unpaywall | `https://api.unpaywall.org/v2/{doi}?email=ncs@example.com` | Cần email NCS cung cấp |

Agent **không cần** chạy CloakBrowser hay scrape — đây đều là REST API trả JSON.

> 💾 **Persist từng response API**: append raw JSON vào `tai_lieu_tham_khao/enrichment_log.json` với key `{DOI}__{API}__{timestamp}`. Audit trail bắt buộc — báo cáo CQE Stage 6 sẽ đếm.

##### Output của 2E gửi NCS

```
🤖 SR1 — Enrichment xong (chạy: Crossref + OpenAlex)

| # | Paper | Bổ sung | Source |
|---|---|---|---|
| 1 | Alkhateeb & Abdalla (2021) | Q3 (SJR 2021), 14 citations, journal verified | OpenAlex W3036... |
| 2 | Chuenyindee et al. (2022) | Q2 (SJR), 67 citations, OA PDF available | OpenAlex W4220... + Unpaywall |
| 3 | Li et al. (2025) | Q1 (SJR), 2 citations (mới), abstract bổ sung | OpenAlex W4413... |

⚠️ Phát hiện:
- Bài [3] có Q-rank thấp hơn dự kiến (Q3, không phải Q1 như Consensus suggest) → cân nhắc loại
- Bài [1] có 0 references match với SR2 (mediator) → có thể không strong cho phần đó

📈 Mở rộng (nếu chạy OpenAlex related-work):
- Tìm thêm 8 candidates: [list ngắn 8 bài, 1 dòng/bài]
- Bạn muốn add vào Zotero collection `SR1_Concept-Core` không?

▶️ Trả lời "add bài [1,3,5]" hoặc "skip mở rộng".
```

##### ⚠️ Giới hạn & nguyên tắc

| Quy tắc | Lý do |
|---|---|
| **Chỉ enrichment, không thay seed search** | Giữ triết lý human-in-the-loop. NCS vẫn phải tự tìm seed qua Consensus/NotebookLM. |
| Mọi candidate mở rộng đều **phải** chạy Three-Index (Bước 4) trước khi vào Zotero `_Verified` | Không trust API output mù quáng |
| Báo rõ **API source** cho mọi field bổ sung | Audit trail trong `nhat_ky_nghien_cuu.md` |
| **Không** gọi API có ToS hạn chế hoặc cần stealth (Google Scholar, Consensus, paywalled databases) | Tránh vi phạm ToS, không cần CloakBrowser |
| Cache response trong session | Tránh đụng rate limit khi NCS chạy lại |
| Nếu NCS cung cấp email cho Unpaywall — agent **không** lưu vào file công khai | Privacy; ghi nhớ trong session, không persist |

##### 💡 Vì sao KHÔNG dùng stealth browser (CloakBrowser, Playwright, Puppeteer)?

- Mục tiêu seminar: **NCS làm chủ tool AI** — agent thay NCS thao tác Consensus = phản giáo dục
- Consensus, Google Scholar có **ToS cấm automation**; bypass detection ≠ tuân thủ ToS
- Public APIs (Crossref/OpenAlex/Semantic Scholar/Unpaywall) cung cấp **đủ** dữ liệu cần cho enrichment, hợp pháp, miễn phí
- Stealth browser cần residential proxy ($), maintenance, breakage khi detection update → không tương xứng giá trị thêm

#### �🔄 Sau khi nhận kết quả SR1

Agent:
1. Chạy Three-Index Triangulation cho từng DOI (Bước 4 bên dưới).
2. Báo cáo **ngắn**: bao nhiêu ✅ VERIFIED / ⚠️ PARTIAL / ❌ REJECTED.
3. Hỏi: *"Tiếp tục **SR2 (Mediator/Mechanism)** không, hay điều chỉnh trước?"*

> ⚠️ **KHÔNG** tự nhảy sang SR2. Phải hỏi.

---

### Bước 3 — Lặp lại micro-step A → B → C → D (+ E optional) cho SR2, SR3, SR4

Cùng một pattern, **không gộp**. Một số biến thể tham khảo:

| SR | Tool | 📍 A (venue/filter) | 🔑 B (keyword) | 📤 C (output) | 💾 D (Zotero) | 🤖 E (enrichment) |
|---|---|---|---|---|---|---|
| SR2 (Mediator) | Consensus | Cùng filter SR1 | YES/NO về **mediator** | Format SR1, label `SR2 \| Consensus` | Collection `SR2_Mediator` | OpenAlex `concepts` filter cho mediator |
| SR3 (Context VN) | Google Scholar | Advanced Search + range `2020..2026` | Boolean + `Vietnam OR "Southeast Asia"` | Bổ sung **citation count** + **journal name** | Collection `SR3_Context-VN`, ưu tiên Connector từ trang scholar | OpenAlex `institutions.country=VN` filter để mở rộng bài VN bị scholar bỏ sót |
| SR4 (Network) | Research Rabbit | Tạo Collection mới + **Connect Zotero** (Integrations → Connect Zotero — sync 2 chiều) | Add 1-2 seed paper (DOI từ SR1-3) + add **bài quan điểm trái chiều** (tránh filter bubble) | Đi qua **Similar Work / Earlier Literature / Later Literature / These Authors + Suggested Authors** | **Tự động sync** về Zotero collection khi đã Connect (không cần drag-drop). Nếu chưa Connect: Export `.bib` + `.csv` từ RR | Semantic Scholar `references` + `citations` cross-check + verify bài "Follow Author" gợi ý không bị bỏ sót |

> 📚 Walkthrough đầy đủ cho từng tool nằm ở `#rpg-human-tools-guide` Section 4 — agent **đọc backstage** rồi cắt thành 4 micro-step. **Đừng paste nguyên Section 4 vào chat.**
>
> 📖 **Chuẩn của seminar cho từng tool**:
> - Consensus: `tai_lieu_seminar/consensus_guide.md` (filter Economics + Q1, Meter 4 nhãn, Copilot Synthesis với AI Summary + Context Table)
> - Research Rabbit: `tai_lieu_seminar/researchrabbit_guide.md` (4 features Similar/Earlier/Later/Authors, đọc đồ thị X=time Y=citations, Connect Zotero, Filter Bubble warning, Follow Author)
>
> Khi gửi micro-step, agent **phải khớp** với các guide này.

#### Điều kiện kết thúc Bước 3 sớm

Có thể bỏ SR còn lại nếu:
- Đã có **≥10 bài VERIFIED** sau 2-3 SR, **VÀ**
- Có đủ **3 nhóm** 🏛️ + 🔬 + 🔄 (mỗi nhóm ≥1 candidate).

→ Agent đề nghị: *"Đã đủ tài liệu. Bỏ qua SR4 và sang Bước 4 (báo cáo + Gate 2.5)?"*

### Bước 4 — Agent xác minh (Three-Index Triangulation) — chạy SAU MỖI SR

Agent dùng `web_search` và `read_url_content` để kiểm tra **MỖI bài** NCS gửi về (không đợi gom đủ 4 SR mới chạy — verify ngay từng SR để NCS biết bài nào cần thay).

```
**Verification report cho bài [N]:**
- Citation gốc: [Tác giả (Năm). Title. Journal. DOI]
- Semantic Scholar: ✓/✗ [paperId nếu có]
- OpenAlex: ✓/✗ [W-ID nếu có]
- Crossref: ✓/✗ [DOI resolve được không]
- **Risk level**: k=[0/1/2/3] — [🟢/🟡/🟠/🔴]
- **Decision**: ✅ VERIFIED / ⚠️ PARTIAL / ❌ REJECTED
- **Hallucination type** (nếu có): TF / PAC / IH / PH / SH
```

> Chi tiết: xem `rpg-integrity-gates` Section 2.

### Bước 5 — Báo cáo Consensus & Effect Size (sau khi đã verify đủ ≥10 bài)

Sau khi NCS đã quét Consensus.app qua các SR, agent giúp tổng hợp **một lần** ở cuối:

```
**Báo cáo từ Consensus.app + xác minh:**

Academic Consensus Rate (4 nhãn — gộp từ các SR):
- YES: [%]  |  POSSIBLY: [%]  |  MIXED: [%]  |  NO: [%]
- Tổng số bài cơ sở (n): [...]
- Copilot AI Summary tổng hợp: "[1-2 câu copy từ Consensus]"

Average Effect Size:
- [Hệ số trung bình] (e.g., 8–12% returns per year of schooling)
- Khoảng dao động: [min, max]
- Method phổ biến nhất: [OLS / IV / DiD / RDD]

Heterogeneity / Moderating variables (lấy từ Context Table của Copilot):
1. ...
2. ...

Omitted Variable Bias chính được thảo luận:
1. ...
2. ...
3. ...
```

### Bước 6 — Phân nhóm tài liệu (NCS đề xuất, agent xác nhận)

NCS **tự đề xuất** mỗi bài thuộc nhóm nào:

| Nhóm | Tiêu chí (NCS check) |
|---|---|
| 🏛️ **Nền tảng** | Citations >100? Lý thuyết cốt lõi của lĩnh vực? |
| 🔬 **Tiên phong** | Công bố ≤3 năm? Method/data/context mới? |
| 🔄 **Khác góc nhìn** | Method khác? Bối cảnh khác? Kết quả trái chiều? |

Agent kiểm tra:
- Citation count thực tế (qua Semantic Scholar)
- Năm công bố
- Phương pháp được dùng

Nếu NCS phân loại sai → agent giải thích và đề xuất nhóm đúng.

### Bước 7 — Cập nhật Registry

Agent cập nhật:
- `tai_lieu_tham_khao/nhom_nen_tang.md`
- `tai_lieu_tham_khao/nhom_tien_phong.md`
- `tai_lieu_tham_khao/nhom_goc_nhin_khac.md`
- `tai_lieu_tham_khao/so_dang_ky_tltk.md`

> 🔗 **Sync với Zotero**: Sau khi NCS đã kéo bài qua collection `_Verified` (xem Micro-step 2D), agent có thể yêu cầu NCS export collection sang **BibTeX** (Right-click collection → Export Collection → BibTeX) để có file `references.bib` chuẩn dùng cho Stage 6. NCS lưu file vào `tai_lieu_tham_khao/references.bib`.

---

## Bước 8 — INTEGRITY GATE 2.5 (BẮT BUỘC)

Trước khi chuyển Stage 3, **phải** chạy Gate 2.5 (xem `rpg-integrity-gates`):

```
□ Three-Index Triangulation cho 100% bài
□ k=3 hallucinations đã loại bỏ
□ ≤20% bài ở mức k=1 (medium risk)
□ Statistical claims trong báo cáo đối chiếu nguồn
□ NCS đã ký xác nhận Integrity Report
```

**Nếu Gate 2.5 fail → quay lại Bước 3, NCS tìm bổ sung.**

---

## Checkpoint GĐ2 → GĐ3 (HARD STOP — BẮT BUỘC)

> Tham chiếu: `#rpg-checkpoint-protocol`

Sau khi Gate 2.5 pass, agent **BẮT BUỘC** in **Stage 2 Completion Report** đầy đủ và **DỪNG**:

```markdown
═══════════════════════════════════════════════════════════
🛑 STAGE 2 HOÀN TẤT — ĐIỂM DỪNG
═══════════════════════════════════════════════════════════

## 📊 1. Tóm tắt việc đã làm
- Đề xuất [X] query search
- Hướng dẫn NCS dùng: [Consensus / Elicit / NotebookLM / Research Rabbit]
- NCS mang về [N] candidate papers
- Agent xác minh qua Three-Index Triangulation
- Phân nhóm: 🏛️ [a] | 🔬 [b] | 🔄 [c]
- Gate 2.5 đã chạy

## 📦 2. Kết quả

| File | Trạng thái |
|---|---|
| `02_gioi_thieu.md` | ✅ Bối cảnh + consensus rate |
| `tai_lieu_tham_khao/nhom_nen_tang.md` | [a] bài |
| `tai_lieu_tham_khao/nhom_tien_phong.md` | [b] bài |
| `tai_lieu_tham_khao/nhom_goc_nhin_khac.md` | [c] bài |
| `tai_lieu_tham_khao/so_dang_ky_tltk.md` | [N] tổng |
| `integrity_reports/gate_25_*.md` | ✅ Pass |
| `material_passport.md` | ✅ Stage 2 Output điền |

**Tóm tắt findings:**
- Consensus rate: [%] YES / [%] NO
- Average effect size: ...
- OVB chính trong literature: ...

## ✅ 3. Checklist Stage 2

| Tiêu chí | Yêu cầu | Đạt? |
|---|---|---|
| Số bài VERIFIED | ≥5 (lý tưởng 10+) | ✅/⚠️/❌ |
| Phân nhóm đủ 3 loại | 🏛️ + 🔬 + 🔄 đều có ≥1 | ✅/⚠️/❌ |
| Gate 2.5 pass | k=3 = 0, k≤1 ≥80% | ✅/⚠️/❌ |
| NCS đã dùng ít nhất 1 tool ngoài | Consensus/NotebookLM/Elicit | ✅/⚠️/❌ |
| **NCS đã lưu vào Zotero** | Có collection `_Verified` ≥80% bài | ✅/⚠️/❌ |
| Có bài cập nhật ≤3 năm | ≥2 bài | ✅/⚠️/❌ |
| Có bài trái chiều / khác góc nhìn | ≥1 bài | ✅/⚠️/❌ |
| Mọi DOI resolve được | 100% bài VERIFIED | ✅/⚠️/❌ |

## ⚠️ 4. Điểm chưa đủ (nếu có)
[Chỉ liệt kê item ⚠️/❌. Ví dụ: "Chỉ có 1 bài nhóm 🔄 — cần tìm thêm bài quan điểm trái chiều"]

## 🎯 5. Đánh giá tổng thể
🟢 / 🟡 / 🔴 [+ giải thích]

## 💡 6. Đề xuất

**[A] ▶️ Chuyển Stage 3 — Lit Matrix & Gap Analysis**
   → Việc tiếp theo: xây Literature Matrix 6 cột + xác định 3 loại Research Gap
   → Skill: `#rpg-stage3-lit-matrix`

**[B] 🔄 Iterate Stage 2**
   → Tập trung tìm thêm: [nhóm còn thiếu / năm còn thiếu / quan điểm còn thiếu]
   → NCS nên dùng tool: [đề xuất cụ thể, ví dụ Research Rabbit để tìm related work]

**[C] ⏸️ Tạm dừng**

**[D] ↩️ Quay lại Stage 1**
   → Lý do: nếu phát hiện RQ quá rộng / quá hẹp sau khi đọc literature

## ⌨️ 7. Vui lòng chọn A / B / C / D
**Tôi sẽ KHÔNG tự chuyển Stage 3 nếu bạn chưa xác nhận.**
═══════════════════════════════════════════════════════════
```

Sau khi NCS chọn A → hỏi xác nhận lần 2: *"Bạn sẵn sàng kích hoạt `#rpg-stage3-lit-matrix` chưa?"*

---

## Output Files

- `02_gioi_thieu.md` — bối cảnh sơ bộ + consensus rate
- **`02a_search_log.md`** — (mới, persist tức thời) Log chi tiết mọi SR: raw output NCS paste + parsed references + verification + enrichment
- `tai_lieu_tham_khao/nhom_nen_tang.md`
- `tai_lieu_tham_khao/nhom_tien_phong.md`
- `tai_lieu_tham_khao/nhom_goc_nhin_khac.md`
- `tai_lieu_tham_khao/so_dang_ky_tltk.md`
- `tai_lieu_tham_khao/references.bib` — export từ Zotero collection `_Verified`
- `tai_lieu_tham_khao/enrichment_log.json` — (nếu chạy 2E) raw response từ OpenAlex/Crossref/Semantic Scholar/Unpaywall, để audit trail
- `integrity_reports/gate_25_YYYYMMDD.md`
- `nhat_ky_nghien_cuu.md` — ghi lại workflow NCS đã dùng (Consensus/NotebookLM/Zotero/...)

---

## Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| **Agent dump cả 4 query + bảng synonyms + 5 tools cùng lúc** | NCS quá tải, đọc lướt, bỏ ngang | Drip-feed: 1 SR / 4 micro-step / 1 turn mỗi cái |
| **Paste nguyên Section 4 của `#rpg-human-tools-guide` vào chat** | Walkthrough 50+ dòng, NCS rối | Tools Guide là backstage; cắt thành 4 micro-step (📍/🔑/📤/💾) |
| Agent tự nhảy SR2 sau khi xong SR1 | Bỏ qua xác nhận của NCS | Phải hỏi "Tiếp SR2 không?" |
| **Yêu cầu NCS điền tay từng dòng `Tác giả - Title - DOI`** | Reality check thất bại — NCS thực sự copy *cả khối* synthesis + References | Hướng dẫn copy-paste nguyên khối; agent tự parse References |
| **Quote nguyên synthesis của Consensus vào deliverable** | Vi phạm copyright `© Consensus NLP — personal, non-commercial use only` | Paraphrase + cite Consensus là tool; primary source là papers trong References |
| Kỳ vọng Meter là text khi nó là hình ảnh | NCS không gửi được số liệu | Yêu cầu NCS gõ tay 1 dòng `YES/POSSIBLY/MIXED/NO __%` hoặc chụp screenshot |
| **Agent tự tìm bài thay NCS** | NCS không học cách dùng tool — phản mục tiêu seminar | Hướng dẫn, NCS tự làm |
| Tạo DOI từ bộ nhớ | Hallucinated citation | Luôn xác minh qua Three-Index |
| Bỏ qua Gate 2.5 | False positive lọt vào Stage 3 | Gate là MANDATORY |
| Chỉ xác minh 1 database | Bỏ lọt PAC, PH | Phải đủ 3 nguồn |
| NCS upload paper bản quyền lên NotebookLM trái phép | Vi phạm copyright | Chỉ paper truy cập hợp pháp |
| Tin tuyệt đối Consensus % | Bias xác nhận | Đối chiếu với NotebookLM grounded |
| Không phân nhóm 🏛️/🔬/🔄 | Registry mất cấu trúc | Phải có đủ 3 nhóm |
| Để literal `[X]` `[Y]` trong query gửi NCS | NCS không biết thay gì | Tùy biến trước khi gửi |
| Không dùng Zotero | Stage 6 phải làm lại bibliography từ đầu | Ép NCS lưu Zotero ngay từ SR1 |
| **Đóng phiên giữa SR mà không persist** | NCS quay lại phải paste lại Consensus output từ đầu | Append `02a_search_log.md` ngay khi NCS paste raw — TRƯỚC khi parse |
| **Chỉ lưu parsed, bỏ raw Consensus block** | Parse sai → không recover được | Block `### Raw output từ NCS` giữ nguyên xi |
| **Không persist API response (2E)** | CQE Stage 6 thiếu audit trail | Append từng response vào `enrichment_log.json` |
| **Dùng stealth browser (CloakBrowser, Playwright) để scrape Consensus/Google Scholar** | Vi phạm ToS, phản triết lý seminar, cần proxy $$ | Dùng public APIs (OpenAlex/Crossref/Semantic Scholar/Unpaywall) ở Micro-step 2E |
| Trust output 2E mù quáng | API có thể có metadata sai (Q-rank cũ, citation lệch) | Mọi candidate mở rộng phải qua Three-Index trước khi vào `_Verified` |
| **Để cluster đồ thị Research Rabbit toàn 1 quan điểm** | Filter bubble — Lit Matrix Stage 3 sẽ thiếu nhóm 🔄 | Chủ động add bài quan điểm trái chiều vào Collection RR ngay từ đầu |
| Drag-drop BibTeX từ RR thay vì Connect Zotero | Mất sync 2 chiều, mỗi lần thêm bài phải re-export | Bật **Integrations → Connect Zotero** ngay khi tạo Collection mới |
