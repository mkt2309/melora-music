# Melora — Music Streaming Platform

Melora là ứng dụng nghe nhạc trực tuyến với giao diện web viết bằng HTML, CSS và JavaScript thuần. Backend sử dụng Node.js, Express và Supabase để quản lý dữ liệu, xác thực người dùng, lưu lịch sử nghe và cung cấp URL phát nhạc.

- **Frontend:** https://mkt2309.github.io/melora-music/
- **Backend API:** https://melora-backend-i280.onrender.com/api
- **Repository:** https://github.com/mkt2309/melora-music

## 1. Chức năng

### Trải nghiệm nghe nhạc
- Khám phá và tìm kiếm bài hát theo tên bài hát, nghệ sĩ hoặc album.
- Xem danh sách album, nghệ sĩ và bài hát thuộc album.
- Phát, tạm dừng, chuyển bài, tua và điều chỉnh âm lượng.
- Phát ngẫu nhiên và lặp lại bài hát.
- Hiển thị trình phát cố định ở cuối giao diện; có thể thu gọn hoặc mở lại.

### Thư viện cá nhân
- Đăng ký, đăng nhập, đăng xuất và làm mới phiên đăng nhập.
- Tạo và xóa playlist.
- Thêm bài hát vào playlist, thay đổi vị trí và xóa bài hát khỏi playlist.
- Thêm hoặc bỏ bài hát yêu thích.
- Ghi nhận lịch sử nghe và cập nhật thời lượng đã nghe, trạng thái hoàn thành.

### Tài khoản và dữ liệu
- Backend cung cấp API đọc và cập nhật hồ sơ cá nhân.
- Hỗ trợ theo dõi người dùng và theo dõi nghệ sĩ.
- Cung cấp API đọc danh sách gói đăng ký và gói đăng ký của người dùng. Repository hiện chưa có API thanh toán hoặc xử lý giao dịch đăng ký.

### Bảng xếp hạng và lọc lượt nghe
- Backend tiếp nhận lượt nghe đã xác thực và đưa `history_id` vào hàng đợi trong RAM.
- Các lượt nghe được gom theo **tumbling window 2 giây** dựa trên thời điểm `played_at`.
- Bộ lọc đánh giá lượt nghe, ghi kết quả vào `ranking_events` với trạng thái `accepted`, `suspicious` hoặc `rejected`.
- Chỉ các lượt nghe được chấp nhận mới được tổng hợp vào `song_rankings`.
- Frontend đọc bảng xếp hạng từ API backend, không tự tính ranking từ dữ liệu demo.

Các ngưỡng đang được cấu hình trong `backend/services/rankingBuffer.js`:
- Một người dùng có trên 2 lượt nghe trong cùng cửa sổ 2 giây và tập trung ít nhất 70% vào một bài hát sẽ bị đánh dấu đáng ngờ.
- Nghe cùng một bài hát trên 5 lần trong khoảng 60 giây sẽ bị đánh dấu đáng ngờ.
- Lượt nghe có thời lượng đã nghe vượt quá thời lượng bài hát hơn 5 giây sẽ bị từ chối.
- Lượt nghe được chấp nhận nếu đã hoàn thành bài hát hoặc đạt ngưỡng thời gian nghe tối thiểu do bộ lọc xác định.

Đây là bộ lọc dựa trên các quy tắc hiện được triển khai trong mã nguồn, không phải một mô hình machine learning.

## 2. Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Frontend | HTML5, CSS3, JavaScript ES Modules |
| Backend | Node.js, Express |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| Object Storage | Supabase Storage |
| Thư viện backend | `@supabase/supabase-js`, `express`, `cors`, `dotenv` |
| Triển khai | GitHub Pages (frontend), Render (backend) |

Frontend hiện đặt `DEMO_MODE: false` trong `js/config.js`, do đó ứng dụng sử dụng backend API thay vì dữ liệu demo.

## 3. Cấu trúc repository

