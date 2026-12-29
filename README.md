# APIEverything (Rellia Đại Dashboard)

**APIEverything** là một siêu ứng dụng web (All-in-One Dashboard) tích hợp hơn 30 công cụ tài chính, tin tức, tiện ích đời sống, giải trí, học tập và trợ lý AI trên một giao diện duy nhất (Single-Page Application).

Dự án được xây dựng hoàn toàn bằng **HTML/CSS/JavaScript thuần (ES Modules)** kết hợp với **Cloudflare Workers** làm backend proxy/API gateway, **Cloudflare Workers AI** cho các tính năng trí tuệ nhân tạo và **Supabase** để lưu trữ dữ liệu.

---

## Mục lục

- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Danh sách tính năng](#danh-sách-tính-năng)
- [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)
- [Hướng dẫn cài đặt](#hướng-dẫn-cài-đặt)
- [Hướng dẫn cấu hình](#hướng-dẫn-cấu-hình)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [API Endpoints (`worker.js`)](#api-endpoints-workerjs)
- [Cơ sở dữ liệu (Supabase & Fallback)](#cơ-sở-dữ-liệu-supabase--fallback)
- [Deploy & Xử lý sự cố](#deploy--xử-lý-sự-cố)

---

## Kiến trúc hệ thống

```text
┌───────────────────────────┐
│  Frontend (SPA - Static)  │
│  index.html + js/ + css/  │
└─────────────┬─────────────┘
              │ fetch('/api/...') hoặc fetch('/...')
              ▼
┌───────────────────────────────────────────────────────┐
│         Cloudflare Worker (worker.js)                 │
│  - Phục vụ Static Assets ([assets] SPA fallback)      │
│  - Proxy bảo mật (ẩn API keys, xử lý CORS)            │
│  - HTML/RSS Scrapers (Tin tức, Việc làm, Xổ số...)    │
│  - Cloudflare Workers AI (env.AI)                     │
└──────┬──────────────────────────┬─────────────────────┘
       │                          │
       ▼                          ▼
┌─────────────────┐      ┌──────────────────────────────┐
│ External APIs   │      │ Supabase REST API            │
│ ESPN, CoinGecko,│      │ (Todos, Events, IQ/EQ/MBTI,  │
│ OWM, AQICN, VCB │      │  Education Quiz + Fallback)  │
└─────────────────┘      └──────────────────────────────┘
```

- **Frontend**: Không sử dụng framework hay bundler phức tạp; dùng native ES Modules (`js/main.js`, `js/components/*.js`, `js/api/*.js`), hỗ trợ Dark/Light mode, responsive mobile và tự động làm mới dữ liệu theo chu kỳ 60 giây.
- **Backend**: `worker.js` chạy trên Cloudflare Workers, vừa phục vụ static assets (`ASSETS` binding), vừa xử lý toàn bộ API proxy, scraping, AI và kết nối Supabase.
- **Domain cấu hình trong `wrangler.toml`**:
  - Production: `everything.rellia.org`
  - Staging: `everything-staging.rellia.org`

---

## Danh sách tính năng

### 1. Tài chính & Thị trường
- **Thị trường tài chính (`finance`, `crypto`, `exchange`, `gold`, `gas`, `vnindex`, `bank-rates`)**:
  - Theo dõi giá tiền điện tử (CoinGecko), biểu đồ chi tiết và ticker chạy ngang.
  - Tỷ giá ngoại tệ ngân hàng Vietcombank (`/vcb-rates`) và quy đổi tiền tệ (`/api/exchange`).
  - Giá vàng SJC / thế giới (`/gold`), giá xăng dầu trong nước (`/gas`), chỉ số VN-Index (`/vnindex`) và lãi suất ngân hàng.

### 2. Thông tin & Đời sống
- **Thời tiết & AQI (`weather`, `aqi`)**: Dự báo thời tiết từ OpenWeatherMap (`/weather`) và chỉ số chất lượng không khí từ AQICN (`/aqi`).
- **Tin tức 24h (`news`)**: Tổng hợp tin tức từ RSS (`/news-rss`, `/api/news`) và trích xuất nội dung bài viết sạch (`/news-article`).
- **Tìm việc làm (`job-search`)**: Tổng hợp tin tuyển dụng từ nhiều nền tảng Việt Nam (TopCV, VietnamWorks, CareerViet, ITviec, ViecLam24h, JobsGo, TopDev, CareerLink) kèm bộ lọc nguồn, mức lương, địa điểm và lọc độ liên quan theo từ khóa (`/api/job-search`).
- **Bóng đá (`football`)**: Lịch thi đấu, kết quả trực tiếp (tự động gộp theo dải ngày), bảng xếp hạng và thống kê các giải World Cup 2026, Premier League, La Liga, Serie A, Champions League qua ESPN API (`/football`).

### 3. Tiện ích & Tra cứu
- **Lịch & Nghỉ lễ (`calendar`, `holidays`)**: Lịch âm/dương, sự kiện cá nhân và ngày nghỉ lễ Việt Nam.
- **Di chuyển & Vé xe (`travel`)**: Tra cứu thông tin di chuyển, đặt vé.
- **Ghi chú & Todo (`todo`)**: Quản lý công việc và sự kiện đồng bộ qua Supabase (`/api/todos`, `/api/events`).
- **Dịch vụ công & Tra cứu (`lookup`)**: Tra cứu phạt nguội (`/phat-nguoi`), lịch cúp điện (`/power-outage`), kiểm tra số điện thoại/link spam (`/api/spam-check`), tra cứu mã số thuế (`/api/tax-lookup`).
- **Kết quả xổ số (`lottery`)**: Xổ số 3 miền (`/lottery`) và Vietlott (`/vietlott`).
- **Đồng hồ & Hẹn giờ (`world-clock`)**: Giờ thế giới, đồng hồ bấm giờ, đếm ngược.

### 4. Công cụ & Học tập
- **QR & Rút gọn link (`qrcode`)**: Tạo mã QR và rút gọn URL qua Bitly (`/api/shorten`).
- **Tính thuế TNCN (`tax-calc`)**: Công cụ tính thuế thu nhập cá nhân theo quy định hiện hành.
- **Chuyển đổi đơn vị (`converter`)** & **Chỉ số BMI (`bmi`)**.
- **Tài liệu DevDocs (`devdocs`)**: Tra cứu tài liệu lập trình nhanh.
- **Công cụ File & Tải xuống (`downloader`, `file-tools`)**: Hỗ trợ tải media/file qua proxy (`/api/downloader`, `/api/download-proxy`) và xử lý file trên trình duyệt.
- **Luyện gõ phím (`typing-test`)** & **Test thiết bị (`hardware-test`)**: Kiểm tra bàn phím, chuột, màn hình, micro, loa, webcam.

### 5. Trắc nghiệm tâm lý, Học tập & AI
- **Trợ lý AI (`ai-assistant`)**: Chat AI điều hướng nhanh các tính năng và trả lời câu hỏi (`/api/ai`), kèm Text-to-Speech (`/api/tts`).
- **Review CV bằng AI (`cv-reviewer`)**: Phân tích CV, chấm điểm mức độ phù hợp JD (`/api/cv-reviewer`) và viết Cover Letter tiếng Việt (`/api/cv-coverletter`).
- **Kiểm tra IQ / EQ (`iq-eq`) & MBTI (`mbti`)**: Bộ đề trắc nghiệm bảo mật (ẩn đáp án phía client, chấm điểm trên server) với 80 câu IQ, 100 câu EQ và 40 câu MBTI (`/api/iqeq`, `/api/mbti`).
- **Câu hỏi môn học (`education-quiz`)**: Ngân hàng câu hỏi ôn tập nhiều môn học, hỗ trợ AI sinh câu hỏi không trùng lặp và lưu nền lên Supabase (`/api/education-quiz`).
- **Bản đồ sao & Bói toán (`astrology`)**: Chiêm tinh, cung hoàng đạo.

### 6. Giải trí & Tập trung
- **Game giả lập (`emulator`)**: Chơi game retro ngay trên trình duyệt với thư mục `roms/`.
- **Phim & Trò chơi (`media`)**: Danh sách phim đang chiếu (`/api/movies-now-playing`) và mini-games.
- **Tập trung & Âm nhạc (`focus`)**: Pomodoro và âm thanh tập trung (ambient sounds).

---

## Hướng dẫn sử dụng

### 1. Điều hướng & Thao tác chung
- **Thanh tìm kiếm nhanh (`#sidebarSearch`)**: Gõ tên công cụ ở ô *"Tìm kiếm nhanh công cụ..."* trên thanh bên trái để lọc và mở nhanh chức năng cần dùng.
- **Chuyển giao diện Sáng / Tối**: Bấm nút **Chế độ sáng / Chế độ tối** ở cuối sidebar; lựa chọn được lưu tự động trên trình duyệt.
- **Làm mới dữ liệu**: Dashboard tự động cập nhật dữ liệu mỗi **60 giây**, hoặc bạn có thể bấm nút **Làm Mới Dữ Liệu** ở sidebar để cập nhật thủ công ngay lập tức.
- **Thanh Ticker trên cùng**: Hiển thị nhanh thời tiết, AQI, giá vàng, xăng dầu và tỷ giá crypto theo thời gian thực.

### 2. Sử dụng một số nhóm tính năng nổi bật
- **Tìm Việc Làm**: Nhập từ khóa vị trí/kỹ năng (ví dụ: `Odoo`, `React`, `Kế toán`), chọn địa điểm rồi bấm **Tìm kiếm**. Sau khi có kết quả, bạn có thể lọc tiếp theo **Nguồn tuyển dụng** (TopCV, ITviec, ViecLam24h...) và **Mức lương**. Bấm vào thẻ việc làm để mở trang tuyển dụng gốc.
- **Bóng Đá**: Chọn giải đấu (*World Cup 2026*, *Premier League*, *La Liga*, *Serie A*, *Champions League*), chuyển giữa các tab **Trận Đấu**, **Bảng Xếp Hạng**, **Thống Kê**. Dùng nút **◀ Tuần trước / Hiện tại / Tuần sau ▶** để xem lịch thi đấu các vòng khác; bấm vào từng trận để xem thống kê chi tiết.
- **Kiểm tra IQ / EQ / MBTI**: Nhập tên/tuổi (hoặc dùng mặc định), chọn làm bài và trả lời các câu hỏi. Đáp án được ẩn hoàn toàn khỏi trình duyệt và chấm điểm bảo mật trên server.
- **Câu Hỏi Môn Học (Education Quiz)**: Chọn môn học và chế độ làm bài; có thể bật tùy chọn AI để sinh thêm câu hỏi mới không trùng lặp.
- **AI Assistant & Review CV**:
  - Bấm vào biểu tượng Trợ lý AI ở góc dưới bên phải để chat hỏi đáp hoặc yêu cầu mở nhanh một công cụ.
  - Ở mục **Review CV bằng AI**, dán nội dung CV (và JD mục tiêu nếu có) để AI chấm điểm độ khớp, chỉ ra kỹ năng còn thiếu và tạo Cover Letter tiếng Việt.

---

## Hướng dẫn cài đặt

### Yêu cầu hệ thống
- **Node.js** `v18` trở lên
- **Wrangler CLI** (công cụ chính thức của Cloudflare Workers)
- Tài khoản **Cloudflare** (bắt buộc để chạy Workers AI và deploy)
- Tài khoản **Supabase** (tùy chọn — dùng để lưu Todo, Sự kiện, lịch sử IQ/EQ/MBTI và ngân hàng Education Quiz)

### Các bước cài đặt Local

**Bước 1: Clone mã nguồn**
```bash
git clone <url-repository>
cd APIEverything
```

**Bước 2: Cài đặt Wrangler CLI**
```bash
npm install -g wrangler
# Hoặc kiểm tra phiên bản nếu đã cài:
wrangler --version
```

**Bước 3: Đăng nhập tài khoản Cloudflare**
```bash
wrangler login
```
*(Lệnh này sẽ mở trình duyệt để cấp quyền cho Wrangler sử dụng Workers và Workers AI.)*

**Bước 4: Tạo file `.dev.vars` cho môi trường Local**
Tạo file `.dev.vars` ở thư mục gốc dự án (file này đã được khai báo trong `.gitignore` nên không bị đẩy lên Git):
```ini
OWM_API_KEY="your_openweathermap_api_key"
GOLD_API_KEY="your_goldapi_key"
AQICN_TOKEN="your_aqicn_token"
SUPABASE_URL="https://your-project-id.supabase.co"
SUPABASE_KEY="your_supabase_anon_or_service_key"
BITLY_TOKEN="your_bitly_token"
```
> **Lưu ý**: Bạn không nhất thiết phải điền toàn bộ key ngay từ đầu. Các tính năng không cần key (như Bóng đá, Tìm việc làm, Tin tức RSS, Xổ số, Phạt nguội, IQ/EQ/MBTI fallback, Tính thuế, Converter...) vẫn hoạt động bình thường.

**Bước 5: Khởi chạy server Local**
```bash
wrangler dev
```
Mở trình duyệt tại địa chỉ được Wrangler in ra (mặc định `http://localhost:8787`).

---

## Hướng dẫn cấu hình

### 1. Cấu hình `wrangler.toml`
File [wrangler.toml](file:///home/ledai03/APIEverything/wrangler.toml) quản lý cấu hình Worker cho cả **Production** và **Staging**:
- **`routes`**: Đổi `pattern` sang tên miền Cloudflare của bạn (hoặc bỏ `routes` nếu muốn dùng subdomain `*.workers.dev` mặc định).
- **`[assets]`**: Phục vụ toàn bộ file tĩnh từ thư mục `.` với chế độ `single-page-application` (`index.html`).
- **`[vars]`**: Đặt `SUPABASE_URL` của dự án Supabase của bạn (tương tự ở `[env.staging.vars]` cho staging).
- **`[ai]`**: Giữ nguyên `binding = "AI"` để `worker.js` gọi được Cloudflare Workers AI (`env.AI`).

### 2. Cấu hình Frontend (`config.js`)
File [config.js](file:///home/ledai03/APIEverything/config.js) chứa các cấu hình phía trình duyệt (không chứa API key bí mật):
- `TRAFFIC_PROXY_URL`: Tự động dùng `window.location.origin` khi chạy trên `localhost` hoặc tên miền `*.rellia.org`. Nếu bạn deploy lên domain riêng khác, hãy cập nhật lại điều kiện hoặc URL mặc định tại đây.
- `USD_TO_VND`: Tỷ giá dự phòng khi API tỷ giá không phản hồi.
- `FX_CURRENCIES`: Danh sách mã tiền tệ hiển thị ở bảng tỷ giá.
- `CRYPTO_IDS`: Danh sách coin CoinGecko hiển thị trên dashboard.

### 3. Thiết lập Secrets trên Cloudflare (Production & Staging)
Khi deploy lên Cloudflare, biến bí mật **không** đọc từ `.dev.vars` mà phải nạp qua `wrangler secret put`:

```bash
# Cho Production
wrangler secret put OWM_API_KEY       # Lấy tại https://openweathermap.org/api
wrangler secret put GOLD_API_KEY      # Lấy tại https://www.goldapi.io/
wrangler secret put AQICN_TOKEN       # Lấy tại https://aqicn.org/data-platform/token/
wrangler secret put SUPABASE_KEY      # Lấy trong Project Settings -> API của Supabase
wrangler secret put BITLY_TOKEN       # Lấy tại https://app.bitly.com/settings/api/

# Cho Staging (nếu dùng môi trường staging)
wrangler secret put OWM_API_KEY --env staging
wrangler secret put GOLD_API_KEY --env staging
wrangler secret put AQICN_TOKEN --env staging
wrangler secret put SUPABASE_KEY --env staging
wrangler secret put BITLY_TOKEN --env staging
```

---

## Cấu trúc thư mục

```text
APIEverything/
├── index.html                        # Entry HTML của toàn bộ SPA dashboard
├── config.js                         # Cấu hình frontend (proxy URL, tỷ giá dự phòng, crypto IDs)
├── worker.js                         # Cloudflare Worker chính (API gateway, scrapers, AI, Supabase)
├── questions-fallback.js             # Ngân hàng 220 câu hỏi IQ/EQ/MBTI dự phòng khi Supabase lỗi
├── wrangler.toml                     # Cấu hình Cloudflare Workers (production & env.staging)
├── .assetsignore                     # Loại trừ file không upload lên Cloudflare Assets
├── staging-setup-guide.md            # Hướng dẫn thiết lập môi trường staging
├── supabase_questions_migration.sql  # SQL khởi tạo & seed dữ liệu iq_questions, eq_questions, mbti_questions
├── supabase_education_migration.sql  # SQL dữ liệu câu hỏi môn học (education)
├── supabase_edu_part1..4.sql         # Các phần SQL chia nhỏ của education migration
├── css/                              # Stylesheet tách riêng theo từng layout và component
├── js/
│   ├── main.js                       # Khởi tạo app, điều hướng section, theme, auto-refresh
│   ├── api/                          # Các module gọi API phía frontend (aqi, crypto, exchange, gas, gold, news, vnindex, weather)
│   ├── components/                   # Toàn bộ UI components cho từng chức năng
│   ├── data/                         # Dữ liệu tĩnh phía frontend
│   ├── store/                        # Quản lý trạng thái (state)
│   └── utils/                        # Hàm tiện ích dùng chung
├── functions/                        # Một số Cloudflare Pages Functions tham chiếu
└── roms/                             # ROM game cho trình giả lập
```

---

## API Endpoints (`worker.js`)

| Nhóm | Endpoint | Mô tả |
| :--- | :--- | :--- |
| **Chẩn đoán** | `GET /api/routing-diagnostic` | Kiểm tra trạng thái Worker, headers và CF-Ray |
| **Tài chính** | `GET /vnindex`, `/vcb-rates`, `/gold`, `/gas`, `/api/exchange`, `/api/crypto` | Dữ liệu chứng khoán, tỷ giá, vàng, xăng dầu, crypto |
| **Thời tiết & Môi trường** | `GET /weather`, `GET /aqi` | Thời tiết OpenWeatherMap & chất lượng không khí AQICN |
| **Tin tức** | `GET /news-rss`, `/news-article`, `/api/news` | Đọc RSS và trích xuất nội dung bài báo |
| **Bóng đá** | `GET /football` | Proxy ESPN Soccer API (hỗ trợ gộp nhiều ngày cho `scoreboard`) |
| **Việc làm** | `GET /api/job-search` | Scrape & lọc việc làm từ 8 nguồn tuyển dụng Việt Nam |
| **Tiện ích VN** | `POST /phat-nguoi`, `GET /power-outage`, `GET /lottery`, `GET /vietlott`, `GET /api/spam-check`, `GET /api/tax-lookup` | Phạt nguội, lịch cúp điện, xổ số, kiểm tra spam, MST |
| **Trắc nghiệm & Học tập** | `GET/POST /api/iqeq`, `GET/POST /api/mbti`, `GET/POST /api/education-quiz` | Lấy đề, chấm điểm, lưu lịch sử IQ/EQ/MBTI & Education Quiz |
| **Todo & Lịch** | `GET/POST/PATCH/DELETE /api/todos`, `/api/events` | CRUD ghi chú và sự kiện qua Supabase |
| **AI & Media** | `POST /api/ai`, `/api/cv-reviewer`, `/api/cv-coverletter`, `GET /api/tts`, `/api/movies-now-playing`, `/api/shorten`, `/api/downloader`, `/api/download-proxy` | Chat AI, review CV, tạo Cover Letter, TTS, rút gọn link, tải file |

---

## Cấu hình môi trường & Secrets

### Biến công khai trong `wrangler.toml`
- `SUPABASE_URL`: URL dự án Supabase.
- `AI`: Binding Cloudflare Workers AI (`[ai] binding = "AI"`).
- `ASSETS`: Binding phục vụ static files từ thư mục gốc (`directory = "."`, `not_found_handling = "single-page-application"`).

### Cloudflare Secrets (cần thiết lập qua `wrangler secret put`)
```bash
wrangler secret put OWM_API_KEY       # OpenWeatherMap API key (/weather)
wrangler secret put GOLD_API_KEY      # GoldAPI key (/gold)
wrangler secret put AQICN_TOKEN       # AQICN token (/aqi)
wrangler secret put SUPABASE_KEY      # Supabase anon/service key (/api/todos, /api/events, /api/iqeq, /api/mbti, /api/education-quiz)
wrangler secret put BITLY_TOKEN       # Bitly access token (/api/shorten)
```

*(Nếu deploy cho môi trường staging, thêm cờ `--env staging` khi chạy `wrangler secret put`.)*

---

## Cơ sở dữ liệu (Supabase & Fallback)

1. **Khởi tạo bảng câu hỏi IQ / EQ / MBTI**:
   - Chạy file [supabase_questions_migration.sql](file:///home/ledai03/APIEverything/supabase_questions_migration.sql) trong Supabase SQL Editor.
2. **Khởi tạo bảng câu hỏi môn học (Education Quiz)**:
   - Chạy [supabase_education_migration.sql](file:///home/ledai03/APIEverything/supabase_education_migration.sql) (hoặc chạy lần lượt `supabase_edu_part1.sql` đến `supabase_edu_part4.sql` nếu bị giới hạn dung lượng trên SQL Editor).
3. **Cơ chế Fallback tự động**:
   - Đối với IQ, EQ và MBTI, `worker.js` tích hợp sẵn dữ liệu từ [questions-fallback.js](file:///home/ledai03/APIEverything/questions-fallback.js). Nếu Supabase chưa được cấu hình, gặp lỗi hoặc quá thời gian phản hồi (4 giây), hệ thống sẽ tự động lấy câu hỏi và chấm điểm từ bộ dữ liệu dự phòng này để đảm bảo bài test luôn hoạt động bình thường.

---

## Deploy & Xử lý sự cố

### Deploy lên Cloudflare Workers
```bash
# Deploy lên môi trường Staging (everything-staging.rellia.org)
wrangler deploy --env staging

# Deploy lên môi trường Production (everything.rellia.org)
wrangler deploy
```

> Tham khảo thêm hướng dẫn chi tiết cho môi trường staging tại [staging-setup-guide.md](file:///home/ledai03/APIEverything/staging-setup-guide.md).

### Xử lý sự cố thường gặp
- **Lỗi `503` thiếu API key** (Weather, Gold, AQI, Bitly): Kiểm tra lại bạn đã nạp đủ secret tương ứng cho đúng môi trường (`wrangler secret list` hoặc `wrangler secret list --env staging`) và đã có trong `.dev.vars` khi chạy `wrangler dev`.
- **Lỗi kết nối Supabase (`500` hoặc `1016`)**: Kiểm tra `SUPABASE_URL` trong [wrangler.toml](file:///home/ledai03/APIEverything/wrangler.toml) xem project Supabase có đang bị pause hoặc sai URL không. Riêng phần **IQ / EQ / MBTI** sẽ tự động chuyển sang bộ đề dự phòng trong [questions-fallback.js](file:///home/ledai03/APIEverything/questions-fallback.js).
- **Tính năng AI không phản hồi ở Local**: Đảm bảo đã chạy `wrangler login` và bật `[ai] binding = "AI"` trong `wrangler.toml` (Workers AI thực thi trên hạ tầng Cloudflare ngay cả khi chạy `wrangler dev`).
- **Trang báo cũ hoặc chưa nhận code mới**: Trình duyệt có thể cache file JS/CSS tĩnh; hãy mở DevTools bật *Disable cache* hoặc Hard Reload (`Ctrl + Shift + R`).

---

## AI Agent Skills (`SKILL.md`)

Các workflow của **APIEverything** cũng được đóng gói miễn phí theo chuẩn mở `SKILL.md` để dùng trực tiếp trong **Claude Code, Cursor, Codex, Gemini CLI** (cũng đã phát hành trên [Agensi.io](https://www.agensi.io)):

- **[vietnam-pit-calculator](skills/vietnam-pit-calculator/SKILL.md)** ([Agensi](https://www.agensi.io/skills/vietnam-pit-calculator)) — Tính thuế TNCN & BHXH Việt Nam 2026 (`Gross ↔ Net`, biểu thuế 5 bậc, tách lương đóng bảo hiểm, giảm trừ bản thân/NPT/Y tế & Giáo dục, chi phí DN 21.5%).
- **[vietnam-cv-reviewer](skills/vietnam-cv-reviewer/SKILL.md)** ([Agensi](https://www.agensi.io/skills/vietnam-cv-reviewer)) — Review CV tiếng Việt, chấm điểm ATS (100 điểm), so khớp JD, gợi ý viết lại `Before → After`, câu hỏi phỏng vấn và viết Cover Letter tiếng Việt.
