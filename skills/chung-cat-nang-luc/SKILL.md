---
name: "chung-cat-nang-luc"
description: "Chưng cất năng lực công việc của một người giỏi thành skill cho agent, từ phỏng vấn, văn bản và video của họ, có sự đồng ý; và dựng phân hệ chưng cất cho doanh nghiệp. Dùng khi Sao nói chưng cất năng lực, giữ cách làm việc của nhân viên giỏi, biến chuyên gia thành skill, phỏng vấn chuyên gia, Distilly, colleague skill."
---

# Chưng cất năng lực

Học từ Distilly, thêm luật đồng ý và giới hạn phạm vi. Khi dựng thành phân hệ trong app, chạy cùng bộ ba skill lõi.

## Luật bắt buộc, kiểm trước khi làm

1. Người được chưng cất đã đồng ý, ghi rõ phạm vi, mục đích, thời hạn, quyền rút lại. Chưng cất chính Sao thì Sao đồng ý là đủ. Không có đồng ý thì dừng và nói rõ lý do.
2. Chỉ năng lực công việc. Không đưa đời tư, sức khỏe, quan hệ, quan điểm cá nhân vào skill.
3. Không làm hồ sơ loại quan hệ như người yêu cũ, người thân, và không làm hồ sơ người nổi tiếng để giả giọng.
4. Agent dùng skill không tự xưng là người đó, không ký tên, không gửi tin cho khách dưới danh nghĩa người đó. Skill dùng chung đặt theo vai trò, không theo tên người.
5. Dữ liệu nguồn là dữ liệu cá nhân: lưu tách theo doanh nghiệp, chạy AI trên làn không train, xóa được khi rút đồng ý.
6. Thu thập tự động từ nhóm chat chỉ khi doanh nghiệp có chính sách và mọi người trong nhóm đã được báo. Khóa truy cập do người dùng tự nhập trong terminal, không đưa vào cuộc trò chuyện.

## Nguồn, ưu tiên từ cao xuống

1. **Phỏng vấn chính người đó** theo tình huống thật: ba ca khó nhất năm qua và vì sao chọn cách đó; khi nào từ chối khách; dấu hiệu việc sắp hỏng; việc gì không giao cho người mới; sai lầm mà người mới hay mắc. Hỏi từng câu, đào sâu bằng "vì sao" và "nếu ... thì sao". Người đó duyệt bản tóm tắt.
2. **Văn bản họ tự viết:** đề xuất, báo giá, email quan trọng, SOP, nhận xét duyệt.
3. **Câu trả lời khi ra quyết định** trong trao đổi công việc.
4. **Video, bài giảng, buổi đào tạo** của họ: chép lời rồi rút quy trình.
5. Tin nhắn nhóm thường ngày: chỉ để bổ sung giọng văn.

## Đầu ra: skill năng lực

Gồm: phạm vi việc; quy trình từng bước; cây quyết định cho tình huống hay gặp; tiêu chí chất lượng; luật cứng, những điều không bao giờ làm; mẫu văn bản; ca khó kèm cách xử lý; giọng văn khi viết cho khách; lớp sửa sai cập nhật từ phản hồi. Gửi lên bằng thẻ đề xuất skill để Sao duyệt.

## Kiểm chất lượng

Đưa 10 tình huống thật người đó từng xử lý, so cách agent làm với cách họ đã làm. Người đó và quản lý chấm. Đạt mới đưa vào dùng. Khi họ nói "tôi không làm thế" thì sửa nguyên lý trong skill rồi chạy lại cả bộ tình huống.

## Dựng phân hệ cho doanh nghiệp

| Thành phần | Thiết kế |
|---|---|
| `consents` | người, phạm vi, mục đích, ngày ký, hết hạn, trạng thái rút. Không có bản ghi đồng ý hợp lệ thì không chạy |
| Kho nguồn | File phỏng vấn, văn bản, video; chép lời bằng Groq Whisper hoặc model chạy trên máy |
| Bộ rút năng lực | Agent đề xuất quy trình, cây quyết định, luật cứng, ca khó; người đó duyệt từng mục |
| Kho skill | Theo vai trò, có phiên bản, có bộ tình huống kiểm |
| Dùng | Gắn vào `phan-he-gia-su` để đào tạo người mới; gắn vào agent nội bộ để gợi ý cách xử lý |
| Đo | Số lần dùng, thời gian người mới đạt thành thạo, phản hồi quản lý |

## Kho kiến thức

Đọc `kien-thuc/08-chung-cat-nang-luc.md` trong repo `nguyensaovecom/skill-phan-he`; không được thì tìm Google Doc "Build app 08 · Chưng cất năng lực" trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).