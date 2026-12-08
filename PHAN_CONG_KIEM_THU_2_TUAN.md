# Phân công bài tập lớn môn Kiểm thử phần mềm
**Đề tài:** Kiểm thử website Happy Online Bookstore  
**Thời gian:** 2 tuần, mỗi tuần 5 ngày làm việc. Ngày 1 là ngày nhóm bắt đầu. Thay TV1–TV4 bằng họ tên khi đưa bảng vào báo cáo.

## 1. Phạm vi và người chịu trách nhiệm

| Thành viên | Chức năng tự thiết kế và thực thi | Phần báo cáo chịu trách nhiệm đến khi nộp | Phụ lục phụ trách |
|---|---|---|---|
| TV1 | 4.3.1 đăng ký, 4.3.2 đăng nhập và đăng xuất | Chương 1 (1.1–1.5), 2.1–2.2, toàn bộ Test Plan 3.3.1–3.3.9, 5.1 và 5.6. Ghép bản nộp, viết lời cảm ơn, lời mở đầu, bảng phân công và kết luận. | B – Test Plan, G – liên kết mã nguồn và tài liệu |
| TV2 | 4.3.3 tìm kiếm và lọc, 4.3.4 chi tiết sách, 4.3.8 quản lý sách | 2.3–2.4, tổng quan và sơ đồ Use Case 3.1, đặc tả SRS 3.2, tổng hợp dữ liệu 4.4, đánh giá độ bao phủ 5.4. Lập danh mục hình. | A – SRS, E – ma trận truy vết |
| TV3 | 4.3.5 giỏ hàng, 4.3.6 đặt hàng, 4.3.7 lịch sử đơn hàng | 2.6, tổng hợp tình huống 4.1, kỹ thuật thiết kế 4.2, bộ ca 4.3 và nhật ký chạy 4.5, thống kê ca 5.2 và hạn chế 5.7. Lập danh mục bảng. | C – bộ Test Case, F – minh chứng |
| TV4 | 4.3.9 quản lý đơn hàng, 4.3.10 phân quyền. Phụ trách kiểm thử phi chức năng. | 2.5 và 2.7, báo cáo lỗi 4.6, kiểm thử phi chức năng 4.7, tổng hợp kiểm thử lại và hồi quy 4.8, phân tích lỗi 5.3, đánh giá chất lượng 5.5 và hướng phát triển 5.8. | D – danh sách Bug Report |

Mỗi người viết các mục 4.1–4.5 tương ứng với chức năng mình nhận và cung cấp số liệu, ảnh, nguồn tham khảo cho người tổng hợp. TV1 chuẩn hóa tài liệu tham khảo và danh mục từ viết tắt. Khi ghép báo cáo, dùng **4.6.1–4.6.4** cho quy trình quản lý lỗi, mức độ nghiêm trọng và ưu tiên, danh sách lỗi và minh chứng. Mục lục gốc đánh số các mục con này trùng với phần 4.7.

## 2. Lịch làm việc trong 10 ngày

