# Phân hệ tài chính: quản trị tài chính cá nhân, doanh nghiệp và app trading

Cập nhật: 22/11/2026 · Hệ chuyên môn: Build app
Dùng cho skill: phan-he-tai-chinh, build-app-van-hanh, kien-truc-he-thong-van-hanh
Nguồn: repo we-promise/sure tại commit 3dbad35 (bản cộng đồng của Maybe Finance)

## Kết luận

Sure là app quản lý tài chính cá nhân mã nguồn mở, kế thừa Maybe Finance, đội gốc đã chi gần 1 triệu đô để xây rồi mở mã khi mô hình kinh doanh không thành. App có dòng tiền, tài sản ròng, chi tiêu, ngân sách, danh mục đầu tư, trợ lý AI hỏi chỗ nào nên cắt giảm, chạy trên web, macOS, điện thoại, API và cho agent AI dùng. Giấy phép AGPL 3.0, viết bằng Ruby on Rails.

Giá trị lớn nhất với Sao là **mô hình dữ liệu và luật nghiệp vụ tiền đã được kiểm qua sản phẩm thật**: tài khoản, bút toán, giao dịch, số dư theo ngày, lô nắm giữ và lô bán, ngân sách, danh mục, nhập dữ liệu, đồng bộ ngân hàng. Dùng để thiết kế phân hệ tài chính trên stack của Sao, không chép mã vì AGPL.

## Hai cách dùng

| Cách | Khi nào | Lưu ý |
| --- | --- | --- |
| Tự host Sure nguyên bản | Quản lý tài chính cá nhân của Sao hoặc gia đình, một doanh nghiệp nhỏ dùng nội bộ | Docker. Để trống `POSTHOG_KEY` để không gửi số liệu. AI dùng model chạy trên máy qua Ollama hoặc model trả phí không train dữ liệu |
| Tự xây phân hệ | Phân hệ tài chính trong ERP, CRM, app quản trị cho khách, app trading | Học mô hình, viết mới trên Cloudflare |

## Mô hình dữ liệu tiền

| Bảng | Vai trò | Luật |
| --- | --- | --- |
| `accounts` | Tài khoản: tiền mặt, ngân hàng, thẻ tín dụng, khoản vay, đầu tư, crypto, tài sản khác | Có loại tài sản hoặc nợ, đơn vị tiền tệ |
| `entries` | Mọi biến động gắn với tài khoản và ngày | Là nguồn sự thật; số dư suy ra từ đây |
| `transactions` | Chi tiết của một entry thu chi: danh mục, đối tác, ghi chú, nhãn | Chuyển khoản giữa hai tài khoản của mình ghép thành một cặp, không tính là thu hay chi |
| `balances` | Số dư theo ngày của từng tài khoản | Tính lại được từ entries; có mốc số dư đã đối chiếu để neo |
| `holdings`, `holding_lots`, `lot_disposals` | Danh mục đầu tư theo lô mua, lô bán | Tính lãi lỗ theo lô; ghi rõ phương pháp như FIFO |
| `categories`, `budgets`, `budget_categories` | Danh mục chi tiêu, ngân sách theo tháng | Danh mục có cha con |
| `merchants` | Đối tác, cửa hàng | AI gợi ý, người xác nhận |
| `imports` | Lô nhập từ CSV, sao kê | Mỗi lô có mã, xem trước, hoàn tác được |
| `exchange_rates` | Tỷ giá theo ngày | Quy đổi về tiền gốc khi tính tài sản ròng |

## Luật nghiệp vụ tiền, áp cho mọi app của Sao

1. Lưu tiền bằng số nguyên theo đơn vị nhỏ nhất. VND không có phần lẻ; USD lưu theo cent. Không dùng số thực dấu phẩy động.
2. Mỗi số tiền đi kèm mã tiền tệ. Tỷ giá lưu theo ngày, có nguồn.
3. Bút toán đã chốt không sửa, chỉ ghi bút toán điều chỉnh. Mọi thay đổi có nhật ký ai, khi nào, vì sao.
4. Số dư là số suy ra, không phải số nhập tay, trừ mốc đối chiếu với sao kê ngân hàng.
5. Nhập dữ liệu chống trùng bằng khóa từ nguồn: mã giao dịch ngân hàng, hoặc băm của ngày, số tiền, nội dung, tài khoản.
6. Đối chiếu định kỳ với sao kê; chênh lệch hiện rõ cho người xử lý.
7. Quyền theo vai: người xem, người nhập, người duyệt, kế toán trưởng.

## Đồng bộ ngân hàng ở Việt Nam

Sure đồng bộ qua các nhà cung cấp nước ngoài như Plaid, SimpleFIN, Akahu, cùng các sàn và ví như Binance, Coinbase, Brex. Các dịch vụ này không phủ ngân hàng Việt Nam. Với Việt Nam:

- Dịch vụ nhận biến động số dư qua webhook như Casso, SePay: đọc kỹ điều khoản, cách họ truy cập tài khoản, và chỉ cấp quyền đọc.
- Nhập sao kê CSV hoặc Excel từ internet banking, có bộ ánh xạ cột cho từng ngân hàng.
- Mã VietQR cho chiều thu tiền, đối soát bằng nội dung chuyển khoản có mã đơn.

## AI trong phân hệ tài chính

- Dữ liệu tài chính là dữ liệu nhạy cảm. Không gửi lên làn AI có quyền train. Dùng Workers AI, model trả phí có cam kết không train, hoặc model chạy trên máy.
- Việc giao AI: phân loại giao dịch, nhận diện đối tác, tóm tắt chi tiêu tháng, trả lời câu hỏi kiểu "tháng này chi nhiều nhất vào đâu". AI chỉ đề xuất; con số trong báo cáo luôn tính bằng truy vấn, không để AI tự tính.
- Sure cho phép giới hạn số giao dịch mỗi lần gọi AI. Hệ của Sao làm theo luật chống quá tải ở tài liệu 02 nền tảng.

## App trading

- Tách dữ liệu thị trường, sổ lệnh, danh mục, rủi ro. Dữ liệu giá ghi rõ độ trễ và nguồn.
- Không đưa lời khuyên đầu tư tự động cho người dùng cuối; hiển thị cảnh báo rủi ro.
- Lệnh đặt ra sàn đi qua bước xác nhận, có giới hạn khối lượng và lỗ tối đa ngày.
- Kiểm quy định pháp lý về chứng khoán, tài sản số và giấy phép trước khi đem bán; Claude không phải luật sư hay cố vấn tài chính.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| we-promise/sure @ 3dbad35 | Vàng | AGPL 3.0. Hai phát hiện nghiêm trọng là lệnh tải về rồi chạy trong Dockerfile môi trường dev và trong tài liệu cài Ollama, không tự chạy khi tự host bằng Docker. Các phát hiện đọc khóa nằm trong workflow ký app iOS. Có tích hợp PostHog, để trống `POSTHOG_KEY` là không gửi |
