## NAT là gì?
NAT là kỹ thuật cho phép các máy trong mạng private (ip riêng) gửi request ra ngoài mà không cần đến ip public. NAT sẽ dịch địa chỉ ip trước khi ra ngoài, lưu lại trong mapping để khi có phản hồi về thì sẽ foward đúng máy gốc.

Nó là kiểu dịch vụ đứng giữa servvice của bạn và internet.
![[Pasted image 20261215085809.png]]

## Phân loại NAT

a) SNAT ( source NAT)
+ Thay đổi địa chỉ ip packed trước khi được gửi ra ngoài
+ Dùng trong tình huống: service backed gửi request ra ngoài internet
b) DNAT ( Destination NAT)
+ Thay đổi địa chỉ ip đích khi packed được nhận
+ Dùng khi muốn forward request từ internet vào service nội bộ

*** Trong Cloud thì SNAT được dùng nhiều hơn DNAT


