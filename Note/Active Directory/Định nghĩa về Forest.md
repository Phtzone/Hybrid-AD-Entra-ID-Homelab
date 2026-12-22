Trong AD DS thì **Forest** là cấp độ tổ chức cao nhất trong tổ chức logic của Active Directory, một Forest tập hợp nhiều Domain Tree hoặc Domain liên kết với nhhau

![[Pasted image 20261222204520.png]]

Đặc điểm:
+ Dùng chung Schema: Cùng chia sẻ về toàn bộ quy ươc về đối tượng ( User, Group, computer,...)
+ Dùng chung configuration: Thông tin về cấu hình mạng, vị trí địa lý ( Sites)r
+ Global catalog: Cho phép người dùng hoặc ứng dụng kìm kiếm có thể tìm kiếm dễ dàng các đối tượng bất kỳ nào nằm trong Forest
+ Quan hệ tin cậy tự động (Two-way Trust): tất cả domain trong một Forest mặc định tin cậy lẫn nhau theo 2 chiều và có tính bắc cầu. Điều này giúp người dùng domain này có thể truy cập tài nguyên ở domain khác ( nếu được cấp quyền)
+ Security Boundary: Forest là ranh giới bảo mật cao nhất trong Active Directory. Theo mặc định, tài nguyên và quyền quản trị bị cô lập giữa các Forest khác nhau, trừ khi Admin chủ động liên kết tin cậy giữa chúng.
