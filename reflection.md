# Reflection Cá Nhân

**Họ và tên:** Nguyễn Ngọc Hiếu
**Mã số:** 2A202600187
**Nhóm:** 08
**Vai trò trong dự án:** Backend / Database & DevOps Engineer

---

## 1. Vai trò và Đóng góp chính

Trong dự án Vinmec AI Triage, tôi đảm nhận trách nhiệm thiết kế hệ thống dữ liệu, xây dựng luồng bọc lót vận hành cho Điều dưỡng (Thin Human-Triage) và chịu trách nhiệm triển khai (deployment) toàn bộ hệ thống. Cụ thể:

- **Thiết kế và xây dựng Database (Supabase):** \* Thiết lập cơ sở dữ liệu PostgreSQL trên Supabase.
  - Tạo schema cho các bảng cốt lõi: `departments`, `triage_logs` (lưu trữ vector embeddings để tạo Semantic Memory), và `human_triage_queue`.
  - Tích hợp extension `pgvector` để phục vụ tính năng tìm kiếm ngữ nghĩa (Cosine similarity) cho luồng cảnh báo Red Flags khẩn cấp.
- **Xây dựng luồng Thin Human-Triage:** \* Thiết kế logic hàng đợi (Queue) cho các ca bệnh có độ tự tin của AI ở mức trung bình (60-85%).
  - Ứng dụng Supabase Realtime (WebSockets) để đẩy ngay lập tức các ca bệnh này lên màn hình dashboard của Điều dưỡng mà không cần polling liên tục.
  - Xây dựng API endpoint (`POST /api/v1/queue/resolve`) để Điều dưỡng có thể duyệt (Approve) hoặc đổi khoa trực tiếp, sau đó cập nhật lại bản ghi vào `triage_logs` để AI học hỏi.
- **Triển khai hệ thống (Deployment):**
  - Đóng gói (Dockerize) backend Python/FastAPI và triển khai lên Render/Fly.io.
  - Cấu hình triển khai Frontend Next.js lên Vercel.
  - Thiết lập các biến môi trường (Environment Variables) an toàn cho production (API keys, Supabase DB string).

## 2. Khó khăn gặp phải & Giải pháp

- **Đồng bộ dữ liệu Realtime cho luồng Điều dưỡng:**
  - _Vấn đề:_ Ban đầu luồng duyệt ca bệnh bị trễ do frontend phải gọi API liên tục (polling) để kiểm tra xem có ca bệnh nào mới có độ tự tin < 85% bị đẩy vào hàng đợi không.
  - _Giải pháp:_ Chuyển đổi sang sử dụng Supabase Realtime WebSockets. Khi backend chèn một bản ghi vào bảng `human_triage_queue`, Supabase sẽ tự động broadcast event này tới Next.js frontend của Điều dưỡng, giúp giảm latency xuống mức mili-giây và tối ưu tài nguyên server.
- **Quản lý giới hạn thời gian (SLA Timeout) cho Triage Queue:**
  - _Vấn đề:_ Hệ thống yêu cầu nếu quá 3 phút Điều dưỡng không nhận ca, phải chuyển sang luồng gọi Tổng đài viên.
  - _Giải pháp:_ Thêm trường `status` (`PENDING`, `RESOLVED`, `TIMEOUT`) và `created_at` vào bảng queue. Cấu hình background task hoặc trigger kiểm tra định kỳ để tự động đổi trạng thái sang `TIMEOUT` nếu bản ghi tồn tại quá SLA quy định, đồng thời gửi phản hồi về cho frontend bệnh nhân.
- **Cấu hình kết nối giữa Docker Backend và Frontend trên Cloud:**
  - _Vấn đề:_ Xử lý lỗi CORS và kết nối database thất bại khi deploy tách biệt (Vercel cho FE, Render/Fly.io cho BE).
  - _Giải pháp:_ Cấu hình lại file `.env` chuẩn xác cho cả hai môi trường, thêm CORS middleware vào FastAPI để whitelist domain của Vercel, và sử dụng connection pooling của Supabase để duy trì tính ổn định của DB dưới tải của Docker container.

## 3. Bài học rút ra (Reflection)

- **Tầm quan trọng của "Human-in-the-loop":** Việc xây dựng luồng Thin Human-Triage giúp tôi nhận ra rằng AI trong y tế không nhất thiết phải đúng 100% tự động. Việc thiết kế một điểm chạm để con người (Điều dưỡng) can thiệp nhanh chỉ trong 15-30s mang lại sự cân bằng hoàn hảo giữa hiệu suất hệ thống và tính an toàn lâm sàng.
- **Lợi thế của kiến trúc All-in-one (Supabase):** Việc sử dụng Supabase cho phép tôi vừa quản lý quan hệ dữ liệu (relational), vừa lưu trữ vector (`pgvector`) cho AI, đồng thời giải quyết bài toán realtime queue. Điều này đặc biệt hiệu quả và tăng tốc độ phát triển (velocity) trong môi trường Hackathon.
- **Sự chặt chẽ trong luồng học (Data Flywheel):** Tôi hiểu sâu hơn về cách thiết kế database không chỉ để lưu trữ tĩnh, mà còn để phục vụ việc huấn luyện lại (fine-tune) model. Việc lưu log `raw_symptoms` và `final_dept` khi có sự can thiệp của Điều dưỡng/Bác sĩ chính là tài sản lớn nhất để tạo ra "con hào kinh tế" (Moat) dữ liệu cho hệ thống.
