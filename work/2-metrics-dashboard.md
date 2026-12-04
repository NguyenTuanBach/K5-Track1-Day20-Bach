# Chặng 2 — Đo và dựng dashboard

> Data xuất 30/11/2026. Mọi số dưới đây tính trên **2089 tài khoản lớp** sau khi bỏ tài khoản nội bộ (xem mục Lọc tài khoản), và **683 người có ít nhất một dấu vết học** (union `02/04/05/06/07/08`). Mã nguồn tính toán giữ trong `work/` của nhóm; file `data/` không bị sửa.

## Bộ metric (Bước 1)

| # | Metric | Định nghĩa | Tính từ file và cột nào | Output hay outcome | Vì sao chọn |
|---|---|---|---|---|---|
| 1 | **Activation rate** | % người có hoạt động đạt **một video phủ ≥90%** trong vòng **3 ngày** kể từ hoạt động đầu tiên | `04` (`video_opened`, `video_segments_flushed.cac_doan_da_xem`), `03.do_dai_giay`; mốc bắt đầu lấy từ ngày hoạt động đầu ở `02/04/05/06/07/08` | **Outcome** | Đo lần đầu người học thật sự đi qua trọn một nội dung, không phải chỉ đăng nhập/mở video |
| 2 | **Video completion (theo cặp)** | % cặp *(người × video)* có **hợp các đoạn đã phát ≥90%** độ dài video (đoạn xem lại chỉ tính 1 lần) | `04.cac_doan_da_xem` + `03.do_dai_giay` | **Outcome** | "Xem hết" phải khử trùng đoạn, không dùng `video_ended` trần |
| 3 | **% người mở video hoàn thành ≥1 video** | trong số người đã mở ≥1 video, bao nhiêu người có ít nhất 1 cặp đạt ≥90% | `04`, `03` | **Outcome** | Cho biết bao nhiêu người *thật sự* đi hết được một bài, không chỉ mở |
| 4 | **Retention theo ngày học (D1→D2)** | % người xem video ngày học 1 quay lại xem video ngày học 2 | `04` (`ngay_hoc`, `video_opened`) | **Outcome** | Đúng nhịp "theo buổi học" kết luận ở Chặng 1 |
| 5 | **Tần suất (engagement)** | % người hoạt động có **≥2 ngày lịch** có hoạt động | `02/04/05/07/08` (ngày của từng dòng) | Output (tần suất) | Đo mức quay lại nhiều ngày, không chỉ một lần |
| 6 | **Độ rộng tính năng** | % người hoạt động dùng **≥2 trong 3 tính năng** (video xong / tự viết tin AI / viết sổ) | tổng hợp từ `04`, `05` (bỏ tin nút), `07` | **Outcome** | Dùng nhiều tính năng = nhận giá trị qua nhiều đường |
| 7 | **AI adoption** | % người hoạt động có **≥1 tin tự viết** (bỏ tin do nút `bam_nut`) | `05.cau_hoc_vien_viet`, `kieu` | Output | Đo dùng AI thật, không tính tin app tự điền |
| 8 | **Sổ hiểu bài adoption** | % người hoạt động **từ 17/11** viết ≥1 ý (so với mở tab) | `07.hoc_vien_viet`, `08.so_hieu_bai_opened` | **Outcome** | Tính năng mới; phải tách "mở tab" khỏi "viết" |

**Số đo được (cleaned):**

| Metric | Tử số / Mẫu số | Kết quả |
|---|---|---|
| 1. Activation (3 ngày) | 157 / 683 | **23,0%** (7 ngày: 180/683 = 26,4%) |
| 2. Video completion (cặp) | 2.033 / 4.982 | **40,8%** |
| 3. Người mở video xong ≥1 | 197 / 591 | **33,3%** (394 người mở mà **chưa xong video nào**) |
| 4. Retention D1→D2 | 206 / 492 | **41,9%** (new-cohort: 205/484 = 42,4%) |
| 5. ≥2 ngày hoạt động | 418 / 683 | **61,2%** |
| 6. ≥2/3 tính năng | 121 / 683 | **17,7%** |
| 7. Có tin AI tự viết | 268 / 683 | **39,2%** (có tin bất kỳ: 297/683 = 43,5%) |
| 8. Viết Sổ từ 17/11 | 27 / 317 (mở tab: 115/317) | **8,5%** (mở tab: 36,3%) |

