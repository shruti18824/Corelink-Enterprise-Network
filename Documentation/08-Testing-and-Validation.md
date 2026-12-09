# CoreLink Technologies – Testing and Validation

## 1. Introduction

Testing and validation are important stages of network implementation.

After configuring the CoreLink Technologies enterprise network, connectivity, routing, network services and security policies were tested to verify that the network was functioning correctly.

This document records the tests performed and their results.

## 2. Testing Objectives

The main objectives were:

- Verify physical and logical network connectivity.
- Verify VLAN configuration and segmentation.
- Verify DHCP address allocation.
- Verify DNS name resolution.
- Verify inter-VLAN communication.
- Verify connectivity between HQ and Branch.
- Verify ISP connectivity.
- Verify OSPF neighbor formation and route learning.
- Verify Guest network access restrictions.
- Verify internal application server accessibility.

## 3. VLAN and Switching Verification

| Test                  | Verification Method       | Result     |
|-----------------------|---------------------------|------------|
| VLAN creation         | `show vlan brief`         | Successful |
| VLAN SVI status       | `show ip interface brief` | Successful |
| Trunk configuration   | `show interfaces trunk`   | Configured |
| Switch management IPs | Ping from Admin PC        | Successful |

The HQ VLANs were verified on SW1-HQ-CORE.

The management IP addresses of SW2, SW3 and SW4 were also successfully reachable from PC-ADMIN-01.

Verified management addresses:

- SW1: 192.168.99.1
- SW2: 192.168.99.11
- SW3: 192.168.99.12
- SW4: 192.168.99.13
- SW5: 192.168.70.2

## 4. DHCP Verification

DHCP was tested on client devices in the HQ and Branch networks.

| Client Network | Expected Address Range | Result     |
|----------------|------------------------|------------|
| Admin          | 192.168.10.100 onwards | Successful |
| HR             | 192.168.20.100 onwards | Successful |
| Finance        | 192.168.30.100 onwards | Successful |
| IT             | 192.168.40.100 onwards | Successful |
| Guest          | 192.168.50.100 onwards | Successful |
| Branch         | 192.168.70.100 onwards | Successful |

Verified example:

- Branch client IP: 192.168.70.101
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.70.1

All 12 client devices were configured to obtain their IP addresses through DHCP.

## 5. Inter-VLAN and Internal Server Connectivity

Connectivity to the internal application server was tested from multiple departments.

Destination:

`SERVER-APP – 192.168.60.20`

| Source Network | Test Result |
|----------------|-------------|
| Admin          | Successful  |
| HR             | Successful  |
| Finance        | Successful  |
| IT             | Successful  |
| Branch         | Successful  |

Admin-to-APP connectivity was verified with 0% packet loss.

These tests demonstrated that authorized networks could communicate with the application server.

## 6. DNS Verification

DNS resolution was tested using:

```cmd
ping app.corelink.local
```

Expected DNS mapping:

`app.corelink.local` → `192.168.60.20`

Result:

The hostname successfully resolved to the application server's IP address.

The Guest network also successfully resolved the hostname, even though the ACL blocked its access to the internal application server.

## 7. Application Server Verification

The internal application server was tested through a client web browser.

URL:

`http://app.corelink.local`

Result:

The CoreLink Enterprise Network homepage opened successfully on PC-ADMIN-01.

The following were verified:

- DNS name resolution.
- Connectivity to the application server.
- HTTP service availability.
- Browser access to the customized homepage.

HTTP and HTTPS services were enabled on SERVER-APP.

## 8. HQ-to-Branch Connectivity

The connectivity between the Head Office and Branch Office was tested.

Source:

PC-ADMIN-01

Destination:

Branch client – 192.168.70.101

Command:

```cmd
ping 192.168.70.101
```

Result:

Successful.

This confirmed communication between the HQ and Branch networks.

## 9. ISP Connectivity

The external ISP server was tested from the HQ network.

Destination:

`SERVER-ISP – 198.51.100.10`

Command:

```cmd
ping 198.51.100.10
```

