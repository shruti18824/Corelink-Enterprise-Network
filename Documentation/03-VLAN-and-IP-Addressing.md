# CoreLink Technologies – VLAN and IP Addressing

## 1. Introduction

This document describes the VLAN segmentation and IPv4 addressing scheme implemented in the CoreLink Technologies enterprise network.

VLANs are used to logically separate departments and network services. Each VLAN has its own IP subnet and default gateway.

## 2. VLAN Configuration Table

| VLAN ID | VLAN Name  | Network Address | Default Gateway |
|---------|------------|-----------------|-----------------|
| 10      | ADMIN      | 192.168.10.0/24 | 192.168.10.1    |
| 20      | HR         | 192.168.20.0/24 | 192.168.20.1    |
| 30      | FINANCE    | 192.168.30.0/24 | 192.168.30.1    |
| 40      | IT         | 192.168.40.0/24 | 192.168.40.1    |
| 50      | GUEST      | 192.168.50.0/24 | 192.168.50.1    |
| 60      | SERVERS    | 192.168.60.0/24 | 192.168.60.1    |
| 70      | BRANCH     | 192.168.70.0/24 | 192.168.70.1    |
| 99      | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1    |

## 3. Subnet Details

All departmental VLANs use a /24 subnet mask.

- Subnet mask: 255.255.255.0
- Total addresses per subnet: 256
- Usable host addresses: 254
- Network address: First address in the subnet
- Broadcast address: Last address in the subnet

For example, VLAN 10:

- Network: 192.168.10.0
- First usable IP: 192.168.10.1
- Last usable IP: 192.168.10.254
- Broadcast: 192.168.10.255
- Default gateway: 192.168.10.1

## 4. VLAN Purpose

| VLAN    | Purpose                                     |
|---------|---------------------------------------------|
| VLAN 10 | Admin department users                      |
| VLAN 20 | HR department users                         |
| VLAN 30 | Finance department users                    |
| VLAN 40 | IT department users                         |
| VLAN 50 | Guest users with restricted internal access |
| VLAN 60 | Centralized servers                         |
| VLAN 70 | Branch Office users                         |
| VLAN 99 | Network switch management                   |

Separating departments into VLANs helps organize the network, reduce unnecessary broadcast traffic between departments and apply access-control policies.

## 5. Switch Management IP Addresses

Management IP addresses allow administrators to identify and manage switches over the network.

| Switch              | Management VLAN | Management IP | Default Gateway           |
|---------------------|-----------------|---------------|---------------------------|
| SW1-HQ-CORE         | 99              | 192.168.99.1  | Not separately configured |
| SW2-HQ-ADMIN-HR     | 99              | 192.168.99.11 | 192.168.99.1              |
| SW3-HQ-FINANCE-IT   | 99              | 192.168.99.12 | 192.168.99.1              |
| SW4-HQ-GUEST-SERVER | 99              | 192.168.99.13 | 192.168.99.1              |
| SW5-BRANCH          | 70              | 192.168.70.2  | 192.168.70.1              |

Note: SW1 is the multilayer core switch. Its VLAN 99 SVI uses 192.168.99.1 as the management gateway address.

## 6. Server IP Addressing

The following servers use static IPv4 addresses.

| Server          | IP Address    | Subnet Mask   | Default Gateway | DNS           |
|-----------------|---------------|---------------|-----------------|---------------|
| SERVER-DHCP-DNS | 192.168.60.10 | 255.255.255.0 | 192.168.60.1    | 192.168.60.10 |
| SERVER-APP      | 192.168.60.20 | 255.255.255.0 | 192.168.60.1    | 192.168.60.10 |
| SERVER-ISP      | 198.51.100.10 | 255.255.255.0 | 198.51.100.1    | As configured |

## 7. WAN and Transit IP Addressing

Transit networks connect routers and the core multilayer switch.

| Connection | Network        | Device Interface | IP Address  |
|------------|----------------|------------------|-------------|
| SW1–R1     | 10.0.1.0/30    | R1 G0/0          | 10.0.1.1    |
| SW1–R1     | 10.0.1.0/30    | SW1 G0/1         | 10.0.1.2    |
| R1–R2      | 10.0.12.0/30   | R1 G0/1          | 10.0.12.1   |
| R1–R2      | 10.0.12.0/30   | R2 G0/0          | 10.0.12.2   |
| R1–R3      | 203.0.113.0/30 | R1 G0/2          | 203.0.113.1 |
| R1–R3      | 203.0.113.0/30 | R3 G0/0          | 203.0.113.2 |

The ISP LAN uses:

- Network: 198.51.100.0/24
- Gateway: 198.51.100.1
- External server: 198.51.100.10

## 8. DHCP Address Allocation

The DHCP/DNS server at 192.168.60.10 provides dynamic IP addresses to client devices.

DHCP pools were configured for:

- Admin
- HR
- Finance
- IT
- Guest
- Branch

The configured DHCP pools use:

- Starting IP address: .100
- Subnet mask: 255.255.255.0
- Maximum number of users: 100
- Department-specific default gateway
- DNS server: 192.168.60.10

The Branch DHCP requests are relayed by R2-BRANCH. HQ departmental DHCP requests are relayed by SW1-HQ-CORE.

## 9. VLAN and Port Assignment

| Switch | Ports       | VLAN | Connected Network |
|--------|-------------|------|-------------------|
| SW2    | Fa0/1–Fa0/2 | 10   | Admin             |
| SW2    | Fa0/3–Fa0/4 | 20   | HR                |
| SW3    | Fa0/1–Fa0/2 | 30   | Finance           |
| SW3    | Fa0/3–Fa0/4 | 40   | IT                |
| SW4    | Fa0/1–Fa0/2 | 50   | Guest             |
| SW4    | Fa0/3–Fa0/4 | 60   | Servers           |
| SW5    | Fa0/1–Fa0/2 | 70   | Branch            |

The following uplink ports are configured as trunks:

- SW1 G0/2 to SW2 G0/1
- SW1 Fa0/21 to SW3 G0/1
- SW1 Fa0/22 to SW4 G0/1

The SW5 uplink to R2 is configured as an access connection in VLAN 70.

## 10. Important Cisco CLI Commands

### Display VLAN information

```cisco
show vlan brief
```

Displays VLAN IDs, names, status and access-port membership.

### Display interface IP addresses

```cisco
show ip interface brief
```

Displays interface IP addresses and their operational status.

### Display trunk ports

```cisco
show interfaces trunk
```

Displays active trunk links and allowed VLAN information.

### Display switch interface configuration

```cisco
show running-config
```

Displays the current device configuration.

### Display the routing table

```cisco
show ip route
```

Displays routes known to the device.

## 11. Verification Performed

The following checks were completed during implementation:

- Verified VLAN creation using `show vlan brief`.
- Verified core switch SVI addresses and interface status.
- Verified switch management IP addresses.
- Verified DHCP address allocation on client devices.
- Tested connectivity to the default gateways.
- Tested communication between HQ and Branch networks.

## 12. Summary

The CoreLink Technologies network uses VLAN-based segmentation and structured IPv4 addressing to separate departments, servers, management and branch users.

This addressing plan provides an organized foundation for inter-VLAN routing, DHCP, OSPF, access-control policies and network troubleshooting.