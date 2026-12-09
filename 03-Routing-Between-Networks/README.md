# Project 03: Routing Between Different Networks

## Project Overview

This project demonstrates how to connect two separate Local Area Networks (LANs) using a Cisco 2911 router in Cisco Packet Tracer.

The router enables communication between devices operating on different IP networks through its GigabitEthernet interfaces.

## Objectives

- Understand the role of routers in computer networks.
- Configure router interfaces using Cisco IOS.
- Assign IPv4 addresses to end devices.
- Configure default gateways.
- Establish communication between different networks.
- Verify routing information using the routing table.

## Network Devices

- 1 × Cisco 2911 Router
- 2 × Cisco 2960 Switches
- 4 × End Devices (PCs)

## IP Addressing Scheme

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 192.168.20.12 | 255.255.255.0 | 192.168.20.1 |

## Router Configuration

### GigabitEthernet 0/1

- IP Address: 192.168.10.1
- Subnet Mask: 255.255.255.0

### GigabitEthernet 0/2

- IP Address: 192.168.20.1
- Subnet Mask: 255.255.255.0

Both interfaces were activated using the `no shutdown` command.

## Connectivity Testing

Connectivity was verified using the ping command.

| Source | Destination | Result |
|---|---|---|
| PC0 | PC1 | Successful |
| PC0 | PC2 | Successful |
| PC0 | PC3 | Successful |

The first ping to the remote network experienced a timeout while subsequent requests succeeded.

## Routing Table Verification

The `show ip route` command confirmed:

- 192.168.10.0/24 directly connected through GigabitEthernet0/1.
- 192.168.20.0/24 directly connected through GigabitEthernet0/2.

Both networks appeared in the routing table as directly connected routes (C), with their respective local routes (L).

## Tools Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switches
- IPv4 Addressing
- Cisco IOS CLI

## Key Learning Outcomes

- Understanding routing between separate networks.
- Configuring Cisco router interfaces.
- Understanding directly connected routes.
- Configuring default gateways.
- Using ICMP ping to test connectivity.
- Interpreting Cisco routing tables.

## Project Status

Completed successfully.

## Author

Isaac Nii Otto Quarchey
