# Chính sách quyền riêng tư — HUCE Moodle Manager
# Privacy Policy — HUCE Moodle Manager

Cập nhật lần cuối / Last updated: 14/12/2026

Phiên bản / Version: 1.2

---

## Tiếng Việt

HUCE Moodle Manager là tiện ích trình duyệt dành cho giảng viên Trường Đại học Xây dựng Hà Nội, hoạt động trên hệ thống LMS (lms.huce.edu.vn) và e-office (eoffice.huce.edu.vn) của trường.

### Dữ liệu cá nhân mà tiện ích truy cập
Khi giảng viên dùng một tính năng, tiện ích đọc (và khi được yêu cầu thì ghi) dữ liệu của **chính các khóa học mà giảng viên đang có quyền quản lý**, gồm: họ tên, mã sinh viên và email của sinh viên trong lớp, điểm số, bài nộp, bài làm quiz, nhật ký truy cập quiz (kèm địa chỉ IP do LMS ghi lại) và trên e-office: bảng điểm, điểm danh, lịch giảng dạy, đề xuất tạm ngưng / dạy bù, kê khai nghiên cứu khoa học, thông báo của trường (kèm tệp đính kèm) và lịch công tác tuần (có tên cán bộ, giảng viên). Dữ liệu này chỉ được dùng để hiển thị bảng điểm, báo cáo chuẩn đầu ra (CLO), cảnh báo bất thường khi chấm thi, nhập điểm, tra cứu và thực hiện công việc giảng dạy của chính giảng viên.

### Dữ liệu được gửi đi đâu
- **Chỉ giữa trình duyệt của giảng viên và các máy chủ của trường** (lms.huce.edu.vn, eoffice.huce.edu.vn bằng phiên đăng nhập sẵn có của giảng viên; tệp đính kèm thông báo tải từ máy chủ tệp công khai của trường, không gửi cookie).
- **Tác giả tiện ích không có máy chủ nào nhận dữ liệu.** Tiện ích không thu thập, không bán, không chia sẻ dữ liệu cho tác giả hay bên thứ ba, không dùng quảng cáo, công cụ phân tích hay theo dõi.
- Cấu hình chuẩn đầu ra, điểm chấm chi tiết và dấu cấm thi / gian lận / vắng thi do giảng viên nhập được **lưu ngay trong khóa học trên LMS của trường** (trang ẩn với sinh viên).
- Một số dữ liệu riêng của giảng viên (tùy chọn, ghi chú theo tính năng) được lưu thành một tệp trong **Tập tin riêng tư** của chính tài khoản LMS đó.
- Để gợi ý khóa học nên mở, tiện ích ghi lại **các khóa học trên LMS mà giảng viên đã vào** (tên khóa, thời điểm) trên máy và trong tệp nói trên. Không ghi trang web nào khác.

### Dữ liệu lưu trên máy giảng viên
Trạng thái bật/tắt tính năng, tab đang xem, bộ lọc đã chọn và bản nháp tạm được lưu bằng bộ nhớ của trình duyệt (`chrome.storage`, `localStorage`, `sessionStorage`). Để mở nhanh hơn, tiện ích còn lưu bản đệm của dữ liệu đã đọc (danh sách lớp, nhật ký quiz, lịch sử làm bài của sinh viên, thông báo và lịch công tác trên e-office), **tách riêng theo từng tài khoản đăng nhập**; bộ nhớ đệm lớn tự xóa sau tối đa 30 ngày và giới hạn 300 MB. Gỡ tiện ích hoặc xóa dữ liệu trình duyệt sẽ xóa các dữ liệu này. Tiện ích không lưu mật khẩu.

