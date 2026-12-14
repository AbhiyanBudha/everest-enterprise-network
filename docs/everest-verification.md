# Everest Enterprise Network - Verification

Evidence that each part of the design works. Each section lists the command run, the expected result, and the screenshot. Configuration is documented in [everest-network-commands.md](everest-network-commands.md).

---

## 1. Layer 2

### 1.1 VLANs and trunks

Commands: `show vlan brief`, `show interfaces trunk` on CORE-SW-1 and CORE-SW-2.
Expected: VLANs 10, 20, 30, 40, 50 present; uplinks to the access switches and Po1 trunking with the correct allowed VLANs.

![VLANs and trunks, CORE-SW-1](../screenshots/vlan-trunk-core-1.png)
![VLANs and trunks, CORE-SW-2](../screenshots/vlan-trunk-core-2.png)

### 1.2 EtherChannel between the cores

Command: `show etherchannel summary`
Expected: `Po1(SU)` with both member ports flagged `(P)`.

![EtherChannel summary](../screenshots/etherchannel.png)

### 1.3 Spanning-tree root placement

Command: `show spanning-tree vlan 10` (and the other VLANs)
Expected: CORE-SW-2 is the root for VLANs 10 and 30; CORE-SW-1 is the root for VLANs 20 and 40, so traffic is shared between the two cores.

![Spanning tree, CORE-SW-1](../screenshots/spanningtree1.png)
![Spanning tree, CORE-SW-2](../screenshots/spanning-tree-2.png)

---

## 2. First-hop redundancy

### 2.1 SVI addressing

Command: `show ip interface brief`
Expected: an up/up SVI for each VLAN on both cores, each core using its own real address.

![SVIs, CORE-SW-1](../screenshots/svi-core-1.png)
![SVIs, CORE-SW-2](../screenshots/svi-core-2.png)

### 2.2 HSRP

Command: `show standby brief`
Expected: one Active and one Standby per VLAN, with the virtual IP as the gateway. CORE-SW-1 is Active for VLANs 20, 40, 50; CORE-SW-2 is Active for VLANs 10, 30.

![HSRP status](../screenshots/hsrp.png)

---

## 3. Routing

### 3.1 OSPF neighbors

Command: `show ip ospf neighbor`
Expected: all neighbors in state FULL.

![OSPF neighbors](../screenshots/ospf-nei.png)

### 3.2 OSPF routes on the edge router

Command: `show ip route ospf` on EDGE-R2
Expected: all five VLAN subnets learned through the core, and the branch LAN through the serial link.

![OSPF routes on EDGE-R2](../screenshots/ospf-route-edge.png)

---

## 4. DHCP

Commands: `show ip dhcp binding` on EDGE-R2, and the address shown on a client PC.
Expected: one lease per client, from the pool that matches its VLAN, with the HSRP virtual address as the gateway.

![DHCP leases](../screenshots/dhcp.png)

---

## 5. NAT

Commands: `show ip nat translations` on EDGE-R2 after test traffic.
Expected: PAT entries translating inside hosts to 198.51.100.2, and the static mapping 203.0.113.10 to 192.168.10.242.

![NAT translations](../screenshots/nat.png)

---

## 6. Access control

Commands: `show ip access-lists` on the cores, plus ping tests between VLANs.
Expected: SALES-IN, MGMT-OUT and DMZ-IN present with match counters increasing on the lines that are hit.

| Test | Expected |
|---|---|
| Sales PC to HR PC | Blocked |
| Sales PC to 8.8.8.8 | Allowed |
| IT PC to Mgmt PC | Allowed |
| HR PC to Mgmt PC | Blocked |
| Server0 to an inside PC | Blocked |
| Server0 to 192.0.2.10 | Allowed |
| 192.0.2.10 to 203.0.113.10 | Allowed |

![Access lists](../screenshots/acl.png)
