# Project 02: Building a LAN Using Multiple Switches

## Project Overview
This project demonstrates how to build and configure a Local Area Network (LAN) using multiple Cisco switches in Cisco Packet Tracer.

The network consists of two Cisco 2960 switches interconnected to provide communication between four PCs across the same network.

## Objectives
- Build a LAN using multiple Cisco switches.
- Establish connections between switches.
- Configure IPv4 addresses on end devices.
- Test connectivity between devices.
- Understand how switches facilitate communication within a LAN.

## Network Topology
**Devices Used:**
- 2 × Cisco 2960 Switches
- 4 × PCs
- Ethernet cables

## IP Addressing Scheme

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.11 | 255.255.255.0 |
| PC2 | 192.168.10.12 | 255.255.255.0 |
| PC3 | 192.168.10.13 | 255.255.255.0 |

**Network Address:** 192.168.10.0/24

## Configuration and Implementation
1. Added two Cisco 2960 switches to the workspace.
2. Added four PCs to the network.
3. Connected the PCs to the switches.
4. Interconnected both switches.
5. Configured IPv4 addresses on all four PCs.
6. Tested communication between devices using the ping command.

## Testing and Verification
## Connectivity Testing

Ping test from PC0 to PC2:

`ping 192.168.10.12`

Ping test from PC3 to PC1:

`ping 192.168.10.11`

## Results

Connectivity testing was performed between PC0 and PC2 & PC3 and PC1 using the ICMP ping command.

**Test 1: PC0 to PC2**

```bash
ping 192.168.10.12
```

Result: Successful.

**Test 2: PC1 to PC0**

```bash
ping 192.168.10.11
```

Result: Successful.

Connectivity was tested using the Command Prompt on the PCs.

The ping tests confirmed successful communication between devices connected to different switches.

## Key Learning Outcomes
- Understanding multi-switch LAN architecture.
- Connecting switches to extend network connectivity.
- Configuring IPv4 addressing.
- Understanding Ethernet communication.
- Verifying network connectivity using ICMP ping.

## Tools Used
- Cisco Packet Tracer
- Cisco 2960 Switches
- IPv4 Networking

## Project Status
Completed.

## Author
Isaac Nii Otto Quarchey
