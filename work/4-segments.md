# Chặng 4 · Phân nhóm, pro user, trả lời sếp

> Data xuất 30/11/2026, đã bỏ 26 tài khoản nội bộ (`dev`, `labcoach-k3`) như Chặng 2. **Người hoạt động = 683** (union `02/04/05/06/07/08`). Tin tự viết = tin **không** do nút sinh ra (bỏ tiền tố "giải thích giúp mình đoạn này…" và câu đúng nguyên văn "Vì sao mình chọn sai câu này?").

## Định nghĩa nhóm

Chia theo **3 trục số đếm hành vi**: độ đều đặn (số ngày có hoạt động), mức chủ động với AI (số tin **tự viết** + số lần trả lời/gọi bạn học AI), và mức dùng Sổ hiểu bài (số ý đã viết).

| Nhóm | Định nghĩa (tính được) | Số người | % trên 683 người hoạt động |
|---|---|---:|---:|
| **Ghé qua** | Chỉ có hoạt động trong **1 ngày lịch** (`active_days < 2`) | 265 | 38,8% |
| **Học đều** | `active_days ≥ 2` **và** không đạt ngưỡng chủ động: tin tự viết `< 5` **và** chưa viết ý Sổ nào | 323 | 47,3% |
| **Học chủ động (pro)** | `active_days ≥ 2` **và** (`own_chat ≥ 5` **hoặc** `nb_wrote ≥ 1`) | 95 | 13,9% |

**Vì sao đặt ngưỡng này:**
- `active_days` đếm **ngày lịch khác nhau có bất kỳ dấu vết** (app/video/chat/bạn học/Sổ), không đếm số phiên — sát nhịp "quay lại theo buổi học" của Chặng 1 hơn là số lần mở app.
- Ngưỡng `own_chat ≥ 5` nằm đúng chỗ phân bố có khoảng trống: 415 người có 0 tin, rồi 69/46/28/18 người có 1–4 tin; trong **268 người có chat**, trung vị là **3 tin**, P75 ≈ **7 tin** → chọn 5 là ngưỡng "hỏi đều", không phải chỉ hỏi thử 1–2 lần.
- **Cố ý không dùng `vids_done` để chia nhóm** → để cột "video" còn dùng được như biến kiểm chứng độc lập ở bảng dưới (tránh vòng lặp: chia bằng chỉ số rồi kết luận nhóm đó cao ở chính chỉ số đó).
- `nb_wrote ≥ 1` đủ để vào pro vì Sổ hiểu bài là hành vi kiến tạo (tự diễn đạt lại + nhờ nhận xét), kể cả khi người đó ít chat.

**Ví dụ chống nhầm (đã kiểm):** `HV6B8552` có **22 tin tự viết** nhưng chỉ hoạt động **1 ngày** → xếp **Ghé qua**, không phải pro. Ngược lại `HV54D5F1` xem xong **86 video** nhưng **0 tin chat, 0 ý Sổ** → **Học đều**. Nhờ vậy nhóm "nhiều" không chỉ là "bấm nút nhiều" hay "để video chạy".

**Đã kiểm nhóm pro không lẫn tài khoản test/UAT/nội bộ:** sau khi bỏ 26 tài khoản `dev` + `labcoach-k3`, cả 95 người pro đều thuộc các lớp thật (`AI20K Level 3-4`), **0 người** trong `dev`/`labcoach-k3`/`(không ghi)`. 4 pro user chọn đọc sâu cũng đều là `AI20K Level 3-4`. Đã kiểm `HV3A97C8` (tài khoản `dev` từng lọt top 4 toàn hệ nếu không lọc) **không** nằm trong nhóm pro.

## So sánh ba tính năng giữa các nhóm

| Nhóm | Video (số video xem hết / người · % người xong ≥1) | Trợ giảng AI (tin tự viết / người · % người có ≥1 · % trả lời/gọi bạn học ≥1) | Sổ hiểu bài (% người viết ≥1 ý · % người mở tab) |
|---|---|---|---|
| Ghé qua (265) | **0,08** video · **3,8%** | **1,52** tin · 39,6% · 12,8% | 1,5% · 5,7% |
| Học đều (323) | **3,94** video · **38,1%** | **0,44** tin · 22,0% · 4,3% | 0,0% · 18,3% |
| Pro (95) | **7,77** video · **67,4%** | **10,61** tin · 96,8% · 44,2% | 24,2% · 43,2% |

