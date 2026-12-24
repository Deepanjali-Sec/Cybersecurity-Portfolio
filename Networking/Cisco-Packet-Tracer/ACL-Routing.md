# Access Control List (ACL) - CLI Practical

## Objective

To configure and verify an Extended Access Control List (ACL) in Cisco Packet Tracer to control communication between different networks.

## Network Topology

The practical consists of three routers, three switches and three PCs connected through three different LAN networks.

![ACL Routing Topology](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-Routing-Topology.png)

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| Router0 | G0/0 | 192.168.1.1 |
| Router0 | G0/1 | 10.0.0.1 |
| Router1 | G0/0 | 192.168.2.1 |
| Router1 | G0/1 | 10.0.0.2 |
| Router1 | G0/2 | 11.0.0.1 |
| Router2 | G0/0 | 192.168.3.1 |
| Router2 | G0/1 | 11.0.0.2 |

## ACL Configuration

An Extended ACL (Access Control List) was configured on Router1 to block traffic from the 192.168.1.0/24 network to the 192.168.3.0/24 network.

### ACL Rules

```bash
access-list 100 deny ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
access-list 100 permit ip any any
```

### Applying ACL

The ACL was applied inbound on Router1's GigabitEthernet0/1 interface.

```bash
interface gigabitEthernet 0/1
ip access-group 100 in
```

### Explanation

- `deny ip` blocks IP traffic matching the specified source and destination networks.
- `192.168.1.0 0.0.0.255` specifies the source network.
- `192.168.3.0 0.0.0.255` specifies the destination network.
- `permit ip any any` allows all other IP traffic.
- `ip access-group 100 in` applies ACL 100 to incoming traffic on the interface.

## Router Verification

### Router0

Router0 interface status, routing table and configuration were checked.

![Router0 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router0-Verification-1.png)

![Router0 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router0-Verification-2.png)

![Router0 Verification 3](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router0-Verification-3.png)

### Router1

Router1 was verified to confirm the ACL configuration and its application on the correct interface.

![Router1 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router1-Verification-1.png)

![Router1 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router1-Verification-2.png)

![Router1 Verification 3](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router1-Verification-3.png)

### Router2

Router2 interface status, routing table and configuration were checked.

![Router2 Verification 1](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router2-Verification-1.png)

![Router2 Verification 2](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router2-Verification-2.png)

![Router2 Verification 3](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-CLI-Router2-Verification-3.png)

## PC Connectivity Verification

Connectivity was tested between PCs using Packet Tracer's Add Simple PDU feature.

The following results were observed:

| Source | Destination | Result |
|---|---|---|
| PC0 | PC1 | Successful |
| PC0 | PC2 | Failed |
| PC1 | PC0 | Successful |
| PC2 | PC1 | Successful |
| PC2 | PC0 | Failed |

![ACL PC Connectivity Results](https://raw.githubusercontent.com/Deepanjali-Sec/Cybersecurity-Portfolio/main/Networking/Cisco-Packet-Tracer/Screenshots/ACL-PC-Connectivity-Results.png)

### Result Explanation

- PC0 and PC1 can communicate because their traffic is not blocked by the ACL.
- PC0 cannot communicate with PC2 because traffic from 192.168.1.0/24 to 192.168.3.0/24 is denied.
- PC2 can communicate with PC1 because this traffic is permitted.
- PC2 to PC0 communication also fails because the ICMP reply travelling from the 192.168.1.0/24 network to the 192.168.3.0/24 network is blocked by the ACL.

**Note:** An ACL is stateless. It checks packets against its rules individually and does not automatically allow return traffic for an established connection.

## ACL Counter Verification

After performing the connectivity tests, the ACL counters were checked again using:

```bash
show access-lists 100
```

Observed results:

- Deny rule: 14 matches
- Permit rule: 6 matches

The match counters confirm that packets were processed by the configured ACL rules.

## Conclusion

The Extended ACL was successfully configured and verified on Router1.

The practical demonstrated how ACL rules can control network traffic by permitting or denying packets based on source and destination IP addresses.
