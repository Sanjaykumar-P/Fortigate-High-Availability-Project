# FortiGate High Availability – Enterprise Campus Network Project

## Project Overview

This project focuses on designing, implementing, securing, and monitoring an enterprise campus network using **EVE-NG** as part of my Academic Network Security Training.

The project was developed based on a predefined network requirement document. I started by understanding the requirements, designing the network topology, planning the IP addressing scheme, and implementing the network infrastructure step by step.

The primary objective was to build a reliable, redundant, segmented, and centrally monitored enterprise network using Cisco switching technologies, FortiGate firewalls, dual Internet service providers, and Zabbix Network Monitoring.

This project gave me practical exposure to network infrastructure implementation, firewall administration, high availability, network troubleshooting, and infrastructure monitoring.

## Project Objectives

- Design and implement an enterprise campus network topology.
- Implement VLAN-based network segmentation.
- Configure Layer 2 and Layer 3 switching.
- Implement inter-VLAN routing and DHCP services.
- Configure HSRP for gateway redundancy.
- Implement EtherChannel using LACP.
- Configure Spanning Tree Protocol for loop prevention.
- Deploy FortiGate firewalls in High Availability mode.
- Implement dual ISP connectivity with automatic failover.
- Configure firewall security policies and Virtual IP (VIP).
- Implement network access control using ACLs.
- Monitor network infrastructure using Zabbix and SNMPv3.
- Configure monitoring alerts, dashboards, and network maps.

## Network Architecture

The network architecture consists of the following components:

| Component | Quantity | Purpose |
|---|---:|---|
| FortiGate Firewalls | 2 | Firewall security, NAT and HA |
| ISP Routers | 2 | Primary and backup Internet connectivity |
| Distribution Switches | 2 | Inter-VLAN routing and redundancy |
| Access Switches | 5 | End-device connectivity |
| Linux Servers | 4 | Web, DHCP, Backup and Zabbix |
| End Devices | 8 | Client connectivity |
| Monitoring Platform | 1 | Zabbix infrastructure monitoring |

## Network Topology

The network follows a hierarchical campus network architecture consisting of:

1. Internet Edge – Dual ISP connectivity.
2. Firewall Layer – Two FortiGate firewalls configured in HA.
3. Distribution Layer – Two Layer 3 switches providing gateway redundancy and inter-VLAN routing.
4. Access Layer – Five access switches connecting end devices and servers.
5. Server Layer – Dedicated servers for web hosting, DHCP, backup and monitoring.

## VLAN and IP Addressing Scheme

| VLAN ID | VLAN Name | Network |
|---|---|---|
| 10 | USERS | 192.168.10.0/24 |
| 20 | HR | 192.168.20.0/24 |
| 30 | MANAGERS | 192.168.30.0/24 |
| 40 | SUPPORT | 192.168.40.0/24 |
| 50 | SERVERS | 192.168.50.0/24 |
| 99 | MANAGEMENT | 192.168.99.0/24 |
| 100 | VOICE | 192.168.100.0/24 |
| 201 | FW-LINK1 | 10.0.1.0/29 |
| 202 | FW-LINK2 | 10.0.2.0/29 |
| 999 | NATIVE | No IP addressing |

### Server Addressing

| Server | IP Address | Purpose |
|---|---|---|
| WEB | 192.168.50.10 | Internal Web Server |
| DHCP | 192.168.50.20 | Centralized DHCP Server |
| BACKUP | 192.168.50.30 | Backup Server |
| ZABBIX | 192.168.50.40 | Network Monitoring Server |

## Technologies and Tools

