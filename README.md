# Multi-Floor Enterprise Network Design & Implementation

> A redundant, multi-floor enterprise network designed and simulated
> using **Cisco Packet Tracer**.

## Project Overview

This project demonstrates the design and implementation of a multi-floor
enterprise network infrastructure. The topology is organized around two
core multilayer switches, two ISP routers, and access switches serving
end devices across four floors.

The design uses VLAN-based segmentation, inter-VLAN routing, redundant
core connectivity, first-hop gateway redundancy, DHCP services, and
network access-security features.

-   **Simulation tool:** Cisco Packet Tracer
-   **Project category:** Enterprise Network Switching and
    Infrastructure
-   **Project file:** `Multi-Floor-Enterprise-Network.pkt`

## Network Topology

The logical topology includes: - Two ISP routers connected to separate
core multilayer switches. - Two core multilayer switches providing Layer
3 switching and inter-VLAN routing. - Access switches serving devices on
the ground, first, second, and third floors. - Redundant links between
the core and access layers.

![Multi-Floor Enterprise Network Topology](Topology.png)

## VLANs and IP Addressing

    VLAN ID VLAN Name     Network Address     HSRP Virtual Gateway
  --------- ------------- ------------------- ----------------------
         10 Admin         `192.168.10.0/24`   `192.168.10.254`
         20 Engineering   `192.168.20.0/24`   `192.168.20.254`
         25 Staff         `192.168.25.0/24`   `192.168.25.254`
         30 IT            `192.168.30.0/24`   `192.168.30.254`
         40 Management    `192.168.40.0/24`   `192.168.40.254`
         50 Guest         `192.168.50.0/24`   `192.168.50.254`

The VLANs provide logical separation between departments and allow
network policies to be applied to the relevant groups.

## Technologies and Implementations

### 1. VLANs and Inter-VLAN Routing

-   VLANs are used to separate departmental traffic.
-   Inter-VLAN routing is provided by the core multilayer switches using
    Switched Virtual Interfaces (SVIs).
-   Layer 3 routing is enabled on the multilayer switches.

### 2. Rapid PVST+

Rapid Per-VLAN Spanning Tree Plus (Rapid PVST+) is used to prevent Layer
2 switching loops and manage redundant paths.

The root-bridge roles are distributed between the two core switches:

  -----------------------------------------------------------------------
  Core Switch             Primary Root Bridge     Secondary Root Bridge
                          VLANs                   VLANs
  ----------------------- ----------------------- -----------------------
  CORE-S1                 10, 20, 25              30, 40, 50

  CORE-S2                 30, 40, 50              10, 20, 25
  -----------------------------------------------------------------------

This split-root arrangement distributes spanning-tree responsibilities
across the core switches.

### 3. HSRP Gateway Redundancy

Hot Standby Router Protocol (HSRP) is configured to provide a virtual
default gateway for each VLAN.

-   **CORE-S1:** Active gateway, priority 110.
-   **CORE-S2:** Standby gateway, priority 100.
-   **Virtual gateway:** `.254` in each VLAN subnet.

The standby core is configured to assume the virtual gateway role if the
active core becomes unavailable, subject to the HSRP configuration and
failover conditions.

### 4. LACP EtherChannel

Link Aggregation Control Protocol (LACP) is used to bundle multiple
physical links into logical EtherChannels.

The documented configuration uses:

``` text
channel-group <number> mode active
```

EtherChannel provides aggregate link capacity and redundancy across
bundled physical connections.

### 5. Dual ISP Connectivity

The enterprise topology connects to two separate ISP routers.

  Connection   Network            Connected Devices
  ------------ ------------------ -------------------
  ISP 1        `203.0.113.0/30`   ISP 1 ↔ CORE-S1
  ISP 2        `203.0.113.4/30`   ISP 2 ↔ CORE-S2

The design includes default-route configuration on the ISP and core
sides for external connectivity. Actual failover behavior should be
validated in the Packet Tracer simulation.

### 6. DHCP Services

DHCP pools are configured on both core multilayer switches to provide
dynamic addressing to internal VLAN clients.

The DHCP configuration is intended to provide: - IP addresses and subnet
masks. - Default gateway information using the HSRP virtual gateway. -
DNS server information. - Exclusion of reserved address ranges for
infrastructure devices.

### 7. Network Security and Device Management

The project documentation includes the following security and
administration features: - Privileged EXEC protection using
`enable secret`. - Console authentication and session timeout
configuration. - Local user authentication. - SSH version 2 for
encrypted remote device administration. - RSA key generation and
SSH-only VTY access. - Access Control Lists (ACLs) for traffic filtering
and guest-network restrictions. - PortFast and BPDU Guard on appropriate
access ports.

**Guest network:** VLAN 50 is designated for guest access. ACLs are
configured to restrict guest access to internal enterprise networks
while allowing the intended external access.

**Access ports:** End-device switch ports are assigned to their
designated VLANs using access-mode configuration.

## Project Directory

``` text
Multi-Floor-Enterprise-Network/
│
├── Configurations/
│   └── [Device configuration files]
│
├── Multi-Floor-Enterprise-Network.pkt
├── Topology.png
└── README.md
```

The `Configurations` folder should contain the actual router and switch
configuration files exported from the Packet Tracer project.

## Learning Outcomes

Working on this project provided practical experience with: - Enterprise
network topology design. - VLAN creation and departmental network
segmentation. - Trunking and inter-VLAN routing. - Layer 3 switching
using multilayer switches and SVIs. - Spanning Tree Protocol and
redundant Layer 2 paths. - EtherChannel configuration using LACP. -
First-hop gateway redundancy using HSRP. - DHCP services and IP address
management. - Dual-ISP network design. - Secure remote administration
using SSH. - ACL-based traffic filtering and Layer 2 access-port
protection. - Network troubleshooting and connectivity verification.

## Tools and Technologies

-   Cisco Packet Tracer
-   Cisco IOS CLI
-   VLANs and IEEE 802.1Q trunking
-   Rapid PVST+
-   LACP EtherChannel
-   HSRP
-   DHCP
-   SSH
-   Access Control Lists (ACLs)

## Author

**Nifras**\
Networking and Cyber Security Graduate\
Currently preparing for **Cisco CCNA (200-301)**

-   GitHub: [Nifras-z](https://github.com/Nifras-z)
-   LinkedIn: \[Add your LinkedIn profile URL\]

------------------------------------------------------------------------

*This repository contains the Packet Tracer simulation and supporting
documentation for an enterprise networking project.*
