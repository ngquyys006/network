# 15 Đề Bài Thực Hành Thiết Kế Mạng

**Phạm vi:** Chỉ tập trung vào thiết kế mạng và khả năng kết nối, định tuyến, dự phòng. Chưa triển khai các giải pháp bảo mật.

## Giai đoạn 1 — Thiết kế mạng LAN

### Bài 1. Mạng văn phòng nhỏ
Một văn phòng có 15 nhân viên và 1 máy in mạng. Hãy thiết kế mạng LAN để tất cả thiết bị có thể kết nối và truy cập Internet.

### Bài 2. Chia mạng theo phòng ban
Một công ty có 3 phòng ban: Kế toán (10 máy), Nhân sự (8 máy), Kỹ thuật (20 máy). Hãy thiết kế các VLAN và kế hoạch địa chỉ IP cho từng phòng ban.

### Bài 3. Kết nối nhiều Switch
Một văn phòng có 3 tầng, mỗi tầng sử dụng một Switch. Hãy thiết kế cách kết nối các Switch và phân bổ thiết bị đầu cuối.

### Bài 4. Định tuyến giữa các VLAN
Một công ty có 3 VLAN tương ứng với 3 phòng ban. Hãy thiết kế và cấu hình để các VLAN có thể liên lạc với nhau thông qua Router hoặc Layer 3 Switch.

## Giai đoạn 2 — Thiết kế định tuyến

### Bài 5. Kết nối nhiều mạng bằng Static Route
Một doanh nghiệp có 3 mạng LAN ở 3 khu vực, kết nối với nhau qua 2 Router. Hãy thiết kế địa chỉ IP và cấu hình định tuyến tĩnh để các mạng liên lạc được.

### Bài 6. Định tuyến động OSPF
Một hệ thống gồm 4 Router kết nối thành nhiều nhánh, mỗi Router phục vụ một mạng LAN. Hãy thiết kế và cấu hình OSPF để các mạng LAN liên lạc được.

### Bài 7. Kết nối trụ sở và chi nhánh
Một công ty có 1 trụ sở chính và 3 chi nhánh. Hãy thiết kế mô hình kết nối WAN, phân bổ địa chỉ IP và lựa chọn phương án định tuyến phù hợp.

### Bài 8. Kết nối hai ISP bằng BGP
Một doanh nghiệp sử dụng 2 nhà mạng Internet. Hãy thiết kế kết nối với cả hai ISP và cấu hình BGP để trao đổi định tuyến.

## Giai đoạn 3 — Thiết kế dự phòng

### Bài 9. Dự phòng Gateway
Một mạng LAN có 2 Router cùng cung cấp Gateway cho các máy tính. Hãy thiết kế và cấu hình HSRP hoặc VRRP để duy trì kết nối khi một Router gặp sự cố.

### Bài 10. Dự phòng đường kết nối Switch
Hai Switch được kết nối bằng nhiều đường cáp dự phòng. Hãy thiết kế và cấu hình STP/RSTP để tránh vòng lặp Layer 2 và duy trì kết nối khi một đường truyền bị lỗi.

### Bài 11. Dự phòng đường Internet
Một doanh nghiệp có 2 Router và 2 đường truyền Internet từ hai ISP. Hãy thiết kế định tuyến dự phòng để hệ thống tiếp tục truy cập Internet khi một đường truyền gặp sự cố.

### Bài 12. Mạng nhiều tòa nhà
Một công ty có 3 tòa nhà, mỗi tòa nhà có nhiều tầng và nhiều phòng ban. Hãy thiết kế mô hình Core–Distribution–Access, kết nối giữa các tòa nhà và phương án dự phòng phù hợp.

## Giai đoạn 4 — Thiết kế mạng quy mô lớn

### Bài 13. Mạng Campus
Một trường đại học có 3 khu vực: hành chính, giảng đường và phòng máy. Hãy thiết kế mạng Campus, phân chia VLAN, quy hoạch IP và kết nối giữa các khu vực.

### Bài 14. Mạng Data Center
Một doanh nghiệp có hệ thống máy chủ gồm Web, Application, Database và lưu trữ. Hãy thiết kế kiến trúc mạng Data Center và phương án kết nối dự phòng giữa các thiết bị mạng.

### Bài 15. Mạng doanh nghiệp nhiều chi nhánh
Một doanh nghiệp có 1 trụ sở chính, 5 chi nhánh và 2 ISP tại trụ sở. Hãy thiết kế tổng thể mạng WAN, kế hoạch địa chỉ IP, định tuyến và dự phòng kết nối.

---

## Yêu cầu chung cho mỗi bài

1. Vẽ sơ đồ topology.
2. Lập bảng địa chỉ IP, subnet mask, gateway và VLAN (nếu có).
3. Chọn thiết bị và xác định cách kết nối.
4. Xác định phương án switching, routing và dự phòng theo yêu cầu bài.
5. Cấu hình mô hình trên Cisco Packet Tracer.
6. Kiểm tra kết nối và ghi lại kết quả.

**Tiêu chí hoàn thành:** Mô hình hoạt động đúng yêu cầu; các mạng cần liên lạc có thể liên lạc; cơ chế dự phòng hoạt động khi xảy ra lỗi; có sơ đồ và bảng địa chỉ IP rõ ràng.
