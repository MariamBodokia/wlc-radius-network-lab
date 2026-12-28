# IP Addressing and VLAN Reference

## 1. Overview

The network uses IPv4 addressing with dedicated /24 subnets
for user, server, wireless management and administrative networks.

Inter-VLAN routing is provided by CORE-SW1.

## 2. VLAN Addressing Plan

| VLAN | Name | Network | Gateway |
|---:|---|---|---|
| 10 | CORPORATE | 10.10.10.0/24 | 10.10.10.1 |
| 20 | IT | 10.10.20.0/24 | 10.10.20.1 |
| 30 | GUEST | 10.10.30.0/24 | 10.10.30.1 |
| 40 | SERVERS | 10.10.40.0/24 | 10.10.40.1 |
| 50 | WLAN-MGMT | 10.10.50.0/24 | 10.10.50.1 |
| 99 | MANAGEMENT | 10.10.99.0/24 | 10.10.99.1 |
| 999 | UNUSED/NATIVE | No routed subnet | N/A |

## 3. Infrastructure Address Assignments

| Device | Interface / Role | IP Address |
|---|---|---|
| CORE-SW1 | VLAN 10 | 10.10.10.1 |
| CORE-SW1 | VLAN 20 | 10.10.20.1 |
| CORE-SW1 | VLAN 30 | 10.10.30.1 |
| CORE-SW1 | VLAN 40 | 10.10.40.1 |
| CORE-SW1 | VLAN 50 | 10.10.50.1 |
| CORE-SW1 | VLAN 99 | 10.10.99.1 |
| EDGE-R1 | Gi0/0/1 | 10.255.0.1/30 |
| CORE-SW1 | Gi1/0/1 | 10.255.0.2/30 |
| EDGE-R1 | Gi0/0/0 | 198.51.100.2/30 |
| WLC-1 | Management | 10.10.50.254 |
| RADIUS-SRV | Server interface | 10.10.40.10 |
| INTERNAL-SRV | Server interface | 10.10.40.20 |
| ACCESS-SW1 | VLAN 99 | 10.10.99.11 |
| ACCESS-SW2 | VLAN 99 | 10.10.99.12 |
| Admin-PC | Management network | 10.10.99.100 |

## 4. Default Gateways

| Network | Default Gateway |
|---|---|
| VLAN 10 | 10.10.10.1 |
| VLAN 20 | 10.10.20.1 |
| VLAN 30 | 10.10.30.1 |
| VLAN 40 | 10.10.40.1 |
| VLAN 50 | 10.10.50.1 |
| VLAN 99 | 10.10.99.1 |
| WAN | 198.51.100.1 |

## 5. DHCP and DNS

INTERNAL-SRV provides DHCP and DNS services.

CORE-SW1 uses DHCP relay configuration to forward requests
from the relevant client VLANs to 10.10.40.20.

Exact DHCP pool ranges and exclusions are maintained in
the Packet Tracer implementation.

## 6. Routing

CORE-SW1 uses a default route toward EDGE-R1:

10.255.0.1

EDGE-R1 uses a route toward the internal 10.10.0.0/16
address space through CORE-SW1:

10.255.0.2

The external default route on EDGE-R1 points to:

198.51.100.1

## 7. NAT/PAT

EDGE-R1 performs PAT using its WAN interface.

The NAT source ACL includes:

- 10.10.10.0/24
- 10.10.20.0/24
- 10.10.30.0/24

Server and management networks are not included in
the configured NAT source ACL.

## 8. Addressing Scope

This addressing plan documents the configured infrastructure.

Dynamic client addresses are assigned through DHCP.
The Packet Tracer project remains the authoritative
reference for individual client leases and DHCP pool details.
