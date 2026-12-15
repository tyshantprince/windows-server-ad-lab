# Incident 001 — Virtual Machine Boot Failure

## Environment

- Host: Windows 11 Home
- Hypervisor: Oracle VirtualBox
- Guest OS: Windows Server 2025

## Issue

The virtual machine failed to boot from the Windows Server installation media.

## Error Messages

- The virtual machine failed to boot.
- Failed to load Boot0001.

## Troubleshooting

- Investigated virtual machine boot configuration.
- Reviewed potential EFI and installation media issues.
- Downloaded a fresh copy of the Windows Server ISO.

## Root Cause

Suspected corrupted or incomplete ISO download. File corruption was not independently verified.

## Resolution

Replaced the original installation media with a newly downloaded ISO and successfully installed Windows Server 2025.

## Lessons Learned

- Verify installation media integrity before deploying operating systems.
- Investigate boot configuration and installation media when diagnosing boot failures.
- Document error messages and troubleshooting outcomes for future reference.

## Status

Resolved.