# Chưng cất năng lực người giỏi thành skill cho agent

Cập nhật: 22/11/2026 · Hệ chuyên môn: Build app
Dùng cho skill: chung-cat-nang-luc, build-app-van-hanh
Nguồn: repo titanwings/distilly tại commit 0afc45c (tên cũ colleague-skill)

## Kết luận

Distilly biến tài liệu về một người thành hồ sơ để agent làm việc theo cách của người đó: kinh nghiệm, cách phán đoán, giọng văn, quy trình, ranh giới. Ý tưởng đáng học cho phân hệ doanh nghiệp của Sao: khi nhân viên giỏi nghỉ, cách làm việc của họ ở lại thành skill cho cả đội.

Điều Distilly chưa nhấn mạnh và hệ của Sao phải thêm vào: **sự đồng ý của chính người được chưng cất**, phạm vi chỉ là năng lực công việc, và agent không bao giờ tự xưng là người đó với bên ngoài.

## Cấu trúc hồ sơ

Distilly tách hai phần cho loại "đồng nghiệp":

| Phần | Nội dung |
| --- | --- |
| Hồ sơ con người, 6 lớp | Luật cứng, những điều người đó không bao giờ làm · danh tính, vai trò · cách diễn đạt · cách ra quyết định · cách cư xử với người khác · lớp sửa sai từ phản hồi |
| Skill công việc | Phạm vi việc, quy trình, ưu tiên về đầu ra, kho kinh nghiệm |

Độ quý của nguồn, từ cao xuống thấp: văn bản dài do chính họ viết như tài liệu thiết kế, nhận xét duyệt bài; các câu trả lời khi ra quyết định; tin nhắn nhóm thường ngày. Nguồn kém thì hồ sơ kém.

Các luồng: tạo hồ sơ của chính mình; tạo hồ sơ người khác; tiến hóa khi có tài liệu mới hoặc khi người dùng nói "anh ấy không làm thế"; quản lý, quay lại phiên bản cũ, xóa. Có bộ thu thập từ Lark, DingTalk, Slack, email; khóa truy cập lưu ở kho bí mật của hệ điều hành, không bao giờ đưa vào cuộc trò chuyện.

## Phiên bản của Sao: chưng cất năng lực nghề

Chỉ làm loại đồng nghiệp và chính mình. Không làm loại "quan hệ" như người yêu cũ, người thân, và không làm hồ sơ người nổi tiếng để giả giọng.

**Ba nguồn, ưu tiên phỏng vấn:**

1. **Phỏng vấn chính người đó.** Bộ câu hỏi theo tình huống thật: kể lại ba ca khó nhất năm qua, đã cân nhắc gì, vì sao chọn cách đó; khi nào từ chối khách; dấu hiệu nào cho thấy deal sắp hỏng; việc gì không bao giờ giao cho người mới. Ghi âm, chép lời, người đó duyệt lại bản tóm tắt.
2. **Văn bản họ tự viết:** báo giá, đề xuất, email quan trọng, SOP, nhận xét.
3. **Video, bài giảng, buổi đào tạo** họ trình bày: chép lời rồi rút quy trình.

**Đầu ra là skill năng lực**, gồm: phạm vi việc; quy trình từng bước; cây quyết định cho các tình huống hay gặp; tiêu chí chất lượng đầu ra; luật cứng; mẫu văn bản; các ca khó kèm cách xử lý; giọng văn khi viết cho khách. Đặt theo vai trò, ví dụ "Sale B2B cấp cao", không đặt theo tên người khi dùng cho cả đội.

**Kiểm chất lượng:** đưa 10 tình huống thật mà người đó từng xử lý, so cách agent làm với cách họ đã làm. Người đó và quản lý chấm. Đạt mới đưa vào dùng.

## Luật bắt buộc

1. Có văn bản đồng ý của người được chưng cất, ghi rõ phạm vi, mục đích, thời hạn, quyền rút lại. Không chưng cất bí mật từ tin nhắn của người không biết.
2. Chỉ năng lực công việc. Không đưa thông tin đời tư, sức khỏe, quan hệ, quan điểm cá nhân vào hồ sơ.
3. Agent không tự xưng là người đó, không ký tên người đó, không gửi tin cho khách dưới danh nghĩa người đó.
4. Dữ liệu nguồn là dữ liệu cá nhân theo Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15: lưu tách theo doanh nghiệp, chạy AI trên làn không train, xóa được khi người đó rút lại đồng ý.
5. Thu thập tự động từ nhóm chat chỉ khi doanh nghiệp có chính sách và mọi người trong nhóm đã được báo.
6. Mỗi skill có phiên bản; người đó hoặc quản lý duyệt mỗi lần cập nhật lớn.

## Dựng thành phân hệ doanh nghiệp

| Thành phần | Thiết kế |
| --- | --- |
| Hồ sơ đồng ý | Bảng `consents`: người, phạm vi, mục đích, ngày ký, ngày hết hạn, trạng thái rút |
| Kho nguồn | File phỏng vấn, văn bản, video; chép lời bằng Groq Whisper hoặc model chạy trên máy |
| Bộ rút năng lực | Agent đọc nguồn, đề xuất quy trình, cây quyết định, luật cứng, ca khó; người đó duyệt từng mục |
| Kho skill | Skill theo vai trò, có phiên bản, có bộ tình huống kiểm |
| Dùng | Gắn vào phân hệ gia sư để đào tạo người mới; gắn vào agent nội bộ để gợi ý cách xử lý |
| Đo | Số lần dùng, tỷ lệ người mới đạt mức thành thạo nhanh hơn, phản hồi của quản lý |

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| titanwings/distilly @ 0afc45c | Vàng | MIT. Các phát hiện về ký tự ẩn là ký tự nối biểu tượng cảm xúc trong README; các phát hiện đọc khóa là tài liệu về lưu khóa ở kho bí mật hệ điều hành. Vàng vì các bộ thu thập tự động đọc nhóm chat công ty và tài liệu không nhấn mạnh sự đồng ý của người bị chưng cất |
