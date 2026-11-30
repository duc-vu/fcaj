---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

- Rà soát luồng xử lý và kiểm tra tính năng trích xuất hồ sơ.
- Đối chiếu kết quả với dữ liệu đầu vào, kiểm tra cấu hình và tài nguyên phục vụ thử nghiệm.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Rà luồng API nhận CV hoặc văn bản, kiểm tra đầu vào, gọi model và trả bản nháp.<br>Lập bảng theo dõi chất lượng từng trường dữ liệu; ghi riêng lỗi schema, thiếu bằng chứng và sai nội dung. | 23/11/2026 | 23/11/2026 | [Tindy - Hợp đồng API](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/40358ee9e644dc420c8aae889791465e621f1c1d/docs/api/AI_PROFILE_EXTRACTION.md) |
| Thứ Ba | Rà các ca lỗi xác thực, file không hợp lệ và model không trả được kết quả.<br>Đối chiếu bước người dùng xem lại và xác nhận trước khi lưu; lập danh sách ca tích hợp cần chạy cùng frontend. | 24/11/2026 | 24/11/2026 | [Tindy - Cấu hình và kiểm chứng](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/40358ee9e644dc420c8aae889791465e621f1c1d/docs/guide/AI_PROFILE_EXTRACTION_SETUP.md) |
| Thứ Năm | Rà soát và kiểm tra lại dữ liệu trả về của tính năng trích xuất hồ sơ.<br>Đối chiếu các trường thông tin, kỹ năng và kinh nghiệm với CV mẫu; kiểm tra cảnh báo khi thiếu dữ kiện hoặc thông tin không khớp danh mục. | 26/11/2026 | 26/11/2026 | [Tindy - Hợp đồng API](https://github.com/FCAJ-OJT-Fall26/tindy-platform-backend/blob/40358ee9e644dc420c8aae889791465e621f1c1d/docs/api/AI_PROFILE_EXTRACTION.md) |
| Thứ Sáu | Rà soát ngân sách và các tài nguyên AWS dùng cho lab.<br>Kiểm tra lại cấu hình cảnh báo chi phí, xác định tài nguyên còn sử dụng và tài nguyên không còn cần cho thử nghiệm. | 27/11/2026 | 27/11/2026 | [FCJ - AWS Budgets](https://000007.awsfcaj.com/) |

### Kết quả đạt được tuần 11

- Rà soát luồng trích xuất hồ sơ, các trường hợp lỗi và bước duyệt kết quả trước khi lưu.
- Đối chiếu dữ liệu trích xuất với CV mẫu và kiểm tra các cảnh báo trả về.
- Kiểm tra ngân sách, cảnh báo chi phí và tình trạng sử dụng tài nguyên lab.
