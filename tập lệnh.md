# TÀI LIỆU TỔNG HỢP LỆNH CẤU HÌNH MẠNG CISCO TỪ CƠ BẢN ĐẾN NÂNG CAO
*(Áp dụng cho Cisco IOS, IOS-XE, Cisco ASA & Thực hành Packet Tracer / Doanh nghiệp)*

---

## MỤC LỤC
1. [PHẦN I. KIẾN THỨC VÀ LỆNH CƠ BẢN CISCO](#phần-i-kiến-thức-và-lệnh-cơ-bản-cisco)
2. [PHẦN II. SWITCH LAYER 2](#phần-ii-switch-layer-2)
3. [PHẦN III. ROUTER](#phần-iii-router)
4. [PHẦN IV. CORE SWITCH LAYER 3](#phần-iv-core-switch-layer-3)
5. [PHẦN V. FIREWALL CISCO ASA](#phần-v-firewall-cisco-asa)
6. [PHẦN VI. CẤU HÌNH DỰ PHÒNG VÀ TÍNH SẴN SÀNG CAO (HIGH AVAILABILITY)](#phần-vi-cấu-hình-dự-phòng-và-tính-sẵn-sàng-cao)
7. [PHẦN VII. CÁC CẤU HÌNH MỞ RỘNG](#phần-vii-các-cấu-hình-mở-rộng)
8. [PHẦN VIII. TỔNG HỢP CÁC LỆNH SHOW](#phần-viii-tổng-hợp-các-lệnh-show)
9. [PHẦN IX. CÁC LỆNH KIỂM TRA VÀ XỬ LÝ SỰ CỐ](#phần-ix-các-lệnh-kiểm-tra-và-xử-lý-sự-cố)
10. [PHẦN X. BẢNG VIẾT TẮT LỆNH](#phần-x-bảng-viết-tắt-lệnh)
11. [PHẦN XI. BẢNG TRA CỨU NHANH](#phần-xi-bảng-tra-cứu-nhanh)
12. [PHẦN XII. QUY TRÌNH CẤU HÌNH MỘT HỆ THỐNG MẠNG DOANH NGHIỆP](#phần-xii-quy-trình-cấu-hình-một-hệ-thống-mạng-doanh-nghiệp)
13. [TỔNG KẾT ÔN TẬP NHANH](#tổng-kết-ôn-tập-nhanh)

---

## SƠ ĐỒ MẠNG MẪU THAM CHIẾU (DÙNG XUYÊN SUỐT TÀI LIỆU)

```text
           [ ISP 1: 203.0.113.1/30 ]       [ ISP 2: 198.51.100.1/30 ]
                      |                                |
                 (G0/0/0)                         (G0/0/0)
                +----------+                     +----------+
                |  R1-EDGE |                     |  R2-EDGE |
                +----------+                     +----------+
                 (G0/0/1)                         (G0/0/1)
                      \           +-------+          /
                       +----------| ASA-1 |---------+
                       (Outside)  +-------+ (Standby: ASA-2)
                                  (Inside)  (DMZ: 172.16.10.0/24 - WebSrv: .10)
                                      |
                        +-------------+-------------+
                        |                           |
                  +-----------+    Po1 (LACP) +-----------+
                  |  CORE-SW1 |===============|  CORE-SW2 |
                  +-----------+               +-----------+
                   (HSRP Act)                  (HSRP Stb)
                        |                           |
                        +-------------+-------------+
                                      | (Trunk)
                                +-----------+
                                |  ACC-SW1  |
                                +-----------+
                                /     |     \
                         VLAN 10   VLAN 20  VLAN 30
                        (NhanVien) (KeToan) (QuanTri)
                     192.168.10.x  .20.x    .30.x
```

---

## PHẦN I. KIẾN THỨC VÀ LỆNH CƠ BẢN CISCO

### 1. Các chế độ CLI (Command Line Interface)
Cisco IOS tổ chức lệnh theo cấu trúc phân cấp (Hierarchical Modes) để tránh người dùng vô tình gõ nhầm lệnh quan trọng.

| Chế độ | Dấu nhắc (Prompt) | Chức năng chính |
| :--- | :--- | :--- |
| **User EXEC** | `Router>` | Chế độ mặc định khi mới đăng nhập. Chỉ xem được một số thông tin cơ bản (`ping`, `show version`). |
| **Privileged EXEC** | `Router#` | Xem toàn bộ cấu hình, debug, lưu/xóa cấu hình, reboot thiết bị. |
| **Global Configuration** | `Router(config)#` | Thay đổi cấu hình ảnh hưởng đến toàn bộ thiết bị. |
| **Interface Configuration** | `Router(config-if)#` | Cấu hình thông số cho từng cổng vật lý hoặc cổng ảo (SVI, Subinterface). |
| **Line Configuration** | `Router(config-line)#` | Cấu hình cổng quản trị Console, AUX, VTY (Telnet/SSH). |
| **Router Configuration** | `Router(config-router)#` | Cấu hình các giao thức định tuyến động (OSPF, EIGRP, RIP). |
| **VLAN Configuration** | `Switch(config-vlan)#` | Đặt tên và thông số cho một VLAN cụ thể trên Switch. |

### 2. Các lệnh chuyển chế độ và hỗ trợ
* **`enable`**: Chuyển từ User EXEC (`>`) lên Privileged EXEC (`#`).
* **`disable`**: Quay lại từ Privileged EXEC (`#`) xuống User EXEC (`>`).
* **`configure terminal`**: Chuyển từ Privileged EXEC (`#`) vào Global Configuration (`(config)#`).
* **`exit`**: Lùi lại **1 cấp** chế độ trước đó.
* **`end`** (hoặc tổ hợp phím **`Ctrl + Z`**): Thoát trực tiếp về Privileged EXEC (`#`) từ bất kỳ chế độ con nào.
* **`do <lệnh>`**: Cho phép chạy lệnh của chế độ Privileged EXEC (như `show`, `ping`, `write`) khi đang ở trong chế độ Configuration.
  * *Ví dụ:* `Router(config-if)# do show ip interface brief`
* **`?`**: Hiển thị danh sách lệnh hoặc tham số tiếp theo có thể gõ.
* **Phím `Tab`**: Tự động hoàn thành câu lệnh đang gõ dở (nếu không bị trùng tiền tố).

### 3. Cấu hình cơ bản và Bảo mật truy cập

#### Tên lệnh: `hostname`
* **Cú pháp:** `hostname <tên_thiết_bị>`
* **Chức năng:** Đặt tên định danh cho thiết bị mạng để dễ phân biệt khi quản trị.
* **Thiết bị áp dụng:** Switch / Router / Core Switch / Firewall.
* **Chế độ sử dụng:** Global Configuration.
* **Ví dụ:** `hostname CORE-SW1`
* **Giải thích ví dụ:** Đổi dấu nhắc từ `Switch(config)#` thành `CORE-SW1(config)#`.
* **Lệnh kiểm tra:** `show running-config | include hostname`

#### Tên lệnh: `enable secret` vs `enable password`
* **Cú pháp:** `enable secret <mật_khẩu>` | `enable password <mật_khẩu>`
* **Chức năng:** Đặt mật khẩu bảo vệ khi gõ lệnh `enable`.
  * `enable password`: Lưu dạng văn bản rõ (plain-text) hoặc băm yếu Type 7 (nếu bật encryption).
  * `enable secret`: Mã hóa mạnh (MD5 Type 5 hoặc SHA-256 Type 8/9). Nếu cấu hình cả hai, `enable secret` luôn được ưu tiên.
* **Thiết bị áp dụng:** Switch / Router / Core Switch.
* **Chế độ sử dụng:** Global Configuration.
* **Ví dụ:** `enable secret Cisco@123`
* **Lệnh kiểm tra:** `show running-config | include enable`
* **Lỗi thường gặp:** Dùng `enable password` trên thiết bị thực tế làm lộ mật khẩu nếu bị đánh cắp file config.

#### Cấu hình bảo mật Console, VTY và SSH
* **Bản chất:** Telnet truyền dữ liệu dạng plain-text (dễ bị nghe lén bằng Wireshark). Do đó, thực tế luôn cấu hình **SSH version 2** trên các line VTY.
```cisco
! 1. Mã hóa tất cả mật khẩu plain-text trong file cấu hình
service password-encryption

! 2. Tạo tài khoản cục bộ (dùng cho SSH)
username admin privilege 15 secret Admin@2026

! 3. Cấu hình tên miền (Bắt buộc để tạo khóa RSA cho SSH)
ip domain-name doanhnghiep.local

! 4. Sinh cặp khóa RSA (tối thiểu 1024 bit cho SSHv2, khuyến nghị 2048 bit)
crypto key generate rsa modulus 2048

! 5. Ép sử dụng SSH phiên bản 2
ip ssh version 2

! 6. Bảo mật cổng Console vật lý
line console 0
 login local
 logging synchronous
 exec-timeout 5 0
 exit

! 7. Bảo mật kết nối từ xa (VTY) - Chỉ cho phép SSH
line vty 0 4
 login local
 transport input ssh
 exec-timeout 10 0
 exit
```
* **Giải thích chi tiết:**
  * `logging synchronous`: Ngăn thông báo hệ thống cắt ngang dòng lệnh đang gõ.
  * `exec-timeout 5 0`: Tự động ngắt phiên nếu không thao tác trong 5 phút 0 giây.
  * `login`: Yêu cầu nhập mật khẩu đặt bằng lệnh `password`.
  * `login local`: Yêu cầu nhập `username`/`password` đã tạo trong cơ sở dữ liệu cục bộ.
  * `transport input ssh`: Chỉ cho phép giao thức SSH đi vào VTY, chặn hoàn toàn Telnet.
* **Lỗi thường gặp:** Quên lệnh `ip domain-name` khiến lệnh `crypto key generate rsa` báo lỗi; hoặc gõ `transport input ssh` mà chưa tạo `username`.

### 4. Lệnh lưu và xóa cấu hình
Thiết bị Cisco có 2 vùng nhớ chính: **RAM** (`running-config` - mất khi tắt nguồn) và **NVRAM** (`startup-config` - lưu vĩnh viễn).

| Lệnh | Chức năng | Chế độ |
| :--- | :--- | :--- |
| `copy running-config startup-config` | Lưu cấu hình hiện tại từ RAM sang NVRAM. | Privileged EXEC |
| `write memory` (hoặc `wr`) | Tương đương lệnh trên, viết ngắn gọn hơn. | Privileged EXEC |
| `show running-config` | Xem cấu hình đang chạy trong RAM. | Privileged EXEC |
| `show startup-config` | Xem cấu hình đã lưu trong NVRAM. | Privileged EXEC |
| `erase startup-config` | Xóa file cấu hình khởi động trong NVRAM. | Privileged EXEC |
| `reload` | Khởi động lại thiết bị. | Privileged EXEC |

---

## PHẦN II. SWITCH LAYER 2

### 1. Cấu hình Interface
```cisco
! Cấu hình 1 cổng
interface GigabitEthernet0/1
 description Ket-noi-den-PC-KeToan
 speed 1000
 duplex full
 no shutdown
 exit

! Cấu hình hàng loạt cổng (rất hữu ích khi triển khai)
interface range FastEthernet0/1 - 24
 shutdown
```
* **`description`**: Ghi chú mục đích sử dụng cổng (không ảnh hưởng lưu lượng).
* **`shutdown` / `no shutdown`**: Tắt / bật cổng. Trên Switch, các cổng mặc định là bật (`no shutdown`), khác với Router mặc định là tắt (`shutdown`).
* **`speed` / `duplex`**: Mặc định là `auto`. Chỉ đặt cố định khi thiết bị đầu cuối không hỗ trợ auto-negotiation.

### 2. Cấu hình VLAN (Virtual Local Area Network)
* **Bản chất:** VLAN chia nhỏ một Switch vật lý thành nhiều miền quảng bá (Broadcast Domain) độc lập ở Layer 2.

#### Tên lệnh: `vlan` & `switchport access vlan`
* **Cú pháp:** `vlan <id>` -> `name <tên>` | `switchport mode access` -> `switchport access vlan <id>`
* **Chức năng:** Tạo VLAN và gán cổng truy cập (nối với PC, máy in, Camera) vào VLAN đó.
* **Thiết bị áp dụng:** Layer 2 Switch / Layer 3 Switch.
* **Chế độ sử dụng:** Global Config (tạo VLAN) / Interface Config (gán cổng).
* **Ví dụ:**
```cisco
vlan 10
 name NhanVien
vlan 20
 name KeToan
exit

interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 10
 exit
```
* **Cách xóa:**
  * Gỡ cổng khỏi VLAN: `no switchport access vlan 10` (cổng tự về VLAN 1).
  * Xóa VLAN khỏi Switch: `no vlan 10`.
* **Lệnh kiểm tra:** `show vlan brief`
* **Lỗi thường gặp:** Xóa VLAN khi vẫn còn cổng thuộc VLAN đó -> Các cổng đó rơi vào trạng thái không hoạt động (inactive).

### 3. Cấu hình Trunk
* **Bản chất:** Đường Trunk dùng chuẩn **IEEE 802.1Q** để truyền đồng thời dữ liệu của nhiều VLAN qua 1 sợi cáp duy nhất giữa Switch-Switch hoặc Switch-Router bằng cách gắn thẻ (VLAN Tag) 4 byte vào Ethernet frame.

```cisco
interface GigabitEthernet0/1
 description Trunk-len-CORE-SW1
 switchport trunk encapsulation dot1q  ! (Chỉ cần trên Switch L3/đời cũ, Switch L2 2960 không cần lệnh này)
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport trunk native vlan 999
 switchport nonegotiate
 exit
```
* **`switchport trunk allowed vlan`**: Chỉ cho phép các VLAN cần thiết đi qua (tăng bảo mật, giảm broadcast).
* **`switchport trunk native vlan`**: Chỉ định VLAN không gắn thẻ (Untagged). Mặc định là VLAN 1; thực tế nên đổi sang VLAN rác (như 999) để chống tấn công VLAN Hopping.
* **`switchport nonegotiate`**: Tắt giao thức DTP (Dynamic Trunking Protocol), không cho phép thương lượng động.

### 4. Cấu hình bảo mật cổng (Port Security)
* **Bản chất:** Giới hạn số lượng địa chỉ MAC được phép học trên 1 cổng Access, ngăn kẻ tấn công cắm thiết bị lạ hoặc tấn công tràn bảng MAC (MAC Flooding).

```cisco
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 exit
```
* **3 chế độ vi phạm (`violation`):**
  * **`shutdown`** *(mặc định)*: Khóa cổng ngay lập tức (`err-disabled`), gửi syslog/SNMP trap. Phải dùng `shutdown` rồi `no shutdown` để mở lại.
  * **`restrict`**: Drop gói tin từ MAC lạ, cổng vẫn UP, tăng bộ đếm vi phạm và gửi syslog.
  * **`protect`**: Drop gói tin từ MAC lạ, cổng vẫn UP, **không** gửi cảnh báo.
* **`mac-address sticky`**: Tự động học MAC động đầu tiên và ghi vào `running-config` như MAC tĩnh.
* **Lệnh kiểm tra:** `show port-security interface FastEthernet0/1`

### 5. Cấu hình quản lý Switch Layer 2
Switch Layer 2 không có cổng Layer 3 vật lý, do đó để SSH vào quản lý, ta đặt IP trên cổng ảo **SVI (Switch Virtual Interface)**.
```cisco
vlan 30
 name QuanTri
exit

interface vlan 30
 ip address 192.168.30.10 255.255.255.0
 no shutdown
 exit

! Đặt Gateway để Switch trả lời gói tin SSH từ subnet khác
ip default-gateway 192.168.30.1
```

### 6. Cấu hình STP cơ bản (Spanning Tree Protocol)
* **Bản chất:** Ngăn chặn vòng lặp Layer 2 (Layer 2 Loop) gây bão Broadcast (Broadcast Storm) bằng cách khóa tạm thời các đường dự phòng.

```cisco
! Khuyến nghị dùng Rapid PVST+ để hội tụ nhanh hơn (giây thay vì 30-50s)
spanning-tree mode rapid-pvst

! Đặt Switch làm Root Bridge chính (hoặc dùng priority là bội số của 4096)
spanning-tree vlan 10,20 root primary
! hoặc: spanning-tree vlan 10 priority 4096

! Đặt Switch làm Root Bridge dự phòng
spanning-tree vlan 10,20 root secondary

! Cấu hình trên các cổng Access nối PC
interface range FastEthernet0/1 - 24
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```
* **`portfast`**: Bỏ qua trạng thái Listening/Learning, đưa cổng nối PC lên Forwarding ngay lập tức.
* **`bpduguard enable`**: Nếu có ai cắm Switch lạ vào cổng PortFast (nhận được gói BPDU), cổng sẽ tự động rơi vào trạng thái `err-disabled` để bảo vệ sơ đồ STP.

### 7. Các lệnh show kiểm tra Switch
* `show vlan brief`: Xem danh sách VLAN và cổng thuộc từng VLAN.
* `show interfaces status`: Xem trạng thái nhanh (connected/notconnect/disabled/err-disabled), VLAN, Duplex, Speed của mọi cổng.
* `show interfaces trunk`: Kiểm tra cổng nào đang làm Trunk, Native VLAN, Allowed VLAN.
* `show interfaces switchport`: Xem chi tiết cấu hình Access/Trunk/Voice VLAN của cổng.
* `show mac address-table`: Xem bảng ánh xạ MAC -> Port -> VLAN.
* `show spanning-tree`: Xem vai trò Root Bridge, trạng thái cổng (FWD/BLK).
* `show port-security`: Xem các cổng bật Port Security và số lượng vi phạm.
* `show ip interface brief`: Xem IP quản lý trên SVI.

---

## PHẦN III. ROUTER

### 1. Cấu hình Router cơ bản
Khác với Switch, mọi cổng vật lý trên Router mặc định ở trạng thái **`shutdown`**.
```cisco
hostname R1-EDGE
enable secret Cisco@123

interface GigabitEthernet0/0/0
 description Ket-noi-ISP1
 ip address 203.0.113.2 255.255.255.252
 no shutdown
 exit

interface GigabitEthernet0/0/1
 description Ket-noi-Mang-Noi-Bo
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.30.100  ! Chuyển tiếp gói DHCP Broadcast về DHCP Server
 no shutdown
 exit
```

### 2. Định tuyến tĩnh (Static Routing)
* **Bản chất:** Quản trị viên tự chỉ đường cho Router biết muốn đến mạng đích thì phải gửi gói tin cho IP tiếp theo (Next-hop) nào hoặc ra cổng nào.
* **Administrative Distance (AD):** Độ tin cậy của tuyến đường (số càng nhỏ càng tin cậy).
  * Connected: `0` | Static: `1` | EIGRP: `90` | OSPF: `110` | RIP: `120`

```cisco
! Static Route thông thường
ip route 192.168.20.0 255.255.255.0 10.0.0.2

! Default Route (Đường mặc định đi ra Internet)
ip route 0.0.0.0 0.0.0.0 203.0.113.1

! Floating Static Route (Đường dự phòng với AD lớn hơn đường chính = 10)
ip route 0.0.0.0 0.0.0.0 198.51.100.1 10

! Xóa một route
no ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

### 3. Định tuyến động (Dynamic Routing)

#### OSPF (Open Shortest Path First - Chuẩn mở, phổ biến nhất)
* **Wildcard Mask:** Nghịch đảo của Subnet Mask (`255.255.255.255 - Subnet Mask`). Ví dụ: `/24` -> `0.0.0.255`.
```cisco
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 passive-interface GigabitEthernet0/0/1  ! Không gửi gói Hello ra cổng nối LAN/User
 exit
```
* *Lưu ý:* Lệnh `neighbor <ip>` chỉ dùng trong mạng Non-Broadcast (như Frame Relay) hoặc cấu hình tĩnh khi không dùng multicast.

#### RIPv2 (Giao thức Distance Vector cơ bản)
```cisco
router rip
 version 2
 no auto-summary
 network 192.168.10.0
 passive-interface GigabitEthernet0/0/1
```

#### EIGRP (Độc quyền mở rộng của Cisco - Lưu ý Packet Tracer hỗ trợ AS cơ bản)
```cisco
router eigrp 100
 no auto-summary
 network 192.168.10.0 0.0.0.255
 passive-interface GigabitEthernet0/0/1
```

### 4. Router-on-a-Stick (Định tuyến giữa các VLAN bằng Router)
* **Bản chất:** Chia 1 cổng vật lý trên Router thành nhiều cổng ảo (**Subinterface**), mỗi cổng ảo làm Gateway cho 1 VLAN.
```cisco
! Trên Router:
interface GigabitEthernet0/0/1
 no shutdown
 exit

interface GigabitEthernet0/0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit

interface GigabitEthernet0/0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 exit

! Cổng tương ứng trên Switch L2:
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 exit
```

### 5. DHCP Server trên Router
```cisco
! Loại trừ dải IP tĩnh (Gateway, Server, Switch) không cho cấp phát
ip dhcp excluded-address 192.168.10.1 192.168.10.20

! Tạo Pool cấp phát
ip dhcp pool VLAN10_NHANVIEN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8 1.1.1.1
 exit
```
* **Lệnh kiểm tra:** `show ip dhcp binding`

### 6. NAT / PAT (Network Address Translation)
* **Bản chất:** Chuyển đổi IP Private nội bộ sang IP Public để truy cập Internet.

```cisco
! Đánh dấu cổng Inside (LAN) và Outside (WAN)
interface GigabitEthernet0/0/1
 ip nat inside
interface GigabitEthernet0/0/0
 ip nat outside

! 1. NAT Tĩnh (Static NAT - ánh xạ 1-1 cho Web Server)
ip nat inside source static 172.16.10.10 203.0.113.10

! 2. NAT Động (Dynamic NAT - dùng Pool IP Public)
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat pool MYPOOL 203.0.113.20 203.0.113.25 netmask 255.255.255.248
ip nat inside source list 1 pool MYPOOL

! 3. PAT / NAT Overload (Nhiều IP Private dùng chung 1 IP Public của cổng WAN)
access-list 2 permit 192.168.0.0 0.0.255.255
ip nat inside source list 2 interface GigabitEthernet0/0/0 overload
```
* **Lệnh kiểm tra:** `show ip nat translations` | `show ip nat statistics`

### 7. ACL (Access Control List)
* **Nguyên tắc vàng:**
  1. Xử lý từ **trên xuống dưới** (khớp dòng nào thực thi ngay dòng đó).
  2. Cuối mọi ACL luôn có dòng ẩn **`deny any`** (Implicit Deny).
  3. **Standard ACL (1-99):** Chỉ lọc theo **Source IP** -> Đặt **gần đích (Destination)**.
  4. **Extended ACL (100-199):** Lọc theo Source IP, Dest IP, Protocol, Port -> Đặt **gần nguồn (Source)**.

```cisco
! Standard ACL (Chặn mạng VLAN 10 sang VLAN 20)
access-list 10 deny 192.168.10.0 0.0.0.255
access-list 10 permit any

! Extended Named ACL (Cho phép VLAN 10 truy cập HTTP/HTTPS WebServer, chặn Ping)
ip access-list extended ACL_VLAN10_IN
 permit tcp 192.168.10.0 0.0.0.255 host 172.16.10.10 eq 80
 permit tcp 192.168.10.0 0.0.0.255 host 172.16.10.10 eq 443
 permit tcp any any established
 deny icmp 192.168.10.0 0.0.0.255 any
 permit ip any any
 exit

! Áp dụng ACL vào cổng (mỗi chiều in/out chỉ áp dụng được 1 ACL/giao thức)
interface GigabitEthernet0/0/1.10
 ip access-group ACL_VLAN10_IN in
 exit
```
* **Từ khóa toán tử port:** `eq` (bằng), `gt` (lớn hơn), `lt` (nhỏ hơn), `neq` (khác), `established` (chỉ cho phép gói tin TCP phản hồi của kết nối đã thiết lập).

### 8. SSH và bảo mật Router
Áp dụng hoàn toàn giống mục I.3 (`hostname`, `enable secret`, `username`, `ip domain-name`, `crypto key generate rsa`, `ip ssh version 2`, `line vty 0 4` -> `transport input ssh`).

### 9. Các lệnh show kiểm tra Router
* `show ip interface brief`: Xem trạng thái UP/DOWN và IP các cổng.
* `show ip route`: Xem bảng định tuyến.
* `show ip ospf neighbor`: Kiểm tra láng giềng OSPF (phải ở trạng thái `FULL`).
* `show ip protocols`: Xem thông số giao thức định tuyến đang chạy.
* `show access-lists`: Xem ACL và số lần hit (match) của từng dòng.

---

## PHẦN IV. CORE SWITCH LAYER 3

### 1. Phân biệt Layer 2 Switch và Layer 3 Switch
| Tiêu chí | Layer 2 Switch | Layer 3 Switch (Core/Multilayer) |
| :--- | :--- | :--- |
| **Chức năng chính** | Chuyển mạch Frame dựa trên MAC | Chuyển mạch MAC + Định tuyến IP (Hardware-based / ASIC) |
| **Cổng Routed Port (`no switchport`)** | Không hỗ trợ | Hỗ trợ (hoạt động như cổng Router) |
| **Giao thức định tuyến** | Không | Static, OSPF, EIGRP, RIP |
| **Định tuyến giữa các VLAN** | Cần Router ngoài | Tự định tuyến nội tại qua SVI |

> **Giải thích bản chất định tuyến nội tại (Inter-VLAN Routing trên Core Switch):**
> Khi PC thuộc VLAN 10 gửi gói tin tới PC thuộc VLAN 20, gói tin đi tới Default Gateway chính là cổng ảo **SVI `Vlan10`** trên Core Switch. Nhờ bật `ip routing`, chip ASIC bên trong Core Switch tra cứu bảng định tuyến (FIB/CEF), đổi lại địa chỉ MAC nguồn/đích và đẩy thẳng sang **SVI `Vlan20`** với tốc độ phần cứng (wire-speed), hoàn toàn không cần đi vòng lên Router ngoài.

### 2. Cấu hình cốt lõi trên Core Switch
```cisco
! 1. Bật tính năng định tuyến IP (Bắt buộc)
ip routing

! 2. Tạo VLAN và SVI làm Gateway cho từng VLAN
vlan 10
 name NhanVien
vlan 20
 name KeToan
exit

interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 ip helper-address 192.168.30.100  ! DHCP Relay
 no shutdown
interface vlan 20
 ip address 192.168.20.2 255.255.255.0
 ip helper-address 192.168.30.100
 no shutdown
exit

! 3. Cấu hình Routed Port nối lên Firewall/Router
interface GigabitEthernet1/0/1
 no switchport
 ip address 10.1.1.1 255.255.255.252
 no shutdown
 exit

! 4. Default Route đẩy lưu lượng ra Internet qua Firewall
ip route 0.0.0.0 0.0.0.0 10.1.1.2

! 5. Định tuyến OSPF trên Core Switch
router ospf 1
 router-id 2.2.2.2
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 10.1.1.0 0.0.0.3 area 0
 default-information originate
 exit

! 6. Cấu hình ACL áp trên SVI
ip access-list extended BLOCK_VLAN10_TO_20
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
interface vlan 10
 ip access-group BLOCK_VLAN10_TO_20 in
```

### 3. Cấu hình EtherChannel (Gộp băng thông & Dự phòng đường vật lý)
* **Bản chất:** Gộp 2 đến 8 đường cáp vật lý thành 1 đường logic (`Port-channel`) để tăng băng thông và không bị STP khóa cổng.
* **Giao thức thương lượng:**
  * **LACP (chuẩn IEEE 802.3ad):** `mode active` (chủ động) / `mode passive` (bị động). Khuyên dùng.
  * **PAgP (độc quyền Cisco):** `mode desirable` / `mode auto`.
  * **Static (không thương lượng):** `mode on` (cả 2 đầu phải cùng `on`).

```cisco
interface range GigabitEthernet1/0/23 - 24
 channel-group 1 mode active
 exit

interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 exit
```
* **Lệnh kiểm tra:** `show etherchannel summary` (ký hiệu `(SU)` là Layer 2 hoạt động tốt, `(P)` là port đã vào bundle).

### 4. Cấu hình STP & Lệnh show chuyên dụng
Tương tự Switch L2:
```cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20 root primary
```
* **Lệnh show chuyên dụng Core Switch:** `show ip route`, `show etherchannel summary`, `show interfaces port-channel 1`, `show standby brief` (nếu chạy HSRP).

---

## PHẦN V. FIREWALL CISCO ASA

> **⚠️ CẢNH BÁO QUAN TRỌNG:** Cú pháp Cisco ASA **khác hoàn toàn** với Cisco IOS/Router. Không được trộn lẫn!
> **Giới hạn trên Packet Tracer:** Phiên bản ASA 5505/5506 trên Packet Tracer chỉ hỗ trợ một số tính năng cơ bản (không hỗ trợ đầy đủ Failover Active/Standby, Manual NAT nâng cao, hoặc Context).

### 1. Bảng so sánh sự khác biệt giữa IOS và ASA
| Tác vụ | Cisco IOS (Router) | Cisco ASA (Firewall) |
| :--- | :--- | :--- |
| Đặt tên vùng/cổng | Không có | `nameif inside` |
| Mức độ bảo mật | Không có | `security-level 100` |
| Định tuyến tĩnh | `ip route 0.0.0.0 0.0.0.0 <nh>` | `route outside 0.0.0.0 0.0.0.0 <nh>` |
| ACL | Dùng **Wildcard Mask** | Dùng **Subnet Mask** bình thường |
| Xem ACL / NAT | `show access-lists` / `show ip nat translations` | `show access-list` / `show xlate` |

### 2. Cấu hình cơ bản và Security Level
* **Nguyên tắc Security Level (0 - 100):**
  * **High -> Low** (VD: `inside` 100 -> `outside` 0 hoặc `dmz` 50): **Mặc định ĐƯỢC PHÉP** (Stateful Inspection tự cho phép gói phản hồi quay về).
  * **Low -> High** (VD: `outside` 0 -> `dmz` 50 hoặc `inside` 100): **Mặc định BỊ CHẶN** (phải mở ACL).
  * **Same Security Level** (VD: 50 -> 50): Bị chặn nếu không bật `same-security-traffic permit inter-interface`.

```cisco
hostname ASA-1
enable password Cisco@123

interface GigabitEthernet1/1
 nameif outside
 security-level 0
 ip address 203.0.113.5 255.255.255.248
 no shutdown

interface GigabitEthernet1/2
 nameif inside
 security-level 100
 ip address 10.1.1.2 255.255.255.252
 no shutdown

interface GigabitEthernet1/3
 nameif dmz
 security-level 50
 ip address 172.16.10.1 255.255.255.0
 no shutdown
```

### 3. Định tuyến trên ASA
```cisco
! Default Route ra ISP
route outside 0.0.0.0 0.0.0.0 203.0.113.1 1

! Floating Static Route dự phòng
route outside 0.0.0.0 0.0.0.0 198.51.100.1 10

! Static Route về mạng LAN sau Core Switch
route inside 192.168.0.0 255.255.0.0 10.1.1.1
```

### 4. ACL trên ASA (Dùng Subnet Mask!)
```cisco
! Cho phép Internet truy cập Web Server trong vùng DMZ
access-list OUTSIDE_IN extended permit tcp any host 172.16.10.10 eq 80
access-list OUTSIDE_IN extended permit tcp any host 172.16.10.10 eq 443
access-group OUTSIDE_IN in interface outside
```

### 5. NAT trên ASA (Object NAT & Manual NAT)
```cisco
! 1. Dynamic PAT cho mạng LAN (Inside -> Outside)
object network OBJ_LAN
 subnet 192.168.0.0 255.255.0.0
 nat (inside,outside) dynamic interface

! 2. Static NAT cho Web Server (DMZ -> Outside)
object network OBJ_WEBSRV
 host 172.16.10.10
 nat (dmz,outside) static 203.0.113.6
```
* **Ghi chú:** Trên ASA 8.3+, ACL cho máy chủ DMZ phải trỏ tới **Real IP** (`172.16.10.10`), không phải Mapped IP (`203.0.113.6`).

### 6. Quản trị SSH trên ASA
```cisco
username admin password Admin@2026 privilege 15
aaa authentication ssh console LOCAL
domain-name doanhnghiep.local
crypto key generate rsa modulus 2048
ssh 192.168.30.0 255.255.255.0 inside
ssh timeout 10
```

### 7. Dự phòng Firewall (Active/Standby Failover - Thiết bị thực tế)
```cisco
! Trên ASA-1 (Primary)
failover
failover lan unit primary
failover lan interface FAILOVER GigabitEthernet1/4
failover interface ip FAILOVER 10.255.255.1 255.255.255.252 standby 10.255.255.2
failover link STATEFUL GigabitEthernet1/5
failover interface ip STATEFUL 10.255.254.1 255.255.255.252 standby 10.255.254.2
interface GigabitEthernet1/4
 no shutdown
interface GigabitEthernet1/5
 no shutdown
```
* **Lệnh kiểm tra:** `show failover` | `show failover state`

### 8. Các lệnh show của ASA
* `show interface ip brief` | `show interface`
* `show route`
* `show access-list`
* `show nat` | `show xlate` (bảng dịch NAT)
* `show conn` (bảng các kết nối TCP/UDP đang đi qua Firewall)
* `show arp` | `show version` | `show running-config`

---

## PHẦN VI. CẤU HÌNH DỰ PHÒNG VÀ TÍNH SẴN SÀNG CAO

> **Phân biệt rõ vai trò từng cơ chế dự phòng:**
> * **HSRP / VRRP / GLBP:** Dự phòng **Default Gateway** (Layer 3).
> * **STP:** Ngăn vòng lặp **Layer 2** và khóa đường dự phòng.
> * **EtherChannel:** Gộp băng thông và dự phòng **đường cáp vật lý**.
> * **Floating Static Route:** Dự phòng **tuyến đường** (khi AD thấp bị mất).
> * **IP SLA + Track:** Giám sát **khả năng kết nối thực tế** tới Internet/IP đích.
> * **OSPF:** Tự động tính toán lại **tuyến đường động** khi mạng đứt.
> * **Firewall Failover:** Dự phòng toàn bộ **thiết bị Firewall** (Active/Standby).

### 1. HSRP (Hot Standby Router Protocol - Độc quyền Cisco)
* **Nguyên lý:** Hai Router/Core Switch chia sẻ 1 **Virtual IP (VIP)** và **Virtual MAC** (`0000.0c07.acXX`). PC chỉ cần trỏ Gateway về VIP. Thiết bị `Active` xử lý lưu lượng, thiết bị `Standby` sẵn sàng thay thế nếu `Active` chết.

```cisco
! Trên CORE-SW1 (Làm Active cho VLAN 10)
track 1 interface GigabitEthernet1/0/1 line-protocol
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 timers 1 3
 standby 10 track 1 decrement 20
 exit

! Trên CORE-SW2 (Làm Standby cho VLAN 10)
interface vlan 10
 ip address 192.168.10.3 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 100
 standby 10 preempt
 exit
```
* **Điều kiện chuyển đổi:** Nếu cổng uplink `G1/0/1` của CORE-SW1 bị down, `priority` bị trừ 20 (`110 - 20 = 90 < 100`), kết hợp `preempt` giúp CORE-SW2 tự động giành quyền `Active`.
* **Kiểm tra:** `show standby brief`

### 2. VRRP (Chuẩn mở IEEE) & GLBP (Cân bằng tải)
```cisco
! VRRP cơ bản (Master / Backup)
interface vlan 10
 vrrp 10 ip 192.168.10.1
 vrrp 10 priority 110
 vrrp 10 preempt
```
* **So sánh nhanh:**
  * **HSRP:** Độc quyền Cisco | Active/Standby | Không tự cân bằng tải trên 1 group.
  * **VRRP:** Chuẩn mở (đa hãng) | Master/Backup | Không tự cân bằng tải trên 1 group.
  * **GLBP:** Độc quyền Cisco | AVG/AVF | **Có** cân bằng tải tự động qua nhiều Virtual MAC trên cùng 1 Virtual IP.

### 3. IP SLA + Tracking + Floating Static Route (Dự phòng Internet thông minh)
* **Vấn đề:** Cổng vật lý nối ISP vẫn UP nhưng đứt cáp quang bên ngoài nhà mạng -> Static Route thông thường vẫn đẩy gói tin vào hố đen.
* **Giải pháp:** Dùng IP SLA ping kiểm tra liên tục `8.8.8.8`. Nếu mất kết nối, Track chuyển sang `Down` và tự gỡ route chính để đẩy sang Floating Static Route.

```cisco
! 1. Tạo IP SLA ping 8.8.8.8 mỗi 5 giây
ip sla 1
 icmp-echo 8.8.8.8 source-interface GigabitEthernet0/0/0
 frequency 5
ip sla schedule 1 life forever start-time now

! 2. Gắn IP SLA vào Track
track 1 ip sla 1 reachability

! 3. Áp dụng Track vào Default Route chính
ip route 0.0.0.0 0.0.0.0 203.0.113.1 track 1
! Route dự phòng qua ISP2 (AD = 10)
ip route 0.0.0.0 0.0.0.0 198.51.100.1 10
```
* **Kiểm tra:** `show ip sla statistics` | `show track`

---

## PHẦN VII. CÁC CẤU HÌNH MỞ RỘNG

### 1. IPv6 cơ bản
```cisco
ipv6 unicast-routing

interface GigabitEthernet0/0/1
 ipv6 address 2001:DB8:10::1/64
 no shutdown

ipv6 route ::/0 2001:DB8:FFFF::1
```
* **Kiểm tra:** `show ipv6 interface brief` | `show ipv6 route` | `show ipv6 neighbors`

### 2. Port Mirroring (SPAN)
Sao chép lưu lượng từ cổng giám sát sang cổng nối IDS/Wireshark.
```cisco
monitor session 1 source interface GigabitEthernet1/0/10 both
monitor session 1 destination interface GigabitEthernet1/0/24
```
* **Kiểm tra:** `show monitor session 1`

### 3. Syslog & NTP
```cisco
! Syslog (Gửi log tập trung)
logging host 192.168.30.100
logging trap informational
service timestamps log datetime msec

! NTP (Đồng bộ thời gian cho log chính xác)
ntp server 192.168.30.100
```
* **Kiểm tra:** `show ntp status` | `show ntp associations`

### 4. SNMP cơ bản
```cisco
snmp-server community CONGTY_RO ro
snmp-server location Tang-3-Phong-Server
```

### 5. Bảo mật Layer 2 nâng cao (Switch Security)
```cisco
! DHCP Snooping (Chống Rogue DHCP Server)
ip dhcp snooping
ip dhcp snooping vlan 10,20
interface GigabitEthernet0/1  ! Cổng uplink tới DHCP Server thật
 ip dhcp snooping trust

! Dynamic ARP Inspection (Chống ARP Spoofing)
ip arp inspection vlan 10,20
interface GigabitEthernet0/1
 ip arp inspection trust

! IP Source Guard (Kiểm tra khớp IP-MAC từ bảng DHCP Snooping)
interface FastEthernet0/1
 ip verify source

! Root Guard (Ngăn Switch lạ cướp quyền Root Bridge)
interface GigabitEthernet0/2
 spanning-tree guard root
```

---

## PHẦN VIII. TỔNG HỢP CÁC LỆNH SHOW

| Thiết bị | Lệnh show | Chức năng & Thông tin trả về |
| :--- | :--- | :--- |
| **Tất cả (IOS)** | `show running-config` | Toàn bộ cấu hình đang chạy trong RAM. |
| **Tất cả (IOS)** | `show startup-config` | Cấu hình đã lưu trong NVRAM. |
| **Tất cả** | `show version` | Phiên bản IOS/ASA, model, uptime, Serial, cấu hình register. |
| **Tất cả** | `show ip interface brief` | Tóm tắt IP và trạng thái `Status/Protocol` của mọi cổng. |
| **Tất cả** | `show interfaces` | Thông số chi tiết (băng thông, lỗi CRC, input/output drops). |
| **Switch** | `show interfaces status` | Trạng thái cổng, VLAN, duplex, speed. |
| **Switch** | `show vlan brief` | Danh sách VLAN và cổng gán tương ứng. |
| **Switch** | `show interfaces trunk` | Cổng Trunk, Native VLAN, Allowed VLAN. |
| **Switch** | `show mac address-table` | Bảng MAC học được. |
| **Switch** | `show spanning-tree` | Chi tiết STP, Root Bridge, trạng thái FWD/BLK. |
| **Switch** | `show spanning-tree root` | Xem nhanh Switch nào là Root Bridge của từng VLAN. |
| **Switch** | `show etherchannel summary` | Trạng thái nhóm Port-channel và các cổng thành viên. |
| **Switch** | `show port-security` | Cổng bật Port Security và số lần vi phạm. |
| **Router/L3** | `show arp` | Bảng ánh xạ IP - MAC. |
| **Router/L3** | `show ip route` | Bảng định tuyến (C, L, S, O, D, R). |
| **Router/L3** | `show ip protocols` | Thông số định tuyến động (AD, mạng quảng bá). |
| **Router/L3** | `show ip ospf neighbor` | Trạng thái láng giềng OSPF (`FULL`). |
| **Router/L3** | `show access-lists` | Toàn bộ ACL và bộ đếm `matches`. |
| **Router** | `show ip nat translations` | Bảng ánh xạ địa chỉ NAT hiện tại. |
| **Router** | `show ip nat statistics` | Thống kê NAT (số hit, miss, pool). |
| **Router/L3** | `show standby brief` | Trạng thái HSRP (Active/Standby, VIP, Priority). |
| **Router** | `show ip dhcp binding` | Danh sách IP DHCP đã cấp phát cho MAC nào. |
| **Router** | `show ip sla statistics` | Kết quả đo kiểm tra IP SLA (OK / Timeout). |
| **Router** | `show track` | Trạng thái Track (Up / Down). |
| **ASA** | `show xlate` | Tương đương `show ip nat translations` trên IOS. |
| **ASA** | `show conn` | Bảng phiên kết nối đang đi qua Firewall. |

---

## PHẦN IX. CÁC LỆNH KIỂM TRA VÀ XỬ LÝ SỰ CỐ

### 1. Bộ công cụ Troubleshooting
* **`ping <ip>`** / **`traceroute <ip>`** (trên Windows là `tracert`).
* **`clear arp-cache`**: Xóa bảng ARP để cập nhật lại.
* **`clear counters`**: Xóa bộ đếm lỗi trên interface.
* **`debug ip routing`** / **`debug ip ospf events`**: Xem log tiến trình định tuyến theo thời gian thực.
* **`terminal monitor`**: Bật hiển thị log/debug khi đang kết nối qua SSH/Telnet.
* **`undebug all`** (hoặc `u all`): **Tắt toàn bộ debug** (bắt buộc chạy sau khi xử lý xong để tránh treo CPU).

### 2. Bảng chẩn đoán sự cố thường gặp
| Sự cố | Nguyên nhân phổ biến | Lệnh kiểm tra / Khắc phục |
| :--- | :--- | :--- |
| Interface bị down | Quên `no shutdown`, đứt cáp, dính Port Security/BPDU Guard. | `show ip int br`, `show int status`. |
| VLAN không hoạt động | Chưa tạo VLAN hoặc gán sai cổng Access. | `show vlan brief`. |
| Trunk không truyền VLAN | Sai Native VLAN, quên `allowed vlan`, 1 đầu access 1 đầu trunk. | `show interfaces trunk`. |
| PC không nhận DHCP | Thiếu `ip helper-address`, hết IP trong pool. | `show ip dhcp binding`. |
| Hai VLAN không giao tiếp | Quên `ip routing` (L3 SW), sai Trunk/Subinterface (ROAS). | `show ip route`, `show int trunk`. |
| Không truy cập Internet | Thiếu Default Route, thiếu NAT, hoặc sai ACL. | `show ip route`, `show ip nat translations`. |
| OSPF không lên Neighbor | Sai Area, sai Hello/Dead timer, khác Subnet Mask, dính `passive-interface`. | `show ip ospf neighbor`, `debug ip ospf events`. |
| HSRP không chuyển Active | Chưa bật `preempt`, track chưa cấu hình hoặc priority giảm chưa đủ. | `show standby brief`, `show track`. |
| EtherChannel không lên | Không khớp mode (vd: `active` vs `on`), khác speed/duplex/VLAN. | `show etherchannel summary`. |
| ASA chặn lưu lượng | Quên ACL chiều vào (`outside` -> `dmz`), sai Real IP (ASA 8.3+). | `show access-list`, `show conn`. |

---

## PHẦN X. BẢNG VIẾT TẮT LỆNH

Cisco IOS cho phép viết tắt bất kỳ lệnh nào miễn là **tiền tố đó duy nhất** (không bị trùng với lệnh khác cùng chế độ).

| Viết tắt | Lệnh đầy đủ | Viết tắt | Lệnh đầy đủ |
| :--- | :--- | :--- | :--- |
| `en` | `enable` | `sh run` | `show running-config` |
| `conf t` | `configure terminal` | `sh ip int br` | `show ip interface brief` |
| `int` | `interface` | `sh ip ro` | `show ip route` |
| `ex` | `exit` | `no shut` | `no shutdown` |
| `wr` | `write memory` | `copy run start` | `copy running-config startup-config` |

* *Trường hợp **không** thể viết tắt:* `sh` (bị hiểu là `show` nên được, nhưng `co` có thể trùng `configure` và `copy`), hoặc các tên **VLAN / ACL / Pool** phân biệt chữ hoa chữ thường phải gõ chính xác.

---

## PHẦN XI. BẢNG TRA CỨU NHANH

| STT | Lệnh | Chức năng | Thiết bị áp dụng | Ghi chú |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `vlan <id>` | Tạo VLAN | SW / Core SW | Vào VLAN Config |
| 2 | `switchport mode trunk` | Bật cổng Trunk 802.1Q | SW / Core SW | Kết nối SW-SW / Router |
| 3 | `switchport port-security` | Bật bảo mật MAC trên cổng | SW | Chỉ dùng cho cổng Access |
| 4 | `ip routing` | Bật định tuyến nội tại | Core SW | Bắt buộc cho Inter-VLAN |
| 5 | `no switchport` | Biến cổng SW thành Routed Port | Core SW | Dùng gán IP trực tiếp |
| 6 | `channel-group 1 mode active` | Tạo LACP EtherChannel | SW / Core SW | Cấu hình 2 đầu giống nhau |
| 7 | `ip route 0.0.0.0 0.0.0.0 <nh>` | Default Route ra Internet | Router / Core SW | ASA dùng `route outside ...` |
| 8 | `router ospf 1` | Bật định tuyến OSPF | Router / Core SW | Dùng Wildcard Mask |
| 9 | `ip nat inside source ... overload` | Cấu hình PAT | Router | Cần `inside`/`outside` |
| 10 | `ip access-group <name> in` | Áp ACL vào cổng | Router / Core SW | ASA dùng `access-group` |
| 11 | `standby <g> ip <vip>` | Cấu hình HSRP Virtual IP | Router / Core SW | Thêm `preempt` để lấy quyền |
| 12 | `nameif <name>` | Đặt tên vùng bảo mật | ASA | Kèm `security-level` |

---

## PHẦN XII. QUY TRÌNH CẤU HÌNH MỘT HỆ THỐNG MẠNG DOANH NGHIỆP

Dưới đây là trình tự chuẩn 17 bước khi triển khai mới hệ thống (theo sơ đồ mẫu đầu tài liệu):
1. Cấu hình `hostname`, banner, tắt DNS lookup (`no ip domain-lookup`).
2. Cấu hình mật khẩu `enable secret`, `username`, `crypto key generate rsa`, bật SSHv2.
3. Tạo VLAN (`10, 20, 30`) và gán Access Port trên `ACC-SW1`.
4. Cấu hình Trunk (`allowed vlan 10,20,30`) trên `ACC-SW1`, `CORE-SW1`, `CORE-SW2`.
5. Cấu hình EtherChannel (`Po1` - LACP) nối giữa `CORE-SW1` và `CORE-SW2`.
6. Cấu hình STP Rapid PVST+ (đặt `CORE-SW1` làm Root Primary, `CORE-SW2` làm Root Secondary).
7. Bật `ip routing` và tạo SVI (`Vlan10`, `Vlan20`, `Vlan30`) trên cả 2 Core Switch.
8. Cấu hình **HSRP** trên SVI của `CORE-SW1` (Active, priority 110) và `CORE-SW2` (Standby, priority 100).
9. Cấu hình Routed Port (`no switchport`) nối từ Core Switch lên Firewall `ASA-1`.
10. Cấu hình **OSPF** giữa `CORE-SW1` và `CORE-SW2` để chia sẻ tuyến nội bộ.
11. Cấu hình cơ bản trên `ASA-1` (`outside`, `inside`, `dmz` với các Security Level `0`, `100`, `50`).
12. Cấu hình Static Route / Default Route trên `ASA-1` và Core Switch.
13. Cấu hình NAT (PAT cho LAN, Static NAT cho Web Server DMZ) trên `ASA-1` / `R1-EDGE`.
14. Cấu hình ACL (chặn/cho phép từ `outside` vào `dmz`, kiểm soát giữa VLAN).
15. Cấu hình **IP SLA + Track + Floating Static Route** trên `R1-EDGE` để dự phòng ISP1 -> ISP2.
16. Kiểm tra toàn diện (`ping`, `traceroute`, `show standby brief`, `show ip ospf neighbor`, `show xlate`).
17. Lưu cấu hình trên mọi thiết bị bằng `write memory`.

---

## TỔNG KẾT ÔN TẬP NHANH (TOP LỆNH PHẢI THUỘC LÒNG)
1. **Chuyển chế độ & Lưu:** `enable` | `conf t` | `end` | `wr`
2. **Switch L2:** `vlan <id>` | `switchport mode access/trunk` | `spanning-tree mode rapid-pvst` | `switchport port-security`
3. **Core Switch L3:** `ip routing` | `interface vlan <id>` | `no switchport` | `channel-group 1 mode active`
4. **Router:** `ip route 0.0.0.0 0.0.0.0 <nh>` | `router ospf 1` | `ip nat inside source ... overload` | `ip access-group ... in`
5. **Dự phòng (HA):** `standby <g> ip <vip>` | `standby <g> preempt` | `ip sla` + `track`
6. **Cisco ASA:** `nameif` | `security-level` | `route outside` | `object network` (NAT) | `show xlate` | `show conn`
7. **Kiểm tra:** `show ip int br` | `show vlan brief` | `show int trunk` | `show ip route` | `show ip ospf neighbor` | `show standby brief`