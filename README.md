# AI Video Downloader & Player Platform

Hệ thống tải và phát video đa nền tảng chất lượng cao (Hỗ trợ TikTok No-Watermark, Facebook Reels, YouTube, Instagram, X/Twitter, Douyin...), bao gồm:
- **Android App:** Native Android Kotlin Studio project (`CONVERT/apps/android`)
- **Web Platform & Sniffer API:** Node.js Express server (`WWW/`) phục vụ website **snaptik2.com** trên Port 3080
- **Chrome Extension:** Tiện ích mở rộng bóc tách link tải video (`WWW/Extension`)
- **Quản trị dự án:** Tuân thủ tiêu chuẩn [Development_Workspace_Standard_V2.1_Design_Gated.txt](file:///d:/Decompiler/App/Downloader/videoplayer.videodownloader.downloader/Docs/Standards/Development_Workspace_Standard_V2.1_Design_Gated.txt)

---

## 📁 Cấu Trúc Dự Án

```
PROJECT_ROOT/
├── CONVERT/                      # Mã nguồn Android Kotlin
│   └── apps/android/             # Android Studio Kotlin Project (Gradle + App Source)
├── WWW/                          # Web Platform, API & Extension (snaptik2.com)
│   ├── server.js                 # Unified Production Server (Port 3080)
│   ├── snifferService.js         # Multi-platform video parser
│   ├── reelsService.js           # Channel / Page Reels & Favorites batch downloader
│   ├── database.js               # User, history & subscription db
│   ├── public/                   # Web Frontend UI (+ /reels/)
│   ├── Extension/                # Chrome Extension
│   ├── data/                     # Local JSON DB
│   ├── ecosystem.config.js       # PM2 config
│   └── nginx-snaptik2.conf       # Nginx reverse proxy template
├── Docs/                         # Toàn bộ tài liệu kiến trúc, quy tắc, báo cáo
│   ├── rules.md                  # Quy tắc phát triển & vận hành
│   ├── Architecture/             # Tài liệu kiến trúc hệ thống
│   ├── Contracts/                # OpenAPI contracts
│   ├── Testing/                  # Báo cáo kiểm thử
│   ├── Reports/                  # Báo cáo nghiệm thu & Firebase events
│   └── Standards/                # Chuẩn quản trị Workspace V2.1
├── File/                         # (Gitignored) Bản phát hành Release mới nhất (v1.0.8) & Keystore
├── .ai/                          # Trạng thái máy đọc (State, Locks, Project)
├── AGENTS.md                     # Hiến pháp AI Agent
├── UPDATETODOS.md                # Bảng điều phối tiến độ
├── TASK_LOG.md                   # Nhật ký hoạt động chi tiết
├── CHANGELOG.md                  # Lịch sử thay đổi sản phẩm theo chuẩn SemVer
├── PROJECT_MEMORY.md             # Bộ nhớ vận hành và hiện trạng dự án
├── Tasksrequiring.md             # Danh mục tham số cần User bổ sung
├── PROJECT_ERROR.md              # Bộ nhớ lỗi bền vững (Error Memory)
└── ACQUIREMENTS.md               # Kiến thức & bài học chưng cất (Knowledge Loop)
```

---

## 🚀 Triển Khai Web trên Server (`snaptik2.com`)

Dự án đã tách riêng nhánh `web` để triển khai trực tiếp lên server tại thư mục `/home/netviet/projects-deploy/ai-dowloader`:

```bash
# 1. Clone nhánh web độc lập về server
git clone -b web git@github.com:netvietsoft/AI-downloader.git /home/netviet/projects-deploy/ai-dowloader
cd /home/netviet/projects-deploy/ai-dowloader

# 2. Cài đặt dependencies
npm install --omit=dev

# 3. Khởi chạy với PM2
pm2 start ecosystem.config.js
pm2 save
```

---

## 📱 Build Android App

Mở thư mục `CONVERT/apps/android` bằng **Android Studio**, đồng bộ Gradle và build APK:
```bash
cd CONVERT/apps/android
./gradlew assembleDebug
```
