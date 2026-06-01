- Mặc dù đã có Spring Security, nhưng tài khoản 'user' (giả sử có, nhưng không phải 
ADMIN) vẫn có thể truy cập được '/admin/orders' sau khi đăng nhập tại vì do cấu hình hiện tại 
chỉ kiểm tra người dùng đã đăng nhập hay chưa chứ không kiểm tra vai trò(role)
- Giải thích nguyên nhân gốc rễ:
  + Hệ thống thiếu quy tắc phân quyền: .requestMatchers("/admin/**").hasRole("ADMIN")
  + Do đó anyRequest().authenticated() đã "bắt" toàn bộ request còn lại và cho phép mọi tài khoản đã đăng nhập truy cập.