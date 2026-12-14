# Everest Enterprise Network - Configuration Reference

A two-tier (collapsed core) campus network with a DMZ and a branch office, built in Cisco Packet Tracer. The access layer connects to a pair of Layer 3 switches that combine the distribution and core roles. This document lists the addressing plan and every configuration applied, in build order. Configurations are saved on each device with `write memory`.

**Technologies:** VLANs and VLSM, 802.1Q trunking, EtherChannel, Rapid-PVST with root load sharing, HSRP, OSPF, DHCP with relay agents, static NAT, PAT, extended ACLs.

| Device | Role |
|---|---|
| Router1 (ISP) | Simulated internet provider |
| Router2 (EDGE-R2) | Edge router: NAT, DHCP server, default route |
| Router3 (BRANCH-R3) | Branch office router |
| CORE-SW-1, CORE-SW-2 | Layer 3 switches: SVIs, HSRP, OSPF |
| SW-0 to SW-4, Switch 5-7 | Access switches |

---

## 1. Design

### 1.1 VLANs and VLSM

Block 192.168.10.0/24, allocated largest first.

| VLAN | Department | Hosts | Network | Mask | Usable range | Virtual gateway |
|---|---|---|---|---|---|---|
| 10 | Sales | 100 | 192.168.10.0/25 | 255.255.255.128 | .1 - .126 | 192.168.10.1 |
| 20 | IT | 50 | 192.168.10.128/26 | 255.255.255.192 | .129 - .190 | 192.168.10.129 |
| 30 | HR | 25 | 192.168.10.192/27 | 255.255.255.224 | .193 - .222 | 192.168.10.193 |
| 40 | Mgmt | 10 | 192.168.10.224/28 | 255.255.255.240 | .225 - .238 | 192.168.10.225 |
| 50 | Server (DMZ) | 5 | 192.168.10.240/29 | 255.255.255.248 | .241 - .246 | 192.168.10.241 |
| 99 | Transit (cores only) | 2 | 10.0.0.4/30 | 255.255.255.252 | .5 - .6 | none |

Server0: 192.168.10.242 / 255.255.255.248, gateway 192.168.10.241.

### 1.2 SVI addresses and HSRP roles

| VLAN | CORE-SW-1 | CORE-SW-2 | Virtual IP | Active (priority 110) | Standby (priority 100) |
|---|---|---|---|---|---|
| 10 | 192.168.10.2 | 192.168.10.3 | 192.168.10.1 | CORE-SW-2 | CORE-SW-1 |
| 20 | 192.168.10.130 | 192.168.10.131 | 192.168.10.129 | CORE-SW-1 | CORE-SW-2 |
| 30 | 192.168.10.194 | 192.168.10.195 | 192.168.10.193 | CORE-SW-2 | CORE-SW-1 |
| 40 | 192.168.10.226 | 192.168.10.227 | 192.168.10.225 | CORE-SW-1 | CORE-SW-2 |
| 50 | 192.168.10.243 | 192.168.10.244 | 192.168.10.241 | CORE-SW-1 | CORE-SW-2 |

Spanning-tree roots follow the HSRP split: CORE-SW-1 is root for VLANs 20, 40, 50; CORE-SW-2 is root for VLANs 10, 30. Each core has a unique real address per VLAN; only the HSRP virtual address is shared.

### 1.3 Router links

| Link | Subnet | Side A | Side B |
|---|---|---|---|
| EDGE-R2 Gig0/0 to CORE-SW-1 Gi1/0/7 | 10.0.0.0/30 | EDGE-R2 .1 | CORE-SW-1 .2 |
| CORE-SW-1 to CORE-SW-2 (VLAN 99) | 10.0.0.4/30 | CORE-SW-1 .5 | CORE-SW-2 .6 |
| EDGE-R2 Se0/3/1 to BRANCH-R3 Se0/3/0 | 10.0.0.8/30 | EDGE-R2 .9 | BRANCH-R3 .10 |
| ISP Se0/3/0 to EDGE-R2 Se0/3/0 | 198.51.100.0/30 | ISP .1 | EDGE-R2 .2 |
| ISP Gig0/0 to PC6 (internet-side test host) | 192.0.2.0/24 | ISP .1 | PC6 .10 |

