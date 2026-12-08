# NET-330 Final Pt.1
## Lab Description:
For the final assignment, we created a network for a hospital, configuring connectivity for three main campuses for the hospital.

## Subnet Table
| **VLAN NUM** | **VLAN NAME** | **IP ADDRESS** | **CIDR** | **SUBNET MASK** | **WILDCARD** | **GATEWAY** |
| -------- | --------- | ---------- | ---- | ----------- | -------- | ------- |
| 10 | Clinic | 172.16.1.0 | /22 | 255.255.252.0 | 0.0.3.255 | 172.16.1.1 |
| 20 | Guest | 172.16.5.0 | /22 | 255.255.252.0 | 0.0.3.255 | 172.16.5.1 |
| 30 | Building Control | 172.16.9.0 | /23 | 255.255.254.0 | 0.0.1.255 | 172.16.9.1 |
| 40 | Backbone | 172.16.11.0 | /24 | 255.255.255.0 | 0.0.0.255 | 172.16.11.1 |
| 50 | Psych | 172.16.12.0 | /24 | 255.255.255.0 | 0.0.0.255 | 172.16.12.1 |
| 60 | Counseling | 172.16.13.0 | /24 | 255.255.255.0 | 0.0.0.255 | 172.16.13.1 |
| 70 | Prod | 172.16.14.0 | /24 | 255.255.255.0 | 0.0.0.255 | 172.16.14.1 |
| 80 | Dev | 172.16.15.0 | /24 | 255.255.255.0 | 0.0.0.255 | 172.16.15.1 |
| 90 | Health Records | 172.16.16.0 | /24 | 255.255.255.0 | 0.0.0.255 | 172.16.16.1 |

## Network Diagram
<img width="1237" height="832" alt="image" src="https://github.com/user-attachments/assets/f0e6791f-38ff-4a95-945b-9558044636fe" />

## Useful Commands:
#### ISP
```
interface g0/0
ip address 152.16.10.1 255.255.255.252
no shutdown
interface loopback 0
ip address 8.8.8.8 255.255.255.255
```

#### MAIN BORDER
```
interface g0/0
ip address 152.16.10.2 255.255.255.252
no shutdown
interface g0/1
ip address 172.16.11.1 255.255.255.0
no shutdown

enable
conf t
interface g0/0
ip nat outside
interface g0/1
ip nat inside
exit
router ospf 1
router-id 1.1.1.1
network 172.16.10.0 0.0.0.255 area 0
default-information originate
ip route 0.0.0.0 0.0.0.0 152.16.10.1
interface g0/1
ip ospf 1 area 0
```

#### WEST DIST MLSW
```
vlan 10
name clinic
vlan 20
name guest
vlan 30
name building-control
vlan 40
name backbone
vlan 60
name counseling
interface vlan 40
ip address 172.16.11.3 255.255.255.0
no shutdown
interface vlan 60
ip address 172.16.13.1 255.255.255.0
no shutdown

enable
conf t
interface fa0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
interface fa0/2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,60

enable
conf t
router ospf 1
router-id 2.2.2.2
network 172.16.11.0 0.0.0.255 area 0
network 172.16.13.0 0.0.0.255 area 0
interface vlan 40
ip ospf 1 area 0
```

#### CENTRAL DIST MLSW
```
enable
conf t
hostname Main-Central-Dist
ip routing
vtp mode transparent
vlan 10
name clinic
vlan 20
name guest
vlan 30
name building-control
vlan 40
name backbone
vlan 70
name prod
vlan 80
name dev
vlan 90
name health-records
interface vlan 40
ip address 172.16.11.2 255.255.255.0
no shutdown
interface vlan 10
ip address 172.16.1.1 255.255.255.0
no shutdown
interface vlan 20
ip address 172.16.5.1 255.255.255.0
no shutdown
interface vlan 30
ip address 172.16.9.1 255.255.255.0
no shutdown
interface vlan 70
ip address 172.16.14.1 255.255.255.0
no shutdown
interface vlan 80
ip address 172.16.15.1 255.255.255.0
no shutdown
interface vlan 90
ip address 172.16.16.1 255.255.255.0
no shutdown

enable 
conf t
interface fa0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
interface fa0/2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30
interface fa0/3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 70,80,90

enable
conf t
router ospf 1
router-id 3.3.3.3
network 172.16.0.0 0.0.0.255 area 0
interface vlan 40
ip ospf 1 area 0
```

