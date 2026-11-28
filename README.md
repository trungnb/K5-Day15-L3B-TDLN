# TDLN — Trợ lý kiểm tra an toàn trước thủ thuật & kê đơn RHM

**Thành viên, lớp, track:** xem [TEAMS.md](TEAMS.md). **Track B (Y tế)** — mở rộng từ B2.

*Lát cắt:* Một bác sĩ RHM · nhắn tóm tắt ca lâm sàng (bệnh nền, dị ứng, thuốc đang dùng, thủ thuật dự kiến, thuốc định kê) · AI chuẩn hoá thực thể và tra tất định các bảng quy tắc có nguồn để quyết định mức cảnh báo (nguy cơ cao · thận trọng · chưa có dữ liệu), hỏi lại khi thiếu và từ chối phần vượt thẩm quyền · bác sĩ nhận checklist cảnh báo kèm cơ chế, nguồn và hướng kiểm tra/hội chẩn để tự quyết. Chi tiết: [spec.md](spec.md) §4 · phương án và phân công: [docs/team-plan.md](docs/team-plan.md).

> Công cụ hỗ trợ tra cứu, **không** thay quyết định lâm sàng: không tư vấn liều, không gợi ý thuốc thay thế, không khuyên tự ngưng thuốc nền. Chỉ dùng ca giả lập hoặc đã ẩn danh — không nhập họ tên, SĐT, mã hồ sơ bệnh nhân.

---

## Nhóm làm gì, khung làm gì

| Nhóm quyết định và viết | Khung làm sẵn (không cần sửa) |
|---|---|
| Người dùng, pain, bằng chứng, impact (`evidence/`, `spec.md` §1–§2) | — |
| Hình dạng giải pháp, công cụ, prompt, luồng (`spec.md` §4, `codebase/agent.py`, `tools.py`, `ai.py`) | Ghi mọi lần gọi model / công cụ vào trace, cộng token (`codebase/tracing.py`) |
| Bộ câu thử, metric, chuẩn "đạt" (`eval/benchmark.csv`, `eval/metric_spec.yaml`, `spec.md` §7) | Kiểm đủ cột, đủ câu `kho` / `tu_choi`, đủ ≥1/3 câu từ người dùng / data thật (`run.py check`) |
| Chấm cột `pass` theo metric spec | Chạy cả bộ một lệnh, có run ID, model, token từng câu (`run.py eval`) · tính % đạt (`run.py score`) |
| Persona, số người dùng thật, giá model (`cost/personas.yaml`) | Sinh ~50 phiên, chạy thật qua bản chạy thử, tính chi phí / phiên, / task thành công, / tháng 3 kịch bản (`run.py simulate`) |

*Ví dụ track A (ví dụ cỡ, không phải lời giải):* nhóm viết công cụ `search_lesson` tra bài pre-class đã đánh mã đoạn, luồng "tra đoạn → model trả lời kèm mã đoạn, không có thì nói không có", metric "mọi khẳng định có mã đoạn đúng", persona "ôn dồn trước kiểm tra". Khung chạy 25 câu thử ra `run-1.csv`, nhóm chấm `pass`, `score` in % đạt; `simulate` chạy 50 phiên ra chi phí / task thành công cho hai model.

## Chạy trong 3 phút

Bộ khung cần **Python 3.10 trở lên** (Python 3.9 có sẵn trên macOS vẫn chạy được, chỉ in một dòng nhắc). **Không cần `pip install`.**

**Bước 1 — Mở cửa sổ lệnh ngay trong thư mục repo**

| Windows (PowerShell) | macOS |
|---|---|
| Mở thư mục repo bằng File Explorer → bấm vào thanh địa chỉ → gõ `powershell` → Enter | Mở **Terminal** (Cmd + Space, gõ "Terminal") → gõ `cd ` (có dấu cách) → kéo thả thư mục repo vào → Enter |

Gõ `dir` (Windows) hoặc `ls` (macOS / Linux): thấy `run.py` và `README.md` là đang đứng đúng chỗ.

**Bước 2 — Kiểm Python và chạy thử**

| Việc | Windows (PowerShell) | macOS / Linux |
|---|---|---|
| Kiểm Python | `python --version` (không được thì `py --version`) | `python3 --version` |
| Chạy bản chạy thử (chế độ giả, chưa gọi model) | `python run.py` | `python3 run.py` |
| Kiểm bộ câu thử | `python run.py check` | `python3 run.py check` |
| Tạo file `.env` để nối model | `copy .env.example .env` | `cp .env.example .env` |