CORE-SW-2 has no direct link to the edge router, so VLAN 99 provides a dedicated path between the cores for OSPF.

### 1.4 Branch LAN

| Network | Mask | Usable range | Gateway |
|---|---|---|---|
| 192.168.20.0/26 | 255.255.255.192 | .1 - .62 | BRANCH-R3 Gig0/0 = .1 |

### 1.5 Loopbacks (OSPF router IDs)

| Device | Loopback |
|---|---|
| EDGE-R2 | 10.1.1.1/32 |
| CORE-SW-1 | 10.1.1.2/32 |
| CORE-SW-2 | 10.1.1.3/32 |
| BRANCH-R3 | 10.1.1.4/32 |

### 1.6 NAT

| Type | Inside | Translated to |
|---|---|---|
| Static NAT | 192.168.10.242 (Server0) | 203.0.113.10 |
| PAT | 192.168.10.0/24 and 192.168.20.0/26 | 198.51.100.2 (EDGE-R2 Se0/3/0) |

### 1.7 Access-switch port map

| Switch | Ports | VLAN |
|---|---|---|
| Switch 4 | Fa0/2-24 | 10 (Sales) |
| Switch 3-7 (Sales group) | Fa0/1-24 | 10 (Sales) |
| Switch 0 | Fa0/2-24 | 20 (IT) |
| Switch 1 | Fa0/1-24 | 20 (IT) |
| Switch 3 (HR) | Fa0/1-24 | 30 (HR) |
| Switch 2 | Fa0/1-10 | 40 (Mgmt) |
| Switch 2 | Fa0/11 | 30 (HR) |
| Switch 2 | Fa0/12-14 | 20 (IT) |
| Switch 2 | Fa0/15-19 | 10 (Sales) |

Core ports: Gi1/0/1-4 to access switches, Gi1/0/5-6 form Po1 between the cores, Gi1/0/7 connects CORE-SW-1 to EDGE-R2, Gi1/0/8 connects CORE-SW-1 to Server0.

---

## 2. Layer 2

### 2.1 Spanning-tree mode (all switches)

```
conf t
spanning-tree mode rapid-pvst
end
```

### 2.2 VLANs (both cores and all access switches)

```
en
conf t
vlan 10
 name sales
vlan 20
 name IT
vlan 30
 name HR
vlan 40
 name mgmt
vlan 50
 name server
vlan 99
 name TRANSIT
end
```
Verify: `show vlan brief`

### 2.3 Trunk ports

Core to access and access to access, configured on both ends of each link:
```
int range gig1/0/1-4
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50
 no shutdown
```
Access-switch uplinks:
```
int range gig0/1-2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50
```
Verify: `show int trunk`

### 2.4 EtherChannel between the cores

Identical on both cores. The port-channel is configured first so the member ports inherit its settings. The allowed VLAN list must match on both sides, otherwise the members are suspended (`(s)`). The full list is used instead of `add 99`, which Packet Tracer rejects on a port-channel.
```
int port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,99
exit
int range gig1/0/5-6
 channel-group 1 mode on
 no shutdown
end
```
Verify: `show etherchannel summary` (expect `Po1(SU)` with `(P)` ports)

### 2.5 Access ports

```
int range fa0/1-24
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
end
```
The range and VLAN follow the port map in 1.7. PortFast and BPDU guard are applied to access ports only, never to trunks.
Verify: `show vlan brief`

### 2.6 Server port (CORE-SW-1)

```
int gig1/0/8
 switchport mode access
 switchport access vlan 50
```

### 2.7 Load balancing with STP

