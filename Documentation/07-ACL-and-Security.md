# CoreLink Technologies – ACL and Network Security

## 1. Introduction

Network security is important in an enterprise environment because different users require different levels of network access.

In the CoreLink Technologies network, an Extended Access Control List (ACL) is implemented to restrict Guest network access to internal enterprise resources while allowing necessary services and external connectivity.

## 2. What is an ACL?

An Access Control List (ACL) is a set of rules used to permit or deny network traffic.

ACLs are commonly used on routers and Layer 3 switches to control traffic based on conditions such as:

- Source IP address
- Destination IP address
- Protocol
- Source port
- Destination port

### Types of ACLs

**Standard ACL**
- Filters traffic mainly based on source IPv4 address.
- Does not inspect destination IP addresses or TCP/UDP ports.

**Extended ACL**
- Can filter using source and destination IP addresses.
- Can identify protocols such as IP, TCP and UDP.
- Can filter traffic based on TCP/UDP port numbers.

The CoreLink project uses an Extended ACL.

## 3. Guest Network Security Requirement

The Guest network belongs to VLAN 50.

Guest users should be able to:

- Obtain an IP address through DHCP.
- Use the centralized DNS server.
- Access external ISP network resources.

Guest users should not be able to access internal enterprise networks such as:

- Admin
- HR
- Finance
- IT
- Servers
- Management
- Branch

This restriction helps separate Guest traffic from internal business resources.

## 4. Guest VLAN Details

| Parameter        | Value           |
|------------------|-----------------|
| VLAN ID          | 50              |
| VLAN Name        | GUEST           |
| Network          | 192.168.50.0/24 |
| Default Gateway  | 192.168.50.1    |
| DHCP Server      | 192.168.60.10   |
| DNS Server       | 192.168.60.10   |
| Example Guest IP | 192.168.50.101  |

## 5. Extended ACL Configuration

ACL Name:

`GUEST_RESTRICTION`

The following rules were configured on SW1-HQ-CORE:

```cisco
ip access-list extended GUEST_RESTRICTION
 permit udp any eq bootpc any eq bootps
 permit udp 192.168.50.0 0.0.0.255 host 192.168.60.10 eq 53
 permit tcp 192.168.50.0 0.0.0.255 host 192.168.60.10 eq 53
 deny ip 192.168.50.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip 192.168.50.0 0.0.0.255 any
```

### Explanation of Each Rule

**Rule 1: Permit DHCP**

```cisco
permit udp any eq bootpc any eq bootps
```

Allows DHCP client requests from UDP source port 68 (bootpc) to UDP destination port 67 (bootps).

This is necessary for Guest devices to obtain IP addresses.

**Rule 2: Permit DNS over UDP**

```cisco
permit udp 192.168.50.0 0.0.0.255 host 192.168.60.10 eq 53
```

Allows Guest devices to send DNS queries to the centralized DNS server over UDP port 53.

**Rule 3: Permit DNS over TCP**

```cisco
permit tcp 192.168.50.0 0.0.0.255 host 192.168.60.10 eq 53
```

Allows DNS communication over TCP port 53.

**Rule 4: Deny Internal Network Access**

```cisco
deny ip 192.168.50.0 0.0.0.255 192.168.0.0 0.0.255.255
```

Blocks Guest traffic destined for the 192.168.0.0/16 address range.

This covers the internal 192.168.x.x networks used in the project.

**Rule 5: Permit Other Traffic**

```cisco
permit ip 192.168.50.0 0.0.0.255 any
```

Allows Guest traffic to destinations outside the blocked internal address range, including the simulated ISP network.

## 6. Applying the ACL

The ACL was applied inbound on the VLAN 50 SVI of SW1-HQ-CORE.

```cisco
interface vlan 50
 ip access-group GUEST_RESTRICTION in
```

### What does inbound mean?

Inbound means that the ACL checks packets as they enter the Layer 3 interface.

In this project, Guest traffic is checked as it enters the VLAN 50 gateway interface.

## 7. Understanding ACL Rule Order

ACL rules are evaluated from top to bottom.

The first matching rule determines the action.

Important points:

- DHCP traffic is permitted first.
- DNS traffic is permitted next.
- Internal network traffic is denied.
- Other Guest traffic is permitted.
- An implicit deny exists at the end of every ACL.

The order of rules is important because a matching deny rule can prevent later permit rules from being evaluated.

## 8. Security Testing and Verification

The following tests were performed to verify the ACL.

| Test                               | Expected Result | Actual Result |
|------------------------------------|-----------------|---------------|
| Guest obtains DHCP address         | Allowed         | Successful    |
| Guest resolves app.corelink.local  | Allowed         | Successful    |
| Guest accesses internal APP server | Blocked         | Blocked       |
| Guest accesses Admin gateway       | Blocked         | Blocked       |
| Guest accesses ISP server          | Allowed         | Successful    |
| Admin accesses APP server          | Allowed         | Successful    |

### Test 1: Verify Guest DHCP

Guest client received:

- IP address: 192.168.50.101
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.50.1
- DNS server: 192.168.60.10

This confirmed that DHCP was working despite the ACL.

### Test 2: Verify DNS Resolution

Command:

```cmd
ping app.corelink.local
```

The hostname successfully resolved to 192.168.60.20.

The subsequent ping failed because the ACL blocked Guest access to the internal application server.

This confirmed that DNS resolution and destination reachability are separate functions.

### Test 3: Guest to Internal APP Server

Command:

```cmd
ping 192.168.60.20
```

Result: Destination host unreachable.

This confirmed that Guest traffic was blocked from accessing the internal application server.

### Test 4: Guest to Admin Network

Command:

```cmd
ping 192.168.10.1
```

Result: Destination host unreachable.

This confirmed that Guest traffic was blocked from accessing the Admin gateway.

### Test 5: Guest to ISP Server

Command:

```cmd
ping 198.51.100.10
```

Result: Successful.

This confirmed that Guest users could still reach the simulated external ISP network.

### Test 6: Admin to APP Server

Command:

```cmd
ping 192.168.60.20
```

Result: Successful with 0% packet loss.

This confirmed that authorized internal users retained access to the application server.

## 9. ACL Verification Commands

### Display the configured ACL

```cisco
show access-lists GUEST_RESTRICTION
```

Displays ACL rules and their match counters.

### Display interface ACL application

```cisco
show running-config interface vlan 50
```

Displays the VLAN 50 interface configuration, including its inbound ACL.

### Display interface information

```cisco
show ip interface vlan 50
```

Displays information about the VLAN 50 Layer 3 interface, including access-group details where supported.

## 10. Important Security Concepts Learned

- ACLs control network traffic using permit and deny rules.
- Standard ACLs primarily filter based on source IP addresses.
- Extended ACLs can filter using source, destination, protocol and port.
- ACL rules are evaluated from top to bottom.
- An implicit deny exists at the end of an ACL.
- Inbound ACLs inspect traffic entering an interface.
- DHCP and DNS may need explicit permission when access restrictions are applied.
- Network security policies should be tested with both allowed and blocked traffic.

## 11. Project Outcome

The CoreLink Technologies network successfully implemented an Extended ACL to isolate Guest users from internal enterprise networks.

Guest clients could obtain DHCP configuration, resolve DNS names and access the simulated ISP network, while access to internal resources was blocked.

The successful and unsuccessful connectivity tests demonstrated that the configured access-control policy was functioning as intended.