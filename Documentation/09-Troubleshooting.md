# CoreLink Technologies – Troubleshooting and Lessons Learned

## 1. Introduction

Troubleshooting is the process of identifying, analyzing and resolving network problems.

During the implementation of the CoreLink Technologies enterprise network, different configurations and connectivity tests were performed to verify network functionality.

This document covers common troubleshooting situations, verification commands and important lessons learned from the project.

## 2. Troubleshooting Methodology

A systematic approach helps identify network problems efficiently.

The following steps can be followed:

1. Identify the problem.
2. Check physical connections and interface status.
3. Verify IP address, subnet mask and default gateway.
4. Check VLAN and switch port configuration.
5. Verify routing information.
6. Check DHCP and DNS services.
7. Inspect ACL rules and access policies.
8. Test connectivity again after making corrections.

## 3. Common Network Troubleshooting Scenarios

### 3.1 Client Not Receiving an IP Address

**Possible causes:**
- DHCP service is disabled.
- DHCP pool is incorrectly configured.
- DHCP relay is missing.
- Incorrect VLAN assignment.
- Server connectivity issue.

**Commands to check:**

On a Windows client:

```cmd
ipconfig /all
```

On a Cisco device:

```cisco
show running-config
```

```cisco
show ip interface brief
```

**Troubleshooting approach:**

- Verify that the DHCP service is ON.
- Check the DHCP pool's network, starting IP and gateway.
- Verify the client is connected to the correct VLAN.
- Check the DHCP helper address on the Layer 3 interface.
- Verify connectivity to the DHCP server.

### 3.2 Cannot Communicate Between VLANs

**Possible causes:**
- Incorrect VLAN assignment.
- SVI is down.
- Incorrect gateway configuration.
- Inter-VLAN routing is disabled.
- Missing routing information.

**Commands to check:**

```cisco
show vlan brief
```

```cisco
show ip interface brief
```

```cisco
show ip route
```

**Troubleshooting approach:**

- Verify that both devices belong to their intended VLANs.
- Check whether the VLAN SVIs are up/up.
- Verify the default gateway on both clients.
- Confirm that `ip routing` is enabled on the multilayer switch.
- Check the routing table.

### 3.3 DNS Name Not Resolving

**Possible causes:**
- DNS service is disabled.
- Incorrect DNS A record.
- Incorrect DNS server address on the client.
- DNS server is unreachable.

**Commands to check:**

```cmd
ipconfig /all
```

```cmd
nslookup app.corelink.local
```

**Troubleshooting approach:**

- Verify that DNS service is ON.
- Check the A record for `app.corelink.local`.
- Confirm that the DNS server address is 192.168.60.10.
- Test connectivity to the DNS server.

### 3.4 Cannot Access the Application Server

**Possible causes:**
- Incorrect server IP configuration.
- Routing issue.
- ACL blocking traffic.
- HTTP or HTTPS service disabled.
- Incorrect URL or DNS record.

**Commands to check:**

```cmd
ping 192.168.60.20
```

```cmd
ping app.corelink.local
```

**Troubleshooting approach:**

- Check the application server's IP configuration.
- Verify the default gateway.
- Check DNS resolution.
- Verify HTTP and HTTPS services.
- Inspect the ACL if the client belongs to a restricted network.
- Test browser access using the correct URL.

### 3.5 OSPF Neighbor Not Forming

**Possible causes:**
- Incorrect OSPF network statement.
- Interface is down.
- Incorrect area configuration.
- Mismatched OSPF parameters.
- Connectivity issue between routers.

**Commands to check:**

```cisco
show ip ospf neighbor
```

```cisco
show ip protocols
```

```cisco
show ip interface brief
```

**Troubleshooting approach:**

- Verify physical connectivity.
- Check interface IP addresses and subnet masks.
- Verify OSPF network statements.
- Confirm that both routers use the same area on the shared link.
- Check OSPF neighbor state.

### 3.6 Guest Cannot Access Internal Resources

In the CoreLink project, this behavior is intentional.

The Guest network is restricted through the `GUEST_RESTRICTION` ACL.

