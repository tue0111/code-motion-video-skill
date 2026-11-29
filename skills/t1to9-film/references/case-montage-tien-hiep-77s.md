# Case: montage tiên hiệp / cổ trang 16:9, 77,5 s, 30 màn (chốt 2026-11-28, bản `agy_r4`)

Montage ngang 1920×1080, 24 fps, 77,5 s, không chữ, kết bằng chữ ký T1 to 9. Ảnh gốc sinh bằng Midjourney, I2V bằng Grok Imagine 1.5 (bot của Tuệ, clip 4–6 s, 720p). Dựng bằng Python (OpenCV + numpy, đẩy khung qua ffmpeg). Nhạc ghép sau cùng (*Beyond the Great Wall*, cắt từ giây 65,5).

Phim này làm ngoài skill `t1to9-film` (không qua cổng G0–G6, khung ngang, không phải 9:16). Hai đầu dựng nối nhau: Claude dựng r7 → r17 (17 vòng), rồi một agent khác (Agy) lọc, sắp và dựng lại từ đúng kho clip đó thành agy_r1 → agy_r4, và bản agy_r4 được chốt. Bài học dưới đây về prompt I2V, về QA và về gu dựng vẫn dùng được cho phim T1 to 9.

## Chuyện gì đã xảy ra

| Lỗi thấy trên phim | Tầng gây lỗi | Bài học |
|---|---|---|
| Phim "lộn xộn", mặt người bị cắt mất khi ghép 2–3 dải ngang | Dựng | Dải ghép chỉ dùng cho phong cảnh. Cảnh có người để khung đơn, cắt theo mặt |
| Trộn ảnh tu tiên Trung với áo dài, áo yếm, phố cổ Việt trong một phim | Kịch bản | Một phim một thế giới văn hoá. Tách hai video là bước làm phim gọn lại nhiều nhất |
| Zoom / pan giả trên ảnh tĩnh, "nhìn nhức mắt" | Dựng | Không làm động ảnh bằng zoom giả. Muốn động thì phải là video thật |
| 17 clip Grok đợt 3 gần như đứng yên (optical flow trung bình 0,15–0,8) | Prompt I2V. Prompt ép "Locked static camera, no zoom, subtle, calm" | Clip chỉ chiếu 1,5–3 s nên phải **thấy động ngay từ giây đầu**: một kiểu máy chậm (dolly, trôi ngang, crane), môi trường động mạnh (gió, nước, mây, khói), một hành động nhỏ của nhân vật. Đợt viết lại đạt flow 1,2–5,3 |
| Ảnh 081 bị Grok vẽ thêm cây ô ở cả hai đợt | Prompt I2V. Người viết prompt tả "cầm ô xanh" theo trí nhớ, ảnh thật không có ô | **Mở đúng ảnh đầu vào rồi mới tả.** Tả sai một vật thì model vẽ thêm vật đó |
| Lụa trắng thành cánh lông vũ thật từ giây 1,5 | Prompt I2V. Câu "silk spreads like wings / beat like real wings" | Không dùng ẩn dụ có thể thành vật thật. Tả đúng chất liệu, ghi rõ thứ không được thêm |
| Cảnh "neo ánh mắt" nhắm mắt | Prompt I2V có "she blinks slowly" | Không ghi hành động phá vai trò của cảnh |
| Cảnh trà: đưa chén lên môi uống từ giây 0,5, "thô thiển" | Prompt I2V có "lifts the tea cup to her lips" | Chọn khoảnh khắc **trước** hành động (cầm chén, hơi trà, gió) |
| Mặt đổi sang người khác sau khoảng 1,5 s; bố cục trôi sau 3 s; lửa hoặc nắng ám màu cả khung | Model video | Clip 4 s là đủ. Chỉ dùng đoạn đầu, cắt trước giây lỗi |
| Thuyền tự chèo không người cầm, pháo hoa mọc ở góc khung | Model video | Logic vật lý quan trọng hơn chuyển động. Cảnh lắng cuối phim dùng **ảnh tĩnh gốc** sạch hơn video lỗi |
| r17 còn 30 ảnh tĩnh 0,6–0,8 s nối nhau ở đoạn cao trào, "như slide" | Dựng | Thà ít cảnh mà mỗi clip 1,25–5 s. Ảnh tĩnh chỉ dùng ở điểm lắng có chủ ý |
| Hạt bụi giả phủ lên cả clip thật | Dựng | Không chồng hiệu ứng giả lên video thật |
| Khựng ở giây 48–50, chỗ nối hai clip | Dựng. Đuôi clip AI hãm tốc, đầu clip sau khởi động chậm | Cắt bỏ đoạn hãm và đoạn khởi động. Che mối nối bằng chuyển cảnh **cùng hướng chuyển động** (gió ngang, dải tơ lướt) |
| Hoà sương giữa hai cảnh lệch sáng để lại bóng ma đè lên mặt | Dựng | Không dissolve giữa hai khung có chủ thể đậm ở tâm. Cắt cứng |
| Mở bằng nhát chém VFX gắt, lạc tông với hồi đầu yên bình | Kịch bản và dựng | Mở và kết đồng chất liệu với thế giới phim. Cổ trang mở bằng nét bút thuỷ mặc và mực loang thật |

