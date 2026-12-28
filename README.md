# Enterprise Wireless Network Infrastructure
### Cisco WLC | FlexConnect | RADIUS | Network Security

## Project Overview

An enterprise wireless network infrastructure lab designed and implemented using Cisco Packet Tracer.

The project demonstrates the design, configuration, segmentation, security, management, and troubleshooting of an enterprise network integrating wired and wireless infrastructure.

The architecture combines centralized wireless management through a Wireless LAN Controller (WLC) with FlexConnect Local Switching, enterprise authentication using RADIUS, Layer 3 inter-VLAN routing, network access control, and centralized infrastructure logging.

## Project Objectives

- Design and implement an enterprise wired and wireless network.
- Deploy segmented corporate, IT, and guest wireless networks.
- Configure centralized wireless management using Cisco WLC.
- Implement WPA2-Enterprise authentication using RADIUS.
- Configure FlexConnect Local Switching on wireless access points.
- Implement VLANs, 802.1Q trunks, and inter-VLAN routing.
- Enforce network segmentation using extended ACLs.
- Secure network infrastructure and administrative access.
- Configure DHCP, DNS, NAT/PAT, and infrastructure services.
- Implement centralized Syslog and explore SNMP/NTP monitoring.
- Troubleshoot connectivity, authentication, and configuration issues.

## Technologies and Protocols

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| Cisco IOS | Router and switch configuration |
| Cisco WLC | Centralized wireless management |
| FlexConnect | Local wireless client switching |
| RADIUS | WPA2-Enterprise authentication |
| IEEE 802.1Q | VLAN trunking |
| Inter-VLAN Routing | Communication between permitted VLANs |
| Extended ACLs | Network traffic filtering |
| DHCP | Dynamic IP address assignment |
| DNS | Name resolution |
| NAT/PAT | External network connectivity |
| SSH | Secure administrative access |
| Rapid PVST+ | Spanning Tree Protocol |
| Port Security | Layer 2 access-port protection |
| Syslog | Centralized event logging |
| SNMP | Network device monitoring |
| NTP | Network time synchronization |

## Network Architecture

### Edge Infrastructure
- EDGE-R1
- ISP router
- External network and server

### Core Infrastructure
- CORE-SW1 multilayer switch
- Inter-VLAN routing
- Default routing toward the edge router
- VLAN gateways and ACL enforcement

### Access Infrastructure
- ACCESS-SW1
- ACCESS-SW2
- 802.1Q trunks
- Access-port security
- Rapid PVST+

### Wireless Infrastructure
- WLC-1
- Three wireless access points
- FlexConnect Local Switching
- Corporate, IT, and Guest WLANs

### Authentication and Infrastructure Services
- RADIUS-SRV
- INTERNAL-SRV providing DHCP, DNS, Syslog, and NTP services

### Administration
- Dedicated Admin-PC
- SSH-based device administration
- Management VLAN and management access restrictions

## VLAN and IP Addressing

| VLAN | Name | Subnet | Default Gateway |
|---:|---|---|---|
| 10 | CORPORATE | 10.10.10.0/24 | 10.10.10.1 |
| 20 | IT | 10.10.20.0/24 | 10.10.20.1 |
| 30 | GUEST | 10.10.30.0/24 | 10.10.30.1 |
| 40 | SERVERS | 10.10.40.0/24 | 10.10.40.1 |
| 50 | WLAN-MGMT | 10.10.50.0/24 | 10.10.50.1 |
| 99 | MANAGEMENT | 10.10.99.0/24 | 10.10.99.1 |
| 999 | UNUSED/NATIVE | No routed gateway | N/A |

## Wireless Design

Three WLANs are implemented:

| WLAN | VLAN | Authentication |
|---|---:|---|
| CORPORATE | 10 | WPA2-Enterprise / RADIUS |
| IT | 20 | WPA2-Enterprise / RADIUS |
| GUEST | 30 | WPA2-PSK |

All three access points operate in FlexConnect mode with Local Switching enabled.