- Windows: gõ `python` mà mở Microsoft Store hoặc báo không có lệnh → dùng `py`. Chưa có Python: cài từ python.org, **tick "Add python.exe to PATH"**, mở lại PowerShell.
- macOS: báo `command not found: python` là bình thường → dùng `python3`.
- `python run.py` rồi gõ thử `BN đang dùng Coplavix. Dự định kê Ibuprofen.` → phải ra `[DDI-004] HIGH` và `[DDI-024] MODERATE` kèm nguồn. Nối model thật: [docs/connect-model.md](docs/connect-model.md).

Trong README này lệnh viết là `python …`; máy nhóm cần `python3` hay `py` thì gõ thay.

## Lệnh

| Lệnh | Làm gì |
|---|---|
| `python run.py` | Chạy bản chạy thử (gõ đầu vào, nhận kết quả, kèm số lần gọi model / token) |
| `python run.py check` | Kiểm `eval/benchmark.csv` (6 cột, số câu, `kho` / `tu_choi`, mã `source`, ô trống, dòng mẫu) `eval/metric_spec.yaml` (≥3 metric điền đủ) và `TEAMS.md` (đúng format để BTC quét). Chỉ cảnh báo, không sửa file |
| `python run.py eval --try` | **Thử nối model:** chạy 3 câu đầu (`--try 5` = 5 câu) → `eval/run-try.csv`. Thấy "Nối model được" là xong. Không tính là một lượt |
| `python run.py eval` | Chạy cả bộ qua `codebase/agent.py` → `eval/run-1.csv` (lần sau `run-2.csv`…) + `traces/run-1.jsonl`. Mỗi dòng có run ID, model, số lần gọi model / công cụ, token. Model còn giả → chỉ ghi `run-mock.csv`; mọi câu lỗi → `run-error.csv`; Ctrl+C → `run-stopped.csv` — đều **không** được đánh số |
| `python run.py eval --fake` | Thử riêng bộ chạy, không gọi agent → `eval/run-fake.csv` |
| `python run.py score eval/run-1.csv` | Sau khi điền cột `pass` (1 / 0): in % đạt tổng và theo `type`. Còn ô trống → "CHƯA CHẤM XONG", không in % |
| `python run.py simulate --try` | Thử mô phỏng chi phí 10 phiên (làm trước CP3) → `cost/simulate-try.csv` |
| `python run.py simulate` | Mô phỏng chi phí khi dùng thật theo `cost/personas.yaml` (≥50 phiên) → `cost/simulate-N.csv` + `cost/simulate-N-summary.md` |
| `python run.py simulate --rate-from eval/run-2.csv` | Như trên, lấy tỉ lệ đạt từ đúng lượt chỉ định. Không ghi thì khung lấy lượt `run-N` mới nhất đã chấm, cùng model, và ghi rõ đã lấy lượt nào trong bản tóm tắt |

Lệnh riêng của nhóm (cần môi trường ảo, vì bot Zalo dùng thư viện `python-zalo-bot` trong `requirements.txt`):

| Lệnh | Làm gì |
|---|---|
| `python -m venv .venv` rồi `.venv\Scripts\python -m pip install -r requirements.txt` (macOS/Linux: `.venv/bin/python …`) | Tạo môi trường ảo cho bot |
| `.venv\Scripts\python bot\zalo_bot.py` | Chạy bot Zalo — vỏ mỏng gọi `answer()` trong `codebase/agent.py`. Cần `ZALO_BOT_TOKEN` trong `.env`; cách tạo bot, cấp quyền dùng thử: [docs/zalo-bot.md](docs/zalo-bot.md) |
| `python data/build/validate_csv.py` | Kiểm 3 file CSV trong `data/` (cột, khoá ngoại, trùng, thuốc phối hợp khai `combo:`, không có liều trong hướng dẫn) |
| `python evidence/count_qa.py` | Đếm mẫu hỏi đáp RHM công khai `evidence/qa_sample.csv` → số cho `evidence/data-mining.md` |

Gói miễn phí báo hết lượt: thêm `--wait 4` sau `eval` hoặc `simulate` (nghỉ 4 giây giữa hai lượt gọi). Sửa CSV bằng Excel: *File → Save As → CSV UTF-8*; Google Sheets: *Tệp → Tải xuống → CSV*.

**Lượt có lỗi kỹ thuật** (cột `error` có chữ): không sửa tay file đó, chạy lại thành lượt mới và ghi vào bảng các lượt ở `eval/README.md`. Không xoá file lượt nào.

Nhóm dùng stack khác (Node, Streamlit, notebook…): sửa hàm `run_app()` trong `run.py` để `python run.py` vẫn chạy được bản chạy thử, và giữ `answer()` trong `codebase/agent.py` để `eval`, `simulate` chạy được.

## Bản chạy thử — viết ở đâu