#### EAST DIST MLSW
```
enable
conf t
hostname Main-East-Dist
ip routing
vtp mode transparent
vlan 10
name clinic
vlan 20
name guest
vlan 30
name building-control
vlan 40
name backbone
vlan 50
name psych
interface vlan 40
ip address 172.16.11.4 255.255.255.0
no shutdown
interface vlan 50
ip address 172.16.12.1 255.255.255.0
no shutdown

enable 
conf t
interface fa0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
interface fa0/2
no shutdown
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,50

enable
conf t
router ospf 1
router-id 4.4.4.4
network 172.16.11.0 0.0.0.255 area 0
network 172.16.12.0 0.0.0.255 area 0
interface vlan 40
ip ospf 1 area 0
```

#### WEST EDGE
```
enable
conf t
hostname Main-West-Edge
interface range fa0/2-4
switchport mode access
switchport access vlan 30
interface range fa0/5-8
switchport mode access
switchport access vlan 10
interface range fa0/9-12
switchport mode access
switchport access vlan 20
interface range fa0/13-16
switchport mode access
switchport access vlan 60
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,60
```

#### CENTRAL EDGE
```
enable
conf t
hostname Main-Central-Edge
interface range fa0/2-4
switchport mode access
switchport access vlan 30
interface range fa0/5-8
switchport mode access
switchport access vlan 10
interface range fa0/9-12
switchport mode access
switchport access vlan 20
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30
```

#### DATA CENTER EDGE
```
enable
conf t
hostname Main-DC-Edge
interface range fa0/5-8
switchport mode access
switchport access vlan 70
interface range fa0/9-12
switchport mode access
switchport access vlan 80
interface range fa0/9-12
switchport mode access
switchport access vlan 90
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 70,80,90
```

#### EAST EDGE
```
enable
conf t
hostname Main-East-Edge
interface range fa0/2-4
switchport mode access
switchport access vlan 30
interface range fa0/5-8
switchport mode access
switchport access vlan 10
interface range fa0/9-12
switchport mode access
switchport access vlan 20
interface range fa0/13-16
switchport mode access
switchport access vlan 50
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,50
```

#### CORE SWITCH
```
enable
conf t
hostname Core-SW
vtp mode transparent
vlan 10
name clinic
vlan 20
name guest
vlan 30
name building-control
vlan 40
name backbone
interface g0/1
switchport mode access
switchport access vlan 40
interface range fa0/1-3
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40
```

## Connectivity
<img width="695" height="682" alt="image" src="https://github.com/user-attachments/assets/0afd75c9-0b37-423e-81ec-c12fd873e6c0" />

<img width="695" height="686" alt="image" src="https://github.com/user-attachments/assets/39d68b7b-54cd-40e9-a1ff-a9a8dedbb833" />

<img width="695" height="686" alt="image" src="https://github.com/user-attachments/assets/a0977427-0557-475a-b5f3-f2f25d110883" />

<img width="696" height="682" alt="image" src="https://github.com/user-attachments/assets/7fe74e92-7009-4470-9262-013fa12aa32f" />

<img width="1385" height="677" alt="image" src="https://github.com/user-attachments/assets/fe5e6267-f578-4f3a-b3f3-08b3b9be56a7" />

## Issues Encountered:
While setting up OSPF, I had encountered a similar issue that I had in an earlier lab. The routers and multi-layer switches I had set up weren't advertising to each other properly. I could send a PDU packet to machines in the same VLAN fine, as well as between the distribution routers as well. However, I couldn't have machines from different VLANs ping each other, or the multi-layer switches ping the router. After doing some minor research on OSPF on Cisco, I realized I needed to add `ip ospf 1 area 0` onto the Backbone VLAN and on interface of the Main Border router in order for OSPF to properly broadcast the routes to its peers. After I did that, I was able to have proper connectivity between all of the machines on the hospital's network.

***