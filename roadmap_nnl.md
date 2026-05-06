## NOW

**Vấn đề:** Học sinh phải chờ 24–72h mới được trả lời → bỏ cuộc giữa chừng, không tiếp tục tìm hiểu  
**Sẽ làm:** Triển khai hệ thống trả lời tự động dựa trên tài liệu (RAG) để đảm bảo phản hồi tức thì cho các câu hỏi lặp lại

**Vấn đề:** Khi AI không trả lời được, user bị kẹt và mất niềm tin → không quay lại hệ thống  
**Sẽ làm:** Thiết kế luồng chuyển sang human đơn giản (gửi transcript + notify) để đảm bảo không có dead-end


## NEXT

**Vấn đề:** Học sinh nhận được câu trả lời nhưng không biết nên làm gì tiếp theo → không chuyển thành đăng ký  
**Sẽ làm:** Xây hệ thống dẫn dắt hội thoại theo funnel (gợi ý bước tiếp theo dựa trên trạng thái user)

**Vấn đề:** User không tin hoàn toàn vào câu trả lời của AI → hỏi lại nhiều lần hoặc bỏ hệ thống  
**Sẽ làm:** Cải thiện trust layer (hiển thị nguồn, cảnh báo, cho phép verify thông tin)

**Vấn đề:** Không đo được AI có thực sự giảm backlog hay tăng conversion hay không  
**Sẽ làm:** Xây hệ thống tracking các metric chính (AI resolution rate, conversion từ hỏi → đăng ký)


## LATER

**Vấn đề:** Mỗi trường có quy trình tuyển sinh khác nhau → khó scale nếu phải customize thủ công  
**Có thể làm:** Xây platform cho phép cấu hình funnel tuyển sinh theo từng trường (có thể bỏ nếu không đủ demand)

**Vấn đề:** Hành trình tuyển sinh trải dài nhiều kênh (chat, email, portal) → trải nghiệm bị rời rạc  
**Có thể làm:** Tích hợp đa kênh và đồng bộ dữ liệu hành trình user (có thể bỏ nếu integration quá phức tạp)