```text
melora-music/
├── index.html
├── README.md
├── .gitignore
├── assets/
│   └── covers/                 # Ảnh bìa SVG mẫu
├── css/
│   └── style.css               # Giao diện và responsive
├── js/
│   ├── config.js               # Chế độ chạy và địa chỉ Backend API
│   ├── db.js                   # Lớp giao tiếp API, session và dữ liệu demo
│   ├── demo-data.js            # Dữ liệu dùng cho chế độ demo
│   ├── audio-engine.js         # Điều khiển HTML Audio
│   ├── helpers.js              # Hàm tiện ích
│   ├── player.js               # Sự kiện và điều khiển trình phát
│   └── music-app.js            # Khởi tạo ứng dụng và điều phối giao diện
└── backend/
    ├── .env.example            # Mẫu biến môi trường
    ├── package.json
    ├── package-lock.json
    ├── server.js               # Khởi tạo Express và đăng ký routes
    ├── config/
    │   ├── supabase.js         # Supabase client phía server
    │   ├── supabasePublic.js   # Supabase client dùng publishable key
    │   └── supabaseUser.js     # Client gắn access token của người dùng
    ├── controllers/            # Xử lý nghiệp vụ và truy vấn dữ liệu
    ├── middleware/             # Xác thực và xác thực tùy chọn
    ├── routes/                 # Khai báo API endpoints
    └── services/
        └── rankingBuffer.js    # Hàng đợi RAM, tumbling window và lọc lượt nghe
```

## 4. Yêu cầu trước khi chạy

- Node.js và npm.
- Một Supabase project đã được cấu hình.
- Các bảng, khóa ngoại, chính sách RLS và dữ liệu cần thiết trong schema `public`.
- Supabase Storage có bucket riêng tư tên `audio`; trường `songs.audio_path` phải trỏ đến object tương ứng trong bucket này.
- Git nếu muốn clone repository.

**Lưu ý về database:** Repository hiện không chứa bộ SQL khởi tạo schema hoặc migration. Cần chuẩn bị database Supabase phù hợp với các bảng mà backend truy vấn trước khi chạy ứng dụng. Các bảng được sử dụng trong code gồm `profiles`, `follows`, `artists`, `artist_follows`, `albums`, `album_artists`, `songs`, `album_tracks`, `song_artists`, `genres`, `song_genres`, `playlists`, `playlist_items`, `favorites`, `listening_history`, `subscription_plans`, `user_subscriptions`, `ranking_events` và `song_rankings`.

## 5. Cấu hình và chạy Backend

Mở terminal tại thư mục repository:

```bash
cd backend
npm install
```

Tạo file `.env` trong thư mục `backend/` dựa trên `.env.example`:

```env
PORT=3000
SUPABASE_URL=your_supabase_project_url
SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
SUPABASE_SECRET_KEY=your_supabase_secret_key
FRONTEND_URL=http://localhost:5500
```

Ý nghĩa các biến:
- `PORT`: cổng chạy Express server.
- `SUPABASE_URL`: URL của Supabase project.
- `SUPABASE_PUBLISHABLE_KEY`: key dùng cho các thao tác public và xác thực người dùng.
- `SUPABASE_SECRET_KEY`: key đặc quyền chỉ dùng ở backend cho các thao tác cần quyền server.
- `FRONTEND_URL`: origin frontend được phép gọi backend qua CORS. Có thể khai báo nhiều origin, phân cách bằng dấu phẩy.

Khởi động backend:

```bash
npm start
```

Mặc định backend chạy tại `http://localhost:3000`.

Kiểm tra backend và kết nối Supabase:

```text
GET http://localhost:3000/api/health
GET http://localhost:3000/api/health/supabase
```

Endpoint thứ hai trả về `connected: true` khi backend truy vấn được Supabase.

## 6. Chạy Frontend local

Mở một terminal khác tại thư mục gốc repository (thư mục chứa `index.html`):

```bash
npx http-server . -p 5500
```

Mở trình duyệt tại:

```text
http://localhost:5500
```

Không mở trực tiếp `index.html` bằng `file://`, vì frontend sử dụng JavaScript ES Modules và các request HTTP.

Trong `js/config.js`, frontend tự chọn API URL theo hostname:
- Khi chạy trên `localhost` hoặc `127.0.0.1`: `http://localhost:3000/api`.
- Khi chạy trên hostname khác: `https://melora-backend-i280.onrender.com/api`.

Nếu đổi địa chỉ hoặc cổng backend, cập nhật `js/config.js` tương ứng. Nếu đổi origin frontend local, cập nhật `FRONTEND_URL` ở backend.

## 7. Backend API

