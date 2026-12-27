# 15 Đề Bài Thực Hành Thiết Kế Mạng

**Phạm vi:** Chỉ tập trung vào thiết kế mạng và khả năng kết nối, định tuyến, dự phòng. Chưa triển khai các giải pháp bảo mật.

## Giai đoạn 1 — Thiết kế mạng LAN & Switching cơ bản

### Bài 1. Mạng văn phòng nhỏ
* **Số lượng thiết bị:** 1 Router (R1), 1 Switch 24-port (SW1), 15 PC nhân viên, 1 Printer mạng, 1 Cloud/ISP đại diện Internet.
* **Phân bổ:** Tất cả 15 PC và 1 Printer kết nối trực tiếp vào SW1; SW1 nối lên R1 để đi ra ISP.
* **Yêu cầu:** Thiết kế mạng LAN đơn, cấu hình địa chỉ IP tĩnh hoặc DHCP, NAT Overload (PAT) và Default Route ra ISP để tất cả 16 thiết bị nội bộ kết nối được với nhau và truy cập Internet.

### Bài 2. Chia mạng theo phòng ban
* **Số lượng thiết bị:** 1 Router (R1), 1 Switch 24-port hoặc 2 Switch 24-port (SW1, SW2), tổng cộng 38 PC.
* **Phân bổ thiết bị:**
  * Phòng Kế toán (VLAN 10): 10 PC.
  * Phòng Nhân sự (VLAN 20): 8 PC.
  * Phòng Kỹ thuật (VLAN 30): 20 PC.
* **Yêu cầu:** Thiết kế 3 VLAN tương ứng, quy hoạch dải IP (VLSM hoặc `/24` riêng cho từng VLAN) và cấu hình cổng Access/Trunk phù hợp.

### Bài 3. Kết nối nhiều Switch
* **Số lượng thiết bị:** 1 Router (R1), 3 Access Switch (SW-T1, SW-T2, SW-T3), 18 PC và 3 Printer.
* **Phân bổ theo tầng:**
  * Tầng 1 (SW-T1): 6 PC + 1 Printer.
  * Tầng 2 (SW-T2): 6 PC + 1 Printer.
  * Tầng 3 (SW-T3): 6 PC + 1 Printer.
* **Yêu cầu:** Thiết kế cách nối tầng giữa 3 Switch (dạng Daisy-chain hoặc Star về SW trung tâm), đặt link Trunk giữa các Switch và kết nối lên R1.

### Bài 4. Định tuyến giữa các VLAN
* **Số lượng thiết bị:** 1 Router (R1) **hoặc** 1 Layer 3 Switch (CoreSW1), 3 Access Switch (SW1, SW2, SW3), 15 PC.
* **Phân bổ theo phòng ban:**
  * VLAN 10 (Kế toán - gắn vào SW1): 5 PC.
  * VLAN 20 (Nhân sự - gắn vào SW2): 5 PC.
  * VLAN 30 (Kỹ thuật - gắn vào SW3): 5 PC.
* **Yêu cầu:** Cấu hình **Router-on-a-Stick** (nếu dùng R1) hoặc **SVI + `ip routing`** (nếu dùng CoreSW1) để cả 3 VLAN ping thông nhau.

## Giai đoạn 2 — Thiết kế định tuyến cơ bản

### Bài 5. Kết nối nhiều mạng bằng Static Route
* **Số lượng thiết bị:** 2 Router (R1, R2), 3 Switch (SW1, SW2, SW3), 12 PC.
* **Phân bổ theo Router:**
  * **R1** quản lý 2 mạng LAN: LAN-A (SW1, 4 PC) và LAN-B (SW2, 4 PC).
  * **R2** quản lý 1 mạng LAN: LAN-C (SW3, 4 PC).
  * Liên kết point-to-point giữa R1 và R2 (mạng `/30`).
* **Yêu cầu:** Lập bảng IP và cấu hình **Static Route** trên R1 và R2 để cả 12 PC thuộc 3 LAN đều liên lạc được với nhau.

### Bài 6. Định tuyến động OSPF
* **Số lượng thiết bị:** 4 Router (R1, R2, R3, R4), 4 Switch (SW1–SW4), 12 PC.
* **Phân bổ theo Router:**
  * R1 — LAN 1 (SW1, 3 PC).
  * R2 — LAN 2 (SW2, 3 PC).
  * R3 — LAN 3 (SW3, 3 PC).
  * R4 — LAN 4 (SW4, 3 PC).
  * Các Router nối với nhau thành nhiều nhánh (ví dụ: R1–R2, R2–R3, R2–R4, R3–R4 bằng các subnet `/30`).
* **Yêu cầu:** Quy hoạch IP, cấu hình **OSPF (single-area Area 0)** trên cả 4 Router và kiểm tra bảng định tuyến, `traceroute` khi các LAN giao tiếp với nhau.

