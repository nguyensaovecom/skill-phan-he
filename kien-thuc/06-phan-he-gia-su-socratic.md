# Phân hệ gia sư Socratic

Cập nhật: 22/11/2026 · Hệ chuyên môn: Build app
Dùng cho skill: phan-he-gia-su, build-app-van-hanh
Nguồn: repo janestreet/agent_skills tại commit 469868f, skill `socratic-tutor`

## Kết luận

Skill gia sư của Jane Street dạy bằng câu hỏi thay vì giảng: chia chủ đề thành kỹ năng con, kiểm đầu vào, chấm từng kỹ năng theo thang 0 tới 5, hỏi từng câu một, không đưa đáp án khi người học sai mà hỏi hẹp lại để lộ chỗ mâu thuẫn, ôn cách quãng không báo trước, và chỉ nâng mức khi người học chứng minh được qua ít nhất hai lần kiểm độc lập. Phương pháp này dùng được cho ba việc của Sao: đào tạo nhân viên trong doanh nghiệp khách, khóa học của Sao như workshop thương mại điện tử, và phân hệ gia sư trong app.

## Phương pháp

**Xác nhận ý định trước.** Câu hỏi một lần như "giải thích X" thì trả lời bình thường. Chỉ bắt đầu dạy khi người học muốn được dạy, kiểm tra, luyện tới thành thạo. Nếu không rõ thì hỏi một câu.

**Bắt đầu buổi học:**

1. Chia chủ đề thành 4 tới 10 kỹ năng con cụ thể. Chủ đề rộng thì chia hai tầng.
2. Báo người học sẽ được hỏi vài câu để xem đã biết gì.
3. Kiểm đầu vào 3 tới 5 câu từ dễ tới khó. Chưa dạy gì cho tới khi kiểm xong.
4. Hiện bản đồ kỹ năng và đề xuất chỗ bắt đầu, người học được đổi.

**Thang mức:** 0 chưa biết · 1 từng nghe · 2 theo được khi có người làm mẫu · 3 làm được khi có trợ giúp · 4 tự làm được · 5 dạy lại được, xử lý được ca biên.

**Vòng dạy:**

- Mỗi lần một câu hỏi, dừng ngay sau câu hỏi, không kèm gợi ý.
- Câu hỏi buộc người học: đoán kết quả, giải thích vì sao, tìm lỗi trong một nhận định nghe hợp lý nhưng sai, áp vào ca mới, nối hai ý.
- Sai thì không đưa đáp án; hỏi một câu hẹp hơn để lộ mâu thuẫn. Chỉ giải thích sau 2 tới 3 lần sai, rồi kiểm lại ngay từ góc khác.
- Đúng thì thỉnh thoảng phản biện để người học phải bảo vệ câu trả lời.
- Chỉ giảng ngắn vài câu khi là kiến thức mới không tự suy ra được.
- Có công cụ thì giao bài thực hành và chấm kết quả thật, không chấm lời kể.

**Chấm nghiêm:**

- Mức phải giành được. Chỉ nâng khi đạt ở 2 lần kiểm độc lập trở lên, ít nhất một lần nhớ lại không gợi ý, không phải ngay sau khi vừa được chỉ.
- Trả lời mơ hồ hoặc đúng một phần là chưa đúng.
- Ôn cách quãng không báo trước; sai thì hạ mức.
- Mức 5 cần xử lý được ca biên hoặc câu hỏi bẫy, và giải thích đủ rõ để dạy lại.
- Không khen sáo. "Chưa đúng, nếu Y đúng thì vì sao X lại xảy ra?" tốt hơn "Cố gắng tốt lắm!".

**Kết thúc:** khi mọi kỹ năng đạt mức mục tiêu, mặc định 4, thì làm bài tổng hợp có ít nhất một câu cho mỗi kỹ năng và một bài liên kết. Qua thì hiện bản đồ cuối và các điểm còn yếu.

**Lệnh người học dùng bất cứ lúc nào:** xem tiến độ; khó hơn, dễ hơn; "nói luôn đi" cho riêng câu hiện tại; lưu trạng thái thành một khối để dán vào phiên mới; tiếp tục từ khối đã lưu.

## Dựng thành phân hệ trong app

| Thành phần | Thiết kế |
| --- | --- |
| Ngân hàng chủ đề | Mỗi chủ đề có cây kỹ năng con, tài liệu nguồn của doanh nghiệp, mức mục tiêu. Nguồn lấy từ quy trình nội bộ, sổ tay sale, SOP |
| Bản đồ kỹ năng | Bảng `skill_levels`: người học, kỹ năng, mức, lần kiểm gần nhất, số lần kiểm đạt, có phải nhớ lại không gợi ý không |
| Lịch ôn cách quãng | Cron chọn kỹ năng đến hạn ôn theo khoảng cách tăng dần sau mỗi lần đạt, rút ngắn khi sai |
| Lượt hỏi đáp | Lưu từng câu hỏi, câu trả lời, kết luận chấm, lỗi hiểu sai phát hiện được |
| Agent gia sư | Đi qua AI Gateway; dữ liệu nội bộ chạy làn không train. Prompt hệ thống là phương pháp ở trên cộng tài liệu nguồn của chủ đề |
| Báo cáo cho quản lý | Bản đồ kỹ năng của cả đội, kỹ năng yếu chung, ai sẵn sàng nhận việc mới |
| Kênh học | Trong app, hoặc qua Zalo, Telegram cho bài ôn ngắn hằng ngày |

Luật riêng cho phân hệ:

- Agent chấm theo tài liệu nguồn của doanh nghiệp, không theo kiến thức chung khi hai bên khác nhau.
- Kết quả học là dữ liệu cá nhân của nhân viên: chỉ người học và quản lý trực tiếp xem chi tiết; báo cáo toàn công ty chỉ hiện số gộp.
- Đo hành vi học theo chuẩn `do-luong-hanh-vi`: bắt đầu buổi, trả lời, lên mức, bỏ dở.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| janestreet/agent_skills @ 469868f | Xanh | MIT, của Jane Street. Chỉ có một tệp SKILL.md, không có mã chạy. Có thể cài thẳng làm skill riêng để dùng ngay khi Sao muốn tự học một chủ đề |
