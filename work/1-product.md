# Chặng 1 — Hiểu sản phẩm

> Ghi chú phiên dùng thử: tài khoản của mình, app hiện tại ngày 03/12/2026. Module đã xem:
> **"01 · AI là gì, vì sao giờ mới bùng nổ"** (thanh phát hiện `3:50`, đang ở slide 2/39 và 4/39).
> Ảnh gốc nằm ở `work/img/`; vùng tên tài khoản góc phải đã được làm mờ để repo Public không lộ danh tính.

## Bản đồ dấu vết (Bước 1)

| Bước mình vừa làm | File và sự kiện | Cột quan trọng | Dấu vết này nói được gì, không nói được gì |
|---|---|---|---|
| Đăng nhập, mở app, vào Lớp học AI | `02_app_sessions.csv` — `logged_in`, `session_started`, `view_opened` | `thoi_diem_vn`, `thiet_bi`, `man_hinh=classroom` | Nói: ai vào, lúc nào, thiết bị gì, mở màn nào. **Không** nói: có học thật hay chỉ mở tab rồi để đó. |
| Mở video bài giảng | `04_video_events.csv` — `video_opened` | `video`, `ngay_hoc`, `mo_tu_giay` | Nói: đã mở video nào, từ giây nào (xem tiếp chỗ cũ thì `mo_tu_giay > 0`). **Không** nói: đã xem được bao nhiêu hay có hiểu. Cùng một video có thể bị mở nhiều lần → đếm `video_opened` là đếm lượt mở, không phải lượt xem. |
| Xem / dừng / chuyển tab | `04_video_events.csv` — `video_segments_flushed` | `cac_doan_da_xem`, `ly_do_ghi`, `so_lan_dung`, `so_lan_chuyen_tab`, `toc_do_phat` | Nói: **đoạn nào thật sự phát**, dừng vì pause/hidden/unmount/ended, có chuyển tab, tốc độ phát. **Không** nói: người hay máy đang xem — để tab chạy vẫn sinh đoạn; đoạn xem lại bị ghi lặp nên cộng thẳng sẽ vượt 100%. |
| Trả lời câu hỏi bật lên giữa video | **Không thấy dấu vết trực tiếp** | — | Mình chọn đáp án trên player nhưng không file nào ghi "đã chọn A/B/C". Gần nhất chỉ là `05_tutor_chat.csv` khi câu hỏi/nút sinh ra một tin chat. Đây là **khoảng trống dữ liệu**, không phải bằng chứng là mình không làm. |
| Hỏi trợ giảng Snoop | `05_tutor_chat.csv` — `kieu=question` | `cau_hoc_vien_viet`, `agent_duoc_goi`, `agent_tra_loi`, `vi_tri_trong_video_giay`, `cau_ai_tra_loi`, `do_tre_ms` | Nói: hỏi gì, ở giây nào của bài, AI nào trả lời, trả lời mất bao lâu. **Không** nói: câu trả lời có giúp hiểu không (AI trả lời dài ≠ người học hiểu). |
| Trả lời / `@` gọi một bạn học AI | `06_ai_classmate_messages.csv` (`agent`, `loi_ai_ma`, `vi_tri_trong_video_giay`) + `05` — `kieu=reply`/`mention`, `dang_tra_loi_loi_ai_ma` | `loi_ai_ma`, `dang_tra_loi_loi_ai_ma`, `cau_hoc_vien_viet` | Nói: lời AI nào đã hiện, ai trả lời ai. **Không** nói: trả lời để hiểu hay trả lời cho có; và cùng `loi_ai_ma` hiện lại khi xem lại đoạn → đếm "tương tác" dễ trùng. |
| Bôi đen chữ trên slide rồi bấm hỏi | `05_tutor_chat.csv` — câu tự điền dạng "giải thích giúp mình đoạn này trong bài giảng: …" | `cau_hoc_vien_viet` | Nói: nội dung được hỏi. **Không** có cột đánh dấu "tin do nút sinh ra", nên phải **suy từ mẫu câu** → nếu người học tự gõ y hệt thì nhầm. Đây là ngã rẽ tách `bam_nut` ở Chặng 3. |
| Viết Sổ hiểu bài + nhờ Snoop nhận xét | `07_notebook_entries.csv` (`hoc_vien_viet`, `snoop_nhan_xet`, `so_lan_nho_nhan_xet`) + `08_notebook_events.csv` (`so_hieu_bai_opened`, `so_hieu_bai_reviewed`, `so_hieu_bai_closed`, `so_hieu_bai_nghe_lai`) | `y_chinh`, `che_do`, `so_lan_nho_nhan_xet`, `so_giay` | Nói: có viết ý gì, được nhận xét, nhờ mấy lần, mở tab bao lâu. **Không** nói: hiểu thật hay chép lại nguyên văn bài. |

