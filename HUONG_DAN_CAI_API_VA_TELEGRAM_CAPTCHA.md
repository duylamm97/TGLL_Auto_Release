# Hướng Dẫn Cài Đặt API Giải Captcha AI & Telegram Bot (TGLL Auto)

Áp dụng cho Tab **GIẢI CAPTCHA AI** trên **Tool TGLL Auto** (`v3.3.53` trở lên).

## Cơ chế hoạt động
1. **Ưu tiên 1 (Tự động bằng Vision AI):** Tool dùng Google Gemini (miễn phí) hoặc Claude (trả phí) để tự đọc và giải Captcha ngay lập tức.
2. **Ưu tiên 2 (Dự phòng qua Telegram):** Nếu AI chưa bật, giải chưa kịp hoặc chạm hạn mức (quota), Tool tự gửi ảnh Captcha qua Telegram Bot để bạn bấm nút hoặc trả lời trực tiếp trên điện thoại / máy tính.
3. **Ưu tiên 3 (Tự gỡ Khóa Dame):** Nếu lỡ Captcha hoặc bị khóa dame, Tool tự Relog chọn lại nhân vật để gỡ khóa (bật/tắt tại Khung 3).

> **Bố cục Tab `GIẢI CAPTCHA AI` từ trên xuống dưới:**
> - **Khung 1:** Cảnh báo & giải mã Captcha qua Telegram Bot
> - **Khung 2:** Giải Captcha tự động bằng Vision AI (Google Gemini Free / Anthropic Claude)
> - **Khung 3:** Cơ chế tự gỡ Khóa Dame (khi không giải Captcha kịp)

---

## Phần 1: Tạo Google Gemini API Key (Miễn phí - Khuyên dùng)

### Bước 1: Mở Google AI Studio
- Truy cập: https://aistudio.google.com/apikey
- Bấm **Sign in** và đăng nhập bằng tài khoản **Gmail**.
- Nếu lần đầu vào Google AI Studio: tích đồng ý điều khoản (*I accept the Terms of Service*) rồi bấm **Continue**.

### Bước 2: Tạo API Key mới
1. Bấm nút **Create API key** (Tạo khóa API).
2. Chọn tạo khóa:
   - Chưa có Project: chọn **Create API key in new project**.
   - Đã có sẵn Project: chọn 1 Project bất kỳ -> bấm **Create API key in existing project**.
3. Chờ 3 - 5 giây để Google sinh khóa API (chuỗi bắt đầu bằng `AIzaSy...`).
4. Bấm **Copy** ngay bên cạnh chuỗi key (không để dư khoảng trắng đầu/cuối).

### Bước 3: Dán vào Tool & Kiểm tra kết nối
1. Mở **Tool TGLL Auto** -> chọn Tab **GIẢI CAPTCHA AI**.
2. Tại **Khung 2 (GIẢI CAPTCHA TỰ ĐỘNG BẰNG VISION AI)**:
   - Tích chọn: **Bật tự động giải Captcha bằng AI (ưu tiên AI trước khi gửi Telegram)**.
   - Chọn: **Google Gemini AI (Miễn phí - Mới nhất)**.
   - Dán chuỗi `AIzaSy...` vào ô **Gemini API Key**.
   - Ô **Mô hình Gemini**: giữ nguyên mặc định `gemini-3.1-flash-lite` *(khi model chạm hạn mức 429, Tool tự xoay vòng sang model dự phòng)*.
3. Bấm nút **Kiểm Tra Kết Nối Gemini Vision AI (Free)**.
4. Dòng trạng thái bên dưới báo kết nối thành công là hoàn tất Phần 1.

### (Tùy chọn) Dùng Anthropic Claude AI (Trả phí)
1. Truy cập https://console.anthropic.com/settings/keys -> tạo API Key (bắt đầu bằng `sk-ant-...`).
2. Trong Khung 2 của Tool, chọn **Anthropic Claude AI (Trả phí)** -> dán key -> chọn model (`claude-haiku-4-5` hoặc `claude-sonnet-4-5`) -> bấm **Kiểm Tra Kết Nối & Đồng Bộ Claude Vision API**.

---

## Phần 2: Cài Đặt Telegram Bot Giải Captcha & Nhận Thông Báo

### Bước 1: Tạo Bot Telegram qua `@BotFather`
1. Mở Telegram (điện thoại hoặc máy tính), truy cập đúng tài khoản có tích xanh: https://t.me/BotFather
2. Bấm **Start** -> gửi lệnh:
   ```
   /newbot
   ```
