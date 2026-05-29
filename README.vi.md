# AI Research Proposal Copilot

Bộ pipeline có cấu trúc, hỗ trợ bởi AI, dành cho việc viết đề cương nghiên cứu kinh tế và khoa học xã hội. Thiết kế cho NCS, giảng viên, và nhà nghiên cứu muốn AI làm **trợ thủ, không phải người thay thế**.

> "AI is your copilot, not the pilot."
> Mục tiêu là nghiên cứu sinh **làm chủ công cụ AI**, không phải để AI làm thay.

## Đây là gì?

Pipeline 6 giai đoạn đưa nghiên cứu sinh từ một ý tưởng mơ hồ đến đề cương nghiên cứu sẵn sàng công bố, với 2 cổng kiểm tra tính toàn vẹn bắt buộc. AI đóng vai trò người hướng dẫn Socratic, huấn luyện viên, và người xác minh — trong khi nghiên cứu sinh đưa ra mọi quyết định.

Xây dựng cho nghiên cứu **tập trung kinh tế lượng** (suy luận nhân quả, xử lý nội sinh, thiết kế thực nghiệm vững), nhưng có thể điều chỉnh cho các ngành khoa học xã hội định lượng khác.

## Tổng quan Pipeline

```mermaid
graph LR
    S1[Giai đoạn 1<br/>Socratic Scoping] --> S2[Giai đoạn 2<br/>Tìm kiếm tài liệu]
    S2 --> G25{Cổng 2.5<br/>Kiểm tra trích dẫn}
    G25 --> S3[Giai đoạn 3<br/>Ma trận tài liệu]
    S3 --> S4[Giai đoạn 4<br/>Thiết kế KTL]
    S4 --> G45{Cổng 4.5<br/>Kiểm tra phương pháp}
    G45 --> S5[Giai đoạn 5<br/>Lắp ráp đề cương]
    S5 --> S6[Giai đoạn 6<br/>Tổng kết quy trình]
```

| Giai đoạn | Nội dung | Phân công |
|-----------|----------|-----------|
| **1. Socratic Scoping** | Tinh chỉnh ý tưởng thô thành Câu hỏi nghiên cứu + Mục tiêu cụ thể | AI đặt 5 câu hỏi phản biện; NCS trả lời |
| **2. Tìm kiếm tài liệu** | Tìm và xác minh các bài báo nền tảng | NCS tự tìm (Consensus, Elicit, Scholar); AI huấn luyện và xác minh |
| **Cổng 2.5** | Kiểm tra tính toàn vẹn trích dẫn | AI xác minh mọi tài liệu tham khảo qua tam giác API |
| **3. Ma trận tài liệu** | Xây bảng bằng chứng có cấu trúc + xác định khoảng trống | AI cấu trúc; NCS xác nhận |
| **4. Thiết kế kinh tế lượng** | Đặc tả mô hình, chiến lược nhận dạng, mã Stata/R | AI đề xuất; NCS phê duyệt |
| **Cổng 4.5** | Kiểm tra tính toàn vẹn phương pháp | AI kiểm tra sự nhất quán mô hình-khoảng trống |
| **5. Lắp ráp đề cương** | Biên soạn đề cương hoàn chỉnh + phản biện đa chiều | AI lắp ráp; 3 phản biện góp ý; NCS quyết định |
| **6. Tổng kết quy trình** | Ghi lại quá trình cộng tác người-AI | AI tạo báo cáo; NCS phản tỉnh |

## Nguyên tắc thiết kế cốt lõi

- **Con người trong vòng lặp (Human-in-the-loop)**: NCS tự tìm, tự đọc, tự quyết. AI huấn luyện và xác minh.
- **Điểm dừng cứng (Hard checkpoints)**: AI không bao giờ tự động nhảy sang giai đoạn tiếp. NCS phải xác nhận rõ ràng.
- **Chống ảo giác (Anti-hallucination)**: Mọi trích dẫn được xác minh qua tam giác Semantic Scholar + OpenAlex + Crossref.
- **Truy vết mục tiêu (Objective traceability)**: Mọi đặc tả mô hình đều truy ngược về một mục tiêu nghiên cứu cụ thể.
- **Quy tắc sắt (Iron rules)**: Cổng kiểm tra không thể bỏ qua. Phản biện chỉ đọc (đề xuất, không sửa).

## Đối tượng sử dụng

- NCS đang viết đề cương nghiên cứu ngành kinh tế, tài chính, hoặc khoa học xã hội
- Giảng viên hướng dẫn luận văn/luận án muốn có quy trình AI có cấu trúc
- Nhà nghiên cứu muốn dùng AI có trách nhiệm mà không hy sinh tính nghiêm ngặt học thuật

