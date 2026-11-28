---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

- Bổ sung công cụ kiểm tra kết quả trích xuất hồ sơ và đối chiếu với danh mục kỹ năng, vai trò.
- Cải thiện prompt, kiểm tra bằng chứng và xử lý song song các nhóm dữ liệu hồ sơ.
- Thử nghiệm tích hợp Qwen, chuyển sang Gemma trên Bedrock và đơn giản hóa mã nguồn theo provider được chọn.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Bổ sung công cụ chạy cục bộ để xem lại kết quả trích xuất từ PDF và văn bản.<br>Đối chiếu các mã kỹ năng, vai trò với danh mục đang hoạt động qua API backend.<br>Bổ sung self-test offline và hướng dẫn kiểm tra; tách chế độ gọi Bedrock thật khỏi kiểm thử offline. | 26/10/2026 | 26/10/2026 | [Tindy - Công cụ kiểm tra hồ sơ cục bộ](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/commit/fd7b2614fd82c7bad8bcc03be5c48a43b51cc31e)<br>[Tindy - Hướng dẫn kiểm tra](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/123307259f1f2d0ef42c435d7f646ec803c74c06/tests/Manual/AiProfileExtraction/README.md) |
| Thứ Ba | Tách trích xuất các trường đơn và danh sách kỹ năng, kinh nghiệm, chứng chỉ thành hai lượt model chạy song song, sau đó ghép và kiểm tra bản nháp.<br>Dùng mã tham chiếu kỹ năng, vai trò theo từng request; kiểm tra bằng chứng và giữ đúng mức chi tiết của ngày tháng trong nguồn.<br>Bổ sung kiểm thử, giới hạn xử lý đồng thời và thông tin chẩn đoán trong môi trường phát triển.<br>Thử tích hợp Qwen3 VL với PDF chuyển thành ảnh và giới hạn đầu vào; cuối ngày hoàn nguyên tích hợp Qwen để trở lại Nova. | 27/10/2026 | 27/10/2026 | [Tindy - API sau khi ghép hai lượt trích xuất](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/30d2f4453327fc31c1fda959a9e83af2e40ec633/docs/api/AI_PROFILE_EXTRACTION.md)<br>[Tindy - Tích hợp Qwen3 VL](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/commit/146aa24)<br>[Tindy - Hoàn nguyên về Nova](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/commit/30d2f4453327fc31c1fda959a9e83af2e40ec633) |
| Thứ Tư | Tích hợp Gemma 4 31B qua Bedrock Mantle Responses API, gửi PDF trực tiếp và nhận dữ liệu qua function call.<br>Đặt Gemma làm model mặc định; loại bỏ các nhánh xử lý model cũ và gom các giới hạn, thông tin chẩn đoán về một nơi.<br>Cập nhật tài liệu cấu hình, kiểm thử hồi quy và ghi nhận kết quả thử nghiệm thực tế cùng các điểm còn cần kiểm tra về chất lượng trích xuất. | 28/10/2026 | 28/10/2026 | [Tindy - Cấu hình Gemma và kết quả kiểm chứng](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/40358ee9e644dc420c8aae889791465e621f1c1d/docs/guide/AI_PROFILE_EXTRACTION_SETUP.md)<br>[Tindy - Hợp đồng API sau refactor](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/40358ee9e644dc420c8aae889791465e621f1c1d/docs/api/AI_PROFILE_EXTRACTION.md) |

### Kết quả đạt được tuần 7

- Đã bổ sung công cụ kiểm tra cục bộ và self-test offline để hỗ trợ đối chiếu kết quả với danh mục.
- Luồng trích xuất chạy song song hai lượt, kiểm tra mã tham chiếu và bằng chứng, sau đó ghép thành bản nháp thống nhất; khi một lượt lỗi, không trả kết quả một phần.
- Đã thử tích hợp Qwen và hoàn nguyên về Nova trước khi chuyển provider sang Gemma 4 31B ngày 28/10.
- Theo tài liệu trong nhánh, sau refactor có 558 kiểm thử hồi quy không cần Docker chạy thành công. Lượt thử Gemma trước refactor trả được bản nháp qua validator, nhưng đánh giá nội dung vẫn còn điểm chưa đạt; chưa có lượt thử AWS thực tế mới sau refactor.
- Đã cập nhật tài liệu cấu hình, giới hạn đầu vào và hướng dẫn chẩn đoán lỗi cho provider Gemma.
