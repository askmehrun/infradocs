---
title: Connectivity Issue
description: Example troubleshooting runbook for network connectivity problems.
type: runbook
---

## Purpose

Document the procedure for diagnosing and resolving network connectivity issues.

## Scope

Applies to infrastructure host-to-host and host-to-service connectivity.

## Preconditions

- Affected host identified
- Access to management network

## Required Permissions

- Network admin privileges
- Read access to switch configs

## Tools

- ping, traceroute, mtr
- Switch CLI
- Network monitoring dashboards

## Procedure

1. Confirm the affected endpoint and symptom.
2. Verify local interface status (up/down, errors).
3. Test connectivity to default gateway.
4. Trace path to destination with traceroute/mtr.
5. Check switch port status and VLAN assignment.
6. Verify firewall and ACL rules.
7. Identify and isolate the failure point.
8. Apply fix (cable, config, ACL, etc.).
9. Restore and verify connectivity.

## Verification

- ping to destination succeeds
- No packet loss or latency spikes
- Affected service reachable

## Expected Results

Connectivity restored and verified.

## Failure Handling

If root cause cannot be identified, escalate to network team.

## Rollback

Revert any configuration changes if they worsen the issue.

## References

- [Network Standards](../standards/network-standards.md)
- [Network Architecture](../architecture/network-architecture.md)
