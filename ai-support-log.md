# AI Support Log

**AI đã giúp tôi ở đâu?**  
Brainstorm core action từ 4 tính năng của SanhXM, đưa câu hỏi phản biện để chọn use case hỏi đáp chính sách; gợi ý cấu trúc bảng cho từng thẻ (Core Action Card, Nature Card, Retention) theo đúng template; gợi ý tên event dạng object_action và acceptance criteria mẫu.

**AI sai, hời hợt hoặc đề xuất metric sai nature ở đâu?**  
Khi tự soi lỗi, phát hiện AI để event `policy_question_submitted` map trùng vai trò với `policy_router_classified`, và bỏ sót event cho Leading metric #3 (độ trễ), tức là có metric mà chưa có event nào tính được.

**Tôi đã tự sửa hoặc quyết định lại điều gì?**
- Tự chốt core action là "nhận câu trả lời có trích nguồn" (không phải "hỏi AI") và tự chọn use case, cadence, time window activation (7 ngày) qua các câu hỏi AI đặt ra chứ không để AI quyết thay. 
- Tự sửa lỗi tracking phát hiện ở Phase 5 bằng cách gộp latency vào event có sẵn thay vì thêm event thừa.
