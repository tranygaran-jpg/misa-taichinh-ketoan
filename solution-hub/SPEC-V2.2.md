# MISA Solution Hub V2.2 — bản đặc tả cuối
## Phạm vi
Ba trang độc lập: index.html, customer.html, sales.html. Trang giới thiệu truyền thông giá trị; Customer Portal tự phục vụ, tư vấn, liên thông, đồng sáng tạo, cộng đồng; Sales Workspace phân tích và xử lý yêu cầu. Không thêm trang Canvas/nguồn lực.
## UI/UX
Giữ logo MISA và 5 biểu tượng sản phẩm hiện có; font Be Vietnam Pro; bố cục rộng, nền sáng, icon, chuyển động truyền dữ liệu, biểu đồ và tương tác. Popup hướng dẫn lần đầu theo từng vai trò, mở lại từ nút Hướng dẫn. Bỏ tham chiếu chương/mục/bảng trong UI. Một thông báo gọn về môi trường trải nghiệm độc lập, không phải website MISA chính thức.
## Mã khách hàng
KH-0001…KH-1480 là định danh trải nghiệm. Chuyển đổi DEMO-xxxx trong dữ liệu frontend cũ và cloud khi đọc; không thay đổi mã gốc trong bảng CRM Supabase để giữ tương thích.
## Customer Portal & co-creation
Hồ sơ, xác nhận quyền sử dụng và nhu cầu, tùy chỉnh sản phẩm, giá trực tiếp; so sánh cấu hình đang chọn với phương án theo nhu cầu/ngân sách. Gửi yêu cầu, chuyên viên điều chỉnh, khách hàng phản hồi bằng phiên bản mới, tiếp tục tư vấn, thống nhất. Lịch sử phiên bản và giá từng cấu hình được hiển thị cả hai vai trò. Không tạo giao dịch thật.
## Advisor
Nhận diện nhu cầu theo từ khóa, giải thích theo hồ sơ, chọn tổ hợp theo ngân sách; thẻ kết quả trực quan và chuyển cấu hình sang thiết kế. AI nâng cao qua Pages Function nếu có Workers AI binding AI, AI_ENABLED=true và phiên đăng nhập hợp lệ. Không tuyên bố AI sinh tạo đã hoạt động khi chưa có kết quả từ API. Giá do hàm xác định, không do mô hình tự tạo.
## Integration
Bốn tình huống: meInvoice lấy hóa đơn về AMIS và lập chứng từ sau kiểm tra; eSign xác thực ký từ xa và nhận kết quả; mTax chuẩn bị tờ khai, ký gửi và trạng thái tiếp nhận; BankHub nhận giao dịch, đối chiếu và xác nhận. Hiển thị trường dữ liệu, giá trị, nỗi đau giảm, trạng thái mô phỏng và CTA đưa sản phẩm vào cấu hình. Không gọi API nghiệp vụ thực, không đảm bảo tự động hoàn toàn. Căn cứ hướng dẫn MISA HelpAct trong từng tình huống.
## Sales Workspace
Dashboard giữ 937/430/54,11%/1,75 và baseline doanh số. Chọn biểu đồ/heatmap để lọc Customer 360. Hộp thư có tình huống mẫu, lịch sử tương tác, cấu hình giá, phiên bản đồng sáng tạo. Không coi khoảng trống sản phẩm là nhu cầu xác nhận. Không coi yêu cầu tư vấn là doanh thu.
## Giá
Giữ hàm calc và hub_quote: A 4.550.000; B 1.050.000 + phí 1.000.000; C 2.400.000; D 1.045.000; E 590.000 + phí 1.000.000. Chỉ B/C/D mua mới có thu phí riêng được giảm 5% (1 SP) hoặc 8% (>=2 SP). Không giảm A/E/phí khởi tạo; không tính lại sản phẩm đã xác nhận quyền sử dụng. 14 ca kiểm thử.
## Lưu trữ
Cùng origin: localStorage giữa ba trang, Supabase hub_demo_items theo tài khoản đã đăng nhập (RLS). Chức năng tải dữ liệu cloud thủ công; không phải phân quyền MISA thật. Không nhập thông tin thật. Tính năng AI và đồng bộ đa thiết bị cần kiểm thử đầu cuối trên Cloudflare.

### Tình huống dữ liệu tương tác
Cho phép thay đổi giá trị hóa đơn, trạng thái xác thực ký, kỳ khai thuế, và chênh lệch ngân hàng. Hiển thị nguồn/tiếp nhận theo từng bước và không xác nhận ký/đối chiếu khi chưa đủ điều kiện. Dữ liệu nghiệp vụ độc lập với báo giá.
