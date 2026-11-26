# Cisco Networking Labs

A hands-on networking portfolio documenting practical work with **Cisco Packet Tracer**. This repository brings together 37 topic folders covering network fundamentals, Layer 2 switching, IPv4/IPv6 routing, routing protocols, redundancy, infrastructure services, network security, tunneling, monitoring, and traffic management.

The labs are organized as Packet Tracer `.pkt` projects. The goal is to practice network design, device configuration, verification, and troubleshooting while building a structured reference of networking exercises.

## Repository overview

| Item | Details |
|---|---|
| Platform | Cisco Packet Tracer |
| Lab folders | 37 |
| Project format | `.pkt` |
| Main areas | Fundamentals, switching, routing, services, security, operations |
| Documentation | This README is the central lab index |

## Lab catalog

Open a topic folder to view its Packet Tracer project files. The file names below reflect the repository's current contents.

### 1. Fundamentals and basic connectivity

| # | Lab | Topics practiced | Project files |
|---:|---|---|---|
| 01 | [Packet Tracer Introduction](labs/01-packet-tracer-introduction/) | Packet Tracer workspace and simulation workflow | `Packet Tracer Introduction.pkt` |
| 02 | [Connecting Devices](labs/02-connecting-devices/) | Connecting network devices and initial router setup | `Connecting Devices.pkt`; `Basic Router Security Configuration.pkt` |
| 03 | [OSI Model](labs/03-osi-model/) | OSI layers and network communication concepts | `OSI Model.pkt` |
| 04 | [IPv4 Addresses](labs/04-ipv4-addresses/) | IPv4 addressing | `IPv4 Addresses.pkt` |
| 05 | [Ethernet LAN Switching](labs/05-ethernet-lan-switching/) | Ethernet and Layer 2 switching | `Ethernet LAN Switching.pkt` |
| 06 | [Static Routes](labs/06-static-routes/) | Static routing and inter-network connectivity | `Configuring Static Routes.pkt` |
| 07 | [Basic Device Security](labs/07-basic-device-security/) | Device access protection, local users and password configuration | `Basic Device Security.pkt`; `Basic Router Security Configuration.pkt`; `Local Username Password(secret) Database.pkt` |
| 08 | [Interface Configuration](labs/08-interface-configuration/) | Interface configuration and status | `Interface Configuration.pkt` |
| 09 | [Troubleshooting Static Routes](labs/09-troubleshooting-static-routes/) | Diagnosing static-routing and reachability issues | `Troubleshooting Static Routes.pkt` |
| 10 | [Life of a Packet](labs/10-life-of-packet/) | Packet forwarding and end-to-end traffic flow | `Life of a Packet.pkt` |
| 11 | [VLSM](labs/11-VLSM/) | Variable Length Subnet Masking and address planning | `VLSM.pkt` |

### 2. Switching and Layer 2 technologies

| # | Lab | Topics practiced | Project files |
|---:|---|---|---|
| 12 | [VLAN Configuration](labs/12-VLAN/) | VLANs, trunking, trunk encapsulation, router-on-a-stick and SVI inter-VLAN routing | `Inter-VLAN Routing (Router on a Stick).pkt`; `Inter-VLAN Routing (SVI, ROAS).pkt`; `Review Configuration (enable secret, create vlan, port sec).pkt`; `VLAN Configuration Trunk Encapsulation.pkt`; `VLAN Configuration.pkt`; `VLANs.pkt` |
| 13 | [Multilayer Switching](labs/13-multilayer-switching/) | Layer 3 switching and inter-VLAN routing | `Multilayer Switching.pkt` |
| 14 | [DTP and VTP](labs/14-dtp-vtp/) | Dynamic Trunking Protocol and VLAN Trunking Protocol | `DTP & VTP.pkt`; `VTP.pkt` |
| 15 | [Analyzing STP](labs/15-analyzing-stp/) | Spanning Tree behavior and Layer 2 loop prevention | `Analyzing STP.pkt`; `STP.pkt` |
| 16 | [Configuring Spanning Tree](labs/16-configure-spanning-tree/) | STP configuration and root-bridge behavior | `Configuring Spanning Tree.pkt` |
| 17 | [Rapid STP](labs/17-rapid-stp/) | Rapid Spanning Tree Protocol (RSTP) | `Rapid STP.pkt` |
| 18 | [EtherChannel](labs/18-etherchannel/) | Link aggregation and EtherChannel | `EtherChannel-lab.pkt`; `EtherChannel.pkt` |

