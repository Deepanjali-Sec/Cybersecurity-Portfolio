# Network Diagnostics

## Introduction

In this practical, I learned how to inspect network routes, check listening network sockets, and view neighbouring devices using Kali Linux.

## 1. traceroute Command

The `traceroute` command identifies the network path taken by packets to reach a destination.

### Command

```bash
traceroute example.com
```

### Explanation

- `traceroute`: Displays the route taken by network packets.
- `example.com`: Destination domain used for testing.
- `hops`: Represents intermediate network devices.
- `ms`: Displays response time in milliseconds.
- `*`: Indicates that no response was received within the timeout period.

### Practical Observation

- Destination: `example.com`
- Destination was successfully reached.
- Multiple network hops were displayed.
- Some hops did not respond to traceroute probes.

## 2. ss -tuln Command

The `ss` command displays socket statistics and helps inspect listening network ports.

### Command

```bash
ss -tuln
```

### Explanation

- `ss`: Displays socket statistics.
- `-t`: Displays TCP sockets.
- `-u`: Displays UDP sockets.
- `-l`: Shows listening sockets.
- `-n`: Displays numeric addresses and port numbers.

### Output Columns

- `Netid`: Displays the network protocol.
- `State`: Displays the socket state.
- `Recv-Q`: Shows data waiting to be received.
- `Send-Q`: Shows data waiting to be sent.
- `Local Address:Port`: Displays the local address and port.
- `Peer Address:Port`: Displays the remote address and port.

### Practical Observation

The command executed successfully. No listening socket entries were displayed in the captured output.

## 3. ip neigh Command

The `ip neigh` command displays the neighbour table containing information about devices known on the local network.

### Command

```bash
ip neigh
```

### Explanation

- `ip neigh`: Displays the neighbour table.
- `dev`: Specifies the network interface.
- `lladdr`: Displays the link-layer (MAC) address.
- `REACHABLE`: Indicates that the neighbour is reachable.
- `STALE`: Indicates that the neighbour entry has not been recently confirmed.

### Practical Observation

- Network interface: `eth0`
- Neighbour state: `STALE`
- A neighbour entry was displayed in the output.

## Practical Summary

| S. No. | Command | Purpose |
|---|---|---|
| 1 | `traceroute example.com` | Identifies the network path |
| 2 | `ss -tuln` | Displays listening sockets |
| 3 | `ip neigh` | Displays neighbour information |

## Learning Outcome

Through this practical, I learned how to:

- Identify network hops.
- Understand traceroute output.
- Inspect listening network sockets.
- View the local neighbour table.
- Understand network interface and neighbour states.
