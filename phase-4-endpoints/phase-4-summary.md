# Phase 4 — Windows Endpoint Deployment and Hardening

## Objectives
- Deploy two Windows 11 endpoints on the isolated lab LAN
- Install Sysmon for deep endpoint telemetry
- Enable PowerShell Script Block Logging
- Enable advanced Windows audit policies
- Enable RDP for attack simulation

## VMs Created

| VM | ID | OS | IP | Bridge | Disk |
|----|-----|----|----|--------|------|
| VICTIM-01 | 200 | Windows 11 Enterprise Eval | 10.10.10.10 | vmbr1 | 60 GiB |
| VICTIM-02 | 201 | Windows 11 Enterprise Eval | 10.10.10.11 | vmbr1 | 40 GiB |

## Endpoint Hardening Applied (Both VMs)

### Sysmon
- Version: Latest from Sysinternals
- Config: SwiftOnSecurity sysmon-config
- Install path: C:\Tools\Sysmon\
- Verification: `sc query Sysmon64` = RUNNING
- Events visible in: Event Viewer → Sysmon/Operational

### PowerShell Logging
- Module Logging: Enabled (all modules via `*`)
- Script Block Logging: Enabled
- Verification: Event ID 4104 in PowerShell/Operational log

### Windows Audit Policies
All categories enabled for success + failure:
- Logon/Logoff
- Account Logon
- Account Management
- Detailed Tracking
- Object Access
- Privilege Use
- System
- Process creation command line logging: Enabled (Event ID 4688)

### RDP
- Remote Desktop: Enabled
- Network Level Authentication: Disabled (for brute force simulation)
- Port 3389: Listening

## Connectivity Verified

| From | To | Result |
|------|----|--------|
| VICTIM-01 | 10.10.10.1 (OPNsense) | ✅ |
| VICTIM-01 | 8.8.8.8 (Internet) | ✅ |
| VICTIM-01 | 192.168.58.60 (Wazuh) | ✅ |
| VICTIM-01 | 192.168.58.61 (Velociraptor) | ✅ |
| VICTIM-02 | All above | ✅ |
| VICTIM-01 ↔ VICTIM-02 | Bidirectional | ✅ |

## Issues Resolved

### Thin Pool Overprovisioning Warning
- **Problem:** Snapshot with RAM included consumed ~6 GiB unnecessarily; thin pool at 83%
- **Warning:** `Sum of all thin volume sizes (617 GiB) exceeds thin pool (141 GiB) and VG (237 GiB)`
- **Fix:** Deleted RAM-included snapshots, removed stale pre-Phase-3 snapshots
- **Result:** Thin pool dropped from 83% to 65%
- **Lesson:** Always uncheck "Include RAM" for baseline snapshots

### SSH Timeout to Proxmox
- **Problem:** `ssh root@192.168.58.50` timed out
- **Cause:** Wrong IP — Proxmox is at 192.168.58.29, not .50
- **Fix:** Used Proxmox web UI shell instead

## Storage Status After Phase 4
- Thin pool: 140.87 GiB total, ~65% used
- PV free reserve: 16 GiB
- HDD available: 422 GiB free on /mnt/pve/hdd-store

## Outcome
Two fully instrumented Windows endpoints on isolated lab LAN.
Rich telemetry sources ready for Wazuh agent enrollment in Phase 5.
