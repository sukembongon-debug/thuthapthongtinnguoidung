# thuthapthongtinnguoidung
khảo sát thị trường, nghiên cứu khách hàng, thu thập dữ liệu học thuật
# Survey, Market Research & Academic Data Collection Pipeline

Dự án cung cấp khung làm việc (framework), biểu mẫu chuẩn hóa, quy trình làm sạch và ẩn danh hóa dữ liệu phục vụ **khảo sát thị trường**, **nghiên cứu khách hàng** và **thu thập dữ liệu học thuật** theo hướng minh bạch, có sự đồng thuận (informed consent) và tuân thủ quyền riêng tư.

## Mục tiêu dự án
- **Khảo sát thị trường:** Thu thập phản hồi về xu hướng tiêu dùng, mức độ sẵn sàng chi trả và nhu cầu nổi bật theo phân khúc.
- **Nghiên cứu khách hàng (UX / Customer Discovery):** Ghi nhận hành vi sử dụng sản phẩm, điểm đau (pain points) và động lực ra quyết định.
- **Dữ liệu học thuật:** Xây dựng bộ dữ liệu phục vụ nghiên cứu khoa học, luận văn hoặc kiểm thử giả thuyết với quy trình mã hóa và bảo mật rõ ràng.

## Nguyên tắc cốt lõi & Tuân thủ dữ liệu
1. **Minh bạch mục đích:** Thông báo rõ mục đích sử dụng dữ liệu, đơn vị chủ trì và thời gian lưu trữ trước khi người tham gia điền thông tin.
2. **Sự đồng thuận rõ ràng (Informed Consent):** Yêu cầu xác nhận đồng ý tham gia và cho phép rút lại dữ liệu khi cần.
3. **Giảm thiểu dữ liệu & Ẩn danh hóa (Anonymization):** Chỉ thu thập trường thực sự cần thiết; tách biệt hoặc loại bỏ thông tin định danh cá nhân (PII) trước khi phân tích hoặc chia sẻ.
4. **Tuân thủ pháp lý:** Thiết kế quy trình phù hợp với quy định bảo vệ dữ liệu cá nhân hiện hành (như Nghị định 13/2023/NĐ-CP tại Việt Nam, GDPR hoặc quy định hội đồng đạo đức nghiên cứu của trường/viện).

## Cấu trúc thư mục gợi ý

```text
├── docs/
│   ├── ethics-and-consent.md       # Mẫu thông báo đồng thuận & chính sách quyền riêng tư
│   ├── codebook.md                # Từ điển biến, thang đo và quy ước mã hóa dữ liệu
│   └── methodology.md             # Phương pháp chọn mẫu, thiết kế câu hỏi & kiểm soát thiên lệch
├── surveys/
│   ├── market-research-template.md # Mẫu câu hỏi khảo sát thị trường
│   ├── customer-discovery-template.md # Mẫu câu hỏi nghiên cứu khách hàng
│   └── academic-survey-template.md # Mẫu bảng hỏi học thuật (Likert, nhân khẩu học, kiểm soát)
├── scripts/
│   ├── validate_responses.py      # Kiểm tra dữ liệu thiếu, trả lời bất thường, trùng lặp
│   └── anonymize_data.py          # Loại bỏ/mã hóa thông tin định danh trước khi phân tích
├── data/
│   ├── raw/                       # Dữ liệu thô (khuyến nghị thêm vào .gitignore nếu chứa PII)
│   └── processed/                 # Dữ liệu đã làm sạch và ẩn danh hóa
└── README.md
