TT ENGLISH – MR.TRUONG | BẢN NÂNG CẤP V14 – AUDIO + HÌNH + GIAO BÀI

GÓI NÀY GỒM
- index.html: ứng dụng TT ENGLISH.
- _headers: giữ lại cấu hình header cũ.
- wrangler.jsonc: cấu hình Workers Static Assets để GitHub Builds có thể triển khai tự động đúng Worker `thaytruongtienganh`.
- .assetsignore: tránh công khai các tệp hướng dẫn/cấu hình như nội dung website.
- assets/*.webp và assets/*.svg: 90 tranh minh họa dạng ảnh/vector cho các chủ điểm và từ vựng phổ biến.
- assets/audio/*.mp3: 170 tệp nghe tiếng Anh dùng trực tiếp, không phụ thuộc giọng đọc của trình duyệt.

CÁC SỬA ĐỔI V13 (GIỮ NGUYÊN) + V14
1. Bổ sung nút chuyển nhanh Listening / Reading / Writing / Speaking trong bài kiểm tra trực tuyến. Khi bấm, ứng dụng tự chuyển đến câu đầu tiên của kỹ năng đó và cuộn đến phần câu hỏi.
2. Listening ưu tiên phát MP3 được đóng gói sẵn trong website; nếu thiếu tệp thì thử dịch vụ âm thanh trực tuyến, cuối cùng mới dùng giọng đọc của trình duyệt. Có thông báo trạng thái phát.
3. Bổ sung 90 tranh minh họa WebP/SVG cho các từ và chủ điểm phổ biến như apple, book, pencil, backpack, animals, school, friend, teacher, doctor, family, house, kitchen, computer, sports, transport, food, weather, nature, calendar, colours, celebrations, village, streets, actions, body parts, seasons, school subjects và các hoạt động.
4. Ở câu không có tranh tương ứng, không còn hiển thị biểu tượng sách/loa giả làm tranh minh họa. Các lựa chọn có tranh phù hợp sẽ hiện ảnh ngay trong thẻ đáp án.
5. Giữ lại dữ liệu và các chức năng khác của bản V12.
6. V14 bổ sung màn hình “Giao bài & theo dõi”: chọn đề, chọn lớp, đặt thời điểm mở/hạn nộp, thời lượng; học sinh trong lớp thấy bài giao và có thông tin hạn nộp.
7. Mỗi lượt nộp bài lưu mã lịch giao để giáo viên xem bảng danh sách học sinh, thời điểm nộp và điểm theo từng lịch giao. Lịch giao được lưu cùng dữ liệu localStorage và có trong tệp sao lưu JSON.

CÁCH CẬP NHẬT DỰ ÁN GITHUB ĐANG DÙNG
- Giải nén toàn bộ ZIP.
- Tải lên GitHub cả index.html, _headers và thư mục assets (không chỉ tải index.html).
- Commit changes.
- Nếu dự án Cloudflare đang liên kết GitHub tự động, đợi deployment mới hoàn tất; nếu đang dùng Manual deploy, cần tải toàn bộ thư mục đã giải nén lên đúng quy trình deploy của Worker hiện tại.
- Không xóa dự án cũ. Giữ ZIP V12 để dự phòng.

KIỂM THỬ ĐÃ THỰC HIỆN TRƯỚC KHI ĐÓNG GÓI
- Kiểm tra cú pháp JavaScript bằng Node.js: đạt.
- Kiểm tra dữ liệu Listening: 1.210 câu Listening có 170 cụm từ audio khác nhau; đã đóng gói đủ 170 tệp MP3 tương ứng.
- Kiểm tra đủ 90 tệp ảnh minh họa WebP/SVG và đường dẫn trong thư mục assets; ánh xạ hình cho 236/237 giá trị đáp án có nội dung (giá trị còn lại là lựa chọn tự đánh giá “Em đã nói được”, không phải từ vựng cần tranh).
- Kiểm tra cú pháp và cấu trúc wrangler.jsonc; Worker name khớp `thaytruongtienganh`.

LƯU Ý QUAN TRỌNG
- Âm thanh MP3 trong gói được tạo bằng giọng tổng hợp tiếng Anh en-US ngoại tuyến, không phải bản thu âm giọng người bản ngữ.
- Bộ ảnh hiện bao phủ 53 chủ điểm/từ vựng phổ biến, chưa phải thư viện ảnh chụp đầy đủ cho toàn bộ 60 Unit. Những từ chưa có tranh tương ứng sẽ không bị thay bằng biểu tượng sách; câu đó vẫn giữ phần chữ và đáp án rõ ràng. Cần tiếp tục bổ sung tranh theo từng Unit để đạt độ phủ toàn bộ chương trình.
- Ứng dụng hiện vẫn lưu dữ liệu bằng localStorage trên từng trình duyệt; chưa đồng bộ kết quả/học sinh giữa nhiều thiết bị. Màn hình giao bài V14 hiện cũng là chế độ cục bộ: giáo viên và học sinh phải dùng chung dữ liệu trên cùng trình duyệt/thiết bị thì mới xem được lịch giao và lượt nộp. Chưa có bảng trực tuyến thực sự từ các thiết bị khác; không hiển thị giả trạng thái “đang làm/mất kết nối”.
- Không đưa dữ liệu học sinh thật lên kho GitHub công khai.


LƯU Ý RIÊNG VỀ V14
- V14 là bước nâng cấp giao diện/quy trình giao bài cục bộ, chưa phải bản đồng bộ nhiều thiết bị.
- Để có bảng theo dõi trực tiếp giữa máy giáo viên và điện thoại học sinh, cần triển khai backend Cloudflare Worker + D1, tạo cơ sở dữ liệu và cấu hình binding. Không thể bật tính năng đó chỉ bằng cách sửa HTML.
- Không thay đổi tên Worker, tên miền workers.dev hoặc cấu hình tài khoản Cloudflare trong gói này.