Tất cả endpoint bên dưới được đăng ký trong `backend/server.js`. Những endpoint ghi rõ **Cần đăng nhập** yêu cầu gửi access token trong header:

```http
Authorization: Bearer <access_token>
```

### Kiểm tra hệ thống và xác thực

| Method | Endpoint | Mô tả | Xác thực |
|---|---|---|---|
| GET | `/api/health` | Kiểm tra backend | Không |
| GET | `/api/health/supabase` | Kiểm tra kết nối Supabase | Không |
| POST | `/api/auth/register` | Đăng ký tài khoản | Không |
| POST | `/api/auth/login` | Đăng nhập | Không |
| GET | `/api/auth/me` | Lấy người dùng hiện tại | Cần đăng nhập |
| POST | `/api/auth/logout` | Đăng xuất và thu hồi phiên hiện tại | Cần đăng nhập |
| POST | `/api/auth/refresh` | Làm mới access token | Refresh token |

### Nội dung âm nhạc

| Method | Endpoint | Mô tả |
|---|---|---|
| GET | `/api/songs?q=` | Danh sách và tìm kiếm bài hát |
| GET | `/api/albums` | Danh sách album |
| GET | `/api/artists` | Danh sách nghệ sĩ |
| GET | `/api/genres` | Danh sách thể loại |
| GET | `/api/albums/:albumId/tracks` | Danh sách bài hát trong album |
| GET | `/api/albums/:albumId/artists` | Nghệ sĩ của album |
| GET | `/api/songs/:songId/artists` | Nghệ sĩ của bài hát |
| GET | `/api/songs/:songId/genres` | Thể loại của bài hát |
| GET | `/api/stream/:songId` | Tạo signed URL để phát tệp âm thanh |

Signed URL âm thanh hiện có thời hạn 3.600 giây (1 giờ). Backend lấy đường dẫn object từ `songs.audio_path` và tạo URL từ bucket `audio`.

### Hồ sơ và quan hệ người dùng

| Method | Endpoint | Mô tả | Xác thực |
|---|---|---|---|
| GET | `/api/profile` | Đọc hồ sơ cá nhân | Cần đăng nhập |
| PUT | `/api/profile` | Cập nhật hồ sơ cá nhân | Cần đăng nhập |
| GET | `/api/follows` | Đọc danh sách theo dõi người dùng | Tùy chọn |
| POST | `/api/follows` | Theo dõi người dùng | Cần đăng nhập |
| DELETE | `/api/follows/:followingId` | Bỏ theo dõi người dùng | Cần đăng nhập |
| GET | `/api/artist-follows` | Đọc danh sách theo dõi nghệ sĩ | Tùy chọn |
| POST | `/api/artist-follows` | Theo dõi nghệ sĩ | Cần đăng nhập |
| DELETE | `/api/artist-follows/:artistId` | Bỏ theo dõi nghệ sĩ | Cần đăng nhập |

### Playlist, yêu thích và lịch sử nghe

| Method | Endpoint | Mô tả | Xác thực |
|---|---|---|---|
| GET | `/api/playlists` | Đọc playlist được phép xem | Tùy chọn |
| POST | `/api/playlists` | Tạo playlist | Cần đăng nhập |
| DELETE | `/api/playlists/:id` | Xóa playlist của người dùng | Cần đăng nhập |
| GET | `/api/playlists/:playlistId/items` | Đọc các bài hát trong playlist | Tùy chọn |
| POST | `/api/playlists/:playlistId/items` | Thêm bài hát vào playlist | Cần đăng nhập |
| PUT | `/api/playlist-items/:itemId` | Cập nhật vị trí bài hát | Cần đăng nhập |
| DELETE | `/api/playlist-items/:itemId` | Xóa bài hát khỏi playlist | Cần đăng nhập |
| GET | `/api/favorites` | Đọc danh sách yêu thích | Cần đăng nhập |
| POST | `/api/favorites` | Thêm bài hát yêu thích | Cần đăng nhập |
| DELETE | `/api/favorites/:songId` | Bỏ bài hát yêu thích | Cần đăng nhập |
| GET | `/api/listening-history` | Đọc lịch sử nghe | Cần đăng nhập |
| POST | `/api/listening-history` | Ghi nhận lượt nghe | Cần đăng nhập |
| PATCH | `/api/listening-history/:historyId` | Cập nhật tiến trình nghe | Cần đăng nhập |
| DELETE | `/api/listening-history/:historyId` | Xóa bản ghi lịch sử nghe | Cần đăng nhập |

