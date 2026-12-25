# Enterprise Campus Network Design
## This Project Was Created To Illustrate Network Topology & Infranstructure In Big Scale (Like University, Center Office & Hospital)

## Things that we need to do
1. Set The Topology
2. Set The VLAN Table
3. Set The IP Address Table
4. Configuring The HRD & ADMIN Switch
5. Configuring The IT & DEV Switch
6. Configuring The FINANCE Switch
7. Configuring The GUEST-WIFI Switch
8. Configuring The Distribution Switch (DIST_SW1)
9. Configuring The Disttribution Switch (DIST_SW2)
10. Configuring The Core Switch (CORE-SW1)
11. Configuring Gateway SVI For VLAN 10 & 20 (Main Route DIST_SW1)
12. Configuring Trunk To DIST_SW1
13. Configuring Routed Port To Router-Edge & CORE-SW2
14. Configuring DHCP Pool For VLAN 10 & 20
15. Configuring Dynamic Routing OSPF (CORE-SW1)
16. Configuring The Core Switch (CORE-SW2)
17. Configuring Gateway SVI For VLAN 10 & 20 (Main Route DIST_SW2)
18. Configuring Trunk To DIST_SW2
19. Configuring Routed Port To Router-Edge & CORE-SW1
20. Configuring DHCP Pool For VLAN 30 & 40
21. Configuring Dynamic Routing OSPF (CORE-SW2)
22. Security Configuration (ACL Isolate The Guest Wifi )
23. Configuration On Router-Edge

## Topology 
![Topology image](images/topology.png)

## VLAN Table
|VLAN ID|Name/Departement|Network Address|Subnet Mask|Default Gateway|Usable Host Range|
| :--- | :--- | :--- | :--- | :--- | :--- |
|10|HRD & ADMIN|192.168.10.0|255.255.255.0|192.168.10.1|192.168.10.11-192.168.10.254|
|20|IT & DEV|192.168.20.0|255.255.255.0|192.168.20.1|192.168.20.11-192.168.20.254|
|30|FINANCE|192.168.30.0|255.255.255.0|192.168.30.1|192.168.30.11-192.168.30.254|
|40|GUEST|192.168.40.0|255.255.255.0|192.168.40.1|192.168.40.11-192.168.40.254|

## IP Address Table
|Devices|Interface/VLAN|IP Address|Subnet Mask|Gateway|Notes|
| :--- | :--- | :--- | :--- | :--- | :--- |
|Router-Edge|Gi0/0|10.10.10.1/30|255.255.255.252|-|P2P Link to CORE-SW1|
|Router-Edge|Gi0/1|10.10.10.5/30|255.255.255.252|-|P2P Link to CORE-SW2|
|CORE-SW1|Gi1/0/2|10.10.10.2/30|255.255.255.252|-|Routed Port to Router-Edge|
|CORE-SW1|Gi1/0/1|10.10.10.9/30|255.255.255.252|-|Routed Port to CORE-SW2|
|CORE-SW1|VLAN 10 (SVI)|192.168.10.1/24|255.255.255.0|-|Default Gateway HRD & ADMIN|
|CORE-SW1|VLAN 20 (SVI)|192.168.20.1/24|255.255.255.0|-|Default Gateway IT & DEV|
|CORE-SW2|Gi1/0/2|10.10.10.6/30|255.255.255.252|-|Routed Port to Router-Edge|
|CORE-SW2|Gi1/0/1|10.10.10.10/30|255.255.255.252|-|Routed Port to CORE-SW1|
|CORE-SW2|VLAN 30 (SVI)|192.168.30.1/24|255.255.255.0|-|Default Gateway FINANCE|
|CORE-SW2|VLAN 40 (SVI)|192.168.40.1/24|255.255.255.0|-|Default Gateway GUEST-WIFI (ACL)|
|DIST-SW1|Fa0/1 - 3|-|-|-|L2 Trunk (VLAN 10, 20, 30, 40)|
|DIST-SW2|Fa0/1 - 3|-|-|-|L2 Trunk (VLAN 10, 20, 30, 40)|
|SW-HRD|Fa0/2 - 5|-|-|-|Access Port VLAN 10|
|SW-IT|Fa0/2 - 5|-|-|-|Access Port VLAN 20|
|SW-FINANCE|Fa0/2 - 5|-|-|-|Access Port VLAN 30|
|SW-GUEST|Fa0/2 - 5|-|-|-|Access Port VLAN 40|
|PC0 - PC3|Fa0 (VLAN 10)|DHCP (192.168.10.11 - .254)|255.255.255.0|192.168.10.1|HRD & ADMIN Clients|
|PC4 - PC7|Fa0 (VLAN 20)|DHCP (192.168.20.11 - .254)|255.255.255.0|192.168.20.1|IT & DEV Clients|
|PC8 - PC11|Fa0 (VLAN 30)|DHCP (192.168.30.11 - .254)|255.255.255.0|192.168.30.1|FINANCE Clients|
|PC12 - PC15|Fa0 (VLAN 40)|DHCP (192.168.40.11 - .254)|255.255.255.0|192.168.40.1|GUEST-WIFI Clients|

