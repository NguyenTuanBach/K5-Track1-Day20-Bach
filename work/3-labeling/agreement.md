# Độ khớp (Chặng 3)

Phiếu tay: `data/hand_label_sheet.csv` (30 tin) · bản nộp: `hand-labels.csv` · model: Gemini (AI coding agent) đọc `data/05_tutor_chat.csv` kèm `loi_ai_dang_duoc_tra_loi` + `tin_truoc_cua_nguoi_hoc_trong_hoi_thoai`.

| So sánh | Khớp / 30 | % | Kappa |
|---|---|---|---|
| Người 1 với người 2 (trước khi chốt) | 27 / 30 | 90,0% | 0,87 |
| Model (prompt v1) với nhãn chốt | 24 / 30 | 80,0% | 0,75 |
| Model (prompt v2) với nhãn chốt | 28 / 30 | 93,3% | 0,92 |

**Đọc số:** hai người lệch nhau 3/30 — đều rơi vào các ca luật chưa đủ rõ: câu cụt "ô tô kê", câu "phần pdf", và một câu bảo AI giữ trật tự. Các ca này đã bàn và chốt ở cột `nhan_chot`, ghi lý do trong `ghi_chu`. Model v1 kém người với người (80% < 90%) nhưng sau một vòng sửa prompt đã vượt (93,3%). Kappa 0,92 cho thấy khớp thật, không phải do lớp dễ `tu_hoi`/`bam_nut` chiếm đa số.

> **Kiểm chống overfit:** chia 30 tin làm hai nửa. Xem lỗi trên 15 tin đầu để sửa prompt, rồi đo lại trên 15 tin sau (tập giữ lại). v1 trên 15 tin sau: 13/15 (86,7%); v2 trên đúng 15 tin sau: **14/15 (93,3%)** → khá hơn, không phải chỉ khớp vì học thuộc nửa đầu.

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| | coc_loc | ngoai_bai | bam_nut | dap_ngan | tu_hoi | hoi_sau | neu_y_rieng |
|---|---|---|---|---|---|---|---|
| coc_loc | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| ngoai_bai | 1 | 3 | 0 | 0 | 0 | 0 | 0 |
| bam_nut | 0 | 0 | 5 | 0 | 0 | 0 | 0 |
| dap_ngan | 0 | 0 | 0 | 3 | 0 | 0 | 0 |
| tu_hoi | 0 | 0 | 2 | 0 | 9 | 0 | 0 |
| hoi_sau | 0 | 0 | 0 | 1 | 1 | 2 | 0 |
| neu_y_rieng | 0 | 0 | 0 | 1 | 0 | 0 | 1 |

Đọc bảng: gần như toàn bộ lỗi dồn vào 3 kiểu — (a) `hoi_sau` bị hạ xuống `tu_hoi`/`dap_ngan` (thiếu đọc ngữ cảnh lượt trước), (b) `tu_hoi` bị nâng nhầm thành `bam_nut` (tưởng chép lời gợi ý), (c) `ngoai_bai` bị hạ thành `coc_loc`. Các nhãn "dễ" `bam_nut`, `dap_ngan` gần như khớp hoàn hảo — đúng như cảnh báo: khớp tổng cao có thể chỉ vì lớp dễ.

## Ba tin model gắn sai

| Mã tin | Nhãn chốt | Model gắn | Vì sao sai |
|---|---|---|---|
| T00399 | `hoi_sau` | `tu_hoi` | Thiếu ngữ cảnh: tin trước nói về "task/role/context", tin này mở đầu "thế…" hỏi tiếp cùng mạch pipeline. Prompt v1 chỉ nhìn câu hiện tại nên coi là câu hỏi mới. |
| T01432 | `neu_y_rieng` | `dap_ngan` | Định nghĩa mơ hồ: câu là reply ngắn nên model mặc định "đáp ngắn", bỏ qua vế "nếu… thì…" có lý do và điều kiện → phải là `neu_y_rieng`. |
| T00852 | `tu_hoi` | `bam_nut` | Luật "chép lời gợi ý = bấm nút" bị áp quá tay: người học lặp lại câu hỏi cũ nhưng đây là tin tự hỏi lại, không phải câu app tự điền. |

## Phân bố nhãn trên mẫu 300 tin (`labels.csv`, prompt v1)

| Nhãn A | Số tin | % | Mức |
|---|---:|---:|---|
| `tu_hoi` | 90 | 30,0% | 2 · chủ động |
| `bam_nut` | 77 | 25,7% | 1 · bị động |
| `hoi_sau` | 44 | 14,7% | 3 · đào sâu |
| `coc_loc` | 31 | 10,3% | 0 · không về bài |
| `ngoai_bai` | 28 | 9,3% | 0 · không về bài |
| `dap_ngan` | 16 | 5,3% | 1 · bị động |
| `neu_y_rieng` | 14 | 4,7% | 4 · kiến tạo |

**Ba nhận xét:**
1. Chỉ **19,4%** tin ở mức đào sâu/kiến tạo (`hoi_sau` + `neu_y_rieng`, 58/300); **41%** tin vẫn ở mức bị động hoặc ngoài bài (`bam_nut` + `dap_ngan` + `coc_loc` + `ngoai_bai`).
2. `bam_nut` chiếm **25,7%**: nếu đếm "dùng AI" mà gộp tin bấm nút thì con số bị phồng ~1/4. Vì vậy thẻ "dùng trợ giảng AI" ở dashboard dùng **tin tự viết**, không tính `bam_nut` và `coc_loc`.
3. Đây là phân bố **theo tin**, không phải theo người — Chặng 4 sẽ xếp người bằng số đếm hành vi rồi đọc sâu 4 pro user để xem "nhiều tin" có đồng nghĩa "sâu" không.