**Ba chỗ dấu vết có thể nói sai** (để bảo vệ, không phải để bỏ qua):
1. `video_opened` nhiều ≠ xem nhiều — mở rồi thoát vẫn ghi; mở lại cùng video cũng ghi thêm.
2. `so_hieu_bai_opened` (app hiện tại hiển thị "0/3", "1/3") chỉ là mở tab; phải có `07.hoc_vien_viet` mới là *viết*.
3. `06` lặp `loi_ai_ma` mỗi lần xem lại đoạn → "số lần tương tác với bạn học AI" bị phồng nếu đếm dòng.

## Ảnh câu hỏi Snoop và câu trả lời (bước 1.3)

**Ảnh 1 — mình hỏi Snoop:** `./img/snoop-qa-user-asks.png`

![Hỏi Snoop "Vì sao AI bùng nổ bây giờ"](./img/snoop-qa-user-asks.png)

**Ảnh 2 — bạn học AI (Ducky/Naveen) lên tiếng, mình trả lời, Snoop xác nhận:**

![Ducky hỏi, mình trả lời](./img/ducky-asks-user-replies.jpg)
![Naveen hỏi, Snoop trả lời](./img/naveen-asks-snoop-answers.png)
![Naveen xác nhận câu trả lời của mình](./img/naveen-reply-confirmed.png)

**Ảnh 3 — mở tab Sổ hiểu bài (1/3 ý) sau khi viết:**

![Sổ hiểu bài 1/3](./img/slide-ba-nhom-viec-notebook.jpg)

**Nhận xét:** Câu Snoop trả lời cho "Vì sao AI bùng nổ bây giờ" **có giúp mình hiểu**, vì nó gói đúng 3 nguyên nhân (dữ liệu lớn, kiến trúc mạng sâu/Transformer-attention, GPU) và chỉ ra chỗ dễ hiểu sai ("AI chạm trần" thường không phải vì ý tưởng sai mà vì thiếu dữ liệu/sức tính toán) — đúng cái mình đang lấn cấn. Tuy vậy câu trả lời **gắn nút "Phần 1 · 04:46"**… là các mốc *khác* video đang xem, nên mình phải tự đối chiếu lại bài. Với lượt trả lời bạn học AI, Snoop xác nhận "bạn phân biệt đúng hai khái niệm" nhưng không kiểm xem mình *suy ra* đúng hay chỉ nhắc lại lời trong slide → **AI xác nhận chưa chắc là mình hiểu**.

## Core Action Card (Bước 2)

**Core job của người học:** *hiểu trước nội dung buổi học để vào lớp không bị lạc* — việc này có sẵn kể cả khi không có Preclass (tự đọc slide/đọc trước), Preclass chỉ làm nó nhanh và bớt phụ thuộc hơn.

