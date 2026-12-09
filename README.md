# CoreLink Technologies – Enterprise Network Design and Implementation

## Project Overview

This project demonstrates the design, configuration, implementation, and testing of a simulated enterprise network using Cisco Packet Tracer.

The network represents a company named **CoreLink Technologies**, with a Head Office, Branch Office, and simulated ISP connection.

The network includes multiple departments, VLAN segmentation, inter-VLAN routing, DHCP, DNS, static routing, OSPF, access control lists (ACLs), network management, and an internal application server.

**Project Type:** Enterprise Network Design and Implementation  
**Platform:** Cisco Packet Tracer  
**Focus:** Network Engineering, Routing, Switching, and Network Security

---

## Project Objectives

- Design a structured enterprise network topology.
- Configure routers and multilayer/access switches.
- Implement VLANs for different departments.
- Configure IPv4 addressing and subnetting.
- Implement inter-VLAN routing.
- Configure DHCP and DHCP relay.
- Configure DNS and an internal web server.
- Implement static routing and OSPF.
- Configure ACLs to restrict guest network access.
- Configure switch management IP addresses.
- Test connectivity and troubleshoot network issues.

---

## Network Architecture

The simulated network consists of three major sections:

### 1. Head Office (HQ)

The Head Office contains:

- Administration Department
- HR Department
- Finance Department
- IT Department
- Guest Network
- Server Network
- Core multilayer switch

### 2. Branch Office

The Branch Office contains a router, access switch, and branch client devices.

### 3. ISP Network

A simulated ISP router and external server provide connectivity outside the internal enterprise networks.

### Network Devices

| Device | Role |
|---|---|
| R1-HQ | Head Office router |
| R2-BRANCH | Branch router |
| R3-ISP | Simulated ISP router |
| SW1-HQ-CORE | Core multilayer switch |
| SW2-HQ-ADMIN-HR | Administration and HR access switch |
| SW3-HQ-FINANCE-IT | Finance and IT access switch |
| SW4-HQ-GUEST-SERVER | Guest and server access switch |
| SW5-BRANCH | Branch access switch |

---

## VLAN and IP Addressing

The network uses separate VLANs to logically segment departments and network services.

| VLAN ID | VLAN Name | Network | Default Gateway |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 30 | FINANCE | 192.168.30.0/24 | 192.168.30.1 |
| 40 | IT | 192.168.40.0/24 | 192.168.40.1 |
| 50 | GUEST | 192.168.50.0/24 | 192.168.50.1 |
| 60 | SERVERS | 192.168.60.0/24 | 192.168.60.1 |
| 70 | BRANCH | 192.168.70.0/24 | 192.168.70.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

All departmental and server VLANs use /24 subnets. The management VLAN provides management addressing for the HQ switches.

---

## Network Services

### DHCP

- Configured centralized DHCP service.
- Created six DHCP pools for departmental and branch networks.
- Configured DHCP relay using `ip helper-address`.
- Verified automatic IP assignment on client devices.

### DNS

- Configured DNS service on the DHCP/DNS server.
- Created the DNS A record:

  `app.corelink.local` → `192.168.60.20`

- Verified hostname resolution from client devices.

### Internal Web Server

- Configured an internal application server.
- Enabled HTTP and HTTPS services.
- Customized the web server homepage with CoreLink Technologies branding.
- Successfully accessed the application homepage using:

  `http://app.corelink.local`

---

## Routing Configuration

### Static Routing

Static routes were configured to provide connectivity between the Head Office, Branch Office, and simulated ISP network.

### OSPF

OSPF process 1 was configured on R1-HQ, R2-BRANCH, and R3-ISP.

- Configured router IDs.
- Established OSPF neighbor relationships.
- Verified FULL OSPF adjacencies.
- Configured static route redistribution on R1-HQ.
- Verified dynamically learned routes.

---

## Network Security

An extended ACL named `GUEST_RESTRICTION` was configured on the core multilayer switch and applied inbound to VLAN 50.

The ACL implements the following policy:

- Allows DHCP requests from guest clients.
- Allows DNS queries to the internal DNS server.
- Blocks guest access to internal `192.168.0.0/16` networks.
- Allows guest access to permitted external networks.

This provides guest network isolation while retaining essential network services and simulated internet access.

---

## Testing and Validation

The following tests were performed during implementation.

