# MISA Solution Hub — prototype V1
Nguyên mẫu học thuật Canvas V2, không phải trang chính thức của MISA.

## Chạy
Mở index.html bằng máy chủ tĩnh (ví dụ Python http.server). Ba khu vực #home, #customer, #sales. Không cần build. Cloudflare Pages: kết nối repo, production branch main, framework None, build command trống, output directory solution-hub (giữ root repository). Có thể triển khai một project Pages riêng để không thay dashboard cũ.

## Dữ liệu và bảo mật
Hồ sơ DEMO được dựng từ các nhóm tổng hợp của cohorts.json, không lưu mã KH gốc, tên DN, nhân viên hay giao dịch cá nhân. 1.480 hồ sơ, 937 có A, 430 chỉ A. Lịch sử mua không phải quyền sử dụng hiện hành. Các báo giá dùng giá nghiên cứu, không phải giá niêm yết hiện tại. API hub_quote dùng publishable key (nếu khả dụng), fallback tính cục bộ. Bản V1 lưu yêu cầu, phản hồi, bài đăng trong localStorage cùng trình duyệt; chưa cấp tài khoản Supabase Auth, chưa đồng bộ đa thiết bị hoặc kết nối CRM thật. Không nhập dữ liệu cá nhân thật. Tích hợp MISA, Zalo OA và webinar chỉ mô phỏng. Không có AI sinh tạo.
## Kiểm thử giá
Supabase đã đối chiếu 14 trường hợp; frontend áp dụng cùng quy tắc. A 4.550.000, B 1.050.000 + phí 1.000.000, C 2.400.000, D 1.045.000, E 590.000 + phí 1.000.000; ưu đãi 5%/8% chỉ B,C,D mua mới có thu phí riêng.