## The Main Configuration (CLI)

### Configuring The HRD & ADMIN Switch 
```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname HRD_ADM
HRD_ADM(config)#vlan 10
HRD_ADM(config-vlan)#name HRD-ADMIN
HRD_ADM(config-vlan)#exit
HRD_ADM(config)#interface range fa0/2 - 5
HRD_ADM(config-if-range)#switchport mode access
HRD_ADM(config-if-range)#switchport access vlan 10
HRD_ADM(config-if-range)#spanning-tree portfast
HRD_ADM(config-if-range)#exit
HRD_ADM(config)#interface fa0/1
HRD_ADM(config-if)#switchport mode trunk
HRD_ADM(config-if)#end
HRD_ADM#write memory
```

### Configuring The IT & DEV Switch
```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname IT_DEV
IT_DEV(config)#vlan 20
IT_DEV(config-vlan)#name IT-DEV
IT_DEV(config-vlan)#exit
IT_DEV(config)#interface range fa0/2 - 5
IT_DEV(config-if-range)#switchport mode access
IT_DEV(config-if-range)#switchport access vlan 20
IT_DEV(config-if-range)#spanning-tree portfast
IT_DEV(config-if-range)#exit
IT_DEV(config)#interface fa0/1
IT_DEV(config-if)#switchport mode trunk
IT_DEV(config-if)#end
IT_DEV#write memory
```

### Configuring The FINANCE Switch
```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname FINANCE
FINANCE(config)#vlan 30
FINANCE(config-vlan)#name FINANCE
FINANCE(config-vlan)#exit
FINANCE(config)#interface range fa0/2 - 5
FINANCE(config-if-range)#switchport mode access
FINANCE(config-if-range)#switchport access vlan 30
FINANCE(config-if-range)#spanning-tree portfast
FINANCE(config-if-range)#exit
FINANCE(config)#interface fa0/1
FINANCE(config-if)#switchport mode trunk
FINANCE(config-if)#end
FINANCE#write memory
```

### Configuring The GUEST-WIFI Switch
```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname GUEST
GUEST(config)#vlan 40
GUEST(config-vlan)#name GUEST
GUEST(config-vlan)#exit
GUEST(config)#interface range fa0/2 - 5
GUEST(config-if-range)#switchport mode access
GUEST(config-if-range)#switchport access vlan 40
GUEST(config-if-range)#spanning-tree portfast
GUEST(config-if-range)#exit
GUEST(config)#interface fa0/1
GUEST(config-if)#switchport mode trunk
GUEST(config-if)#end
GUEST#write memory
```

### Configuring The Distribution Switch (DIST_SW1)
```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname DIST_SW1
DIST_SW1(config)#spanning-tree mode rapid-pvst
DIST_SW1(config)#vlan 10
DIST_SW1(config-vlan)#name HRD_ADM
DIST_SW1(config-vlan)#vlan 20
DIST_SW1(config-vlan)#name IT_DEV
DIST_SW1(config-vlan)#vlan 30
DIST_SW1(config-vlan)#name FINANCE
DIST_SW1(config-vlan)#vlan 40
DIST_SW1(config-vlan)#name GUEST
DIST_SW1(config-vlan)#exit
DIST_SW1(config)#interface range fa0/1 - 2, gi0/1
DIST_SW1(config-if-range)#switchport mode trunk
DIST_SW1(config-if-range)#end
DIST_SW1#write memory
```

### Configuring The Disttribution Switch (DIST_SW2)
```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname DIST_SW2
DIST_SW2(config)#spanning-tree mode rapid-pvst
DIST_SW2(config)#vlan 10
DIST_SW2(config-vlan)#name HRD_ADM
DIST_SW2(config-vlan)#vlan 20
DIST_SW2(config-vlan)#name IT_DEV
DIST_SW2(config-vlan)#vlan 30
DIST_SW2(config-vlan)#name FINANCE
DIST_SW2(config-vlan)#vlan 40
DIST_SW2(config-vlan)#name GUEST
DIST_SW2(config-vlan)#exit
DIST_SW2(config)#interface range fa0/1 - 2, gi0/1
DIST_SW2(config-if-range)#switchport mode trunk
DIST_SW2(config-if-range)#end
DIST_SW2#write memory
```

