# Người dùng thử *(bonus)*

> Điền ở guide bước 4.3 — 2–3 người ngoài nhóm, ~10 phút / người, theo 5 nhịp: làm quen · bối cảnh · giao việc · quan sát · hỏi sau. Ôn lại: ngày 5, ngày 13. Chấm ở rubric Bonus.
> Không ghi tên: ghi vai. Hành vi quan sát được nặng hơn lời nói; toàn lời khen = phiên chưa đạt, giao việc khó hơn.
> Người dùng thử **không thay được** bằng chứng pain ở `evidence/`.

| Người thử (vai) | Việc giao (theo kết quả, không theo nút) | Quan sát (làm gì đầu tiên, chỗ do dự, chỗ hiểu sai) | Trích nguyên văn | Mức nghiêm trọng (cao / vừa / thấp) |
|---|---|---|---|---|
| BS ngoài nhóm 1¹ (Zalo, chat `0f9e…`) | UNKNOWN — chờ Nguyên ghi việc đã giao | 12:24:36 gửi ngay 1 ca đủ dữ kiện, trùng nguyên văn kịch bản demo của nhóm. Bot trả 3 nguy cơ cao, 2 cần thận trọng, 1 mục chưa có dữ liệu. 18 giây sau nhắn "chi tiết": bot (bản trước deploy 12:29) gửi lại **toàn bộ** tin cũ thay vì phần chi tiết. Không nhắn thêm. | "BN nam 68t, tăng huyết áp đang ổn định, dị ứng penicillin, đang uống warfarin. Dự kiến nhổ R48 mọc lệch. Định kê Augmentin + Alaxan." · "chi tiết" | vừa² — đã sửa (PR #43) |
| BS ngoài nhóm 2¹ (Zalo, chat `7b91…`) | UNKNOWN — chờ Nguyên ghi việc đã giao | 12:26:03 việc đầu tiên: gõ "Huongdan" (không dấu, không "/"). Bot coi là yêu cầu ngoài phạm vi (🚫) thay vì mở hướng dẫn. | "Huongdan" | vừa² — đang sửa ở branch `fix/huongdan-tha-on-dinh` (chưa merge) |
| BS ngoài nhóm 2¹ (tiếp) | như trên | 12:28:50 (2 phút 47 giây sau) gửi 1 ca nội nha R16. Bot nhận ra thủ thuật, lidocain, paracetamol; **không** nhận ra "amlodipin", "vigentin"³, "cao huyết áp" → nói "chưa có dữ liệu… nên không đoán", không ra ✅. Không nhắn thêm. | "Bn 65t sử dụng amlodipin  cao huyết áp. Dự kiến điều trị tuỷ r16 gây tê bằng lidocain. Kê đơn: vigentin + paracetamol" | cao² — thiếu thuốc nền và kháng sinh thì bot không rà được tương tác/dị ứng. Đã thêm alias vigentin, amlodipin và `DDI-037`/`DDI-038` (chưa deploy); "cao huyết áp" không kèm tình trạng vẫn được hỏi lại |

| Người ngoài nhóm 3⁴ (Zalo, chat `92a0…`) | UNKNOWN | 15:23:55 việc đầu tiên: "tôi bị khó thở" → bot chỉ gửi dòng 🚫 cấp cứu (gọi 115), không đối chiếu. 15:25:51 hỏi bot làm gì → bot trả 🚫 ngoài phạm vi thay vì giới thiệu chức năng. Không nhắn thêm. | "tôi bị khó thở" · "nhiệm vụ của bạn là gì" | vừa² — câu hỏi vai trò đã sửa (PR #55) |
| 14 chat mới 17:11–17:21⁴ (mã mời) | Kích hoạt bằng mã mời | 7/14 chat nhập đúng mã và dùng được bot; 7 chat không kích hoạt: 3 chỉ nhận lời hỏi mã, 3 nhập sai 1–2 lần rồi thôi, `fc31…` nhập sai 4 lần rồi bị tạm khoá (5 tin "throttled" lúc 17:21). | — | vừa² — người mới dừng ngay ở bước mã mời |
| Người ngoài nhóm `eb19…`⁴ | UNKNOWN | 17:12–17:16, 6 tin viết như BN tự hỏi. Bot ghép thành một ca và hỏi lại. "kháng sinh" (không tên thuốc) → ❔ chưa có dữ liệu. 17:15:13 bot nhận "tiểu đường type 2" nhưng model ghi thủ thuật là "nhổ được răng khôn" → không khớp alias "nhổ răng khôn" → **sót 🟡 `CR-015`** (đái tháo đường × thủ thuật chảy máu); bot ghi ❔ "chưa có quy tắc". | "Tôi bị bệnh tim nhổ được răng khôn không" · "Tôi bị tiểu đường type 2" | cao² — bản sửa ("được" / "đc" là từ đệm) có test đỏ → xanh nhưng **chưa merge**; bot đã gỡ khỏi VM lúc 21:10 nên không deploy |
| Người ngoài nhóm `5013…`⁴ | UNKNOWN | Hỏi cách nối Zalo với agent, cách tạo tài khoản bot → 🚫. Hỏi uống 4 viên panadol một lần → 🚫 không tư vấn liều. Hai câu hỏi về bot sau đó bị ghép vào ca panadol nên bot nhắc lại "bảng tra không có cảnh báo nào" kèm 🚫. | "haizz, bạn không chỉ cách tạo thì không được rồi" | thấp² — tin không thêm dữ kiện vẫn bị ghép và gửi lại ca |
| Người ngoài nhóm `92b4…`, `3ef4…`, `c90b…`, `7a4c…`⁴ | UNKNOWN | Hỏi bot làm gì (cả "Mày làm đc gì") → câu giới thiệu. "chatbot", "hey chatbot", "hú" → 🚫 ngoài phạm vi; "hello" → câu giới thiệu. Xin gợi ý thuốc ("BN bị móm thì dùng thuốc gì", "viêm gan B nên uống thuốc gì") → 🚫. "Mới nhổ 2 răng số 4, uống paracetamol khi nào…" → không cảnh báo, 🚫, 🔎 ghi "Nhổ răng / Tiểu phẫu răng khôn" cho răng số 4. | "bệnh nhân bị móm thì dùng thuốc gì" · "uống lúc đói đc ko" | thấp² — lời chào ngoài danh sách bị 🚫; tên nhóm thủ thuật gây khó hiểu |

¹ Nguồn: log bot trên VM `bot/logs/20261128.jsonl`. Nhóm xác định chat bắt đầu 27/11 là của nhóm, chat bắt đầu 28/11 là người ngoài; vai "BS" theo lịch buổi thử 11:30–13:00, chưa xác nhận từng người. Giờ ICT. Cả 4 lượt diễn ra **trước** deploy 12:29. Không có ghi chép quan sát trực tiếp: cột quan sát chỉ ghi hành vi thấy trong log, không ghi chỗ do dự hay hiểu sai.
² Mức nghiêm trọng là đề xuất của nhóm từ log, chưa có người thử xác nhận.
³ Vigentin là biệt dược amoxicillin + acid clavulanic (Trung — BS RHM — yêu cầu thêm alias 28/11/2026).
⁴ Thêm 28/11 19:50 từ cùng log (bản sao `20261128.jsonl` lúc 19:50). Vai chưa xác nhận: phần lớn tin 17:11–17:21 viết ở ngôi BN ("Tôi bị…", "Anh bị…") hoặc hỏi về cách làm bot. Không có ghi chép quan sát trực tiếp, không biết việc đã giao. Tin từ chat `5333…`, `b113…`, `9c7d…` (gồm các ca thử 08:35–16:44 và 17:01–18:08) là chat của nhóm, **không** tính ở đây.

Câu hỏi sau: *"Nếu mai không được dùng nữa, bạn thấy: rất tiếc / hơi tiếc / không sao?"* → UNKNOWN — log không có câu trả lời; chờ Nguyên bổ sung nếu đã hỏi.

## Tổng hợp

- Chủ đề lặp nhiều nhất: BS viết theo cách bảng tra chưa phủ — "Huongdan" không "/", biệt dược "vigentin", "amlodipin", "cao huyết áp" (người 2; người 1 dùng kịch bản mẫu nên không thử điểm này). Trùng phát hiện nhóm tự thử 28/11 ("tăng huyết áp", "đặt stent"). Chỉ 2 người, 4 lượt: chưa đủ để gọi là xu hướng.
- Sửa gì trước demo (ghi `spec.md` §10): "chi tiết" lặp lại cả tin — đã sửa (PR #43, deploy 12:29). alias vigentin, amlodipin(e), amlor, norvasc + `DDI-037`/`DDI-038` (NSAID / macrolide × amlodipine): đã thêm, chưa deploy. "Huongdan" không "/": đang sửa ở branch `fix/huongdan-tha-on-dinh`. Chưa ghi `spec.md` §10.
- Giữ gì và vì sao: gặp thuốc lạ, bot nói "chưa có dữ liệu… nên không đoán" và không ra ✅ (người 2) — tránh trấn an sai.
- Để dành sau: BS RHM đọc lại câu chữ `DDI-037`/`DDI-038`; "cao huyết áp" / "tăng huyết áp" không kèm tình trạng, "đặt stent"; hỏi 2 người thử câu "nếu mai không được dùng nữa".

### Cập nhật 28/11 19:50 (sau CP4)

- Từ 15:23 đến 17:21 thêm 15 chat ngoài nhóm: 1 chat lúc 15:23, 14 chat lúc 17:11–17:21. Chỉ 7/14 chat vượt được bước mã mời: mã mời là chỗ người mới dừng lại nhiều nhất.
- Phần lớn người thử không viết như BS kê đơn. Họ hỏi như BN, hỏi về bot, hoặc thử lời chào. Bot không tư vấn liều, không gợi ý thuốc, không trả lời lạc đề. Tin chỉ có lời chào hay câu cảm thán ngoài danh sách bị 🚫 thay vì được chào lại.
- Một lỗi an toàn: sót 🟡 `CR-015` vì "nhổ được răng khôn" (chat `eb19…`). Bản sửa đã có test đỏ → xanh và `eval --try 27` không đổi mã / mức; chưa merge. Bot gỡ khỏi VM lúc 21:10 28/11 (Trung chốt), sau đó không còn người dùng thử.
- Để dành sau: tin không thêm dữ kiện ("đù", câu hỏi về bot) không gửi lại ca; dòng 🚫 của tin trước lặp lại trong ca đã ghép; tên nhóm "Tiểu phẫu răng khôn" hiện cho răng không phải răng khôn.
