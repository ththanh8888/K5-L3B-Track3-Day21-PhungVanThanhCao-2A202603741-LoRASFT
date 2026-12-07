# LAB 21 · Báo cáo (1 trang)

Nhóm: Phùng Văn Thanh Cao (cá nhân, 2A202603741) · Máy: Colab T4 (CP2–CP4), laptop CPU (CP1) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-PhungVanThanhCao-2A202603741-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [https://drive.google.com/drive/folders/1BniUaB4tJVSm3ZLxu3dnpBhymLlTUBSl?usp=sharing] · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): hỗ trợ setup, sửa lỗi Colab; mọi con số lấy từ `results/`

## 1 · Mask audit
Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng. System prompt, câu user, các lượt gọi tool trước và mọi `<tool_response>` chỉ là context. Tool result bị loại vì đó là dữ liệu của môi trường; nếu train lên nó, model sẽ học tự bịa observation thay vì gọi tool. Render cả trajectory thì chỉ 1/4 lượt có prompt inference là prefix của text train, nên mỗi quyết định phải là một dòng riêng.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch, fp16, batch 1 × gradient accumulation (effective batch 8; batch 2 mặc định suýt OOM ở smoke test) · rows: 1040 (1058 → 782 sau lọc verdict → 727 sau khử trùng → 1040 dòng quyết định), 3.1% token mang loss, 10,092,544 tham số train (1.67%) · thời gian: 10.0 phút.
Loss giảm từ 0.6457 (step 5) xuống dưới 0.01 từ khoảng step 50 và còn 0.0041 ở step 130: model đã thuộc định dạng và các dòng train. Loss thấp chỉ đo khả năng tái tạo dữ liệu train, không cho biết model có xử lý đúng task dev chưa thấy hay không, nên không dùng loss để chọn hay đánh giá adapter.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (0.2667) | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (SQL) | base → adapted | 0.17 → 0.23 (0.1667 → 0.2333) | |

Kết luận: Trên contract A (tool-call, contract được train), adapter chỉ với prompt zero-shot thắng rõ prompt mạnh nhất của base (few-shot 4 ví dụ): pass^3 tăng từ 0.2667 lên 1.0 trên cùng 60 dev task, và token cho mỗi task giải được giảm khoảng 3.9 lần (13283 → 3396), vì prompt ngắn hơn (không cần ví dụ) và gần như không có lượt hỏng. Trên contract B (SQL, không train), pass^3 từ 0.1667 thành 0.2333 (+0.0666, tức khoảng 4/60 task): không thấy dấu hiệu adapter làm hỏng SQL, nhưng mức tăng này nằm trong nhiễu của một seed nên không coi là cải thiện. Cái giá phải trả: cần dữ liệu trajectory đã qua checker, khoảng 10 phút GPU, và adapter chỉ chuyên cho đúng contract tool-call này.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.0 |
| n21-f16.gguf | 1198.2 | 0.9667 |
| n21-Q8_0.gguf | 639.4 | 0.9667 |
| n21-Q4_K_M.gguf | 396.7 | 0.9333 |

Trên cùng 30 dev task (k = 3), export làm mất một ít điểm: f16 và Q8_0 rớt 1/30 task (pass^3 1.0 → 0.9667), Q4_K_M rớt 2/30 (0.9333); format vẫn 1.0 ở mọi file. Vì f16 không bị quantize mà vẫn rớt 1 task, phần chênh này nhiều khả năng đến từ engine khác (llama.cpp, sampling khác ở temperature 0.7) chứ không phải do trọng số; Q4_K_M nhỏ hơn 3 lần so với f16 mà chỉ mất thêm 1 task. Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự), server chạy `--jinja` dùng chính template đó, và mọi file chấm trên cùng task IDs (`same_task_ids: true`).

## 5 · Điều chúng tôi chưa chắc
- Dev chỉ có 60 task mỗi contract, k = 3, một seed (temperature 0.7) và một lần train; chênh lệch nhỏ cỡ vài task (như +0.0666 ở SQL) không đủ để kết luận.
- pass^3 = 1.0 cần đọc thận trọng: dev tách theo `task_id` nên không trùng train, nhưng mọi task sinh từ cùng bộ mẫu synthetic (cùng 6 tool, 5 luật), tức adapter được đo trên đúng phân phối của dữ liệu train, chưa phải trên yêu cầu thật đa dạng hơn.
- Checker chỉ tốt bằng các luật nó kiểm; bộ lọc verdict và điểm PASS đều phụ thuộc vào checker v3.
- Cấu hình chạy khác mặc định vì giới hạn bộ nhớ T4: train dùng batch 1 (effective 8), bước 3 dùng `--batch 4` (batch 16 bị OOM ở few-shot). Batch ở bước 3 chỉ ảnh hưởng tốc độ, không đổi task, k hay prompt.
- Bước 4 chỉ chạy lại 30 dev task đầu (`--limit 30`, theo hướng dẫn lab), nên so với điểm trước export trên đúng 30 task đó; llama-server chạy trên CPU của Colab (không offload lên GPU), chỉ ảnh hưởng thời gian chạy.
