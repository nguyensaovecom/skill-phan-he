# Tự host 5 phân hệ thay dịch vụ trả phí

Cập nhật: 22/11/2026 · Hệ chuyên môn: Build app
Dùng cho skill: tu-host-phan-he, build-app-van-hanh, kiem-tra-repo
Nguồn: anil-matcha/open-generative-ai @ 7da53c0; debpalash/voicestudio @ 2bb2130; every-app/open-seo @ af3f995; CapSoftware/Cap @ 00288c3; OpenWhispr/openwhispr @ 007826d

## Kết luận

Cả 5 repo đều có thật, đang được cập nhật trong tuần này, và dùng được. Nhưng lời quảng cáo "thay dịch vụ X miễn phí, không giới hạn" chỉ đúng một phần: có cái vẫn phải trả tiền dữ liệu hay API, có cái cần máy mạnh, có cái dùng giấy phép AGPL. Bảng dưới là đánh giá thật.

| Phân hệ | Thay cho | Sự thật | Giấy phép | Chạy ở đâu | Chi phí thật |
| --- | --- | --- | --- | --- | --- |
| Open Generative AI | Runway, Higgsfield | Là giao diện studio đặt trên MuAPI, một cổng API tổng hợp trả phí. "Hơn 600 model" là của MuAPI. Chạy model trên máy chỉ có ở bản desktop, qua sd.cpp đóng gói sẵn hoặc Wan2GP tự cài, cần GPU | MIT | Web, desktop | Trả theo lượt cho MuAPI; hoặc tiền máy GPU nếu chạy local |
| VoiceStudio | ElevenLabs | Chạy trên máy thật sự: nhân bản giọng, thiết kế giọng bằng mô tả, lồng tiếng video, chép lời, đọc sách nói. Khoảng 113.900 sao. Con số 646 ngôn ngữ là số tự công bố. Chạy được trên CPU nhưng chậm | AGPL 3.0; bản Pro đóng mã, trả phí | Windows, macOS Apple Silicon, Linux; di động bản thử | Miễn phí nếu tự chạy; tiền điện và máy |
| OpenSEO | Semrush, Ahrefs | Nghiên cứu từ khóa, theo dõi thứ hạng, đối thủ, backlink, audit web, độ hiện diện trên AI. Có MCP server và agent skill. Dữ liệu SEO lấy từ DataForSEO, trả theo lượt | MIT | **Cloudflare** hoặc Docker | Không thuê bao; trả DataForSEO theo lượt dùng; Cloudflare Workers Paid $5 mỗi tháng |
| Cap | Loom | Quay màn hình nhanh viết bằng Rust, sửa trên máy, link chia sẻ, bình luận, chép lời, phân tích người xem. Lưu ở S3, R2, B2, MinIO hoặc tự host toàn bộ | AGPL 3.0, trừ một số crate MIT | App desktop; web tự host bằng Docker Compose với MySQL và kho S3 | Miễn phí tự host; tiền máy chủ và lưu trữ |
| OpenWhispr | Wispr Flow | Đọc thay gõ bằng phím tắt toàn hệ thống, dịch khi đọc, chép lời cuộc họp có phân người nói, ghi chú, trợ lý AI. Model chạy trên máy: Whisper, Parakeet. Có MCP | MIT | App desktop Electron | Miễn phí khi chạy local hoặc dùng khóa API của mình; cloud có gói trả phí |

## Cách dùng từng phân hệ trong hệ của Sao

**OpenSEO** hợp stack nhất vì chạy trên Cloudflare. Dùng cho dịch vụ SEO của Martech Outsource và cho web khách như Y Việt, OOO. Nối MCP vào Claude để làm báo cáo SEO. Đặt Cloudflare Access trước bản tự host. Mỗi điểm trong lưới địa phương là một lượt gọi trả phí: luôn báo chi phí trước khi chạy hàng loạt.

**VoiceStudio** cho lồng tiếng video ngắn, sách nói, đào tạo. Chạy trên máy có GPU. Nối vào hệ AI Video qua API cục bộ hoặc MCP của nó, theo phương pháp ở tài liệu build-app/02.

**OpenWhispr** cho cá nhân Sao và đội: đọc thay gõ, chép lời cuộc họp. Ghi chú cuộc họp có dữ liệu khách: để mặc định chạy local, không bật đồng bộ cloud.

**Cap** cho quay video hướng dẫn sử dụng app, gửi khách, đào tạo. Dùng R2 làm kho lưu, gắn với trang hướng dẫn trong app theo tài liệu build-app/03.

**Open Generative AI** chỉ dùng khi chấp nhận trả MuAPI, hoặc có máy GPU để chạy local. Với hệ AI Video của Sao, đi qua AI Gateway và chọn nhà cung cấp trực tiếp thường minh bạch hơn. README đẩy mạnh gói white label của MuAPI; đó là quảng cáo, không phải điều kiện dùng.

## Luật tự host chung

1. Kiểm repo bằng `kiem-tra-repo`, ghim commit hoặc bản phát hành đã kiểm.
2. Không dùng lệnh cài kiểu tải về rồi chạy thẳng từ trang của dự án. Tải bản phát hành trên GitHub, đối chiếu checksum nếu có.
3. Tắt telemetry và tự kiểm bản mới ngay khi cài. Với Cap, để trống khóa Tinybird nếu không cần thống kê người xem.
4. Đặt sau xác thực: Cloudflare Access, mạng riêng hoặc tài khoản có mật khẩu mạnh.
5. AGPL: dùng nội bộ hay cho khách dùng bản nguyên gốc thì được; sửa mã rồi cho người khác dùng qua mạng thì phải mở mã đã sửa.
6. Ghi nhịp tim và lỗi của từng phân hệ tự host về Hub giám sát.
7. Có kế hoạch sao lưu dữ liệu và cách nâng bản.

## Luật đạo đức cho giọng nói và gương mặt

- Chỉ nhân bản giọng khi có sự đồng ý của chủ giọng; VoiceStudio cũng ghi rõ điều này và cấm mạo danh, lừa đảo.
- Ghi nhận đồng ý bằng văn bản cho giọng của người khác, kể cả nhân viên.
- Không dùng giọng nhân bản để gọi điện, nhắn tin cho khách như thể người đó đang nói.
- Giấy phép của từng model giọng là riêng, xem trong trình quản lý model trước khi dùng thương mại.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| anil-matcha/open-generative-ai @ 7da53c0 | Vàng | MIT, phát hiện ít. Vàng vì lời gọi và nội dung đi qua dịch vụ MuAPI của bên thứ ba |
| debpalash/voicestudio @ 2bb2130 | Vàng | AGPL 3.0. 148 lệnh tải về rồi chạy đều nằm trong tài liệu, README và trình cài từ trang `voicestudio.sh`; repo còn có công cụ chặn lừa đảo trong issue. Không dùng trình cài từ trang web; tải bản phát hành trên GitHub |
| every-app/open-seo @ af3f995 | Xanh | MIT. Các phát hiện là chỉ dẫn trong skill của chính nó, ví dụ phải báo chi phí trước khi gọi dữ liệu trả phí |
| CapSoftware/Cap @ 00288c3 | Vàng | AGPL 3.0 cho phần lớn mã. Lệnh cài CLI tải về rồi chạy từ `cap.so` trong tài liệu; có tệp nhị phân trong repo; thống kê người xem qua Tinybird |
| OpenWhispr/openwhispr @ 007826d | Vàng | MIT. Có script chạy sau khi cài gói để vá thư viện và cài phụ thuộc của Electron; dùng bản phát hành đã đóng gói thay vì build từ mã |
