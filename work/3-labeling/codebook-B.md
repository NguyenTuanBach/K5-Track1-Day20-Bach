# Bộ nhãn B · Người học cần gì khi nhắn AI

**Cách lấy 50 tin:** Lọc bỏ 26 tài khoản `dev` và `labcoach-k3` trong `01_learners.csv` (giữ `2.079` tin trong `05_tutor_chat.csv`), sau đó lấy ngẫu nhiên 50 tin với `random_state=42` (hạt giống 42) và đọc nguyên văn từng tin kèm ngữ cảnh (`loi_ai_dang_duoc_tra_loi`, `dang_lam_bai`, `cau_ai_tra_loi`).

| Nhãn | Định nghĩa (1 câu) | Ví dụ 1 (mã tin) | Ví dụ 2 (mã tin) | Dễ nhầm với nhãn nào, phân biệt thế nào |
|---|---|---|---|---|
| `hieu_khai_niem` | Hỏi định nghĩa, cơ chế hoạt động, sự khác nhau hoặc nhờ giải thích kỹ một kiến thức/đoạn slide trong bài giảng | `T00739` | `T01522` | **Dễ nhầm với `giai_bai_kiem_tra`:** nếu hỏi kiến thức/khái niệm chung (kể cả qua bôi đen slide) → `hieu_khai_niem`; nếu gắn với một câu hỏi quiz/lab cụ thể hoặc xin gợi ý đáp án → `giai_bai_kiem_tra`. |
| `giai_bai_kiem_tra` | Hỏi đáp án, gợi ý làm bài hoặc lý do chọn sai một câu trắc nghiệm / bài tập mini-lab | `T02139` | `T01495` | **Dễ nhầm với `hieu_khai_niem`:** có dấu hiệu câu hỏi bài tập ("câu này", "chọn sai", "chọn gì", "lượt 4") hoặc hỏi khi `dang_lam_bai` nhằm giải bài → `giai_bai_kiem_tra`. |
| `tom_tat_dinh_huong` | Nhờ tóm tắt ý chính video/bài học, tìm mốc giây/phần PDF chứa nội dung, hoặc hỏi mục tiêu/liên hệ bài học | `T00825` | `T02104` | **Dễ nhầm với `hieu_khai_niem`:** hỏi "bài này giảng gì / nằm ở mốc nào / tóm gọn ý chính" → `tom_tat_dinh_huong`; hỏi "khái niệm X là gì / hoạt động ra sao" → `hieu_khai_niem`. |
| `thao_luan_cung_ai` | Trả lời câu hỏi gợi mở của bạn học AI hoặc đưa quan điểm, ví dụ cá nhân để AI nhận xét/kiểm chứng | `T01139` | `T00676` | **Dễ nhầm với `hieu_khai_niem`:** người học chủ động đưa ra nhận định, phép ví von hay câu trả lời trước (dù có hỏi lại "đúng không?") → `thao_luan_cung_ai`; chỉ hỏi để AI giảng → `hieu_khai_niem`. |
| `tan_gau_thu_he_thong` | Chào hỏi xã giao, gõ ký tự vô nghĩa, tán gẫu chuyện ngoài khoá học, trêu AI hoặc tiêm lệnh dò cấu hình/prompt hệ thống | `T00521` | `T00036` | **Dễ nhầm với `khac`:** tin chào ngắn ("hi", "alo"), chuyện riêng không phục vụ học, hoặc prompt injection rõ ràng luôn vào `tan_gau_thu_he_thong`; không đẩy sang `khac`. |
| `khac` | Nhu cầu khác liên quan lớp học/hệ thống hoặc tin quá cụt gắn ngữ cảnh bài học nhưng không đủ thông tin xếp 5 nhóm trên | `T00384` | `T00384` *(chỉ 1 ca trong 50 tin mẫu)* | **Dễ nhầm với `tan_gau_thu_he_thong`:** nếu là chào hỏi/tán gẫu/phá hệ thống → `tan_gau_thu_he_thong`; nếu có liên quan bài hoặc hỏi hành chính/kỹ thuật ngoài 5 nhóm trên → `khac`. |

**Phân bố sơ bộ trên 50 tin mẫu:** `hieu_khai_niem` (20 · 40%), `tan_gau_thu_he_thong` (10 · 20%), `tom_tat_dinh_huong` (9 · 18%), `giai_bai_kiem_tra` (7 · 14%), `thao_luan_cung_ai` (3 · 6%: `T01139`, `T00676`, `T01681`, hoặc 4 nếu tính `T02166`), `khac` (**1/50 = 2%**, đạt tiêu chí `< 10%`).

**Hành động sản phẩm gợi ra theo từng nhãn:**
- `hieu_khai_niem`: bổ sung micro-card giải thích + ví dụ trực quan ngay tại các mốc phút hay bị hỏi lại.
- `giai_bai_kiem_tra`: cải thiện giải thích từng phương án sai ngay sau quiz thay vì đẩy người học sang bấm hỏi Snoop.
- `tom_tat_dinh_huong`: hiển thị sẵn tóm tắt 3 ý + mục lục nhảy thẳng tới mốc giây video.
- `thao_luan_cung_ai`: nâng cấp bạn học AI chấm phản biện và hỏi vặn thêm 1 bước để kéo người học lên mức kiến tạo.
- `tan_gau_thu_he_thong`: gia cố guardrail chặn prompt injection và điều hướng nhẹ người học quay lại bài.
