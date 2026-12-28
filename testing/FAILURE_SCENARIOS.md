# Failure Scenarios and Observed Limitations

## 1. Overview

This document records failures, unsuccessful verification
attempts, and simulator limitations encountered during
implementation and testing.

The scenarios distinguish observed failures from
features that were configured but not conclusively verified.

## 2. CORE-SW1 SNMP Polling Failure

**Component:** CORE-SW1

**Expected behavior:**
An SNMP GET request should return the requested management
information when the device is reachable and configured
to respond.

**Observed behavior:**
The SNMP Browser returned:

SNMP request timed out.

**Investigation:**
- Configured the read-only SNMP community.
- Inspected the running configuration.
- Attempted SNMP GET polling.
- Compared the result with EDGE-R1.

**Outcome:**
Polling against EDGE-R1 succeeded, while CORE-SW1 polling
remained unsuccessful.

The exact cause was not established.

## 3. WLC SNMP Communities Management Page

**Component:** WLC-1

**Expected behavior:**
The management interface should provide access to
SNMP community configuration.

**Observed behavior:**
The attempted SNMP Communities page returned:

File Not Found.

**Outcome:**
The management page was unavailable through the
Packet Tracer simulation.

This was documented as a simulator limitation.

## 4. Invalid SNMP OID

**Component:** Admin-PC SNMP Browser

**Observed behavior:**
An attempt to use an invalid OID resulted in:

Cannot perform SNMP query for invalid OID.

**Resolution:**
The OID was corrected to the system name object:

.1.3.6.1.2.1.1.5.0

A subsequent GET request against EDGE-R1 returned
the system name successfully.

**Outcome:** Resolved.

## 5. NAT Translation Table Verification

**Component:** EDGE-R1

**Observed behavior:**
The command:

show ip nat translations

returned no active translations in the captured session.

**Investigation:**
- Inspected interface status.
- Reviewed NAT overload configuration.
- Inspected the NAT source ACL.

**Outcome:**
The NAT configuration was present, but active translation
behavior was not demonstrated by the captured output.

No configuration failure was conclusively identified.

## 6. NTP Synchronization

**Component:** INTERNAL-SRV and network devices

**Expected behavior:**
Network devices should synchronize their clocks
with the internal NTP server.

**Observed behavior:**
Server reachability was observed, but successful
clock synchronization was not conclusively verified.

**Outcome:**
Synchronization remains unverified.

## 7. Simulator Feature Availability

During implementation, certain management features
and commands were unavailable or behaved differently
within Packet Tracer.

Observed examples include:

- WLC SNMP Communities management page unavailable.
- CORE-SW1 SNMP polling timeout.
- Some management functionality not exposed through
  the simulated device interface.

These observations should not automatically be interpreted
as equivalent failures on physical Cisco equipment.

## 8. Lessons Learned

The troubleshooting process reinforced several practical
network engineering principles:

- Configuration presence does not prove functionality.
- Management protocol availability must be tested.
- An unsuccessful request does not always identify
  the underlying cause.
- Correct OID syntax matters when performing SNMP queries.
- NAT translation tables must be interpreted in the
  context of actual traffic.
- Simulator limitations should be separated from
  network design and configuration problems.

## 9. Scope and Evidence

This document records observed issues and unresolved
verification results.

It does not claim that every possible failure scenario
was deliberately induced or tested.

Supporting evidence is maintained in screenshots/,
configs/, and the Packet Tracer topology.
