# CoreLink Technologies – Network Services

## 1. Introduction

Network services provide essential functionality to the CoreLink Technologies enterprise network.

The project uses centralized DHCP and DNS services, along with an internal application server accessible through a web browser.

The main services implemented are:

- DHCP
- DHCP Relay
- DNS
- HTTP
- HTTPS

## 2. DHCP (Dynamic Host Configuration Protocol)

### 2.1 What is DHCP?

DHCP automatically assigns IP configuration to client devices.

Instead of manually configuring an IP address on every computer, a DHCP server provides the required network settings.

DHCP can provide:

- IP address
- Subnet mask
- Default gateway
- DNS server address

### 2.2 DHCP Server Configuration

The centralized DHCP service is hosted on:

| Parameter       | Value           |
|-----------------|-----------------|
| Server Name     | SERVER-DHCP-DNS |
| IP Address      | 192.168.60.10   |
| Subnet Mask     | 255.255.255.0   |
| Default Gateway | 192.168.60.1    |
| DNS Server      | 192.168.60.10   |

### 2.3 DHCP Pools

Six DHCP pools were created for the client networks.

| Pool    | Network         | Starting IP    | Default Gateway |
|---------|-----------------|----------------|-----------------|
| Admin   | 192.168.10.0/24 | 192.168.10.100 | 192.168.10.1    |
| HR      | 192.168.20.0/24 | 192.168.20.100 | 192.168.20.1    |
| Finance | 192.168.30.0/24 | 192.168.30.100 | 192.168.30.1    |
| IT      | 192.168.40.0/24 | 192.168.40.100 | 192.168.40.1    |
| Guest   | 192.168.50.0/24 | 192.168.50.100 | 192.168.50.1    |
| Branch  | 192.168.70.0/24 | 192.168.70.100 | 192.168.70.1    |

Common DHCP settings:

- Subnet mask: 255.255.255.0
- Maximum users: 100
- DNS server: 192.168.60.10

### 2.4 DHCP DORA Process

DHCP uses a four-step process called DORA.

1. **Discover:** The client broadcasts a request to find a DHCP server.
2. **Offer:** The DHCP server offers an available IP address.
3. **Request:** The client requests the offered IP address.
4. **Acknowledge:** The server confirms the lease.

This process allows a client to obtain its network configuration automatically.

## 3. DHCP Relay

### 3.1 Why is DHCP Relay Required?

The DHCP server is located in VLAN 60, while clients are located in different VLANs and subnets.

DHCP Discover messages are broadcast messages and are not normally forwarded by routers across subnet boundaries.

DHCP Relay forwards these requests to the centralized DHCP server.

### 3.2 DHCP Relay Implementation

The DHCP Relay address configured in the project is:

`192.168.60.10`

DHCP helper addresses were configured on:

- SW1-HQ-CORE: VLANs 10, 20, 30, 40 and 50.
- R2-BRANCH: G0/1 for the Branch network.

Example Cisco IOS configuration:

```cisco
interface vlan 10
 ip helper-address 192.168.60.10
```

Branch example:

```cisco
interface g0/1
 ip helper-address 192.168.60.10
```

### 3.3 DHCP Verification

Client devices were configured to obtain their IP addresses automatically.

The following were verified:

- HQ clients received addresses from their respective DHCP pools.
- Guest clients received addresses from the Guest pool.
- Branch clients received addresses from the Branch pool.
- Clients received the correct default gateway and DNS server.

Example verified Branch client address:

`192.168.70.101`

## 4. DNS (Domain Name System)

### 4.1 What is DNS?

DNS translates domain names into IP addresses.

Users can access a service using a name instead of remembering its numerical IP address.

For example:

`app.corelink.local` → `192.168.60.20`

### 4.2 DNS Server Configuration

The DNS service is hosted on SERVER-DHCP-DNS.

