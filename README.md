# SpriteForge AI

Ứng dụng web tĩnh chỉnh sửa Sprite Sheet và xem trước hoạt ảnh pixel-art tối ưu cho màn hình cảm ứng điện thoại, triển khai trực tiếp trên **GitHub Pages** không cần build/bundler.

## Cấu trúc thư mục
```text
SpriteForge-AI/
├── index.html
├── css/
│   └── style.css
└── js/
    ├── agent.js
    ├── editor.js
    └── app.js
```

## Tính năng chính
1. **Animation Preview**: Chia lưới theo Cột × Hàng hoặc kích thước pixel, chỉnh FPS (1–60), Loop / Ping-Pong / 1 Lần, nền caro trong suốt, Onion Skinning và khóa render sắc nét (`image-rendering: pixelated`).
2. **Chỉnh sửa Frame trên Mobile**: Timeline cuộn ngang, Copy, Paste, Nhân đôi, Xóa ô, Lật ngang/dọc, Undo 25 bước, Nudge dịch từng pixel (X/Y), bút vẽ 1px, tẩy, hút màu và đổ màu.
3. **AI Agent xử lý cục bộ**: Nhận lệnh tiếng Việt chạy trực tiếp trên `ImageData` (Xóa nền tự động, Căn giữa Bounding Box, Căn đáy chân, Tạo frame Inbetween, Vẽ viền Outline 1px) và lưu tùy chọn API Key trong `localStorage`.
4. **Xuất file**: Tải trực tiếp ảnh `.PNG` nguyên bản và file `.JSON` tọa độ từng frame.

## V2 (bản rút gọn)
- Giao diện: bố cục 2 cột trên PC (>=900px), nút cảm ứng >=44px, khung vẽ tự vừa màn hình + phóng 1-4x + công cụ Kéo, nét vẽ liền (Pointer Events), phím tắt (Ctrl+Z, Space, ←/→, Shift+mũi tên, B/E/I/G/H), Xóa frame.
- AI: lệnh quen thuộc chạy cục bộ; lệnh tự nhiên được Gemini chuyển thành các bước (JSON, chỉ cho phép 5 công cụ). Nhập API Key + tên model rồi bấm "Kiểm tra". Căn giữa/căn đáy dùng bounding box chung để giữ chuyển động.
- Key chỉ lưu trong localStorage của trình duyệt; không commit key lên GitHub.
