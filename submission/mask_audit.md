# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong mode `decision`, chỉ 37/1194 token (3.1%) của quyết định cuối (`<tool_call>…</tool_call><|im_end|>`) được tính loss, còn system prompt, yêu cầu người dùng, các lượt assistant trước và toàn bộ `<tool_response>` đều bị mask khỏi loss. Tool result không bao giờ được tính loss vì đó là observation do môi trường/database trả về chứ không phải đầu ra của model; nếu tính loss lên phần này thì chẳng khác nào dạy model tự bịa kết quả tool. Ngoài ra, prompt lúc inference phải là prefix đúng của text lúc train (đạt `True` ở quyết định hiện tại, khác với render cả trajectory chỉ đúng `1/4` lượt do khác biệt khối `<think>`). Nếu dùng mode `everything`, cả 1194/1194 token (gồm system prompt và tool result) đều mang loss, làm loãng tín hiệu học quyết định gọi tool và khiến model có nguy cơ sinh giả `<tool_response>`.
