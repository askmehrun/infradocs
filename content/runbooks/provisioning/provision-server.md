---
title: Provision Server
description: Example provisioning runbook for new server resources.
type: runbook
---

## Purpose

Document the end-to-end procedure for provisioning a new server.

## Scope

Applies to new compute node provisioning in the data center.

## Preconditions

- Rack space allocated
- Network port assigned
- IP address allocated from RFC 5737 range

## Required Permissions

- Data center physical access
- Infrastructure admin privileges

## Tools

- Out-of-band management console
- PXE deployment server

## Procedure

1. Rack and cable the server.
2. Power on and access out-of-band management.
3. Configure BIOS/UEFI for network boot.
4. Trigger PXE deployment.
5. Verify OS installation completes.
6. Register asset in inventory.

## Verification

- Server responds to management interface
- OS installation verified
- Asset recorded in inventory

## Expected Results

New server is provisioned and ready for workload placement.

## Failure Handling

If PXE boot fails, check DHCP lease and network connectivity.

## Rollback

Decommission and remove asset from inventory.

## References

- [Infrastructure Compute](../infrastructure/compute/)
- [Network Standards](../standards/network-standards.md)
