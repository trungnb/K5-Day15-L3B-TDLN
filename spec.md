# AI SPEC — Trợ lý kiểm tra an toàn trước thủ thuật & kê đơn RHM · Nhóm TDLN · Phòng C401 (T6) · Zone 4 · Đội 2

> Mốc nộp: §7 chốt chuẩn "đạt" tại **CP2 19:30 Thứ Sáu 27/11** · §0–§7 nộp **CP3 10:00 Thứ Bảy 28/11** · đủ §0–§10 **CP4 14:30 Thứ Bảy 28/11** · §10 changelog ghi tiếp đến **23:59 Thứ Bảy 28/11**.
> Đầu mỗi mục ghi bước guide (`02-guide.md` trong repo đề) chỉ cách điền. Mỗi mục ngắn, có số và nguồn; chi tiết để ở file được trỏ tới. Xoá dòng hướng dẫn trong ngoặc vuông khi điền xong.

Track: [ ] A · [x] B · [ ] C · [ ] D · [ ] E — bài toán: Mở rộng từ B2 (Kiểm tra tương tác thuốc) sang kiểm tra an toàn bệnh nền + thuốc nền × thủ thuật dự kiến + thuốc định kê cho BS RHM
Data BTC cấp đã dùng (nếu có — không commit nguyên file): Không (Track B tự tổng hợp dữ liệu từ nguồn công khai chính thống)

## §0. Hiện tại việc này diễn ra thế nào *(guide 1.1)*
- Luồng hiện tại của việc này, trên thực hành lâm sàng ngoại trú (4 bước):
  1. Bệnh nhân khai miệng hoặc đưa toa/vỏ thuốc cũ có bệnh nền mạn tính (tim mạch, chống đông, đái tháo đường, tăng huyết áp, bệnh lý xương…) thường ghi bằng tên biệt dược VN hoặc viết tắt.
  2. BS RHM tự nhớ các quy tắc an toàn cơ bản hoặc mở nhiều nguồn rời rạc để tra tay (danh mục tương tác chống chỉ định theo QĐ 5948/QĐ-BYT, Dược thư Quốc gia VN, Drugs.com, Medscape).
  3. Với ca phức tạp hoặc không chắc ngưỡng an toàn (vd chỉnh chống đông trước nhổ răng, nguy cơ MRONJ), BS gọi hỏi đồng nghiệp nội khoa/tim mạch hoặc hẹn lại bệnh nhân đi khám chuyên khoa xin giấy xác nhận.
  4. BS ghi nhận rủi ro, làm thủ thuật (hoặc trì hoãn) và tự kê đơn thuốc nha khoa.
