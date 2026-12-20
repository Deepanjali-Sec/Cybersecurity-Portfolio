# OSPF Routing Using CLI

## Objective

To configure and verify OSPF (Open Shortest Path First) dynamic routing between multiple networks using Cisco Packet Tracer.

## Network Topology

The practical was performed using Cisco Packet Tracer with interconnected routers, switches and PCs.

OSPF was used to exchange routing information between routers and establish communication between different networks.

## Configuration Overview

- Configured router interfaces with IP addresses.
- Enabled OSPF routing.
- Configured networks in OSPF Area 0.
- Verified OSPF neighbor and routing information.

## Commands Used

### 1. Enter Privileged EXEC Mode

```bash
enable
```

### 2. Check Interface Status

```bash
show ip interface brief
```

Displays interface IP addresses and their operational status.

### 3. View Running Configuration

```bash
show running-config
```

Displays the current router configuration.

### 4. Verify OSPF Protocol

```bash
show ip protocols
```

Displays information about the active routing protocol and configured networks.

### 5. Check Routing Table

```bash
show ip route
```

Displays directly connected networks and routes learned through OSPF.

## OSPF Verification

The routing table showed OSPF-learned routes marked with the letter `O`.

The OSPF routing information was verified using:

```bash
show ip protocols
show ip route
```

## Connectivity Testing

### PC0 to PC4

```bash
ping 192.168.5.2
```

Connectivity from PC0 to PC4 was tested successfully.

### PC4 to PC0

```bash
ping 192.168.1.2
```

Reverse connectivity from PC4 to PC0 was also tested successfully.

## Practical Screenshots

### 1. Network Topology

![OSPF Routing Topology](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/OSPF-Routing-Topology.png)

### 2. Router CLI Verification - 1

![OSPF Routing Topology](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/OSPF-CLI-Router0-Verification-1.png)

### 3. Router CLI Verification - 2

![OSPF Routing Topology](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/OSPF-CLI-Router0-Verification-2.png)

### 4. PC0 to PC4 Ping Test

![OSPF Routing Topology](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/OSPF-PC0-to-PC2-Ping-Test.png)

### 5. PC4 to PC0 Ping Test

![OSPF Routing Topology](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/OSPF-PC2-to-PC0-Ping-Test.png)

## Practical Summary

OSPF dynamic routing was configured and verified using Cisco Packet Tracer.

Routing information and end-to-end connectivity were tested successfully.

## Learning Outcomes

- Understood OSPF dynamic routing.
- Learned to verify routing protocols using CLI.
- Understood OSPF routing table entries.
- Practiced network connectivity testing.
- Learned about OSPF Area 0.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
