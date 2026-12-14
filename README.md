# Everest Enterprise Network

A two-tier (collapsed core) enterprise network with a DMZ and a branch office, built and tested in Cisco Packet Tracer.

![Network topology](topology/topology.png)

## Overview

The network connects a headquarters campus, a DMZ with a public server, and a branch office, with a simulated ISP at the edge. Departments are separated into VLANs, the gateway and the core are redundant, routing is dynamic, and access between departments is controlled with ACLs.

In plain terms:

- Each department (Sales, IT, HR, Mgmt) has its own VLAN, sized to its number of hosts.
- Two core switches share the work and back each other up, so one failing does not take the network down.
- Users get addresses automatically and reach the internet through one shared public address.
- A server in the DMZ is reachable from the internet through its own public address.
- Rules on the core switches stop departments and the DMZ server from reaching places they should not.

## What it demonstrates

| Area | Implementation |
|---|---|
| Addressing | VLSM subnets sized per department; /30 point-to-point links |
| Layer 2 | VLANs, 802.1Q trunks, EtherChannel between the cores, Rapid-PVST, PortFast and BPDU guard |
| Redundancy | HSRP on all VLANs, with active roles split between the two cores and matching spanning-tree roots |
| Routing | OSPF area 0 across the cores, edge router and branch; default route originated at the edge |
| Address services | DHCP server on the edge router, relay agents on the cores and the branch router |
| NAT | Static NAT for the DMZ server, PAT for all other hosts |
| Security | Extended ACLs between departments and for the DMZ |

## Addressing summary

| VLAN | Department | Network | Gateway (HSRP) |
|---|---|---|---|
| 10 | Sales (100 hosts) | 192.168.10.0/25 | 192.168.10.1 |
| 20 | IT (50 hosts) | 192.168.10.128/26 | 192.168.10.129 |
| 30 | HR (25 hosts) | 192.168.10.192/27 | 192.168.10.193 |
| 40 | Mgmt (10 hosts) | 192.168.10.224/28 | 192.168.10.225 |
| 50 | DMZ server | 192.168.10.240/29 | 192.168.10.241 |
| - | Branch LAN | 192.168.20.0/26 | 192.168.20.1 |

NAT: the DMZ server 192.168.10.242 is published as 203.0.113.10; all other hosts share 198.51.100.2.

The full addressing plan and every configuration are in [docs/everest-network-commands.md](docs/everest-network-commands.md).

## Design decisions

**Two tiers instead of three.** The two Layer 3 switches combine the distribution and core roles. For a site of this size this means fewer devices and simpler cabling. A separate core layer only pays off when a campus grows to many buildings or distribution switches.

**Load sharing between the cores.** CORE-SW-1 is the active gateway and spanning-tree root for VLANs 20, 40 and 50; CORE-SW-2 does the same for VLANs 10 and 30. Both switches carry traffic, and each covers for the other if it fails.

**A transit VLAN between the cores.** Only CORE-SW-1 connects to the edge router. VLAN 99 gives the two cores a dedicated path to exchange OSPF routes, so CORE-SW-2 still learns the default route.

**Central DHCP with relays.** One DHCP server on the edge router serves every subnet. The core switches and the branch router relay client requests to it, so no switch needs its own DHCP configuration.

**Policy at the gateway.** ACLs are applied on both cores so the rules still hold after an HSRP failover:

- Sales cannot reach HR or Mgmt
- Only IT can reach Mgmt
- The DMZ server cannot start connections into the inside network

## Verification

Each feature was tested and documented with screenshots in [docs/everest-verification.md](docs/everest-verification.md).

| HSRP | OSPF neighbors | NAT |
|---|---|---|
| ![HSRP](screenshots/hsrp.png) | ![OSPF](screenshots/ospf-nei.png) | ![NAT](screenshots/nat.png) |

## Issues found and fixed

- **EtherChannel ports suspended:** the allowed VLAN list on the port-channel did not match the member ports. Using the same list everywhere fixed it.
- **HSRP flapping:** spanning tree was blocking the link between the cores for some VLANs, so HSRP hellos were lost. Resetting the port-channel and using Rapid-PVST on every switch fixed it.
- **Static NAT unreachable from the ISP:** the ISP return route was a /29 that ended before 203.0.113.10. Changing it to a /28 fixed it.

## Repository structure

```
everest-enterprise-network/
├── README.md
├── docs/
│   ├── everest-network-commands.md    addressing plan and all configurations
│   └── everest-verification.md        test results with screenshots
├── topology/
│   ├── everest-enterprise-network.pkt Packet Tracer project
│   └── topology.png
└── screenshots/                       verification screenshots
```

## How to open it

1. Install Cisco Packet Tracer.
2. Open `topology/everest-enterprise-network.pkt`.
3. Open the CLI of any device to view its configuration with `show running-config`.

## Possible improvements

- A second link from CORE-SW-2 to the edge so the internet stays reachable if CORE-SW-1 fails
- Port security and DHCP snooping on the access switches
- An encrypted tunnel (GRE over IPsec) between headquarters and the branch
- IPv6 addressing