**Activation:** sự kiện bắt đầu = **hoạt động học đầu tiên** (video mở / phiên app / tin chat / sổ), **không** dùng `ngay_tao_tai_khoan` (tài khoản tạo hàng loạt 05/11 và 10/09). Sự kiện activation = **một video đạt phủ ≥90%**; khung = **3 ngày** kể từ mốc bắt đầu.

**Retention (đủ 6 thành phần):**
1. **Ai:** 492 người (đã bỏ `dev`, `labcoach-k3`) có mở video **ngày học 1**.
2. **Mốc bắt đầu:** lần đầu xem nội dung ngày học 1 (không phải ngày tạo tài khoản).
3. **Hành vi "quay lại":** mở ít nhất 1 video của **ngày học kế tiếp** (theo nhịp buổi học, không theo giờ).
4. **Nhịp:** theo **ngày học** (D1→D2, D1→D3…), vì mỗi ngày học là một cụm nội dung.
5. **Kỳ đo:** kỳ 1 = ngày học 2; kỳ 2 = ngày học 3; … (cộng dồn trên cùng cohort D1).
6. **Mẫu số:** **492** người của cohort D1, giữ cố định qua các kỳ.

Đường giữ chân cộng dồn của cohort D1: D2 **41,9%** → D3 **32,9%** → D5 **28,9%** → D8 **23,6%** → D10 **9,3%** → D15 **12,2%**; **75,2%** quay lại ít nhất một ngày học khác.

**North Star:** % người hoạt động có **≥1 video hoàn thành VÀ ≥1 lượt làm rõ** (tin AI tự viết hoặc entry Sổ) → **112/683 = 16,4%**.
**Chỉ báo sớm:** % người có ≥1 tin AI **tự viết** trong tuần đầu (268/683 = 39,2% trên toàn kỳ) — nhích trước North Star vì chat tự viết đi kèm xem xong cao hơn (xem giả thuyết 1).
**Chỉ số canh chừng:** **tỷ lệ tin do nút sinh ra** = 525/2079 = **25,3%** (nếu "dùng AI" tăng chỉ vì bấm nút thì không phải học sâu); và **59,2%** cặp mở video bị bỏ dở (<90%).

## Ba giả thuyết

1. **Người tự viết tin cho AI sẽ xem hết video nhiều hơn người không hỏi.** → Kiểm: trong người đã mở video, nhóm có tin tự viết hoàn thành ≥1 video **58,7% (111/189)** so với **21,4% (86/402)** nhóm không chat → **ĐÚNG (tương quan; chưa chứng minh nhân quả)**.
2. **Người viết Sổ hiểu bài quay lại đều hơn và xem xong nhiều hơn.** → nhóm viết sổ: **4,67** ngày hoạt động & **5,37** video xong/người; nhóm không viết: **3,13** ngày & **2,88** video → **ĐÚNG nhưng n nhỏ (27 người)**, chỉ là tương quan.
3. **Sổ hiểu bài (ra mắt 17/11) sẽ kéo nhiều người viết.** → chỉ **27/317 (8,5%)** người hoạt động từ 17/11 viết ≥1 ý, dù **36,3%** mở tab → **SAI một nửa**: người ta mở xem nhưng chưa viết; cần thêm thời gian/giảm ma sát để kết luận.

## Lọc tài khoản (Bước 2) — Ngã rẽ N1

Dựa vào `01_learners.nhom_lop` (không dựa vào tên dễ đoán):