| Ngày | TV1 – Tài khoản và kế hoạch | TV2 – Danh mục và yêu cầu | TV3 – Mua hàng và kết quả chạy | TV4 – Quản trị đơn và chất lượng |
|---|---|---|---|---|
| **1** | Ghi phiên bản mã nguồn, Node.js, trình duyệt và cách chạy local. Tạo mẫu Test Plan và phác thảo Chương 1. | Đi qua trang tìm kiếm, chi tiết và quản lý sách. Lập danh sách chức năng, vai trò và mã yêu cầu. | Vẽ luồng từ thêm sách đến xem lịch sử. Tạo mẫu Test Case và thư mục minh chứng dùng chung. | Liệt kê tác vụ của khách chưa đăng nhập, khách hàng và admin. Tạo mẫu phiếu lỗi và tiêu chí phân loại. |
| **2** | Viết 2.1–2.2, chốt mục tiêu, phạm vi, rủi ro, tiêu chí bắt đầu/kết thúc trong 3.3. | Vẽ Use Case 3.1.3, soạn SRS gồm yêu cầu chức năng, phi chức năng và quy tắc nghiệp vụ. Gửi từng người duyệt phần liên quan. | Tính trước tổng tiền cho giỏ mẫu. Đề xuất quy tắc về số lượng, tạo đơn, hủy đơn để TV2 đưa vào SRS. | Lập bảng quyền theo vai trò và bảng trạng thái đơn. Chốt với TV3 các trạng thái dùng để kiểm tra hủy đơn. |
| **3** | Soạn ca đăng ký, đăng nhập, đăng xuất. Chuẩn bị email mới, email trùng và tài khoản thử. | Viết 2.3–2.4. Soạn ca tìm kiếm, lọc, xem chi tiết. Chọn hai sách khác thể loại, ghi mã, tên và giá. | Viết 2.6 với ví dụ phân vùng, giá trị biên, bảng quyết định và đoán lỗi. Soạn ca thêm, đổi số lượng, xóa sách. | Viết 2.5 và 2.7. Soạn ca xem đơn, cập nhật trạng thái và kiểm tra quyền theo vai trò. |
| **4** | Hoàn thiện Chương 1, 3.3 và phụ lục B. Duyệt ca của TV3, chú ý điều kiện đăng nhập và dữ liệu trước/sau. | Soạn ca thêm, sửa, xóa sách thử. Tạo ma trận yêu cầu → ca và duyệt ca quản trị của TV4. | Soạn ca checkout, lịch sử và hủy đơn. Duyệt ca TV1, bổ sung cách kiểm tra phiên sau đăng xuất. | Duyệt ca TV2. Chốt cách đo thời gian phản hồi và kiểm tra giao diện di động, ghi tiêu chí trước khi chạy. |
| **5** | Chạy thử đăng nhập trên bản local. Chốt phiên bản, phạm vi và các ca đang bị chặn. | Chốt phụ lục A và bảng dữ liệu 4.4, gửi mã sách mẫu cho TV3. | Ghép 4.1–4.3 và phụ lục C. Chạy thử một lượt mua để kiểm tra dữ liệu và hướng dẫn tái lập. | Kiểm tra tài khoản admin thử và công cụ ghi minh chứng. Duyệt mẫu phiếu lỗi bằng một tình huống minh họa. |
| **6** | Chạy toàn bộ ca tài khoản. Ghi trạng thái, kết quả thực tế và bằng chứng cho từng ca. | Chạy ca tìm kiếm, lọc và chi tiết. Đối chiếu giao diện với dữ liệu sản phẩm. | Chạy ca giỏ hàng và checkout. Lưu mã đơn, tổng tiền, ảnh giỏ trước/sau và gửi mã đơn cho TV4. | Chạy bảng quyền và ca danh sách đơn trên dữ liệu thử. Ghi kết quả theo từng vai trò. |
| **7** | Kiểm tra lại lỗi tài khoản có thể tái lập. Đối chiếu số ca đã chạy với kế hoạch. | Chạy ca quản lý sách trên bản dữ liệu riêng. Kiểm tra kết quả thay đổi ở trang chi tiết. | Chạy ca lịch sử và hủy đơn. Đối chiếu trạng thái với TV4 trên cùng mã đơn. | Chạy cập nhật trạng thái đơn và kiểm thử phi chức năng. Tổng hợp lỗi trùng, gán mức độ và ưu tiên. |
| **8** | Chạy hồi quy đăng nhập → đăng xuất. Ghi phiên bản đã kiểm tra và soạn 5.1, 5.6. | Chạy hồi quy sửa sách → xem chi tiết → tìm kiếm. Cập nhật các yêu cầu thiếu ca hoặc thiếu kết quả. | Chạy hồi quy giỏ → đặt hàng → lịch sử. Chạy lại ca lỗi nếu có bản sửa, cập nhật minh chứng. | Điều phối kiểm thử lại theo bản sửa thực tế. Chạy hồi quy quyền admin và lập bảng 4.8 gồm lỗi, phiên bản, kết quả. |
| **9** | Ghép các chương, viết phần đầu và kết luận. Đối chiếu số liệu 5.1 với TV3, TV4. | Hoàn thành 5.4, phụ lục A/E, danh mục hình. Liệt kê yêu cầu chưa kiểm tra và lý do. | Hoàn thành 4.5, 5.2, 5.7, phụ lục C/F và danh mục bảng. Kiểm tra liên kết từ ca đến ảnh. | Hoàn thành 4.6–4.8, 5.3, 5.5, 5.8 và phụ lục D. Đối chiếu từng nhận xét với kết quả thực tế. |
| **10** | Chốt bản nộp, cập nhật mục lục, từ viết tắt, tài liệu tham khảo và phụ lục G. | Soát tên chức năng, số hình và mã yêu cầu trong bản cuối. | Soát số ca theo trạng thái, mở thử minh chứng và kiểm tra tổng tiền của đơn minh họa. | Soát số lỗi duy nhất, trạng thái xử lý và minh chứng. Cùng TV1 xác nhận các lỗi còn mở trong kết luận. |

