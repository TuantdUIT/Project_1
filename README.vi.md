# BHP Website — Giao diện web

[English](README.md) · **Tiếng Việt**



Ứng dụng web React và TypeScript cho quản lý cơ sở dạy thêm và đánh giá học sinh. Ứng dụng gọi API Management và Exam qua Gateway chung, được Nginx phục vụ dưới dạng static asset khi chạy Docker.

[Kiến trúc hệ thống và tài liệu tích hợp](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/README.vi.md)

## Chức năng

- Các route quản lý người dùng, đăng ký, lớp, thời khóa biểu, tuần học, điểm danh, học liệu và chi phí.
- Các route học sinh về khóa học, lịch học và học liệu.
- Các route quản trị câu hỏi, tạo/sửa đề thi và OMR.
- Các route làm bài và xem kết quả của học sinh.
- Sinh kiểu TypeScript từ OpenAPI của hai dịch vụ backend.

## Công nghệ

React 19 · TypeScript 5.8 · Vite 6 · Ant Design · TanStack Query · React Router · Axios · Zustand · Nginx

## Triển khai tích hợp

Sử dụng [DoAn1_BhpWebsite](https://github.com/PhDuy2005/DoAn1_BhpWebsite) để chạy toàn bộ hệ thống cùng cấu hình Docker Compose dùng chung.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Chỉnh cấu hình phát triển trước khi chạy.
docker compose up --build -d
```

## Phát triển local

Dùng Node.js 22 và npm (Docker builder cũng dùng Node 22). Làm việc trên nhánh `APIGateway_implement`, bảo đảm Gateway backend có thể truy cập và cài dependencies bằng `npm ci`.

## Cấu hình

| Biến môi trường | Mặc định local / hướng dẫn |
| --- | --- |
| `VITE_APP_API_URL_MS` | http://localhost:8084 |
| `VITE_APP_API_URL_ES` | http://localhost:8084 |

Vite cấu hình `envDir` là **thư mục cha** của thư mục frontend. Trong checkout tích hợp (`DoAn1_BhpWebsite/Project_1`), Vite đọc `.env` tại root tích hợp. Với clone độc lập, sao chép `.env.example` của repository này thành `.env` trong thư mục cha của clone, hoặc đặt các biến trong môi trường tiến trình trước khi chạy Vite. `.env` bên trong thư mục frontend không thuộc env directory đã cấu hình. Tránh ghi đè `.env` có sẵn ở thư mục cha.

Compose đọc `.env` ở root tích hợp để nội suy và truyền hai URL làm Docker build arguments. Chúng được nhúng vào bản build trình duyệt; cần build lại sau khi thay đổi. `vite.config.ts` cũng định nghĩa `process.env.GEMINI_API_KEY` từ môi trường thư mục cha. Nếu được tham chiếu, giá trị có thể bị nhúng và lộ trong client assets: không đặt secret ở đây. Xóa định nghĩa này cần thay đổi code riêng.

## Khởi động development server

```bash
npm ci
npm run dev
```

Mở `http://localhost:3000`. Để chạy bản build tương tự môi trường triển khai local, dùng Docker Compose từ repository tích hợp. Biến Vite là cấu hình công khai tại thời điểm build, không dùng để lưu secret.

## Kiểu dữ liệu API và tổ chức nguồn

Khi Gateway đang chạy, dùng `npm run codegen:ms` và `npm run codegen:es` để sinh lại kiểu API. Script `npm run codegen` hiện gọi pnpm. React Router định nghĩa route công khai, route học sinh cần đăng nhập và route admin có role guard trong `src/app/router.tsx`; backend vẫn chịu trách nhiệm phân quyền. TanStack Query quản lý server state và Zustand dùng cho client state. Mã nguồn tách route (`src/app/routes/`), tính năng (`src/features/`), component tái sử dụng (`src/components/`), hook (`src/hooks/`), thư viện (`src/lib/`) và kiểu API (`src/types/`).

Xem [hướng dẫn cấu trúc code](docs/CODEBASE_STRUCTURE.react-spring-mysql.v2.md), [hướng dẫn Management API](docs/guide/API%20Guide%200%20-%20Danh%20muc%20module.md) và [tổng quan Exam API](docs/es-guide/API_GUIDE_0_OVERVIEW.md); đối chiếu các hướng dẫn cũ với endpoint hiện tại.

## Hình ảnh giao diện

Ảnh giao diện trích từ báo cáo đồ án; thông tin nhận dạng hiển thị đã được che ở các ảnh được chọn. Ảnh minh họa trạng thái tại thời điểm lập báo cáo, không phải ảnh chụp phiên bản HEAD mới nhất.

| Trang chủ | Danh sách khóa học |
| --- | --- |
| ![Trang chủ](docs/images/screenshots/landing.png) | ![Danh sách khóa học](docs/images/screenshots/courses.png) |

| Dashboard quản lý | Quản lý thời khóa biểu |
| --- | --- |
| ![Dashboard quản lý](docs/images/screenshots/dashboard.png) | ![Quản lý thời khóa biểu](docs/images/screenshots/timetable.png) |

| Ngân hàng câu hỏi | Quản lý phòng thi |
| --- | --- |
| ![Ngân hàng câu hỏi](docs/images/screenshots/question-bank.png) | ![Quản lý phòng thi](docs/images/screenshots/exam-management.png) |

| Chi tiết phòng thi trước khi bắt đầu | Tạo mã đề và chuẩn bị upload OMR |
| --- | --- |
| ![Chi tiết phòng thi trước khi bắt đầu](docs/images/screenshots/exam-detail.png) | ![Tạo mã đề và chuẩn bị upload OMR](docs/images/screenshots/omr-upload.png) |


## Build và kiểm tra

```bash
npm run lint
npm run build
```

Build tạo static assets trong `dist/`. Docker image phục vụ chúng bằng Nginx.