| Nhóm | Số tài khoản | Hoạt động | Quyết định | Lý do |
|---|---|---|---|---|
| `dev` | 5 | 3 | **Bỏ** | Tài khoản nội bộ: 3 người đẻ ra 228 phiên, 1.278 sự kiện video, 134 tin chat. `HV3A97C8` lọt **top 4** toàn hệ (873 sự kiện) nếu không bỏ |
| `labcoach-k3` | 21 | 0 | **Bỏ** | Nhóm huấn luyện/coach, không có hành vi |
| `(không ghi)` | 53 | 7 | **Giữ** | 7 người hoạt động, 30 tin chat kiểu học viên thật ("hôm nay học gì bro"…); bỏ sẽ mất người thật |
| AI20K Level 3-4 / Level 2 / 2A / 2B / 3A / 3B | 2.036 | 676 | Giữ | Lớp thật (nhiều nhóm gần như không hoạt động — đúng bản chất "tài khoản có sẵn nhưng chưa dùng") |

**Số đổi bao nhiêu (drop `dev`+`labcoach-k3` vs giữ tất cả):** tài khoản lớp 2.089 (vs 2.115) · người hoạt động **683** (vs 686) · cặp mở video **4.982** (vs 5.063) · tỷ lệ xong cặp **40,8%** (vs 40,3%) · tin chat **2.079** (vs 2.213) · tin do nút **525** (vs 538). Ở mức tổng, bỏ 26 tài khoản chỉ lệch ~0,5 điểm, nhưng **đổi hẳn bảng "top người dùng"** — đó mới là lý do phải lọc.

## Năm ngã rẽ (Bước 3)

| # | Ngã rẽ | Phương án chọn | Số | Phương án bỏ | Số | Vì sao chọn |
|---|---|---|---|---|---|---|
| N1 | Lọc tài khoản | Bỏ `dev` + `labcoach-k3`, giữ `(không ghi)` | 2.089 / 683 active | Giữ tất cả | 2.115 / 686 active | Tài khoản nội bộ tạo hành vi không giống lớp; bảng top bị nhiễu. Bỏ thêm `(không ghi)` sẽ còn 676 active → mất 7 người thật, nên giữ |
| N2 | Ai là người hoạt động + khoảng thời gian | Union mọi file hành vi (`02/04/05/06/07/08`), toàn kỳ | **683** | Chỉ `02`; hoặc chỉ cửa sổ mọi file đều có (≥17/11) | 608; **317** | Người chỉ chat không có phiên app là thật: **75 người** chỉ có trong `05` mà không ở `02/04`. Cửa sổ ≥17/11 bỏ mất 2/3 người dùng trước đó nên chỉ dùng cho metric Sổ |
| N3 | Thế nào là "xem hết" | Mỗi **cặp người×video**, hợp đoạn đã phát (khử trùng) **≥90%** độ dài | **40,8%** cặp (2.033/4.982); **33,3%** người (197/591) | Event-level `video_ended`/`video_opened`; hoặc mỗi lần mở = 1 lượt | **23,0%** event (2.229/9.712); **22,2%** theo từng lần mở ≥90% (2.151/9.679) | Mở lại cùng video làm phồng mẫu số event; `video_ended` có **100/1.981** cặp phủ `<90%` vì người học tua tới gần cuối. Cặp + hợp đoạn là đơn vị đúng cho "đã xem hết". (Đếm theo người ra 33,3% — thấp hơn vì mỗi người có thể mở nhiều video) |
| N4 | Ai dùng Sổ hiểu bài | Phải **viết ≥1 ý** (`07`), mẫu số = người hoạt động **từ 17/11** | **8,5%** (27/317) | Mở tab (`08.so_hieu_bai_opened`), hoặc mẫu số toàn bộ active | **36,3%** (115/317) mở tab; **4,0%** (27/683) nếu chia toàn active | Mở tab ≠ viết. Mẫu số phải là người hoạt động sau ngày ra mắt, nếu không sẽ phạt oan tính năng mới |
| N5 | Thế nào là "quay lại" | Đếm **ngày lịch có hoạt động**, ≥2 ngày | **61,2%** (418/683) | Đếm **số phiên** `session_started`, ≥2 phiên | **48,5%** (331/683) | Một người mở app 1 lần rồi để tab cả tuần chỉ có 1 phiên nhưng hoạt động nhiều ngày; đếm ngày sát nhịp học hơn. (Lưu ý: nếu chọn "quay lại = xem ngày học kế tiếp" như retention thì D1→D2 chỉ 41,9%) |

