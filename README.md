# Khảo sát Cơ chế Thu nhập 2026 — 30Shine

Bộ 2 form khảo sát chạy song song:
- **Form Nhân sự** (`/nhan-su/`) — Toàn bộ nhân sự văn phòng tự đánh giá
- **Form Giám Đốc** (`/giam-doc/`) — T-2/T-3 review đề xuất cho từng thành viên

## Cấu trúc

```
deploy/
├── index.html              # Landing page chọn form
├── nhan-su/index.html      # Form NS
├── giam-doc/index.html     # Form GĐ
└── .github/workflows/
    └── deploy.yml          # GitHub Pages auto-deploy
```

## Deploy

Xem `../SETUP_DEPLOY_GUIDE.md` trong thư mục cha để biết hướng dẫn đầy đủ.

Tóm tắt:
1. Tạo 2 Google Sheets + 2 Apps Script (1 cho NS, 1 cho GĐ)
2. Dán URL Apps Script vào biến `GOOGLE_SCRIPT_URL` trong từng `index.html`
3. Push lên GitHub → Enable Pages → Chọn "GitHub Actions" làm source
4. Form sẽ có sẵn ở `https://<username>.github.io/<repo>/`
