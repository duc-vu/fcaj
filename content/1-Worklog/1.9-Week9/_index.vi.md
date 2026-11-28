---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

- Bổ sung nền tảng Linux, Docker và container trước ECS.
- Tìm hiểu triển khai hạ tầng bằng CloudFormation sau khi hiểu các tài nguyên cần mô tả.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Ôn terminal Linux, biến môi trường, cổng ứng dụng và log.<br>Thực hành Dockerfile, image, container; chạy một ứng dụng mẫu cục bộ trước khi tìm hiểu container trên AWS. | 09/11/2026 | 09/11/2026 | [FCJ - Docker](https://000015.awsfcaj.com/) |
| Thứ Ba | Tìm hiểu registry và Amazon ECR, quy trình build, tag và push image.<br>Khám phá ECS cluster, task definition, service và phân biệt task role với execution role; liên hệ VPC, subnet và security group đã học. | 10/11/2026 | 10/11/2026 | [FCJ - Amazon ECS](https://000016.awsfcaj.com/) |
| Thứ Sáu | Ôn ALB, target group và health check trước khi tìm hiểu đường đi của request đến container.<br>Đọc cấu hình container của Tindy, đối chiếu cổng ứng dụng, quyền đọc secret và kết nối cơ sở dữ liệu. | 13/11/2026 | 13/11/2026 | [FCJ - Amazon ECS](https://000016.awsfcaj.com/) |
| Thứ Bảy | Làm quen YAML, resource, parameter và output trong CloudFormation.<br>Thực hành đọc một template nhỏ, theo dõi stack events và tìm hiểu thứ tự phụ thuộc tài nguyên trước khi xem hạ tầng Tindy. | 14/11/2026 | 14/11/2026 | [FCJ - CloudFormation](https://000037.awsfcaj.com/) |

### Kết quả đạt được tuần 9

- Nắm được quy trình tạo image Docker và đưa image lên Amazon ECR.
- Phân biệt các thành phần ECS, quyền của task và luồng request qua ALB.
- Đọc được cấu trúc template CloudFormation và quan hệ phụ thuộc tài nguyên.
