# Network Security Design

## 1. Overview

Security in this project is implemented through network segmentation,
wireless authentication, traffic filtering, restricted administrative
access, and Layer 2 switch protections.

The implementation was built and tested in Cisco Packet Tracer.
The controls described below reflect the configurations used in the lab.

## 2. Network Segmentation

Separate VLANs are used to isolate different types of network traffic.

| VLAN | Network | Purpose |
|---:|---|---|
| 10 | 10.10.10.0/24 | Corporate wireless clients |
| 20 | 10.10.20.0/24 | IT wireless clients |
| 30 | 10.10.30.0/24 | Guest wireless clients |
| 40 | 10.10.40.0/24 | Internal servers |
| 50 | 10.10.50.0/24 | Wireless infrastructure management |
| 99 | 10.10.99.0/24 | Network administration |
| 999 | Unused/native | Unused switch ports and designated native VLANs |

Inter-VLAN routing is performed by CORE-SW1.

Traffic between networks is controlled using extended ACLs.

## 3. Wireless Authentication

Three WLANs are configured on WLC-1.

| WLAN | VLAN | Authentication |
|---|---:|---|
| CORPORATE | 10 | WPA2-Enterprise / RADIUS |
| IT | 20 | WPA2-Enterprise / RADIUS |
| GUEST | 30 | WPA2-PSK |

RADIUS-SRV provides centralized authentication for the
CORPORATE and IT wireless networks.

The guest WLAN uses a pre-shared key instead of
enterprise RADIUS authentication.

The project includes testing of wireless association
and enterprise authentication.

## 4. Guest Network Isolation

Guest wireless clients are assigned to VLAN 30.

The GUEST-IN extended ACL is applied inbound on the
VLAN 30 interface of CORE-SW1.

The ACL includes:

- DHCP traffic required for address assignment.
- DNS access to INTERNAL-SRV at 10.10.40.20.
- ICMP echo requests to the guest gateway.
- Restrictions against the internal 10.10.0.0/16 network.
- Restrictions against the 10.255.0.0/30 transit network.
- Permission for remaining external traffic.

This provides separation between guest clients and
the internal enterprise networks.

## 5. Corporate and IT Traffic Filtering

CORE-SW1 applies separate inbound extended ACLs
to VLAN 10 and VLAN 20.

### CORPORATE-IN

The policy permits configured DHCP, DNS and internal
web service traffic.

It also includes specific ICMP diagnostic permissions.

Remaining traffic destined for the internal enterprise
and transit networks is denied before external traffic
is permitted.

### IT-IN

The IT policy permits configured DHCP, DNS and internal
web service traffic.

Additional ICMP permissions support diagnostics
between IT and corporate clients.

Remaining internal and transit traffic is restricted
according to the ACL.

The policies are implemented as ordered ACL entries,
so rule order affects the resulting traffic behavior.

## 6. Administrative Access Security

Network device administration is performed through SSH.

The configured devices use:

- SSH version 2.
- Local administrator authentication.
- Management ACLs.
- Console authentication.
- Console and VTY session timeouts.
- Login banners.

The MGMT-ACCESS standard ACL permits the dedicated
administration workstation:

10.10.99.100

Other source addresses are denied.

Configured SSH VTY lines use this ACL and restrict
transport to SSH.

## 7. Layer 2 Security

The access and core switches implement several
Layer 2 protections.

### Port Security

Selected CORE-SW1 endpoint ports use:

- Sticky MAC address learning.
- Restrict-mode violation handling.
- Configured secure MAC addresses.

Restrict mode drops violating traffic and increments
the security violation counter.

### Unused Ports

Unused switch ports are:

- Assigned to VLAN 999.
- Configured as access ports.
- Administratively shut down.

### Spanning Tree Protection

Rapid PVST+ is configured on the switching infrastructure.

CORE-SW1 is configured as the spanning-tree root
for the implemented VLANs.

PortFast and BPDU Guard are enabled on designated
edge-facing ports.

## 8. Wireless Infrastructure Management

WLC-1 manages the wireless LAN configuration and
access point operation.

The access points use FlexConnect Local Switching.

Wireless client traffic is locally switched at the
access points, while wireless management remains
centrally controlled through the WLC.

AP management uses VLAN 50.

## 9. Infrastructure Monitoring

### Syslog

EDGE-R1, CORE-SW1, ACCESS-SW1 and ACCESS-SW2
are configured to forward logs to INTERNAL-SRV:

10.10.40.20

Successful log delivery was observed during testing.

### SNMP

Read-only SNMP community configuration is present
on EDGE-R1, ACCESS-SW1 and ACCESS-SW2.

SNMP GET polling was demonstrated against EDGE-R1.

CORE-SW1 polling timed out during testing.

The project uses SNMP community-based configuration;
SNMPv3 was not implemented.

### NTP

The internal NTP server is configured at:

10.10.40.20

Successful clock synchronization was not conclusively
verified in Packet Tracer.

## 10. Observed Configuration Limitations

The following points should be considered when
reviewing the implementation:

- Access-switch VTY lines 5-15 do not explicitly contain
  the same SSH transport restriction and management ACL
  applied to VTY lines 0-4.
- SNMP community-based configuration does not provide
  the authentication and encryption protections of SNMPv3.
- CORE-SW1 SNMP polling was unsuccessful during testing.
- NTP synchronization was not conclusively verified.
- Some management security commands were unsupported
  by the Packet Tracer device implementations.

These are documented as limitations rather than
represented as completed security controls.

## 11. Scope

This security design describes a simulated networking
portfolio project.

It demonstrates practical configuration of network
segmentation, wireless authentication, traffic filtering,
administrative access restrictions, and Layer 2 protections.

It is not a production security assessment or a claim
that the simulated network is production-ready.