### Ranking và gói đăng ký

| Method | Endpoint | Mô tả | Xác thực |
|---|---|---|---|
| GET | `/api/ranking/leaderboard?limit=50` | Đọc bảng xếp hạng bài hát | Không |
| GET | `/api/subscription-plans` | Đọc danh sách gói đăng ký | Không |
| GET | `/api/subscriptions` | Đọc các gói đăng ký của người dùng hiện tại | Cần đăng nhập |

Tham số `limit` của leaderboard được giới hạn tối đa 100 bản ghi.

## 8. Luồng xử lý ranking

Luồng ranking hiện được triển khai trong `backend/services/rankingBuffer.js` và được gọi từ `listeningHistoryController.js`:

1. Người dùng đã đăng nhập phát bài hát; backend tạo bản ghi trong `listening_history`.
2. Sau khi ghi thành công, `history_id` được đưa vào `activeWindowIds` (Set trong RAM).
3. Cứ mỗi 2 giây, các ID đang chờ được gom vào những cửa sổ thời gian cố định, không chồng lấn.
4. Backend truy vấn các lượt nghe trong cửa sổ, đánh giá hành vi và thời lượng nghe.
5. Kết quả được upsert vào `ranking_events`, dùng `history_id` làm khóa xung đột để tránh tạo bản ghi đánh giá trùng khi thử lại.
6. Sau khi xử lý các cửa sổ, backend tổng hợp các event có trạng thái `accepted` và upsert số lượt nghe vào `song_rankings`.
7. Endpoint `GET /api/ranking/leaderboard` đọc `song_rankings` và ghép thông tin bài hát, nghệ sĩ để trả kết quả cho frontend.

Hàng đợi và các cửa sổ đang nằm trong bộ nhớ tiến trình backend; dữ liệu lượt nghe và kết quả đánh giá được lưu trong Supabase. Khi backend khởi động, code có bước phục hồi các lượt nghe chưa được đánh giá hoặc có tiến trình nghe thay đổi.

## 9. Triển khai

### Frontend — GitHub Pages
Frontend là trang tĩnh, sử dụng `index.html`, `css/`, `js/` và `assets/`. Repository đang được sử dụng với GitHub Pages tại:

https://mkt2309.github.io/melora-music/

### Backend — Render
Backend là Express web service. Khi triển khai cần:
- Root Directory: `backend`.
- Build Command: `npm install`.
- Start Command: `npm start`.
- Khai báo các biến môi trường Supabase và `FRONTEND_URL` trong phần Environment của service.
- Đặt `FRONTEND_URL` đúng với origin frontend đang được phép gọi API.

Không đưa file `.env`, `SUPABASE_SECRET_KEY` hoặc bất kỳ khóa bí mật nào lên GitHub hay vào mã frontend.

## 10. Bảo mật và lưu ý vận hành

- `SUPABASE_SECRET_KEY` chỉ được sử dụng phía backend; không dùng trong JavaScript chạy trên trình duyệt.
- Các thao tác dữ liệu theo người dùng sử dụng access token để tạo Supabase client theo phiên, kết hợp với RLS của database.
- `.env` được Git ignore; chỉ commit file mẫu `.env.example`.
- API lịch sử nghe yêu cầu đăng nhập, vì vậy các lượt nghe ẩn danh không được ghi vào luồng ranking hiện tại.
- Ranking buffer lưu hàng đợi trong RAM. Nếu chạy nhiều instance backend, mỗi instance sẽ có bộ nhớ hàng đợi riêng; thiết kế hiện tại phù hợp với một tiến trình backend đơn lẻ.
- `backend/package.json` hiện chưa có bộ kiểm thử tự động; script `test` chỉ là placeholder mặc định.

## 11. Giấy phép và mục đích

Melora được phát triển trong phạm vi đồ án học tập về cơ sở dữ liệu và ứng dụng nghe nhạc trực tuyến. Nội dung âm thanh, hình ảnh và dữ liệu đưa vào hệ thống cần có quyền sử dụng phù hợp.
