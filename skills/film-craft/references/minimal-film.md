# Phim tối giản: làm động ảnh minimalism mà không phá khoảng trống

Dùng khi: phim hoặc montage dựng từ ảnh tối giản (một vật nhỏ, trời hay tường trơn chiếm phần lớn khung); Tuệ xin phim "lặng, thoáng, minimal"; cần chọn chuyển động i2v, độ dài shot, nối cảnh, âm cho loại ảnh này.
Không dùng khi: viết prompt ảnh tĩnh tối giản (repo `t1-visual-knowledge`, `system/15_MINIMALISM.md`); montage cần thấy động mạnh ngay giây đầu (`../../t1to9-film/references/case-montage-tien-hiep-77s.md`); lối kể máy tĩnh nói chung (`director-approaches.md` lối A, F).
Nhãn: xem `../SKILL.md`. Mọi câu prompt ở đây chưa thử.

## 1. Bản chất

- Khoảng trống là sự có mặt. Phim của Ozu điều khiển khoảng lặng và chỗ trống như những thành phần chủ động, theo tinh thần *mu* của mỹ học Thiền [sách: Schrader, *Transcendental Style in Film*, tr. 69].
- Mỗi shot là một tableau trọn: đã bắt đầu và đã khép trong chính nó, gánh hết nghĩa của mình, nên phải chọn đúng khoảnh khắc nặng nghĩa nhất [sách: *ROY ANDERSSON ANALYSIS*, tr. 61].
- Kết bằng tĩnh. Ozu khép phim bằng một cảnh tĩnh, chính là cái nhìn đã mở phim, nhưng giờ mang nghĩa khác: "núi lại là núi" [sách: Schrader, tr. 89].

Hệ quả cho phim từ ảnh tối giản [suy luận]: giá trị nằm ở **bố cục**, nên máy chuyển động là phá giá trị đó. Chuyển động phải đến từ **thế giới trong khung**, nhỏ, thật, và chỉ một thứ.

## 2. Bảng quyết định

[suy luận, đối chiếu với case tiên hiệp 2026-11-28]

| Thứ | Phim tối giản | Montage tiên hiệp (để so) |
|---|---|---|
| Máy | **Khoá.** Không trượt, không đẩy, không zoom | Một kiểu máy chậm, thấy động từ giây đầu |
| Chuyển động trong khung | Một thứ nhỏ có sẵn trong ảnh | Môi trường mạnh + hành động nhỏ |
| Độ dài shot | 2,5–5 s, không shot nào dưới 2 s | 1,25–5 s |
| Đoạn dùng của clip i2v | Đoạn đầu 2–4 s vẫn đúng; ít trôi vì ít thứ để trôi | 1,5–3 s đầu |
| Cắt | Hard cut đúng phách mạnh, hoặc hoà rất chậm giữa hai khung **cùng màu nền** | Hard cut, chuyển cảnh cùng hướng |
| Nối cảnh | Nối theo **màu nền** hoặc **vị trí chủ thể** (vật cảnh trước ở 1/3 phải thì vật cảnh sau cũng ở 1/3 phải) | Nối theo hướng chuyển động |
| Nhạc | Piano, ambient, 60–72 BPM; chỗ lặng có chủ đích | 96 BPM |
| Âm | Một tiếng nền mỗi cảnh: gió, sóng, ve, dây phơi kẽo kẹt | Nhạc dẫn |
| Chữ | Không; chữ ký ở khung cuối | Không; chữ ký ở khung cuối |

## 3. Chuyển động theo kiểu bố cục

Kiểu A–E theo `t1-visual-knowledge/system/15_MINIMALISM.md` §3.

| Kiểu | Chuyển động nên chọn (một) | Không được |
|---|---|---|
| A. Trời mênh mông | vật bay trôi chậm ngang qua khoảng trống; mây trôi rất chậm; vật treo đung đưa | thêm chim, thêm mây, vật bay to dần |
| B. Mặt tường | bóng nắng trượt chậm trên tường; vải, rèm lay; một chiếc lá rơi qua khung | thêm người đi qua, chữ trên tường |
| C. Đất cuộn | bóng mây trượt qua đồi; cỏ, lúa gợn sóng theo gió | máy bay lên, đồi biến dạng |
| D. Dải ngang | sóng lăn tăn; mặt nước phản chiếu rung | xe chạy qua, người dắt xe |
| E. Chia khung | đường chia dịch rất chậm (bóng nắng lùi, nước dâng) | đường chia nghiêng |

