---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

- Thực hành với AWS Lambda và tìm hiểu cách dùng Lambda function để tự động hóa tác vụ trên AWS.
- Xây dựng API trích xuất bản nháp hồ sơ từ CV PDF hoặc văn bản cho Tindy.
- Tích hợp Amazon Bedrock với Amazon Nova 2 Lite và kiểm tra dữ liệu đầu ra theo danh mục kỹ năng, vai trò đang hoạt động.
- Thiết kế luồng để người dùng xem lại gợi ý trước khi lưu hồ sơ.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Thực hành với AWS Lambda.<br>Tìm hiểu cách dùng Lambda function để tự động hóa tác vụ, tham khảo tình huống bật và tắt EC2 instance nhằm tối ưu chi phí. | 19/10/2026 | 19/10/2026 | [FCJ - Tối ưu chi phí EC2 với Lambda](https://000022.awsfcaj.com/vi/) |
| Thứ Sáu | Xây dựng endpoint `POST /api/ai/extract-profile` nhận CV PDF hoặc văn bản, kiểm tra xác thực và dữ liệu đầu vào.<br>Tích hợp Amazon Nova 2 Lite qua Amazon Bedrock để trích xuất thông tin hồ sơ, kỹ năng, kinh nghiệm và chứng chỉ.<br>Kiểm tra bản nháp theo schema và danh mục đang hoạt động; trả cảnh báo cho thông tin thiếu hoặc mâu thuẫn.<br>Bổ sung hướng dẫn cấu hình và quy trình người dùng kiểm tra kết quả trước khi lưu. | 23/10/2026 | 23/10/2026 | [Tindy - API trích xuất hồ sơ ngày 23/10](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/71590d85524e47b07d01254d00a7d7dba9344101/docs/api/AI_PROFILE_EXTRACTION.md)<br>[Tindy - Cấu hình Nova và Bedrock](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/71590d85524e47b07d01254d00a7d7dba9344101/docs/guide/AI_PROFILE_EXTRACTION_SETUP.md) |

### Kết quả đạt được tuần 6

- Đã thực hành với AWS Lambda và bước đầu tìm hiểu ứng dụng của Lambda trong tự động hóa tác vụ trên AWS.
- Đã xây dựng phiên bản đầu của API trích xuất hồ sơ, trả bản nháp gồm thông tin hồ sơ, kinh nghiệm, chứng chỉ và cảnh báo.
- Đã tích hợp Nova 2 Lite với Bedrock và bổ sung kiểm tra dữ liệu đầu vào, đầu ra, kỹ năng và vai trò theo danh mục.
- Kết quả trích xuất được trả cho người dùng xem lại; API không tự ghi bản nháp vào cơ sở dữ liệu.
- Đã có tài liệu cấu hình và hợp đồng API để hỗ trợ tích hợp, kiểm tra tính năng.