## Kiểm tay 10 cặp người × video (Bước 4)

Chọn ngẫu nhiên (hạt giống 20) **10 cặp** có ≥2 dòng `video_segments_flushed`, đọc toàn bộ dấu vết trong `04_video_events.csv` (tự tính hợp đoạn không trùng) rồi so với kết quả luật (hợp đoạn ≥90%). **Khớp 10/10:**

| # | Cặp | Độ dài | Độ phủ (hợp đoạn) | Kết luận tay | Luật | Ghi chú đối chiếu |
|---|---|---:|---:|---|---|---|
| 1 | `HV702F6E × d03-r2-v02` | 182,4s | 1,000 | Xem hết | DONE | 5 dòng nối 0→182,4s (cộng thô 188,0s vì trùng 5,6s đầu), dòng cuối `ended` |
| 2 | `HV5A3449 × d07-r2-v06` | 228,7s | 1,000 | Xem hết | DONE | 3 dòng nối khít 0→112,2→169,5→228,7s, dòng cuối `ended` |
| 3 | `HV375E8A × d03-r2-v03` | 158,8s | 0,909 | Gần hết (thiếu ~7,4s đầu + ~7,1s cuối) | DONE | **Ca biên**: 90,9% sát ngưỡng 90% (`unmount`, không `ended`); nâng ngưỡng 95% sẽ thành NOT |
| 4 | `HVAB72D7 × d08-r1-v01` | 279,9s | 1,000 | Xem hết | DONE | Cộng thô 332,9s (>100%!) vì có 3 đoạn chồng lấn 113,9–187,4s + mở lại 0–3,3s; hợp đoạn = 279,9s |
| 5 | `HV5A3449 × d14-r1-v02` | 187,2s | 0,902 | Xem hết (sát ngưỡng) | DONE | 9 dòng `pause` nối liên tục 0→168,9s (`168,9/187,2 = 0,902`); không có `ended` |
| 6 | `HVC3CEF1 × d05-r2-v01` | 288,9s | 0,371 | Bỏ dở | NOT | Xem 0–107,1s rồi `pause`; 2 tiếng sau mở lại 0–3,4s rồi `unmount` (trùng 3,4s) |
| 7 | `HVE0EDA6 × d01-r1-v02` | 369,8s | 0,637 | Bỏ dở | NOT | Cộng thô 312,3s (84,5%), nhưng nhiều đoạn chồng lấn (70,4–235,6s) nên hợp lại chỉ 235,6s |
| 8 | `HVBD83B3 × d09-r2-v01` | 262,2s | 1,000 | Xem hết | DONE | 2 dòng nối 0→211,8→262,2s, dòng cuối `ended` |
| 9 | `HV54F4B8 × d01-r1-v04` | 122,5s | 1,000 | Xem hết | DONE | 5 dòng nối khít 0→122,5s, dòng cuối `ended` |
| 10 | `HV91EA4D × d04-r3-v02` | 188,3s | 0,966 | Xem hết | DONE | 2 dòng `pause` 0→181,9s (thiếu 6,4s cuối, không có `ended`, vẫn đạt ≥90%) |

## Đối chiếu với AI (Bước 4)

Đưa đúng 2 câu hỏi dưới đây cho ChatGPT (kèm `04_video_events.csv`, `03_videos.csv`, `05_tutor_chat.csv`), rồi **dán nguyên văn** câu trả lời. Số của nhóm để đối chiếu:

