# LAB 21 · Báo cáo (1 trang)

Nhóm: Dương Minh Tân (cá nhân) · Máy: Colab T4 (fp16) · Adapter: live, tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-DuongMinhTan-2A202603464-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1OZ8yILl1lC6v-4mz73lJB93rVtZqIwyZ?usp=sharing · Công cụ AI đã dùng: Claude Code (đọc kết quả, soạn nháp báo cáo)

## 1 · Mask audit
Chỉ quyết định của assistant ở bước cuối (mask `last`/decision) được tính loss: 37 token mỗi row, khoảng 3.1% tổng token. System prompt, câu hỏi của user, các lượt trước và tool result đều thuộc context, không tính loss. Tool result do môi trường trả về, không phải do model sinh, nên nếu tính loss thì model sẽ học bịa kết quả tool. Mode `everything` sẽ đẩy số token supervised lên 1194 và gần như toàn bộ là text model không cần học. Prompt lúc inference là prefix của text train (alignment = True).

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, all-linear, lr 2e-4, 1 epoch, effective batch 8, max_len 1536, seed 21 · rows: 1040 (1058 trajectory → 782 sau lọc verdict → 727 sau dedupe) · thời gian: 11.5 phút (130 step).
Loss giảm từ 0.65 xuống khoảng 0.003 sau khoảng 60 step. Loss chỉ đo trên khoảng 3% token supervised của dữ liệu train nên thấp cũng có thể là học thuộc format, không chứng minh được model giải đúng task mới. Vì vậy kết luận chỉ dựa trên pass^k ở dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev, temperature 0.7, mọi run có nhãn live.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.90 | 3497 |
| regression: contract còn lại (sql, few) | base → adapted | 0.17 → 0.43 | |

Kết luận: Trên contract tool, adapter chạy prompt zero thắng rõ prompt mạnh nhất của base (few-shot): pass^k 0.27 → 0.90, tokens/solved giảm khoảng 3.8 lần (13283 → 3497). Prompt mỗi lượt gọi cũng ngắn hơn (1052 so với 1920 token) vì không cần ví dụ few-shot. Contract SQL không được train nhưng không bị regression, ngược lại còn tăng từ 0.17 lên 0.43 và format từ 0.68 lên 1.00. Có thể model học được cách tuân thủ format/quy trình chung của LogiX. Đổi lại phải tốn công train (khoảng 12 phút trên T4) và lưu thêm một adapter.

## 4 · Export
pass^k ở bảng này đo trên 30 task đầu (`--limit 30`), không phải 60 task như mục 3.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.93 |
| n21-f16.gguf | 1198.2 | 0.93 |
| n21-Q8_0.gguf | 639.4 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 |

Export không làm giảm chất lượng đáng kể: f16 và Q4_K_M giữ đúng 0.93, Q8_0 thấp hơn 1 task (0.90), mức này nằm trong nhiễu sampling ở temperature 0.7. Format đều là 1.00. Chat template nằm trong GGUF (`template_in_gguf = true`) và cùng task ID với HF. Q4_K_M chỉ còn khoảng 1/3 dung lượng f16.

## 5 · Điều chúng tôi chưa chắc
- Chỉ có 60 task dev, k = 3, một seed, nên mỗi task chênh khoảng 0.017 pass^k. Khác biệt nhỏ (như Q8_0 so với f16) chưa có ý nghĩa thống kê.
- Export chỉ đo trên 30 task nên không so thẳng được với mục 3.
- Mức tăng của SQL chưa rõ nguyên nhân: có thể model học được cách tuân thủ format chung, cũng có thể do nhiễu ở n nhỏ. Cần thêm seed để chắc chắn.
- Chưa chạy được bonus không gửi `enable_thinking=false`, nên chưa biết GGUF có bật thinking khi không có template kwargs hay không.
- Mọi run đều trên một máy (Colab T4) và chưa thử lại trên máy khác.
