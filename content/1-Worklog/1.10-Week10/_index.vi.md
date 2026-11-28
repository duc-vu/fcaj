---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

- Tìm hiểu hàng đợi và thông báo sau nền tảng Lambda, IAM và CloudFormation.
- Liên hệ xử lý bất đồng bộ, kiểm tra dữ liệu và giám sát với Tindy.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tìm hiểu producer, consumer, queue và topic; phân biệt vai trò SQS với SNS.<br>Đọc luồng gửi, nhận, xóa message và các khái niệm retry, visibility timeout, dead-letter queue. | 16/11/2026 | 16/11/2026 | [FCJ - SNS và SQS](https://000077.awsfcaj.com/) |
| Thứ Ba | Tại văn phòng: phác thảo luồng xử lý tài liệu của Tindy và xác định bước có thể tách qua hàng đợi.<br>Trao đổi cách theo dõi trạng thái, xử lý message trùng và báo lỗi cho người dùng; ghi lại phương án cần kiểm chứng. | 17/11/2026 | 17/11/2026 | [FCJ - SNS và SQS](https://000077.awsfcaj.com/) |
| Thứ Năm | Ôn schema đầu ra và kiểm tra bằng chứng của tính năng trích xuất hồ sơ.<br>Chuẩn bị các trường hợp CV thiếu thông tin, dữ liệu mâu thuẫn và đầu vào vượt giới hạn để đánh giá prompt; phân biệt kiểm thử offline với gọi Bedrock thật. | 19/11/2026 | 19/11/2026 | [Tindy - Hướng dẫn kiểm thử](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/123307259f1f2d0ef42c435d7f646ec803c74c06/tests/Manual/AiProfileExtraction/README.md) |
| Thứ Sáu | Ôn cách đọc CloudWatch log và metric sau khi đã hiểu luồng ứng dụng.<br>Đề xuất thông tin chẩn đoán cho tác vụ trích xuất: thời gian xử lý, trạng thái và loại lỗi; tránh ghi nội dung CV hoặc secret vào log. | 20/11/2026 | 20/11/2026 | [FCJ - CloudWatch](https://000008.awsfcaj.com/) |

### Kết quả đạt được tuần 10

- Phân biệt cơ chế hàng đợi SQS và thông báo SNS, bao gồm retry và dead-letter queue.
- Phác thảo luồng xử lý tài liệu Tindy và trao đổi cách theo dõi trạng thái.
- Chuẩn bị các ca đánh giá trích xuất và các trường log phục vụ chẩn đoán.