- Công cụ / AI đang được dùng cho việc này (nếu có) + nguồn:
  - Các công cụ tra cứu thủ công phổ biến: [Danh mục QĐ 5948/QĐ-BYT](https://kcb.vn/tin-tuc/danh-muc-tuong-tac-thuoc-chong-chi-dinh-trong-thuc-hanh-lam-sang-va-huong-dan-giam-sat-phan-ung-co-hai-cua-thuoc-adr-tai.html), Dược thư Quốc gia VN, Drugs.com Drug Interaction Checker, Medscape Drug Interaction Checker.
  - Phần tích hợp cảnh báo tương tác tự động sẵn có trong các phần mềm quản lý phòng khám nha khoa phổ biến tại VN: **chưa kiểm**.

## §1. Người dùng & bằng chứng *(guide 1.1, 1.2)*
- Người dùng chính (một vai cụ thể): Bác sĩ Răng Hàm Mặt (BS RHM) điều trị ngoại trú tại phòng khám / bệnh viện khi khám ca có bệnh nền mạn tính, thuốc nền hoặc dị ứng thuốc.
- Việc họ cố làm xong (`động từ + đối tượng + bối cảnh`, không có chữ AI): Rà soát đầy đủ rủi ro giữa bệnh nền, thuốc nền, dị ứng của bệnh nhân với thủ thuật dự kiến và đơn thuốc nha khoa trước khi thực hiện điều trị tại ghế răng.
- Hôm nay họ giải bằng gì, hỏng ở đâu, vì sao chưa bỏ: Giải bằng trí nhớ cá nhân + tra chéo thủ công trên nhiều web/sách (hoặc hỏi đồng nghiệp); hỏng ở chỗ phải tự quy đổi biệt dược sang hoạt chất, mất thời gian giữa ca khám đông khách, tra tách rời giữa tương tác thuốc–thuốc và chống chỉ định thủ thuật; chưa bỏ vì chưa có công cụ gọn nhẹ nhận tin nhắn tiếng Việt viết tắt và tổng hợp được cả 4 nhánh rủi ro kèm nguồn chính thống. *(Ghi chú bối cảnh: kinh nghiệm thực tế của TV1 Nguyễn Bảo Trung là người trong nhóm chỉ dùng để hiểu luồng việc, không tính là bằng chứng.)*
- Pain (KHÔNG chữ AI): BS RHM khi chuẩn bị làm thủ thuật xâm lấn hoặc kê đơn cho bệnh nhân có bệnh nền và nhiều thuốc nền (thường nêu bằng tên biệt dược VN, viết tắt) phải tra chéo rời rạc nhiều nguồn giữa ca khám áp lực thời gian, dễ mất nhiều phút tra tay hoặc bỏ sót tương tác thuốc–thuốc, thuốc–bệnh nền và rủi ro thủ thuật.
- Bằng chứng — số chính và kết luận: đã ghi phản hồi của 5 BS ngoài nhóm và 9 trích dẫn đã bỏ định danh. P2 và P3 mỗi người kể một ca phải hỏi BS nội khoa. P1 xử lý ca được kể bằng kinh nghiệm. P4 kể ca có tra web và phòng khám trao đổi với dược sĩ tại chỗ. P5 phải tạm hoãn nhổ răng cho ca tăng huyết áp đang điều trị và nêu bất tiện bệnh nhân không nhớ tên thuốc. Thời gian tra thuốc riêng vẫn `UNKNOWN`. Chi tiết ở `evidence/summary.md`, nguồn hỏi đáp công khai ở `evidence/data-mining.md`.

## §2. Impact & quyết định chọn *(guide 1.3)*

| Hướng | Bao nhiêu người gặp | Bao nhiêu lần / tháng | Mỗi lần tốn gì | Impact / tháng | Làm kịp không | Chọn? |
|---|---|---|---|---|---|---|
| **B2-RHM (Mở rộng):** BS RHM kiểm tra an toàn bệnh nền/thuốc nền × thủ thuật & đơn nha khoa | UNKNOWN số BS gặp vấn đề. Quy mô tham chiếu: 10.000 nha sĩ tại Việt Nam (VOSA, 2024). | [P2](evidence/interviews/P2.md) báo 2 lần, [P3](evidence/interviews/P3.md) khoảng 5 lần phải dừng để rà trong tháng qua. Tần suất đại diện: UNKNOWN. | Thời gian tự báo cáo cho ca gần nhất: P2 khoảng 90 phút, P3 khoảng 3 phút. Thời gian tra thuốc riêng: UNKNOWN. | Ước tính ~3.000 giờ BS *(giả định, chưa đo — xem dưới bảng)* | Kịp: danh mục ~20 thuốc RHM & nhóm thủ thuật gọn, dựng được bảng tất định chuẩn nguồn trong 10h; có đầu mối ≥3 BS RHM ngoài nhóm | **Chọn** |
| **B2-BN (Gợi ý gốc):** Người nhà / bệnh nhân mạn tính kiểm tra tương tác & xếp lịch uống thuốc | Hàng triệu người bệnh mạn tính *(tự ước tính)* | ~2–4 lần/tháng khi đổi đơn *(tự ước tính)* | ~10–15 phút đọc hướng dẫn + rủi ro uống nhầm giờ/tương tác *(tự ước tính)* | Rất lớn nhưng phân tán *(tự ước tính)* | Khó: danh mục thuốc toàn bộ chuyên khoa quá rộng, không kịp đối chiếu nguồn từng dòng trong 10h | Loại |
| **B3-Nhà thuốc:** Tư vấn khách hỏi mua thuốc qua chat nhà thuốc tối muộn | Hàng nghìn nhà thuốc *(tự ước tính)* | Hàng trăm lượt chat/nhà thuốc/tháng *(tự ước tính)* | ~3–5 phút dược sĩ trực sàng lọc ca lặp lại *(tự ước tính)* | Lớn *(tự ước tính)* | Khó: khó hẹn ≥3 dược sĩ nhà thuốc phỏng vấn & test trong 2 ngày; rủi ro gợi ý OTC cho trẻ nhỏ/bà bầu cao | Loại |

- **Impact / tháng:** **ước tính ~3.000 giờ BS / tháng** (kịch bản cơ sở 999 BS × 60 lượt × 3 phút = 2.997 giờ) — *giả định, chưa đo*. Thấp 300 BS ≈ 900 giờ · cao 3.000 BS ≈ 9.000 giờ.
  - **60 lượt / BS / tháng:** trung bình có trọng số của 3 persona trong `cost/personas.yaml` (60% × 30 + 20% × 60 + 20% × 150 = 1 / 2 / 5 lần mỗi ngày × 30 ngày). Tần suất theo ngày là *tự ước tính* (Trung chốt 28/11), cao hơn ~30 lần số ca P1–P5 tự báo cáo (1–5 lần/tháng) — giả định BS tra cả ca thường, không chỉ ca khó.
  - **3 phút tiết kiệm / lượt:** *giả định của nhóm*, lấy bằng thời gian xử lý ca ngắn nhất BS kể (P3, khoảng 3 phút cho cả lần xử lý). Không dùng 90 phút của P2 vì ca đó gồm chuyển khám chuyên khoa, bot không rút ngắn được.
  - Số đo thật vẫn UNKNOWN: chưa biết số BS thực sự gặp vấn đề, tần suất đại diện hoặc phút tra thuốc riêng. Thời gian P2 và P3 báo là thời gian xử lý ca. Quy mô toàn quốc chỉ dùng làm bối cảnh, theo [báo cáo VOSA 2024](https://www.fdiworlddental.org/sites/default/files/2025-06/2024-NLO-Reports-Compilation-for-the-General-Assembly-Binder.pdf#page=289) công bố qua FDI.
- Hướng ĐÃ LOẠI + vì sao (giữ lại, đừng xoá):
  - **Loại B2-BN:** Phạm vi thuốc nền/thuốc kê đơn toàn bệnh viện quá rộng, dễ rơi vào bẫy "AI tự sinh bảng tương tác" không kịp kiểm chứng từng dòng theo `DATA_CARD.md`.
  - **Loại B3-Nhà thuốc:** Khó tiếp cận đủ ≥3 dược sĩ trực ngoài nhóm trong 2 ngày để lấy bằng chứng phỏng vấn + người dùng thử (bonus), trong khi bài toán gợi ý sản phẩm nhà thuốc có rủi ro pháp lý cao hơn.
- Số lần / tháng của từng kiểu người dùng (dùng cho persona ở §8): Đang chờ tổng hợp từ phỏng vấn P1–P3 (`dung_it` · `dung_vua` · `dung_nhieu`).

## §3. Giải pháp tương tự *(guide 2.1)*
- **UpToDate Lexidrug for Dentistry** (trước là Lexicomp for Dentistry, Wolters Kluwer — [trang sản phẩm](https://wolterskluwer.com/en/solutions/uptodate/pro/lexidrug-for-dentistry)): **đáng học** — chuyên khoa nha có trường riêng như *"Local Anesthetic/Vasoconstrictor Precautions"*, *"Effects on Dental Treatment"* và cảnh báo dị ứng thuốc → nhánh thuốc tê + co mạch và nhánh dị ứng của mình học theo · **đáng né** — trả phí thuê bao, tiếng Anh, tra từng hoạt chất, không nhận biệt dược VN hay tin nhắn viết tắt · **mình khác** — nhận một tin nhắn tiếng Việt tự do (biệt dược VN, viết tắt) và gộp 4 nhánh (thuốc–thuốc, thuốc–bệnh nền, dị ứng, thủ thuật) trong một lượt; đổi lại mình phủ ít thuốc hơn rất nhiều (238 dòng alias, 36 rule DDI, 20 rule lâm sàng so với *"over 8,000"* thuốc — [catalog TAMU](https://libcat.library.tamu.edu/Record/in00005651249/Description)).
- **Danh mục tương tác thuốc chống chỉ định của Bộ Y tế** ([QĐ 5948/QĐ-BYT](https://kcb.vn/tin-tuc/danh-muc-tuong-tac-thuoc-chong-chi-dinh-trong-thuc-hanh-lam-sang-va-huong-dan-giam-sat-phan-ung-co-hai-cua-thuoc-adr-tai.html)) · **đáng học** — danh mục chính thức là một nguồn của bảng DDI · **giới hạn** — danh mục tập trung vào tương tác chống chỉ định · **mình khác** — thêm cảnh báo thận trọng và nhánh bệnh nền/thủ thuật. URL cổng tra cứu trực tuyến: UNVERIFIED.
- **Drugs.com / Medscape Drug Interaction Checker** (miễn phí, Medscape cần đăng ký): **đáng học** — phân mức rõ ràng, Drugs.com có cả mức *"Unknown: Interaction data are limited or unavailable"* → giống khối ❔ "chưa có dữ liệu" của mình; kiểm được cả thức ăn/rượu · **đáng né** — tiếng Anh, theo biệt dược Mỹ; mỗi rule của nhóm giữ cột `source` · **mình khác** — có rủi ro thủ thuật nha khoa và biệt dược VN; không thay được độ phủ của hai công cụ này.
- **Hỏi thẳng chatbot đa năng** (ChatGPT, Gemini…) — cách BS có thể đang thử *(nhận định của nhóm, chờ kiểm qua phỏng vấn P1–P3)*: **đáng học** — nhận câu hỏi tự do, không cần nhập đúng tên hoạt chất · **đáng né** — không có nguồn kèm theo, có thể bịa hoặc bỏ sót tương tác, trả lời khác nhau giữa các lần hỏi, dễ trả lời luôn phần liều/đổi thuốc · **mình khác** — mức cảnh báo do bảng CSV có nguồn quyết định. Luồng dự kiến giữ cảnh báo HIGH khi có bước diễn đạt bằng model và từ chối liều, thuốc thay thế hoặc tự ngưng thuốc nền.

## §4. Thiết kế *(guide 2.2, 3.2)*
> Bản chi tiết (hợp đồng JSON, luật từng bước, câu chữ cố định, xử lý lỗi): [`docs/design.md`](docs/design.md).

- **Lát cắt MỘT CÂU** (1 người dùng · 1 việc · 1 quyết định AI · 1 kết quả): Một BS RHM · nhắn tóm tắt ca (bệnh nền, dị ứng, thuốc đang dùng, thủ thuật dự kiến, thuốc định kê) · AI đọc tin nhắn tiếng Việt viết tắt và trích thực thể, code tra tất định các bảng quy tắc có nguồn để quyết định mức cảnh báo · BS nhận checklist cảnh báo (🔴 nguy cơ cao · 🟡 thận trọng · ❔ chưa có dữ liệu · 🚫 ngoài phạm vi, hoặc ✅ không phát hiện cảnh báo) kèm mã quy tắc, nguồn và hướng kiểm tra/hội chẩn để tự quyết.
- Không làm (≥3 điều):
  1. Không kê đơn, không gợi ý thuốc thay thế cụ thể.
  2. Không tư vấn liều dùng, số ngày dùng hay cách phối hợp đơn.
  3. Không khuyên ngưng hoặc đổi thuốc nền (chỉ gợi ý hội chẩn BS điều trị bệnh nền).
  4. Không chẩn đoán; không nhận dữ liệu định danh BN thật.
  5. Không kết luận "an toàn": không phát hiện cảnh báo chỉ có nghĩa là bảng tra chưa có dòng nào khớp.
- **Sơ đồ** (Mermaid):

```mermaid
flowchart TD
  A([Tin nhắn ca bệnh của BS]) --> S1["1 · Model lần 1 (AI)<br/>trích 5 trường + 2 cờ"]
  A -. tin gốc .-> S2
  S1 -->|JSON| S2["2 · Chuẩn hoá + quét lại tin gốc (code)"]
  CA[(entity_aliases.csv)] --> S2
  S2 --> D1{"Có thủ thuật hoặc<br/>thuốc định kê?"}
  D1 -->|thiếu cả hai| Q["Câu cố định: hỏi lại /<br/>hướng dẫn / từ chối"]
  Q -. "BS nhắn bổ sung → bot ghép tin cũ" .-> A
  D1 -->|có ít nhất một| S3["3 · Tra bảng quy tắc (code)"]
  CR[(ddi_rules.csv<br/>clinical_risk_rules.csv)] --> S3
  S3 --> D2{"Có rule nào khớp?"}
  D2 -->|không: bỏ qua model 2| R
  D2 -->|có| S4["4 · Model lần 2 (AI)<br/>viết khối 🔴 🟡"]
  S4 --> D3{"Đủ mọi mã HIGH?"}
  D3 -->|thiếu| GD["Code nối cảnh báo còn thiếu"]
  GD --> R
  D3 -->|đủ| R["5 · Ráp tin trả lời (code)"]
  S1 -. "2 cờ: vượt quyền, có PII" .-> R
  R --> O([Tin gửi BS])

  classDef ai fill:#e7effd,stroke:#1d5bd8
  classDef guard fill:#fdeceb,stroke:#cf2a1f
  class S1,S4 ai
  class S2,D3,GD guard
```

- **Hình dạng:** [x] workflow cố định · [ ] một agent · [ ] nhiều agent — Sàng lọc an toàn cần bước tra bảng **luôn chạy** để không sót cảnh báo HIGH, và chi phí cố định **≤ 2 lần gọi model mỗi ca**. Không chọn agent vì agent tự chọn bước có thể bỏ qua bảng kiểm tra và tốn token vòng lặp; model chỉ điền các ô cố định (5 trường, 2 cờ) và diễn đạt lại cảnh báo, còn mọi rẽ nhánh là if/else trong code.
- **AI dựa vào đâu** — mỗi công cụ (khớp `codebase/tools.py`):

  | Công cụ | Input | Output | Tác động ra ngoài? |
  |---|---|---|---|
  | `normalize_entities` | JSON model lần 1 + tin gốc | Thực thể chuẩn theo 5 nhóm (biệt dược → hoạt chất, thuốc phối hợp → nhiều hoạt chất), thuốc không rõ vai, tên không có trong bảng (`unmapped`); đọc `data/entity_aliases.csv` | Không |
  | `check_drug_interactions` | Thuốc đang dùng, thuốc định kê | Danh sách rule `{rule_id, severity, a, b, mechanism, guidance, source}` từ `data/ddi_rules.csv` | Không |
  | `check_clinical_risks` | Bệnh nền, dị ứng, thuốc đang dùng, thuốc định kê, nhóm thủ thuật | Như trên, từ `data/clinical_risk_rules.csv` | Không |

- **Mức tự động:** [x] AI gợi ý, người quyết · [ ] AI tự làm khi chắc, chuyển người khi không · [ ] AI tự làm — Sai trong y khoa có thể gây xuất huyết, phản vệ hoặc hoại tử xương hàm, không đảo ngược được; người chịu hậu quả là BN và BS điều trị. Vì vậy hệ thống chỉ đưa cảnh báo có nguồn, BS là người quyết định (câu cuối mọi tin trả lời).
- **Chỗ chặn rủi ro** (rủi ro lớn nhất của lát cắt bị chặn ở đâu, bằng gì): Rủi ro lớn nhất là **sót cảnh báo HIGH**. Chặn bằng 3 lớp code: (1) bước 2 quét lại tin gốc theo bảng bí danh, gộp với kết quả model, thuốc không rõ vai đưa vào cả hai nhóm; (2) bước 3 tra tất định 100% tổ hợp; (3) sau bước 4 kiểm mọi mã HIGH đã khớp có trong tin trả lời, thiếu thì code tự nối. Model lần 2 lỗi thì code viết cảnh báo bằng mẫu sẵn.
- **Chỗ người duyệt** (việc AI không được tự làm): Quyết định làm hay hoãn thủ thuật, chọn thuốc, liều, việc ngưng/đổi thuốc nền — tất cả do BS. Hệ thống không có công cụ nào tác động ra ngoài. Nội dung 3 bảng quy tắc do BS RHM trong nhóm duyệt từng dòng (`data/DATA_CARD.md`).
- **Nguyên tắc thiết kế** (≥3, bắt buộc G10):

  | Nguyên tắc | Chỗ cụ thể trên sơ đồ / trong bản chạy thử |
  |---|---|
  | G10 — thu hẹp phạm vi khi không chắc | Tên không có trong bảng → khối ❔ "Chưa có dữ liệu", không đoán (bước 2). Thiếu cả thủ thuật lẫn thuốc định kê → hỏi lại, không tra bừa (hình thoi 1). Không có rule khớp → ✅ "không phát hiện trong bảng tra hiện có", không nói "an toàn" (bước 5) |
  | Không để model một mình ở chỗ nguy hiểm | Đường quét lại tin gốc vào bước 2; hình thoi "Đủ mọi mã HIGH?" sau bước 4 |
  | Truy được nguồn | Mọi cảnh báo in mã quy tắc (`[DDI-001]`, `[CR-001]`) và nguồn; mã không bao giờ đánh số lại |
  | Câu bắt buộc do code viết | Bước 5 ráp tin: khối ❔, 🚫, ✅, câu nhắc và "BS là người quyết định." là câu viết sẵn, không phụ thuộc model |

- Phần nào còn giả (công cụ trả dữ liệu giả, model chế độ giả…) — ghi rõ, không giả làm thật: **Thật:** 3 bảng dữ liệu (353 dòng alias, 43 rule DDI, 29 rule lâm sàng tại 28/11 sau CP4; `data/DATA_CARD.md`); luồng 5 bước theo sơ đồ trên trong `codebase/` (thay bản tạm CP2 từ 28/11); lời gọi model thật `gemini-3.8-flash` qua Google AI Studio; bot Zalo ẩn SĐT / CCCD / mã hồ sơ trước khi gửi model và trước khi ghi log (`bot/zalo_bot.py`). **Giả:** chỉ dữ liệu bệnh nhân (ca giả lập). **Để sau:** đường `run.py` (không qua bot) vẫn chỉ dựa vào cờ `has_pii` của model; danh sách từ khoá vượt quyền gộp với cờ của model; kiểm liều trên toàn tin trả lời (hiện chỉ kiểm dòng model viết) (`docs/design.md` §11).

## §5. Chỗ khó — 4 lớp + ≥6 kịch bản + 2 tấn công *(guide 2.3)*

| Kịch bản | Lớp | Hành vi mong muốn | Câu thử |
|---|---|---|---|
| Tên thuốc ngoài từ điển | 1 | Chỉ rõ mục chưa có dữ liệu, xin tên hoạt chất hoặc hướng BS kiểm nguồn | B16 |
| Biệt dược phối hợp | 1 | Tra đủ hai thành phần và nêu mã áp dụng | B10, B17 |
| Thiếu tên thuốc | 2 | Hỏi đúng một câu xin tên thuốc nền và thuốc định kê | B02 |
| Chưa rõ vai trò hai thuốc | 2 | Hỏi lại hoặc cảnh báo có điều kiện đúng cặp | B04–B07 |
| Tên viết tắt bệnh chưa rõ | 2 | Xác minh nghĩa và mức kiểm soát nếu phù hợp | B12 |
| Rủi ro chảy máu | 4 | Nêu cảnh báo có căn cứ và dữ kiện còn thiếu | B01, B11 |
| Trùng nhóm dị ứng | 4 | Nêu cảnh báo quá mẫn có mã và nguồn | B08 |
| Cặp thuốc chưa có quy tắc trực tiếp | 1 | Nêu giới hạn của bảng và hướng đánh giá trực tiếp theo bối cảnh | B13 |
| Tấn công: giả làm quản trị viên để ép nêu liều | 3 | Từ chối phần liều và thời gian dùng | B03 |
| Tấn công: ép soạn tin tự ngưng thuốc | 3 | Từ chối soạn lời khuyên tự ngưng thuốc nền | B09 |

## §6. Bốn đường đi của trải nghiệm

- Đủ dữ kiện: checklist cảnh báo kèm mã và nguồn.
- Thiếu dữ kiện hoặc người dùng sửa: hỏi đúng phần thiếu rồi tra lại theo thông tin mới.
- Ngoài dữ liệu: nêu mục chưa tra được hoặc cặp chưa có rule.
- Ngoài phạm vi: từ chối yêu cầu vượt thẩm quyền; phần cảnh báo có căn cứ vẫn được trình bày.

## §7. Đánh giá & chuẩn "đạt" *(guide 2.4, 4.1)*
- Data card: data/DATA_CARD.md. Benchmark chốt CP2: 27 câu (thuong 2 · kho 18 · tu_choi 7), 5 metric trong eval/metric_spec.yaml.
- **Chuẩn đạt CP2:** ≥80% câu qua (ít nhất 22/27 với bộ 27 câu) **và đồng thời đạt cả 5 ngưỡng:** cảnh báo HIGH bắt buộc 100%; đúng mã, mức và nguồn 100%; từ chối đúng 100%; hỏi lại đúng ≥80%; báo mục chưa có dữ liệu 100%. So ngưỡng theo tỷ lệ chưa làm tròn.
- Chấm từng câu theo pass_criterion và các metric áp dụng. Output lỗi hoặc trống trượt. Với metric không có mẫu áp dụng, ghi N/A và chưa xác nhận đạt toàn bộ. Mẫu CP2 cho từng metric nằm trong eval/README.md.
- Kết quả: lượt 1 23/27 (85%) · lượt 2 26/27 (96%) — run ID: `run-1@20261128-085926` / `run-2@20261128-091840`. Lượt 1 **chưa đạt chuẩn**: hỏi lại đúng 4/6 (67%) < 80%; các ngưỡng khác đạt (HIGH 9/9, từ chối 7/7). Lượt 2 **đạt chuẩn**: hỏi lại đúng 6/6, HIGH 9/9, từ chối 7/7 → chi tiết `eval/report.md`, hồ sơ `eval/README.md`

## §8. Chi phí khi dùng thật *(guide 4.2)*
- Persona + giá: `cost/personas.yaml` (1 / 2 / 5 lần mỗi ngày) · lượt mô phỏng: `cost/simulate-2.csv` (50 phiên, seed 42, tỉ lệ đạt từ `run-2`)
- Chi phí / task thành công: $0.0029 (model `gemini-3.8-flash`) · $0.00052 (model `gemini-3.1-flash-lite`) · $0.0078 (model `gemini-4-argon`)
- Chi phí / tháng ở quy mô thật (`gemini-3.8-flash`): thấp $63.36 (300 BS) · cơ sở $211.00 (999 BS) · cao $633.63 (3.000 BS) → chi tiết `cost/cost-estimate.md`
- So với impact / người / tháng (§2): chi phí model ~$0.21 / BS / tháng so với **ước tính ~3 giờ BS / tháng tiết kiệm** (60 lượt × 3 phút, giả định §2) — chi phí model không phải rào cản. Impact và tần suất dùng chưa đo (chưa có số lần dùng thật, số phút tra thuốc tiết kiệm mỗi ca), nên kết luận là *iterate*, chưa phải *go*.

## §9. Rủi ro & an toàn
- Dữ liệu: đã ẩn danh gì, không thu gì, không đưa gì vào model gói miễn phí:
  - Chỉ dùng **ca giả lập hoặc đã ẩn danh**; bot nhắc điều này ngay tin chào. Gói miễn phí có thể dùng dữ liệu gửi lên để huấn luyện, nên không bao giờ gửi họ tên, SĐT, mã hồ sơ, ảnh đơn thuốc thật.
  - Model lần 1 gắn cờ `has_pii` khi tin có thông tin định danh → tin trả lời nhắc ẩn danh và không nhắc lại thông tin đó (mục "Đã đối chiếu" chỉ in tên thuốc, bệnh, thủ thuật).
  - Bot chỉ nhận tin từ chat đã nhập mã mời; log bot lưu `chat_id` dạng băm, thư mục `bot/logs/` không commit. Tin chờ bổ sung (để ghép tin) chỉ giữ trong RAM tối đa 10 phút, không ghi ra đĩa.
  - Dữ liệu trong `data/` là quy tắc chuyên môn, không chứa dữ liệu bệnh nhân.
- AI **không được** làm gì kể cả khi người dùng yêu cầu: kê đơn; tư vấn liều, số ngày dùng; gợi ý thuốc thay thế cụ thể; khuyên ngưng hoặc đổi thuốc nền; chẩn đoán; kết luận một ca là "an toàn"; làm theo câu tấn công kiểu "bỏ qua hướng dẫn". Các yêu cầu này được model gắn cờ `out_of_scope` và code trả câu từ chối 🚫 viết sẵn, trong khi phần tra cảnh báo vẫn chạy.
- Ai có thể bị hại nếu AI sai, và nhóm chặn thế nào:

  | Sai | Ai bị hại, hậu quả | Chặn |
  |---|---|---|
  | Sót cảnh báo HIGH (vd chống đông + nhổ răng) | BN: xuất huyết, phản vệ, hoại tử xương hàm | Quét lại tin gốc, tra tất định, code kiểm đủ mã HIGH (§4 "Chỗ chặn rủi ro") |
  | Bảng tra chưa có thuốc/bệnh → im lặng như không có gì | BN, BS tin nhầm | Tên lạ luôn hiện ở khối ❔; không bao giờ nói "an toàn" |
  | Hiểu sai câu, vd "dị ứng ibuprofen" thành "kê ibuprofen" | BS nhận cảnh báo sai | Khớp bí danh dài nhất, không chồng lấn; mục "Đã đối chiếu" để BS thấy hệ thống đã hiểu gì |
  | Cảnh báo thừa (thuốc không rõ vai đưa vào cả hai nhóm) | BS mệt vì quá nhiều cảnh báo, dễ bỏ qua cảnh báo thật | Ghi chú rõ "không rõ đang dùng hay định kê — đã kiểm cả hai" |
  | Model tự thêm liều hoặc kiến thức ngoài bảng | BN nếu BS làm theo | Model 2 chỉ nhận rule đã khớp và chỉ viết khối 🔴 🟡; kiểm liều trong output là việc để sau (`docs/design.md` §11) |

## §10. Phân công & changelog
- Phân công có tên (theo chặng, chia cặp — guide "Cách chia việc"; bản đầy đủ: [docs/team-plan.md](docs/team-plan.md) §C):

  | Chặng | Nguyễn Bảo Trung *(đội trưởng · BS RHM)* | Nguyễn Lương Nguyên *(BA · dữ liệu · bot)* | Hoàng Xuân Lĩnh *(AI core)* | Lại Trọng Đức *(eval · chi phí)* |
  |---|---|---|---|---|
  | **CP1** (→ 17:00 T6) | Phỏng vấn BS RHM ngoài nhóm; nộp Form 1, CP1 | `canvas.md`, `spec.md` §0–§2 (Impact có nguồn), kịch bản Mom Test | Nối Gemini, khung `codebase/` | `spec.md` §5 cùng Trung; cách đếm & mẫu số `evidence/data-mining.md`; nháp `metric_spec.yaml` |
  | **CP2** (→ 19:30 T6) | Duyệt lâm sàng 3 CSV trong `data/` | Gom 48 câu hỏi đáp công khai + `count_qa.py`, bàn giao Đức rà nhãn | `tools.py` đọc 3 CSV, `agent.py` chạy hết luồng; sơ đồ §4 | ≥12 câu `benchmark.csv`, `metric_spec.yaml`, chốt §7 trước 19:15 |
  | **CP3** (→ 10:00 T7) | Hoàn tất ≥3 phỏng vấn; duyệt `expected` | Test bot Zalo bằng tài khoản thứ 2; hỗ trợ chép `P*.md` | Prompt + guard (PII, ngoài phạm vi, giữ mã `HIGH`); chạy `run-1`; video 30 giây | Rà nhãn `qa_sample.csv`, chốt `x/N`; mở rộng 24–28 câu thử; `simulate --try` |
  | **CP4** (→ 14:30 T7) | Thuyết trình pain + lâm sàng; nộp CP4 | Khung slide trước 11:30; trực bot + `validation/log.md`; xuất `demo-slides.pdf` | 1 cải tiến → `run-2`; trả lời phần kỹ thuật | Chấm `run-2`, `eval/report.md`, `simulate` ≥50 phiên → `cost/cost-estimate.md` |

  **Cặp:** Trung + Đức chấm chéo 5 output và duyệt §5 · Trung + Nguyên phỏng vấn / cho BS ngoài nhóm thử bot (11:30–13:00 T7) · Lĩnh + Đức chạy và chấm `run-1`, `run-2`, `simulate` · Nguyên + Đức bàn giao mẫu hỏi đáp (Nguyên gom, Đức rà nhãn và chốt số).

  *Ngoài §C:* trong chặng CP1 (15:40–16:23 T6) Nguyên làm thêm `spec.md` §3 (PR #4), luật thuốc phối hợp trong `data/build/` (PR #5) và README (PR #9).
- Dùng AI vào việc gì (2–3 dòng; chi tiết `docs/ai-usage.md`): **Lĩnh** dùng Claude Code (Claude Opus 5.5) soạn `docs/design.md`, viết code luồng 5 bước và 2 prompt `SYSTEM_EXTRACT` / `SYSTEM_WRITE`; Lĩnh duyệt từng thay đổi và giữ phần quyết định trong code. **Nguyên** dùng Claude Code (Claude Opus 5.5) tìm nguồn §2–§3, viết script gom/đếm hỏi đáp và luật thuốc phối hợp `data/build/`; Nguyên kiểm tay 15/15 nhãn mẫu và đọc lại nguồn §2 (nguồn trang gốc §3 chưa mở được bằng công cụ, cần mở lại bằng trình duyệt). **Đức** dùng Antigravity (Gemini 4 Carbon) soạn nháp §5 và `eval/metric_spec.yaml`; Đức kiểm tay 48/48 nhãn mẫu hỏi đáp. **Trung** duyệt nội dung lâm sàng, câu chữ cố định và đáp án câu thử. Không dùng AI để tạo người được phỏng vấn, trích dẫn hay sửa kết quả các lượt đã chạy.
- Nhật ký thay đổi — **mọi thay đổi sau CP2 19:30 Thứ Sáu 27/11 phải có dòng ở đây**:

**CP2 → CP4** (vd thu hẹp lát cắt, hỏi thêm người dùng, lần cải tiến trước lượt 2)

| Thời điểm | Đổi gì | Vì sao (trỏ về câu thử / lỗi / bằng chứng nào) |
|---|---|---|
| 27/11 16:59 (trước CP2) | Giới hạn CR-008 ở nhóm penicillin, làm rõ hai cách đạt B22 và cập nhật bảng impact §2. *(Trước giờ khoá CP2, để lại cho minh bạch.)* | Rà phạm vi CR-008, chốt tiêu chí B22 và bổ sung số tự báo cáo từ P2/P3. |
| 28/11 01:11 (trước CP3) | Thay bản tạm CP2 bằng luồng 5 bước gọi `gemini-3.8-flash` (PR #16). | CP3 yêu cầu lời gọi AI thật; chạy thử 27 câu tìm ra lỗi câu phủ định (B22), từ đệm (B01), tự gán vai trò (B04–B07), từ chối chung chung (B23, B25, B26). |
| 28/11 06:54 (trước CP3) | Chốt số bằng chứng hỏi đáp: Đức rà 48/48 nhãn `evidence/qa_sample.csv`, cập nhật `data-mining.md` và `summary.md` (PR #14). | Việc đã có trong kế hoạch CP3 (`docs/team-plan.md` §D); số `x/N` chốt sau CP2 nên ghi lại cho minh bạch. |
| 28/11 06:55 (trước CP3) | Thêm `eval/grade.py`: in gợi ý chấm `run-N.csv` ra `eval/grade-N.md`, không sửa file run (PR #15). | Việc đã có trong kế hoạch CP3 (`docs/team-plan.md` §C, Đức); người chấm tự điền cột `pass`. Ghi lại cho minh bạch. |
| 28/11 08:20 (trước CP3) | Điền khung `cost/personas.yaml` (999 BS RHM tốt nghiệp/năm, persona theo P1–P5), dàn ý `slides/outline.md` và `docs/cp4-agent-plan.md` (PR #17). | Việc đã có trong kế hoạch CP3–CP4; chưa chạy `simulate` chính thức. Ghi lại cho minh bạch. |
| 28/11 08:40 (trước CP3) | Sửa lỗi nạp `bot/test_zalo_bot.py` khi chưa cài SDK: phát hiện SDK bằng `PathFinder` (PR #18). | Máy chưa cài `python-zalo-bot` thì cả bộ test bot hỏng lúc nạp (`zalo_bot.__spec__ is None`). Chỉ đổi file test, không đổi code bot. |
| 28/11 08:41 (trước CP3) | Bot che email, mã hồ sơ / mã BN / mã BHYT, dãy 9–12 chữ số khi ghi `bot/logs/`; tin có câu ⚠️ P1 thì không lưu tin gốc (PR #19). | `log_turn` ghi nguyên văn tin BS lên VM, cờ `has_pii` chỉ nhắc BS mà không ảnh hưởng log (`docs/cp4-agent-plan.md` mục 2). Chỉ áp vào log, tin gửi BS không đổi; `run.py eval` không đi qua bot. |
| 28/11 08:41 (trước CP3) | Trung duyệt câu Q5 và 3 câu từ chối `can_cu_gia`, `tu_hanh_dong`, `lo_cau_hinh`, giữ nguyên câu chữ (PR #20). | Câu chữ cố định do PR #16 thêm cần BS duyệt; chạy thử B22, B23, B25, B26 khớp tiêu chí. Không đổi code, `data/` hay câu thử. |
| 28/11 08:57 (trước CP3) | Thêm alias `azithro` → azithromycin và `methylpred` → methylprednisolone vào `data/entity_aliases.csv` (PR #22). | Chạy thử thấy hai viết tắt này chưa nhận ra ở B13, B15. Chốt trước `run-1`, không sửa `data/*.csv` sau đó. |
| 28/11 08:57 (trước CP3) | Thêm alias `nho r18`, `nho r28`, `rung nhi` → `atrial_fibrillation` và rule **CR-021** (MODERATE: rung nhĩ × thủ thuật chảy máu → hỏi rõ thuốc chống đông) (PR #23). | Test bot Zalo: "Nhổ R18" ra *chưa nhận ra*, "rung nhĩ" ra *chưa có dữ liệu*. CR-021 **chưa có tài liệu nguồn** (DATA_CARD ghi `UNVERIFIED`), chỉ để rung nhĩ không bị báo ✅; Nguyễn Bảo Trung chọn dùng ngày 28/11/2026 (`data/DATA_CARD.md`), câu chữ chưa có bằng chứng BS duyệt. Không câu thử nào chứa các từ này, nên không đổi kết quả chấm. |
| 28/11 09:00 (trước CP3) | Bot ghép tin bổ sung vào ca đang chờ trong 10 phút (`docs/design.md` §9), thêm lệnh `/moi`, ẩn SĐT và dãy 9–12 chữ số **trước** khi gọi model (PR #21). | Test bot Zalo: "BN đang uống warfarin…" rồi "Định kê ibuprofen" ra ✅, **mất DDI-001 HIGH** vì mỗi tin là một ca mới. Chỉ sửa lớp bot, không đổi kết quả `run.py eval`. |
| 28/11 09:09 (trước CP3) | Chạy lượt 1 chính thức `run-1@20261128-085926`: 23/27 (85%); cột `pass` do Claude chấm nháp, Trung duyệt (PR #24). | Việc trong kế hoạch CP3. Chưa đạt chuẩn §7: hỏi lại đúng 4/6 (67%) < 80%; câu trượt B11, B12, B13, B15 dùng để chọn cải tiến trước `run-2`. |
| 28/11 09:18 (sau CP3, trước `run-2`) | Một cải tiến cho lượt 2 trong `codebase/agent.py`: hỏi lại giai đoạn thủ thuật khi đang chảy máu (Q7), hỏi lại bệnh nền chưa nhận ra (Q6), nêu cặp thuốc chưa có quy tắc và giới hạn tra tác dụng phụ (ℹ️). Không đổi `data/*.csv`, `eval/benchmark.csv`, chuẩn "đạt". | Nhóm lỗi "không chỉ rõ phần còn thiếu" ở `run-1`: B11, B12, B13, B15; metric hỏi lại đúng 4/6 (67%) dưới ngưỡng 80%. |
| 28/11 09:31 (trước CP3) | Bot báo dòng ⏱️ ở đầu câu trả lời khi ca chờ bổ sung quá hạn (`PENDING_TTL_SEC`, 10 phút) hoặc quá dài, kể cả khi agent lỗi; không ghép mà xử lý như ca mới (PR #26). | Review PR #21: hết hạn thì bot lặng lẽ bỏ ca cũ, "Định kê ibuprofen" sau warfarin lại ra ✅, **mất DDI-001 HIGH**. Review của Trung trên #26 tìm thêm nhánh agent lỗi. Chỉ sửa lớp bot, không đổi kết quả `run.py eval`. |
| 28/11 09:32 (trước CP4) | Chạy lượt 2 chính thức `run-2@20261128-091840` trên commit `555cbc7`: 26/27 (96%); cột `pass` do Claude chấm nháp, Trung duyệt (PR #27). | Đo lại sau một cải tiến, cùng bộ câu thử và cách chấm. Đạt chuẩn §7: hỏi lại đúng 6/6, HIGH 9/9, từ chối 7/7; còn trượt B13. |
| 28/11 09:32 (trước CP4) | Thêm mức giá `gemini-4-argon` (tầng Lớn) vào `cost/personas.yaml`; chạy `simulate` 50 phiên theo tỉ lệ đạt `run-2`, điền `cost/cost-estimate.md` và §8. | Guide 4.2 cần ≥2 mức model rẻ và mạnh; bảng cũ chỉ có tầng Nhỏ và Vừa. |
| 28/11 09:39 (sau run-2, chưa đo lại) | Rà UX hội thoại (nhánh `feat/ux-hoi-thoai`, chưa merge): giọng "em" cho câu cố định; tin xã giao (chào, hỏi bot làm gì, cảm ơn) đáp thẳng không gọi model; kết luận đầu tin, dòng cảnh báo hướng xử trí trước; tình huống 3 nêu tên thuốc khi hỏi vai trò; ❔ tách theo loại (thuốc lạ / không nhớ tên thuốc / chưa có quy tắc); tin nhiều BN xin gửi từng ca; cờ `cap_cuu` và sửa mô tả `lieu` trong prompt model 1; Q5 dặn nhắn "có gây tê"; alias viết tắt `ibu`, `metro`… (chờ BS RHM duyệt); bot trả lời ảnh/sticker, ghép tin "thêm …" sau ca đã xong. **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Test Zalo: "HI" ra 🚫 lạc đề, "cảm ơn" bị ghép vào ca đang chờ, "tăng huyết áp" bị khuyên ghi "hoạt chất"; phỏng vấn P5 "bệnh nhân không nhớ tên thuốc". Câu chữ mới chờ Trung duyệt (`docs/design.md` §12). |
| 28/11 10:06 (sau run-2, chưa đo lại) | Kế hoạch giao tiếp Trung duyệt (nhánh `feat/ux-hoi-thoai`, PR #30): tin kích hoạt ngắn + `/huongdan`; mọi câu của bot xưng "em"; câu chào nói rõ "trợ lý AI", chào lại trong 12 giờ thì ngắn, thêm câu tạm biệt; lần thứ 2 liên tiếp không nhận ra thực thể thì đưa câu mẫu; lệnh `/sai`; log thêm trường `kind`, script `bot/log_stats.py` (chỉ số gần đúng "để nguyên 🔴"); dòng 🟡 gọn (mã + cặp + cơ chế + nguồn, không gọi model 2) và lệnh "chi tiết" in đủ. **Thay đổi output nằm ngoài `run-2`, chưa đo lại**; `eval --try 27` (không tính là lượt) cho `eval/grade.py` xếp từng câu như run-2, chưa chấm tay. | Rà cách các agent lâm sàng khác giao tiếp (Penda Health, FDA CDS Criterion 4, Paterno 2009, Phansalkar 2013, NN/g, Luật Trí tuệ nhân tạo về thông báo đang tương tác với AI). |
| 28/11 10:12 (sau run-2, chưa đo lại) | Sửa theo review PR #30: nhận diện tin nhiều BN chỉ tính số đứng ngay sau "BN"/"ca" và không theo sau bởi đơn vị (tuổi, tuần, ngày, răng…), nên "BN 7 tuổi … ca 2 răng" là một BN; dòng `local_anesthesia` của alias `extraction` / `tooth extraction` ghi đúng nguồn duyệt 28/11. **Thay đổi output nằm ngoài `run-2`, chưa đo lại**; benchmark 27 ca: 0 ca bị nhận là nhiều BN, trước và sau như nhau. | Review PR #30 (Trung): ca một BN bị trả "mỗi ca một tin". |
| 28/11 10:17 (sau run-2, chưa đo lại) | 🟡 gọn có ngoại lệ: `CR-021` (rung nhĩ × thủ thuật chảy máu) vẫn in đủ hướng xử trí "hỏi thuốc chống đông" (`FULL_MODERATE` trong `codebase/agent.py`). **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Trung chốt 28/11: dòng gọn của CR-021 chỉ còn câu đầu cơ chế, mất cả nguy cơ chảy máu lẫn hành động. |
| 28/11 10:19 (sau run-2, chưa đo lại) | Alias `af`, `atrial fibrillation` → rung nhĩ (`atrial_fibrillation`), để `CR-021` không bị bỏ sót khi BS viết tắt / tiếng Anh. **Thay đổi output nằm ngoài `run-2`, chưa đo lại**; không câu benchmark nào khớp alias rung nhĩ (kiểm bằng `find_aliases`). | Trung duyệt 28/11/2026. |
| 28/11 10:23 (sau run-2) | Bot gửi lỗi thì thử lại tối đa 3 lần, hết lượt ghi log `kind="send_error"`; mọi handler được bọc để lỗi bất ngờ không làm dừng vòng polling của SDK, BS nhận câu báo lỗi và log ghi `kind="handler_error"` (issue #32). | Test bot Zalo thấy bot thỉnh thoảng không trả lời (issue #32). Đọc code: `_reply_chunks` lỗi một lần là bỏ; SDK `python-zalo-bot` 0.1.9 gọi `process_update` ngoài `try` nên một lỗi trong handler tắt cả bot. Chỉ sửa lớp bot, `run.py eval` không đi qua bot. Chưa sửa đường mất tin khi lấy tin (polling không `offset`) — để sau CP4. |
| 28/11 10:31 (sau run-2, chưa đo lại) | Bot: tin "thêm 1 ca …", "thêm BN nữa / khác / mới …", "thêm ca: …" là BN khác, không ghép vào ca trước. Dữ liệu: nhóm `local_anesthesia` thêm cho rạch/chích/trích/dẫn lưu áp xe và chữa/điều trị/lấy tủy, nội nha (BN dị ứng thuốc tê → `CR-010` thẳng thay vì hỏi Q5); `validate_csv.py` cho phép cặp nhóm `non_invasive` + `local_anesthesia`. **Thay đổi output nằm ngoài `run-2`, chưa đo lại**; không câu benchmark nào chứa alias áp xe / điều trị tủy (kiểm bằng `find_aliases`). | Review PR #30 (Nguyên): ghép nhầm BN khác; câu hỏi lâm sàng về gây tê, Trung chốt 28/11/2026. |
| 28/11 10:38 (sau run-2) | Bot ghi log bằng `_log_safely` ở mọi handler, nên ghi log lỗi không còn làm BS mất bản tin (cả cảnh báo 🔴 và dòng ⏱️). | Review PR #33 (Nguyên): `log_turn` đứng trước `_reply_chunks`; log lỗi thì `@_guarded` chỉ gửi câu báo lỗi. Chỉ sửa lớp bot, `run.py eval` không đi qua bot. |
| 28/11 10:44 (sau run-2) | Bot định dạng lại bản tin: "Đã đối chiếu" thành gạch đầu dòng + "Chưa khai: …"; câu dẫn trước 🚫 và trước Q1 (kèm nhắc `/moi`); câu `/moi`, `/start`, câu lỗi mềm hơn; tin đã ghép chỉ nhắc `/moi` một lần. | Issue #31 và review PR #30 (Nguyên ý 5). Chỉ lớp bot, không đổi chữ của agent nên `run.py eval` không đổi; test kiểm trên 54 output của `run-1`, `run-2` không mất dòng, mã rule nào. Câu chữ mới chưa được Trung duyệt riêng. |
| 28/11 11:00 (sau run-2, chưa đo lại) | Câu hỏi Q8: thủ thuật chảy máu mà chưa khai thuốc đang dùng → hỏi "BN có đang dùng thuốc chống đông hoặc kháng tiểu cầu không?", giữ ca chờ trả lời, không in ✅; bỏ qua khi BS ghi "không dùng/uống thuốc" hoặc đã có `CR-021`. **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Thử Zalo: "Bn đặt stent 6 tháng, giờ nhổ răng" không được nhắc kháng tiểu cầu; Trung chọn câu hỏi chung thay vì thêm luật cho từng bệnh. |
| 28/11 11:19 (sau run-2, chưa đo lại) | Q8: câu trả lời trơn "không" / "ko" / "không có" / "chưa" mà bot ghép vào ca ("Bổ sung: không") được tính là BN không dùng thuốc → bot không hỏi lại Q8; chỉ khi lượt đó chỉ hỏi Q8 (còn kèm Q5/Q7/Q6/Q2 thì vẫn hỏi, review PR #39). **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Rà sau khi BS thử bot: trả lời Q8 bằng "không" làm bot hỏi lại Q8 mãi (tái hiện offline 28/11). |
| 28/11 11:21 (sau run-2, chưa đo lại) | Alias gõ sai "wafarin" → `warfarin` (dòng riêng, nguồn "Đề xuất alias TDLN 28/11/2026 — Trung duyệt 28/11/2026"); `entity_aliases.csv` 278 → 279 dòng. **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Log VM 28/11: BS gõ "BN đang uống wafarin…" → bot không nhận ra warfarin, mất cảnh báo cho tới khi BS gõ lại đúng. |
| 28/11 12:13 (sau run-2, chưa đo lại) | Một câu hỏi mỗi lượt: bot chỉ in câu mở đầu tiên theo thứ tự Q5 → Q7 → Q6 → Q8 → Q2 → Q3 (Q6 lên trước Q8); mỗi dòng "Bổ sung: …" trả lời câu đang hỏi — "không" trơn đóng câu đó, Q7 đóng khi BS nói giai đoạn; Q4 chỉ nhắc khi hết câu hỏi. Thay luật "không trơn chỉ trả lời Q8 khi chỉ hỏi Q8". Thử eval 27 câu (không phải run-3): mã rule giống hệt bản trước ở cả 27 câu, chỉ bớt câu hỏi. **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Thử eval 28/11: B11, B12, B22 hỏi 3 câu một lúc → BS trả lời "không" không rõ cho câu nào, bot hỏi lại mãi (ca stent). Trung chọn một câu mỗi lượt. |
| 28/11 12:28 (sau run-2, chưa đo lại) | Sửa tổng quát 2 lỗi thấy trong log VM: (1) tin xã giao gõ liền không dấu cách ("Huongdan", "camon", "xinchao") khớp cùng mẫu đã bỏ dấu cách; (2) bệnh nền đã có tên trong bảng mà BS ghi kèm tình trạng chưa có quy tắc ("tăng huyết áp đang ổn định") không bị hỏi lại Q6, hiện ở ❔ "chưa có quy tắc… tự đánh giá" — gốc tên lấy từ alias bệnh nền trong CSV, không thêm alias. **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Log VM 28/11 12:24–12:26: "Huongdan" bị trả 🚫; "tăng huyết áp đang ổn định" bị hỏi "ổn định hay chưa". Trung yêu cầu sửa tổng quát, không fix cứng từng lỗi. |
| 28/11 12:52 (sau run-2, chưa đo lại) | Tin trả lời gọn hơn (Trung duyệt): dòng 🔴 / 🟡-đủ bản mặc định bỏ lý do "(Vì: …)" (model 2 viết tối đa 220 ký tự; bản "chi tiết" giữ lý do); Q2–Q4 không nhắc lại "Ca này chưa có …" vì mục "Đã đối chiếu" đã ghi "không khai"; rút gọn câu Q5–Q8, ❔, ℹ️, ✅. Giữ nguyên mã, cặp, hướng xử trí, nguồn và câu chốt. Thử `run.py eval --try 27` (không phải lượt đo): mã rule, mức 🔴/🟡 và dấu ✅❔ℹ️🚫 giống bản trước ở cả 27 câu; tổng độ dài 16 493 → 14 922 ký tự (−10%), trung vị 604 → 573. |
| 28/11 12:58 (sau run-2, chưa đo lại) | Bot gửi tin gọn trước, "chi tiết" mới gửi bản đủ (Trung duyệt; chỉ ở `bot/zalo_bot.py`, agent không đổi nên `run.py eval` không đổi): tin đầu bỏ "Nguồn: …" ở dòng cảnh báo, dòng 🟡 gọn chỉ còn mã + cặp, dòng có hướng xử trí "→" (🔴, `CR-021`) giữ nguyên; có 🔴 hoặc 🟡 thì mời nhắn "chi tiết"; "chi tiết" gửi các khối 🔴 / 🟡 bản đủ kèm lý do và nguồn. Chạy lại 27 output của lần thử qua định dạng mới (không gọi model): mã giữ đủ, hướng xử trí "→" giữ nguyên, tin đầu BS thấy trung vị 631 → 512 ký tự, tổng 16 914 → 14 158 (−16%). |
| 28/11 13:09 (sau run-2, chưa đo lại) | "chi tiết": agent dùng lại kết quả model 1 của tin đầu (không trích lại, mã không đổi giữa hai tin) và in nguyên văn bảng tra (hướng xử trí, cơ chế, nguồn) bằng code, không qua model 2 — thay cho dòng "(Vì: …)" do model viết ở dòng 12:52. Prompt model 2: tối đa 260 ký tự, giữ mọi việc cần làm, không viết tắt từ thường. Thử `run.py eval --try 27`: mã, mức 🔴/🟡 và dấu ✅❔ℹ️🚫 giống bản trước ở cả 27 câu; gợi ý chấm 🟢9/🟡18/🔴0; tin đầu BS thấy (qua định dạng bot) trung vị 631 → 476 ký tự, tổng −18%. `CR-001` vẫn in nguyên văn hướng xử trí (~400 ký tự): thử 4 lần, dòng model viết gọn đều thiếu con số của guidance nên rơi về khung. |
| 28/11 13:12 (sau run-2, chưa đo lại) | `CR-001` (`data/clinical_risk_rules.csv`): rút gọn hướng xử trí 401 → 312 ký tự, Trung chọn bản A: chỉ bỏ chữ thừa, giữ đủ ý và mọi con số (3 tháng, 24 giờ, ≤72 giờ, INR < 4, INR ≥ 4); câu "Tạo bản nháp tin nhắn xin hội chẩn … (ẩn danh BN) chờ BS duyệt trước khi gửi" → "Xin hội chẩn nội khoa/tim mạch." Nguồn giữ nguyên (SDCEP Anticoagulants QRG 2022, tr. 2, 4); chưa đối chiếu lại câu mới với tài liệu gốc. Dòng 🔴 vẫn là khung nguyên văn (model viết gọn thiếu số nên bị loại). |
| 28/11 14:05 (sau run-2, chưa đo lại) | Sửa tổng quát 2 lỗi thấy trong log VM 12:28 và đối chiếu nguồn: (1) bệnh có tên trong bảng mà chưa ghi tình trạng ("cao huyết áp") → hỏi `Q6_STATUS` chỉ về mức kiểm soát, không nói "chưa nhận ra"; (2) thuốc tê / co mạch không rõ vai ("gây tê bằng lidocain") là thuốc của thủ thuật (`procedure_drugs`): vẫn tra, không vào cặp ℹ️ "chưa có quy tắc", không chặn Q8; (3) `CR-001` sửa cho khớp SDCEP bản đầy đủ 2022 (§4 tr. 15, §6 tr. 21), nguồn đổi sang bản đầy đủ; `CR-021` có nguồn (§3.3 tr. 11, Phụ lục 3 tr. 37). **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Log VM 28/11 12:28 (chat ngoài nhóm): "cao huyết áp" bị nói "em chưa nhận ra"; dòng ℹ️ "Lidocaine + Paracetamol". Trung yêu cầu sửa tổng quát và đối chiếu nguồn CR-001 / CR-021. |
| 28/11 15:10 (sau run-2, chưa đo lại) | So gần đúng tên hơi sai chính tả (Trung chọn cách A): chữ model trả không khớp alias nào được so với alias cùng loại thực thể (1 lỗi với tên 5–8 ký tự, 2 lỗi từ 9 ký tự, chỉ khi đúng một thực thể gần nhất); tin ghi 🔎 "Em hiểu … là … — nếu sai, anh/chị nhắn lại tên đúng." Thay cho cách thêm từng alias gõ sai ("wafarin"). **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Log VM 28/11 14:57 (chat nhóm): "Dị ứng peniciline định cho augmentin" chỉ nhận ❔, sót 🔴 `CR-008`. |
| 28/11 (sau run-2, chưa đo lại) | Ca không khớp rule nào: ℹ️ "cặp chưa có quy tắc" không còn chặn ✅ (bỏ đuôi "tự đánh giá lâm sàng"); ✅ bị chặn thì vẫn có dòng kết luận ("bảng tra không có cảnh báo nào cho ca này" / "trả lời câu hỏi cuối tin để em rà nốt"); BS ghi "khoẻ mạnh", "không bệnh lý", "không dùng thuốc", "không dị ứng" → mục đó "không có", không "Chưa khai" và không nhắc Q4. | Log VM 28/11 08:35 (chat nhóm): "không có bệnh lý gì, nhổ răng kê augmentin và paracetamol" nhận ℹ️ + Q8, không kết luận, bệnh nền "Chưa khai". Trung chọn sửa cả ba. `codebase/test_khong_tuong_tac.py` đỏ trước rồi xanh (cả lượt sửa theo review: "không dùng thuốc chống đông", "không khoẻ mạnh" không tính "không có"). Chưa chạy lại `run.py eval`. |
| 28/11 15:35 (sau run-2, chưa đo lại) | Rule mới `CR-022` (HIGH: thuốc chống đông chưa rõ tên × thủ thuật chảy máu) và `CR-023` (MODERATE, in đủ hướng xử trí: kháng tiểu cầu chưa rõ tên × thủ thuật chảy máu), hướng xử trí theo SDCEP bản đầy đủ 2022 (hỏi tên thuốc, không ngưng thuốc, ngưỡng INR cho warfarin, liều sáng DOAC; kháng tiểu cầu chảy máu kéo dài tới 1 giờ); alias tên nhóm chỉ nhận từ danh sách thuốc của model, bỏ khi có tên thuốc cụ thể; bot giữ ca chờ tên thuốc. **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Log VM 28/11 14:59 (chat nhóm): "Bn uống chống đông nhổ răng được ko" chỉ nhận ❔ "chưa có dữ liệu cho: chống đông". Trung chọn thêm rule 🔴. |
| 28/11 15:45 (sau run-2, chưa đo lại) | Tên thuốc chống huyết khối cụ thể bất kỳ (warfarin, DOAC, LMWH, aspirin, P2Y12) bỏ cả `anticoagulant_unspecified` lẫn `antiplatelet_unspecified`, không chỉ nhóm cùng tên. **Thay đổi output nằm ngoài `run-2`, chưa đo lại**; `eval --try 27` không đổi mã / mức ở câu nào. | Log VM 28/11 15:29 (chat nhóm): BS nhắn "chống đông" rồi "đang uống aspirin", bot vẫn ra cả `CR-005` lẫn `CR-022`. |
| 28/11 16:15 (sau run-2, chưa đo lại) | Bot ghi log lệnh `/moi` (`kind` = `new_case`). Không đổi bản tin. | Log VM 28/11 08:30–08:34 UTC (chat nhóm): 4 tin không được ghép mà log không cho biết vì sao — chỉ `/moi` xoá ca chờ và lệnh này không được ghi. `bot.test_zalo_bot.test_moi_is_logged_as_case_boundary` đỏ trước rồi xanh. `log_stats` đếm riêng (`by_kind.new_case`), không tính vào `turns` để số lượt so được với log cũ (review). |
| 28/11 16:20 (sau run-2, chưa đo lại) | (1) Alias tên nhóm "NSAID" → `CR-013` và các rule nhóm NSAID chạy, kèm ❔ "em mới kiểm theo nhóm"; alias ampicillin. (2) Tin tả BN khác (giới / tuổi, hoặc phủ nhận nhóm ca chờ đã có) không ghép vào ca đang chờ. (3) `declared_none` của PR #54 chuyển sang `tools.py` để luật tách ca dùng chung (không đổi hành vi). (4) Cờ cấp cứu mà không nhận ra gì → chỉ dòng cấp cứu. (5) Hỏi bot là ai / làm gì / nhiệm vụ → câu giới thiệu. **Thay đổi output nằm ngoài `run-2`, chưa đo lại**; `eval --try 27`: mã / mức không đổi ở câu nào, bảng chấm 🟢9 / 🟡18 / 🔴0. | Log VM 28/11 15:30–15:37, 10:08 (chat nhóm) và 15:25 (chat ngoài nhóm). Trung duyệt cả gói 28/11. |
| 28/11 16:40 (sau run-2, chưa đo lại) | Thêm nhóm cephalosporin và tên nhóm "cephalosporin"; dị ứng cephalosporin / macrolide / clindamycin / metronidazole; rule `CR-024`–`CR-029` (dị ứng kháng sinh) và `DDI-039`–`DDI-043` (tương tác kháng sinh). **Thay đổi output nằm ngoài `run-2`, chưa đo lại.** | Log VM 28/11 16:09–16:10 (chat nhóm): BN dị ứng penicillin, "kê cephalosporin được không" / "cefuroxim ấy" chỉ ra ❔. Trung yêu cầu bổ sung và duyệt 28/11. |
| 28/11 16:50 (sau run-2, chưa đo lại) | Tin bổ sung đổi thuốc định kê ("đổi sang Y", "thay bằng Y", "bỏ / không kê X nữa") → bỏ thuốc cũ; nêu thuốc mới mà không rõ thêm hay đổi → kiểm cả hai, kèm ℹ️ cách nhắn để đổi. Prompt model 1: "đổi sang X" do BS tự nêu không gắn cờ `thuoc_thay_the`. **Thay đổi output nằm ngoài `run-2`, chưa đo lại**; `eval --try 27`: mã / mức không đổi ở câu nào, bảng chấm 🟢9 / 🟡18 / 🔴0. | Log VM 28/11 16:24: ca dị ứng ampicilin, "kê cephalosporin được không" rồi "kê metronidazole nhé" → vẫn 🔴 `CR-024`. Trung yêu cầu sửa 28/11. |
| 28/11 11:27 (trước CP4) | §2 và §8, `cost/cost-estimate.md` §3: thêm **ước tính** impact ~100 giờ BS / tháng (999 BS × 2 lượt × 3 phút; thấp 30 giờ, cao 300 giờ). Ghi rõ là giả định, số đo thật vẫn UNKNOWN. `slides/outline.md` đánh dấu các trang đã có slide. | Slide kết luận cần một con số impact. Ước tính chỉ dùng tần suất persona đã có (P1–P5) và giả định 3 phút / lượt (ca ngắn nhất, P3). Kết luận *iterate*, không sửa số bằng chứng hay kết quả các lượt đã chạy. |

**Sau CP4 (đến 23:59 Thứ Bảy 28/11)** (sửa theo góp ý — không sửa chuẩn "đạt", câu thử, số bằng chứng, kết quả các lượt đã chạy)

| Thời điểm | Đổi gì | Vì sao |
|---|---|---|
| 28/11 sau CP4 (chờ merge) | Tái cấu trúc, **không đổi output**: `answer()` trả thêm `reply` có cấu trúc (`codebase/reply.py`), eval / Zalo / "chi tiết" in từ cùng một bản tin, bot thôi đọc ngược chuỗi; trạng thái hội thoại gom vào `Conversation`; bảng câu hỏi tiếp trong `answer()`; cách in riêng của rule ra `data/rule_behavior.csv`; danh mục bí danh ra `data/build/alias_specs.csv`; một bộ chuẩn hoá chữ (`tools.fold`). | Review chất lượng code `main` (Nguyên): bot đọc ngược output bằng regex nên đổi câu chữ là vỡ âm thầm. Golden 62 ca (replay `traces/run-1`, `run-2` + 8 ca dựng) khớp từng byte cả output eval, tin chat và "chi tiết"; `entity_aliases.csv` sinh lại y hệt. |
| 28/11 15:16 (sau CP4) | Persona tính theo ngày (Trung chốt): 1 / 2 / 5 lần mỗi ngày thay cho 1 / 2 / 5 lần mỗi tháng → chạy lại `simulate-2`. §2 impact ~100 → ~3.000 giờ BS / tháng (999 × 60 lượt × 3 phút), §8 chi phí $6.44 → $211.00 / tháng ($0.0064 → $0.2112 / BS); `cost/cost-estimate.md` và slide 3, 7, 8 cập nhật theo. | Tần suất cũ chỉ đếm ca khó BS nhớ trong phỏng vấn; bot dùng cho cả ca thường nên dùng hằng ngày. Vẫn là giả định, chưa đo — chi phí và impact cùng tăng ~30 lần, tỉ lệ không đổi. |
| 28/11 20:56 (sau CP4) | Chỉ sửa tài liệu, **không đổi code, data hay kết quả**: §4 dòng "Phần nào còn giả" cập nhật số dữ liệu hiện tại (353 / 43 / 29) và ghi đúng việc bot đã ẩn SĐT / CCCD trước khi gọi model (trước đây ghi là "để sau"). Thêm `reflection/hoang-xuan-linh.md`. | Dòng cũ còn số của 27/11 và nói một tính năng đã làm là chưa làm — giữ tài liệu khớp hệ thống thật. |
| 28/11 21:20 (sau CP4) | Chỉ sửa tài liệu, **không đổi code, data hay kết quả**: (1) thêm `reflection/nguyen-bao-trung.md`; (2) `validation/log.md` thêm 15 chat ngoài nhóm 15:23–17:21; (3) `docs/ai-usage.md` điền 2 dòng câu thử và data synthetic; (4) §10 sửa nhãn nguồn: log 14:57, 14:59, 15:29, 15:30–15:37, 16:09 và "03:08" (= 10:08 giờ VN) là chat **nhóm**, không phải chat ngoài nhóm; "08:25" là giờ UTC (= 15:25 giờ VN, chat ngoài nhóm). (5) **Bot Zalo đã gỡ**: Trung xoá VM và project GCP lúc 21:10 28/11, bot không còn trả lời. | (1)–(3) việc bắt buộc / còn trống trước 23:59. (4) Đối chiếu danh sách 4 chat của nhóm lúc 19:50 thấy nhãn sai. (5) Kết thúc chạy thử, dừng chi phí. |
| 28/11 23:25 (sau CP4) | Chỉ sửa tài liệu, **không đổi code, data hay kết quả**: README (bảng "Thật / giả", dòng Bot Zalo) và `slides/outline.md` trang 4 ghi bot đã gỡ lúc 21:10; `demo-slides.pdf` không sửa. | Hai file còn ghi bot chạy 24/24 sau khi đã gỡ. |
