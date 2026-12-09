# CoreLink Technologies – Device Configurations

## 1. Introduction

This document describes the configurations implemented on the routers and switches in the CoreLink Technologies enterprise network.

The network consists of three routers and five switches. Each device performs a specific role in connectivity, switching, routing, network segmentation and management.

## 2. Router Configurations

### 2.1 R1-HQ

**Purpose:** Main Head Office router.

Responsibilities:
- Connects the HQ core switch to the routed network.
- Connects HQ to the Branch Office through R2.
- Connects HQ to the ISP network through R3.
- Participates in OSPF routing.
- Redistributes static routes into OSPF.

| Interface | IP Address     | Connected Device |
|-----------|----------------|------------------|
| G0/0      | 10.0.1.1/30    | SW1-HQ-CORE      |
| G0/1      | 10.0.12.1/30   | R2-BRANCH        |
| G0/2      | 203.0.113.1/30 | R3-ISP           |

Important OSPF configuration:

```cisco
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 203.0.113.0 0.0.0.3 area 0
 redistribute static subnets
```

### 2.2 R2-BRANCH

**Purpose:** Branch Office router.

Responsibilities:
- Connects the Branch Office LAN to HQ.
- Acts as the default gateway for VLAN 70.
- Relays Branch DHCP requests to the centralized DHCP server.
- Participates in OSPF routing.

| Interface | IP Address      | Connected Device |
|-----------|-----------------|------------------|
| G0/0      | 10.0.12.2/30    | R1-HQ            |
| G0/1      | 192.168.70.1/24 | SW5-BRANCH       |

Important configurations:

```cisco
interface g0/1
 ip address 192.168.70.1 255.255.255.0
 ip helper-address 192.168.60.10
 no shutdown
```

OSPF configuration:

```cisco
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.70.0 0.0.0.255 area 0
```

### 2.3 R3-ISP

**Purpose:** ISP connectivity router.

Responsibilities:
- Connects the enterprise network to the simulated ISP LAN.
- Provides connectivity to SERVER-ISP.
- Participates in OSPF routing.

| Interface | IP Address      | Connected Device |
|-----------|-----------------|------------------|
| G0/0      | 203.0.113.2/30  | R1-HQ            |
| G0/1      | 198.51.100.1/24 | SERVER-ISP       |

OSPF configuration:

```cisco
router ospf 1
 router-id 3.3.3.3
 network 203.0.113.0 0.0.0.3 area 0
 network 198.51.100.0 0.0.0.255 area 0
```

## 3. Switch Configurations

### 3.1 SW1-HQ-CORE

**Purpose:** Main multilayer switch at Head Office.

Responsibilities:
- Creates and manages HQ VLANs.
- Performs inter-VLAN routing.
- Connects departmental access switches.
- Provides the default gateways for HQ VLANs.
- Relays DHCP requests to the centralized server.
- Applies Guest network access restrictions.
- Provides the core switch management interface.

Important configurations:
- VLANs 10, 20, 30, 40, 50, 60, 70 and 99 created.
- SVIs configured for VLANs 10, 20, 30, 40, 50, 60 and 99.
- `ip routing` enabled.
- G0/1 configured as a routed port toward R1.
- Uplink interfaces configured as trunks.
- DHCP helper addresses configured on HQ departmental SVIs.
- Guest ACL applied inbound on VLAN 50.

Important commands:

```cisco
ip routing
```

Enables Layer 3 routing on the multilayer switch.

```cisco
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
```

Configures the VLAN 10 SVI and its gateway address.

```cisco
interface vlan 10
 ip helper-address 192.168.60.10
```

Relays DHCP requests to the centralized DHCP server.

### 3.2 SW2-HQ-ADMIN-HR

**Purpose:** Connects Admin and HR users.

Responsibilities:
- Provides access connectivity for Admin and HR devices.
- Uses VLAN 10 for Admin.
- Uses VLAN 20 for HR.
- Connects to the core switch through a trunk uplink.
- Uses VLAN 99 for switch management.

Management IP: 192.168.99.11

### 3.3 SW3-HQ-FINANCE-IT

**Purpose:** Connects Finance and IT users.

Responsibilities:
- Provides access connectivity for Finance and IT devices.
- Uses VLAN 30 for Finance.
- Uses VLAN 40 for IT.
- Connects to the core switch through a trunk uplink.
- Uses VLAN 99 for switch management.

Management IP: 192.168.99.12

### 3.4 SW4-HQ-GUEST-SERVER

**Purpose:** Connects Guest users and HQ servers.

Responsibilities:
- Provides access connectivity for Guest devices.
- Connects the centralized DHCP/DNS server and application server.
- Uses VLAN 50 for Guest.
- Uses VLAN 60 for servers.
- Connects to the core switch through a trunk uplink.
- Uses VLAN 99 for switch management.

Management IP: 192.168.99.13

### 3.5 SW5-BRANCH

**Purpose:** Branch Office access switch.

Responsibilities:
- Connects Branch Office client devices.
- Uses VLAN 70 for Branch users.
- Connects to R2-BRANCH through an access connection in VLAN 70.
- Provides a management SVI on VLAN 70.

Management IP: 192.168.70.2

## 4. Important Switching Concepts Used

### VLAN

A VLAN logically separates devices into different broadcast domains.

### Access Port

An access port normally carries traffic for one assigned VLAN and connects end devices such as PCs and printers.

### Trunk Port

A trunk port carries traffic for multiple VLANs between network devices.

### SVI

A Switched Virtual Interface is a logical Layer 3 interface associated with a VLAN. It can provide the default gateway for devices in that VLAN.

### Inter-VLAN Routing

Inter-VLAN routing allows devices in different VLANs to communicate through a Layer 3 device.

In this project, SW1-HQ-CORE performs inter-VLAN routing for the HQ VLANs.

## 5. Important Verification Commands

| Command                   | Purpose                               |
|---------------------------|---------------------------------------|
| `show running-config`     | Displays the current configuration    |
| `show ip interface brief` | Checks interface IPs and status       |
| `show vlan brief`         | Verifies VLANs and access ports       |
| `show interfaces trunk`   | Checks trunk connections              |
| `show ip route`           | Displays the routing table            |
| `show ip ospf neighbor`   | Checks OSPF neighbors                 |
| `show ip protocols`       | Displays routing protocol information |
| `show access-lists`       | Displays configured ACLs              |

## 6. Configuration and Verification Notes

The following implementation results were verified:

- Router interfaces were configured and brought up.
- HQ VLANs and SVIs were created.
- Inter-VLAN routing was enabled on SW1.
- Access and trunk ports were configured.
- DHCP relay was configured on HQ and Branch gateways.
- Switch management connectivity was tested.
- OSPF neighbors reached the FULL state.
- Guest network access restrictions were tested.

## 7. Summary

The routers provide connectivity between different network locations, while the switches provide VLAN segmentation and LAN connectivity.

The multilayer core switch handles HQ inter-VLAN routing, and OSPF provides dynamic route exchange between the routers. These configurations form the foundation of the CoreLink Technologies enterprise network.