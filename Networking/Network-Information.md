# Network Information

## Introduction

In this practical, I learned how to view network information and check network connectivity using basic networking commands in Kali Linux.

## 1. ip addr Command

The `ip addr` command displays network interfaces and their IP addresses.

**Command:**
```bash
ip addr
```

**Explanation:**
- `lo`: Represents the loopback interface.
- `eth0`: Represents the Ethernet interface.
- `inet`: Displays the IPv4 address.
- `inet6`: Displays the IPv6 address.
- `link/ether`: Displays the MAC address.
- `UP`: Indicates that the interface is enabled.

**Practical Observation:**

- Loopback IP: `127.0.0.1`
- Ethernet IP: `Private IPv4 aadress (hidden)`
- Interface: `eth0`

## 2. ip route Command

The `ip route` command displays the routing table of the system.

**Command:**
```bash
ip route
```

**Explanation:**
- `default`: Represents the default route.
- `via`: Displays the gateway IP address.
- `dev`: Specifies the network interface.
- `proto`: Indicates how the route was configured.
- `src`: Displays the source IP address.
- `metric`: Represents the route preference value.

**Practical Observation:**

- Gateway IP: `Default gateway (hidden)`
- Interface: `eth0`
- Source IP: `Private IPv4 address (hidden)`
- Local Network: `Local network (hidden)`

## 3. ping Command

The `ping` command checks network connectivity between two devices.

**Command:**
```bash
ping -c 4 <Your_Gateway_IP>
```

**Explanation:**
- `ping`: Sends network test packets.
- `-c 4`: Sends four packets.
- `time`: Displays response time.
- `TTL`: Stands for Time To Live.
- Packet loss: Shows the percentage of packets that did not receive a reply.

**Practical Observation:**

The default gateway was used as the destination to test network connectivity.

## 4. hostname Command

The `hostname` command displays the name of the current computer system.

**Command:**
```bash
hostname
```

**Output:**
```text
kali
```

**Explanation:**

The hostname of my Kali Linux system is `kali`.

## 5. ip link Command

The `ip link` command displays information about network interfaces.

**Command:**
```bash
ip link
```

**Explanation:**
- Displays network interface names.
- Shows interface status.
- Displays MAC address information.
- Shows broadcast and multicast flags.
- Displays MTU information.

**Practical Observation:**

The following interfaces were displayed:

- `lo`: Loopback interface.
- `eth0`: Ethernet interface.
- `UP`: Interface is enabled.
- `LOWER_UP`: Network link is operational.

## Practical Summary

| S. No. | Command | Purpose |
|---|---|---|
| 1 | `ip addr` | Displays IP addresses |
| 2 | `ip route` | Displays routing table |
| 3 | `ping` | Checks network connectivity |
| 4 | `hostname` | Displays system hostname |
| 5 | `ip link` | Displays network interfaces |

## Learning Outcome

Through this practical, I learned how to:

- Identify network interfaces.
- View IP and MAC addresses.
- Understand the default gateway.
- Read the routing table.
- Check network connectivity.
- Identify the system hostname.
- Inspect network interface status using Kali Linux.