**Verification command:**

```cisco
show access-lists GUEST_RESTRICTION
```

**Troubleshooting approach:**

- Verify that the ACL is applied inbound on VLAN 50.
- Check the order of permit and deny rules.
- Confirm that DHCP and DNS traffic are permitted.
- Test access to an internal destination.
- Test access to the external ISP server.

A failed Guest-to-internal ping is expected when the ACL is working correctly.

## 4. Important Troubleshooting Commands

| Command                   | Purpose                          |
|---------------------------|----------------------------------|
| `ping <IP>`               | Tests connectivity               |
| `tracert <IP>`            | Traces the route from Windows    |
| `ipconfig /all`           | Displays client IP configuration |
| `nslookup <hostname>`     | Tests DNS resolution             |
| `show ip interface brief` | Checks interface status          |
| `show vlan brief`         | Checks VLAN configuration        |
| `show interfaces trunk`   | Checks trunk links               |
| `show ip route`           | Displays routing information     |
| `show ip ospf neighbor`   | Checks OSPF neighbors            |
| `show access-lists`       | Checks ACL rules and counters    |
| `show running-config`     | Displays device configuration    |

## 5. Actual Observations from the CoreLink Project

The following observations were confirmed during implementation and testing.

### Observation 1: Guest DNS Resolution and Application Access

The Guest client successfully resolved:

`app.corelink.local` → `192.168.60.20`

However, the subsequent ping to the application server failed because the Guest ACL blocked access to internal networks.

**Lesson learned:** DNS resolution does not guarantee that a destination is reachable.

### Observation 2: Guest External Connectivity

The Guest client successfully pinged:

`198.51.100.10`

This confirmed that the ACL allowed access to the simulated ISP network while blocking the configured internal address range.

**Lesson learned:** A security policy must be tested using both permitted and denied traffic.

### Observation 3: OSPF Neighbor Formation

R1-HQ successfully established FULL OSPF adjacencies with R2-BRANCH and R3-ISP.

**Lesson learned:** The OSPF neighbor table is an important tool for verifying dynamic routing relationships.

### Observation 4: Branch Connectivity

PC-ADMIN-01 successfully communicated with the Branch client at:

`192.168.70.101`

**Lesson learned:** Successful end-to-end connectivity confirms that the required addressing, routing and forwarding paths are functioning together.

### Observation 5: Switch Management Connectivity

PC-ADMIN-01 successfully reached the management IP addresses of the HQ access switches and the Branch switch.

**Lesson learned:** Management IP addresses allow network administrators to verify connectivity to network infrastructure devices.

## 6. Lessons Learned

Through this project, I gained practical experience in:

- Designing an enterprise network topology.
- Creating and assigning VLANs.
- Configuring access and trunk ports.
- Implementing inter-VLAN routing.
- Configuring IPv4 addresses and subnetting.
- Implementing centralized DHCP and DHCP relay.
- Configuring DNS records and hostname resolution.
- Configuring static routes and OSPF.
- Understanding OSPF neighbor formation.
- Implementing Extended ACLs.
- Restricting Guest network access.
- Hosting and accessing an internal web application.
- Verifying connectivity using ping and other commands.
- Reading routing tables and device configurations.
- Troubleshooting connectivity and access-control behavior.

## 7. Troubleshooting Best Practices

- Start with physical connectivity before checking advanced configurations.
- Verify IP addressing before troubleshooting routing.
- Check VLAN assignment and trunk links when communication between devices fails.
- Use ping to isolate connectivity problems.
- Use nslookup to investigate DNS issues.
- Check routing tables when remote networks are unreachable.
- Verify ACL rules before assuming a network failure.
- Compare expected results with actual results.
- Save configurations after making successful changes.
- Record the problem, investigation and solution for future reference.

## 8. Conclusion

The CoreLink Technologies project provided practical experience in implementing and validating an enterprise network.

Troubleshooting helped develop a structured approach to identifying network problems and verifying configurations.

The project strengthened my understanding of switching, routing, network services, access control and end-to-end connectivity.