| | Core action (ai · làm gì · với cái gì · thế nào là xong) | Core value event | Vì sao không phải chỉ là thao tác |
|---|---|---|---|
| **Cả Preclass** | Người học · xem trọn cụm video của **một ngày học** và dừng lại ở chỗ vướng để làm rõ (hỏi Snoop / trả lời bạn học AI / viết sổ) · xong khi phủ gần hết cụm video **và** có ít nhất một lượt làm rõ | Một "ngày học đã hoàn thành": tổng đoạn phủ / tổng độ dài cụm video ≥ ngưỡng **và** có ≥1 tin `05` hoặc ≥1 entry `07` trong cùng ngày học | "Mở app"/"mở video" là output của sản phẩm: mở rồi bỏ, hoặc để tab chạy vẫn sinh dấu vết mà không có giá trị nào tới tay người học. |
| **Xem video** | Người học · xem một video từ đầu tới cuối · xong khi các đoạn **đã phát, gộp trùng** phủ ≥ ngưỡng (vd 90%) độ dài video | `video_ended` **và** độ phủ gộp-trùng ≥ ngưỡng (không dùng `video_opened`) | `video_opened` chỉ là "đã mở"; người học có thể mở rồi chuyển tab, hoặc xem lại một đoạn ngắn. Giá trị là **đã đi qua nội dung**, không phải đã bấm nút play. |
| **Trợ giảng AI** | Người học · hỏi AI đúng chỗ vướng và **nối tiếp** câu trả lời cho tới khi hiểu (hỏi lại vì sao / xin ví dụ / nêu ý mình) · xong khi có một lượt hội thoại ≥2 bước nối tiếp quanh cùng ý | Một lượt `tu_hoi`/`hoi_sau`/`neu_y_rieng` nối tiếp trong cùng hội thoại (không phải chỉ 1 tin) — gần nhất với "hiểu" mà log ghi được | "AI đã trả lời" là output. Người học hỏi 20 câu ngắn rồi bỏ cũng chưa chắc hiểu; giá trị nằm ở việc **dùng câu trả lời để đi tiếp**. |
| **Sổ hiểu bài** | Người học · viết lại ý chính **bằng lời mình** rồi nhờ Snoop nhận xét và sửa · xong khi có một bản viết + nhận xét, tốt hơn là viết lại sau nhận xét | `07` có `hoc_vien_viet` + `snoop_nhan_xet`; mạnh hơn khi `so_lan_nho_nhan_xet ≥ 2` hoặc có `08.so_hieu_bai_reviewed` lặp lại | Mở tab sổ (`so_hieu_bai_opened`) chỉ là thao tác giao diện. Giá trị là **tự diễn đạt lại** và **sửa theo nhận xét** — đúng định nghĩa "kiến tạo" (ICAP) chứ không phải bị động. |

## Kết luận nhịp (Bước 3)

> Với người học Preclass, core action (xem trọn cụm video của một ngày học + làm rõ chỗ vướng) thường xảy ra **theo từng đợt gắn với một ngày học**, dồn vào **buổi sáng 06–11h** (và một đỉnh 14–17h, cùng đuôi tối 18–23h), **vì** mỗi ngày học chỉ có một cụm video và người học mở đúng cụm đó trong khoảng 1 ngày lịch, các ngày học nối tiếp nhau theo lịch lớp. Vì vậy nhịp đo hợp là **theo buổi học / ngày học**, không phải **DAU theo ngày lịch**.

**Quan sát từ data:**

- `02_app_sessions.csv`: 5.560 dòng, chỉ **611 tài khoản** có hoạt động; mỗi người có hoạt động **trung vị 2 ngày** (trung bình 3,4). Phiên dồn vào các đợt: 09/11 (553 dòng), 27/11 (465), 10/11 (458), 12/11 (325)… chứ không rải đều. Giờ: **06–11h = 1.903 phiên** (nhiều nhất), 14–17h = 1.509, 18–23h = 1.485.
- `04_video_events.csv`: nội dung mỗi `ngay_hoc` được mở chủ yếu trong **một ngày lịch**, và các ngày học nối tiếp: day1 & day2 → 09/11; day3 → 11/11; day5 → 12/11; day6 → 13/11; day7 → 14/11; day8 → 16/11; day9 → 17/11… (day10 → 18/11, day11 → 19/11). Trong 594 người mở ≥1 video, **trung vị 3 ngày học/người**, 155 người chỉ mở 1 ngày học.

→ Nhịp thật **khớp** với giả thuyết "học theo buổi": người học không vào app mỗi ngày, họ vào đúng đợt có bài mới. Vì thế một người chỉ vào 1–2 lần/tuần nhưng đúng cụm video của ngày học là **người dùng tốt**, không phải người dùng kém theo thước DAU.

## Phát hiện: data cũ hơn app đang dùng

- App hiện tại có **câu hỏi bật lên giữa video** (mình đã trả lời) và **Sổ hiểu bài** hiển thị "0/3 → 1/3"; data xuất **30/11** nên thao tác của mình hôm nay **không có** trong data.
- Video mình xem dài `3:50` (230 giây). Trong `03_videos.csv`, video gần nhất của day1 là `d01-v02-history` = **233 giây**; không video nào đúng 230 giây → **bản video trong data là phiên bản cũ hơn** bản đang chạy. Khi nối `04/05` với `03` phải chấp nhận lệch độ dài này.
- 1.429 / 2.115 tài khoản **không có dấu vết nào** → mẫu số "tổng tài khoản" sẽ kéo mọi tỷ lệ xuống; đây là quyết định mẫu số ở Chặng 2 (N2).
