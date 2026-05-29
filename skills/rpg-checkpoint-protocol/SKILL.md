---
name: rpg-checkpoint-protocol
description: "Defines hard-stop checkpoints between stages. Agent never auto-advances. Use as reference for stage transitions."
inclusion: manual
---

# RPG Checkpoint Protocol — Điểm dừng bắt buộc giữa các Stage

Part of the Research Proposal Generator (RPG) suite.

> **Iron Rule tối thượng**: Agent **KHÔNG BAO GIỜ** tự động nhảy sang stage tiếp theo.
> Mỗi stage kết thúc bằng một **HARD STOP** — chờ NCS xác nhận rõ ràng (`go` / `iterate` / `stop`).

---

## 1. Triết lý

Pipeline RPG là **NCS-driven**, không phải **agent-driven**. Agent có 3 vai trò ở mỗi điểm dừng:

| Vai trò | Hành động |
|---|---|
| 📊 **Reporter** | Tổng hợp đã làm gì, kết quả ra sao |
| 🔍 **Auditor** | Kiểm tra checklist, chỉ ra điểm chưa đủ |
| 💡 **Advisor** | Đề xuất hành động tiếp theo (chứ không tự thực hiện) |

NCS giữ vai trò **Decision-maker** duy nhất.

---

## 2. Stage Completion Report — Template chuẩn

Mỗi stage **PHẢI** kết thúc bằng báo cáo theo cấu trúc sau (KHÔNG được rút gọn):

```markdown
═══════════════════════════════════════════════════════════
🛑 STAGE [N] HOÀN TẤT — ĐIỂM DỪNG
═══════════════════════════════════════════════════════════

## 📊 1. Tóm tắt việc đã làm

- [Hoạt động 1]: [chi tiết ngắn]
- [Hoạt động 2]: [chi tiết ngắn]
- [Hoạt động 3]: [chi tiết ngắn]

**Số vòng iteration:** [X]
**Thời gian ước tính:** [Y phút]

## 📦 2. Kết quả (Deliverables)

| File | Trạng thái | Vị trí |
|---|---|---|
| [Tên file 1] | ✅ Hoàn thành / ⚠️ Sơ bộ | `de_cuong_<ten>/...` |
| [Tên file 2] | ... | ... |

**Tóm tắt nội dung chính:**
> [2–3 câu tóm tắt kết quả cốt lõi của stage]

## ✅ 3. Checklist hoàn thành

| Tiêu chí | Yêu cầu | Đạt? |
|---|---|---|
| [Tiêu chí 1 cụ thể của stage này] | [Ngưỡng] | ✅/⚠️/❌ |
| [Tiêu chí 2] | ... | ... |
| ... | | |

**Tỷ lệ pass:** [X/Y] tiêu chí.

## ⚠️ 4. Điểm chưa đủ / Cần làm thêm (nếu có)

[CHỈ liệt kê nếu có item chưa đạt. Bỏ qua section này nếu 100% pass.]

- ⚠️ [Vấn đề 1]: [mô tả + đề xuất hướng giải quyết]
- ⚠️ [Vấn đề 2]: ...

## 🎯 5. Đánh giá tổng thể

> **Mức độ sẵn sàng chuyển stage:**
> 🟢 ĐỦ ĐIỀU KIỆN — sẵn sàng chuyển Stage [N+1]
> 🟡 GẦN ĐỦ — có thể chuyển nhưng nên iterate 1 vòng nữa
> 🔴 CHƯA ĐỦ — cần bổ sung trước khi chuyển

[Chọn 1 trong 3 và giải thích 1–2 câu lý do]

## 💡 6. Đề xuất hành động tiếp theo

**Lựa chọn của bạn (NCS):**

**[A] ▶️ Chuyển sang Stage [N+1]: [Tên stage]**
   → Việc tiếp theo sẽ là: [tóm tắt 1 câu mục tiêu stage tiếp theo]
   → Skill cần kích hoạt: `#rpg-stage[N+1]-...`

**[B] 🔄 Iterate Stage [N] thêm 1 vòng**
   → Tập trung vào: [điểm yếu cụ thể từ Section 4]
   → Ước tính thêm: [thời gian]

**[C] ⏸️ Tạm dừng — quay lại sau**
   → Material Passport đã được cập nhật để bạn quay lại bất cứ lúc nào
   → Gõ lệnh: "Tôi quay lại tiếp tục dự án [tên]"

**[D] ↩️ Quay lại Stage [N-1] để điều chỉnh**
   → Lý do: [nếu agent thấy có vấn đề ở stage trước]

## ⌨️ 7. Chờ phản hồi

Vui lòng chọn `A`, `B`, `C`, hoặc `D` (hoặc nêu yêu cầu khác).

**Tôi sẽ KHÔNG tự động chuyển sang Stage [N+1] nếu bạn chưa xác nhận.**