- **Q1 "Bao nhiêu % người học xem hết video?"** — Số của nhóm: **40,8%** cặp người×video (2.033/4.982); **33,3%** người mở video (197/591); nếu tính ngây thơ event-level `video_ended`/`video_opened` = **23,0%**.
- **Q2 "Bao nhiêu % người học dùng trợ giảng AI?"** — Số của nhóm: **39,2%** người hoạt động có ≥1 tin **tự viết** (268/683); **43,5%** nếu tính cả tin bấm nút (297/683).

**Câu trả lời AI (dán nguyên văn):**

```text
1. Kết quả
Người học xem hết video
36,03%
214 / 594 người
Người học dùng trợ giảng AI
50,34%
299 / 594 người

2. Cách tính
Chỉ số | Cách xác định | Kết quả
Tổng người học | 594 mã học viên duy nhất trong 04_video_events.csv | 594
Xem hết video | Có ít nhất một sự kiện video_ended | 214
Dùng trợ giảng AI | Có ít nhất một tin nhắn trong 05_tutor_chat.csv | 299

Công thức:
- Video Completion (theo người học): 214 / 594 × 100 = 36,03%
- AI Tutor Adoption: 299 / 594 × 100 = 50,34%

3. Lưu ý khi phân tích
- 36,03% nghĩa là người học có ít nhất một video ghi nhận sự kiện kết thúc (video_ended), không có nghĩa họ hoàn thành toàn bộ video trong khóa học.
- 50,34% bao gồm người học có ít nhất một tương tác với trợ giảng AI. Nếu chỉ tính người đặt câu hỏi (kieu = question), con số là 290/594 = 48,82%.
- Mẫu số 594 là số người học xuất hiện trong dữ liệu theo dõi video, chưa chắc là tổng số người đăng ký khóa học.

Nhận xét: Tỷ lệ sử dụng trợ giảng AI cao hơn tỷ lệ người học có ghi nhận xem hết ít nhất một video khoảng 14,31 điểm phần trăm.

Nếu đưa vào báo cáo Product Analytics, mình đề xuất sử dụng hai tên chỉ số:
1. Video Completion Reach: 36,03%.
2. AI Tutor Adoption Rate: 50,34%.
Điều này giúp phân biệt hành vi tiêu thụ nội dung (Content Consumption) và mức độ tiếp nhận tính năng (Feature Adoption).
```

**So theo 3 câu hỏi:**

**(a) Mẫu số — AI lẫn nhóm người:**
- Q1: AI lấy **594** người trong `04` **gốc**, chưa lọc → có **3 tài khoản `dev`** (`HV3A97C8`, `HV11B9E8`, `HVE51EB5`) lọt vào; nhóm lọc còn **591**. Bỏ 3 tài khoản này thì `video_ended` theo người là **212/591 = 35,9%**, sát số AI nhưng vẫn là luật ngây thơ.
- Q2: đây là lỗi nặng nhất — **tử số và mẫu số không cùng nhóm người**. Tử số **299** = *toàn bộ* người có chat trong `05`; mẫu số **594** = người có mặt trong `04`. Hai tập chỉ giao **220 người**; **79 người chat không hề có trong file video**. Vì vậy **50,34% là con số vô nghĩa**. Đúng ra phải là **220/594 = 37,0%** (chat trong nhóm xem video) hoặc **297/683 = 43,5%** (mọi người hoạt động). Chính AI cũng tự ghi "mẫu số 594 là người trong file video" mà vẫn đem chia cho số người chat toàn hệ.

**(b) Khử trùng & tách tin bấm nút — AI không làm:**
- Q1: "xem hết = có ≥1 `video_ended`" **không khử đoạn xem lại, không kiểm phủ ≥90%**. Nhóm đã kiểm: **100/1.981 cặp** có `video_ended` nhưng phủ `<90%` (người học tua tới gần cuối). Theo người, nhóm ra **197/591 = 33,3%** (cặp phủ ≥90%) — thấp hơn 36,03% của AI đúng vì AI đếm dư các ca `video_ended` chưa xem đủ.
- Q2: AI đếm **mọi tin**, gồm cả **tin bấm nút** (`bam_nut`, chiếm **525/2.079 = 25,3%**) và tin cộc lốc. "Dùng AI" thật (tin tự viết) của nhóm là **268/683 = 39,2%**; nếu tính cả tin bấm nút mới là 43,5%. AI **không tách** hai loại này.