## Bắt đầu nhanh

### Cách A: Claude Code / Kiro (skills gốc)

```bash
# Copy skills vào dự án
cp -r skills/ .claude/skills/         # cho Claude Code
cp -r skills/ .agents/skills/         # cho Kiro / Antigravity
cp -r skills/ ~/.gemini/config/skills/ # cho Antigravity (global)
```

Sau đó bắt đầu với:
```
Tôi có ý tưởng nghiên cứu về [chủ đề]. Giúp tôi phát triển thành đề cương.
```

### Cách B: ChatGPT / Gemini / Công cụ AI khác

Mỗi file `skills/*/SKILL.md` là một prompt độc lập. Dùng chúng làm system instructions:

1. Bắt đầu với `skills/research-proposal-generator/SKILL.md` (tổng quan orchestrator)
2. Paste `skills/rpg-stage1-socratic-scoping/SKILL.md` làm system prompt cho cuộc hội thoại đầu tiên
3. Sau khi hoàn thành Giai đoạn 1, bắt đầu cuộc hội thoại mới với SKILL.md của Giai đoạn 2
4. Tiếp tục từng giai đoạn

Xem [docs/adapting-for-other-tools.md](docs/adapting-for-other-tools.md) để biết hướng dẫn chi tiết.

### Cách C: Đọc và điều chỉnh

Ngay cả khi không dùng công cụ AI nào, các file SKILL.md ghi lại một phương pháp luận nghiêm ngặt cho việc viết đề cương. Dùng chúng như checklist hoặc hướng dẫn cho người hướng dẫn.

## Cấu trúc thư mục

```
skills/
├── research-proposal-generator/   # Orchestrator — tổng quan pipeline & điều phối
├── rpg-stage1-socratic-scoping/   # GĐ 1: Tinh chỉnh câu hỏi nghiên cứu
├── rpg-stage2-lit-search/         # GĐ 2: Tìm kiếm tài liệu (NCS tự tìm)
├── rpg-stage3-lit-matrix/         # GĐ 3: Ma trận bằng chứng & phân tích khoảng trống
├── rpg-stage4-econometrics/       # GĐ 4: Đặc tả mô hình & mã lệnh
├── rpg-stage5-assembly/           # GĐ 5: Đề cương hoàn chỉnh + phản biện
├── rpg-stage6-process-summary/    # GĐ 6: Ghi lại quá trình cộng tác
├── rpg-file-structure/            # Quy ước thư mục dự án
├── rpg-human-tools-guide/         # Hướng dẫn công cụ AI bên ngoài
├── rpg-integrity-gates/           # Cổng 2.5 & Cổng 4.5
├── rpg-checkpoint-protocol/       # Quy tắc điểm dừng cứng
└── shared-protocols/              # Giao thức chống ảo giác & xác minh
```

## Công cụ bên ngoài được tham chiếu

Pipeline hướng dẫn NCS tự sử dụng các công cụ này (không thông qua AI):

| Công cụ | Mục đích | Giai đoạn |
|---------|----------|-----------|
| [Consensus.app](https://consensus.app) | Tổng hợp bằng chứng từ bài báo peer-reviewed | 2 |
| [Elicit.com](https://elicit.com) | Khám phá bài báo có hệ thống | 2 |
| [Google Scholar](https://scholar.google.com) | Tìm kiếm tài liệu rộng | 2 |
| [NotebookLM](https://notebooklm.google.com) | Đọc sâu & phân tích PDF | 2 |
| [Research Rabbit](https://researchrabbit.ai) | Khám phá mạng lưới trích dẫn | 2 |
| [Stata](https://www.stata.com) / [R](https://www.r-project.org) | Ước lượng kinh tế lượng | 4 |

## Giấy phép

Tài liệu này được cấp phép theo [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).

Bạn được tự do chia sẻ và điều chỉnh tài liệu này cho bất kỳ mục đích nào, kể cả thương mại, miễn là ghi nguồn phù hợp.

## Trích dẫn

Nếu bạn sử dụng pipeline này trong giảng dạy hoặc nghiên cứu, vui lòng trích dẫn:

```
Nguyen, T. T. (2026). AI Research Proposal Copilot: A Human-in-the-Loop Pipeline
for Economics Research Proposals. https://github.com/nguyenthaitoan/ai-research-proposal-copilot
```

## Đóng góp

Mọi đóng góp đều được hoan nghênh. Vui lòng mở issue để thảo luận trước khi gửi pull request.
