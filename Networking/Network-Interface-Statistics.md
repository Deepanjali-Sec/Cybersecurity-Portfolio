# Network Interface Statistics

## Objective

To view network interface statistics using the Linux terminal.

## Command Used

```bash
ip -s link
```

## Command Explanation

- `ip` – Displays and manages network information.
- `-s` – Displays network statistics.
- `link` – Shows network interface details.

## Observations

The command displayed statistics for the loopback (`lo`) and Ethernet (`eth0`) interfaces.

For the `eth0` interface:

- RX Packets: 1419
- RX Errors: 0
- RX Dropped: 0
- TX Packets: 168
- TX Errors: 0
- TX Dropped: 0

## Practical Summary

The `ip -s link` command was used to view network interface statistics, including received and transmitted packets, errors, and dropped packets.

## Learning Outcome

Learned how to monitor network interface statistics and understand RX, TX, errors, and dropped packet values.