| Parameter      | Value              |
|----------------|--------------------|
| Server IP      | 192.168.60.10      |
| DNS Service    | ON                 |
| DNS Record     | app.corelink.local |
| Record Type    | A                  |
| Destination IP | 192.168.60.20      |

An A record maps a hostname to an IPv4 address.

### 4.3 DNS Verification

DNS resolution was tested from a client using:

```cmd
ping app.corelink.local
```

The hostname successfully resolved to:

`192.168.60.20`

The Guest network could also resolve the application hostname, although the Guest ACL blocked access to the internal application server.

This demonstrates an important distinction: successful DNS resolution does not necessarily mean that the destination service is reachable.

## 5. Internal Application Server

### 5.1 Server Details

The internal application server hosts the CoreLink Technologies homepage.

| Parameter       | Value         |
|-----------------|---------------|
| Server Name     | SERVER-APP    |
| IP Address      | 192.168.60.20 |
| Subnet Mask     | 255.255.255.0 |
| Default Gateway | 192.168.60.1  |
| DNS Server      | 192.168.60.10 |

### 5.2 HTTP and HTTPS Configuration

The following services were enabled on SERVER-APP:

- HTTP: ON
- HTTPS: ON

The default web page was customized to display the CoreLink Enterprise Network homepage.

### 5.3 Application Access

The application can be accessed through a web browser using:

`http://app.corelink.local`

The Admin client successfully opened the CoreLink Enterprise Network homepage.

This verified:

- DNS name resolution.
- Network connectivity to the application server.
- HTTP service availability.
- Browser-based access to the internal application.

## 6. Network Services Architecture

| Service | Server        | Purpose                   |
|---------|---------------|---------------------------|
| DHCP    | 192.168.60.10 | Automatic IP allocation   |
| DNS     | 192.168.60.10 | Hostname resolution       |
| HTTP    | 192.168.60.20 | Internal web application  |
| HTTPS   | 192.168.60.20 | Secure web access service |

DHCP and DNS are hosted on one server, while the application is hosted on a separate server.

## 7. Important Verification Commands

### Check client IP configuration

```cmd
ipconfig /all
```

Displays IP address, subnet mask, gateway, DNS and DHCP information.

### Test connectivity to the DHCP/DNS server

```cmd
ping 192.168.60.10
```

### Test connectivity to the application server

```cmd
ping 192.168.60.20
```

### Test DNS resolution

```cmd
ping app.corelink.local
```

Note: A successful ping to a hostname verifies name resolution and ICMP reachability, but does not by itself verify that HTTP or HTTPS is working.

### Test application access

Open a client web browser and enter:

```text
http://app.corelink.local
```

## 8. Troubleshooting Notes

| Problem                       | Possible Cause                     | Verification                           |
|-------------------------------|------------------------------------|----------------------------------------|
| Client does not receive an IP | DHCP pool or relay issue           | Check DHCP settings and helper address |
| Incorrect gateway             | Incorrect DHCP pool configuration  | Check the pool's default gateway       |
| Hostname does not resolve     | DNS service or record issue        | Check DNS service and A record         |
| Server cannot be reached      | Routing, VLAN or ACL issue         | Use ping and inspect routes and ACLs   |
| Web page does not open        | HTTP service or connectivity issue | Check HTTP service and browser URL     |

## 9. Important Learning Points

- DHCP reduces manual IP configuration.
- DHCP Relay allows centralized DHCP services across multiple subnets.
- DNS converts hostnames into IP addresses.
- HTTP provides web page access.
- HTTPS provides encrypted web communication.
- DNS resolution and network reachability are separate checks.
- An ACL can allow DNS while blocking access to the resolved internal destination.

## 10. Project Outcome

The CoreLink Technologies network successfully implemented centralized DHCP and DNS services and an internal application server.

Client devices received IP configurations dynamically, the application hostname resolved successfully, and authorized users accessed the internal homepage through a web browser.