### Bài 7. Kết nối trụ sở và chi nhánh
* **Số lượng thiết bị:** 4 Router (R-HQ, R-CN1, R-CN2, R-CN3), 4 Switch (SW-HQ, SW-CN1, SW-CN2, SW-CN3), 18 PC + 2 Server.
* **Phân bổ:**
  * **Trụ sở chính (R-HQ):** SW-HQ gồm 6 PC + 2 Server nội bộ (Web/File).
  * **Chi nhánh 1 (R-CN1):** SW-CN1 gồm 4 PC.
  * **Chi nhánh 2 (R-CN2):** SW-CN2 gồm 4 PC.
  * **Chi nhánh 3 (R-CN3):** SW-CN3 gồm 4 PC.
* **Yêu cầu:** Thiết kế mô hình WAN (Hub-and-Spoke từ R-HQ đến 3 chi nhánh), phân bổ IP bằng VLSM, cấu hình DHCP (nếu cần) và chọn phương án định tuyến (Static Route hoặc OSPF) để cả 3 chi nhánh truy cập được Server ở HQ và liên lạc qua lại.

## Giai đoạn 3 — Thiết kế dự phòng (Redundancy)

### Bài 8. Dự phòng đường kết nối Switch (STP/RSTP & EtherChannel)
* **Số lượng thiết bị:** 2 Switch (SW1, SW2), 6 PC (3 PC cắm vào SW1, 3 PC cắm vào SW2).
* **Kết nối dự phòng:** Nối SW1 và SW2 bằng **2 hoặc 3 đường cáp song song** (ví dụ: `Fa0/23`, `Fa0/24`, `Gig0/1`).
* **Yêu cầu:** Cấu hình **STP/RSTP** (chỉ định SW1 làm Root Bridge) để quan sát cổng bị chặn chống loop, sau đó rút/shutdown đường cáp chính để kiểm tra failover. Có thể mở rộng gộp 2 cổng thành **EtherChannel (LACP/PAgP)** để tăng băng thông.

### Bài 9. Dự phòng Gateway (HSRP/VRRP)
* **Số lượng thiết bị:** 2 Router (R1, R2), 1 Switch (SW1), 4 PC, 1 Router/ISP đích (R-Out, gắn 1 Server giả lập Internet).
* **Phân bổ:**
  * R1 và R2 cùng nối xuống SW1 (chung 1 subnet LAN cho 4 PC) và cùng nối lên R-Out.
* **Yêu cầu:** Cấu hình **HSRP** (hoặc VRRP) trên R1 (Active) và R2 (Standby) với Virtual IP làm Gateway cho 4 PC. Thử tắt cổng/tắt nguồn R1 và kiểm tra khả năng duy trì kết nối tới R-Out.

### Bài 10. Dự phòng đường Internet (Dual-ISP cơ bản)
* **Số lượng thiết bị:** 2 Router doanh nghiệp (R1, R2), 2 Router ISP (ISP1, ISP2), 1 Core/Access Switch (SW1), 6 PC, 1 Server giả lập Internet (gắn sau cả ISP1 và ISP2).
* **Phân bổ:**
  * R1 nối ISP1 và nối xuống SW1.
  * R2 nối ISP2 và nối xuống SW1.
  * R1 và R2 nối trực tiếp với nhau để chuyển tiếp lưu lượng khi một nhánh lỗi.
* **Yêu cầu:** Cấu hình định tuyến dự phòng (**Floating Static Route** kết hợp **IP SLA/Track** hoặc OSPF Default-Originate) để 6 PC vẫn truy cập được Server Internet khi một đường ISP bị đứt.

### Bài 11. Kết nối hai ISP bằng BGP
* **Số lượng thiết bị:** 1 Router doanh nghiệp (R-Edge), 2 Router ISP (ISP1, ISP2), 1 Router/Server giả lập đích Internet (Internet-Server), 1 Switch (SW-LAN), 4 PC.
* **Phân bổ:**
  * **R-Edge:** Nối xuống SW-LAN (4 PC) và nối lên ISP1 (link `/30`) + ISP2 (link `/30`).
  * **ISP1 & ISP2:** Đều có đường kết nối tới Internet-Server.
* **Yêu cầu:** Quy hoạch ASN giả lập (ví dụ: Doanh nghiệp AS 65001, ISP1 AS 65100, ISP2 AS 65200), cấu hình **eBGP** để trao đổi tuyến và kiểm tra đường đi dự phòng từ 4 PC tới Internet-Server khi ngắt một ISP.

## Giai đoạn 4 — Thiết kế mạng quy mô lớn (Tổng hợp)

