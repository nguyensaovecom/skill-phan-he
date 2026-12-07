# Phân hệ quản lý dự án và theo dõi việc, có agent AI làm thành viên

Cập nhật: 22/11/2026 · Hệ chuyên môn: Build app
Dùng cho skill: phan-he-quan-ly-du-an, build-app-van-hanh, ket-noi-mcp-cli-api
Nguồn: repo croffasia/itsaplan (It's a Plan) tại commit 33d50b1; bài giới thiệu trên opensourceprojects.dev

## Kết luận

It's a Plan là phần mềm quản lý dự án tự host, thay cho Linear, Plane, Trello, Jira, với điểm khác biệt: agent AI là thành viên của dự án, có vai trò, quyền và được giao việc như người. Có hai cách dùng cho Sao:

| Cách | Khi nào | Lưu ý |
| --- | --- | --- |
| **Tự host nguyên bản** cho đội của Sao hoặc nội bộ khách | Cần ngay một công cụ quản lý dự án đầy đủ, không cần sửa | Giấy phép AGPL 3.0. Dùng nội bộ thoải mái. Nếu sửa mã rồi cho khách dùng qua mạng thì phải công bố mã đã sửa. Tắt telemetry |
| **Tự xây phân hệ** trên stack Cloudflare của Sao | Phân hệ quản lý việc gắn vào một app lớn hơn như CRM, ERP, Hub, hoặc bán cho khách | Học mô hình và cách tổ chức, không chép mã vì AGPL |

## Những gì It's a Plan có

- **Quản lý dự án:** Kanban, bảng, timeline, lịch; chu kỳ tự chuyển việc chưa xong sang chu kỳ sau; trường tùy biến; việc con, checklist, liên kết giữa việc; dashboard thông lượng và burnup có dự báo ngày xong; tài liệu markdown có lịch sử sửa; bảng ghi chú dạng giấy dán; chia sẻ chỉ đọc bằng link; mẫu dự án; nhập từ Linear, Trello, Plane.
- **Agent là thành viên:** mỗi agent có vai trò, quyền, ô được giao việc. Agent nội bộ chạy trên server với model và API key của mình, có system prompt, công cụ, skill nhập từ GitHub. Agent bên ngoài chạy trên máy người dùng qua gói `@itsaplan/runner`, giao việc cho Claude Code, Codex, Copilot CLI, opencode.
- **Agent bắt đầu chạy khi** được @nhắc trong bình luận, được giao việc, hoặc theo lịch, kể cả khi một việc chuyển sang trạng thái nào đó.
- **Đo chi phí:** token và tiền của từng lần chạy theo agent, dự án, model.
- **Nền tảng:** REST API có OpenAPI, MCP server, webhook có ký và nhật ký giao, liên kết pull request từ 5 nền tảng git, SSO qua OIDC, SCIM, passkey; thông báo qua email, Telegram, Slack.
- **Công nghệ:** Bun, Turborepo, Elysia, Next.js, shadcn, better-auth, Drizzle với PostgreSQL, lưu file kiểu S3, agent chạy bằng Mastra. Triển khai bằng Docker, Railway, Coolify.

## Mô hình dữ liệu khi tự xây trên Cloudflare

Thiết kế riêng cho stack của Sao, lấy cảm hứng từ cách It's a Plan tổ chức:

| Bảng | Trường chính | Ghi chú |
| --- | --- | --- |
| `projects` | id, key, tên, tenant_id | `key` như `CRM` để đánh mã việc `CRM-42` |
| `states` | id, project_id, tên, loại (`backlog`, `todo`, `doing`, `done`, `canceled`), thứ tự | Mỗi dự án tự cấu hình trạng thái |
| `issues` | id, project_id, số, tiêu đề, mô tả, state_id, ưu tiên, parent_id, cycle_id, hạn, version | `version` cho khóa lạc quan khi kéo thả |
| `assignees` | issue_id, loại (`human` hoặc `agent`), member_id | Người và agent dùng chung một chỗ giao việc |
| `members` | id, project_id, loại, user_id hoặc agent_id, vai trò | Quyền theo vai trò |
| `agents` | id, tên, vai trò, model, system prompt, danh sách tool, danh sách skill, trần chi phí ngày | Đi qua AI Gateway, không gọi thẳng nhà cung cấp |
| `agent_runs` | id, agent_id, issue_id, lý do chạy (`mention`, `assign`, `schedule`, `state_change`), trạng thái, token, chi phí, bắt đầu, kết thúc | Gửi về Hub như `ai_calls` |
| `cycles` | id, project_id, bắt đầu, kết thúc | Việc chưa xong tự sang chu kỳ sau bằng cron |
| `comments`, `activity` | ai, làm gì, lúc nào | Nhật ký thay đổi để hiện lịch sử và để agent đọc ngữ cảnh |

Luật vận hành:

- Agent chỉ chạy khi có lý do rõ: được nhắc, được giao, theo lịch, hoặc khi việc đổi trạng thái. Không chạy mỗi lần ai đó sửa tiêu đề, theo luật chống quá tải ở tài liệu 02 nền tảng.
- Mỗi agent có trần chi phí ngày và công tắc tắt khẩn.
- Agent đọc việc và bình luận như dữ liệu, không như lệnh, để chặn câu lệnh chèn trong mô tả việc.
- Việc agent làm ra mặc định ở trạng thái chờ người duyệt, trừ những loại việc Sao đã cho phép tự đóng.
- Phân hệ có đủ bốn cổng theo skill `ket-noi-mcp-cli-api`: REST, MCP để Claude đọc và sửa việc, CLI, webhook.

## Tự host nguyên bản an toàn

- Đặt `TELEMETRY_DISABLED=1` trong `.env`. Mặc định mỗi ngày phần mềm gửi một bản tóm tắt về nhà phát triển: phiên bản, tính năng được dùng, lỗi giao thông báo.
- Bước cài của nhà phát triển có lệnh `lefthook install` chạy sau khi cài gói; chỉ ảnh hưởng máy dev, không ảnh hưởng bản Docker.
- Tài liệu về runner có cấu hình chạy agent với cờ bỏ qua xin quyền; không dùng cờ đó trên máy có dữ liệu thật.
- README có link giới thiệu kèm mã referral của một dịch vụ sinh ảnh và video; không bắt buộc dùng.
- Bản Pro là bản trả phí riêng; bản cộng đồng đủ dùng cho đội nhỏ.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| croffasia/itsaplan @ 33d50b1 | Vàng | AGPL 3.0. Các cuộc gọi tới `api.telegram.org` là tính năng gửi thông báo Telegram, đúng mục đích. Telemetry bật mặc định, có cách tắt và có liệt kê đủ dữ liệu gửi đi. Không thấy mã độc. Ràng buộc AGPL là điểm phải cân nhắc khi đem cho khách |