```
! CORE-SW-1
spanning-tree vlan 20,40,50 root primary
spanning-tree vlan 10,30 root secondary

! CORE-SW-2
spanning-tree vlan 10,30 root primary
spanning-tree vlan 20,40,50 root secondary
```
Verify: `show spanning-tree vlan 10`

---

## 3. Layer 3 on the cores

### 3.1 CORE-SW-1: SVIs and HSRP

```
conf t
ip routing

int vlan 10
 ip address 192.168.10.2 255.255.255.128
 standby 10 ip 192.168.10.1
 standby 10 priority 100
 standby 10 preempt
int vlan 20
 ip address 192.168.10.130 255.255.255.192
 standby 20 ip 192.168.10.129
 standby 20 priority 110
 standby 20 preempt
int vlan 30
 ip address 192.168.10.194 255.255.255.224
 standby 30 ip 192.168.10.193
 standby 30 priority 100
 standby 30 preempt
int vlan 40
 ip address 192.168.10.226 255.255.255.240
 standby 40 ip 192.168.10.225
 standby 40 priority 110
 standby 40 preempt
int vlan 50
 ip address 192.168.10.243 255.255.255.248
 standby 50 ip 192.168.10.241
 standby 50 priority 110
 standby 50 preempt
end
```

### 3.2 CORE-SW-2: SVIs and HSRP

```
conf t
ip routing

int vlan 10
 ip address 192.168.10.3 255.255.255.128
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
int vlan 20
 ip address 192.168.10.131 255.255.255.192
 standby 20 ip 192.168.10.129
 standby 20 priority 100
 standby 20 preempt
int vlan 30
 ip address 192.168.10.195 255.255.255.224
 standby 30 ip 192.168.10.193
 standby 30 priority 110
 standby 30 preempt
int vlan 40
 ip address 192.168.10.227 255.255.255.240
 standby 40 ip 192.168.10.225
 standby 40 priority 100
 standby 40 preempt
int vlan 50
 ip address 192.168.10.244 255.255.255.248
 standby 50 ip 192.168.10.241
 standby 50 priority 100
 standby 50 preempt
end
```
Verify (both cores): `show standby brief`

### 3.3 Transit VLAN 99

```
! CORE-SW-1
int vlan 99
 ip address 10.0.0.5 255.255.255.252
 no shutdown

! CORE-SW-2
int vlan 99
 ip address 10.0.0.6 255.255.255.252
 no shutdown
```
VLAN 99 is created in 2.2 and carried on Po1 through the allowed list in 2.4.
Verify: `ping 10.0.0.6` from CORE-SW-1

### 3.4 CORE-SW-1: edge link, loopback, OSPF

```
conf t
int gig1/0/7
 no switchport
 ip address 10.0.0.2 255.255.255.252
 no shutdown
int loopback 0
 ip address 10.1.1.2 255.255.255.255

router ospf 1
 router-id 10.1.1.2
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 10.1.1.2 0.0.0.0 area 0
 passive-interface vlan 10
 passive-interface vlan 20
 passive-interface vlan 30
 passive-interface vlan 40
 passive-interface vlan 50
end
```

### 3.5 CORE-SW-2: loopback, OSPF

```
conf t
int loopback 0
 ip address 10.1.1.3 255.255.255.255

router ospf 1
 router-id 10.1.1.3
 network 10.0.0.4 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 10.1.1.3 0.0.0.0 area 0
 passive-interface vlan 10
 passive-interface vlan 20
 passive-interface vlan 30
 passive-interface vlan 40
 passive-interface vlan 50
end
```
Verify: `show ip ospf neighbor`, `show ip route ospf`

---

## 4. Routers

On each serial link, `clock rate 64000` is set on the DCE end only.

### 4.1 EDGE-R2