*Đọc bảng:* cột **video hoàn thành** và **% trả lời/gọi bạn học** là hai biến **không** dùng để chia nhóm — nên đây là so sánh hợp lệ. Pro xem xong nhiều hơn Học đều **gấp đôi** (67,4% vs 38,1% người xong ≥1 video) và trả lời/gọi bạn học AI cao gấp **10 lần** (44,2% vs 4,3%). Nhưng pro vẫn chỉ là **13,9%** người hoạt động: phần lớn người học ở giữa (Học đều) gần như **không đụng AI** (0,44 tin/người) dù có xem video.

*Một chỗ trông ngược cần nói rõ:* % người có chat của **Ghé qua (39,6%)** lại cao hơn **Học đều (22,0%)** — vì Ghé qua gồm cả người vào **đúng một ngày nhưng chat rất nhiều** (ví dụ `HV6B8552`, 22 tin/1 ngày). Điều này nhắc rằng "quay lại" và "chat" là **hai trục khác nhau**; nhóm Học đều đúng nghĩa là người **quay lại xem video nhưng im lặng**, không phải người ít dùng AI hơn Ghé qua.

## Chân dung 4 pro user (mỗi người đọc 2)

Chọn 4 người theo 4 kiểu pro khác nhau để thấy "chủ động" không đồng nghĩa "sâu". Người 1 đọc `HVFE6ABE` + `HV29842F`; Người 2 đọc `HV2CCF09` + `HV40DBB4`.

| Mã | Học lúc nào, bao lâu một lần | Hỏi gì, ở đâu | Nhãn A của các tin (số tin mỗi mức) | Sâu thật hay chỉ nhắn nhiều | Dùng AI để hiểu hay để lấy đáp án | Chấm 5 câu trả lời của AI | Người đọc |
|---|---|---|---|---|---|---|---|
| `HVFE6ABE` | 15 ngày lịch, trải các ngày học d1–d12; chủ yếu **buổi tối/đêm** (22:39, 23:00); nhiều phiên ngắn | Hỏi khái niệm nền (temperature, RAG, agent card, RLHF) ở **mọi ngày**; hay bôi đen slide để hỏi | 51 tin: **bam_nut 28**, tu_hoi 14, hoi_sau 5, neu_y_rieng 3, dap_ngan 1 | **Sâu thật nhưng nửa "chủ động" là nút bấm.** 23 tin tự viết, trong đó 8 tin đào sâu/kiến tạo; điểm sâu lớn nhất nằm ở **Sổ**: 19 ý, nhờ nhận xét 29 lần, nghe lại 10 lần | **Để hiểu**: viết lại Sổ rồi sửa theo nhận xét; chat chủ yếu tra khái niệm, ít phản biện | T00904 đúng (từ chối khéo phần ngoài bài); T01415 đúng, rõ; T01416 **từ chối nhầm** (overlap/chunking là nội dung RAG); T01425 **từ chối nhầm** (query expansion thuộc bài); T01877 **sai/lạc đề** (hỏi AI-ML-LLM, trả lời về sampling) | Người 1 |
| `HV2CCF09` | 5 ngày lịch, trải các ngày học d3, d5, d6, d8; **buổi sáng** (09:30–10:26) và **buổi tối** (22:54–23:24) | Tranh luận về agent/workflow, eval & niềm tin, idempotency — **ngay tại chỗ đang học** | 38 tin: **neu_y_rieng 18**, dap_ngan 18, hoi_sau 1, tu_hoi 1; **bam_nut 0** | **Sâu thật trong chat:** 47% tin là nêu ý có lý do/phản biện; nhưng **0 ý Sổ** nên không lưu lại gì | **Để hiểu/bàn**: đối thoại qua lại, chỉnh lại bạn học AI, tự rút cơ chế (idempotency, agent vs code) | T00978 đúng (nhắc memory ngắn hạn); T00983 đúng, rõ; T01428 **đúng, chỉnh lệch**; T01441 đúng; T01417 là câu hỏi ngược của bạn học AI (không phải Snoop) | Người 2 |
| `HV40DBB4` | 10 ngày lịch, trải các ngày học d1, d2, d4–d9, d13; hay **đêm muộn** (23:06, 00:17) và trưa | Hỏi **liên tiếp định nghĩa** (temperature, RLHF, CoT, MCP, DSPy…) theo từng mốc video | 25 tin: **tu_hoi 23**, bam_nut 2; **neu_y_rieng 0, hoi_sau 0** | **Chủ động nhưng KHÔNG sâu:** hỏi rất nhiều nhưng chưa lần nào nêu ý riêng hay hỏi vặn lại → "hỏi để lấy định nghĩa" | **Để lấy đáp án/định nghĩa**, chưa dùng để hiểu sâu | T01233 đúng; T01237 **từ chối nhầm** (RLHF là bài day1); T01238 đúng, rõ; T01254 **từ chối nhầm** (data cascade là bài day6); T01543 **từ chối nhầm** (framework là nội dung bài) | Người 2 |
| `HV29842F` | 6 ngày lịch, trải các ngày học d1, d2, d4–d8, d11; chia đều sáng/chiều/tối | Gần như **không chat**; học bằng cách **viết Sổ** qua nhiều module (d2, d5) | 1 tin: **tu_hoi 1** | **Sâu qua Sổ, không qua chat:** 14 ý, nhờ nhận xét 18 lần, nghe lại 3 lần — viết lại sau khi bị chỉnh | **Để hiểu**: tự diễn đạt lại và sửa theo nhận xét của Snoop | T01905 đúng, rõ, đủ ba loại lỗi | Người 1 |