Hướng chuyển động đi **vào** khoảng trống, không đi ra khỏi khung giữa chừng clip [suy luận].

## 4. Prompt i2v

Khuôn [giả thuyết], giữ `场景` tách khỏi `镜头` theo `t1to9-film`:
```
镜头：固定机位，完全静止，构图与原图保持一致，不推不拉不摇。
画面中唯一的运动：<一个小而真实的运动>。
保持大面积留白的天空/墙面干净平整，颜色与原图一致。
不要新增任何物体、人物、鸟、云或文字。
```
Ví dụ chuyển động:
- `一只红色纸风筝随风缓慢向左上方飘动，细线轻轻摆动`
- `墙上窗框的影子随阳光极其缓慢地向右移动`
- `山坡上的云影从右向左缓慢滑过，草面随风起伏`
- `晾衣绳上的毛巾在微风中轻轻摆动，墙上的影子随之晃动`

Lưu ý từ case tiên hiệp, vẫn áp dụng: mở đúng ảnh rồi mới tả; không tả vật không có trong ảnh; không dùng ẩn dụ có thể thành vật thật; thử 1–2 clip trước khi chạy cả đợt.

## 5. Dựng

- **Mở bằng khung trống nhất**, vật nhỏ trôi vào. **Khép bằng một khung lặp lại khung mở** (cùng kiểu, cùng màu nền) nhưng đã đổi một điều: vật đã đáp, giờ đã muộn, bóng đã dài.
- Xen kiểu bố cục: không quá hai cảnh cùng kiểu liền nhau. Đổi chỗ chân trời (thấp, cao, không có) để mắt không mỏi.
- **Nối theo vị trí chủ thể**: mắt dừng ở cùng một điểm qua chỗ cắt nên cắt êm dù đổi thế giới. Muốn giật nhẹ thì đổi chủ thể sang 1/3 bên kia đúng phách mạnh.
- Màu cả phim: một nền chung (ví dụ xanh thép), grade nhẹ cho khớp; màu điểm được đổi theo nhịp hoặc giữ một màu đi xuyên phim.
- Không zoom giả, không pan giả, không hạt bụi giả: ở phim tối giản chúng lộ ngay vì không có gì che.

## 6. QA

- Soi khung đầu, giữa, cuối của đoạn dùng bằng `t1-visual-knowledge/tools/minimal_measure.py`: khoảng trống không được tụt quá 0,05 so với ảnh gốc (dấu hiệu model lấp trời).
- Đo chuyển động bằng optical flow. Ở đây flow **thấp là đúng**, nhưng vẫn phải thấy được khi xem ở điện thoại; flow gần 0 thì dùng ảnh tĩnh, đừng tốn lượt.
- Hàng QA: ảnh gốc | đầu | giữa | cuối. Tìm chim, người, chữ, dây điện mọc thêm.

## 7. Rủi ro i2v

[suy luận]
| Rủi ro | Vì sao | Chặn |
|---|---|---|
| Model lấp trời bằng chim, mây | coi mảng trống là thiếu chi tiết | câu "不要新增…鸟、云" và cắt trước giây lỗi |
| Máy tự đẩy vào vật | model thích làm vật to dần cho "có chuyện" | `固定机位，完全静止，不推不拉` ở đầu prompt |
| Vật trôi ra khỏi khung quá nhanh | | ghi tốc độ `极其缓慢` và hướng đi vào khoảng trống |
| Bóng và nguồn sáng lệch nhau khi bóng chuyển động | model không giữ hướng nắng | chọn clip đầu 2 s, hoặc đổi sang chuyển động khác |

## 8. Hàng chờ thử

- Máy khoá có giữ được bố cục ở Grok Imagine không, hay vẫn tự đẩy.
- Bóng nắng trượt trên tường: có giữ được mép sắc không.
- Nối theo vị trí chủ thể so với nối theo màu: cái nào êm hơn trên điện thoại.
- Dự án đầu tiên dùng file này: phim Minimalism (mở 2026-11-29, đang chờ ảnh MJ).
