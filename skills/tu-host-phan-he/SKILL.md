---
name: "tu-host-phan-he"
description: "Tự host các công cụ mã nguồn mở thay dịch vụ trả phí và nối vào hệ thống của Sao: Open Generative AI thay Runway, VoiceStudio thay ElevenLabs, OpenSEO thay Semrush, Cap thay Loom, OpenWhispr thay Wispr Flow, và công cụ tương tự sau này. Dùng khi Sao nói tự host, self-host, thay phần mềm trả phí, lồng tiếng, nhân bản giọng, SEO, quay màn hình, đọc thay gõ."
---

# Tự host phân hệ

Phân hệ của hệ chuyên môn Build app. Luôn gọi `kiem-tra-repo` trước khi cài; khi nối vào app thì chạy cùng bộ ba skill lõi và `ket-noi-mcp-cli-api`.

## Luật đánh giá trước khi khuyên

Lời quảng cáo "thay dịch vụ X miễn phí, không giới hạn" thường đúng một phần. Trước khi khuyên, trả lời Sao 5 câu: có cần trả tiền API hay dữ liệu nào không; cần máy gì, có cần GPU không; giấy phép gì, có AGPL không; dữ liệu đi đâu; ai bảo trì, nâng bản thế nào.

## Năm phân hệ đã kiểm

| Phân hệ | Thay | Sự thật | Giấy phép | Chạy ở đâu | Commit |
|---|---|---|---|---|---|
| Open Generative AI | Runway, Higgsfield | Giao diện trên MuAPI trả phí; chạy local chỉ ở bản desktop, cần GPU | MIT | Web, desktop | 7da53c0 |
| VoiceStudio | ElevenLabs | Chạy trên máy thật: nhân bản giọng, thiết kế giọng, lồng tiếng, chép lời; CPU chạy được nhưng chậm | AGPL 3.0 | Windows, macOS Apple Silicon, Linux | 2bb2130 |
| OpenSEO | Semrush, Ahrefs | Từ khóa, thứ hạng, đối thủ, backlink, audit, hiện diện trên AI; có MCP; dữ liệu từ DataForSEO trả theo lượt | MIT | Cloudflare hoặc Docker | af3f995 |
| Cap | Loom | Quay màn hình, link chia sẻ, bình luận, chép lời; lưu R2 hoặc S3 | AGPL 3.0, trừ vài crate MIT | Desktop; web Docker Compose | 00288c3 |
| OpenWhispr | Wispr Flow | Đọc thay gõ, dịch khi đọc, chép lời họp có phân người nói; model local Whisper, Parakeet; có MCP | MIT | Desktop Electron | 007826d |

Gợi ý dùng: OpenSEO cho dịch vụ SEO và web khách, nối MCP vào Claude; VoiceStudio cho lồng tiếng trong hệ AI Video; OpenWhispr cho cá nhân và đội, để chạy local khi có dữ liệu khách; Cap cho video hướng dẫn sử dụng app lưu trên R2; Open Generative AI chỉ khi chấp nhận trả MuAPI hoặc có GPU.

## Luật tự host

1. Kiểm bằng `kiem-tra-repo`, ghim commit hoặc bản phát hành đã kiểm.
2. Không dùng lệnh cài tải về rồi chạy thẳng từ trang của dự án như `voicestudio.sh/install` hay `cap.so/install-cli.sh`. Tải bản phát hành trên GitHub, đối chiếu checksum nếu có.
3. Tắt telemetry và tự kiểm bản mới ngay khi cài. Với Cap, để trống khóa Tinybird nếu không cần thống kê người xem.
4. Đặt sau xác thực: Cloudflare Access, mạng riêng, hoặc tài khoản mật khẩu mạnh.
5. AGPL: dùng bản gốc thì được; sửa mã rồi cho người khác dùng qua mạng thì phải mở mã đã sửa. Nói rõ với Sao khi công cụ sẽ phục vụ khách.
6. Nhịp tim và lỗi của mỗi phân hệ tự host gửi về Hub giám sát.
7. Có kế hoạch sao lưu và nâng bản. Nâng bản là mã mới, kiểm lại trước.
8. Báo trước chi phí khi công cụ gọi dữ liệu trả phí theo lượt, ví dụ DataForSEO.

## Luật giọng nói và gương mặt

- Chỉ nhân bản giọng khi có đồng ý của chủ giọng, ghi bằng văn bản, kể cả giọng nhân viên.
- Không dùng giọng nhân bản để gọi điện, nhắn tin cho khách như thể người đó đang nói.
- Kiểm giấy phép từng model giọng trước khi dùng thương mại.

## Kho kiến thức

Đọc `kien-thuc/11-tu-host-5-phan-he.md` trong repo `nguyensaovecom/skill-phan-he`; không được thì tìm Google Doc "Build app 11 · Tự host 5 phân hệ" trên Drive. Công cụ tự host mới thì thêm vào bảng của skill và file `kien-thuc/` trong repo GitHub, theo `sao-home/docs/cap-nhat-skill.md`.