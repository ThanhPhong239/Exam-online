# PTIT ExamPro — Hệ thống Thi Trắc Nghiệm Trực Tuyến

Ứng dụng web tổ chức thi trắc nghiệm trực tuyến chuẩn hóa cho sinh viên và giảng viên PTIT, xây dựng với **ReactJS (Vite + Zustand)**, **Node.js (Express)**, **MySQL**, **Socket.IO** và **Google Gemini AI**.

---

## 1. Tính năng nổi bật

- **Xác thực & Bảo mật chuẩn Production:**
  - Đăng ký sinh viên bắt buộc email chuẩn `@stu.ptit.edu.vn` (tự động tách Mã sinh viên & Khối ngành Kỹ thuật / Kinh tế) kèm xác thực OTP qua email.
  - Đăng nhập Quản trị viên (Admin/Giảng viên) bảo vệ 2 lớp (2FA OTP) và cơ chế Super Admin phê duyệt lần đăng nhập đầu tiên + bắt buộc đổi mật khẩu cá nhân.
  - Cơ chế **Single Active Session** (đăng nhập thiết bị mới tự động đăng xuất phiên cũ), xác thực qua **JWT + `httpOnly` Cookie**, chống **CSRF/CORS**, **Rate Limiting** và chống dò tìm tài khoản (User Enumeration).
- **Quản lý Môn học, Ngân hàng Câu hỏi & Đề thi:**
  - CRUD môn học và ngân hàng câu hỏi theo mức độ (Dễ / Trung bình / Khó), hỗ trợ nhập nhanh hàng loạt tối đa 200 câu từ văn bản.
  - Tạo đề thi theo khối ngành, đợt thi / ca thi, ma trận độ khó, giới hạn lượt làm bài, thời gian mở/đóng đề (`open_at` / `close_at`), xáo trộn câu hỏi/đáp án và chế độ Anti-Cheat.
  - Sửa đáp án câu hỏi tự động chấm lại điểm toàn bộ bài nộp liên quan và lưu lịch sử thao tác quản trị (`admin_logs`).
- **Phòng thi Trực tuyến & Chống gian lận (Anti-Cheat):**
  - Sinh bộ đề riêng (`attempt_blueprint_json`) cho từng lượt thi, đếm ngược thời gian thực theo đồng hồ server, tự động lưu nháp đáp án và khôi phục trạng thái khi F5 (Zustand).
  - Phát hiện rời tab, mất focus cửa sổ (>3 giây), thoát toàn màn hình, chặn sao chép/DevTools; vượt quá giới hạn vi phạm sẽ **tự động chốt bài và chấm điểm ngay trên server**.
- **Giám sát Thời gian thực, Thống kê Bất thường & Trợ lý AI:**
  - Phòng Giám thị Live Proctoring qua Socket.IO: theo dõi trạng thái thí sinh (`WORKING`, `UNFOCUSED`, `SUBMITTED`, `SUSPENDED`), duyệt/bỏ qua lỗi vi phạm 2 chiều, đình chỉ (0đ) hoặc mở lại lượt thi tức thì.
  - Phân tích bất thường sau thi: phát hiện nộp bài quá nhanh, mất focus cao và nghi vấn thông đồng (sai giống nhau).
  - Trợ lý học tập AI (Gemini): hỗ trợ ôn tập kiến thức và tự động chặn khi sinh viên đang có bài thi diễn ra.

---

## 2. Phân công nhiệm vụ nhóm (4 thành viên)