### 3. Routing protocols and network redundancy

| # | Lab | Topics practiced | Project files |
|---:|---|---|---|
| 19 | [Floating Static Routes](labs/19-floating-static-toutes/) | Backup static routes and administrative distance | `Floating Static Routes.pkt` |
| 20 | [OSPF](labs/20-configuring-ospf/) | OSPF configuration, single-area and multi-area routing, OSPFv3 | `Conf_OSPF.pkt`; `Configure_OSPF.pkt`; `Configuring OSPF.pkt`; `OSPF (Multi-Area).pkt`; `OSPF (Single Area).pkt`; `OSPFv3 for IPv6.pkt` |
| 21 | [HSRP Configuration](labs/21-HSRP-Config/) | First-hop redundancy and gateway availability; STP/HSRP synchronization | `HSRP Configuration.pkt`; `HSRP.pkt`; `STP & HSRP Synchronization.pkt` |
| 22 | [IPv6 Configuration and Static Routes](labs/22-Ipv6-Config_Static-Routes/) | IPv6 addressing and static routing | `IPv6 Configuration.pkt`; `IPv6 Static Routes.pkt`; `IPv6_Configuration.pkt` |
| 34 | [BGP](labs/34-BGP/) | Border Gateway Protocol and inter-domain routing concepts | `BGP.pkt` |
| 36 | [EIGRP](labs/36-EIGRP/) | Enhanced Interior Gateway Routing Protocol | `EIGRP.pkt` |
| 37 | [PPP](labs/37-PPP/) | Point-to-Point Protocol fundamentals in a combined routing and WAN configuration exercise; the project filename also references OSPF, EIGRP and BGP | `Configuration Lab (OSPF, EIGRP, BGP, PPP).pkt` |

### 4. Network security and traffic management

| # | Lab | Topics practiced | Project files |
|---:|---|---|---|
| 23 | [Access Control Lists](labs/23-ACL/) | Standard, extended, named, IPv4 and IPv6 ACLs | `Extended ACLs.pkt`; `Extended-ACLs.pkt`; `IPv4 and IPv6 ACLs.pkt`; `Named ACLs.pkt`; `Standard ACLs.pkt`; `Standards ACLs.pkt` |
| 32 | [QoS and Port Security](labs/32-QoS/) | Quality of Service concepts; switch port-security exercises | `QoS.pkt`; `Port Security.pkt`; `Port Security 2.pkt` |
| 33 | [SPAN](labs/33-SPAN/) | Switched Port Analyzer and traffic mirroring concepts | `SPAN.pkt` |

### 5. Infrastructure services and network operations

| # | Lab | Topics practiced | Project files |
|---:|---|---|---|
| 24 | [CDP and LLDP](labs/24-CDP%20%26%20LLDP/) | Cisco Discovery Protocol and Link Layer Discovery Protocol | `CDP & LLDP.pkt`; `CDP.pkt` |
| 25 | [NTP](labs/25-NTP/) | Network Time Protocol and clock synchronization | `NTP lab.pkt`; `NTP-lab.pkt`; `NTP.pkt` |
| 26 | [DNS](labs/26-DNS/) | Domain Name System | `DNS-lab.pkt`; `DNS.pkt` |
| 27 | [DHCP](labs/27-DHCP/) | Dynamic Host Configuration Protocol and DHCP snooping | `DHCP Snooping.pkt`; `DHCP-lab.pkt`; `DHCP.pkt` |
| 28 | [SNMP](labs/28-SNMP/) | Simple Network Management Protocol | `SNMP.pkt` |
| 29 | [Syslog](labs/29-Syslog/) | Centralized logging and device event messages | `Syslog.pkt` |
| 30 | [SSH](labs/30-SSH/) | Secure remote device management and SSH line configuration | `SSH lines.pkt`; `SSH.pkt` |