Result:

Successful.

The ISP server was also reachable from the Guest network.

This confirmed that external connectivity was available through the simulated ISP network.

## 10. OSPF Verification

OSPF was verified on the routers.

Commands used:

```cisco
show ip ospf neighbor
```

```cisco
show ip route ospf
```

Results:

- R1-HQ established an OSPF neighbor relationship with R2-BRANCH.
- R1-HQ established an OSPF neighbor relationship with R3-ISP.
- Both neighbor relationships reached the FULL state.
- R2 learned HQ VLAN routes through OSPF.
- R2 learned ISP network routes through OSPF.

This confirmed that OSPF routing information was being exchanged.

## 11. Guest ACL Security Testing

The Guest network security policy was tested using both allowed and blocked traffic.

| Source | Destination   | Expected Result | Actual Result                |
|--------|---------------|-----------------|------------------------------|
| Guest  | DHCP server   | Allowed         | Successful DHCP              |
| Guest  | DNS server    | Allowed         | Name resolution successful   |
| Guest  | APP server    | Blocked         | Destination host unreachable |
| Guest  | Admin gateway | Blocked         | Destination host unreachable |
| Guest  | ISP server    | Allowed         | Successful                   |
| Admin  | APP server    | Allowed         | Successful                   |

The Guest ACL was verified using:

```cisco
show access-lists GUEST_RESTRICTION
```

The output displayed the configured rules and match counters.

## 12. Important Connectivity Test Commands

| Command                   | Purpose                                                  |
|---------------------------|----------------------------------------------------------|
| `ping <IP-address>`       | Tests basic IP connectivity                              |
| `tracert <IP-address>`    | Displays the path taken by packets from a Windows client |
| `ipconfig /all`           | Displays client network configuration                    |
| `nslookup <hostname>`     | Tests DNS name resolution                                |
| `show ip interface brief` | Checks interface status and IP addresses                 |
| `show vlan brief`         | Checks VLAN configuration                                |
| `show interfaces trunk`   | Checks trunk links                                       |
| `show ip route`           | Checks routing table                                     |
| `show ip ospf neighbor`   | Checks OSPF adjacencies                                  |
| `show access-lists`       | Checks ACL rules and match counters                      |

## 13. Overall Testing Summary

| Category                       | Status     |
|--------------------------------|------------|
| VLAN Configuration             | Successful |
| Inter-VLAN Routing             | Successful |
| DHCP                           | Successful |
| DHCP Relay                     | Successful |
| DNS Resolution                 | Successful |
| Internal Application Server    | Successful |
| HQ-to-Branch Connectivity      | Successful |
| ISP Connectivity               | Successful |
| OSPF Neighbor Formation        | Successful |
| OSPF Route Learning            | Successful |
| Guest Network Restrictions     | Successful |
| Switch Management Connectivity | Successful |

## 14. Evidence and Screenshots

The following screenshots were captured during project implementation and testing.

| Evidence                            | Screenshot Folder                      |
|-------------------------------------|----------------------------------------|
| Complete network topology           | `Screenshots/01-Topology/`             |
| VLAN configuration                  | `Screenshots/02-VLAN-Configuration/`   |
| OSPF neighbor and route information | `Screenshots/03-Routing-OSPF/`         |
| Guest ACL configuration and tests   | `Screenshots/04-ACL-Security/`         |
| Connectivity testing                | `Screenshots/05-Connectivity-Testing/` |
| CoreLink application homepage       | `Screenshots/06-Application-Server/`   |

Screenshots should be saved with meaningful filenames describing the test or configuration they demonstrate.

## 15. Final Result

The CoreLink Technologies enterprise network successfully demonstrated departmental network segmentation, inter-VLAN routing, centralized network services, dynamic routing, internal application hosting and Guest network access restrictions.

The verification tests confirmed connectivity between authorized networks and demonstrated that the configured Guest access restrictions were working as intended.

The project provides practical experience in enterprise network configuration, validation and troubleshooting using Cisco Packet Tracer.