**(c) Lọc tài khoản nội bộ — AI không lọc:** AI dùng 594 thay vì 591 (3 tài khoản `dev`) và 299 thay vì 297 người chat. Con số 36,03% của AI "tình cờ" gần 33,3% của nhóm nhưng vì hai lý do ngược nhau: AI **đếm dư** `video_ended` nhưng cũng **đếm dư** 3 người `dev`.

**Kết luận:** AI trả lời nhanh nhưng mắc đúng 2 lỗi mà lab cảnh báo — (1) **mẫu số không cùng nhóm người** (rõ nhất ở Q2: 50,34%), (2) **luật "xem hết" ngây thơ + không tách tin bấm nút + không lọc tài khoản nội bộ**. Theo tiêu chí *"tử số và mẫu số cùng nhóm người, cùng thời gian, và luật xem hết khử trùng"* thì **số của nhóm đúng hơn**: 33,3% người xong ≥1 video (197/591) và 39,2% dùng AI tự viết (268/683). Không dùng nhận xét "AI cao hơn video 14,31 điểm" của AI vì đó là sản phẩm của lỗi lẫn mẫu số.

## Dashboard (Bước 5)

**Ảnh dashboard:** `dashboard/dashboard.png` — **Nguồn:** `dashboard/dashboard.html` (bảng đã tổng hợp, không chứa chữ người học).

### A. Tổng quan (tối đa 6 thẻ)

| Thẻ | Con số | Định nghĩa | Mẫu số | Output/Outcome |
|---|---|---|---|---|
| North Star | **16,4%** | % người hoạt động có ≥1 video xong + ≥1 lượt làm rõ | 683 | Outcome |
| Activation | **23,0%** | % người hoạt động xong 1 video trong 3 ngày đầu | 683 | Outcome |
| Xem hết video | **33,3%** | % người đã mở video có ≥1 video phủ ≥90% | 591 | Outcome |
| Giữ chân D1→D2 | **41,9%** | % cohort ngày học 1 quay lại ngày học 2 | 492 | Outcome |
| Dùng AI tự viết | **39,2%** | % người hoạt động có ≥1 tin tự viết (bỏ tin nút) | 683 | Output |
| Viết Sổ hiểu bài | **8,5%** | % người hoạt động từ 17/11 viết ≥1 ý | 317 | Outcome |

### B. Theo tính năng (khớp `dashboard/dashboard.html`)

- **B1 · Video — bỏ dở ở đâu:** trên **2.945** cặp *(người × video)* có dữ liệu đoạn phát (trong **4.982** cặp đã mở; **2.037** cặp mở không có đoạn phát), tỷ lệ còn "phủ" tới mốc: 0%→**94,6%** (2.785), 10%→**85,2%** (2.509), 20%→82,0%, 50%→76,9%, 90%→72,4%, 100%→**67,1%** (1.976). Cú tụt mạnh nhất ở **0–10%** (−9,4 điểm %); tính trên toàn bộ 4.982 cặp mở thì **59,2%** bị bỏ dở `<90%`.
- **B2 · Trợ giảng AI — hỏi ở đâu:** **865** tin tự viết có vị trí giây (và **475** tin bấm nút có vị trí) theo từng khoảng 1 phút từ `0–1p` tới `8–9p` (giữ đủ cột `7–8p = 0`). Tin tự viết dồn mạnh ở **0–1 phút (297 tin = 34,3%)** rồi `2–4p` (165 + 154 = 319 tin); ngược lại tin bấm nút dồn ở `2–4p` (333/475). Tổng tin do bấm nút chiếm **25,3%** (525/2.079).
- **B3 · Sổ hiểu bài sau 17/11:** vẽ theo **số người học khác nhau (distinct)** mỗi ngày cho 3 chuỗi: người mở tab, người viết ≥1 ý, và người nhờ nhận xét lại (`lan_nho_nhan_xet ≥ 2`). Đỉnh `27/11` có **45 người** mở tab (tổng **148 lượt** mở), **9 người** viết và **7 người** nhờ sửa lại. Cả kỳ có **115 người** mở tab, **27 người** viết (103 ý) và **15 người** quay lại sửa sau nhận xét. *(Lưu ý: bản vẽ nháp ban đầu từng lấy nhầm số lượt mở 148 làm "số người" — đã sửa đúng đơn vị người trên `dashboard.html`.)*

