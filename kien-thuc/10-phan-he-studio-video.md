# Phân hệ studio video AI trong app

Cập nhật: 22/11/2026 · Hệ chuyên môn: Build app, liên kết hệ AI Video
Dùng cho skill: phan-he-studio-video, build-app-van-hanh
Nguồn: repo yi1108/printfilm tại commit 66819df

## Kết luận

PRINTFILM là nền tảng mã nguồn mở, giấy phép MIT, để dựng một studio video AI: phim hoạt hình nhiều tập và video ngắn theo các phong cách có sẵn, đóng gói trong Docker. Phần đáng học là **quy trình sản xuất chia giai đoạn, dừng sau mỗi giai đoạn để người kiểm**, và **lớp định tuyến model cấu hình trong trang quản trị** để đổi model không phải sửa code.

Điểm cần biết trước: "cục bộ" ở đây là phần mềm chạy trên máy của mình, còn việc sinh chữ, ảnh, video vẫn gọi qua một cổng API tổng hợp của bên thứ ba tên TokenFree, phải có khóa và trả phí theo lượt. Không phải mọi thứ chạy offline.

## PRINTFILM có gì

- **Phim hoạt hình nhiều tập:** từ một câu ý tưởng ra dàn ý, tóm tắt, kịch bản; kho tài sản gồm nhân vật, bối cảnh, đạo cụ dùng lại giữa các tập; tách kịch bản thành các cảnh rồi vào trình sửa phân cảnh và canvas.
- **Video ngắn:** bốn phong cách không dùng người thật là hoạt hình 3D, hoạt hình 2D, tranh minh họa sách, thủy mặc. Nhập ý tưởng để sinh lời thoại hoặc dán lời có sẵn; duyệt lời rồi sinh phân cảnh; sửa lời dẫn và hình từng cảnh. Mỗi cảnh dùng ảnh tham chiếu phong cách cố định và tham chiếu ảnh cảnh trước để giữ nhân vật và phong cách liền mạch.
- **Hai chế độ ra video:** chế độ video AI biến ảnh từng cảnh thành đoạn video có tiếng, xem trước và sinh lại từng cảnh, rồi ghép; chế độ ảnh tĩnh sinh ảnh và lồng tiếng, dùng FFmpeg thêm chuyển động máy quay và phụ đề.
- **Chịu lỗi:** dừng được giữa chừng; lỗi thì tiếp tục sinh phần còn thiếu; rời trang rồi quay lại vẫn tiếp tục được.
- **Trang quản trị:** người dùng, đơn hàng, mẫu, trung tâm tác vụ, định tuyến model; tính phí theo lượt dùng, mặc định tắt.
- **Công nghệ:** Python 3.12, FastAPI, SQLAlchemy, PostgreSQL, Redis; React 19, Vite; bộ chạy tác vụ ngay trong tiến trình gồm lập lịch, thực thi, theo dõi, không cần Celery riêng.

## Quy trình sản xuất chuẩn, áp cho mọi app làm video của Sao

```
Chọn phong cách và nhập ý tưởng hoặc lời có sẵn
  → Sửa và lưu lời ─ người duyệt
  → Sinh phân cảnh ─ người kiểm thẻ phân cảnh
  → Sinh ảnh từng cảnh với ảnh tham chiếu phong cách và cảnh trước
  → Nhánh A: ảnh thành đoạn video có tiếng → kiểm từng đoạn → ghép
    Nhánh B: lồng tiếng → ghép chuyển động máy quay, phụ đề, lời dẫn
  → Xem trước và tải về
```

Luật đi kèm:

1. Mỗi giai đoạn xong thì dừng chờ người kiểm; bước sau chỉ chạy khi người bấm. Đây cũng là chốt chống tốn tiền: không sinh video khi phân cảnh chưa được duyệt.
2. Mọi tài sản như nhân vật, bối cảnh có mã và ảnh tham chiếu để dùng lại, giữ nhất quán qua các tập.
3. Sinh lại được từng cảnh, không phải chạy lại cả phim.
4. Trạng thái tác vụ lưu bền; rời trang hay mất mạng vẫn tiếp tục được; lỗi thì chỉ sinh bù phần thiếu.
5. Model cấu hình theo loại việc trong bảng định tuyến, đi qua AI Gateway của Sao, có trần chi phí theo dự án và theo ngày.
6. Mỗi lượt sinh ghi chi phí, model, thời gian vào `ai_calls` gửi về Hub.

## Dựng trên stack của Sao

| Thành phần | Trên Cloudflare |
| --- | --- |
| Dự án, phân cảnh, tài sản | D1, khóa lạc quan khi nhiều người sửa |
| Ảnh, video, âm thanh | R2 |
| Tác vụ dài | Queues cộng Durable Object giữ trạng thái từng dự án; Workflows nếu cần các bước có thử lại |
| Ghép video bằng FFmpeg | Không chạy trong Worker. Dùng một máy riêng hoặc dịch vụ container kéo việc từ hàng đợi, kết quả đẩy lên R2 |
| Gọi model | AI Gateway của Sao, làn trả phí cho video |

## Lưu ý pháp lý và nội dung

- Không sinh hình người thật hay nhân vật có bản quyền khi chưa có quyền.
- Ghi rõ nội dung do AI tạo khi đăng lên nền tảng có yêu cầu.
- Giấy phép của từng model sinh ảnh, video quyết định có được dùng thương mại hay không; kiểm trước khi bán.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| yi1108/printfilm @ 66819df | Vàng | MIT. Không có lệnh tải về rồi chạy, không có script tự chạy khi cài. Phát hiện chạy mã động nằm trong test. Vàng vì mọi lượt sinh đi qua cổng API của bên thứ ba TokenFree, cần khóa và gửi nội dung ra ngoài |
