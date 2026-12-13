---
name: "phan-he-lam-game"
description: "Làm game và minigame bằng Claude Code theo mẫu Claude Code Game Studios: từ một câu ý tưởng tới game trình duyệt chạy được, hoặc chế độ studio nhiều agent cho dự án lớn. Dùng khi Sao nói làm game, minigame, game sự kiện, vòng quay, game đào tạo, game studio, Godot, Unity, Unreal. Luôn nạp cùng bộ ba skill lõi."
---

# Phân hệ làm game

Phân hệ của hệ chuyên môn Build app. Luôn chạy cùng `kien-truc-he-thong-van-hanh`, `build-app-van-hanh`, `do-luong-hanh-vi`.

## Chọn đường

| Loại | Đường |
|---|---|
| Minigame chiến dịch, sự kiện, đào tạo | Đường nhẹ bên dưới, chạy trên Cloudflare |
| Game dài hơi, nhiều hệ thống, có đội | Mẫu Claude Code Game Studios, chế độ studio |

## Đường nhẹ

1. **Vài câu hỏi một lượt:** lựa chọn định hình game, cảm giác, hình ảnh, độ khó, mục tiêu chiến dịch. Câu nào cũng có mặc định. Ý tưởng mơ hồ thì đưa 2 tới 3 phương án một dòng.
2. **Brief một trang** giữ nguyên lời của Sao: hình ảnh, phút đầu tiên, thử thách, tính năng, phần để sau, quy tắc phần thưởng. Sao duyệt rồi mới build.
3. **Bản build đầu:** mọi hình được vẽ, không dùng emoji làm hình, không chép game khác hay nhân vật có bản quyền, không quá dễ.
4. **Kiểm trước khi giao:** bấm phím theo kịch bản trong trình duyệt ẩn, sửa chữ nhỏ, chồng lấn, tràn màn hình, màn hình đứng; đối chiếu từng dòng brief là đã làm, thiếu, hỏng hay chưa kiểm được.
5. **Thẻ bàn giao trung thực:** đã qua gì, còn hỏng gì, đoán gì, kết thúc bằng "chưa có người chơi thử".
6. **Sau đó:** sửa bằng lời, mỗi thay đổi được chấp nhận là một mốc quay lại; bảng tinh chỉnh có thanh trượt cho mọi thông số cân chỉnh; bản sạch để chia sẻ.

## Luật minigame chiến dịch

- Tỷ lệ trúng, số quà, khung giờ nằm ở server, không nằm trong mã trình duyệt.
- Lượt chơi và phần thưởng ghi qua Durable Object để chống gian lận và chịu tải đỉnh; ghi D1 theo lô.
- Mỗi người chơi có giới hạn lượt và chống lặp theo idempotency key.
- Đo lượt chơi, tỷ lệ hoàn thành, chia sẻ theo `do-luong-hanh-vi`.
- Bốn bài kiểm tải k6 đạt trước ngày chạy.

## Chế độ studio

Mẫu có 49 agent theo ba cấp: giám đốc sáng tạo, kỹ thuật, sản xuất; trưởng bộ phận thiết kế, lập trình, mỹ thuật, âm thanh, cốt truyện, QA, phát hành, bản địa hóa; chuyên viên từng mảng, có chuyên viên riêng cho Godot, Unity, Unreal. Có tài liệu thiết kế mỗi hệ thống, hồ sơ quyết định kiến trúc, epic, sprint, cổng chuyển pha.

Cách dùng: tạo một bản sao của repo `donchitos/claude-code-game-studios` ở commit đã kiểm `abc0de7` cho mỗi game, mở Claude Code trong thư mục đó. 15 hook chỉ chạy trong thư mục game đó. Tắt tự kiểm bản mới bằng `/project-settings --local updates.check=false`. Báo Sao rằng ba vai giám đốc yêu cầu model mạnh nhất nên tốn hạn mức hơn.

## Kho kiến thức

Đọc `kien-thuc/09-phan-he-lam-game.md` trong repo `nguyensaovecom/skill-phan-he`; không được thì tìm Google Doc "Build app 09 · Phân hệ làm game" trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).