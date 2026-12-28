# Troubleshooting and Implementation Notes

## 1. Overview

This document records troubleshooting observations, configuration
issues, and simulator limitations encountered during implementation
and testing of the enterprise wireless network.

Only observed behavior and verified results are documented.

## 2. SNMP Polling

### Issue: CORE-SW1 SNMP request timeout

**Observed behavior:**

SNMP polling against CORE-SW1 returned an SNMP request timeout.

**Investigation:**

- Configured the read-only SNMP community.
- Verified the SNMP community in the running configuration.
- Attempted SNMP GET polling from Admin-PC.
- Confirmed that polling against CORE-SW1 remained unsuccessful.

**Comparison:**

SNMP GET polling against EDGE-R1 was successful.

The system name OID returned EDGE-R1.

**Result:**

EDGE-R1 polling was verified. CORE-SW1 polling remained unresolved.

The exact cause of the CORE-SW1 timeout was not established.

## 3. WLC SNMP Management

### Issue: SNMP community management page unavailable

**Observed behavior:**

The WLC management summary showed SNMP protocols enabled.

However, navigating to the SNMP Communities management page
returned a File Not Found response.

**Investigation:**

- Reviewed the WLC management summary.
- Checked the SNMP navigation section.
- Attempted to access the communities management page.

**Result:**

The management page was unavailable through the simulated interface.

The presence of enabled SNMP protocol indicators does not
independently verify successful SNMP polling or community configuration.

## 4. NAT/PAT Verification

### Observation: Empty NAT translation table

**Observed behavior:**

The EDGE-R1 command:

show ip nat translations

returned no active translation entries in the captured session.

**Investigation:**

- Reviewed interface status.
- Confirmed the WAN and internal interfaces were operational.
- Reviewed the NAT overload configuration.
- Checked the NAT source ACL.

**Result:**

The configuration was present, but the captured output
did not demonstrate an active NAT translation.

An empty translation table alone does not establish
that NAT/PAT is incorrectly configured.

## 5. Packet Tracer Management Interface Limitations

During implementation, some management pages and
features were unavailable or behaved differently
from a physical Cisco deployment.

Observed limitations included:

- Unavailable WLC SNMP community management page.
- Differences in available management options.
- Simulator-dependent behavior during SNMP testing.

Unsupported or unavailable functionality was documented
rather than treated as successfully implemented.

## 6. Configuration Verification

The following verification activities were performed:

- Running configuration inspection.
- VLAN and trunk verification.
- Interface status inspection.
- Routing table inspection.
- ACL counter inspection.
- Port security inspection.
- Spanning-tree verification.
- SNMP GET testing.
- Wireless client addressing inspection.

These checks were used to compare the configured
infrastructure against the intended network design.

## 7. Lessons Learned

The troubleshooting process highlighted several important points:

- A configured service is not necessarily a verified service.
- An enabled protocol indicator does not prove end-to-end functionality.
- Empty NAT translation output must be interpreted in context.
- ACL counters help identify whether configured rules are being matched.
- Simulator limitations should be distinguished from configuration errors.
- Successful connectivity and failed connectivity both provide useful
  evidence when validating network behavior.

## 8. Scope

This document describes observations from a Cisco Packet Tracer
portfolio project.

Unresolved behavior is explicitly identified.

No unsupported assumptions about root causes or successful
functionality are presented as verified findings.