3. Nhập **tên hiển thị** cho Bot (VD: `LangLa Captcha Bot`).
4. Nhập **username** cho Bot *(viết liền không dấu, bắt buộc kết thúc bằng `bot` và không trùng ai, VD: `langla_captcha_2026_bot`)*.
5. `@BotFather` trả về chuỗi **HTTP API Token** (dạng `1234567890:ABCdefGHIjklMNO...`) -> **Copy chính xác chuỗi Token này**.

### Bước 2: Kích hoạt Bot & Lấy Chat ID tự động trên Tool
1. Trong tin nhắn của `@BotFather`, bấm vào link `t.me/<username_bot>` vừa tạo -> bấm **Start** (hoặc gửi `/start`).
   - **Bắt buộc:** Phải nhắn `/start` cho Bot trước thì Bot mới có quyền gửi tin nhắn cho bạn và Tool mới đọc được Chat ID.
2. Mở **Tool TGLL Auto** -> Tab **GIẢI CAPTCHA AI** -> **Khung 1**:
   - Dán Token vào ô **Bot Token Telegram (từ @BotFather)**.
   - Bấm nút **Lấy Chat ID Tự Động**. Tool tự đọc tin nhắn `/start` và điền số Chat ID vào ô bên dưới.
   - *(Dự phòng thủ công: nhắn tin cho https://t.me/userinfobot để lấy dãy số `Id` rồi dán vào ô Chat ID).*

### Bước 3: Kiểm tra kết nối & Cấu hình chống spam
1. Bấm **Gửi Thử Tin Nhắn Telegram**. Nhận được tin nhắn test trên Telegram là hoàn tất.
2. Ở mục **Mức thông báo đẩy về Telegram (chống spam)**, khuyên chọn **Chỉ Cảnh báo & Hoàn tất chuỗi (Khuyên dùng)**.

### Cách giải Captcha & lệnh nhanh trên Telegram
- **Giải Captcha:** Khi Bot gửi ảnh Captcha, bấm nút đáp án (nếu có) hoặc **Reply (Trả lời)** trực tiếp vào ảnh theo cú pháp trong tin nhắn.
- **Lệnh nhanh gửi cho Bot:**
  - `/progress` — Xem bảng tiến độ gọn của tất cả tài khoản + nút thao tác nhanh.
  - `/loi` — Chỉ liệt kê các tài khoản đang gặp lỗi.
  - `/log` — Tải file log chẩn đoán lỗi trực tiếp từ máy/VPS.

---

## Phần 3: Cơ Chế Tự Gỡ Khóa Dame (Khung 3)
Nên giữ mặc định:
- Tích chọn **Tự động Relog chọn lại nhân vật khi phát hiện Khóa Dame hoặc hụt Captcha**.
- Tích chọn **Tạm hoãn tự Relog khi đang trong Hang Vĩ Thú sau 10p (tránh mất lượt hang)**.
- Giãn cách Relog: `90` giây | Giới hạn tối đa: `3` lần/đợt.
- Khi cần xử lý tay ngay, bấm **Relog Gỡ Khóa Dame Ngay**.

---

## Phần 4: Xử Lý Lỗi Thường Gặp & Lưu Ý Khi Treo Nhiều VPS
| Tình huống | Nguyên nhân & Cách xử lý |
| --- | --- |
| Bấm **Lấy Chat ID Tự Động** không ra số | Chưa bấm **Start** / nhắn tin cho Bot vừa tạo. Mở `t.me/<username_bot>`, gửi `/start` rồi bấm lại nút trên Tool. |
| Gemini báo lỗi `400 / API key not valid` | Copy thiếu ký tự hoặc dính khoảng trắng đầu/cuối. Copy lại đúng chuỗi `AIzaSy...`. |
| Gemini báo lỗi `429 (Quota exceeded)` | Key miễn phí chạm giới hạn lượt gọi/phút hoặc ngày. Tool tự chuyển sang Telegram dự phòng; nên tạo thêm key từ Gmail khác nếu treo nhiều acc. |
| Treo nhiều máy / VPS cùng lúc | Mỗi máy/VPS **nên tạo 1 Bot Telegram riêng** (miễn phí trên `@BotFather`) để tránh xung đột khi nhiều máy cùng đọc tin nhắn của 1 Bot. |
| Bảo mật | Không chia sẻ API Key và Telegram Bot Token cho người khác. |