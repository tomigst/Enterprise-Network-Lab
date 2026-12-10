# Enterprise Network Design & Troubleshooting Lab

## Project Overview

A hands-on enterprise networking lab built using Cisco Packet Tracer, simulating a small corporate network with two departments: IT and Sales.

The project demonstrates fundamental networking skills relevant to Junior NOC Technician, Network Support, and IT Support positions.

## Technologies Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- VLANs and IEEE 802.1Q Trunking
- Inter-VLAN Routing (Router-on-a-Stick)
- DHCP
- IPv4 Networking
- ICMP Connectivity Testing
- Network Troubleshooting

## Network Topology

The simulated network consists of:

- 1 Cisco Router (2911)
- 1 Cisco Switch (2960)
- 4 End-User PCs
- 2 Separate Department VLANs

## VLAN Configuration

| VLAN ID | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Sales | 192.168.20.0/24 | 192.168.20.1 |

PC0 and PC1 belong to VLAN 10, while PC2 and PC3 belong to VLAN 20.

## Network Implementation

### 1. VLAN Segmentation

Configured two VLANs on the Cisco 2960 switch to logically separate the IT and Sales departments.

### 2. Inter-VLAN Routing

Configured IEEE 802.1Q trunking between the switch and router, using router subinterfaces to enable communication between VLAN 10 and VLAN 20.

### 3. DHCP Configuration

Configured DHCP pools on the Cisco router to automatically assign IPv4 addresses, subnet masks, default gateways, and DNS server settings to client devices.

### 4. Connectivity Verification

Performed ICMP ping tests between devices in different VLANs.

A successful connectivity test between PC0 and PC2 returned:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

### 5. Network Troubleshooting

Simulated a network outage by administratively disabling switch interface FastEthernet0/3.

Verified connectivity failure using ICMP ping testing, then restored the interface using the `no shutdown` command.

Confirmed that connectivity was restored after the corrective action.

## Skills Demonstrated

- Basic Enterprise Network Design
- VLAN Configuration and Segmentation
- Switch Port Configuration
- Router Configuration
- DHCP Administration
- Inter-VLAN Routing
- Network Connectivity Testing
- Basic Incident Diagnosis and Resolution
- Cisco IOS Command-Line Interface

## Project File

The complete network simulation is available in `Enterprise-Network-Lab.pkt`.

Open the file using Cisco Packet Tracer to inspect the network topology and device configurations.

## Purpose

This project was created as a practical networking exercise to develop hands-on skills and demonstrate foundational knowledge for entry-level IT Support and Network Operations Center (NOC) roles.

## Network Topology

![Enterprise Network Topology](network-topology.png)

## Connectivity Verification

The following screenshot demonstrates successful inter-VLAN communication with 0% packet loss.

![Successful Ping Test](ping-test.png)
