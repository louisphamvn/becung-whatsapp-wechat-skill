---
name: tuong-tac-whatsapp-wechat
description: Tự động tương tác với WhatsApp và WeChat qua web version (mở browser, tìm chat, đọc tin nhắn mới, draft/gửi reply, gửi báo giá). Sử dụng khi cần kiểm tra tin nhắn từ khách hàng/supplier, đàm phán giá, hoặc gửi thông tin đơn hàng. Luôn approve trước khi gửi tin nhắn thật.
license: MIT
version: 1.0
author: Louis with Grok assistance
---

# Skill Instructions: Tương Tác WhatsApp / WeChat Cho Bé Cưng

## Khi nào sử dụng skill này?
- Kiểm tra tin nhắn mới trên WhatsApp/WeChat từ khách hàng (siêu thị/nhà nhập khẩu châu Á) hoặc supplier.
- Draft reply dựa trên dữ liệu (giá cả từ Excel, điều kiện thanh toán).
- Gửi yêu cầu báo giá đến supplier.
- Chuyển thông tin đơn hàng sau đàm phán.
- Luôn hỏi approve từ người dùng trước khi gửi bất kỳ tin nhắn nào.

## Quy trình thực hiện (step-by-step cho agent):
1. Mở trình duyệt (built-in browser tool) và truy cập:
   - WhatsApp: https://web.whatsapp.com
   - WeChat: https://web.wechat.com
   (Nếu chưa login, dừng và yêu cầu người dùng scan QR code thủ công lần đầu).

2. Tìm chat/contact:
   - Sử dụng search box để tìm theo tên/số điện thoại (ví dụ: "Khách hàng A" hoặc "+84xxxxxxxx").
   - Click vào chat để mở.

3. Đọc tin nhắn mới:
   - Scroll đến tin nhắn mới nhất.
   - Tóm tắt nội dung (sử dụng local model để phân tích: có chứa "giá", "order", "thanh toán"?).
   - Nếu liên quan đến báo giá/đơn hàng, trích xuất key info (sản phẩm, số lượng, yêu cầu).

4. Draft reply:
   - Dựa trên lịch sử kinh doanh (nếu có file Excel), draft tin nhắn lịch sự, đa ngôn ngữ (tiếng Việt/Anh/Trung).
   - Ví dụ: "Chào anh/chị, báo giá mới nhất là X USD/đơn vị, điều kiện thanh toán TT 30% trước, giao hàng CIF."
   - Hiển thị draft cho người dùng approve/edit.

5. Gửi tin nhắn (nếu approved):
   - Type draft vào input box.
   - Press Enter để gửi.
   - Lưu log (screenshot hoặc text) vào folder Documents/BeCung/logs.

6. Xử lý lỗi:
   - Nếu không tìm thấy chat: Thông báo "Không tìm thấy contact, vui lòng kiểm tra tên/số".
   - Nếu browser không load: Yêu cầu restart hoặc check internet.

## Optional Resources (nếu repo có)
- scripts/whatsapp_browser.py: Script Python dùng Playwright để automate (nếu Accomplish hỗ trợ execute local script).
- templates/reply_template.txt: Mẫu tin nhắn chào hàng.

Lưu ý: Skill này dựa trên browser automation (an toàn, approve từng bước). Không dùng API chính thức trừ khi bạn có token WhatsApp Business.
