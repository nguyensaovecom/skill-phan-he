---
name: "phan-he-studio-video"
description: "Dựng phân hệ tạo video AI trong app của Sao theo quy trình sản xuất chia giai đoạn của PRINTFILM: ý tưởng, lời, phân cảnh, ảnh, video hoặc ảnh tĩnh có lồng tiếng, ghép, có kho tài sản nhân vật và định tuyến model. Dùng khi Sao nói phân hệ video, studio video, app làm video, phim hoạt hình AI, video ngắn AI, phân cảnh, PRINTFILM. Luôn nạp cùng bộ ba skill lõi."
---

# Phân hệ studio video AI

Phân hệ của hệ chuyên môn Build app, liên kết với hệ AI Video. Skill này lo phần dựng app; chuyên môn làm nội dung video nằm ở các skill của hệ AI Video. Luôn chạy cùng `kien-truc-he-thong-van-hanh`, `build-app-van-hanh`, `do-luong-hanh-vi`.

## Quy trình sản xuất trong app

1. Chọn phong cách, nhập ý tưởng hoặc dán lời có sẵn.
2. Sinh và sửa lời, lưu nháp. **Dừng chờ duyệt.**
3. Sinh phân cảnh dạng thẻ, sửa lời dẫn và mô tả hình từng cảnh. **Dừng chờ duyệt.**
4. Sinh ảnh từng cảnh với ảnh tham chiếu phong cách cố định và ảnh cảnh trước để giữ nhân vật liền mạch.
5. Nhánh video AI: ảnh thành đoạn video có tiếng, xem và sinh lại từng cảnh, rồi ghép. Nhánh ảnh tĩnh: lồng tiếng, FFmpeg thêm chuyển động máy quay, phụ đề, lời dẫn.
6. Xem trước, tải về, hoặc đẩy sang kênh đăng.

Phim nhiều tập thêm: dàn ý, tóm tắt, kịch bản; kho tài sản nhân vật, bối cảnh, đạo cụ có mã và ảnh tham chiếu dùng lại qua các tập.

## Luật

1. Bước tốn tiền chỉ chạy khi người bấm sau khi duyệt bước trước. Không sinh video khi phân cảnh chưa duyệt.
2. Sinh lại được từng cảnh; lỗi thì chỉ sinh bù phần thiếu; rời trang vẫn tiếp tục được.
3. Model cấu hình theo loại việc trong bảng định tuyến, đi qua AI Gateway, có trần chi phí theo dự án và theo ngày, báo chi phí dự kiến trước khi sinh hàng loạt.
4. Mỗi lượt sinh ghi model, chi phí, thời gian vào `ai_calls` gửi về Hub.
5. Không sinh hình người thật hay nhân vật có bản quyền khi chưa có quyền. Kiểm giấy phép thương mại của từng model.

## Dựng trên Cloudflare

| Thành phần | Nơi |
|---|---|
| Dự án, phân cảnh, tài sản | D1, khóa lạc quan |
| Ảnh, video, âm thanh | R2 |
| Tác vụ dài | Queues cộng Durable Object giữ trạng thái từng dự án, hoặc Workflows |
| Ghép FFmpeg | Máy riêng hoặc container kéo việc từ hàng đợi, kết quả lên R2. Không chạy trong Worker |
| Lồng tiếng | VoiceStudio tự host hoặc nhà cung cấp qua AI Gateway; giọng nhân bản phải có đồng ý |

## Dùng PRINTFILM nguyên bản

MIT, Docker, Python FastAPI với PostgreSQL và Redis, React. Mọi lượt sinh đi qua cổng API bên thứ ba TokenFree, cần khóa và trả phí. Chỉ dùng bản gốc để thử nhanh; sản phẩm cho khách thì dựng trên stack của Sao. Commit đã kiểm `66819df`.

## Kho kiến thức

Đọc `kien-thuc/10-phan-he-studio-video.md` trong repo `nguyensaovecom/skill-phan-he`; không được thì tìm Google Doc "Build app 10 · Phân hệ studio video" trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).