- **Network Simulation:** EVE-NG
- **Firewalls:** FortiGate
- **Switching:** Cisco Layer 2 and Layer 3
- **Routing:** Inter-VLAN Routing, OSPF
- **Gateway Redundancy:** HSRP
- **Link Aggregation:** EtherChannel (LACP)
- **Loop Prevention:** Spanning Tree Protocol (STP)
- **Network Segmentation:** VLANs
- **Access Control:** Access Control Lists (ACLs)
- **Network Services:** DHCP, DHCP Relay, NAT
- **Firewall Availability:** FortiGate High Availability
- **Internet Redundancy:** Dual ISP Failover
- **Network Monitoring:** Zabbix
- **Monitoring Protocol:** SNMPv3

---

## Implementation Details

### 1. Network Requirement Analysis and Topology Design

- Studied the complete project requirements before starting implementation.
- Analysed the network architecture and identified the required devices and connectivity.
- Designed the enterprise campus topology in EVE-NG.
- Planned VLANs, subnet allocation, device connectivity and network segmentation.
- Identified redundancy requirements across the distribution and firewall layers.

### 2. Access Layer Switching

- Configured five Cisco Access Switches.
- Assigned appropriate hostnames and management configurations.
- Created VLANs for different departments.
- Configured access ports for end devices.
- Configured trunk links between access and distribution switches.
- Implemented Voice VLAN configuration where required.

### 3. Distribution Layer and Redundancy

- Configured two Cisco Layer 3 Distribution Switches (DSW1 and DSW2).
- Configured 802.1Q trunking between network devices.
- Implemented EtherChannel using LACP between DSW1 and DSW2.
- Configured Spanning Tree Protocol.
- Configured DSW1 as the STP Root Primary and DSW2 as the Root Secondary.
- Implemented HSRP to provide redundant default gateways.
- Configured gateway priorities and preemption.

### 4. Inter-VLAN Routing and DHCP

- Configured Switch Virtual Interfaces (SVIs) for the required VLANs.
- Implemented inter-VLAN routing between departmental networks.
- Configured DHCP scopes for client VLANs.
- Implemented DHCP Relay using the `ip helper-address` command.
- Verified IP address allocation and communication between VLANs.

### 5. FortiGate Firewall Implementation

- Configured two FortiGate firewall appliances.
- Configured WAN and LAN connectivity.
- Configured firewall interfaces and network connectivity towards the distribution switches.
- Implemented firewall security policies.
- Configured Source NAT for outbound Internet connectivity.
- Configured Virtual IP (VIP) for publishing the internal web server.
- Applied access control policies to manage network traffic.

### 6. FortiGate High Availability (HA)

- Configured a High Availability cluster between two FortiGate firewalls.
- Configured Active-Passive HA mode.
- Configured HA priorities for primary and secondary firewalls.
- Configured dedicated HA heartbeat connections.
- Verified synchronization and failover behaviour between the firewalls.

### 7. Dual ISP Connectivity and Failover

- Configured two ISP connections.
- Implemented primary and backup Internet connectivity.
- Configured routing and link monitoring for Internet availability.
- Tested ISP failover scenarios.
- Verified that Internet connectivity could continue through the backup ISP when the primary ISP connection became unavailable.

### 8. Network Access Control Using ACLs

- Configured ACLs on both distribution switches.
- Implemented traffic restrictions between departmental VLANs.
- Applied access restrictions to protect sensitive network segments.
- Verified permitted and denied traffic flows.

### 9. Network Monitoring Using Zabbix and SNMPv3

One of the important parts of this project was learning and implementing infrastructure monitoring.

As a Network Security Engineer, configuring network devices is not the only responsibility. Monitoring device availability, network health, interfaces and potential failures is equally important.

For this implementation, I deployed and explored **Zabbix** as the centralized network monitoring platform.

#### Monitoring Implementation

Integrated the following infrastructure components into Zabbix:

| Device Category | Quantity |
|---|---:|
| Distribution Switches | 2 |
| Access Switches | 5 |
| Linux Servers | 4 |
| FortiGate Firewalls | 2 |
| **Total** | **13** |

#### Monitoring Activities

