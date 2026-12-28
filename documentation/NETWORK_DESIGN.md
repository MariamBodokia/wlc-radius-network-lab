# Network Architecture and Design

## 1. Architecture Overview

The project implements an enterprise wired and wireless network using Cisco Packet Tracer.

The architecture combines a multilayer core switch, Layer 2 access switches, an edge router, a Wireless LAN Controller (WLC), FlexConnect access points, centralized RADIUS authentication, and internal network services.

The design separates user traffic, infrastructure management, wireless management, and server resources into dedicated VLANs.

## 2. Physical and Logical Components

| Component | Device | Responsibility |
|---|---|---|
| Network Edge | EDGE-R1 | Enterprise edge routing and external connectivity |
| Core | CORE-SW1 | Inter-VLAN routing, VLAN gateways, ACL enforcement |
| Access | ACCESS-SW1 | Wired and wireless access connectivity |
| Access | ACCESS-SW2 | Wireless access connectivity |
| Wireless Management | WLC-1 | Centralized WLAN and AP management |
| Wireless Access | LAP/AP devices 1–3 | Wireless client connectivity |
| Authentication | RADIUS-SRV | Enterprise wireless authentication |
| Internal Services | INTERNAL-SRV | DHCP, DNS, Syslog and NTP |
| Administration | Admin-PC | Network device administration |
| External Network | ISP-R1 / EXTERNAL-SRV | External connectivity simulation |

## 3. Network Topology

The following diagram represents the logical relationships between the main infrastructure components.

```text
                       EXTERNAL NETWORK
                              |
                            ISP-R1
                              |
                           EDGE-R1
                         10.255.0.1
                              |
                         10.255.0.0/30
                              |
                         CORE-SW1
                         10.255.0.2
                              |
          +-------------------+-------------------+
          |                   |                   |
       ACCESS-SW1         ACCESS-SW2             WLC-1
          |                   |                   |
      +---+---+              AP-3              AP-1 / AP-2
      |       |                                  |
     AP-1    AP-2                          Wireless Clients

          CORE-SW1 also connects to:

          +-----------------------------+
          |                             |
       Admin-PC                    Server Network
       VLAN 99                          VLAN 40
                                  +------+------+
                                  |             |
                              RADIUS-SRV   INTERNAL-SRV
                                            DHCP / DNS
                                            Syslog / NTP
```

Note: The diagram is a simplified logical representation. Refer to the Packet Tracer topology file for the actual physical connections and interface assignments.

## 4. Core and Access Architecture

### CORE-SW1

CORE-SW1 is the central Layer 3 switching device.

Responsibilities include:

- Inter-VLAN routing.
- Default gateway services for internal VLANs.
- DHCP relay using IP helper addresses.
- Extended ACL enforcement.
- Trunk connectivity to access switches and WLC.
- Routed connectivity to EDGE-R1.
- Rapid PVST+ root bridge placement.

The routed uplink to EDGE-R1 uses:

- CORE-SW1: 10.255.0.2/30
- EDGE-R1: 10.255.0.1/30

A default route directs external traffic toward EDGE-R1.

### Access Switches

ACCESS-SW1 and ACCESS-SW2 provide Layer 2 connectivity.

Their responsibilities include:

- Connecting wireless access points.
- Carrying permitted VLANs over 802.1Q trunks.
- Maintaining the separation of wireless and management traffic.
- Applying appropriate Layer 2 security controls.

The access switches use CORE-SW1 as their upstream switching and routing infrastructure.

## 5. Wireless Architecture

### Wireless LAN Controller

WLC-1 provides centralized management of the wireless infrastructure.

It manages WLAN configuration and access point operation.

### FlexConnect Local Switching

All three access points are configured in FlexConnect mode with Local Switching enabled.

In this architecture:

- The WLC centrally manages WLAN and AP configuration.
- Wireless client data traffic is locally switched at the AP.
- Client traffic enters the wired network through the AP-connected access switch.
- The appropriate VLAN is used for the wireless client traffic.

This separates wireless management from the forwarding path of locally switched client data.

### Observed Client Connectivity

After restarting the wireless clients, the Packet Tracer topology displayed wireless links to multiple access points.

In the captured topology:
- LAP-1 displayed wireless links to client devices.
- LAP-3 displayed wireless links to client devices.
- LAP-2 had no visible client link.

