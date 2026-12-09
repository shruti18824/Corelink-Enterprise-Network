# CoreLink Technologies – Network Architecture

## 1. Architecture Overview

The CoreLink Technologies network is designed with three main sections:

1. **Head Office (HQ):** Contains departmental VLANs, centralized servers and network management.
2. **Branch Office:** Connects branch users to HQ resources through the WAN link.
3. **ISP Network:** Simulates external network connectivity.

The network uses a multilayer switch for inter-VLAN routing at HQ and routers for communication between HQ, the Branch Office and the ISP network.

## 2. Network Devices

| Device Name         | Device Type       | Purpose                                    |
|---------------------|-------------------|--------------------------------------------|
| R1-HQ               | Router            | Connects HQ to Branch and ISP              |
| R2-BRANCH           | Router            | Provides Branch network connectivity       |
| R3-ISP              | Router            | Connects the enterprise to the ISP network |
| SW1-HQ-CORE         | Multilayer Switch | Core switching and inter-VLAN routing      |
| SW2-HQ-ADMIN-HR     | Switch            | Connects Admin and HR users                |
| SW3-HQ-FINANCE-IT   | Switch            | Connects Finance and IT users              |
| SW4-HQ-GUEST-SERVER | Switch            | Connects Guest users and HQ servers        |
| SW5-BRANCH          | Switch            | Connects Branch users                      |

## 3. Head Office Department Networks

The HQ network is divided into separate VLANs:

| Department / Network | VLAN ID |
|----------------------|---------|
| Admin                |   10    |
| HR                   |   20    |
| Finance              |   30    |
| IT                   |   40    |
| Guest                |   50    |
| Servers              |   60    |
| Management           |   99    |

Each department has its own logical network. This helps separate network traffic and apply access restrictions.

## 4. Branch Office

The Branch Office is connected to HQ through R2-BRANCH.

- Branch network: 192.168.70.0/24
- Default gateway: 192.168.70.1
- Branch switch: SW5-BRANCH
- Branch switch management IP: 192.168.70.2

## 5. ISP Network

The ISP network is simulated using R3-ISP and an external server.

- ISP router LAN interface: 198.51.100.1
- External server IP: 198.51.100.10
- Network: 198.51.100.0/24

## 6. Important Network Connections

| Connection                     | Devices / Interfaces     |
|--------------------------------|--------------------------|
| HQ Core to HQ Router           | SW1 G0/1 ↔ R1 G0/0       |
| HQ Router to Branch Router     | R1 G0/1 ↔ R2 G0/0        |
| HQ Router to ISP Router        | R1 G0/2 ↔ R3 G0/0        |
| Core to Admin/HR Switch        | SW1 G0/2 ↔ SW2 G0/1      |
| Core to Finance/IT Switch      | SW1 Fa0/21 ↔ SW3 G0/1    |
| Core to Guest/Server Switch    | SW1 Fa0/22 ↔ SW4 G0/1    |
| Branch Router to Branch Switch | R2 G0/1 ↔ SW5 G0/1       |
| ISP Router to External Server  | R3 G0/1 ↔ SERVER-ISP Fa0 |

## 7. Architecture Features

- Department-wise VLAN segmentation.
- Inter-VLAN routing through the multilayer switch.
- Centralized DHCP and DNS services.
- Internal application server hosting.
- Static and OSPF routing.
- Guest network access restrictions using an extended ACL.
- Management IP addresses for network switches.
- Connectivity between HQ, Branch and ISP networks.

## 8. Summary

The CoreLink Technologies architecture provides a structured enterprise network connecting multiple departments, a branch office and an external ISP network. It demonstrates practical implementation of switching, routing, network services and access control using Cisco Packet Tracer.