| Test | Result |
|---|---|
| DHCP address assignment | Successful |
| DNS hostname resolution | Successful |
| Admin-to-APP server connectivity | Successful |
| HR-to-APP server connectivity | Successful |
| Finance-to-APP server connectivity | Successful |
| IT-to-APP server connectivity | Successful |
| Branch-to-APP server connectivity | Successful |
| HQ-to-Branch connectivity | Successful |
| Switch management connectivity | Successful |
| OSPF neighbor establishment | FULL |
| Guest-to-ISP connectivity | Successful |
| Guest-to-internal APP server access | Blocked as intended |
| Guest-to-Admin gateway access | Blocked as intended |
| Internal application homepage access | Successful |

The tests confirmed that the configured network services, routing, and guest access restrictions worked as intended in the simulation.

---

## Project Folder Structure

```text
CoreLink-Enterprise-Network/
│
├── Packet-Tracer/
│   └── CoreLink-Enterprise-Network.pkt
│
├── Documentation/
│   ├── 01-Project-Overview.md
│   ├── 02-Network-Architecture.md
│   ├── 03-VLAN-and-IP-Addressing.md
│   ├── 04-Device-Configurations.md
│   ├── 05-Network-Services.md
│   ├── 06-Routing-and-OSPF.md
│   ├── 07-ACL-and-Network-Security.md
│   ├── 08-Testing-and-Validation.md
│   └── 09-Troubleshooting.md
│
├── Screenshots/
│   ├── 01-Topology/
│   ├── 02-VLAN-Configuration/
│   ├── 03-Routing-OSPF/
│   ├── 04-ACL-Security/
│   ├── 05-Connectivity-Testing/
│   └── 06-Application-Server/
│
└── README.md
```

---

## Screenshots and Evidence

The following screenshots provide evidence of the network implementation, configuration, and testing performed in Cisco Packet Tracer.

### 1. Network Topology

![Complete Network Topology](Screenshots/01-Topology/01-complete-network-topology.png)

### 2. VLAN and Switch Configuration

**VLAN Configuration on SW1**

![SW1 VLAN Configuration](Screenshots/02-VLAN-Configuration/02-sw1-vlan-configuration.png)

**SW1 Interface Status**

![SW1 IP Interface Brief](Screenshots/02-VLAN-Configuration/03-sw1-ip-interface-brief.png)

### 3. Routing and OSPF

**OSPF Neighbor Relationships on R1**

![R1 OSPF Neighbors](Screenshots/03-Routing-OSPF/04-r1-ospf-neighbors.png)

**OSPF Routing Table on R2**

![R2 OSPF Routing Table](Screenshots/03-Routing-OSPF/05-r2-ospf-routing-table.png)

### 4. Network Security and ACL

**Guest Network ACL Configuration on SW1**

![Guest ACL Configuration](Screenshots/04-ACL-Security/06-guest-acl-configuration.png)

### 5. Connectivity Testing

**Guest-to-ISP Connectivity – Successful**

![Guest to ISP Ping](Screenshots/05-Connectivity-Testing/07-guest-to-isp-success.png)

**Guest-to-Internal Network Access – Blocked as Intended**

![Guest Internal Access Blocked](Screenshots/05-Connectivity-Testing/08-guest-to-internal-blocked.png)

**Admin-to-APP Server Connectivity – Successful**

![Admin to APP Server Ping](Screenshots/05-Connectivity-Testing/09-admin-to-app-success.png)

### 6. Internal Application Server

**CoreLink Technologies Application Homepage**

![CoreLink Application Homepage](Screenshots/06-Application-Server/10-corelink-application-homepage.png)

---

## Technologies and Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 Addressing and Subnetting
- VLANs and Trunking
- Inter-VLAN Routing
- DHCP and DHCP Relay
- DNS
- Static Routing
- OSPF
- Access Control Lists (ACLs)
- Network Troubleshooting

---

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Designing an enterprise network topology.
- Configuring routers and switches using Cisco CLI.
- Implementing VLAN-based network segmentation.
- Configuring DHCP, DNS, and internal web services.
- Understanding and implementing static routing and OSPF.
- Applying ACLs to control network traffic.
- Verifying network connectivity using troubleshooting commands.
- Identifying and resolving common networking issues.
- Documenting network configurations and test results.

---

## How to Open the Project

1. Install and open Cisco Packet Tracer.
2. Navigate to the `Packet-Tracer` folder.
3. Open `CoreLink-Enterprise-Network.pkt`.
4. Explore the topology and device configurations.
5. Use the documentation folder for configuration details and verification steps.

---

## Project Status

**Implementation and testing completed in Cisco Packet Tracer.**

This is an educational portfolio project demonstrating enterprise networking concepts in a simulated environment. It is not a physical production network deployment.