This does not indicate a configuration failure. An operational AP does not need to have an associated client at all times.

The WLC client-monitor view was unavailable in the Packet Tracer simulation, so individual client-to-AP associations could not be independently verified through the controller. The topology observation is not presented as evidence of load balancing or roaming.

### WLAN and VLAN Mapping

| WLAN | VLAN | Authentication |
|---|---:|---|
| CORPORATE | 10 | WPA2-Enterprise / RADIUS |
| IT | 20 | WPA2-Enterprise / RADIUS |
| GUEST | 30 | WPA2-PSK |

AP management uses VLAN 50.

## 6. Authentication Architecture

RADIUS-SRV provides centralized authentication for enterprise wireless access.

The authentication process involves:

1. A wireless client attempts to connect to an enterprise WLAN.
2. The access point and WLC participate in the configured wireless authentication process.
3. Authentication requests are handled through the RADIUS infrastructure.
4. The RADIUS server validates the supplied credentials.
5. Successful authentication permits wireless access according to the WLAN configuration.

The guest WLAN uses WPA2-PSK rather than enterprise RADIUS authentication.

The project uses one RADIUS server.

## 7. VLAN and Network Segmentation

The network uses dedicated VLANs to separate traffic by function.

| VLAN | Name | Network | Purpose |
|---:|---|---|---|
| 10 | CORPORATE | 10.10.10.0/24 | Corporate wireless clients |
| 20 | IT | 10.10.20.0/24 | IT wireless clients |
| 30 | GUEST | 10.10.30.0/24 | Guest wireless clients |
| 40 | SERVERS | 10.10.40.0/24 | Internal infrastructure services |
| 50 | WLAN-MGMT | 10.10.50.0/24 | Wireless infrastructure management |
| 99 | MANAGEMENT | 10.10.99.0/24 | Network administration |
| 999 | UNUSED/NATIVE | No routed gateway | Unused-port and native VLAN designation |

Each routed VLAN has a corresponding gateway configured on CORE-SW1.

## 8. Network Services

### DHCP
INTERNAL-SRV provides dynamic addressing for the wireless client VLANs.

CORE-SW1 uses DHCP relay configuration to forward client DHCP requests to the server.

### DNS
INTERNAL-SRV provides internal DNS services.

### RADIUS
RADIUS-SRV handles enterprise wireless authentication.

### NAT/PAT
EDGE-R1 provides the configured external connectivity and address translation functionality.

### Syslog
Enterprise routers and switches forward logs to INTERNAL-SRV.

### NTP
INTERNAL-SRV is configured as the internal time server. Successful synchronization was not conclusively verified in the simulator.

## 9. Routing and Traffic Flow

### Internal Communication

Traffic between VLANs is routed by CORE-SW1.

Extended ACLs determine which inter-VLAN communication is permitted.

### External Communication

Internal traffic requiring external connectivity is forwarded from CORE-SW1 toward EDGE-R1.

EDGE-R1 handles the configured external routing and NAT/PAT functionality.

### Guest Traffic

Guest traffic is separated into VLAN 30.

The GUEST-IN ACL restricts access to internal enterprise networks while permitting explicitly allowed services and external connectivity.

### Management Traffic

Network administration uses VLAN 99.

Administrative SSH access is restricted through the configured management ACL.

## 10. Security Architecture

The implementation includes:

- VLAN-based network segmentation.
- Extended ACLs for inter-VLAN traffic control.
- Guest network isolation.
- SSH version 2.
- Local administrative authentication.
- VTY access restrictions.
- Console authentication.
- Sticky MAC port security.
- Restrict-mode violation handling.
- Rapid PVST+.
- PortFast and BPDU Guard on designated edge ports.
- Unused switch-port shutdown.
- Unused-port assignment to VLAN 999.
- Centralized Syslog forwarding.

## 11. Design Scope and Limitations

This is an educational network simulation, not a production deployment.

The architecture intentionally uses a simplified infrastructure to demonstrate enterprise networking concepts.

Known simulator limitations and unresolved monitoring behavior are documented in the project README and troubleshooting documentation.

The topology uses single instances of several infrastructure components, including the core switch, edge router, WLC, and RADIUS server.

These are characteristics of the project scope rather than claims of high availability.

## 12. Reference Implementation

The complete simulated implementation is available in:

`topology/wlc-radius-network-lab.pkt`