```
en
conf t
hostname EDGE-R2

int gig0/0
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
 no shutdown
int se0/3/0
 ip address 198.51.100.2 255.255.255.252
 ip nat outside
 no shutdown
int se0/3/1
 ip address 10.0.0.9 255.255.255.252
 ip nat inside
 no shutdown
int loopback 0
 ip address 10.1.1.1 255.255.255.255

ip route 0.0.0.0 0.0.0.0 198.51.100.1

router ospf 1
 router-id 10.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 10.1.1.1 0.0.0.0 area 0
 default-information originate
end
```

### 4.2 ISP

```
en
conf t
hostname ISP

int se0/3/0
 ip address 198.51.100.1 255.255.255.252
 no shutdown
int gig0/0
 ip address 192.0.2.1 255.255.255.0
 no shutdown
int loopback 0
 ip address 8.8.8.8 255.255.255.255

! return route for the static NAT address (a /28 covers 203.0.113.10)
ip route 203.0.113.0 255.255.255.240 198.51.100.2
end
```
PC6 (internet-side test host): 192.0.2.10 / 255.255.255.0, gateway 192.0.2.1.

### 4.3 BRANCH-R3

```
en
conf t
hostname BRANCH-R3

int se0/3/0
 ip address 10.0.0.10 255.255.255.252
 no shutdown
int gig0/0
 ip address 192.168.20.1 255.255.255.192
 ip helper-address 10.0.0.9
 no shutdown
int loopback 0
 ip address 10.1.1.4 255.255.255.255

router ospf 1
 router-id 10.1.1.4
 network 10.0.0.8 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.63 area 0
 network 10.1.1.4 0.0.0.0 area 0
 passive-interface gig0/0
end
```
Verify: `show ip ospf neighbor` on EDGE-R2; `show ip route ospf` on BRANCH-R3

---

## 5. DHCP

EDGE-R2 is the DHCP server. The cores and BRANCH-R3 act as relay agents, forwarding client broadcasts to EDGE-R2 as unicast. The relay's address on the client's VLAN selects the matching pool. Pools hand out the HSRP virtual address as the default gateway. Server0 uses a static address, so VLAN 50 has no pool.

### 5.1 EDGE-R2 (server)

```
conf t
ip dhcp excluded-address 192.168.10.1 192.168.10.3
ip dhcp excluded-address 192.168.10.129 192.168.10.131
ip dhcp excluded-address 192.168.10.193 192.168.10.195
ip dhcp excluded-address 192.168.10.225 192.168.10.227
ip dhcp excluded-address 192.168.20.1

ip dhcp pool SALES
 network 192.168.10.0 255.255.255.128
 default-router 192.168.10.1
 dns-server 8.8.8.8
ip dhcp pool IT
 network 192.168.10.128 255.255.255.192
 default-router 192.168.10.129
 dns-server 8.8.8.8
ip dhcp pool HR
 network 192.168.10.192 255.255.255.224
 default-router 192.168.10.193
 dns-server 8.8.8.8
ip dhcp pool MGMT
 network 192.168.10.224 255.255.255.240
 default-router 192.168.10.225
 dns-server 8.8.8.8
ip dhcp pool BRANCH
 network 192.168.20.0 255.255.255.192
 default-router 192.168.20.1
 dns-server 8.8.8.8
end
```

### 5.2 CORE-SW-1 and CORE-SW-2 (relay)

```
conf t
int vlan 10
 ip helper-address 10.0.0.1
int vlan 20
 ip helper-address 10.0.0.1
int vlan 30
 ip helper-address 10.0.0.1
int vlan 40
 ip helper-address 10.0.0.1
end
```
The branch relay is configured in 4.3. All client PCs are set to DHCP.
Verify: `show ip dhcp binding`, `show ip dhcp pool`

---

## 6. NAT (EDGE-R2)

Inside and outside interfaces are labelled in 4.1.

```
conf t
! Static NAT: DMZ server reachable from the internet
ip nat inside source static 192.168.10.242 203.0.113.10

! PAT: all other hosts share the outside interface address
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.63
ip nat inside source list 1 interface se0/3/0 overload
end
```
Verify: `show ip nat translations`, `show ip nat statistics`

