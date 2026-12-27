# SỔ TAY LỆNH CẤU HÌNH MẠNG CISCO

## Switch Layer 2 · Router · Core Switch Layer 3 · Firewall ASA · Dự phòng · Kiểm tra sự cố

> **Phạm vi:** Tài liệu tra cứu thực hành cho Cisco Packet Tracer và các
> thiết bị Cisco IOS/IOS-XE/ASA phổ biến. Cú pháp có thể khác theo
> model, phiên bản phần mềm và license. Luôn kiểm tra `?` và tài liệu
> đúng nền tảng trước khi áp dụng vào thiết bị thật.

------------------------------------------------------------------------

## Mục lục

1.  [CLI và cấu hình cơ bản](#1-cli-và-cấu-hình-cơ-bản)
2.  [Switch Layer 2](#2-switch-layer-2)
3.  [Router](#3-router)
4.  [Core Switch Layer 3](#4-core-switch-layer-3)
5.  [Firewall Cisco ASA](#5-firewall-cisco-asa)
6.  [Dự phòng và tính sẵn sàng cao](#6-dự-phòng-và-tính-sẵn-sàng-cao)
7.  [Cấu hình mở rộng](#7-cấu-hình-mở-rộng)
8.  [Bảng lệnh show tra cứu nhanh](#8-bảng-lệnh-show-tra-cứu-nhanh)
9.  [Kiểm tra và xử lý sự cố](#9-kiểm-tra-và-xử-lý-sự-cố)
10. [Viết tắt CLI](#10-viết-tắt-cli)
11. [Bảng tra cứu theo chức năng](#11-bảng-tra-cứu-theo-chức-năng)
12. [Quy trình triển khai mạng doanh nghiệp
    mẫu](#12-quy-trình-triển-khai-mạng-doanh-nghiệp-mẫu)

------------------------------------------------------------------------

# 1. CLI và cấu hình cơ bản

## 1.1. Các chế độ CLI

  --------------------------------------------------------------------------
  Chế độ                  Dấu nhắc thường gặp        Mục đích
  ----------------------- -------------------------- -----------------------
  User EXEC               `Switch>`                  Kiểm tra cơ bản, lệnh
                                                     hạn chế

  Privileged EXEC         `Switch#`                  Xem trạng thái, lưu cấu
                                                     hình, vào cấu hình

  Global Configuration    `Switch(config)#`          Cấu hình toàn thiết bị

  Interface Configuration `Switch(config-if)#`       Cấu hình một cổng

  Line Configuration      `Switch(config-line)#`     Cấu hình Console/VTY

  Router Configuration    `Router(config-router)#`   Cấu hình giao thức định
                                                     tuyến

  VLAN Configuration      `Switch(config-vlan)#`     Cấu hình VLAN
  --------------------------------------------------------------------------

## 1.2. Chuyển đổi chế độ

``` text
enable                  ! User EXEC -> Privileged EXEC
disable                 ! Quay về User EXEC
configure terminal      ! Privileged -> Global Configuration
exit                    ! Lùi một cấp
end                     ! Thoát về Privileged EXEC
Ctrl+Z                  ! Cách khác để thoát về Privileged EXEC
?                       ! Trợ giúp theo vị trí con trỏ
```

Trong chế độ cấu hình, dùng `do` để chạy lệnh EXEC mà không cần thoát
chế độ:

``` text
Switch(config)# do show ip interface brief
```

## 1.3. Cấu hình ban đầu

Ví dụ cấu hình tên và mật khẩu:

``` text
enable
configure terminal
hostname SW1
enable secret <MAT_KHAU_ENABLE>

line console 0
 password <MAT_KHAU_CONSOLE>
 login
 logging synchronous
 exit

username admin privilege 15 secret <MAT_KHAU_ADMIN>

ip domain-name lab.local
crypto key generate rsa
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
 exec-timeout 10 0
 exit

service password-encryption
end
copy running-config startup-config
```

  -----------------------------------------------------------------------
  Lệnh                                Ý nghĩa
  ----------------------------------- -----------------------------------
  `hostname SW1`                      Đặt tên thiết bị

  `enable secret ...`                 Mật khẩu vào chế độ đặc quyền; ưu
                                      tiên hơn `enable password`

  `username ... secret ...`           Tạo tài khoản cục bộ

  `line console 0`                    Cấu hình truy cập Console

  `line vty 0 4`                      Cấu hình các phiên truy cập từ xa;
                                      số line tùy thiết bị

  `login local`                       Xác thực bằng tài khoản cục bộ

  `transport input ssh`               Chỉ cho phép SSH trên line đó

  `logging synchronous`               Hạn chế thông báo log chen ngang
                                      lúc nhập lệnh

  `exec-timeout 10 0`                 Ngắt phiên nhàn rỗi sau 10 phút

  `service password-encryption`       Che/mã hóa yếu các mật khẩu dạng
                                      plaintext trong cấu hình; không
                                      thay thế `secret` mạnh

  `crypto key generate rsa`           Tạo khóa RSA phục vụ SSH; kích
                                      thước khóa tùy phiên bản
  -----------------------------------------------------------------------

**Lưu ý bảo mật:** Không dùng mật khẩu ví dụ trong môi trường thật. Ưu
tiên `secret`, SSH thay Telnet, mật khẩu mạnh và giới hạn IP quản trị
bằng ACL.

## 1.4. Lưu, xem và xóa cấu hình

``` text
show running-config
show startup-config
copy running-config startup-config
write memory
erase startup-config
reload
```

-   `running-config`: cấu hình hiện đang hoạt động trong RAM.
-   `startup-config`: cấu hình được nạp khi khởi động.
-   `copy running-config startup-config` hoặc `write memory`: lưu cấu
    hình hiện tại.
-   `erase startup-config`: xóa cấu hình khởi động. Cần hiểu hậu quả
    trước khi chạy.
-   `reload`: khởi động lại thiết bị; có thể làm gián đoạn mạng.

## 1.5. Chọn interface và cấu hình nhiều cổng

``` text
configure terminal
interface gigabitEthernet 0/1
 description Uplink_to_Router
 shutdown
 no shutdown
exit

interface range fastEthernet 0/1-10
 description USER_PORTS
 no shutdown
exit
```

Tên cổng thay đổi theo thiết bị, ví dụ `Fa0/1`, `Gi0/1`, `Gi1/0/1`,
`Te1/1/1`.

------------------------------------------------------------------------

# 2. Switch Layer 2

Switch Layer 2 chuyển frame dựa trên địa chỉ MAC. VLAN chia switch thành
các miền quảng bá logic riêng biệt. Muốn các VLAN liên lạc với nhau cần
thiết bị Layer 3 định tuyến.

## 2.1. Cấu hình Access Port

Ví dụ gán cổng Fa0/1 cho PC thuộc VLAN 10:

``` text
configure terminal
vlan 10
 name USERS
exit

interface fastEthernet 0/1
 description PC_USER_01
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
exit
```

-   `switchport mode access`: cố định cổng ở chế độ access.
-   `switchport access vlan 10`: đưa cổng vào VLAN 10.
-   `spanning-tree portfast`: cho cổng kết nối thiết bị đầu cuối chuyển
    nhanh sang forwarding. Không bật tùy tiện trên cổng nối switch.
-   `no shutdown`: bật cổng.

## 2.2. Cấu hình nhiều VLAN và nhiều cổng

``` text
configure terminal
vlan 10
 name USERS
vlan 20
 name SERVERS
vlan 30
 name GUEST
exit

interface range fastEthernet 0/1-12
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
exit

interface range fastEthernet 0/13-18
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
exit
```

Xóa VLAN:

``` text
configure terminal
no vlan 30
```

Chỉ xóa VLAN khi chắc chắn không còn cổng/dịch vụ cần VLAN đó. Cú pháp
xóa VLAN và cách lưu VLAN database có thể khác theo dòng switch.

## 2.3. Cấu hình Trunk

Trunk mang lưu lượng của nhiều VLAN giữa switch với switch, hoặc switch
với router-on-a-stick:

``` text
interface gigabitEthernet 0/1
 description TRUNK_TO_CORE
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport trunk native vlan 999
 no shutdown
exit
```

  ------------------------------------------------------------------------------
  Lệnh                                       Chức năng
  ------------------------------------------ -----------------------------------
  `switchport mode trunk`                    Cố định cổng ở chế độ trunk

  `switchport trunk allowed vlan 10,20,30`   Chỉ cho phép các VLAN liệt kê

  `switchport trunk allowed vlan add 40`     Thêm VLAN 40 vào danh sách hiện tại
                                             trên nền tảng hỗ trợ

  `switchport trunk native vlan 999`         Đặt native VLAN; frame native
                                             thường không gắn tag

  `switchport nonegotiate`                   Tắt DTP negotiation trên nền tảng
                                             hỗ trợ
  ------------------------------------------------------------------------------

Hai đầu trunk cần thống nhất native VLAN và danh sách VLAN được phép.
Một số switch yêu cầu cấu hình encapsulation trước đây; nhiều model hiện
đại chỉ hỗ trợ 802.1Q.

## 2.4. Port Security

Giới hạn số MAC được học trên cổng access:

``` text
interface fastEthernet 0/5
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 no shutdown
exit
```

Các chế độ vi phạm thường gặp:

-   `shutdown`: đưa cổng vào trạng thái error-disabled.
-   `restrict`: loại frame vi phạm, tăng bộ đếm và thường ghi log.
-   `protect`: loại frame vi phạm nhưng ít thông báo hơn.

Kiểm tra và phục hồi:

``` text
show port-security
show port-security interface fastEthernet 0/5
show interfaces status
```

Nếu cổng error-disabled do vi phạm, xử lý nguyên nhân trước rồi mới phục
hồi:

``` text
interface fastEthernet 0/5
 shutdown
 no shutdown
```

## 2.5. IP quản trị cho Switch Layer 2

Switch Layer 2 thường dùng SVI để quản trị, không phải gateway định
tuyến cho các máy trạm:

``` text
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.10.1
```

-   `192.168.10.2`: IP quản trị của switch.
-   `192.168.10.1`: gateway để switch quản trị đi ra subnet khác.
-   VLAN SVI phải tồn tại và có điều kiện hoạt động phù hợp (VLAN hoạt
    động, có cổng Layer 2 up/forwarding trong VLAN trên nhiều dòng
    switch).

Không nhầm `ip default-gateway` trên switch Layer 2 với `ip route` trên
thiết bị đang định tuyến.

## 2.6. STP cơ bản trên Switch

``` text
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
```

Trên cổng nối PC:

``` text
interface range fastEthernet 0/1-20
 spanning-tree portfast
 spanning-tree bpduguard enable
```

-   STP ngăn vòng lặp Layer 2.
-   Root Bridge là điểm tham chiếu của cây spanning-tree.
-   `root primary`/`root secondary` là macro đặt priority phù hợp; kiểm
    tra kết quả thực tế bằng `show spanning-tree`.
-   BPDU Guard thường dùng trên cổng edge/PortFast; nhận BPDU có thể
    khiến cổng bị error-disabled.

## 2.7. Lệnh kiểm tra Switch Layer 2

``` text
show vlan brief
show interfaces status
show interfaces trunk
show interfaces fastEthernet 0/1 switchport
show mac address-table
show mac address-table dynamic
show spanning-tree
show spanning-tree root
show port-security
show ip interface brief
show running-config
```

------------------------------------------------------------------------

# 3. Router

Router chuyển tiếp packet giữa các mạng IP dựa trên bảng định tuyến.

## 3.1. Cấu hình IP interface

``` text
configure terminal
hostname R1

interface gigabitEthernet 0/0
 description LAN
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface gigabitEthernet 0/1
 description TO_FIREWALL
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit
```

Các lệnh quan trọng:

-   `ip address IP MASK`: đặt IPv4 và subnet mask.
-   `no shutdown`: bật interface.
-   `shutdown`: tắt interface.
-   `description`: ghi chú mục đích cổng.
-   `no ip address`: gỡ địa chỉ IPv4 khỏi interface.
-   `ip address dhcp`: nhận IPv4 qua DHCP trên các interface/nền tảng hỗ
    trợ.

## 3.2. Static Route và Default Route

Cú pháp:

``` text
ip route <NETWORK> <MASK> <NEXT_HOP | EXIT_INTERFACE> [AD]
```

Ví dụ R1 muốn tới mạng `192.168.20.0/24` qua R2 `10.0.0.2`:

``` text
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

Default Route:

``` text
ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

Xóa route:

``` text
no ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

Router ưu tiên route theo nguyên tắc longest-prefix match trước;
Administrative Distance dùng để chọn giữa các nguồn route có cùng
prefix/độ dài phù hợp. Không nên hiểu đơn giản rằng AD luôn được xét
trước độ dài prefix.

## 3.3. Floating Static Route

Tạo tuyến dự phòng có AD cao hơn tuyến chính:

``` text
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 0.0.0.0 0.0.0.0 198.51.100.1 10
```

Tuyến đầu có AD mặc định 1; tuyến thứ hai có AD 10 nên chỉ được chọn khi
tuyến tốt hơn không còn trong bảng định tuyến.

**Giới hạn:** Nếu next-hop vẫn reachable ở lớp liên kết nhưng kết nối
phía xa bị lỗi, static route có thể vẫn tồn tại. Dùng IP SLA/Object
Tracking hoặc giao thức định tuyến có khả năng phát hiện sự cố phù hợp.

## 3.4. OSPF cơ bản

Ví dụ R1 có LAN `192.168.10.0/24` và link tới R2 `10.0.0.0/30`:

``` text
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 passive-interface gigabitEthernet 0/0
exit
```

R2 cần cấu hình OSPF tương thích, ví dụ Router ID `2.2.2.2` và khai báo
các mạng kết nối:

``` text
router ospf 1
 router-id 2.2.2.2
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 passive-interface gigabitEthernet 0/0
exit
```

  -----------------------------------------------------------------------
  Lệnh                                Ý nghĩa
  ----------------------------------- -----------------------------------
  `router ospf 1`                     Tạo/chọn tiến trình OSPF cục bộ

  `router-id`                         Đặt Router ID

  `network ... wildcard area 0`       Chọn interface có địa chỉ khớp để
                                      tham gia OSPF trong area

  `passive-interface`                 Không gửi Hello OSPF ra interface
                                      đó nhưng vẫn có thể quảng bá mạng
                                      theo cấu hình

  `no passive-interface`              Bật trao đổi OSPF trên interface

  `default-information originate`     Quảng bá default route nếu điều
                                      kiện route phù hợp được đáp ứng
  -----------------------------------------------------------------------

Wildcard mask là phần đảo bit của subnet mask: `/24` tương ứng
`0.0.0.255`; `/30` tương ứng `0.0.0.3`.

Kiểm tra:

``` text
show ip ospf neighbor
show ip ospf interface brief
show ip protocols
show ip route ospf
```

## 3.5. Router-on-a-Stick

Một interface vật lý Router có nhiều subinterface, mỗi subinterface làm
gateway cho một VLAN.

Ví dụ VLAN 10 và VLAN 20:

``` text
interface gigabitEthernet 0/0
 no shutdown
exit

interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
```

Cổng switch nối Router phải là trunk và cho phép VLAN 10,20:

``` text
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
```

Gateway PC VLAN 10 là `192.168.10.1`; gateway PC VLAN 20 là
`192.168.20.1`.

## 3.6. DHCP Server trên Router

``` text
ip dhcp excluded-address 192.168.10.1 192.168.10.20

ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
 domain-name lab.local
exit
```

  Lệnh                         Ý nghĩa
  ---------------------------- ---------------------------------
  `ip dhcp excluded-address`   Loại trừ địa chỉ không được cấp
  `ip dhcp pool`               Tạo pool
  `network`                    Khai báo subnet cấp phát
  `default-router`             Gateway gửi cho client
  `dns-server`                 DNS gửi cho client

Kiểm tra:

``` text
show ip dhcp binding
show ip dhcp pool
show ip dhcp server statistics
```

## 3.7. DHCP Relay

Khi DHCP Server nằm ở mạng khác, đặt helper trên interface Layer 3 nhận
broadcast DHCP từ client:

``` text
interface vlan 10
 ip helper-address 192.168.100.10
```

Hoặc trên Router:

``` text
interface gigabitEthernet 0/0.10
 ip helper-address 192.168.100.10
```

Địa chỉ `192.168.100.10` là DHCP Server. Đảm bảo có đường đi hai chiều
và DHCP scope phù hợp.

## 3.8. NAT/PAT trên Router

Ví dụ mạng trong `192.168.10.0/24`, G0/0 hướng LAN, G0/1 hướng ISP:

``` text
access-list 1 permit 192.168.10.0 0.0.0.255

interface gigabitEthernet 0/0
 ip nat inside
exit

interface gigabitEthernet 0/1
 ip nat outside
exit

ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```

-   `ip nat inside`: đánh dấu phía trong.
-   `ip nat outside`: đánh dấu phía ngoài.
-   ACL xác định địa chỉ nguồn được NAT.
-   `overload`: PAT, nhiều máy dùng chung địa chỉ IP ngoài và phân biệt
    bằng số cổng.

NAT tĩnh ví dụ:

``` text
ip nat inside source static 192.168.10.100 203.0.113.10
```

Lệnh NAT cụ thể phụ thuộc topology và địa chỉ ISP được cấp. Không cấu
hình IP public giả định trên mạng thật.

Kiểm tra:

``` text
show ip nat translations
show ip nat statistics
```

## 3.9. ACL trên Router

### Standard ACL

Standard ACL chủ yếu lọc theo địa chỉ IPv4 nguồn:

``` text
access-list 10 permit 192.168.10.0 0.0.0.255
access-list 10 deny any

interface gigabitEthernet 0/0
 ip access-group 10 in
```

### Extended ACL

Extended ACL có thể lọc theo nguồn, đích, giao thức và cổng:

``` text
ip access-list extended BLOCK_WEB
 deny tcp host 192.168.10.10 host 192.168.20.100 eq 80
 deny tcp host 192.168.10.10 host 192.168.20.100 eq 443
 permit ip any any
exit

interface gigabitEthernet 0/0
 ip access-group BLOCK_WEB in
```

Từ khóa thường gặp:

  -----------------------------------------------------------------------
  Từ khóa                             Ý nghĩa
  ----------------------------------- -----------------------------------
  `permit`                            Cho phép

  `deny`                              Từ chối

  `host 192.0.2.1`                    Một host cụ thể

  `any`                               Mọi địa chỉ

  `eq 80`                             Cổng bằng 80

  `gt 1000`                           Cổng lớn hơn 1000

  `lt 1024`                           Cổng nhỏ hơn 1024

  `neq 22`                            Cổng khác 22

  `established`                       Điều kiện TCP dựa trên ACK/RST;
                                      không thay thế firewall stateful
  -----------------------------------------------------------------------

ACL được xét từ trên xuống, dừng ở dòng khớp đầu tiên. Cuối ACL có
implicit deny. Vì vậy, nếu muốn cho phép lưu lượng còn lại, cần dòng
`permit` phù hợp.

Áp dụng: - `ip access-group NAME in`: lọc packet đi vào interface. -
`ip access-group NAME out`: lọc packet đi ra interface. -
`no ip access-group NAME in`: gỡ ACL khỏi chiều vào.

Kiểm tra:

``` text
show access-lists
show ip interface
show running-config
```

## 3.10. SSH trên Router

``` text
hostname R1
ip domain-name lab.local
username admin privilege 15 secret <MAT_KHAU>
crypto key generate rsa
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
 exec-timeout 10 0
```

Có thể giới hạn nguồn SSH bằng ACL VTY:

``` text
access-list 20 permit 192.168.10.50
line vty 0 4
 access-class 20 in
```

------------------------------------------------------------------------

# 4. Core Switch Layer 3

Core Switch Layer 3 tập trung kết nối các switch access và thực hiện
định tuyến giữa VLAN bằng SVI. Nó có thể kết nối Firewall/Router bằng
routed port.

## 4.1. Bật định tuyến Layer 3

``` text
configure terminal
hostname CSW1
ip routing
```

`ip routing` bật khả năng định tuyến IPv4. Nếu chưa bật, switch có thể
có SVI quản trị nhưng không định tuyến IPv4 giữa các VLAN như mong muốn.

## 4.2. Tạo VLAN và SVI làm Gateway

``` text
vlan 10
 name USERS
vlan 20
 name SERVERS
exit

interface vlan 10
 description GATEWAY_USERS
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface vlan 20
 description GATEWAY_SERVERS
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
```

PC VLAN 10 dùng gateway `192.168.10.1`; PC VLAN 20 dùng gateway
`192.168.20.1`. Core Switch định tuyến trực tiếp giữa hai subnet nếu
route tồn tại và không có ACL chặn.

SVI có thể ở trạng thái down nếu VLAN không tồn tại/không active hoặc
không có cổng Layer 2 phù hợp đang up và forwarding. Điều kiện chi tiết
tùy nền tảng.

## 4.3. Trunk xuống Access Switch

``` text
interface gigabitEthernet 1/0/1
 description TRUNK_TO_ASW1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
```

## 4.4. Routed Port tới Firewall/Router

``` text
interface gigabitEthernet 1/0/24
 description L3_TO_FIREWALL
 no switchport
 ip address 10.0.0.2 255.255.255.252
 no shutdown
```

`no switchport` chuyển cổng từ Layer 2 switchport thành cổng Layer 3
trên model hỗ trợ. Sau đó có thể gán IP trực tiếp.

## 4.5. Default Route và OSPF

Default Route tới Firewall:

``` text
ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

OSPF ví dụ:

``` text
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 passive-interface vlan 10
 passive-interface vlan 20
exit
```

Không phải mọi switch Layer 3/Packet Tracer đều hỗ trợ cùng tập tính
năng OSPF. Kiểm tra model và image.

## 4.6. ACL trên SVI

Ví dụ chặn VLAN 10 truy cập VLAN 20, nhưng cho phép lưu lượng khác:

``` text
ip access-list extended USERS_TO_SERVERS
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
exit

interface vlan 10
 ip access-group USERS_TO_SERVERS in
```

Cần xác định đúng hướng lưu lượng và vị trí áp ACL. Luôn kiểm tra tác
động của implicit deny.

## 4.7. EtherChannel

Ví dụ LACP gộp hai cổng giữa hai switch. Cấu hình tương thích ở cả hai
đầu:

``` text
interface range gigabitEthernet 1/0/1-2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 1 mode active
 no shutdown
exit

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
```

-   `active`: chủ động gửi LACP.
-   `passive`: chờ LACP từ đầu kia; passive/passive không hình thành
    bundle.
-   `on`: gộp tĩnh, không thương lượng; hai đầu phải được cấu hình đúng.
-   PAgP dùng `desirable`/`auto` trên thiết bị hỗ trợ.

Kiểm tra:

``` text
show etherchannel summary
show interfaces port-channel 1
```

Các cổng thành viên phải có cấu hình tương thích về Layer 2/Layer 3,
trunk/access, VLAN, speed/duplex và các thuộc tính liên quan.

## 4.8. STP trên Core Switch

Đặt CSW1 làm root cho VLAN 10 và 20:

``` text
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20 root primary
```

Đặt CSW2 làm root dự phòng:

``` text
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20 root secondary
```

Kiểm tra:

``` text
show spanning-tree
show spanning-tree vlan 10
show spanning-tree root
```

Không nhầm STP root với HSRP Active: STP quyết định đường chuyển tiếp
Layer 2; HSRP quyết định thiết bị trả lời gateway ảo Layer 3.

------------------------------------------------------------------------

# 5. Firewall Cisco ASA

> **Quan trọng:** ASA dùng cú pháp riêng, không phải Router IOS. Ví dụ
> dưới đây minh họa ASA kiểu truyền thống dùng `nameif`,
> `security-level`, ACL và object NAT. ASA phiên bản mới có thể khác một
> số lệnh. Packet Tracer chỉ mô phỏng một phần tính năng ASA.

## 5.1. Cấu hình interface và security zone

Ví dụ: - Outside: `203.0.113.2/30`, security level 0. - Inside:
`192.168.10.254/24`, security level 100. - DMZ: `192.168.20.254/24`,
security level 50.

``` text
enable
configure terminal
hostname ASA

interface gigabitEthernet 1/1
 nameif outside
 security-level 0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
exit

interface gigabitEthernet 1/2
 nameif inside
 security-level 100
 ip address 192.168.10.254 255.255.255.0
 no shutdown
exit

interface gigabitEthernet 1/3
 nameif dmz
 security-level 50
 ip address 192.168.20.254 255.255.255.0
 no shutdown
exit
```

Mức security level thường dùng: - Inside: 100. - DMZ: 50. - Outside: 0.

Theo chính sách mặc định truyền thống, lưu lượng khởi tạo từ vùng
security level cao sang thấp được cho phép, chiều ngược lại bị chặn nếu
không có chính sách phù hợp. Hành vi thực tế còn phụ thuộc ACL, NAT,
inspection, phiên bản và cấu hình hiện có.

## 5.2. Default Route

``` text
route outside 0.0.0.0 0.0.0.0 203.0.113.1
```

Cú pháp route ASA khác IOS Router: chỉ rõ tên interface, mạng đích,
mask, next-hop và có thể có AD.

## 5.3. ACL cho phép truy cập Web Server DMZ

Giả sử Web Server `192.168.20.10`, cho phép HTTP/HTTPS từ Internet:

``` text
access-list OUTSIDE_IN extended permit tcp any host 192.168.20.10 eq 80
access-list OUTSIDE_IN extended permit tcp any host 192.168.20.10 eq 443
access-group OUTSIDE_IN in interface outside
```

Khi ACL được gắn tường minh, lưu lượng không khớp permit thường bị
implicit deny. Cần tính đến địa chỉ mà ASA dùng để kiểm tra ACL theo
phiên bản và kiểu NAT; trên ASA hiện đại, ACL thường tham chiếu địa chỉ
real (địa chỉ thực) trong nhiều cấu hình NAT.

## 5.4. PAT cho mạng Inside

Ví dụ object NAT:

``` text
object network LAN_INSIDE
 subnet 192.168.10.0 255.255.255.0
 nat (inside,outside) dynamic interface
```

Cấu hình này cho phép các host thuộc mạng inside sử dụng địa chỉ của
interface outside để PAT, khi các điều kiện định tuyến/chính sách phù
hợp.

## 5.5. Static NAT cho Web Server

Ví dụ ánh xạ máy chủ `192.168.20.10` sang địa chỉ public `203.0.113.10`:

``` text
object network WEB_SERVER
 host 192.168.20.10
 nat (dmz,outside) static 203.0.113.10
```

Cần đảm bảo public IP được cấp/định tuyến tới ASA, ACL cho phép dịch vụ
cần công bố và đường đi trả về hợp lệ. NAT không tự động thay thế ACL.

## 5.6. Quản trị SSH ASA

Ví dụ theo cú pháp ASA phổ biến:

``` text
username admin password <MAT_KHAU>
aaa authentication ssh console LOCAL
crypto key generate rsa modulus 2048
ssh 192.168.10.50 255.255.255.255 inside
ssh timeout 10
```

Cú pháp tạo khóa, loại tài khoản và phương thức xác thực có thể khác
theo phiên bản ASA. Chỉ cho phép máy quản trị tin cậy truy cập.

## 5.7. ASA Active/Standby Failover --- khái niệm

Failover ASA cần hai thiết bị tương thích, kết nối failover riêng, cấu
hình interface/đường đồng bộ theo thiết kế và yêu cầu phần cứng/phần mềm
tương ứng. Cấu hình chi tiết phụ thuộc ASA model, phiên bản, license và
topology. Không nên sao chép một cấu hình failover chung vào thiết bị
thật khi chưa đối chiếu tài liệu đúng phiên bản.

Các lệnh kiểm tra thường gặp trên ASA hỗ trợ failover:

``` text
show failover
show failover state
show interface
show route
show running-config
```

Packet Tracer có thể không mô phỏng đầy đủ ASA failover/stateful
failover.

## 5.8. Lệnh kiểm tra ASA

``` text
show interface ip brief
show interface
show nameif
show route
show access-list
show nat
show xlate
show conn
show arp
show version
show running-config
```

------------------------------------------------------------------------

# 6. Dự phòng và tính sẵn sàng cao

Dự phòng không phải một lệnh đơn lẻ. Mỗi cơ chế giải quyết một loại lỗi
khác nhau.

  Cơ chế                  Chức năng chính
  ----------------------- ------------------------------------------------
  HSRP/VRRP/GLBP          Dự phòng gateway mặc định
  STP/RSTP                Ngăn loop Layer 2 và chọn đường forwarding
  EtherChannel            Gộp nhiều liên kết vật lý, chịu lỗi thành viên
  Floating Static Route   Tuyến dự phòng có AD cao hơn
  IP SLA + Track          Theo dõi khả năng tới đích và tác động route
  OSPF/EIGRP              Định tuyến động, hội tụ khi topology thay đổi
  ASA Failover            Dự phòng thiết bị firewall

## 6.1. HSRP

HSRP tạo một gateway ảo dùng chung cho các máy trạm. Hai thiết bị có IP
thật riêng, nhưng client cấu hình gateway là Virtual IP.

Ví dụ VLAN 10: - Virtual IP: `192.168.10.1`. - CSW1: `192.168.10.2`,
priority 110. - CSW2: `192.168.10.3`, priority 100.

CSW1:

``` text
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
 no shutdown
```

CSW2:

``` text
interface vlan 10
 ip address 192.168.10.3 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 100
 standby 10 preempt
 no shutdown
```

Ý nghĩa: - `standby 10`: HSRP group 10. - `standby 10 ip`: Virtual IP. -
`priority`: giá trị cao hơn được ưu tiên; mặc định thường là 100. -
`preempt`: cho phép thiết bị có priority cao hơn giành lại Active khi
phục hồi.

Theo dõi interface để giảm priority khi đường uplink hỏng:

``` text
interface vlan 10
 standby 10 track gigabitEthernet 1/0/24 20
```

Cú pháp track và khả năng theo dõi object khác nhau theo IOS/model. Cần
xác minh cú pháp trên thiết bị.

Kiểm tra:

``` text
show standby brief
show standby
```

**Lưu ý thiết kế:** HSRP chỉ dự phòng gateway ảo. Nếu đường từ cả hai
core tới Firewall/ISP có lỗi nhưng interface VLAN vẫn up, HSRP không tự
hiểu toàn bộ đường đi bị hỏng nếu không cấu hình tracking phù hợp.

## 6.2. VRRP và GLBP

-   VRRP là giao thức dự phòng gateway chuẩn mở; vai trò thường gọi
    Master/Backup.
-   GLBP vừa cung cấp gateway ảo vừa có thể phân phối tải giữa nhiều
    gateway.
-   HSRP là giao thức của Cisco, phổ biến trong môi trường Cisco.

Cú pháp và hỗ trợ phụ thuộc model/IOS. Kiểm tra tài liệu nền tảng trước
khi cấu hình; không trộn cú pháp HSRP với VRRP/GLBP.

## 6.3. STP dự phòng đường Layer 2

``` text
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
```

Switch dự phòng:

``` text
spanning-tree vlan 10 root secondary
```

STP có thể block một đường để ngăn loop. Khi đường forwarding gặp lỗi,
STP tính toán lại topology và có thể đưa đường dự phòng vào forwarding.

## 6.4. EtherChannel dự phòng thành viên

``` text
interface range gigabitEthernet 1/0/1-2
 channel-group 1 mode active
 no shutdown
exit

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```

Khi một thành viên vật lý lỗi, bundle có thể tiếp tục hoạt động qua
thành viên còn lại nếu cấu hình và số liên kết còn lại đáp ứng điều
kiện.

## 6.5. Floating Static Route kết hợp IP SLA

Ví dụ Router có đường chính ISP1 next-hop `203.0.113.1`, đường dự phòng
ISP2 next-hop `198.51.100.1`.

Cấu hình IP SLA kiểm tra đích qua đường ISP1:

``` text
ip sla 1
 icmp-echo 8.8.8.8 source-interface gigabitEthernet 0/1
 frequency 5
exit

ip sla schedule 1 life forever start-time now
```

Tạo tracking:

``` text
track 1 ip sla 1 reachability
```

Gắn tracking vào tuyến chính và cấu hình tuyến dự phòng:

``` text
ip route 0.0.0.0 0.0.0.0 203.0.113.1 track 1
ip route 0.0.0.0 0.0.0.0 198.51.100.1 10
```

Kiểm tra:

``` text
show ip sla statistics
show track
show ip route
```

**Điều kiện để hoạt động đúng:** 1. Đích SLA phải phản ánh được tình
trạng đường ISP chính. 2. Probe phải được định tuyến qua ISP chính,
không vô tình đi qua ISP dự phòng. 3. Next-hop và route dự phòng phải
hợp lệ. 4. Địa chỉ nguồn, ACL và chính sách ISP phải cho phép probe. 5.
Thời gian phát hiện và chuyển tuyến phụ thuộc frequency, timeout,
threshold và cấu hình tracking.

Không mặc định rằng ping `8.8.8.8` luôn là phép thử đầy đủ cho toàn bộ
dịch vụ Internet.

## 6.6. Dự phòng OSPF

Nếu có hai đường Layer 3 giữa các router/core, OSPF có thể chọn đường
dựa trên cost và tính toán lại khi adjacency hoặc route mất. Cần: - Địa
chỉ IP và subnet hai đầu đúng. - Area tương thích. - Hello/dead timer và
kiểu network tương thích. - Không bị ACL chặn OSPF (IP protocol 89). -
Kiểm tra neighbor và route học được.

``` text
show ip ospf neighbor
show ip ospf interface
show ip route ospf
show ip protocols
```

------------------------------------------------------------------------

# 7. Cấu hình mở rộng

## 7.1. IPv6

Bật định tuyến IPv6 trên Router hoặc Layer 3 Switch hỗ trợ:

``` text
ipv6 unicast-routing

interface gigabitEthernet 0/0
 ipv6 address 2001:DB8:10::1/64
 no shutdown
```

IPv6 static route:

``` text
ipv6 route 2001:DB8:20::/64 2001:DB8:10::2
ipv6 route ::/0 2001:DB8:10::2
```

Kiểm tra:

``` text
show ipv6 interface brief
show ipv6 route
show ipv6 neighbors
ping ipv6 2001:DB8:10::2
```

`2001:DB8::/32` là prefix dành cho tài liệu/ví dụ, không dùng làm địa
chỉ public thực tế.

## 7.2. SPAN / Port Mirroring

Sao chép lưu lượng từ Fa0/1 tới cổng giám sát Fa0/24:

``` text
monitor session 1 source interface fastEthernet 0/1 both
monitor session 1 destination interface fastEthernet 0/24
show monitor
```

Xóa phiên:

``` text
no monitor session 1
```

SPAN syntax và số session hỗ trợ phụ thuộc switch. Cổng destination
thường được dành riêng cho thiết bị giám sát; không dùng như cổng người
dùng thông thường.

## 7.3. Syslog

``` text
service timestamps log datetime msec
logging host 192.168.10.100
logging trap informational
```

`logging trap` đặt mức severity tối đa được gửi theo cách cấu hình. Kiểm
tra:

``` text
show logging
```

## 7.4. NTP

``` text
ntp server 192.168.10.100
show ntp status
show ntp associations
```

NTP giúp đồng bộ thời gian để đối chiếu log và điều tra sự cố. Cần đảm
bảo định tuyến, ACL và nguồn thời gian đáng tin cậy.

## 7.5. SNMP

Ví dụ minh họa SNMPv3 trên IOS hỗ trợ:

``` text
snmp-server group MONITOR v3 priv
snmp-server user monitor MONITOR v3 auth sha <AUTH_SECRET> priv aes 128 <PRIV_SECRET>
```

Cú pháp, thuật toán và độ dài khóa phụ thuộc phiên bản. Ưu tiên SNMPv3
thay vì community SNMPv1/v2c trên mạng thật. Giới hạn nguồn truy vấn
bằng ACL khi phù hợp.

## 7.6. DHCP Snooping

Ví dụ bật cho VLAN 10,20 và đánh dấu uplink tới DHCP Server là trusted:

``` text
ip dhcp snooping
ip dhcp snooping vlan 10,20

interface gigabitEthernet 0/1
 ip dhcp snooping trust
```

Các cổng người dùng mặc định untrusted. Chỉ trust cổng đi tới DHCP
Server hợp lệ hoặc uplink có thiết kế phù hợp. Cấu hình sai có thể khiến
client không nhận được DHCP.

## 7.7. Dynamic ARP Inspection (DAI)

``` text
ip arp inspection vlan 10,20
```

DAI thường dựa trên DHCP Snooping binding database để xác minh ARP. Cần
đánh giá host dùng IP tĩnh và cấu hình ARP ACL/trust phù hợp trước khi
bật trên mạng đang hoạt động.

## 7.8. IP Source Guard

``` text
interface fastEthernet 0/5
 ip verify source
```

Tính năng và cú pháp phụ thuộc model. Thường cần DHCP Snooping binding
hoặc cấu hình binding tĩnh tương ứng.

## 7.9. Root Guard

``` text
interface gigabitEthernet 0/2
 spanning-tree guard root
```

Root Guard ngăn switch phía ngoài cổng đó trở thành Root Bridge qua cổng
được bảo vệ. Chỉ bật trên những cổng mà thiết kế không cho phép switch
phía bên kia trở thành root.

## 7.10. 802.1X

802.1X kiểm soát truy cập mạng dựa trên xác thực supplicant với
authentication server, thường là RADIUS. Cấu hình cụ thể phụ thuộc
model, IOS và hệ thống RADIUS. Không nên áp một mẫu cấu hình duy nhất
nếu chưa biết nền tảng và phương thức EAP.

------------------------------------------------------------------------

# 8. Bảng lệnh show tra cứu nhanh

## 8.1. Lệnh chung

  Lệnh                        Công dụng
  --------------------------- ------------------------------------------
  `show running-config`       Cấu hình đang chạy
  `show startup-config`       Cấu hình lưu khởi động
  `show version`              Model, phiên bản, uptime
  `show inventory`            Thông tin phần cứng trên nền tảng hỗ trợ
  `show ip interface brief`   IP và trạng thái interface IPv4
  `show interfaces`           Chi tiết interface, lỗi, counter
  `show arp`                  Bảng ánh xạ IPv4-MAC
  `show cdp neighbors`        Thiết bị Cisco lân cận
  `show lldp neighbors`       Thiết bị lân cận qua LLDP

## 8.2. Switch

  Lệnh                           Công dụng
  ------------------------------ ----------------------------
  `show vlan brief`              VLAN và các access port
  `show interfaces status`       Trạng thái cổng
  `show interfaces trunk`        Trunk đang hoạt động
  `show interfaces switchport`   Chế độ switchport
  `show mac address-table`       Bảng MAC
  `show spanning-tree`           Trạng thái STP
  `show spanning-tree root`      Root Bridge
  `show etherchannel summary`    Trạng thái EtherChannel
  `show port-security`           Trạng thái Port Security
  `show ip interface brief`      Trạng thái SVI/IP quản trị

## 8.3. Router và Core Layer 3

  Lệnh                             Công dụng
  -------------------------------- ----------------------
  `show ip route`                  Bảng định tuyến IPv4
  `show ip route static`           Route tĩnh
  `show ip protocols`              Giao thức định tuyến
  `show ip ospf neighbor`          OSPF neighbor
  `show ip ospf interface brief`   Interface OSPF
  `show ip dhcp binding`           Lease DHCP
  `show ip dhcp pool`              DHCP pool
  `show access-lists`              ACL và hit counter
  `show ip nat translations`       Bảng NAT
  `show ip nat statistics`         Thống kê NAT
  `show standby brief`             HSRP
  `show track`                     Trạng thái tracking
  `show ip sla statistics`         Kết quả IP SLA
  `show ipv6 route`                Bảng định tuyến IPv6

## 8.4. ASA

  Lệnh                        Công dụng
  --------------------------- ---------------------------------
  `show interface ip brief`   Interface/IP
  `show nameif`               Tên interface và security level
  `show route`                Bảng định tuyến
  `show access-list`          ACL
  `show nat`                  Cấu hình NAT
  `show xlate`                Bảng dịch địa chỉ
  `show conn`                 Kết nối được theo dõi
  `show arp`                  Bảng ARP
  `show version`              Phiên bản ASA
  `show failover`             Trạng thái failover nếu hỗ trợ

------------------------------------------------------------------------

# 9. Kiểm tra và xử lý sự cố

## 9.1. Bộ công cụ kiểm tra cơ bản

``` text
ping <IP>
traceroute <IP>
show ip interface brief
show interfaces
show ip route
show arp
show mac address-table
show running-config
```

Trên PC Windows có thể dùng `ipconfig /all`, `ping`, `tracert`,
`arp -a`, `route print`.

## 9.2. Quy trình khoanh vùng theo lớp

1.  **Vật lý:** kiểm tra dây, module, nguồn, đèn link và trạng thái
    interface.
2.  **Layer 2:** kiểm tra VLAN, access port, trunk, allowed VLAN, STP,
    MAC table.
3.  **Layer 3:** kiểm tra IP/mask/gateway, SVI, route, ARP và khả năng
    ping next-hop.
4.  **Chính sách:** kiểm tra ACL, NAT, security zone và firewall state.
5.  **Ứng dụng:** kiểm tra DNS, cổng dịch vụ, máy chủ và phản hồi ứng
    dụng.

## 9.3. Tình huống thường gặp

### A. Interface down

``` text
show ip interface brief
show interfaces gigabitEthernet 0/1
```

Kiểm tra: - `administratively down`: cổng bị shutdown; dùng
`no shutdown` nếu được phép. - `down/down`: kiểm tra cáp, thiết bị đầu
kia, module và speed/duplex. - `up/down`: có thể gặp vấn đề
encapsulation, keepalive hoặc giao thức Layer 2 tùy loại interface.

### B. PC không vào đúng VLAN

``` text
show vlan brief
show interfaces fa0/1 switchport
show interfaces trunk
```

Kiểm tra access VLAN, VLAN đã tạo chưa, cổng có đúng mode không và trunk
có cho phép VLAN đó không.

### C. Trunk không mang VLAN

``` text
show interfaces trunk
show interfaces g0/1 switchport
show vlan brief
```

Kiểm tra cấu hình hai đầu, allowed VLAN, native VLAN, trạng thái STP và
VLAN tồn tại ở cả hai thiết bị.

### D. PC không nhận DHCP

Kiểm tra: 1. PC đặt DHCP hay IP tĩnh? 2. Cổng access có đúng VLAN? 3.
Trunk có mang VLAN? 4. DHCP pool có đúng network/mask? 5. Có excluded
hết dải cấp phát không? 6. Nếu DHCP Server ở subnet khác, đã có
`ip helper-address` trên gateway VLAN chưa? 7. Có DHCP Snooping chặn
phản hồi từ cổng untrusted không?

Lệnh:

``` text
show ip dhcp binding
show ip dhcp pool
show ip interface brief
show running-config
```

### E. Hai VLAN không giao tiếp

Kiểm tra: - Gateway của mỗi VLAN. - SVI có up/up không. - `ip routing`
đã bật trên Core Layer 3 chưa. - Router-on-a-stick có subinterface và
dot1Q đúng VLAN không. - Có route đến mạng đích không. - ACL có chặn
không.

``` text
show ip interface brief
show ip route
show access-lists
show interfaces trunk
```

### F. Không truy cập Internet

Kiểm tra theo thứ tự: 1. PC ping gateway. 2. Core/Router ping next-hop.
3. Bảng route có default route. 4. Firewall có route về mạng LAN. 5.
NAT/PAT có đúng inside/outside và source subnet. 6. ACL/security policy
có cho phép. 7. DNS có hoạt động; thử ping IP trước khi kết luận lỗi
DNS.

Lệnh:

``` text
show ip route
show ip nat translations
show ip nat statistics
show access-lists
```

### G. OSPF không hình thành Neighbor

Kiểm tra: - Hai đầu có kết nối IP và subnet phù hợp. - Cùng area. -
Hello/dead timer tương thích. - Authentication tương thích nếu bật. -
Không bị passive-interface. - ACL không chặn IP protocol 89. - MTU và
network type phù hợp.

``` text
show ip ospf neighbor
show ip ospf interface
show ip protocols
```

### H. HSRP không chuyển Active

Kiểm tra: - Hai thiết bị ở cùng VLAN/subnet và cùng HSRP group. -
Virtual IP giống nhau. - Priority và preempt đúng. - Hello/hold timer và
phiên bản tương thích. - Trạng thái interface/SVI. - Tracking có làm
giảm priority không.

``` text
show standby brief
show standby
show track
```

### I. EtherChannel không hình thành

Kiểm tra: - Hai đầu dùng mode tương thích. - LACP active/passive;
passive/passive không lên. - Cổng thành viên có cùng cấu hình. - Cùng
access/trunk, allowed VLAN, native VLAN và Layer 2/Layer 3 mode. - Không
có cổng bị suspended hoặc lỗi.

``` text
show etherchannel summary
show interfaces port-channel 1
```

### J. ISP chính hỏng nhưng không chuyển ISP dự phòng

Kiểm tra: - Tuyến chính có được tracking không? - IP SLA có thật sự thất
bại khi ISP chính mất không? - Probe có đi nhầm qua ISP dự phòng
không? - Route dự phòng có next-hop reachable không? - ACL/ISP có chặn
ICMP probe không?

``` text
show ip sla statistics
show track
show ip route
```

## 9.4. Lệnh debug và clear --- dùng thận trọng

``` text
terminal monitor
undebug all
show debugging
clear counters
clear arp-cache
```

-   `terminal monitor`: hiển thị log/debug trên phiên VTY ở nền tảng hỗ
    trợ.
-   `undebug all`: tắt toàn bộ debug.
-   `clear counters`: xóa bộ đếm interface; không nhất thiết làm gián
    đoạn nhưng mất dữ liệu so sánh.
-   `clear arp-cache`: xóa cache ARP; có thể gây lưu lượng ARP mới và
    ảnh hưởng ngắn hạn.
-   Các lệnh `debug` có thể tiêu thụ CPU và tạo lượng log lớn. Tránh bật
    rộng trên thiết bị sản xuất; dùng có mục tiêu và có kế hoạch tắt.

------------------------------------------------------------------------

# 10. Viết tắt CLI

  Lệnh đầy đủ                            Viết tắt thường dùng
  -------------------------------------- ----------------------
  `enable`                               `en`
  `configure terminal`                   `conf t`
  `interface`                            `int`
  `show`                                 `sh`
  `show running-config`                  `sh run`
  `show startup-config`                  `sh start`
  `show ip interface brief`              `sh ip int br`
  `show ip route`                        `sh ip route`
  `no shutdown`                          `no shut`
  `shutdown`                             `shut`
  `copy running-config startup-config`   `copy run start`
  `write memory`                         `wr`
  `exit`                                 `ex`

CLI chỉ chấp nhận viết tắt khi chuỗi nhập đủ để phân biệt duy nhất một
lệnh trong ngữ cảnh hiện tại. Dùng `?` để kiểm tra.

------------------------------------------------------------------------

# 11. Bảng tra cứu theo chức năng

  Nhu cầu                 Lệnh/cụm lệnh chính                Thiết bị thường dùng
  ----------------------- ---------------------------------- ---------------------------
  Vào chế độ cấu hình     `enable`, `configure terminal`     Tất cả IOS
  Đặt tên                 `hostname`                         IOS, ASA có cú pháp riêng
  Đặt IP interface        `ip address`                       Router, Core L3, SVI
  Bật/tắt cổng            `no shutdown`, `shutdown`          IOS, ASA
  Tạo VLAN                `vlan <ID>`                        Switch
  Gán access VLAN         `switchport access vlan <ID>`      Switch L2/L3
  Tạo trunk               `switchport mode trunk`            Switch
  Gateway VLAN            `interface vlan`, `ip address`     Core L3
  Bật định tuyến          `ip routing`                       Core L3
  Static route            `ip route`                         Router, Core L3
  OSPF                    `router ospf`                      Router, Core L3
  DHCP pool               `ip dhcp pool`                     Router/thiết bị hỗ trợ
  DHCP relay              `ip helper-address`                Router, Core L3
  ACL IOS                 `access-list`, `ip access-group`   Router, Core L3
  NAT IOS                 `ip nat inside/outside`            Router
  ACL ASA                 `access-list`, `access-group`      ASA
  NAT ASA                 `object network`, `nat`            ASA
  Gateway dự phòng        `standby`                          HSRP-capable Router/Core
  Chống loop              `spanning-tree`                    Switch
  Gộp liên kết            `channel-group`                    Switch
  Theo dõi đường truyền   `ip sla`, `track`                  IOS hỗ trợ
  Kiểm tra IP/cổng        `show ip interface brief`          IOS
  Kiểm tra route          `show ip route`                    Router/Core
  Kiểm tra VLAN           `show vlan brief`                  Switch
  Kiểm tra trunk          `show interfaces trunk`            Switch
  Kiểm tra HSRP           `show standby brief`               HSRP device

------------------------------------------------------------------------

# 12. Quy trình triển khai mạng doanh nghiệp mẫu

## 12.1. Sơ đồ logic

``` text
                 ISP 1                 ISP 2
                   |                     |
                  R1                    R2
                   \                     /
                    \                   /
                     +---- Firewall ---+
                              |
                       Core Switch Pair
                       CSW1       CSW2
                         \         /
                          \       /
                         Access Switch
                         /          \
                      PC VLAN10   Server VLAN20
```

Đây là sơ đồ logic minh họa. Trong triển khai thực tế, cần xác định rõ
thiết bị nào kết nối trực tiếp với thiết bị nào, link Layer 2 hay Layer
3, và vị trí chạy HSRP/OSPF/NAT. Không tự suy ra cấu hình vật lý chỉ từ
sơ đồ khái quát.

## 12.2. Bảng địa chỉ mẫu

  Thiết bị/interface   Địa chỉ             Mục đích
  -------------------- ------------------- ---------------
  CSW1 SVI VLAN 10     `192.168.10.2/24`   IP thật CSW1
  CSW2 SVI VLAN 10     `192.168.10.3/24`   IP thật CSW2
  HSRP VLAN 10         `192.168.10.1/24`   Gateway ảo
  CSW1 SVI VLAN 20     `192.168.20.2/24`   IP thật CSW1
  CSW2 SVI VLAN 20     `192.168.20.3/24`   IP thật CSW2
  HSRP VLAN 20         `192.168.20.1/24`   Gateway ảo
  CSW1--Firewall       `10.0.0.2/30`       Ví dụ link L3
  Firewall phía Core   `10.0.0.1/30`       Ví dụ link L3

Các IP trên là ví dụ tài liệu, không phải địa chỉ cần dùng trên mạng
thật. Một thiết kế hai core thường cần link Layer 3 riêng, định
tuyến/first-hop redundancy và đường đi trả về được thiết kế nhất quán.

## 12.3. Cấu hình Access Switch

``` text
enable
configure terminal
hostname ASW1

vlan 10
 name USERS
vlan 20
 name SERVERS
exit

interface range fastEthernet 0/1-12
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface range fastEthernet 0/13-18
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface gigabitEthernet 0/1
 description UPLINK_TO_CORE
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
exit

end
copy running-config startup-config
```

## 12.4. Cấu hình Core Switch Layer 3 đơn giản

Ví dụ cấu hình CSW1 làm gateway HSRP Active ưu tiên cho VLAN 10:

``` text
enable
configure terminal
hostname CSW1
ip routing

vlan 10
 name USERS
vlan 20
 name SERVERS
exit

interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
 no shutdown
exit

interface vlan 20
 ip address 192.168.20.2 255.255.255.0
 standby 20 ip 192.168.20.1
 standby 20 priority 110
 standby 20 preempt
 no shutdown
exit

interface gigabitEthernet 1/0/1
 description TRUNK_TO_ACCESS
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
exit

end
copy running-config startup-config
```

CSW2 dùng IP thật `.3` cho từng SVI, cùng Virtual IP, priority thấp hơn,
ví dụ 100. Trong thiết kế đầy đủ, có thể chia vai trò STP root và HSRP
Active theo VLAN để phân phối tải, nhưng phải bảo đảm đường đi Layer
2/Layer 3 hợp lý.

## 12.5. Cấu hình route từ Core tới Firewall

Nếu Core có routed port tới Firewall:

``` text
interface gigabitEthernet 1/0/24
 no switchport
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

Firewall cần route ngược về các subnet nội bộ qua Core:

``` text
route inside 192.168.10.0 255.255.255.0 10.0.0.2
route inside 192.168.20.0 255.255.255.0 10.0.0.2
```

Tên interface ASA phải khớp với `nameif` đã cấu hình. Nếu có hai Core,
thiết kế next-hop/HSRP/routing phải được xác định cụ thể; không mặc định
một next-hop đơn lẻ sẽ dự phòng được cả hai core.

## 12.6. Checklist nghiệm thu

### Layer 2

-   [ ] VLAN được tạo đúng trên các switch liên quan.
-   [ ] Access port thuộc đúng VLAN.
-   [ ] Trunk up và cho phép đúng VLAN.
-   [ ] Native VLAN thống nhất.
-   [ ] STP root đúng theo thiết kế.
-   [ ] EtherChannel hình thành nếu có cấu hình.

### Layer 3

-   [ ] SVI up/up.
-   [ ] IP/mask/gateway của PC đúng.
-   [ ] `ip routing` bật trên Core L3.
-   [ ] Có route tới các mạng cần thiết.
-   [ ] Có route trả về.
-   [ ] OSPF neighbor full nếu sử dụng OSPF.

### Security

-   [ ] ACL đặt đúng interface và đúng chiều.
-   [ ] Có permit cần thiết trước implicit deny.
-   [ ] NAT đúng subnet và đúng hướng.
-   [ ] ASA có route, ACL và NAT phù hợp.
-   [ ] SSH chỉ mở cho nguồn quản trị tin cậy.

### High Availability

-   [ ] HSRP Active/Standby đúng.
-   [ ] Preempt/priority/track đúng mục tiêu.
-   [ ] STP có đường dự phòng.
-   [ ] EtherChannel chịu lỗi khi mất một thành viên.
-   [ ] IP SLA phát hiện đúng sự cố ISP.
-   [ ] Đã kiểm thử failover và failback có kiểm soát.

### Lưu cấu hình

``` text
copy running-config startup-config
```

------------------------------------------------------------------------

## Phụ lục A. 25 lệnh nên nhớ trước tiên

    STT Lệnh                              Ghi nhớ
  ----- --------------------------------- -------------------------
      1 `enable`                          Vào đặc quyền
      2 `configure terminal`              Vào cấu hình
      3 `hostname`                        Đặt tên
      4 `enable secret`                   Mật khẩu đặc quyền
      5 `username ... secret ...`         Tạo tài khoản
      6 `interface`                       Chọn cổng
      7 `ip address`                      Gán IP
      8 `no shutdown`                     Bật cổng
      9 `vlan`                            Tạo VLAN
     10 `switchport mode access`          Cổng access
     11 `switchport access vlan`          Gán VLAN
     12 `switchport mode trunk`           Cổng trunk
     13 `switchport trunk allowed vlan`   VLAN được phép
     14 `interface vlan`                  Tạo/chọn SVI
     15 `ip routing`                      Bật định tuyến L3
     16 `no switchport`                   Chuyển sang routed port
     17 `ip route`                        Static route
     18 `router ospf`                     Cấu hình OSPF
     19 `access-list`                     Tạo ACL
     20 `ip access-group`                 Gắn ACL IOS
     21 `ip nat inside`                   Đánh dấu NAT inside
     22 `ip nat outside`                  Đánh dấu NAT outside
     23 `standby`                         Cấu hình HSRP
     24 `show ip interface brief`         Kiểm tra interface
     25 `show ip route`                   Kiểm tra route

## Phụ lục B. Phân biệt những cặp lệnh dễ nhầm

  -----------------------------------------------------------------------
  Lệnh                                Khác biệt
  ----------------------------------- -----------------------------------
  `ip address`                        Gán IP cho interface Layer 3

  `ip default-gateway`                Gateway quản trị cho switch Layer 2
                                      khi không định tuyến

  `ip route`                          Thêm tuyến vào bảng định tuyến

  `ip routing`                        Bật chức năng định tuyến IPv4 trên
                                      Layer 3 Switch

  `switchport access vlan`            Gán một cổng access vào VLAN

  `switchport mode trunk`             Cho phép trunk mang nhiều VLAN

  `encapsulation dot1Q`               Gắn/nhận VLAN tag trên subinterface
                                      Router

  `ip helper-address`                 Relay DHCP và một số UDP broadcast
                                      được cấu hình

  `access-list`                       Tạo quy tắc lọc

  `ip access-group`                   Áp ACL IOS lên interface Router/L3

  `access-group`                      Áp ACL ASA lên interface

  `standby`                           HSRP gateway redundancy

  `spanning-tree`                     Ngăn loop Layer 2

  `channel-group`                     Gộp liên kết vật lý

  `no switchport`                     Chuyển cổng switch thành routed
                                      port
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Ghi chú cuối

1.  Các lệnh trong tài liệu là bộ lệnh học tập/tra cứu, không phải cấu
    hình mẫu có thể áp nguyên xi lên mọi thiết bị.
2.  Packet Tracer mô phỏng một tập con tính năng; một số lệnh IOS/ASA
    nâng cao có thể không được hỗ trợ.
3.  Cú pháp ASA thay đổi theo phiên bản; luôn kiểm tra tài liệu đúng
    phiên bản ASA.
4.  Trước khi thay đổi thiết bị đang hoạt động, lưu cấu hình, ghi nhận
    trạng thái ban đầu và chuẩn bị phương án rollback.
5.  Khi không chắc cú pháp, dùng `?` trong CLI hoặc tra cứu command
    reference chính thức của đúng model và phiên bản.
