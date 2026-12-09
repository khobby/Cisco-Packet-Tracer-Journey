# Project 01: Building a Basic LAN

## Project Overview

This project demonstrates how to build
a basic Local Area Network (LAN) using
Cisco Packet Tracer.

## Objectives

- Understand basic LAN architecture.
- Connect computers using a switch.
- Configure IPv4 addresses.
- Understand subnet masks.
- Test network connectivity using ping.

## Network Devices

| Device | Quantity |
|---|---|
| Cisco 2960 Switch | 1 |
| PC-PT | 2 |
| Copper Straight-Through Cable | 2 |

## IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.51 | 255.255.255.0 |

## Connectivity Testing

Ping test from PC0 to PC1:

`ping 192.168.10.51`

Ping test from PC1 to PC0:

`ping 192.168.10.10`

## Results

Connectivity testing was performed between PC0 and PC1 using the ICMP ping command.

**Test 1: PC0 to PC1**

```bash
ping 192.168.10.51
```

Result: Successful.

**Test 2: PC1 to PC0**

```bash
ping 192.168.10.10
```

Result: Successful.

### Project Outcome

- Successfully designed a basic LAN.
- Connected two computers through a Cisco 2960 switch.
- Configured static IPv4 addresses.
- Applied a /24 subnet mask.
- Verified communication between both computers.
- Confirmed successful network connectivity.

### Key Lessons Learned

1. How switches facilitate communication within a LAN.
2. How IPv4 addresses identify devices on a network.
3. How subnet masks determine network membership.
4. How ICMP ping helps verify network connectivity.

### Conclusion

This project provided practical experience in designing, configuring and testing a basic Local Area Network using Cisco Packet Tracer.

## Technologies

- Cisco Packet Tracer
- IPv4
- LAN Networking
- ICMP

  ## Project Status
Completed.


## Author

Isaac Nii Otto Quarchey
