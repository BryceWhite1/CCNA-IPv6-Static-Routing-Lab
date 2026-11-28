# CCNA Lab 02 — IPv6 Static Routing

## Project Overview

This hands-on networking lab was completed as part of my preparation for the Cisco CCNA 200-301 v1.1 certification.

The objective was to configure and verify IPv6 connectivity between two separate LANs using network static routes and default static routes in Cisco Packet Tracer.

## Lab Objectives

- Configure IPv6 addressing on routers and end devices.
- Enable IPv6 unicast routing.
- Configure IPv6 network and default static routes.
- Interpret IPv6 routing tables.
- Verify bidirectional connectivity using ICMPv6.
- Troubleshoot and resolve Layer 3 connectivity issues.

## Network Topology

![Network Topology](screenshots/01-network-topology.png)

## Tools and Equipment

- Cisco Packet Tracer
- Two Cisco 1941 routers
- Two end devices
- Cisco IOS CLI
- IPv6 and ICMPv6

## IPv6 Addressing Table

| Device | Interface | IPv6 Address | Prefix |
|---|---|---|---|
| PC1 | FastEthernet0 | 2001:DB8:1::10 | /64 |
| R1 | GigabitEthernet0/0 | 2001:DB8:1::1 | /64 |
| R1 | GigabitEthernet0/1 | 2001:DB8:12::1 | /64 |
| R2 | GigabitEthernet0/1 | 2001:DB8:12::2 | /64 |
| R2 | GigabitEthernet0/0 | 2001:DB8:2::1 | /64 |
| PC2 | FastEthernet0 | 2001:DB8:2::10 | /64 |

## End Device Configuration

### PC1

Default Gateway: `2001:DB8:1::1`

![PC1 Configuration](screenshots/02-PC1-IPv6-configuration.png)

### PC2

Default Gateway: `2001:DB8:2::1`

![PC2 Configuration](screenshots/03-PC2-IPv6-configuration.png)

## Router Configuration

### R1 — Network Static Route

```cisco
enable
configure terminal
ipv6 unicast-routing

interface gigabitEthernet0/0
 ipv6 address 2001:DB8:1::1/64
 no shutdown
 exit

interface gigabitEthernet0/1
 ipv6 address 2001:DB8:12::1/64
 no shutdown
 exit

ipv6 route 2001:DB8:2::/64 2001:DB8:12::2
end
copy running-config startup-config
```

### R2 — Default Static Route

```cisco
enable
configure terminal
ipv6 unicast-routing

interface gigabitEthernet0/0
 ipv6 address 2001:DB8:2::1/64
 no shutdown
 exit

interface gigabitEthernet0/1
 ipv6 address 2001:DB8:12::2/64
 no shutdown
 exit

ipv6 route ::/0 2001:DB8:12::1
end
copy running-config startup-config
```

## Interface Verification

### R1 Interface Status

![R1 Interface Status](screenshots/04-R1-IPv6-interface-status.png)

### R2 Interface Status

![R2 Interface Status](screenshots/05-R2-IPv6-interface-status.png)

## IPv6 Routing Table Verification

### R1 Routing Table

R1 uses a network static route to reach the remote IPv6 LAN.

![R1 Routing Table](screenshots/06-R1-IPv6-routing-table.png)

### R2 Routing Table

R2 uses a default static route to forward traffic toward R1 when no more specific route exists.

![R2 Routing Table](screenshots/07-R2-IPv6-routing-table.png)

## Troubleshooting and Resolution

### Problem

Initial end-to-end IPv6 connectivity tests failed despite configured IPv6 addresses and static routes.

### Troubleshooting Methodology

1. Verified physical connectivity and interface status.
2. Confirmed IPv6 addresses and prefix lengths.
3. Verified end-device default gateways.
4. Tested router-to-router connectivity.
5. Tested local LAN connectivity.
6. Examined IPv6 routing tables.
7. Inspected the running configuration.

### Root Cause

The `ipv6 unicast-routing` command was missing from R1's global configuration.

Although the router had IPv6 addresses and a static route configured, IPv6 packet forwarding was not enabled.

### Resolution

```cisco
configure terminal
ipv6 unicast-routing
end
```

After enabling IPv6 unicast routing, bidirectional connectivity was successfully established.

![R1 Running Configuration](screenshots/08-R1-running-configuration.png)

## Connectivity Testing

### PC1 to PC2

```text
ping 2001:DB8:2::10
```

![PC1 to PC2 Ping](screenshots/09-PC1-to-PC2-successful-ping.png)

### PC2 to PC1

```text
ping 2001:DB8:1::10
```

![PC2 to PC1 Ping](screenshots/10-PC2-to-PC1-successful-ping.png)

## Final Results

- Successful bidirectional IPv6 connectivity.
- Operational network and default static routes.
- Successful resolution of an IPv6 forwarding issue.
- Verified router interface and routing table configurations.

## Skills Demonstrated

- IPv6 addressing and subnetting
- Cisco IOS CLI configuration
- IPv6 static routing
- Default routing
- Routing table interpretation
- ICMPv6 connectivity verification
- Layer 3 network troubleshooting
- Configuration management
- Technical documentation

## Key Lessons Learned

- IPv6 addressing alone does not enable IPv6 packet forwarding.
- IPv6 unicast routing must be enabled globally on Cisco routers.
- Default static routes provide a forwarding path when no more specific route exists.
- Systematic troubleshooting helps isolate network connectivity issues efficiently.
- Successful bidirectional testing is essential for verifying end-to-end connectivity.

## Download Lab

[Download Cisco Packet Tracer Lab](labs/CCNA_3.3_Lab02_IPv6_Static_Routing.pkt)

## Certification Alignment

Cisco CCNA 200-301 v1.1

Domain 3: IP Connectivity

Objective 3.3: Configure and verify IPv4 and IPv6 static routing.

## Author

Bryce White

CompTIA Security+ | CompTIA Network+ | CCNA Candidate

Computer Information Sciences — Lamar University
