# Track1 · Day 23 · Metrics Pack

## Thông tin học viên
- **Họ và tên:** Đặng Ngọc Anh
- **MHV:** 2A202601706

## Dự án chọn làm
- **Tên dự án:** SanhXM
- **Mô tả ngắn (1–2 câu):** Trợ lý AI cho tài xế công nghệ - hỏi đáp chính sách thưởng/phạt có trích nguồn và ngày hiệu lực, gợi ý khu vực/khung giờ chạy hiệu quả, tra thu nhập & đối soát. Hỏi bằng chữ hoặc giọng nói, dùng trên trình duyệt (PWA). Use case phân tích sâu trong bài này: hỏi đáp chính sách.

## Metrics Pack
- **Link tệp Metrics Pack:** https://gainful-gastonia-6e0.notion.site/2A202601706_-ng-Ng-c-Anh-Metrics-Pack-3b3efe85e64c80b6ac79e9546b620f03?source=copy_link

## Điều mang về áp dụng cho dự án thật
- Core action phải chốt tại thời điểm value được giao (câu trả lời có trích nguồn), không phải tại thời điểm câu hỏi được gửi - AI tạo ra output không có nghĩa là user đã nhận value.
- Cadence và retention window phải suy từ nature thật của hành vi (ở đây là event-driven, theo tuần) thay vì mặc định daily/weekly theo thói quen dashboard.
- North Star Metric cần quality threshold rõ ràng (có trích nguồn, đúng phạm vi, không fallback) để không bị game bằng cách tăng số lượng thuần.
