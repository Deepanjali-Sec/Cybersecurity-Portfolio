# Static Routing Using CLI

## Objective

To configure and verify static routing between multiple networks using Cisco Packet Tracer CLI.

## Network Topology

- 5 Routers
- 5 Switches
- 5 PCs
- Multiple interconnected LAN networks

## Configuration Overview

The routers were connected using Gigabit Ethernet interfaces.

Each router was connected to a separate LAN containing a switch and a PC.

Static routes were configured to allow communication between different LAN networks.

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

### 3. Check Routing Table

```bash
show ip route
```

Displays connected networks and configured static routes.

### 4. View Running Configuration

```bash
show running-config
```

Displays the current router configuration.

## Static Routing Verification

The routing table of the first router showed four static routes:

- 192.168.2.0/24 via 10.0.0.2
- 192.168.3.0/24 via 10.0.0.2
- 192.168.4.0/24 via 10.0.0.2
- 192.168.5.0/24 via 10.0.0.2

## Connectivity Testing

### PC0 to PC4

```bash
ping 192.168.5.2
```

The final ping test was successful with 0% packet loss.

### PC4 to PC0

```bash
ping 192.168.1.2
```

Reverse connectivity was also tested successfully.

## Practical Summary

Static routing was verified in a five-router network using Cisco Packet Tracer.

Communication between the first and fifth LANs was successfully established in both directions.

## Learning Outcomes

- Learned to inspect router interfaces using CLI.
- Understood static routing table entries.
- Learned to verify network routes.
- Practiced end-to-end connectivity testing.
- Understood communication between multiple LAN networks.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Practical Screenshots

### Network Topology
![Static Routing Topology](Screenshots/Static-Routing-Topology.png)

### Router CLI Verification
![Router CLI Verification](Screenshots/Router0-CLI-Verification.png)

### PC0 to PC4 Ping Test
![PC0 to PC4 Ping Test](Screenshots/PC0-to-PC4-Ping-Test.png)

### PC4 to PC0 Ping Test
![PC4 to PC0 Ping Test](Screenshots/PC4-to-PC0-Ping-Test.png)
