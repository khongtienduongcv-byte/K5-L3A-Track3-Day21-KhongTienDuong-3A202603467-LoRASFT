# LAB 21 · Báo cáo (1 trang)

Nhóm: Khổng Tiến Dương (cá nhân, MSSV 3A202603467) · Máy: Google Colab Tesla T4 GPU (train/CP3) + CPU fallback cho `llama-server` (CP4) · Adapter: live do cá nhân tự train
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-KhongTienDuong-3A202603467-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1e7LMF6PKDMoTOy-srk7l7yAbMdz9FML2?usp=sharing · Công cụ AI đã dùng: Antigravity (hỗ trợ kiểm tra cấu trúc dự án, tối ưu lệnh chạy Colab và soát lỗi định dạng; mọi số liệu đều trích nguyên bản từ `results/`)

## 1 · Mask audit
Ở chế độ `decision` trên mẫu `A-0002` (quyết định 3/4), loss chỉ tính trên **37 / 1,194 token (3.1%)** là quyết định gọi tool cuối `<tool_call>…</tool_call><|im_end|>`; toàn bộ system prompt, schema 6 tool, lượt trước đó, `<think>\n\n</think>` và mọi `<tool_response>` đều bị gán nhãn `-100` (loại khỏi loss). Tool result tuyệt đối không mang loss vì đó là phản hồi từ database SQLite (thế giới bên ngoài), train lên nó sẽ dạy model tự bịa observation; đồng thời tách mỗi quyết định thành 1 row là bắt buộc để `prompt_alignment_ok = True` cho mọi lượt (render cả trajectory chỉ khớp prefix ở `1/4` lượt do Qwen3 chỉ chèn khối `<think>` rỗng ở lượt cuối).

## 2 · Train
Config: LoRA `r = 16`, `α = 32`, `dropout = 0.05`, `target_modules = all-linear`, `lr = 2e-4` (cosine, warmup 10 steps), `effective_batch = 8`, `epochs = 1.0`, `seed = 21`, `fp16` trên Tesla T4 · rows: **1,040** (`1,118,648` tokens, `34,400` supervised tokens = `3.08%`, lọc từ `1,058` trajectories → `782` PASS theo checker v3 → `727` sau khử trùng, tách split theo `task_id` 360 train / 60 dev và `assert_no_leak` đảm bảo 0 leak) · trainable params: **10,092,544 / 606,142,464 (1.67%)** · thời gian: **11.3 phút** (`679.0s`, 130 steps).
Train loss giảm mạnh từ `0.6454` (step 5) xuống `0.0049` (step 130, trung bình `0.0579`), nhưng loss chỉ phản ánh độ khớp token đơn lẻ trên tập train (teacher-forcing) chứ không đo được khả năng gọi đúng chuỗi tool nhiều bước hay trạng thái cuối của SQLite trên tập dev, nên không dùng loss để kết luận chất lượng adapter.

## 3 · Base vs adapted trên cùng dev task IDs (30 tasks / contract, k = 3, T = 0.7, nhãn `live`)

| | prompt | pass^1 | pass^k | format | tokens / solved |
|---|---|---|---|---|---|
| base (zero-shot) | zero | 0.20 | 0.13 | 1.00 | 8899 |
| base (prompt tốt nhất) | few | 0.38 | 0.33 | 1.00 | 10716 |
| adapted (`adapters/n21-lora`) | zero | 1.00 | 1.00 | 1.00 | 2986 |
| regression: contract còn lại (`sql`) | base `few` → adapted `few` | 0.21 → 0.19 | 0.10 → 0.10 (`delta = 0.0`) | 0.69 → 0.86 | 2393 → 2713 |

Kết luận: LoRA SFT trên contract `tool` **thắng vượt trội** prompt mạnh nhất của base (`few`, 4 ví dụ): `pass^k` tăng từ **0.33** lên **1.00** (`+0.67`), đồng thời giảm **3.59×** chi phí token cho mỗi task giải được (`10,716 → 2,986` nhờ bỏ 4 ví dụ dài trong system prompt và không còn lượt hỏng). Ở regression check trên contract `sql` (không được train, cùng prompt `few`), `pass^k` giữ nguyên `0.10 → 0.10` (`delta = 0.0`), `format` tăng `0.69 → 0.86`, chỉ giảm nhẹ `pass^1` (`0.21 → 0.19`, `tok/solved` tăng nhẹ `2,393 → 2,713`), cho thấy adapter không phá hỏng năng lực ngoài miền đo bằng `pass^k`.

## 4 · Export (round-trip trên cùng 10 dev tasks `tool`, k = 3, `llama-server --jinja`, nhãn `live`)

| file | MB | pass^1 | pass^k | format |
|---|---|---|---|---|
| trước export (HF · cùng 10 task) | — | 1.00 | 1.00 | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 | 1.00 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 | 1.00 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.97 | 0.90 | 1.00 |

Chat template của Qwen3 được nhúng đầy đủ trong file GGUF (`template_in_gguf = true`, 4,168 ký tự) và `same_task_ids = true`. Merge + chuyển sang `f16` và nén 8-bit `Q8_0` (giảm gần nửa dung lượng còn 639.4 MB) **không làm mất điểm** (`pass^k = 1.00`); chỉ khi nén mạnh xuống 4-bit `Q4_K_M` (396.7 MB) mới xuất hiện 1/30 lượt vi phạm luật 1 (`assign_vehicle` trước `get_shipment` trên lô `LX-0109`), khiến `pass^1` giảm còn `0.97` và `pass^k` còn `0.90`.

## 5 · Điều chúng tôi chưa chắc
- **Kích thước tập dev:** CP3 chấm `--limit 30` (30/60 dev tasks mỗi contract, 90 trials/run) và CP4 chấm `--limit 10` (10 dev tasks, 30 trials/file) để tránh quá tải VRAM/thời gian trên Colab T4 miễn phí; điểm trên toàn bộ 60 dev tasks hoặc phân bố dữ liệu thực ngoài LogiX có thể dao động nhẹ.
- **Một seed & nhiệt độ sampling:** Chỉ train 1 lần với `seed = 21` và đánh giá với `k = 3`, `temperature = 0.7`, chưa đo phương sai giữa nhiều seed và chưa chạy `many-shot` cho base do giới hạn bộ nhớ T4.
- **Môi trường suy luận khác nhau:** CP3 chạy PyTorch `fp32` trên T4 GPU, còn CP4 chạy `llama.cpp` build `b12977` fallback sang backend CPU (`libggml-cpu-skylakex.so`), và chưa thử tách riêng tác động của `--no-template-kwargs`.
