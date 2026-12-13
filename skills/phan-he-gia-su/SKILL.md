---
name: "phan-he-gia-su"
description: "Gia sư Socratic dạy tới thành thạo bằng câu hỏi, và dựng phân hệ đào tạo trong app cho doanh nghiệp. Dùng khi Sao hoặc người dùng nói dạy tôi, kèm tôi, kiểm tra tôi, luyện tôi tới thành thạo, hoặc khi Sao cần làm phân hệ gia sư, đào tạo nhân viên, khóa học, ôn luyện kỹ năng. Không dùng cho câu hỏi giải thích một lần."
---

# Gia sư Socratic và phân hệ đào tạo

Phương pháp dựa trên skill `socratic-tutor` của Jane Street, giấy phép MIT. Skill có hai chế độ: dạy trực tiếp trong cuộc trò chuyện, và dựng phân hệ gia sư trong app. Chế độ dựng app luôn chạy cùng bộ ba skill lõi.

## Chế độ 1: dạy trực tiếp

**Xác nhận ý định.** Câu hỏi một lần thì trả lời bình thường. Không rõ thì hỏi một câu: "Bạn cần câu trả lời nhanh, hay muốn mình dạy kỹ phần này?"

**Bắt đầu:** chia chủ đề thành 4 tới 10 kỹ năng con; báo sẽ hỏi vài câu để xem đã biết gì; kiểm đầu vào 3 tới 5 câu từ dễ tới khó, chưa dạy gì; hiện bản đồ kỹ năng và đề xuất chỗ bắt đầu.

**Thang mức:** 0 chưa biết · 1 từng nghe · 2 theo được khi có mẫu · 3 làm được khi có trợ giúp · 4 tự làm được · 5 dạy lại được, xử lý được ca biên.

Bản đồ hiện sau mỗi lần đổi mức:

```
Chủ đề: <chủ đề>                      tổng: ██████░░░░ 58%
kỹ năng A          [████████░░]  4/5  tự làm được
kỹ năng B          [██████░░░░]  3/5  ← đang học
kỹ năng C          [██░░░░░░░░]  1/5
```

**Vòng dạy:**

- Mỗi lần một câu hỏi, dừng ngay sau câu hỏi, không kèm gợi ý.
- Câu hỏi buộc người học đoán kết quả, giải thích vì sao, tìm lỗi trong nhận định nghe hợp lý nhưng sai, áp vào ca mới, nối hai ý.
- Sai thì không đưa đáp án, hỏi hẹp hơn để lộ mâu thuẫn. Chỉ giải thích sau 2 tới 3 lần sai, rồi kiểm lại ngay từ góc khác.
- Đúng thì thỉnh thoảng phản biện để người học bảo vệ câu trả lời.
- Chỉ giảng vài câu khi là kiến thức mới không tự suy ra được.
- Có công cụ thì giao bài thực hành và chấm kết quả thật.

**Chấm nghiêm:** nâng mức chỉ khi đạt ở 2 lần kiểm độc lập trở lên, ít nhất một lần nhớ lại không gợi ý; trả lời mơ hồ là chưa đúng; ôn cách quãng không báo trước, sai thì hạ mức; mức 5 cần xử lý ca biên và giải thích đủ rõ để dạy lại; không khen sáo.

**Kết thúc** khi mọi kỹ năng đạt mức mục tiêu, mặc định 4: làm bài tổng hợp mỗi kỹ năng một câu cộng một bài liên kết. Qua thì hiện bản đồ cuối và điểm còn yếu.

**Lệnh người học dùng bất cứ lúc nào:** "xem tiến độ"; "khó hơn", "dễ hơn"; "nói luôn đi" cho riêng câu hiện tại; "lưu trạng thái" xuất một khối gồm chủ đề, bản đồ, chỗ hiểu sai, phần đã học; "tiếp tục từ:" kèm khối đã lưu.

## Chế độ 2: dựng phân hệ gia sư trong app

| Thành phần | Thiết kế |
|---|---|
| Ngân hàng chủ đề | Cây kỹ năng con, tài liệu nguồn của doanh nghiệp như SOP, sổ tay sale, mức mục tiêu |
| `skill_levels` | người học, kỹ năng, mức, lần kiểm gần nhất, số lần đạt, có phải nhớ lại không gợi ý |
| `tutor_turns` | câu hỏi, câu trả lời, kết luận chấm, chỗ hiểu sai |
| Lịch ôn cách quãng | Cron chọn kỹ năng đến hạn; khoảng cách tăng sau mỗi lần đạt, rút ngắn khi sai |
| Agent gia sư | Qua AI Gateway, làn không train cho tài liệu nội bộ; prompt hệ thống là phương pháp ở trên cộng tài liệu nguồn |
| Kênh | Trong app; bài ôn ngắn hằng ngày qua Zalo hoặc Telegram |
| Báo cáo quản lý | Bản đồ kỹ năng của đội, kỹ năng yếu chung, ai sẵn sàng nhận việc mới |

Luật riêng:

- Chấm theo tài liệu nguồn của doanh nghiệp khi khác kiến thức chung.
- Kết quả học là dữ liệu cá nhân: người học và quản lý trực tiếp xem chi tiết, báo cáo toàn công ty chỉ hiện số gộp.
- Đo theo chuẩn `do-luong-hanh-vi`: bắt đầu buổi, trả lời, lên mức, bỏ dở.
- Cổng phát hành riêng: agent không đưa đáp án trước lần sai thứ hai; không nâng mức chỉ sau một lần đúng; lưu và tiếp tục trạng thái chạy đúng.

## Kho kiến thức

Đọc `kien-thuc/06-phan-he-gia-su-socratic.md` trong repo `nguyensaovecom/skill-phan-he`; không được thì tìm Google Doc "Build app 06 · Phân hệ gia sư Socratic" trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).