## So với số đông

- Trên **mẫu 300 tin** (Chặng 3), chỉ **19,4%** tin ở mức đào sâu/kiến tạo (`hoi_sau` + `neu_y_rieng` = 58/300), còn **25,7%** là `bam_nut`. Trong 4 pro user: `HV2CCF09` đạt **47%** `neu_y_rieng` (vượt xa số đông), `HVFE6ABE` đạt 8 tin sâu/23 tin tự viết nhưng **55% tổng tin là bấm nút**, còn `HV40DBB4` và `HV29842F` **0%** tin kiến tạo trong chat.
- Nghĩa là **"chủ động" chỉ là điều kiện cần**: 2/4 pro user nhiều hành vi nhưng không đi sâu trong chat. Pro thật sự hiểu bài ở đây chia hai kiểu: **bàn luận sâu** (`HV2CCF09`) hoặc **viết Sổ rồi sửa** (`HVFE6ABE`, `HV29842F`).
- Điều pro làm mà nhóm khác không làm: **quay lại cùng một nội dung để sửa** — Sổ được nhờ nhận xét nhiều lần (29 và 18 lượt), trong khi nhóm Học đều gần như không viết (0%). Đây là hành vi có thể **dạy** cho nhóm giữa bằng thiết kế (nhắc viết lại sau nhận xét).

## Insight (mỗi insight có ít nhất 2 mã tin từ 2 người khác nhau)

1. **Số tin nhiều không nói lên độ sâu; sâu đến từ vòng đối thoại hoặc vòng viết–sửa.** `HV2CCF09` phản biện có lý do (`T01428`, `T01441`) trong khi `HV40DBB4` hỏi 23 định nghĩa (`T01238`, `T01405`) mà không nêu ý riêng nào. Cùng là "pro", một người kiến tạo, một người chỉ tra cứu.
2. **Snoop từ chối nhầm những khái niệm NẰM TRONG bài, và có lúc trả lời lạc câu hỏi.** `HVFE6ABE` hỏi RLHF nhận câu "ngoài bài giảng" (`T01488`) dù chính câu trả lời lại dẫn "Phần 3, mốc 00:27"; `HV40DBB4` hỏi RLHF cũng bị trả "ngoài bài giảng" (`T01237`) và data cascade bị từ chối nhầm (`T01254`). Ngược lại `T01877` (`HVFE6ABE`) hỏi về AI/ML/LLM nhưng bị trả lời về sampling — sai chủ đề.