## Lỗi quy trình gốc

1. **Viết prompt theo tên file và trí nhớ, không mở ảnh.** Gây lỗi 081 hai lần, phí bốn lượt sinh.
2. **Chạy cả đợt trước khi xem clip thử có động không.** Đợt 3 chạy 17 clip với prompt ép tĩnh, sau mới phát hiện cả đợt gần như ảnh tĩnh. Tuệ: "Hao usage vãi. Tận 21 clip."
3. **Đo sai thước.** Đo động bằng chênh lệch điểm ảnh bị hạt film thổi phồng. Phải đo bằng optical flow (Farneback, khung rộng 320, bước 6 khung).
4. **Dựng 17 vòng cùng một con mắt.** Mỗi vòng sửa từng lỗi nhỏ mà không thấy lỗi gốc là nhịp vụn. Khi đã có đủ nguyên liệu, giao một agent khác dựng lại bằng mắt mới (kèm brief nguyên liệu và luật cứng) đã cho bước nhảy lớn nhất.
5. **Hiểu nhầm yêu cầu thành việc tốn tiền.** "Đưa prompt cho Agy QC và làm lại" thật ra là lọc và dựng lại từ clip có sẵn, không phải sinh clip mới. Với yêu cầu có thể tốn credit, hỏi lại ý trước khi soạn hướng sinh mới.

## Luật rút ra, đã kiểm trong phim này

- **Prompt I2V cho montage:** chuyển động rõ từ giây đầu, một kiểu máy duy nhất, không cắt cảnh, giữ mặt / màu / bố cục, liệt kê thứ không được thêm. Không ép "locked static" khi clip chỉ để làm nền chuyển động.
- **Khung đầu + khung cuối** (hai clip nối, khung cuối clip 1 là khung đầu clip 2) chuyển tư thế liền mạch và giữ mặt tốt nhất phim (SSIM khung cuối 0,97).
- **Thử 1–2 clip, đo flow, soi khung, rồi mới chạy cả đợt.**
- **QA mỗi màn bằng một hàng:** ảnh gốc | khung đầu | giữa | cuối của đoạn dùng. Lỗi đổi mặt chỉ lộ khi đặt cạnh ảnh gốc. Soi thêm strip theo mốc 0,5 s để tìm đoạn tốt nằm giữa clip (064 mở mắt đẹp từ 3,3 s).
- **Xen kẽ cỡ cảnh W / M / C**, không quá 2 cảnh cùng loại liền nhau. Kiểm bằng `assert` trong code dựng.
- **Đường cong cảm xúc hai lớp:** quy mô thế giới (yên bình → huyền huyễn → vĩ đại) chạy song song tuổi nhân vật (con nít → thiếu nữ → trưởng thành).
- **Khoá điểm cắt vào lưới nhịp** (96 BPM ở 24 fps = 15 khung = 0,625 s). Nên chọn nhạc trước rồi khoá BPM theo nhạc thật.
- **Thay một màn mà timeline không đổi** thì dựng riêng màn đó rồi ghép bằng ffmpeg trim + concat theo số khung.

## Gu của Tuệ ghi nhận qua phim này

Video thật hơn hiệu ứng giả. Mặt người không được hỏng. Một chi tiết thừa là hỏng cả cảnh. Khoảnh khắc chớm (cầm chén, chưa uống) đẹp hơn hành động trọn. Mở và kết cùng chất liệu với phim. Không chữ, ký tên ở cuối. Tiết kiệm lượt sinh, hỏi trước mọi việc tốn tiền.

## Khác gì với phim T1 to 9 hiện nay

Phim này 16:9, Grok Imagine 1.5 clip 4–6 s, montage không có nhân vật xuyên suốt. Nhận định "Grok trôi khỏi ảnh gốc sau 1,5–3 s" và "máy chạy chậm vẫn giữ được mặt" là của model đó ở thời điểm đó; với Seedance hay Kling thì coi là giả thuyết cần thử lại. Phim có nhân vật và bối cảnh liên tục (như case montage anime 39 s) vẫn nên giữ máy đứng yên để phòng và trang phục không trôi.
