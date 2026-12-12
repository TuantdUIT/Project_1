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

Dùng Node.js 22 (CI) và npm. Làm việc trên nhánh `APIGateway_implement`, sao chép `.env.example` thành `.env`, bảo đảm Gateway backend có thể truy cập.

## Cấu hình

| Biến môi trường | Mặc định local / hướng dẫn |
| --- | --- |
| `VITE_APP_API_URL_MS` | http://localhost:8084 |
| `VITE_APP_API_URL_ES` | http://localhost:8084 |

Thiết lập biến trong môi trường tiến trình hoặc cấu hình chạy của IDE. Docker Compose đọc `.env` ở root; khi chạy độc lập, runtime có thể không tự đọc file này.

## Khởi động development server

```bash
npm ci
npm run dev
```

Mở `http://localhost:3000`. Để chạy bản build tương tự môi trường triển khai local, dùng Docker Compose từ repository tích hợp. Biến Vite là cấu hình công khai tại thời điểm build, không dùng để lưu secret.

## Kiểu dữ liệu API và tổ chức nguồn

Khi Gateway đang chạy, dùng `npm run codegen:ms` và `npm run codegen:es` để sinh lại kiểu API. Script `npm run codegen` hiện gọi pnpm. Mã nguồn tách route (`src/app/routes/`), tính năng (`src/features/`), component tái sử dụng (`src/components/`), hook (`src/hooks/`), thư viện (`src/lib/`) và kiểu API (`src/types/`).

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

Các lệnh dựa trên cấu hình build/CI của dự án; chưa được thực thi trong lượt soạn tài liệu này.
