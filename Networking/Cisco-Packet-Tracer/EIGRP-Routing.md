# EIGRP Routing Using CLI

## Objective

To configure and verify EIGRP (Enhanced Interior Gateway Routing Protocol) between multiple networks using Cisco Packet Tracer CLI.

## Network Topology

- 4 Routers
- 4 Switches
- 4 PCs
- Multiple interconnected LAN networks

Each router is connected to a separate LAN through a switch. EIGRP is used to exchange routing information between routers.

## IP Addressing Overview

| Device | IP Address |
|---|---|
| PC0 | 192.168.1.2 |
| PC1 | 192.168.2.2 |
| PC2 | 192.168.3.2 |
| PC3 | 192.168.4.2 |

## Routing Protocol

- Protocol: EIGRP
- Autonomous System Number: 100
- Routing Algorithm: DUAL (Diffusing Update Algorithm)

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

### 3. Verify EIGRP Protocol

```bash
show ip protocols
```

Displays information about the active routing protocol, EIGRP configuration and routing information sources.

### 4. Check Routing Table

```bash
show ip route
```

Displays the router's routing table.

EIGRP routes are identified by the letter `D`.

### 5. View Running Configuration

```bash
show running-config
```

Displays the current router configuration.

## EIGRP Verification

EIGRP was verified on the routers using CLI commands.

The routing tables showed EIGRP-learned routes marked with `D`.

The routers successfully exchanged routing information through EIGRP.

## Connectivity Testing

### PC0 to PC3

```bash
ping 192.168.4.2
```

The ping test was successful.

### PC3 to PC0

```bash
ping 192.168.1.2
```

Reverse connectivity was also tested successfully.

## Practical Summary

EIGRP routing was configured and verified in a four-router network using Cisco Packet Tracer.

Communication between PC0 and PC3 was successfully established in both directions.

## Learning Outcomes

- Understood EIGRP routing protocol.
- Learned to verify routing protocols using CLI.
- Understood EIGRP routing table entries.
- Learned how routers exchange routing information.
- Practiced end-to-end connectivity testing using ping.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Practical Screenshots

### Router 0 Verification

![Router 0 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/EIGRP-CLI-Router0-Verification-1.png)

![Router 0 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/EIGRP-CLI-Router0-Verification-2.png)

![Router 0 Verification 3](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/EIGRP-CLI-Router0-Verification-3.png)

### Router 1 Verification

![Router 0 Verification](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/EIGRP-CLI-Router1-Verification.png)

### Router 2 Verification

![Router 0 Verification](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/EIGRP-CLI-Router2-Verification.png)

### Router 3 Verification

![Router 0 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/EIGRP-CLI-Router3-Verification-1.png)

![Router 0 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/EIGRP-CLI-Router3-Verification-2.png)
