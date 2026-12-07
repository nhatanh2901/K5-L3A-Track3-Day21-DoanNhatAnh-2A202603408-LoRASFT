# Data card · chỉ cho đường tự do

## Dữ liệu train
- Nguồn: Dữ liệu synthetic `examples/free/orders.jsonl` sinh từ `examples/free/make_orders.py` (seed 21, 240 mẫu tin nhắn đặt hàng tiếng Việt kèm JSON đầu ra).
- License, quyền dùng: Mã nguồn và dữ liệu mẫu đi kèm repo lab (synthetic, không chứa thông tin khách hàng hay địa chỉ thật), được phép dùng tự do cho bài lab.
- Số example → số row: 210 → 210 · token p50 / p95: 121 / 127 (max 130) · share được tính loss: 0.3084 (30.84%)
- Đã làm sạch gì, bỏ gì, vì sao: Dữ liệu sinh từ template chuẩn nên không có bản ghi lỗi (`skipped: 0`); chỉ giữ các trường cần thiết (`system`, `prompt`, `completion`) và tách 30 mẫu theo `group` sang dev để tránh rò rỉ dữ liệu.

## Benchmark
- Đo cái gì, vì sao quan trọng với nhóm: Đo khả năng trích xuất đúng cấu trúc JSON đơn hàng (`san_pham`, `so_luong`, `tinh`, `giao_nhanh`) từ tin nhắn tiếng Việt tự nhiên — tác vụ phổ biến khi tích hợp LLM vào hệ thống xử lý đơn hàng.
- Nguồn và số item: `data/custom/dev.jsonl` (tách từ `examples/free/orders.jsonl`), 30 item · scorer: `json` · ngưỡng PASS: 1.0 (khớp đủ 4 key và đúng giá trị).
- Vì sao benchmark là held-out: Tách theo `group` (`tpl{ti}-{prod}`), kiểm tra overlap trong `results/free_check.json` và `results/compare.json` cho kết quả exact / near / group = 0 / 0 / 0.
- Scorer có thể sai ở đâu (đúng mà bị chấm sai, sai mà vẫn qua): Scorer `json` kiểm tra khớp giá trị từng key nên nếu model trả về chuỗi gần đúng (ví dụ viết hoa/thường khác hoặc thêm đơn vị) vẫn bị chấm sai; ngược lại nếu model sinh thêm key thừa ngoài 4 key chuẩn thì vẫn có thể qua nếu 4 key chính khớp.

## Regression
- Đo thứ gì không được train: Đo trên LogiX SQL (`sql`, `base-sql-few` vs `adapted-sql-few`) để kiểm tra xem việc fine-tune trích xuất JSON có làm hỏng năng lực viết câu truy vấn SQLite của model hay không.
