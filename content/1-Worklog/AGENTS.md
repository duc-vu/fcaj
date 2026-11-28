# Quy ước viết Worklog

## Phạm vi và nguồn nội dung

- Áp dụng cho thư mục `content/1-Worklog` và các thư mục tuần bên dưới.
- Người dùng cung cấp nội dung công việc trong cuộc trò chuyện. Biên tập và đưa trực tiếp vào tuần/ngày phù hợp khi được yêu cầu.
- Tuân thủ cấu trúc template hiện có trong `fcj-workshop-template/content/1-Worklog`.
- Tham khảo cách trình bày tại `D:/Workspace/New folder/FCAJ-Worklog/content/1-Worklog`. Đây là nguồn tham khảo, không phải bằng chứng về công việc người dùng đã thực hiện.
- Không tự bịa hoạt động, kết quả, trạng thái hoàn thành hoặc nguồn tài liệu. Chỉ diễn đạt kết quả đạt được khi nội dung người dùng cung cấp hỗ trợ điều đó.
- Nếu người dùng gửi nội dung cho cả tuần mà không chia ngày, có thể phân bổ hợp lý theo trình tự học/làm và nêu rõ việc phân bổ này trong phản hồi. Nếu chưa xác định được tuần đích từ ngữ cảnh, hỏi lại.

## Mốc thời gian

- Week 1 bắt đầu vào **thứ Hai, ngày 14/09/2026 (Sep 14, 2026)**.
- Ngày thứ Hai của Week N = `2026-09-14 + 7 × (N - 1)` ngày. Tự tính ngày cho các tuần tiếp theo, kể cả khi chuyển tháng hoặc năm.
- Mặc định bảng công việc gồm thứ Hai đến thứ Sáu; thêm cuối tuần khi nội dung người dùng yêu cầu.
- Ví dụ: Week 1 là 14-18/09/2026, Week 2 là 21-25/09/2026, Week 3 là 28/09-02/10/2026.
- Ngày cụ thể người dùng cung cấp được ưu tiên; nếu mâu thuẫn với tuần được chỉ định, làm rõ thay vì âm thầm đổi mốc.
- Bản Việt dùng `DD/MM/YYYY`; bản Anh dùng `MM/DD/YYYY` theo template. Front matter `date` dùng `YYYY-MM-DD`, lấy ngày bắt đầu tuần.
- Ngày bắt đầu và ngày hoàn thành phải phản ánh thông tin công việc; không mặc định mọi công việc đều hoàn thành trong ngày nếu người dùng mô tả khác.

## Cấu trúc và ngôn ngữ

- Mỗi tuần nằm trong thư mục `1.N-WeekN`.
- Cập nhật đồng bộ `_index.vi.md` (tiếng Việt) và `_index.md` (tiếng Anh): cùng công việc, ngày tháng, kết quả và nguồn tham khảo.
- Giữ front matter Hugo hợp lệ với `title`, `date`, `weight`, `chapter`, `pre`; số tuần và thứ tự phải khớp thư mục.
- Giữ ba phần chính theo template:
  1. Mục tiêu tuần.
  2. Bảng công việc gồm thứ/ngày, công việc, ngày bắt đầu, ngày hoàn thành, nguồn tài liệu.
  3. Kết quả đạt được trong tuần.
- Viết rõ ràng, cụ thể, phù hợp báo cáo thực tập; giữ đúng ý người dùng và tên dịch vụ/kỹ thuật.
- Khi thay nội dung mẫu bằng nội dung thật, bỏ cảnh báo mẫu, dấu `...` và nội dung minh họa không còn phù hợp trong tuần đang cập nhật.
- Chỉ thêm liên kết tham khảo có căn cứ từ nội dung được cung cấp hoặc đã được kiểm tra; không sao chép liên kết từ bản tham khảo nếu không liên quan.

## Tự động tìm và trích dẫn tài liệu tham khảo

- Khi viết hoặc cập nhật worklog, tự tìm tài liệu phù hợp từ danh mục https://cloudjourney.awsfcaj.com/ dựa trên nội dung công việc người dùng gửi; người dùng không cần cung cấp từng liên kết.
- Theo các liên kết workshop/bài học trong danh mục, bao gồm các tên miền con `*.awsfcaj.com`, và đọc trang đích để kiểm tra nội dung liên quan trước khi trích dẫn. Không đoán URL hoặc mã workshop.
- Điền liên kết trực tiếp đến bài học hoặc phần hướng dẫn phù hợp vào cột nguồn tài liệu của từng dòng công việc, theo dạng `[Tên bài học](URL)`. Nếu có nhiều nguồn, phân cách bằng `<br>`.
- Ưu tiên trang cụ thể hỗ trợ công việc của ngày đó; không dùng một liên kết trang chủ chung cho mọi dòng.
- Bản Việt ưu tiên phiên bản tiếng Việt, bản Anh ưu tiên phiên bản tiếng Anh của cùng bài nếu đã kiểm tra được; nếu chỉ có một phiên bản, dùng liên kết đã xác minh cho cả hai bản.
- Nếu không tìm thấy bài phù hợp hoặc không truy cập được để xác minh, báo rõ trong phản hồi và để ô nguồn là `-` khi chưa có nguồn hợp lệ. Không gắn bài không liên quan để điền đủ bảng.
- Việc thêm tài liệu tham khảo không có nghĩa người dùng đã hoàn thành workshop đó; chỉ ghi hoạt động và kết quả theo nội dung người dùng cung cấp.

## Kiểm tra trước khi hoàn tất

- Kiểm tra thứ trong tuần, ngày tháng và số tuần theo mốc 14/09/2026.
- Kiểm tra bản Việt và Anh nhất quán, bảng Markdown đủ cột, front matter hợp lệ.
- Giữ nguyên các chỉnh sửa sẵn có không thuộc yêu cầu. Không sửa `FCAJ-Worklog` khi chỉ dùng làm tài liệu tham khảo.
- Phản hồi ngắn gọn về tuần và file đã cập nhật, cùng giả định phân bổ ngày nếu có.
- Dùng dấu gạch ngang ASCII (-); không dùng dấu gạch dài trong nội dung, nhãn liên kết hoặc ô chưa có dữ liệu.
