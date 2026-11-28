# Reflection — Nguyễn Bảo Trung

> Đội trưởng nhóm `TDLN` (Lớp `L3B` · Track `B` — Y tế) · MSSV `2A202604013`.

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   - Đội trưởng, BS RHM. Phụ trách chuyên môn lâm sàng và nộp các checkpoint ([TEAMS.md](../TEAMS.md), [team-plan.md](../docs/team-plan.md) §C).
   - Phỏng vấn 5 BS RHM ngoài nhóm ([P1](../evidence/interviews/P1.md)–[P5](../evidence/interviews/P5.md), tổng hợp ở [summary.md](../evidence/summary.md)).
   - Duyệt nội dung lâm sàng của [clinical_risk_rules.csv](../data/clinical_risk_rules.csv) (29 rule `CR`) và alias thuốc. Chấm chéo 5 output CP2 cùng Đức.
   - Sau CP4, đọc log bot Zalo trên VM và duyệt từng bản sửa: tên nhóm "NSAID" và tin tả BN khác (PR `#55`), kháng sinh `CR-024`–`CR-029` và `DDI-039`–`DDI-043` (PR `#57`), BS đổi thuốc định kê (PR `#58`), gọi model thử lại khi API quá tải (PR `#59`). Ghi người dùng thử ở [validation/log.md](../validation/log.md).

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   - Dùng Claude Code (Claude Opus 5.5) để:
     - đọc log VM;
     - soạn rule mới kèm nguồn SmPC trên EMC (mục 4.3 / 4.4);
     - viết code sửa kèm test fail trước rồi pass;
     - chạy `eval --try 27`;
     - deploy lên VM sau khi mình duyệt.
   - Nội dung lâm sàng và mức cảnh báo do mình chốt. Ví dụ `CR-024`: dị ứng penicillin × cephalosporin, HIGH, hỏi loại phản ứng.
   - Chỗ phải sửa:
     - Bot (code do AI viết) trả 🚫 ngoài phạm vi cho câu "nhiệm vụ của bạn là gì". Mình yêu cầu trả lời bằng chức năng của bot.
     - AI chưa có rule tương tác hay dị ứng giữa các kháng sinh. Mình chỉ ra chỗ thiếu.
     - AI ghi một số ca thử của chính nhóm (chat `5333…`) là "chat ngoài nhóm" trong `spec.md` §10. Phát hiện lúc đối chiếu danh sách chat của nhóm ngày 28/11 19:50.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   - Chọn **`B13`**: viêm mô tế bào má, kê paracetamol + azithromycin. Câu này trượt ở cả hai lượt ([eval/report.md](../eval/report.md)).
     - Bot nhận đúng hai thuốc, nhưng không nói bảng chưa có quy tắc cho cặp này.
     - Bot cũng không nhắc BS đánh giá trực tiếp sớm cho một ca nhiễm trùng cấp.
   - Bài học: tin trả lời không có cảnh báo thì BS dễ hiểu là "đã kiểm đủ". Với BS, câu "bảng chưa có dữ liệu" quan trọng ngang một cảnh báo.
   - Log thật ngày 28/11 cho thấy cùng kiểu lỗi: "nhổ được răng khôn" không khớp alias nên bot sót 🟡 `CR-015`. Đọc log phải xem cả dòng ❔, không chỉ dòng 🔴 / 🟡.