| Thành viên | Nhiệm vụ chính | Frontend (`Exam-Web/frontend/src/`) | Backend (`Exam-Web/backend/src/`) |
| --- | --- | --- | --- |
| **TV1 (Trưởng nhóm)** | Phòng thi trực tuyến sinh viên, đếm ngược thời gian thực, tự động lưu nháp & khôi phục khi F5, sinh bộ đề/trộn đáp án riêng, chấm điểm tự động trên server, chống gian lận Anti-Cheat; kiến trúc chung, CSDL & Deploy | `HomePage.jsx`, `ExamDetailPage.jsx`, `ExamRoomPage.jsx`, `PreExamChecklistModal.jsx`, `useExamStore.js` (Zustand), `socketClient.js`, `exam-room.css`, `global.css`, `variables.css` | `/api/exams/:id`, `/progress`, `/violation`, `/attempt-status`, `POST /api/submissions`; `server.js`, `config/db.js`, `routes/apiRoutes.js`, `examBlueprint.js`, `submissionController.js`, `proctorSocket.js` |
| **TV2** | Quản lý môn học, ngân hàng câu hỏi (nhập tay & nhập nhanh hàng loạt), tổ chức & cấu hình đề thi theo đợt/ca thi, ma trận độ khó, tự chấm lại điểm khi sửa câu hỏi & nhật ký quản trị | `QuestionBankPage.jsx`, `ExamManagerPage.jsx`, `ExamHistoryPage.jsx`, `QuickSubjectModal.jsx`, `ExamPreviewModal.jsx`, `ReopenAttemptModal.jsx`, `questionParser.js`, `modals.css` | `/api/subjects`, `/api/questions`, `/api/questions/bulk`, `/api/exams` (CRUD, `/reopen`, `/admin-logs`); `questionController.js`, `examController.js` |
| **TV3** | Xác thực & phân quyền người dùng (đăng ký email PTIT + OTP, đăng nhập 1 phiên duy nhất, 2FA OTP & duyệt lần đầu cho Admin, quên/đổi mật khẩu), quản lý tài khoản sinh viên & Admin; bảo mật JWT + `httpOnly` Cookie, CSRF/CORS & Rate Limit | `LoginPage.jsx`, `RegisterPage.jsx`, `UserManagementPage.jsx`, `MainLayout.jsx`, `AppRouter.jsx`, `ProtectedRoute.jsx`, `AuthContext.jsx`, `DialogContext.jsx`, `axiosClient.js`, `ptitHelper.js`, `auth.css`, `layout-navbar.css` | `/api/auth/*`, `/api/users/:id`; `authController.js`, `userController.js`, `authMiddleware.js`, `csrfMiddleware.js`, `errorMiddleware.js`, `otpService.js`, `mailer.js`, `ptitHelper.js`, `validation.js` |
| **TV4** | Giám sát phòng thi thời gian thực cho Giám thị (Socket.IO), duyệt/bỏ qua vi phạm, đình chỉ & mở lại lượt thi, tìm kiếm/lọc lịch sử kết quả, bảng xếp hạng, thống kê bất thường/thông đồng & Trợ lý học tập AI (Gemini) | `AdminExamMonitor.jsx`, `LiveProctoringSection.jsx`, `AnomalyInspectorBar.jsx`, `SuspendExamModal.jsx`, `MyResultsPage.jsx`, `SubmissionDetailPage.jsx`, `ChatbotPage.jsx`, `chatMessages.js`, `admin-dashboard.css`, `chatbot.css` | `/api/exams/admin-overview`, `/leaderboard`, `/live-proctoring`, `/violations/:id/review`, `/api/submissions/*`, `/api/chat`; `proctorService.js`, `chatController.js` |

---

## 3. Cấu trúc thư mục dự án

```text
ExamPro/
├── README.md
└── Exam-Web/
    ├── README.md
    ├── start-project.bat
    ├── backend/
    │   ├── .env.example
    │   ├── database.sql
    │   ├── package.json
    │   └── src/
    │       ├── server.js
    │       ├── config/db.js
    │       ├── controllers/
    │       ├── middlewares/
    │       ├── routes/apiRoutes.js
    │       ├── services/
    │       ├── socket/proctorSocket.js
    │       └── utils/
    └── frontend/
        ├── .env.example
        ├── index.html
        ├── package.json
        ├── vercel.json
        ├── vite.config.js
        └── src/
            ├── api/
            ├── components/
            ├── context/
            ├── pages/
            ├── router/
            ├── store/useExamStore.js
            ├── styles/
            └── utils/
```

---

## 4. Hướng dẫn cài đặt và chạy trên Localhost

### 4.1. Yêu cầu hệ thống
- **Node.js** phiên bản 20+ (khuyến nghị Node.js 22) và `npm`.
- **MySQL 8** đang chạy với tài khoản có quyền tạo cơ sở dữ liệu và bảng.
- (Tùy chọn) API key **Google Gemini** nếu dùng Trợ lý học tập AI; **Brevo API Key** hoặc **SMTP Gmail** nếu dùng gửi email OTP thật.