### C. Phân nhóm người dùng

Chia 683 người hoạt động theo 3 trục số đếm hành vi (số ngày hoạt động · tin AI tự viết + trả lời bạn học · số ý Sổ). Chi tiết định nghĩa và chân dung ở `work/4-segments.md`.

| Nhóm | Định nghĩa | Số người | % |
|---|---|---:|---:|
| Ghé qua | hoạt động < 2 ngày lịch | 265 | 38,8% |
| Học đều | ≥2 ngày **và** <5 tin tự viết **và** 0 ý Sổ | 323 | 47,3% |
| Học chủ động (pro) | ≥2 ngày **và** (≥5 tin tự viết **hoặc** ≥1 ý Sổ) | 95 | 13,9% |

- **Video hoàn thành / người:** Ghé qua 0,08 · Học đều 3,94 · Pro 7,77 (biến **không** dùng để chia nhóm → so sánh hợp lệ).
- **% người xong ≥1 video:** 3,8% · 38,1% · 67,4%.
- **% người trả lời/gọi bạn học AI ≥1:** 12,8% · 4,3% · 44,2% (cũng không dùng để chia nhóm).
- **% người viết ≥1 ý Sổ:** 1,5% · 0,0% · 24,2%.
- *Chống nhầm:* `HV6B8552` có 22 tin nhưng chỉ 1 ngày → Ghé qua; `HV54D5F1` xem xong 86 video nhưng 0 tin / 0 ý → Học đều.

### Ba insight

| # | Điều thấy (có số) | Vì sao có thể như vậy | Nên làm gì / kiểm gì tiếp |
|---|---|---|---|
| 1 | Hai phần ba người mở video **không xong nổi một video** (394/591); cú rơi lớn nhất ở 10% đầu video và 59,2% cặp bỏ dở | Nội dung vào bài chậm / video còn dài, thiếu điểm dừng rõ; người học mở để "thử" rồi rời | Cắt video ngắn hơn hoặc thêm checkpoint ở 10%; đo lại completion theo cặp trước/sau |
| 2 | AI được "dùng" (39,2% tự viết) nhưng nông: chỉ **13,2%** người từng trả lời bạn học AI; **25,3%** tin do bấm nút; North Star chỉ **16,4%** | AI trả lời đủ nhanh để tra cứu, nhưng chưa tạo vòng "hỏi tiếp/ phản biện" nên ít người đi sâu | Thiết kế luồng hỏi nối tiếp + bạn học AI hỏi ngược có chấm; theo dõi `hoi_sau`/`neu_y_rieng` |
| 3 | Sổ hiểu bài: **36,3%** mở tab nhưng chỉ **8,5%** viết ý; giả thuyết "sổ kéo người viết" **sai một nửa** | Ma sát khi viết (phải tự diễn đạt) + thiếu nhắc đúng lúc sau video | Thử "1 ý/ngày" ngay sau khi xem xong, hoặc nút "nhờ Snoop gợi ý" trước khi viết; đo lại tỷ lệ viết/mở |

Giả thuyết Bước 1 được kiểm: **H1 đúng (tương quan mạnh)**, **H2 đúng nhưng n nhỏ**, **H3 sai một nửa** — chi tiết ở mục Ba giả thuyết.
