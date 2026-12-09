# thuthapthongtinnguoidung
khảo sát thị trường, nghiên cứu khách hàng, thu thập dữ liệu học thuật
# SurveyFlow - Nền tảng Khảo sát & Thu thập Dữ liệu Nghiên cứu

Hệ thống tạo biểu mẫu, phân phối khảo sát và tổng hợp dữ liệu theo thời gian thực phục vụ nghiên cứu thị trường, phân tích hành vi khách hàng và thu thập dữ liệu học thuật.

## Giới thiệu
Việc thu thập dữ liệu qua các công cụ truyền thống thường gặp hạn chế về khả năng rẽ nhánh câu hỏi (logic nhảy trang), kiểm soát chất lượng câu trả lời và khó tích hợp vào quy trình phân tích chuyên sâu. **SurveyFlow** được xây dựng nhằm giải quyết bài toán này với khả năng tùy biến linh hoạt, đảm bảo tính toàn vẹn dữ liệu và hỗ trợ xuất file chuẩn hóa cho các công cụ phân tích như SPSS, R, Python hay Excel.

## Tính năng chính
- **Trình tạo khảo sát kéo-thả:** Hỗ trợ đa dạng loại câu hỏi (trắc nghiệm, thang đo Likert, ma trận, câu hỏi mở, tải tệp lên).
- **Logic điều hướng thông minh (Skip Logic):** Tự động ẩn/hiện hoặc chuyển hướng câu hỏi dựa trên lựa chọn trước đó của người trả lời.
- **Kiểm soát chất lượng & Bảo mật dữ liệu:**
  - Chặn gửi trùng lặp qua IP/Session và tích hợp câu hỏi bẫy (Attention Check) để lọc dữ liệu rác.
  - Hỗ trợ ẩn danh hóa thông tin định danh (PII) đáp ứng tiêu chuẩn đạo đức trong nghiên cứu học thuật.
- **Báo cáo & Xuất dữ liệu đa định dạng:** Biểu đồ thống kê trực quan theo thời gian thực; xuất dữ liệu thô và dữ liệu đã mã hóa sang `.csv`, `.xlsx`, `.json` hoặc định dạng `.sav` (SPSS).

## Công nghệ sử dụng
- **Frontend:** React / Next.js, Tailwind CSS
- **Backend:** Node.js (Express) / Python (FastAPI)
- **Cơ sở dữ liệu:** PostgreSQL (lưu cấu trúc câu hỏi & người dùng), MongoDB (lưu trữ phản hồi linh hoạt)
- **Phân tích & Xuất dữ liệu:** Pandas, OpenPyXL

## Cấu trúc thư mục
```text
├── frontend/          # Giao diện người tạo khảo sát và trang điền biểu mẫu
├── backend/           # API xử lý logic khảo sát, phân quyền và xuất dữ liệu
├── analytics/         # Script làm sạch và chuẩn hóa dữ liệu mẫu
├── .env.example       # Biến môi trường mẫu
└── README.md
```

## Cài đặt và chạy dự án

### 1. Yêu cầu hệ thống
- Node.js >= 18.x hoặc Python >= 3.10
- PostgreSQL & MongoDB đang hoạt động

### 2. Các bước cài đặt
1. **Clone repository:**
   ```bash
   git clone https://github.com<ten-user>/surveyflow.git
   cd surveyflow
   ```

2. **Cấu hình biến môi trường:**
   ```bash
   cp .env.example .env
   # Cập nhật chuỗi kết nối Database và SECRET_KEY trong file .env
   ```

3. **Cài đặt thư viện & Khởi chạy:**
   ```bash
   # Khởi chạy Backend
   cd backend
   npm install
   npm run dev

   # Khởi chạy Frontend (mở terminal mới)
   cd frontend
   npm install
   npm run dev
   ```
   Truy cập ứng dụng tại `http://localhost:3000`.

## Quyền riêng tư & Đạo đức nghiên cứu
Dự án thiết kế sẵn màn hình **Chấp thuận tham gia nghiên cứu (Informed Consent)** ở đầu mỗi biểu mẫu, cho phép người tham gia nắm rõ mục đích thu thập, phạm vi sử dụng dữ liệu và quyền rút lui bất cứ lúc nào.

## Đóng góp & Giấy phép
Mọi đóng góp (Pull Request) hoặc báo lỗi (Issue) đều được hoan nghênh. Dự án được phát hành dưới giấy phép [MIT License](LICENSE).