Wireless client traffic is locally switched at the access points rather than centrally tunneled through the WLC.

The AP management network uses VLAN 50.

### Observed Wireless Client Connectivity

After restarting the wireless clients, the topology showed visible wireless links to multiple access points. In the captured state, clients appeared connected through LAP-1 and LAP-3, while LAP-2 had no visible client link.

This is an observation of the Packet Tracer topology, not proof of AP load balancing or roaming. Detailed client-to-AP association verification was unavailable through the simulated WLC interface.

## Security Implementation

### Network Segmentation
- Separate VLANs for corporate, IT, guest, servers, wireless management, and infrastructure management.
- Extended ACLs controlling inter-VLAN communication.
- Guest network restrictions.
- Management network restrictions.

### Layer 2 Security
- Unused switch ports administratively disabled.
- Unused ports assigned to VLAN 999.
- Sticky MAC port security on selected wired endpoint ports.
- Restrict-mode violation handling.
- Rapid PVST+.
- PortFast and BPDU Guard on designated edge ports.

### Administrative Security
- SSH version 2.
- Local administrator authentication.
- RSA key-based SSH infrastructure.
- VTY access restrictions using a management ACL.
- Console authentication.
- Telnet disabled on configured VTY lines.

## Infrastructure Monitoring

### Syslog
Centralized Syslog forwarding is configured on the enterprise routers and switches.

Successful log delivery was verified on INTERNAL-SRV.

### SNMP
Read-only SNMP community configuration and polling were explored.

SNMP GET polling was successfully demonstrated against EDGE-R1. Polling against CORE-SW1 timed out.

### NTP
An internal NTP server was configured.

Server reachability was observed, but successful clock synchronization was not conclusively verified.

## Testing and Troubleshooting

Practical configuration and troubleshooting included:

- DHCP allocation and wireless VLAN assignment.
- Wireless SSID visibility and association.
- RADIUS authentication.
- Inter-VLAN connectivity.
- DNS resolution.
- ACL enforcement and network segmentation.
- Port security and sticky MAC learning.
- SSH administrative access.
- Centralized Syslog delivery.
- SNMP polling.
- NTP synchronization troubleshooting.

Testing results and observed limitations are documented separately.

## Known Limitations

This project was developed in Cisco Packet Tracer. Some features and behaviors are simulator-dependent.

Known limitations include:

- Certain HTTP/HTTPS management-disable commands were unsupported on simulated devices.
- CORE-SW1 SNMP polling timed out despite community configuration.
- WLC SNMP community configuration was unavailable through the simulated management interface.
- WLC Syslog configuration was unavailable.
- NTP server reachability was observed, but synchronization remained unverified.
- After restarting wireless clients, the topology displayed wireless links to more than one AP. LAP-2 had no visible client link in the captured state.
- Packet Tracer did not expose the WLC client-association details needed to independently verify every client-to-AP association. No load-balancing or roaming behavior is claimed.

These limitations are documented rather than represented as successfully implemented functionality.

## Repository Structure

```text
enterprise-wireless-network-infrastructure/
├── configs/
├── documentation/
│   ├── NETWORK_DESIGN.md
│   ├── IP_ADDRESSING.md
│   ├── SECURITY_DESIGN.md
│   └── TROUBLESHOOTING.md
├── screenshots/
├── testing/
│   ├── CONNECTIVITY_TESTS.md
│   ├── SECURITY_TESTS.md
│   └── FAILURE_SCENARIOS.md
├── topology/
│   └── wlc-radius-network-lab.pkt
├── README.md
└── .gitignore
```

## Project Status

The network has been configured and tested in Cisco Packet Tracer.

The repository includes the Packet Tracer topology, device configurations, network design documentation, testing results, troubleshooting notes, and supporting screenshots.

Known simulator limitations and unsuccessful verification attempts are documented separately.

## Scope

This is an educational networking portfolio project built in a simulated environment. It demonstrates practical enterprise networking concepts and configuration workflows. It is not a production deployment.