---

## 7. ACLs

Applied on both cores so the policy stays in force after an HSRP failover. Every ACL ends in an implicit deny, so each one finishes with `permit ip any any`.

### 7.1 Sales cannot reach HR or Mgmt

```
conf t
ip access-list extended SALES-IN
 deny ip 192.168.10.0 0.0.0.127 192.168.10.192 0.0.0.31
 deny ip 192.168.10.0 0.0.0.127 192.168.10.224 0.0.0.15
 permit ip any any
int vlan 10
 ip access-group SALES-IN in
end
```

### 7.2 Only IT may reach Mgmt

```
conf t
ip access-list extended MGMT-OUT
 permit ip 192.168.10.128 0.0.0.63 192.168.10.224 0.0.0.15
 deny ip any 192.168.10.224 0.0.0.15
 permit ip any any
int vlan 40
 ip access-group MGMT-OUT out
end
```

### 7.3 DMZ server cannot initiate connections to the inside network

```
conf t
ip access-list extended DMZ-IN
 deny ip 192.168.10.240 0.0.0.7 192.168.10.0 0.0.0.127
 deny ip 192.168.10.240 0.0.0.7 192.168.10.128 0.0.0.63
 deny ip 192.168.10.240 0.0.0.7 192.168.10.192 0.0.0.31
 deny ip 192.168.10.240 0.0.0.7 192.168.10.224 0.0.0.15
 deny ip 192.168.10.240 0.0.0.7 192.168.20.0 0.0.0.63
 permit ip any any
int vlan 50
 ip access-group DMZ-IN in
end
```
Verify: `show ip access-lists`, `show ip interface vlan 10`

| Test | Result |
|---|---|
| Sales PC to HR PC | Blocked |
| Sales PC to 8.8.8.8 | Allowed |
| IT PC to Mgmt PC | Allowed |
| HR PC to Mgmt PC | Blocked |
| Server0 to inside PC | Blocked |
| Server0 to 192.0.2.10 (PC6) | Allowed |
| PC6 to 203.0.113.10 | Allowed |

---

## 8. Verification commands

| Command | Device | Expected result |
|---|---|---|
| `show vlan brief` | All switches | VLANs 10-50 present, ports in the correct VLAN |
| `show int trunk` | All switches | Uplinks trunking with the correct allowed VLANs |
| `show etherchannel summary` | Both cores | `Po1(SU)` with `(P)` ports |
| `show spanning-tree vlan 10` | Cores and access | CORE-SW-2 root for VLANs 10, 30; CORE-SW-1 root for 20, 40 |
| `show standby brief` | Both cores | One Active and one Standby per VLAN |
| `show ip ospf neighbor` | Cores, EDGE-R2 | All neighbors FULL |
| `show ip route` | CORE-SW-2 | `O*E2 0.0.0.0/0` via 10.0.0.5 |
| `show ip dhcp binding` | EDGE-R2 | One lease per client |
| `show ip nat translations` | EDGE-R2 | PAT entries and the static 203.0.113.10 mapping |
| `show ip access-lists` | Both cores | Match counters increasing on the deny lines |

## 9. Issues encountered and fixes

| Symptom | Cause | Fix |
|---|---|---|
| `Po1` members shown as `(s)` | Allowed VLAN list differed between the port-channel and its members, or between the cores | Same list on the port-channel and both cores |
| `Duplicate address` on an SVI | Same real IP configured on both cores | Unique real IPs; only the HSRP virtual IP is shared |
| HSRP flapping, standby `unknown` | Po1 blocked by spanning tree for some VLANs | Reset Po1, `clear spanning-tree detected-protocols`, confirm Rapid-PVST on all switches |
| No route to 203.0.113.10 from the ISP | /29 return route ended at .7 | Route changed to 203.0.113.0/28 |
| `% Invalid input` on `conf t` | Command entered in user mode | `enable` first |