| File | Viết gì | Bước guide |
|---|---|---|
| `codebase/agent.py` | `answer(text)` — luồng chính, đúng hình dạng ở `spec.md` §4. Khung có sẵn một workflow 2 bước *ví dụ* | 3.2 |
| `codebase/tools.py` | Công cụ của bài toán, mỗi công cụ một hàm có `@tool` | 2.2, 3.2 |
| `codebase/ai.py` | `call_model(system, user)` — chỗ duy nhất gọi model. Chưa điền `.env` thì chạy **chế độ giả** | 3.3 |

- **Trước CP2:** để chế độ giả, công cụ trả dữ liệu giả — `python run.py` đi hết luồng là đủ.
- **Trước CP3:** nối model thật theo [docs/connect-model.md](docs/connect-model.md), `eval --try` thấy token > 0 rồi mới `eval`.
- Bộ chạy gửi **nguyên ô `input`** của câu thử vào `answer(text)`. Dữ liệu nền (bài học, thông báo, lịch…) để trong `data/`, đọc qua công cụ.

## Phần nào thật, phần nào giả

| Thành phần | Thật / Giả | Ghi chú |
|---|---|---|
| Dữ liệu nền (`data/entity_aliases.csv`, `data/ddi_rules.csv`, `data/clinical_risk_rules.csv`) | **Thật** | Tổng hợp từ nguồn chính thống (QĐ 5948/QĐ-BYT, DDInter, SDCEP, AAOMS, Dược thư QG VN), chi tiết tại [data/DATA_CARD.md](data/DATA_CARD.md) |
| Chuẩn hoá tên thuốc → hoạt chất (`normalize_entities`) | **Thật** | Trên `data/entity_aliases.csv` (248 dòng, gồm biệt dược VN và nhóm thủ thuật `local_anesthesia`); thuốc phối hợp (Coplavix, Lignospan…) tách thành mỗi hoạt chất một dòng |
| Công cụ tra cứu DDI (`codebase/tools.py` — `check_drug_interactions`) | **Thật** | Tra tất định trên `data/ddi_rules.csv` mọi cặp có ít nhất một thuốc định kê, khớp theo hoạt chất hoặc nhóm thuốc; mỗi rule có nguồn |
| Rủi ro bệnh nền / dị ứng / thủ thuật (`check_clinical_risks`) | **Thật** | Tra tất định trên `data/clinical_risk_rules.csv`: bệnh nền, dị ứng, thuốc nền × thuốc định kê / nhóm thủ thuật |
| Chặn rủi ro (guardrail) | **Thật** | Code kiểm đủ mọi mã HIGH; chặn dòng model viết có mã bịa, liều hoặc chữ "an toàn"; từ chối 🚫 và nhắc ẩn danh bằng câu cố định; tin trả lời do code ráp. **Chưa làm:** regex bắt SĐT/CCCD, danh sách từ khoá vượt quyền (`docs/design.md` §11) |
| Lời gọi AI ở quyết định trung tâm (`codebase/ai.py`) | **Thật** (từ CP3) | Tối đa 2 lần gọi mỗi ca: model 1 trích thực thể + cờ vượt quyền / định danh (JSON), model 2 diễn đạt lại các rule đã khớp. Model: `gemini-3.8-flash` (Google AI Studio, `MODEL_THINKING=low`). Không có `.env` thì chạy chế độ giả |
| Bot Zalo (`bot/zalo_bot.py`) | **Thật** (vỏ mỏng) — **đã gỡ** | Gọi chung `answer()`. Chạy trên VM đến 28/11 21:10 rồi gỡ (sau CP4), nên bot không còn trả lời trên Zalo; xem lại bằng video CP4 (§7) hoặc tự chạy bằng lệnh ở trên khi có `ZALO_BOT_TOKEN` và key Gemini. Tài khoản Zalo ngoài nhóm đã nhắn vào được ngày 28/11 ([validation/log.md](validation/log.md)) |
| Dữ liệu bệnh nhân | **Giả lập** | Chỉ ca giả lập / đã ẩn danh, không dùng dữ liệu sức khoẻ của người thật |

## Dùng AI vào việc gì

Chi tiết từng việc: [docs/ai-usage.md](docs/ai-usage.md). Coding agent đọc [AGENTS.md](AGENTS.md).

