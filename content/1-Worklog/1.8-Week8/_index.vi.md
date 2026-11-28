---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

- Thực hành AWS WAF, AWS Secrets Manager và Amazon GuardDuty ở mức cơ bản.
- Ôn IAM, mạng VPC, CloudFront và khái niệm mã hóa trước khi liên hệ các lớp bảo vệ cho Tindy.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Ôn luồng HTTP qua CloudFront và phân biệt Security Group với WAF.<br>Thực hành web ACL, managed rule và quan sát request trên môi trường thử nghiệm. | 02/11/2026 | 02/11/2026 | [FCJ - WAF web ACL](https://000026.awsfcaj.com/3-useawswaf/3.1-createswebacl/) |
| Thứ Ba | Ôn quyền IAM đọc secret và vai trò của khóa KMS.<br>Thực hành lưu và đọc thông tin bí mật bằng Secrets Manager; tìm hiểu cách tách mật khẩu khỏi cấu hình ứng dụng. | 03/11/2026 | 03/11/2026 | [FCJ - Secrets Manager cho RDS](https://000096.awsfcaj.com/3-rds-phase/) |
| Thứ Sáu | Tìm hiểu CloudTrail ghi hoạt động API, VPC Flow Logs ghi lưu lượng và vai trò dữ liệu DNS.<br>Thực hành khám phá GuardDuty và đọc finding mẫu: tài nguyên liên quan, mức độ nghiêm trọng và hướng kiểm tra. | 06/11/2026 | 06/11/2026 | [FCJ - GuardDuty](https://000098.awsfcaj.com/3-how-it-works/) |

### Kết quả đạt được tuần 8

- Đã thực hành cấu hình WAF, quản lý secret và đọc finding mẫu trong GuardDuty.
