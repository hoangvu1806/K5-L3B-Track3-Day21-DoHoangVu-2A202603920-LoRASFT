# LAB 21 · Báo cáo (1 trang)

Nhóm: Đỗ Hoàng Vũ - 2A202603920 (cá nhân) · Máy: Colab T4 · Adapter: live, tự train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DoHoangVu-2A202603920-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1A_rIaMUZhVKNaaNU3DEi_3_anINNCsdb?usp=sharing (adapter `n21-lora` + `n21-Q4_K_M.gguf`) · Công cụ AI đã dùng: Claude Code (đọc hiểu lab, sửa notebook Colab, xử lý lỗi OOM, hỗ trợ soạn báo cáo)

## 1 · Mask audit
Chỉ khối tool call của quyết định cuối mang loss (37/1194 token, 3.1% ở row mẫu; 3.08% trên toàn bộ dữ liệu train). Tool result không mang loss vì đó là output của database, không phải của model; train lên nó là dạy model bịa observation.

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch, effective batch 8, fp16 · rows: 1040 (1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng) · thời gian: 11.5 phút.
Loss giảm từ 0.65 xuống khoảng 0.005 sau 130 step. Con số đó chỉ cho thấy model chép được định dạng của dữ liệu train, không nói gì về việc gọi tool đúng trên task dev, nên kết luận dựa vào bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.2667 | 13283 |
| adapted | zero | 0.95 | 3451 |
| regression: sql | base → adapted | 0.1667 → 0.25 | |

Kết luận: trên contract tool, adapter dùng prompt zero thắng rõ base dù base được few-shot (0.95 so với 0.27), và tốn ít token hơn khoảng 4 lần cho mỗi task giải được vì không cần ví dụ trong prompt. Contract sql không được train nhưng không bị tụt, còn tăng 0.0833; với số task dev ít như vậy, mức tăng này có thể chỉ là nhiễu nên tôi coi là "không regression" chứ không coi là cải thiện.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.9667 |
| n21-f16.gguf | 1198.2 | 0.9667 |
| n21-Q8_0.gguf | 639.4 | 0.9667 |
| n21-Q4_K_M.gguf | 396.7 | 0.9333 |

Chạy lại 30 task dev, k=3: f16 và Q8_0 giữ nguyên pass^k như trước export, Q4_K_M giảm nhẹ từ 0.9667 xuống 0.9333 (khoảng 1 task). Chat template có nằm trong GGUF, và cùng task IDs với lần chạy trước export.

## 5 · Điều chúng tôi chưa chắc
- Chỉ một lần train với một seed (21), không có khoảng tin cậy; chênh lệch nhỏ như regression +0.0833 hay Q4_K_M -0.033 khó tách khỏi nhiễu.
- Export chỉ chạy lại 30 task dev đầu (`--limit 30`), nên pass^k trước export ở §4 (0.9667) khác với §3 (0.95, toàn bộ dev).
- Bước 3 chạy với `--batch 4` vì batch mặc định 16 bị OOM trên T4; batch chỉ ảnh hưởng tốc độ, task và k giữ nguyên.
- Chưa làm phần bonus (sweep, q/v-only, train hai contract) vì hết thời gian.
