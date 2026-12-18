# TCP and UDP Connections

## Objective

To view TCP and UDP socket information using the `ss` command in Kali Linux.

## Commands Used

### 1. Display TCP and UDP Sockets

```bash
ss -tuna
```

- `ss` – Displays socket information.
- `-t` – Shows TCP sockets.
- `-u` – Shows UDP sockets.
- `-n` – Displays numerical addresses and port numbers.
- `-a` – Shows all sockets.

### 2. Display TCP Sockets

```bash
ss -tan
```

- `-t` – Shows TCP sockets.
- `-a` – Shows all TCP sockets.
- `-n` – Displays numerical addresses and port numbers.

### 3. Display UDP Sockets

```bash
ss -uan
```

- `-u` – Shows UDP sockets.
- `-a` – Shows all UDP sockets.
- `-n` – Displays numerical addresses and port numbers.

## Observations

- The first command displayed UDP socket information.
- The second command did not show any TCP socket entries.
- The third command displayed UDP socket information.
- The UDP output showed the state as ESTAB.
- Receive Queue (Recv-Q) and Send Queue (Send-Q) values were 0.

## Practical Summary

The `ss` command was used to inspect TCP and UDP socket information and understand the difference between TCP and UDP socket displays.

## Learning Outcome

Learned how to use the `ss` command to view TCP and UDP sockets and interpret basic socket information.
