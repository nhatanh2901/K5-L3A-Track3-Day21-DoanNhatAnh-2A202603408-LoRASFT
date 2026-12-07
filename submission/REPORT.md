# LAB 21 · Báo cáo (1 trang)

Nhóm: Đoàn Nhật Anh · Máy: Colab T4 GPU · Adapter: live do nhóm train
Đường: tự do (dữ liệu `examples/free/orders.jsonl`, tách dev `data/custom/dev.jsonl`) · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-DoanNhatAnh-2A202603408-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1YgOyEfQ5gvic8xHNqdagG6t13hGbuBUZ?usp=sharing và https://drive.google.com/drive/folders/1cccr4mivnT8dtdcZlbPAXqLiRuLNlPZg?usp=sharing · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Ở bước 1 trên dữ liệu LogiX (`A-0002`, mode `decision`), chỉ 37/1194 token (3.1%) ở quyết định cuối `<tool_call>…</tool_call><|im_end|>` được tính loss; trên đường tự do (`ord-0000`, `results/free_check.json`), phần tính loss là chuỗi JSON đầu ra kèm `<|im_end|>` với `supervised_share = 0.3084` (30.84%). Toàn bộ system prompt, câu hỏi người dùng và `<tool_response>` bị loại khỏi loss vì `<tool_response>` là observation từ môi trường chứ không phải lời của model.

## 2 · Train
Config: r=16, α=32, target modules=all-linear, lr=2e-4, epochs=1 · rows: 210 (đường tự do; overlap 0/0/0) · thời gian: chạy trên Colab T4 (~1–2 phút cho 210 dòng).
Training loss giảm nhanh nhưng không dùng loss để kết luận chất lượng vì loss thấp chỉ cho thấy model khớp phân phối tập train, còn năng lực giải quyết item held-out và mức độ regression chỉ biết được khi đánh giá ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.87 | 432 |
| adapted | zero | 0.93 | 129 |
| regression: contract còn lại | base → adapted | 0.13 → 0.00 | |

Kết luận: Fine-tune LoRA thắng prompt mạnh nhất của base (`few-shot`: `0.87` → `0.93` pass^3 trên `custom`, đồng thời giảm hơn 3.3× lượng token tiêu tốn mỗi item giải được từ `432` xuống `129`), nhưng đánh đổi bằng regression nặng trên LogiX SQL (`0.13` → `0.00`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.93 |
| custom-f16.gguf | 1198.2 | 0.93 |
| custom-Q8_0.gguf | 639.4 | 0.93 |
| custom-Q4_K_M.gguf | 396.7 | 0.93 |

Export sang GGUF (f16, Q8_0, Q4_K_M) không làm giảm `pass^k` (`0.93` giữ nguyên trên cả 30 item dev, `pass^1` đạt `0.94`–`0.96`). Chat template nằm trực tiếp trong file GGUF (`template_in_gguf: true`, `same_task_ids: true`, `template_kwargs_sent: true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo mới thực hiện trên 30 item dev từ dữ liệu synthetic theo template (`orders.jsonl`), với `k = 3` và một seed duy nhất, nên kết quả `0.93` có thể cao hơn so với tin nhắn thực tế ngoài đời có nhiều nhiễu và biến thể ngôn ngữ hơn. Ngoài ra, mức regression `0.13 → 0.00` trên SQL cho thấy model 0.6B dễ bị quên kiến thức chưa được train nếu không trộn thêm dữ liệu đa nhiệm.