**Đề xuất cho sản phẩm:** (1) **Sửa phạm vi trả lời của Snoop**: nạp đúng mục lục/khái niệm của từng bài để không từ chối nhầm (RLHF, data cascade, chunking, framework đều là nội dung bài) — lỗi này lặp ở **≥2 người** và làm mất đúng lúc người học đang đào sâu. (2) **Biến Sổ hiểu bài thành bước mặc định sau video**: gợi ý 1 ý + nhận xét + nút "viết lại theo nhận xét", vì 2 trong 3 người sâu nhất đều đi qua vòng viết–sửa chứ không qua chat nhiều.

**Sự kiện còn thiếu:** Log **không có** sự kiện đo **thời gian thực sự nhìn màn hình** (tab đang hiển thị hay chạy ngầm) và **không có** sự kiện "người học đã đọc nhận xét Sổ rồi sửa". Vì vậy không phân biệt được "xem hết video" là học thật hay chỉ để tab chạy, và "nhờ nhận xét nhiều lần" là do đã đọc rồi viết lại hay chỉ bấm lại — đúng hai điều cần để chắc rằng pro user **hiểu** chứ không chỉ **làm nhiều**.

## Trả lời sếp (Bước 3)

**Câu hỏi:** Sản phẩm có đang giúp người học hiểu bài trước buổi lớp không, và tính năng AI có đáng đầu tư tiếp không?

**Kết luận (Có / Không / Chưa đủ chứng cứ):** **Có — nhưng mỏng.** Sản phẩm giúp hiểu bài thật với một nhóm nhỏ (~1/6 người hoạt động); **AI đáng đầu tư tiếp**, nhưng thiết kế hiện tại để số đông dừng ở tra cứu/bấm nút, chưa kéo được họ tới mức hiểu sâu.

| Con số chứng minh | Định nghĩa | Mẫu số |
|---|---|---|
| **16,4%** | **North Star**: % người hoạt động có **≥1 video xem phủ ≥90%** (khử trùng đoạn) **và ≥1 hành động làm rõ** (tin AI tự viết hoặc 1 ý Sổ) | 112 / **683 người hoạt động** (đã bỏ 26 tài khoản nội bộ) |
| **33,3%** | % người **đã mở video** mà **hoàn thành ít nhất 1 video** (hợp đoạn ≥90% độ dài) | 197 / **591 người mở video** |
| **19,4%** | % tin chat ở **mức đào sâu/kiến tạo** (`hoi_sau` + `neu_y_rieng`) | 58 / **300 tin mẫu ngẫu nhiên** sau lọc (Chặng 3) |

**Một đề xuất cho đội sản phẩm:** **Sửa phạm vi trả lời của Snoop và biến Sổ hiểu bài thành bước mặc định sau mỗi video** (1 ý viết lại + nhận xét + viết lại). Lý do có số: 2/3 người sâu nhất đi qua Sổ (19 và 14 ý, nhờ nhận xét 29 và 18 lần), còn chat đơn thuần chỉ có 19,4% tin chạm mức sâu; đồng thời Snoop đang từ chối nhầm khái niệm trong bài ở ≥2 người (`T01488`, `T01237`, `T01254`) — sửa được lỗi này thì đúng lúc người học đang đào sâu sẽ không bị chặn.

**Một điều tracking còn thiếu:** Chưa có sự kiện đo **thời gian tập trung thực** (tab/màn hình đang hiển thị) và **việc đọc lại nhận xét Sổ**. Thiếu hai thứ này thì "xem hết video" và "nhờ nhận xét nhiều lần" vẫn có thể bị phồng bởi để tab chạy hoặc bấm lại, nên chưa dám khẳng định chắc chắn nhóm pro **hiểu** chứ không chỉ **làm nhiều**.
