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

1. Ở mode `decision`, chỉ 37/1194 token (3.1%) được tính loss: đúng một khối `<tool_call>{"name": "assign_vehicle", …}</tool_call><|im_end|>` là quyết định cuối của dòng; system prompt (5 luật + schema 6 tool), câu hỏi của người dùng, hai lượt gọi tool trước đó và mọi `<tool_response>` đều chỉ đóng vai trò context.
2. Tool result là dữ liệu do môi trường (database SQLite) trả về, không phải lời của model; nếu tính loss trên phần này, model sẽ học cách tự sinh ra observation thay vì chờ tool trả kết quả, tức là bịa dữ liệu lô hàng, xe hay trạng thái — đúng loại lỗi "nói một đằng, DB một nẻo" mà checker v3 phải loại bỏ.
3. Mode `everything` tính loss trên toàn bộ 1194 token (`tool results supervised = True`), nên phần lớn gradient bị dồn vào việc chép lại system prompt, schema và dữ liệu database lặp đi lặp lại, làm loãng tín hiệu học quyết định gọi tool đúng và còn dạy model bắt chước cả lời của user lẫn của môi trường.
4. Khi render cả trajectory một lần, chỉ 1/4 lượt có prompt lúc inference là prefix của text train, vì chat template Qwen3 chèn `<think>\n\n</think>` vào lượt assistant đang sinh nhưng xoá khối này ở các lượt cũ; do đó mỗi quyết định phải được tách thành một dòng riêng (prefix đúng = `True`) và chỉ tính loss trên quyết định cuối, để điều model thấy lúc train khớp chính xác với điều nó thấy lúc inference.