### Configuring The Core Switch (CORE-SW1)
```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname CORE-SW1
CORE-SW1(config)#ip routing
CORE-SW1(config)#vlan 10
CORE-SW1(config-vlan)#name HRD_ADM
CORE-SW1(config-vlan)#vlan 20
CORE-SW1(config-vlan)#name IT_DEV
CORE-SW1(config-vlan)#vlan 30
CORE-SW1(config-vlan)#name FINANCE
CORE-SW1(config-vlan)#vlan 40
CORE-SW1(config-vlan)#name GUEST
CORE-SW1(config-vlan)#exit
```

### Configuring Gateway SVI For VLAN 10 & 20 (Main Route DIST_SW1)
```cisco
CORE-SW1(config)#interface vlan 10
CORE-SW1(config-if)#ip address 192.168.10.1 255.255.255.0
CORE-SW1(config-if)#no shutdown
CORE-SW1(config-if)#interface vlan 20
CORE-SW1(config-if)#ip address 192.168.20.1 255.255.255.0
CORE-SW1(config-if)#no shutdown
CORE-SW1(config-if)#exit
```

### Configuring Trunk To DIST_SW1
```cisco
CORE-SW1(config)#interface gi1/0/3
CORE-SW1(config-if)#switchport trunk encapsulation dot1q
CORE-SW1(config-if)#switchport mode trunk
CORE-SW1(config-if)#exit
```

### Configuring Routed Port To Router-Edge & CORE-SW2
```cisco
CORE-SW1(config)#interface gi1/0/2
CORE-SW1(config-if)#no switchport
CORE-SW1(config-if)#ip address 10.10.10.2 255.255.255.252
CORE-SW1(config-if)#no shutdown
CORE-SW1(config-if)#interface gi1/0/1
CORE-SW1(config-if)#no switchport
CORE-SW1(config-if)#ip address 10.10.10.9 255.255.255.252
CORE-SW1(config-if)#no shutdown
CORE-SW1(config-if)#exit
```

### Configuring DHCP Pool For VLAN 10 & 20
```cisco
CORE-SW1(config)#ip dhcp excluded-address 192.168.10.1 192.168.10.10
CORE-SW1(config)#ip dhcp excluded-address 192.168.20.1 192.168.20.10
CORE-SW1(config)#ip dhcp pool POOL-HRD-ADM
CORE-SW1(dhcp-config)#network 192.168.10.0 255.255.255.0
CORE-SW1(dhcp-config)#default-router 192.168.10.1
CORE-SW1(dhcp-config)#dns-server 8.8.8.8
CORE-SW1(dhcp-config)#ip dhcp pool POOL-IT-DEV
CORE-SW1(dhcp-config)#network 192.168.20.0 255.255.255.0
CORE-SW1(dhcp-config)#default-router 192.168.20.1
CORE-SW1(dhcp-config)#dns-server 8.8.8.8
CORE-SW1(dhcp-config)#exit
```

### Configuring Dynamic Routing OSPF (CORE-SW1)
```cisco
CORE-SW1(config)#router ospf 1
CORE-SW1(config-router)#router-id 1.1.1.1
CORE-SW1(config-router)#network 192.168.10.0 0.0.0.255 area 0
CORE-SW1(config-router)#network 192.168.20.0 0.0.0.255 area 0
CORE-SW1(config-router)#network 10.10.10.0 0.0.0.3 area 0
CORE-SW1(config-router)#network 10.10.10.8 0.0.0.3 area 0
CORE-SW1(config-router)#passive-interface vlan 10
CORE-SW1(config-router)#passive-interface vlan 20
CORE-SW1(config-router)#end
CORE-SW1#write memory
```

### Configuring The Core Switch (CORE-SW2)
```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname CORE-SW2
CORE-SW2(config)#ip routing
CORE-SW2(config)#vlan 10
CORE-SW2(config-vlan)#name HRD_ADM
CORE-SW2(config-vlan)#vlan 20
CORE-SW2(config-vlan)#name IT_DEV
CORE-SW2(config-vlan)#vlan 30
CORE-SW2(config-vlan)#name FINANCE
CORE-SW2(config-vlan)#vlan 40
CORE-SW2(config-vlan)#name GUEST_WIFI
CORE-SW2(config-vlan)#exit
```

### Configuring Gateway SVI For VLAN 10 & 20 (Main Route DIST_SW2)
```cisco
CORE-SW2(config)#interface vlan 30
CORE-SW2(config-if)#ip address 192.168.30.1 255.255.255.0
CORE-SW2(config-if)#no shutdown
CORE-SW2(config-if)#interface vlan 40
CORE-SW2(config-if)#ip address 192.168.40.1 255.255.255.0
CORE-SW2(config-if)#no shutdown
CORE-SW2(config-if)#exit
```