- **Nguyên:** dùng Claude Code (Claude Opus 5.5) để tìm và đọc nguồn cho `spec.md` §2–§3, viết `evidence/crawl_qa.py` / `count_qa.py` và luật thuốc phối hợp trong `data/build/`, soạn README; Nguyên kiểm tay 15/15 nhãn mẫu hỏi đáp và đọc lại từng nguồn trích.
- **Trung:** dùng coding agent hỗ trợ soạn/đồng bộ tài liệu, biên bản và kiểm tra khung repo; trực tiếp thực hiện/xác nhận phỏng vấn BS RHM ngoài nhóm và duyệt lâm sàng 3 bảng dữ liệu.
- **Lĩnh:** dùng Claude Code (Claude Opus 5.5) để đọc repo, đề xuất và soạn thiết kế luồng xử lý (`docs/design.md`, `spec.md` §4 §9, sơ đồ, cập nhật `team-plan.md` §B) và đối chiếu thiết kế với dữ liệu, bộ câu thử của nhóm; Lĩnh duyệt từng quyết định thiết kế (bác một số đề xuất, vd thêm trường JSON cho thuốc không rõ vai) trước khi commit.
- **Đức:** dùng Antigravity (Gemini 4) để đối chiếu dữ liệu repo, soạn nháp kịch bản chỗ khó (`spec.md` §5), 5 metric (`eval/metric_spec.yaml`), `eval/README.md` §6, viết script tất định `eval/grade.py` + `eval/test_grade.py`, kéo nội dung 48 câu AloBacsi và đối chiếu bảng mô phỏng chi phí (`cost/`); không dùng LLM chấm cột `pass` — Đức tự đọc kiểm toàn bộ `48/48` nhãn (`qa_sample.csv`), tự kiểm từng mã quy tắc theo CSV, tự chấm/đối chiếu `5/5` mẫu CP2 với BS Trung và rà thủ công từng kết quả trước khi mở PR.
- Không dùng AI để tạo người được phỏng vấn, trích dẫn, câu trả lời khảo sát hay sửa kết quả các lượt đã chạy.

## File mẫu — điền ở bước nào

| File | Điền ở bước guide | Mốc |
|---|---|---|
| `TEAMS.md` | 1.0 | CP1 · **đúng format**, BTC quét khi chấm |
| `canvas.md` | 1.4 | CP1, cập nhật CP2 |
| `evidence/hypothesis.md` | 1.1 | trước khi tìm bằng chứng |
| `evidence/data-mining.md` · `evidence/interviews/TEMPLATE.md` → `P1.md`… · `evidence/survey/TEMPLATE.md` | 1.2 | bắt đầu sau Zoom, xong CP3 |
| `evidence/summary.md` | 1.2 | CP3 |
| `spec.md` | §0–§2: 1.1–1.3 · §3–§5: 2.1–2.3 · §7: 2.4 · §8: 4.2 · §10: suốt | §7 chốt CP2 · §0–§7 CP3 · đủ CP4 |
| `data/DATA_CARD.md` | 2.4 | bản đầu CP2 |
| `eval/benchmark.csv` · `eval/metric_spec.yaml` | 2.4 | ≥10 câu + metric chốt CP2 · 20–30 câu CP3 |
| `codebase/` | 3.2, 3.3 | khung CP2 · AI thật CP3 |
| `eval/report.md` · `eval/README.md` | 4.1 (README mục 1–4 từ 2.4) | CP4 |
| `cost/personas.yaml` · `cost/cost-estimate.md` | 4.2 | thử 10 phiên CP3 · đủ CP4 |
| `validation/log.md` *(bonus)* | 4.3 | CP4 |
| `slides/outline.md` → `demo-slides.pdf` | 5.1 | CP4 |
| `reflection/TEMPLATE.md` → `reflection/<ten>.md` | 5.3 | 23:59 Thứ Bảy 28/11 |
| `AGENTS.md` · `docs/ai-usage.md` | khi dùng coding agent / AI | suốt |

## Bảy hạng mục bắt buộc — nằm ở file nào

| # | Hạng mục | File |
|---|---|---|
| 1 | Bằng chứng pain | `evidence/` (tổng hợp ở `evidence/summary.md`) |
| 2 | Impact có số | `spec.md` §2 |
| 3 | Thiết kế giải pháp | `spec.md` §4 |
| 4 | Bản chạy thử làm trọn lát cắt | `codebase/` · lệnh ở mục "Lệnh" |
| 5 | Định nghĩa "tốt" + bộ câu thử | `data/DATA_CARD.md` · `eval/` |
| 6 | Mô phỏng chi phí khi dùng thật | `cost/` |
| 7 | Slide + demo + video dự phòng | `demo-slides.pdf` ở thư mục gốc repo (dàn ý: `slides/outline.md`, xuất trước CP4) · video CP3 (demo terminal): [Google Drive](https://drive.google.com/file/d/1mM6j1YoUaehnhUO7DALn2id9kV-TWhF2/view?usp=sharing) · video CP4 (demo Zalo): [Google Drive](https://drive.google.com/file/d/1IYIrCECYCRTikSrn-g9F0NAhTSSwIbCK/view) |
| + | *Bonus:* người dùng thử | `validation/log.md` |