### 4.2. Cấu hình biến môi trường

Mở PowerShell tại thư mục `Exam-Web`:

```powershell
if (!(Test-Path backend/.env)) { Copy-Item backend/.env.example backend/.env }
if (!(Test-Path frontend/.env)) { Copy-Item frontend/.env.example frontend/.env }
```

Chỉnh sửa `Exam-Web/backend/.env`:

```dotenv
PORT=5000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=mat_khau_mysql_cua_ban
DB_NAME=ptit_online_exam
JWT_SECRET=chuoi_bi_mat_dai_va_kho_doan_cua_ban
JWT_EXPIRES_IN=4h
FRONTEND_URL=http://localhost:5173
GEMINI_API_KEY=api_key_gemini_cua_ban
GEMINI_MODEL=gemini-2.5-flash-lite

ADMIN_EMAIL=admin@ptit.edu.vn
ADMIN_PASSWORD=MatKhauAdminManh123!

SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=your_gmail@gmail.com
SMTP_PASS=your_gmail_app_password
SMTP_FROM=PTIT ExamPro <your_gmail@gmail.com>
```

Chỉnh sửa `Exam-Web/frontend/.env`:

```dotenv
VITE_API_URL=http://localhost:5000/api
```

### 4.3. Khởi chạy Backend & Frontend

**Terminal 1 — Backend:**

```powershell
cd Exam-Web/backend
npm install
npm run dev
```

> Khi chạy lần đầu, `db.js` sẽ tự động tạo cơ sở dữ liệu `ptit_online_exam`, đủ 12 bảng và đồng bộ tài khoản Super Admin từ `ADMIN_EMAIL` / `ADMIN_PASSWORD` trong `.env` (không cần import thủ công `database.sql`).

**Terminal 2 — Frontend:**

```powershell
cd Exam-Web/frontend
npm install
npm run dev
```

Truy cập ứng dụng tại [http://localhost:5173](http://localhost:5173) và kiểm tra API tại [http://localhost:5000/api/health](http://localhost:5000/api/health).

Trên Windows, sau khi đã `npm install` và cấu hình `.env`, có thể chạy nhanh cả 2 server bằng file `Exam-Web/start-project.bat`.

---

## 5. Build Production & Lưu ý bảo mật

- **Build Frontend:**
  ```powershell
  cd Exam-Web/frontend
  npm run build
  ```
- **Lưu ý bảo mật:**
  - Tuyệt đối không commit file `.env`, API key hoặc file SQL dump (`*_deploy.sql`) lên Git.
  - Ở môi trường Production (`NODE_ENV=production`), hệ thống tự động bật cookie `Secure`, chặn các origin `localhost` / `127.0.0.1` trong CORS/CSRF và vô hiệu hóa hoàn toàn tài khoản demo.
  - Nếu cần bật tài khoản demo ở môi trường lập trình cục bộ (Development), chỉ cần thêm `ENABLE_DEMO_ACCOUNTS=true` vào `backend/.env`.

---

## 6. Xử lý lỗi thường gặp

| Hiện tượng | Cách khắc phục |
| --- | --- |
| Backend báo lỗi kết nối MySQL | Kiểm tra MySQL đang chạy và xác nhận lại `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` trong `backend/.env`. |
| Backend dừng ngay với thông báo `JWT_SECRET` | Thay giá trị mặc định `replace_with_your_jwt_secret` bằng chuỗi bí mật riêng. |
| Frontend không gọi được API / lỗi CORS | Kiểm tra `VITE_API_URL` (`frontend/.env`) và `FRONTEND_URL` (`backend/.env`), sau đó khởi động lại cả 2 server. |
| Trợ lý AI báo lỗi 401 / 404 / 503 | Kiểm tra `GEMINI_API_KEY` và đảm bảo `GEMINI_MODEL=gemini-2.5-flash-lite` khả dụng với tài khoản Google AI Studio. |
| Không gửi được email OTP | Kiểm tra cấu hình `SMTP_USER` / App Password (hoặc `BREVO_API_KEY`) trong `backend/.env`. |
