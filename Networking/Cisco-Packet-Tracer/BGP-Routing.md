# BGP Routing (CLI)

## Objective

To configure and verify Border Gateway Protocol (BGP) between four routers using Cisco Packet Tracer and establish communication between different LAN networks.

## Network Topology

The network consists of:
- 4 Routers
- 4 Switches
- 4 PCs

![BGP Routing Topology](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Routing-Topology.png)

## IP Addressing

| Device | LAN IP Address | Router-to-Router IP |
|---|---|---|
| Router0 | 192.168.1.1 | 10.0.0.1 |
| Router1 | 192.168.2.1 | 10.0.0.2, 11.0.0.1 |
| Router2 | 192.168.3.1 | 11.0.0.2, 12.0.0.1 |
| Router3 | 192.168.4.1 | 12.0.0.2 |

### PC IP Addresses

| PC | IP Address |
|---|---|
| PC0 | 192.168.1.2 |
| PC1 | 192.168.2.2 |
| PC2 | 192.168.3.2 |
| PC3 | 192.168.4.2 |

## BGP Configuration

External BGP (eBGP) was configured using four different Autonomous System (AS) numbers.

| Router | AS Number |
|---|---|
| Router0 | 100 |
| Router1 | 200 |
| Router2 | 300 |
| Router3 | 400 |

### Router0 Configuration

```bash
enable
configure terminal
router bgp 100
neighbor 10.0.0.2 remote-as 200
network 192.168.1.0 mask 255.255.255.0
end
write memory
```

### Router1 Configuration

```bash
enable
configure terminal
router bgp 200
neighbor 10.0.0.1 remote-as 100
neighbor 11.0.0.2 remote-as 300
network 192.168.2.0 mask 255.255.255.0
end
write memory
```

### Router2 Configuration

```bash
enable
configure terminal
router bgp 300
neighbor 11.0.0.1 remote-as 200
neighbor 12.0.0.2 remote-as 400
network 192.168.3.0 mask 255.255.255.0
end
write memory
```

### Router3 Configuration

```bash
enable
configure terminal
router bgp 400
neighbor 12.0.0.1 remote-as 300
network 192.168.4.0 mask 255.255.255.0
end
write memory
```

## Verification Commands

The following commands were used to verify BGP configuration and routing information:

```bash
show ip interface brief
show ip protocols
show ip bgp summary
show ip bgp
show ip route
show running-config
```

### Router0 Verification

![Router0 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router0-Verification-1.png)

![Router0 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router0-Verification-2.png)

![Router0 Verification 3](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router0-Verification-3.png)

### Router1 Verification

![Router1 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router1-Verification-1.png)

![Router1 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router1-Verification-2.png)

![Router1 Verification 3](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router1-Verification-3.png)

### Router2 Verification

![Router2 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router2-Verification-1.png)

![Router2 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router2-Verification-2.png)

![Router2 Verification 3](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router2-Verification-3.png)

### Router3 Verification

![Router3 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router3-Verification-1.png)

![Router3 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-Router3-Verification-2.png)

## Connectivity Testing

### PC0 to PC3

```bash
ping 192.168.4.2
```

![PC0 to PC3 Ping Test](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-PC0-to-PC4-Ping-Test.png)

### PC3 to PC0

```bash
ping 192.168.1.2
```

![PC3 to PC0 Ping Test](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/BGP-PC4-to-PC0-Ping-Test.png)

Both connectivity tests were successful.

## Learning Outcomes

- Learned the fundamentals of Border Gateway Protocol (BGP).
- Configured eBGP between four routers.
- Understood Autonomous System (AS) numbers.
- Configured BGP neighbor relationships.
- Advertised LAN networks using BGP.
- Verified BGP routes and routing tables.
- Tested end-to-end connectivity between different LAN networks.

## Conclusion

Successfully configured and verified eBGP routing between four routers using Cisco Packet Tracer. End-to-end communication between PC0 and PC3 was successfully tested in both directions.
