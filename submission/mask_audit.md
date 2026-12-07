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

Ở chế độ `decision`, loss chỉ rơi vào đúng 37/1194 token (3.1%) là quyết định gọi tool cuối cùng (`<tool_call>…</tool_call><|im_end|>`), còn toàn bộ system prompt, định nghĩa 6 tool, yêu cầu người dùng, các lượt trước đó, khối `<think>\n\n</think>` và đặc biệt là mọi `<tool_response>` đều được gắn nhãn `-100` (bị loại khỏi loss). Kết quả trả về của tool tuyệt đối không được tính loss vì đó là phản hồi từ môi trường (database SQLite), không phải hành động do model quyết định; nếu tính loss lên đó, model sẽ bị dạy học thuộc và tự bịa observation thay vì dựa vào dữ liệu thật. Ngoài ra, việc tách mỗi quyết định thành một dòng riêng là bắt buộc vì chat template của Qwen3 chỉ chèn `<think>\n\n</think>\n\n` ở lượt assistant cuối cùng: nếu render cả trajectory thành một dòng thì chỉ 1/4 lượt khớp prefix lúc inference, còn tách riêng từng quyết định giúp `prompt_alignment_ok = True` cho mọi lượt. Nếu dùng mode `everything`, cả 1194/1194 token (100%) đều mang loss — tín hiệu học bị pha loãng bởi hơn 96% phần prompt/schema lặp lại và tool output, vừa lãng phí gradient vừa khiến model dễ sinh nhầm `<tool_response>` hoặc lặp prompt lúc inference.
