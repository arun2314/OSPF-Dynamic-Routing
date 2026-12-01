# OSPF Dynamic Routing Using Cisco Packet Tracer

## Project Overview

This project demonstrates the implementation of Open Shortest Path First (OSPF), a dynamic routing protocol, using Cisco Packet Tracer.

The main objective of this project is to establish communication between multiple networks by enabling routers to dynamically exchange routing information and calculate the shortest path to destination networks using the Shortest Path First (SPF) algorithm.

## Network Topology

![Network Topology](Images/Network-Topology.png)

## Project Objectives

- Design a multi-router network.
- Configure IPv4 addressing.
- Implement OSPF dynamic routing.
- Establish OSPF neighbor relationships.
- Enable communication between different networks.
- Understand shortest path calculation.
- Verify routing tables and end-to-end connectivity.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Open Shortest Path First (OSPF)
- Dynamic Routing
- IPv4 Addressing
- ICMP

## Routing Protocol

OSPF is a link-state routing protocol that uses cost as its routing metric. It uses Dijkstra's Shortest Path First (SPF) algorithm to determine the lowest-cost path to a destination network.

### OSPF Characteristics

| Parameter | Description |
|---|---|
| Protocol Type | Link State |
| Routing Type | Dynamic Routing |
| Metric | Cost |
| Algorithm | Dijkstra's SPF Algorithm |
| Administrative Distance | 110 (Cisco default) |
| IP Protocol Number | 89 |
| Backbone Area | Area 0 |
| Hello Interval | 10 Seconds (Ethernet default) |
| Dead Interval | 40 Seconds (Ethernet default) |
| Multicast Addresses | 224.0.0.5 and 224.0.0.6 |
| Hop Count Limitation | No RIP-style hop count limit |
| IPv4 Version | OSPFv2 |

## Network Implementation

- Configure IP addresses on router interfaces and end devices.
- Enable router interfaces.
- Configure OSPF on each router.
- Advertise directly connected networks.
- Establish OSPF neighbor relationships.
- Exchange link-state information.
- Calculate the shortest path using the SPF algorithm.
- Verify dynamically learned routes.
- Test communication between different networks.

## Verification Commands

| Command | Purpose |
|---|---|
| `show ip route` | Display routing table |
| `show ip ospf` | Display OSPF process information |
| `show ip ospf neighbor` | Verify OSPF neighbor relationships |
| `show ip ospf database` | Display link-state database |
| `show ip ospf interface` | Display OSPF interface information |
| `show ip protocols` | Verify routing protocol configuration |
| `show ip interface brief` | Verify interface status |
| `show running-config` | Display device configuration |
| `ping` | Verify network connectivity |
| `traceroute` | Identify packet traversal path |

Routes marked with **O** in the routing table indicate OSPF intra-area routes. Other OSPF route codes include O IA, O E1 and O E2.

## Connectivity Testing

Connectivity can be verified by performing ping tests between end devices belonging to different networks, examining OSPF neighbor relationships and checking dynamically learned routes in the routing tables.

## Expected Outcome

Successful end-to-end communication between different networks through dynamically learned OSPF routes, without manually configuring static routes for each remote network.

## Repository Structure

- `Configurations/` – Router configuration files.
- `Image/` – Network topology and connectivity testing screenshots.
- `Network-Design/` – Cisco Packet Tracer project file.
- `README.md` – Project documentation.

## Learning Outcomes

- Understanding link-state routing protocols.
- Configuring OSPF on Cisco routers.
- Understanding Dijkstra's SPF algorithm.
- Understanding OSPF cost and administrative distance.
- Establishing OSPF neighbor relationships.
- Understanding link-state databases.
- Analyzing routing tables.
- Verifying end-to-end network connectivity.
- Troubleshooting dynamic routing issues.

## Conclusion

This project demonstrates how OSPF enables routers to dynamically exchange link-state information, calculate optimal routing paths and establish communication between multiple interconnected networks.