- Configured SNMPv3-based monitoring.
- Added Cisco Distribution and Access Switches to Zabbix.
- Integrated FortiGate firewalls into the monitoring platform.
- Added Linux servers for infrastructure monitoring.
- Explored host configuration and monitoring templates.
- Created monitoring dashboards.
- Configured network maps to visualize infrastructure connectivity.
- Explored alert and trigger configuration for monitoring events.
- Monitored device availability and interface status.

#### Learning Experience

This was my first hands-on experience working with a centralized network monitoring platform.

Initially, I faced several challenges while integrating devices and configuring monitoring. However, troubleshooting these issues helped me understand how Zabbix works, how SNMPv3 enables secure monitoring, and how to create dashboards, network maps and alerts.

This experience helped me understand the importance of proactive infrastructure monitoring and visibility.

---

## Verification and Testing

After completing the implementation, I performed connectivity and redundancy verification.

| Test Scenario | Expected Behaviour |
|---|---|
| Inter-VLAN connectivity | Communication between permitted VLANs |
| DHCP Relay | Clients receive addresses from the centralized DHCP server |
| HSRP | Secondary distribution switch can take over gateway responsibility |
| EtherChannel | Port-channel remains operational if one member link fails |
| STP | DSW1 acts as Root Primary and DSW2 as Root Secondary |
| Firewall HA | Secondary FortiGate takes over if the primary fails |
| Dual ISP Failover | Internet traffic switches to the backup ISP |
| Firewall VIP | External access reaches the internal web server through the configured VIP |
| ACL Verification | Restricted traffic is blocked as configured |
| SNMPv3 Monitoring | Network devices are monitored through Zabbix |
| Zabbix Alerts | Monitoring events can generate configured alerts |

## Challenges and Learning Outcomes

During this project, I encountered several challenges, particularly while configuring firewall connectivity, implementing redundancy and integrating network devices into Zabbix.

The monitoring implementation was a new learning experience for me. I spent time troubleshooting SNMPv3 integration, understanding monitoring configurations, creating dashboards, configuring alerts and building network maps.

### Key Learning Outcomes

- Improved understanding of enterprise campus network architecture.
- Gained practical experience with Cisco Layer 2 and Layer 3 switching.
- Improved knowledge of network redundancy and high availability.
- Gained hands-on experience with FortiGate firewall configuration.
- Understood dual ISP failover and firewall HA implementation.
- Learned to implement VLAN segmentation and ACL-based traffic control.
- Gained practical exposure to SNMPv3 and Zabbix monitoring.
- Improved troubleshooting and network verification skills.
- Understood the importance of proactive network monitoring.

## Project Information

| Detail | Information |
|---|---|
| Project | FortiGate High Availability – Enterprise Campus Network |
| Environment | EVE-NG |
| Project Type | Academic Training Project |
| Domain | Network Engineering and Network Security |
| Focus Areas | Routing, Switching, Firewall Security, Redundancy and Monitoring |

## Conclusion

This project was a valuable hands-on learning experience that helped me connect networking fundamentals with practical network security implementation.

Instead of focusing only on configuring network devices, I also explored infrastructure monitoring, network visibility, fault detection and redundancy verification.

Working with Cisco switching, FortiGate firewalls, dual ISP connectivity, High Availability and Zabbix gave me a better understanding of how enterprise network infrastructure can be designed, secured, monitored and maintained.

**Learning continuously, troubleshooting consistently, and building practical network security skills.**

---

### Author

**Sanjaykumar P**

Network Security Engineer | CCNA | CCNP Routing & Switching | Fortinet

- LinkedIn: https://www.linkedin.com/in/sanjaykumar77/
- GitHub: https://github.com/Sanjaykumar-P

### Tags

`FortiGate` `Cisco` `EVE-NG` `NetworkSecurity` `NetworkEngineering` `Zabbix` `SNMPv3` `HighAvailability` `HSRP` `OSPF` `VLAN` `EtherChannel` `DualISP` `Firewall`
