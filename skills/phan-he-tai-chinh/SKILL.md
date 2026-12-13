---
name: "phan-he-tai-chinh"
description: "Dựng phân hệ tài chính trong app của Sao: quản trị dòng tiền, tài sản ròng, chi tiêu, ngân sách, danh mục đầu tư, đối soát ngân hàng, app trading, hoặc tự host Sure. Dùng khi Sao nói tài chính, quản trị tài chính, dòng tiền, thu chi, ngân sách, công nợ, đối soát, sổ quỹ, trading, đầu tư, Sure, Maybe Finance. Luôn nạp cùng bộ ba skill lõi."
---

# Phân hệ tài chính

Phân hệ của hệ chuyên môn Build app, học từ Sure, bản cộng đồng của Maybe Finance. Luôn chạy cùng `kien-truc-he-thong-van-hanh`, `build-app-van-hanh`, `do-luong-hanh-vi`.

## Chọn cách làm

| Tình huống | Cách |
|---|---|
| Tài chính cá nhân, gia đình, doanh nghiệp nhỏ dùng nội bộ | Tự host Sure bằng Docker, để trống `POSTHOG_KEY`, AI dùng model chạy trên máy hoặc trả phí không train |
| Phân hệ tài chính trong app cho khách, ERP, CRM, app trading | Tự xây trên stack Cloudflare. Sure là AGPL 3.0: học mô hình, không chép mã |

## Luật tiền, không ngoại lệ

1. Lưu tiền bằng số nguyên theo đơn vị nhỏ nhất. VND không có phần lẻ. Không dùng số thực.
2. Mọi số tiền có mã tiền tệ. Tỷ giá lưu theo ngày, có nguồn.
3. Bút toán đã chốt không sửa, chỉ ghi bút toán điều chỉnh. Mọi thay đổi có nhật ký.
4. Số dư suy ra từ bút toán, không nhập tay, trừ mốc đối chiếu với sao kê.
5. Chuyển khoản giữa hai tài khoản của mình ghép thành cặp, không tính là thu hay chi.
6. Nhập dữ liệu chống trùng bằng mã giao dịch của nguồn hoặc băm ngày, số tiền, nội dung, tài khoản. Lô nhập xem trước và hoàn tác được.
7. Đối chiếu định kỳ, chênh lệch hiện rõ cho người xử lý.
8. Quyền theo vai: xem, nhập, duyệt, kế toán trưởng.

## Mô hình dữ liệu

`accounts` theo loại tài sản hoặc nợ; `entries` là nguồn sự thật; `transactions` gắn danh mục, đối tác, nhãn; `balances` theo ngày tính lại được; `holdings`, `holding_lots`, `lot_disposals` cho đầu tư theo lô, ghi rõ phương pháp tính lãi lỗ; `categories` có cha con; `budgets`; `merchants`; `imports`; `exchange_rates`.

## Đồng bộ ngân hàng ở Việt Nam

Các nhà cung cấp của Sure như Plaid, SimpleFIN không phủ ngân hàng Việt Nam. Dùng: dịch vụ webhook biến động số dư như Casso, SePay sau khi đọc điều khoản và chỉ cấp quyền đọc; nhập sao kê có bộ ánh xạ cột theo ngân hàng; VietQR cho chiều thu tiền, đối soát theo mã đơn trong nội dung chuyển khoản.

## AI trong tài chính

- Dữ liệu tài chính không đi làn AI có quyền train.
- AI phân loại giao dịch, nhận diện đối tác, tóm tắt chi tiêu, trả lời câu hỏi về chi tiêu. AI chỉ đề xuất; con số trong báo cáo luôn tính bằng truy vấn.
- Giới hạn số giao dịch mỗi lần gọi AI và áp luật chống quá tải.

## App trading

- Tách dữ liệu thị trường, sổ lệnh, danh mục, rủi ro. Giá ghi rõ nguồn và độ trễ.
- Lệnh ra sàn qua bước xác nhận, có giới hạn khối lượng và lỗ tối đa ngày.
- Không tự động đưa lời khuyên đầu tư cho người dùng cuối; có cảnh báo rủi ro.
- Nhắc Sao kiểm quy định về chứng khoán, tài sản số, giấy phép trước khi bán; Claude không phải luật sư hay cố vấn tài chính.

## Cổng phát hành riêng

- Test luật tiền: cộng trừ số nguyên, đa tiền tệ, chuyển khoản nội bộ, nhập trùng, hoàn tác lô nhập.
- Số dư tính lại từ đầu khớp số dư đang lưu.
- Báo cáo khớp với truy vấn gốc, không có số do AI tự tính.

## Kho kiến thức

Đọc `kien-thuc/07-phan-he-tai-chinh.md` trong repo `nguyensaovecom/skill-phan-he`; không được thì tìm Google Doc "Build app 07 · Phân hệ tài chính" trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).