### Bài 12. Mạng nhiều tòa nhà (Core–Distribution–Access)
* **Số lượng thiết bị:**
  * **Tầng Core:** 2 Layer 3 Switch (Core1, Core2) nối chéo dự phòng với nhau.
  * **Tầng Distribution:** 3 Layer 3 Switch (Dist-A, Dist-B, Dist-C), mỗi tòa nhà 1 con, đều nối lên cả Core1 và Core2.
  * **Tầng Access:** 6 Access Switch (mỗi tòa nhà 2 tầng, mỗi tầng 1 Switch).
  * **Thiết bị đầu cuối:** 24 PC (mỗi tòa nhà 8 PC, chia đều mỗi tầng 4 PC thuộc 2 VLAN khác nhau).
* **Yêu cầu:** Thiết kế mô hình **Core–Distribution–Access**, quy hoạch VLAN + IP cho 3 tòa nhà, triển khai **EtherChannel + STP/RSTP + HSRP** cho các liên kết dự phòng và kết nối thông suốt giữa các tòa nhà.

### Bài 13. Mạng Campus
* **Số lượng thiết bị:** 1 Router biên (R-Edge), 2 Core Switch (Core1, Core2), 3 Distribution/Access Switch cho 3 khu vực (SW-HanhChinh, SW-GiangDuong, SW-PhongMay), 2 Server nội bộ, 22 PC.
* **Phân bổ theo khu vực:**
  * **Khu Hành chính (VLAN 10):** SW-HanhChinh — 6 PC.
  * **Khu Giảng đường (VLAN 20):** SW-GiangDuong — 6 PC.
  * **Khu Phòng máy (VLAN 30):** SW-PhongMay — 10 PC.
  * **Khu Server (VLAN 99):** Nối trực tiếp Core1/Core2 — 2 Server.
* **Yêu cầu:** Quy hoạch VLAN, địa chỉ IP, cấu hình định tuyến liên VLAN + OSPF trên cặp Core Switch, dự phòng Gateway (HSRP/VRRP) và kết nối NAT ra Internet qua R-Edge.

### Bài 14. Mạng Data Center
* **Số lượng thiết bị:** 2 Core/Aggregation Switch (Core1, Core2), 4 Access/ToR Switch (SW-Web, SW-App, SW-DB, SW-Storage), 8 Server.
* **Phân bổ theo tầng máy chủ:**
  * **Web Tier (VLAN 10 - SW-Web):** 2 Web Server.
  * **Application Tier (VLAN 20 - SW-App):** 2 App Server.
  * **Database Tier (VLAN 30 - SW-DB):** 2 DB Server.
  * **Storage Tier (VLAN 40 - SW-Storage):** 2 Storage Server.
  * Mỗi ToR Switch nối lên **cả Core1 và Core2** để dự phòng.
* **Yêu cầu:** Thiết kế kiến trúc mạng Data Center 2 lớp (Spine-Leaf hoặc Core-Access) có dự phòng kết nối (EtherChannel/RSTP/HSRP), phân tách VLAN và đảm bảo các tầng Web–App–DB–Storage giao tiếp thông suốt.

### Bài 15. Mạng doanh nghiệp nhiều chi nhánh
* **Số lượng thiết bị:**
  * **Tại Trụ sở chính (HQ):** 2 Router biên (R-HQ1, R-HQ2), 2 Router ISP (ISP1, ISP2), 2 Core Switch (Core1, Core2), 2 Access Switch (SW-HQ1, SW-HQ2), 10 PC + 2 Server (Web/DB).
  * **Tại 5 Chi nhánh (CN1–CN5):** 5 Router (R-CN1 đến R-CN5), 5 Switch (SW-CN1 đến SW-CN5), mỗi chi nhánh gồm **4 PC** (tổng 20 PC chi nhánh).
* **Yêu cầu:** Thiết kế tổng thể WAN kết nối HQ với 5 chi nhánh, quy hoạch toàn bộ địa chỉ IP (VLSM), triển khai định tuyến (OSPF/BGP), dự phòng 2 ISP tại HQ và dự phòng Gateway/đường truyền nội bộ HQ.

---

## Yêu cầu chung cho mỗi bài

1. Vẽ sơ đồ topology.
2. Lập bảng địa chỉ IP, subnet mask, gateway và VLAN (nếu có).
3. Chọn thiết bị và xác định cách kết nối.
4. Xác định phương án switching, routing và dự phòng theo yêu cầu bài.
5. Cấu hình mô hình trên Cisco Packet Tracer.
6. Kiểm tra kết nối và ghi lại kết quả.

**Tiêu chí hoàn thành:** Mô hình hoạt động đúng yêu cầu; các mạng cần liên lạc có thể liên lạc; cơ chế dự phòng hoạt động khi xảy ra lỗi; có sơ đồ và bảng địa chỉ IP rõ ràng.
