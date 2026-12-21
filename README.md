# Discord Music Bot (Railway + GitHub)

## Cấu trúc file cần đưa lên GitHub
- `index.js` — mã nguồn chính (có lệnh `!nguon` tiếng Việt, `!bang_qtv`, `!kdl`, `!kt`, `!p`, `!pnn`, `!pnntg`).
- `package.json` — dependencies Node.js.
- `nixpacks.toml` — cài `nodejs_20`, `ffmpeg`, `yt-dlp`, `python3` trên Railway.
- `.env.example` — mẫu biến môi trường.
- `.gitignore` — loại trừ `node_modules/`, `.env`, file tạm.

## Lệnh chỉnh nguồn nhạc (`!nguon`)
- `!nguon` / `!nguon xem` — xem cấu hình hiện tại.
- `!nguon dat <chính> [dự_phòng|tat]` — đổi nguồn chính (`soundcloud`, `youtube`, `nct`, `zing`) và dự phòng.
- `!nguon nct <url|tat>` — đặt/tắt endpoint NCT.
- `!nguon zing <url|tat>` — đặt/tắt endpoint Zing.
- `!nguon tukhoa <q1|q2|mac_dinh>` — cập nhật từ khóa nhạc trẻ.
- `!nguon xoacache` — xóa cache tìm kiếm.
