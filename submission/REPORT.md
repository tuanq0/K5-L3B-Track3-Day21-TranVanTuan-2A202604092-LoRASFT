# LAB 21 · Báo cáo (1 trang)

Nhóm: Trần Văn Tuấn (2A202604092) · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-TranVanTuan-2A202604092-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: Adapter `adapters/n21-lora` (link HF/Drive còn trống) · Công cụ AI đã dùng: Copilot

## 1 · Mask audit
Mask `decision` chỉ tính loss cho tool-call quyết định cuối; ở mẫu là 37/1194 token. System prompt, lịch sử hội thoại, `<think>` và đặc biệt là `<tool_response>` được loại khỏi loss. Tool result là quan sát do môi trường tạo ra, không phải câu model tự sinh nên không nên mang loss; prompt lúc inference của quyết định cuối đã được kiểm tra là prefix của text lúc train.

## 2 · Train
Config: r = 16, α = 32, target modules = all-linear (`q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj`), lr = 2e-4, epochs = 1 · rows = 1040 · thời gian = 11.5 phút.
Sau lọc verdict và khử trùng, 1058 trajectory đọc vào còn 782 hợp lệ và 727 duy nhất; tạo ra 1040 training rows. Loss giảm từ 0.6443 ở bước 5 xuống 0.0042 ở bước 130 nhưng dao động theo từng checkpoint. Loss thấp chỉ mô tả mức khớp training, không phải kết luận adapter làm đúng task; kết quả bước 3 mới là bằng chứng.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10898 |
| adapted | zero | 0.95 | 3025 |
| regression: contract còn lại | base few → adapted few | 0.15 → 0.20 | |

Kết luận: Adapted thắng rõ base prompt tốt nhất trên contract tool: pass^3 tăng từ 0.35 lên 0.95 và tokens/solved giảm từ 10898 xuống 3025 trên 20 task dev. Base cũng được thử prompt zero và few; few là baseline tốt nhất. Regression SQL từ base sang adapted tăng pass^3 từ 0.15 lên 0.20 (+0.05), nên không thấy adapter làm hỏng contract SQL, và có dấu hiệu cải thiện nhẹ.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 |
| GGUF sau export | Chưa thực hiện | Chưa có |

Chưa hoàn thành CP4 nên chưa có `results/export.json`, file GGUF hoặc round-trip trên dev slice để xác nhận export có làm mất điểm hay không. Vì vậy chưa thể xác nhận GGUF có mang chat template riêng hay không.

## 5 · Điều chúng tôi chưa chắc
Phép đo hiện dùng 20 task dev với k = 3, một seed huấn luyện (`seed = 21`) và một môi trường T4 FP16; kết quả có thể thay đổi trên máy, seed hoặc model khác. Việc export GGUF chưa được thực hiện nên hiện tại chưa thể đánh giá hiệu ứng merge/quantize/chat template.