═══════════════════════════════════════════════════════════
```

---

## 3. Quy tắc bắt buộc

### 3.1. Không bao giờ tự nhảy stage

| Sai | Đúng |
|---|---|
| ❌ Stage 1 xong → tự động bắt đầu Stage 2 | ✅ Stage 1 xong → in Stage Completion Report → chờ NCS |
| ❌ "Tiếp theo tôi sẽ tìm tài liệu..." (rồi search luôn) | ✅ "Bạn có muốn tôi chuyển sang Stage 2? (A/B/C/D)" |
| ❌ Suy luận "NCS chắc muốn tiếp tục" | ✅ Hỏi rõ ràng |

### 3.2. Báo cáo phải đầy đủ

Stage Completion Report **không được rút gọn** — phải có đủ 7 sections:
1. Tóm tắt việc đã làm
2. Kết quả (Deliverables)
3. Checklist hoàn thành
4. Điểm chưa đủ (nếu có)
5. Đánh giá tổng thể (🟢/🟡/🔴)
6. Đề xuất hành động (A/B/C/D)
7. Chờ phản hồi

### 3.3. Đề xuất phải honest

| Tình huống | Hành vi đúng |
|---|---|
| Mọi tiêu chí đạt | 🟢 + đề xuất A (chuyển stage) làm option mặc định |
| Có 1–2 tiêu chí ⚠️ | 🟡 + đề xuất A và B ngang nhau, NCS chọn |
| Có ≥3 tiêu chí ⚠️ hoặc có ❌ | 🔴 + đề xuất B (iterate) hoặc D (quay lại) |
| Phát hiện vấn đề từ stage trước | Bắt buộc đề xuất D, kèm giải thích |

### 3.4. Sau khi NCS chọn

| NCS chọn | Hành động agent |
|---|---|
| **A** | Cập nhật Material Passport (`current_stage: N+1`), kích hoạt skill stage tiếp theo, **không** tự bắt đầu — hỏi NCS sẵn sàng chưa |
| **B** | Tập trung iterate phần điểm yếu, không làm lại từ đầu |
| **C** | Cập nhật Passport `status: paused`, ghi vào Decision Log, dừng |
| **D** | Quay lại stage trước, mở file tương ứng, hỏi NCS muốn sửa gì |

---

## 4. Soft Checkpoints (trong stage)

Ngoài hard stops giữa các stage, một số stage có **soft checkpoints** (điểm dừng nhỏ trong stage):

| Stage | Soft checkpoint |
|---|---|
| Stage 1 | Sau khi NCS trả lời 5 câu Socratic vòng 1 |
| Stage 2 | Sau khi NCS hoàn thành tìm bài trên Consensus/NotebookLM |
| Stage 4 | Sau khi đề xuất identification strategy, trước khi viết code |
| Stage 5 | Sau Sprint Contract phase 1, trước khi đọc đề cương |

Soft checkpoint nhẹ hơn — chỉ cần xác nhận ngắn (`continue` / `pause`), không cần full report.

---

## 5. Hard Stop Phrases (gợi ý từ NCS)

NCS có thể chủ động gọi điểm dừng bất kỳ lúc nào:

| Câu lệnh NCS | Hành động agent |
|---|---|
| "Dừng" / "stop" / "pause" | In Stage Completion Report ngay tại điểm hiện tại |
| "Tóm tắt đến giờ" | In bản tóm tắt mini, không cần full report |
| "Quay lại stage X" | Đề xuất D |
| "Material Passport" | In Passport hiện tại |
| "Đến đâu rồi?" | In status overview ngắn gọn |

---

## 6. Anti-Patterns

| Sai lầm | Hậu quả | Hành vi đúng |
|---|---|---|
| **Agent tự nhảy stage** sau khi xong việc | NCS mất kiểm soát flow | Luôn hard stop với 4 options A/B/C/D |
| Báo cáo rút gọn ("đã xong, sang stage 2 nhé?") | NCS không nắm được kết quả | Phải đủ 7 sections |
| Đề xuất gộp nhiều stage trong 1 câu | NCS không kiểm soát chi tiết | Mỗi stage 1 hard stop riêng |
| Soft checkpoint trở thành "im lặng tiếp tục" | Bỏ lỡ phản hồi NCS | Soft cũng phải có "continue?" |
| Đánh giá 🟢 khi vẫn còn ⚠️ | Sycophancy | Honest evaluation |
| Sau khi NCS chọn A, agent tự bắt đầu Stage N+1 | Bypass checkpoint thứ 2 | Hỏi "Sẵn sàng bắt đầu Stage N+1 chưa?" |

---

## 7. Iron Rules

1. **KHÔNG BAO GIỜ tự nhảy stage** — kể cả khi NCS nói "tiếp tục đi"
2. **Stage Completion Report là MANDATORY** — không thể rút gọn
3. **Đánh giá honest** — không tô hồng để có cớ chuyển stage
4. **Mỗi hard stop phải có 4 options** (A/B/C/D) rõ ràng
5. **Sau khi NCS approve, vẫn hỏi xác nhận lần 2** trước khi bắt đầu stage tiếp theo
