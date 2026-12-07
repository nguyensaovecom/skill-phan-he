# Phân hệ làm game với Claude Code

Cập nhật: 22/11/2026 · Hệ chuyên môn: Build app
Dùng cho skill: phan-he-lam-game, build-app-van-hanh
Nguồn: repo donchitos/claude-code-game-studios tại commit abc0de7

## Kết luận

Claude Code Game Studios là một bộ khung dự án game cho Claude Code: 49 agent xếp theo cấp bậc của một studio thật, 75 skill dạng lệnh, 15 hook kiểm tự động, 14 bộ luật code theo thư mục, 62 mẫu tài liệu. Có hai đường: đường nhẹ đi từ một câu ý tưởng tới game chạy trong trình duyệt, và chế độ studio cho dự án dài, nhiều tính năng.

Với Sao, phù hợp nhất là đường nhẹ: minigame cho chiến dịch, sự kiện, đào tạo, như minigame Vòng Quay đã làm. Chế độ studio chỉ dùng khi làm game thật sự lớn.

## Đường nhẹ: từ ý tưởng tới game chạy được

1. **Vài câu hỏi** theo thể loại: lựa chọn định hình game, cảm giác, hình ảnh, độ khó, mục tiêu. Câu nào cũng có lựa chọn mặc định, nói "bạn chọn" cũng được. Ý tưởng mơ hồ thì nhận 2 tới 3 phương án một dòng để chọn.
2. **Bản brief một trang** `design/game-brief.md`: giữ nguyên lời người yêu cầu, hình ảnh, phút đầu tiên, thử thách, tính năng, phần để sau. Duyệt rồi mới build.
3. **Bản build đầu** là game trình duyệt mở bằng nhấp đúp: mọi hình được vẽ, không dùng emoji làm hình, không chép game khác, không quá dễ.
4. **Kiểm trước khi giao:** bấm phím theo kịch bản trong trình duyệt ẩn để chắc game mở không lỗi và có phản hồi; sửa chữ quá nhỏ, chồng lấn, tràn màn hình, màn hình đứng; đối chiếu từng dòng brief là đã làm, thiếu, hỏng, hay chưa kiểm được. Thẻ bàn giao ghi rõ "chưa có người chơi thử".
5. **Sau đó:** sửa bằng lời, mỗi lần sửa được đối chiếu với điều cần giữ và cần tránh, mỗi lần chấp nhận là một mốc quay lại được; thêm bảng tinh chỉnh có thanh trượt cho mọi thông số; xuất bản sạch để đưa lên itch.io hoặc gửi link; khi game lớn thì chuyển thành dự án web thật với Vite.

## Chế độ studio

Ba cấp agent:

| Cấp | Vai |
| --- | --- |
| Giám đốc | Giám đốc sáng tạo, giám đốc kỹ thuật, nhà sản xuất |
| Trưởng bộ phận | Thiết kế game, lập trình chính, mỹ thuật, âm thanh, cốt truyện, QA, phát hành, bản địa hóa |
| Chuyên viên | Lập trình gameplay, engine, AI, mạng, công cụ, giao diện; thiết kế hệ thống, màn chơi, kinh tế game; kỹ thuật mỹ thuật; âm thanh; biên kịch; UX; hiệu năng; DevOps; phân tích; bảo mật; kiểm thử; trợ năng; vận hành live; cộng đồng |

Có chuyên viên riêng cho Godot, Unity, Unreal. Mỗi hệ thống game có tài liệu thiết kế riêng, có hồ sơ quyết định kiến trúc, epic, sprint, cổng chuyển pha, và các luồng `team-*` điều phối nhiều agent trên một tính năng. Ba giám đốc yêu cầu model mạnh nhất, mười sáu vai dùng model tầm trung, còn lại dùng model của phiên.

## Bài học dùng chung cho mọi app của Sao

- **Brief một trang giữ nguyên lời người yêu cầu** trước khi build. Áp cho mọi app nhỏ.
- **Thẻ bàn giao trung thực:** đã qua gì, còn hỏng gì, đoán gì, chưa ai dùng thử.
- **Kiểm bằng trình duyệt ẩn và ảnh chụp** cho lỗi hiển thị trước khi giao.
- **Bảng tinh chỉnh có thanh trượt** cho mọi thông số cần cân chỉnh, như tỷ lệ trúng thưởng của minigame.
- **Mốc quay lại sau mỗi thay đổi được chấp nhận.**

## Minigame cho chiến dịch

- Game chạy trên Cloudflare Pages hoặc Workers; lượt chơi và phần thưởng ghi qua Durable Object để chống gian lận và chịu tải đỉnh, theo tài liệu 04 nền tảng.
- Tỷ lệ trúng, số lượng quà, khung giờ nằm ở server, không nằm ở mã chạy trong trình duyệt.
- Đo lượt chơi, tỷ lệ hoàn thành, chia sẻ theo chuẩn `do-luong-hanh-vi`.
- Kiểm tải bốn bài k6 trước ngày chạy chiến dịch.

## Cách cài

Đây là mẫu dự án, không phải skill cài chung. Tạo một bản sao của repo cho mỗi game rồi mở Claude Code trong thư mục đó. Hook và luật chỉ chạy trong thư mục game đó, không ảnh hưởng dự án khác. Tắt tự kiểm bản mới bằng `/project-settings --local updates.check=false`.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| donchitos/claude-code-game-studios @ abc0de7 | Vàng | MIT. 15 hook chạy script bash trong thư mục `.claude/hooks/` của chính dự án ở mọi sự kiện: kiểm commit, push, tệp ghi, tài sản, ghi nhật ký agent. Hook duy nhất ra mạng là kiểm bản mới qua API GitHub, tắt được. Phát hiện nghiêm trọng là lệnh cài Claude Code trong tài liệu. Vàng vì nhiều hook, nhưng chỉ chạy trong thư mục game |