### 6. NAT and tunneling

| # | Lab | Topics practiced | Project files |
|---:|---|---|---|
| 31 | [NAT](labs/31-NAT/) | Static NAT, dynamic NAT and Port Address Translation (PAT) | `Dynamic NAT-lab.pkt`; `Dynamic NAT.pkt`; `PAT.pkt`; `Static NAT - lab.pkt`; `Static NAT.pkt` |
| 35 | [GRE Tunneling](labs/35-GRE/) | Generic Routing Encapsulation and tunnel concepts | `GRE.pkt` |

## Skills and concepts covered

The repository contains practice projects related to:

- **Network fundamentals:** OSI model, Ethernet, IPv4/IPv6 addressing, subnetting and VLSM.
- **Switching:** VLANs, access/trunk ports, DTP, VTP, STP, RSTP, EtherChannel and multilayer switching.
- **Routing and WAN connectivity:** Static and floating static routes, OSPF, OSPFv3, EIGRP, BGP and PPP.
- **High availability:** HSRP and its interaction with spanning tree.
- **Network security:** Device access security, local user databases, ACLs, SSH and port security.
- **Infrastructure services:** DHCP, DNS, NTP, SNMP and Syslog.
- **Network operations:** CDP, LLDP, SPAN, troubleshooting and QoS.
- **Connectivity and translation:** NAT, PAT and GRE tunnels.

## Getting started

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Clone this repository:

   ```bash
   git clone https://github.com/Hovhannisian-Sahak/cisco-networking-labs.git
   cd cisco-networking-labs
   ```

3. Browse the [lab catalog](#lab-catalog) and open a topic folder.
4. Open a `.pkt` project in Cisco Packet Tracer.
5. Inspect the topology and experiment with the configuration.
6. Save your own experiments as separate copies so the original projects remain unchanged.

## Verification and troubleshooting

Use Packet Tracer's **Realtime** and **Simulation** modes to inspect connectivity and protocol behavior. Depending on the device and exercise, useful IOS commands include:

| Command | What it helps verify |
|---|---|
| `show ip interface brief` | IPv4 interface addressing and status |
| `show ipv6 interface brief` | IPv6 interface addressing and status |
| `show vlan brief` | VLAN membership |
| `show interfaces trunk` | Trunk operational state |
| `show spanning-tree` | STP state and root-bridge information |
| `show etherchannel summary` | EtherChannel status |
| `show ip route` | IPv4 routing table |
| `show ipv6 route` | IPv6 routing table |
| `show ip ospf neighbor` | OSPF neighbor and adjacency state |
| `show standby brief` | HSRP status |
| `show access-lists` | ACL entries and match counters |
| `show ip nat translations` | NAT translations |
| `ping` / `traceroute` | Reachability and packet path |

Command support varies by Packet Tracer device model and version. Treat a lab as verified only after testing its expected behavior in the topology.

## Repository structure

```text
cisco-networking-labs/
├── README.md
├── .gitignore
└── labs/
    ├── 01-packet-tracer-introduction/
    ├── 02-connecting-devices/
    ├── ...
    ├── 32-QoS/
    ├── 33-SPAN/
    ├── 34-BGP/
    ├── 35-GRE/
    ├── 36-EIGRP/
    └── 37-PPP/
```

Each numbered folder contains one or more Packet Tracer project files. This root README is the central index for the collection.

## About this portfolio

This repository is a work in progress and records hands-on networking practice using Cisco Packet Tracer. It is intended as a practical learning portfolio for developing and demonstrating foundational skills relevant to **network support, NOC, junior network engineering, and infrastructure roles**.

The project files are simulations. They should not be interpreted as production network deployments or as evidence that every scenario has been independently validated.

---

**Author:** [Hovhannisian Sahak](https://github.com/Hovhannisian-Sahak)  
**Repository:** [cisco-networking-labs](https://github.com/Hovhannisian-Sahak/cisco-networking-labs)