## 3. Ca trọng tâm để bắt đầu thiết kế

| Chủ trì | Tình huống cần kiểm tra trong project |
|---|---|
| TV1 | Từ `registration.html` thử email mới, email trùng, trường bắt buộc bỏ trống. Từ `login.html` thử đúng/sai mật khẩu, truy cập `/home` trước đăng nhập và sau đăng xuất. Ghi rõ ca đăng nhập Google bị chặn nếu môi trường chỉ có khóa tạm. |
| TV2 | Từ `search.js` và `searchResult.html` thử từ khóa khớp một phần, không có kết quả và lọc theo thể loại. Đối chiếu tên, giá ở `BookDetail.html` với `/api/product/:id`. Tạo một sách thử, sửa giá, kiểm tra ở trang khách rồi xóa đúng sách vừa tạo. |
| TV3 | Thêm cùng sách hai lần, đổi số lượng ở các mốc 0, 1, 2 rồi xóa dòng cuối. Kiểm tra cả sau tải lại trang. Đặt hàng với giỏ rỗng và giỏ hai sách, đối chiếu tổng bằng tổng của giá nhân số lượng, mã đơn, trạng thái đầu và lịch sử. Với thao tác lỗi, xem Network ở `cart.html` và `checkout.html`, đặc biệt các lời gọi `/api/cart/set`, `/api/cart/remove`, `/api/check-login`. |
| TV4 | Trên `manageOrderAdmin.html`, tìm đơn TV3 vừa tạo, đổi trạng thái và đối chiếu ở `manageOrderCustomer.html`. Kiểm tra quyền xem danh sách quản trị theo ba vai trò. Ở mục 4.7, dùng DevTools đo 5 lần tải danh sách sản phẩm trên cùng môi trường, ghi từng lần và trung vị. Kiểm tra nút đặt hàng và khả năng đọc tổng tiền ở khung nhìn 375 px và 1280 px. |

## 4. Mốc bàn giao và cách chốt số liệu

- **Cuối ngày 2:** TV2 phát hành bản SRS nháp, đánh dấu quy tắc cần nhóm thống nhất. TV1 ghi phạm vi đã duyệt vào Test Plan, gồm 10 nhóm chức năng ở 4.3 và các phép kiểm tra phi chức năng ở 4.7.
- **Cuối tuần 1:** Mỗi ca có mã yêu cầu, người chạy, điều kiện đầu, dữ liệu, bước làm và kết quả mong đợi. Mỗi chức năng có ít nhất một ca thành công và một ca lỗi hoặc ngoại lệ phù hợp. Mỗi người dùng bản sao riêng của `users.json` và `database.json` khi chạy ca thay đổi dữ liệu. Riêng TV3 và TV4 thống nhất một bản chạy chung cho ca liên thông đơn hàng.
- **Cuối ngày 7:** Mỗi ca đã chạy có kết quả thực tế, trạng thái và liên kết minh chứng. TV4 lập phiếu cho lỗi tái lập được, gồm mã ca liên quan, bước tái hiện, mong đợi, thực tế, mức độ, ưu tiên và ảnh. Dùng cùng mã lỗi khi nhiều ca gặp cùng vấn đề.
- **Cuối tuần 2:** TV3 đối chiếu tổng ca bằng số đạt + thất bại + bị chặn + chưa chạy. TV2 tính độ bao phủ thực thi bằng số yêu cầu có ít nhất một ca đã chạy chia tổng yêu cầu trong phạm vi. TV4 chỉ đóng lỗi khi ca kiểm thử lại đạt trên bản sửa. TV1 ghi rõ ca bị chặn, lỗi còn mở và giới hạn của phép đo local trước khi chốt báo cáo và phụ lục A–G.
