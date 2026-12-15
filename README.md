# Enterprise Network Design

## Background

This project was part of my second-year networking coursework at Coventry University.

The task involved designing and configuring a simulated enterprise network for three departments with different host requirements.

The network was designed to accommodate a total of 144 departmental hosts and provide connectivity between internal networks and a simulated ISP.

## Tools used

- Cisco Packet Tracer
- Cisco IOS command-line interface
- Ping and traceroute

## Network requirements

| Department | Required hosts |
|---|---:|
| Department 1 | 69 |
| Department 2 | 50 |
| Department 3 | 25 |
| Total | 144 |

The network also required a point-to-point connection between two routers.

## Network design

I used Variable Length Subnet Masking (VLSM) to divide the available IPv4 address space into smaller networks based on the number of hosts required by each department.

This involved calculating:

- Network addresses
- Subnet masks
- Usable host ranges
- Broadcast addresses
- Wildcard masks

Different subnet sizes were used to reduce unnecessary address allocation.

## Router configuration

I configured the router interfaces with the appropriate IP addresses and subnet masks.

EIGRP was configured on both routers to allow them to exchange routing information and communicate with networks that were not directly connected.

I also configured a static default route towards the simulated ISP and redistributed it through EIGRP so that the other router could learn the default route.

## Testing

I used the following Cisco IOS commands to check the network configuration:

- show ip interface brief
- show ip route
- ping
- traceroute

The routing tables confirmed that remote networks were learned through EIGRP.

A successful traceroute between hosts on different departmental networks confirmed that traffic passed through both routers and reached its destination.

## Results

- Designed an addressing scheme for 144 departmental hosts.
- Configured router interfaces and IPv4 subnets.
- Established EIGRP routing between two routers.
- Configured and redistributed a static default route.
- Verified end-to-end network connectivity.

## What I learned

This project improved my understanding of subnetting, routing protocols and how routers communicate across different networks.

It also helped me become more comfortable using Cisco IOS commands and checking routing tables when troubleshooting connectivity.

I now have a better understanding of how network infrastructure works, which is important for developing my network security skills.

## Note

This repository contains a summary of a university networking lab completed in a simulated environment using Cisco Packet Tracer.
