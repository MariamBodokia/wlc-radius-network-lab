# Security Testing and Verification

## 1. Overview

Security controls were configured and inspected using Cisco
Packet Tracer.

This document records the observed configuration and test
evidence without treating configuration presence as proof
of successful enforcement.

## 2. Wireless Authentication

The following WLAN security policies were configured:

| WLAN | Security |
|---|---|
| CORPORATE | WPA2-Enterprise / RADIUS |
| IT | WPA2-Enterprise / RADIUS |
| GUEST | WPA2-PSK |

RADIUS-SRV was configured with WLC-1 as a RADIUS client.

The server contained separate corporate and IT user accounts.

Wireless authentication and association were tested during
the implementation.

## 3. ACL Verification

Extended ACLs were configured on CORE-SW1.

The following policies were inspected:

- GUEST-IN
- CORPORATE-IN
- IT-IN
- MGMT-ACCESS

ACL counters were inspected using:

show access-lists

The captured output showed matching counters on multiple
permit and deny entries.

This confirmed that traffic matched the configured ACL rules.

The ACL entries and their order are documented in the
device configuration exports.

## 4. Management Access Restrictions

The MGMT-ACCESS standard ACL permits the dedicated
administration workstation:

10.10.99.100

Other source addresses are denied.

SSH version 2 and local authentication are configured
on the management devices.

The configured VTY lines were inspected in the
running configurations.

## 5. Layer 2 Port Security

Port security was inspected on CORE-SW1 using:

show port-security

The captured output showed:

| Interface | Maximum MACs | Current MACs | Violations |
|---|---:|---:|---:|
| Gi1/0/3 | 1 | 1 | 0 |
| Gi1/0/4 | 1 | 1 | 0 |
| Gi1/0/5 | 1 | 1 | 0 |

The configured violation action was Restrict.

Sticky MAC learning was configured on the selected
endpoint-facing interfaces.

## 6. Unused Switch Ports

Unused access-switch ports were configured with:

- VLAN 999 assignment.
- Access mode.
- Administrative shutdown.

The VLAN and interface configuration was inspected
using show vlan brief and show running-config.

## 7. Trunk Security

The access and infrastructure trunks were inspected.

The configurations include:

- Explicit allowed VLAN lists.
- Manually configured trunk mode.
- DTP negotiation disabled using switchport nonegotiate.
- Designated native VLAN assignments.

The observed trunk status and permitted VLANs are
recorded in the screenshots directory.

## 8. Spanning Tree Protection

CORE-SW1 was inspected using:

show spanning-tree

The captured output identified CORE-SW1 as the root
bridge for the displayed VLANs.

Rapid PVST+ was configured.

BPDU Guard and PortFast were configured on designated
edge-facing ports.

## 9. SNMP Verification

A read-only SNMP community was configured on EDGE-R1
and the access switches.

An SNMP GET request against EDGE-R1 successfully
returned its system name.

CORE-SW1 polling timed out.

See documentation/TROUBLESHOOTING.md for details.

## 10. Limitations

The following limitations remain documented:

- SNMPv3 was not implemented.
- CORE-SW1 SNMP polling was unsuccessful.
- Some simulated management features were unavailable.
- Configuration inspection alone does not prove every
  security policy under every possible traffic condition.

## 11. Evidence

Supporting screenshots and sanitized device configurations
are maintained in:

- screenshots/
- configs/

The original Packet Tracer implementation is maintained in:

- topology/
