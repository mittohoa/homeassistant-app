# Quản Gia

Ứng dụng quản lý đồ đạc trong nhà theo **vị trí thực tế** — offline-first, có AI hỗ trợ, mã QR, bảo hành/mượn/bảo trì, sao lưu & đồng bộ.

> Số phiên bản xem ở tiêu đề Release.

## Tải về
- **Điện thoại Android phổ biến (64-bit):** `app-arm64-v8a-release.apk` ⭐
- Máy 32-bit cũ: `app-armeabi-v7a-release.apk`
- Máy ảo/x86: `app-x86_64-release.apk`

> Mở file APK để cài. Nếu được hỏi, cho phép "cài từ nguồn không xác định".

## ✨ Mới trong 1.1.0
- 🗂️ **Danh mục đa cấp** + mẫu thông số theo loại đồ; thuộc tính **kiểu số** để thống kê.
- 📊 **Báo cáo 4 tab** (Tài sản · Cảnh báo · Hoạt động · Thông số).
- 🔐 **Khóa app bằng sinh trắc học**; 🧩 **widget màn hình chính Android**.
- 🗑️ **Xóa theo bộ lọc** + thùng rác (xóa vĩnh viễn DB+ảnh); 🎙️ **nhập giọng nói**.
- ✨ **Onboarding** + splash mới; 📱 **giao diện thích ứng** (điện thoại/tablet/desktop).
- Sửa: trang Danh mục trống, form vị trí bị bàn phím che, thông báo lỗi đồng bộ rõ ràng.
- Chi tiết: xem `CHANGELOG.md`.

## Tính năng chính
- 🌳 Cây vị trí vô hạn cấp (kéo-thả, đếm số đồ); 🗂️ danh mục đa cấp + thuộc tính tùy chỉnh
- 📦 Quản lý đồ vật: ảnh, danh mục, tag, giá, tình trạng, mã vạch/QR
- 🤖 AI on-device (miễn phí): OCR hóa đơn, gợi ý danh mục từ ảnh, nhập giọng nói
- 💬 Trợ lý hỏi-đáp kho đồ (Gemini, tùy chọn)
- 🔖 Sinh/quét/in QR; 🛡️ bảo hành · mượn · bảo trì + nhắc nhở
- 📊 Dashboard & báo cáo; ☁️ sao lưu JSON/Drive, đồng bộ đa thiết bị (Supabase)
- 🔐 Khóa sinh trắc học; 🧩 widget Android; 🌗 Tiếng Việt/English, dark mode, Material 3

## Riêng tư
Offline-first. AI (Gemini) và đồng bộ (Supabase) chỉ bật khi bạn tự nhập API key trong **Cài đặt → Tích hợp**.

## Lưu ý
- APK ký bằng debug key (đủ để cài & dùng; chưa phát hành Google Play).
- Đồng bộ Drive cần cấu hình OAuth; Supabase cần project riêng (xem `doc/cloud_sync_setup.md`).

Liên hệ: mittohoa@gmail.com