### Tính năng "Kết nối AI" (tùy chọn, tắt mặc định)
Nếu giảng viên tự bật, tiện ích chỉ nói chuyện với một chương trình cầu nối **chạy trên chính máy đó** (địa chỉ 127.0.0.1) để một trợ lý AI mà giảng viên đã tự cài đặt có thể đọc hoặc thay đổi dữ liệu khóa học theo yêu cầu của giảng viên. Tiện ích không gửi dữ liệu đến máy chủ nào của tác giả. Dữ liệu mà trợ lý AI nhận được tuân theo chính sách của nhà cung cấp trợ lý AI mà giảng viên chọn; giảng viên nên cân nhắc trước khi cho phép AI xem thông tin sinh viên. Mức quyền ghi của AI (chỉ gợi ý / hỏi trước / tự làm) do giảng viên đặt.

### Mã chạy trong tiện ích
Toàn bộ mã nằm trong gói cài đặt; tiện ích không tải hay chạy mã từ bên ngoài.

### Câu hỏi và thay đổi chính sách
Câu hỏi về chính sách này: mở một mục (Issue) tại https://github.com/vanminhdev/moodle-super-manager-privacy/issues. Vì tác giả không lưu dữ liệu nào của giảng viên hay sinh viên nên không có dữ liệu để yêu cầu xóa; dữ liệu nằm trong LMS và e-office của trường (liên hệ nhà trường). Nếu chính sách thay đổi, nội dung mới sẽ được đăng tại địa chỉ này kèm ngày cập nhật.

---

## English

HUCE Moodle Manager is a browser extension for instructors of Hanoi University of Civil Engineering. It works only on the university's LMS (lms.huce.edu.vn) and e-office (eoffice.huce.edu.vn).

### Personal information the extension accesses
When an instructor uses a feature, the extension reads (and, when asked, writes) data of **the courses the instructor is already authorised to manage**: students' names, student IDs and email addresses, grades, submissions, quiz attempts, quiz access logs (including IP addresses recorded by the LMS); and on e-office: grade tables, attendance, teaching schedules, class suspension / make-up requests, research workload declarations, university notices (with attachments) and the weekly work calendar (which names staff). This data is used only to display grade tables and learning-outcome (CLO) reports, to highlight anomalies when grading, to enter grades, and to look up and carry out the instructor's own teaching work.

### Where data goes
- **Only between the instructor's browser and the university's servers**: lms.huce.edu.vn and eoffice.huce.edu.vn with the instructor's existing login session; notice attachments are downloaded from the university's public file server without cookies.
- **The extension's author operates no server that receives data.** The extension does not collect, sell or share data with the author or any third party, and uses no advertising, analytics or tracking.
- CLO configuration, detailed marks and exam-ban / cheating / absence flags entered by the instructor are **stored inside the course on the university's LMS** (in a page hidden from students).
- Some of the instructor's own data (preferences and per-feature notes) is stored as one file in the **private files** area of that LMS account.
- To suggest which course to open, the extension records **the LMS courses the instructor has visited** (course name and time) on the device and in that file. No other web pages are recorded.

### Data stored on the instructor's device
Feature switches, the selected tab, filters and temporary drafts are kept in browser storage (`chrome.storage`, `localStorage`, `sessionStorage`). To load faster, the extension also caches data it has read (class lists, quiz logs, student attempt history, e-office notices and work calendar), **kept separate for each signed-in account**; the large cache expires after at most 30 days and is limited to 300 MB. Uninstalling the extension or clearing browser data removes it. The extension does not store passwords.

### "AI connection" feature (optional, off by default)
If the instructor turns it on, the extension talks only to a bridge program **running on the same computer** (127.0.0.1), so that an AI assistant the instructor has installed can read or change course data at the instructor's request. The extension sends nothing to any server of the author. Whatever the AI assistant receives is governed by the policy of the AI provider the instructor chose; instructors should consider this before letting an AI see student information. The AI's write permission level (suggest only / ask first / act) is set by the instructor.

### Code
All code ships inside the package; the extension does not download or run remote code.

### Questions and policy changes
Questions about this policy: open an Issue at https://github.com/vanminhdev/moodle-super-manager-privacy/issues. Because the author stores no data about instructors or students, there is no data held by the author to delete; data lives in the university's LMS and e-office (contact the university). If this policy changes, the new version will be posted at this address with the update date.
