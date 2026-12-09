# CoreLink Technologies – Routing and OSPF

## 1. Introduction

Routing is the process of forwarding network traffic from one network to another.

In the CoreLink Technologies network, routing enables communication between:

- Different HQ departments.
- HQ and Branch Office.
- Enterprise network and ISP network.
- Internal servers and authorized client devices.

Two routing methods are implemented in this project:

1. Static Routing
2. Dynamic Routing using OSPF

## 2. Static Routing

### 2.1 What is Static Routing?

Static routing is a routing method in which an administrator manually configures routes in a router's routing table.

The administrator specifies the destination network and the next-hop address.

### 2.2 Static Routing in CoreLink

Static routes were configured to provide network reachability between the core switch, HQ router, Branch router and ISP router.

Important configured routes:

**SW1-HQ-CORE**

- Default route through 10.0.1.1.

**R1-HQ**

- HQ VLAN networks through 10.0.1.2.
- Branch network 192.168.70.0/24 through 10.0.12.2.
- ISP LAN 198.51.100.0/24 through 203.0.113.2.

**R2-BRANCH**

- Default route through 10.0.12.1.

**R3-ISP**

- Return route for 192.168.0.0/16 through 203.0.113.1.

### 2.3 Static Route Command

General Cisco IOS syntax:

```cisco
ip route destination-network subnet-mask next-hop-address
```

Example:

```cisco
ip route 192.168.70.0 255.255.255.0 10.0.12.2
```

This tells the router to forward traffic for the Branch network to the next-hop address 10.0.12.2.

Default route example:

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.12.1
```

A default route is used when no more specific matching route exists.

## 3. Dynamic Routing

### 3.1 What is Dynamic Routing?

Dynamic routing allows routers to exchange network information automatically using routing protocols.

Instead of manually configuring every remote destination on every router, routers learn routes from neighboring routers.

Benefits include:

- Automatic route exchange.
- Easier management in larger networks.
- Adaptation to certain network topology changes.
- Reduced manual route configuration.

## 4. OSPF (Open Shortest Path First)

### 4.1 What is OSPF?

OSPF is a dynamic link-state routing protocol.

It allows routers to exchange routing information and calculate the shortest path to destination networks.

OSPF uses the SPF (Shortest Path First) algorithm, also known as Dijkstra's algorithm.

### 4.2 OSPF Characteristics

- Link-state routing protocol.
- Uses cost as its routing metric.
- Supports hierarchical network design using areas.
- Uses multicast addresses 224.0.0.5 and 224.0.0.6.
- Uses IP protocol number 89.
- Supports route authentication on supported configurations.
- OSPF Area 0 is the backbone area.

## 5. OSPF Implementation in CoreLink

OSPF process ID: 1

All three routers participate in OSPF Area 0.

### 5.1 R1-HQ Configuration

```cisco
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 203.0.113.0 0.0.0.3 area 0
 redistribute static subnets
```

R1 establishes OSPF neighbor relationships with R2 and R3.

Static routes are redistributed into OSPF so that the other routers can learn the HQ networks.

### 5.2 R2-BRANCH Configuration

```cisco
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.70.0 0.0.0.255 area 0
```

R2 advertises its Branch network and participates in OSPF with R1.

### 5.3 R3-ISP Configuration

```cisco
router ospf 1
 router-id 3.3.3.3
 network 203.0.113.0 0.0.0.3 area 0
 network 198.51.100.0 0.0.0.255 area 0