### Configuring Trunk To DIST_SW2
```cisco
CORE-SW2(config)#interface gi1/0/3
CORE-SW2(config-if)#switchport trunk encapsulation dot1q
CORE-SW2(config-if)#switchport mode trunk
CORE-SW2(config-if)#exit
```


### Configuring Routed Port To Router-Edge & CORE-SW1
```cisco
CORE-SW2(config)#interface gi1/0/2
CORE-SW2(config-if)#no switchport
CORE-SW2(config-if)#ip address 10.10.10.6 255.255.255.252
CORE-SW2(config-if)#no shutdown
CORE-SW2(config-if)#interface gi1/0/1
CORE-SW2(config-if)#no switchport
CORE-SW2(config-if)#ip address 10.10.10.10 255.255.255.252
CORE-SW2(config-if)#no shutdown
CORE-SW2(config-if)#exit
```

### Configuring DHCP Pool For VLAN 30 & 40
```cisco
CORE-SW2(config)#ip dhcp excluded-address 192.168.30.1 192.168.30.10
CORE-SW2(config)#ip dhcp excluded-address 192.168.40.1 192.168.40.10
CORE-SW2(config)#ip dhcp pool POOL FINANCE
CORE-SW2(dhcp-config)#network 192.168.30.0 255.255.255.0
CORE-SW2(dhcp-config)#default-router 192.168.30.1
CORE-SW2(dhcp-config)#dns-server 8.8.8.8
CORE-SW2(dhcp-config)#ip dhcp pool POOL GUEST
CORE-SW2(dhcp-config)#network 192.168.40.0 255.255.255.0
CORE-SW2(dhcp-config)#default-router 192.168.40.1
CORE-SW2(dhcp-config)#dns-server 8.8.8.8
CORE-SW2(dhcp-config)#exit
```

### Configuring Dynamic Routing OSPF (CORE-SW2)
```cisco
CORE-SW2(config)#router ospf 1
CORE-SW2(config-router)#router-id 2.2.2.2
CORE-SW2(config-router)#network 192.168.30.0 0.0.0.255 area 0
CORE-SW2(config-router)#network 192.168.40.0 0.0.0.255 area 0
CORE-SW2(config-router)#network 10.10.10.4 0.0.0.3 area 0
CORE-SW2(config-router)#network 10.10.10.8 0.0.0.3 area 0
CORE-SW2(config-router)#passive-interface vlan 30
CORE-SW2(config-router)#passive-interface vlan 40
CORE-SW2(config-router)#end
CORE-SW2#write memory
```

### Security Configuration (ACL Isolate The Guest Wifi )
```cisco
CORE-SW2#configure terminal
CORE-SW2(config)#ip access-list extended ISOLATE_GUEST
CORE-SW2(config-ext-nacl)#deny ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
CORE-SW2(config-ext-nacl)#deny ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
CORE-SW2(config-ext-nacl)#deny ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
CORE-SW2(config-ext-nacl)#permit ip any any
CORE-SW2(config-ext-nacl)#exit
CORE-SW2(config)#interface vlan 40
CORE-SW2(config-if)#ip access-group ISOLATE_GUEST in
CORE-SW2(config-if)#end
CORE-SW2#write memory
```

### Configuration On Router-Edge
```cisco
Router>enable
Router#configure terminal
Router(config)#hostname Router-Edge
Router-Edge(config)#interface gi0/0
Router-Edge(config-if)#ip address 10.10.10.1 255.255.255.252
Router-Edge(config-if)#no shutdown
Router-Edge(config-if)#interface gi0/1
Router-Edge(config-if)#ip address 10.10.10.5 255.255.255.252
Router-Edge(config-if)#no shutdown
Router-Edge(config-if)#exit
Router-Edge(config)#router ospf 1
Router-Edge(config-router)#router-id 3.3.3.3
Router-Edge(config-router)#network 10.10.10.0 0.0.0.3 area 0
Router-Edge(config-router)#network 10.10.10.4 0.0.0.3 area 0
Router-Edge(config-router)#end
Router-Edge#write memory
```

### IP Route Verification
![Ip verification](images/show-ip-route.png)

### OSPF Neighbor Verification
![ospf](images/ospf-neighbor.png)

### Ping To IT & DEV From HRD & ADM Verification
![it](images/ping%20to%20IT.png)

### Ping To FINANCE From HRD & ADM Verification
![finance](images/ping%20to%20finance.png)

### Ping From GUEST To FINANCE
![guest](images/ping%20from%20guest%20to%20finance.png)