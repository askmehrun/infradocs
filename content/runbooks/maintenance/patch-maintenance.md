---
title: Patch Maintenance
description: Example maintenance runbook for scheduled patching.
type: runbook
---

## Purpose

Document the procedure for scheduled OS and software patching.

## Scope

Applies to all managed servers during maintenance windows.

## Preconditions

- Maintenance window approved
- Backup verified current
- Change ticket opened

## Required Permissions

- Root or sudo access on targets
- Change management approval

## Tools

- Configuration management tool
- Terminal access

## Procedure

1. Notify stakeholders of maintenance window.
2. Place target in maintenance mode.
3. Apply patches via configuration management.
4. Reboot if required.
5. Verify service health post-reboot.
6. Remove target from maintenance mode.

## Verification

- Patches applied successfully
- Services healthy after reboot
- No critical alerts firing

## Expected Results

All targets patched and verified healthy.

## Failure Handling

If patch fails, roll back and open incident ticket.

## Rollback

Revert patches via configuration management rollback.

## References

- [Patch Management](../operations/patch-management.md)
- [Change Management](../operations/change-management.md)