```

R3 advertises the ISP LAN and participates in OSPF with R1.

## 6. Understanding OSPF Wildcard Masks

OSPF network statements use wildcard masks to identify the interfaces or networks participating in OSPF.

A wildcard mask is the inverse of a subnet mask.

| Subnet Mask     | Wildcard Mask |
|-----------------|---------------|
| 255.255.255.0   | 0.0.0.255     |
| 255.255.255.252 | 0.0.0.3       |

Example:

```cisco
network 10.0.12.0 0.0.0.3 area 0
```

This identifies the 10.0.12.0/30 network for OSPF participation.

## 7. OSPF Neighbor Formation

OSPF routers must establish neighbor relationships before exchanging routing information.

The main OSPF neighbor states include:

- Down
- Init
- 2-Way
- ExStart
- Exchange
- Loading
- Full

**FULL** indicates that the routers have completed database synchronization and formed a full adjacency.

### Verified CoreLink OSPF Neighbors

R1-HQ successfully established the following adjacencies:

| Neighbor Router ID | Neighbor IP | Interface | State   |
|--------------------|-------------|-----------|---------|
| 3.3.3.3            | 203.0.113.2 | G0/2      | FULL/DR |
| 2.2.2.2            | 10.0.12.2   | G0/1      | FULL/DR |

Both neighbor relationships reached the FULL state.

## 8. Static Route Redistribution

### What is Route Redistribution?

Route redistribution allows routes learned through one routing source to be introduced into another routing protocol.

In this project, static routes configured on R1-HQ are redistributed into OSPF.

Command used:

```cisco
redistribute static subnets
```

This allows other OSPF routers to learn the static networks advertised by R1.

For example, R2 learned the HQ departmental networks through OSPF.

## 9. Routing Table Verification

### Display the routing table

```cisco
show ip route
```

Displays all known routes.

### Display OSPF routes

```cisco
show ip route ospf
```

Displays routes learned through OSPF.

### Display OSPF neighbors

```cisco
show ip ospf neighbor
```

Displays OSPF neighbor information and adjacency states.

### Display OSPF configuration and process information

```cisco
show ip protocols
```

Displays information about active routing protocols.

### Display OSPF database

```cisco
show ip ospf database
```

Displays the OSPF link-state database.

## 10. Routing Verification Performed

The following checks were completed:

- R1 established OSPF neighbors with R2 and R3.
- Both R1 neighbor relationships reached FULL state.
- R2 learned HQ VLAN networks through OSPF.
- R2 learned the ISP network through OSPF.
- R3's routing information was checked.
- HQ client successfully communicated with the Branch client.
- HQ client successfully communicated with SERVER-ISP.

Important connectivity tests:

```cmd
ping 192.168.70.101
```

Tests connectivity to the Branch client.

```cmd
ping 198.51.100.10
```

Tests connectivity to the external ISP server.

Both tests were successful from PC-ADMIN-01.

## 11. Static Routing vs Dynamic Routing

| Feature               | Static Routing                 | Dynamic Routing          |
|-----------------------|--------------------------------|--------------------------|
| Configuration         | Manual                         | Protocol-based           |
| Route learning        | Manually configured            | Learned from routers     |
| Network changes       | Manual updates may be required | Can adapt automatically  |
| Administrative effort | Higher in larger networks      | Lower for route exchange |
| Example               | `ip route`                     | OSPF                     |

## 12. Troubleshooting OSPF

| Problem                   | Possible Cause                            | Verification                         |
|---------------------------|-------------------------------------------|--------------------------------------|
| Neighbor not forming      | Incorrect network statement               | Check OSPF configuration             |
| Neighbor stuck in a state | Interface or adjacency mismatch           | Check neighbor and interface details |
| Remote route missing      | Network not advertised                    | Check OSPF network statements        |
| Connectivity failure      | Missing route or incorrect next hop       | Check routing table                  |
| Interface down            | Physical or interface configuration issue | Use `show ip interface brief`        |

## 13. Important Learning Points

- Routers use routing tables to forward packets.
- Static routes are manually configured.
- Dynamic routing allows automatic route exchange.
- OSPF is a link-state routing protocol.
- OSPF Area 0 is the backbone area.
- Router IDs identify OSPF routers.
- Wildcard masks identify networks in OSPF statements.
- Neighbor state FULL indicates successful adjacency.
- Static route redistribution allows static networks to be advertised through OSPF.

## 14. Project Outcome

CoreLink Technologies successfully implemented static routing and OSPF routing across its enterprise network.

The OSPF routers established neighbor relationships, exchanged routing information and enabled connectivity between HQ, Branch and ISP networks.

This implementation demonstrates practical understanding of routing configuration, route redistribution, OSPF neighbor formation and routing verification.