# RIP Routing Using CLI

## Objective

To configure and verify RIP (Routing Information Protocol) between multiple networks using Cisco Packet Tracer CLI.

## Network Topology

- 5 Routers
- 5 Switches
- 5 PCs
- Multiple interconnected LAN networks

## Configuration Overview

The routers were connected in a linear topology.

Each router was connected to a separate LAN containing one switch and one PC.

RIP was used to exchange routing information between routers and learn remote network routes automatically.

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

### 4. Verify RIP Protocol

```bash
show ip protocols
```

Displays information about the active RIP routing protocol and its routing networks.

### 5. Check Routing Table

```bash
show ip route
```

Displays connected networks and routes learned through RIP.

## RIP Routing Verification

The routing table showed the following remote networks learned through RIP:

- 192.168.2.0/24
- 192.168.3.0/24
- 192.168.4.0/24
- 192.168.5.0/24

The routes were marked with `R`, indicating that they were learned through RIP.

## Connectivity Testing

### PC0 to PC4

```bash
ping 192.168.5.2
```

The connectivity test was successful.

### PC4 to PC0

```bash
ping 192.168.1.2
```

Reverse connectivity was also tested successfully.

## Practical Summary

RIP routing was verified in a five-router network using Cisco Packet Tracer.

All remote LAN routes were visible in the routing table, and end-to-end connectivity was successfully tested in both directions.

## Learning Outcomes

- Understood RIP routing protocol.
- Learned to verify routing protocols using CLI.
- Practiced examining dynamically learned routes.
- Understood routing table entries marked with `R`.
- Tested communication between multiple LAN networks.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Practical Screenshots

### Network Topology
![RIP Routing Topology](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/RIP-Routing-Topology.png)

### Router CLI Verification - 1
![RIP CLI Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/RIP-Routing-CLI-Verification-1.png)

### Router CLI Verification - 2
![RIP CLI Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/RIP-Routing-CLI-Verification-2.png)

### PC0 to PC4 Ping Test
![RIP PC0 to PC4 Ping Test](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/RIP-PC0-to-PC4-Ping-Test.png)

### PC4 to PC0 Ping Test
![RIP PC4 to PC0 Ping Test](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/RIP-PC4-to-PC0-Ping-Test.png)
