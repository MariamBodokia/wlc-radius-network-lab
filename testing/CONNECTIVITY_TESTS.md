# Connectivity Testing

## 1. Test Environment

Testing was performed using Cisco Packet Tracer.

The environment includes three wireless networks:

- CORPORATE — VLAN 10
- IT — VLAN 20
- GUEST — VLAN 30

INTERNAL-SRV provides DHCP and DNS services.
CORE-SW1 performs inter-VLAN routing.

## 2. DHCP Address Assignment

Wireless client addressing was inspected using ipconfig /all.

Observed client configurations:

| Client | IPv4 Address | Gateway | DNS |
|---|---|---|---|
| Corp-1 | 10.10.10.54 | 10.10.10.1 | 10.10.40.20 |
| IT-1 | 10.10.20.50 | 10.10.20.1 | 10.10.40.20 |
| IT-2 | 10.10.20.52 | 10.10.20.1 | 10.10.40.20 |
| Guest-1 | 10.10.30.51 | 10.10.30.1 | 10.10.40.20 |
| Guest-2 | 10.10.30.52 | 10.10.30.1 | 10.10.40.20 |

Result: DHCP address assignment was observed successfully
for the listed clients.

## 3. Wireless Infrastructure

WLC-1 management interface:

10.10.50.254

Three access points were registered:

- LAP-1 — 10.10.50.50
- LAP-2 — 10.10.50.51
- LAP-3 — 10.10.50.52

The WLC overview reported all three access points as operational.

Three WLANs were present:

- CORPORATE
- IT
- GUEST

### 3.1 Wireless Client Association Observation

Following a restart of the wireless clients, the updated topology displayed wireless links across multiple access points.

Observed in the captured topology:
- LAP-1: visible wireless client links.
- LAP-2: no visible wireless client link.
- LAP-3: visible wireless client links.

The WLC Clients monitoring view was not supported by the Packet Tracer simulation. Therefore, the topology provides visual evidence of the displayed wireless links, but individual client-to-AP associations could not be independently confirmed through the WLC.

No claim of automatic load balancing, roaming, or even client distribution is made.

## 4. VLAN and Trunk Verification

VLAN and trunk configuration was inspected on CORE-SW1,
ACCESS-SW1 and ACCESS-SW2.

Observed results included:

- Corporate, IT and Guest VLANs active.
- Server and management VLANs present.
- Native VLAN 999 on designated infrastructure trunks.
- VLAN 50 native VLAN on the configured AP-facing trunks.
- Permitted VLANs visible in trunk output.

## 5. Routing Verification

CORE-SW1 routing table inspection confirmed:

- Directly connected VLAN networks.
- Directly connected transit network 10.255.0.0/30.
- Default route through 10.255.0.1.

EDGE-R1 interface inspection showed:

- WAN interface: 198.51.100.2
- Internal routed interface: 10.255.0.1

## 6. Monitoring Connectivity

SNMP GET polling against EDGE-R1 was successful.

The system name OID returned EDGE-R1.

CORE-SW1 polling timed out and is documented separately.

## 7. Test Evidence

Supporting screenshots are maintained in the screenshots/
directory.

The Packet Tracer topology is available in topology/.

## 8. Verification Scope

This document records observed addressing and configuration
evidence.

It does not claim that every possible communication path,
DNS query, or external connection was successfully verified.
