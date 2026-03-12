# Phase 1 — Planning, Host Prep, and Lab Structure

## Objectives
- Define physical host and storage layout
- Establish documentation habit
- Plan network addressing
- Create IP plan for all future VMs

## Storage Layout

| Drive | Size | Purpose |
|-------|------|---------|
| D: | 5TB HDD | Lab docs, ISOs, downloads |
| E: | 1TB NVMe | Fast VM storage if needed |

## Key Documentation Files
- `Lab-Inventory.md` — VM inventory and IP plan
- `Lab-Secrets-OFFLINE.txt` — Credentials (NEVER in Git)

## Network Plan

### Home LAN (192.168.58.0/24)
| Host | IP | Role |
|------|----|------|
| Home Router | 192.168.58.1 | Gateway / DNS |
| PVE-01 (Proxmox) | 192.168.58.29 | Hypervisor |
| SOC-01 | 192.168.58.60 | Wazuh SIEM |
| IR-01 | 192.168.58.61 | Velociraptor |
| DOC-01 | 192.168.58.62 | BookStack |

### Lab LAN (10.10.10.0/24)
| Host | IP | Role |
|------|----|------|
| FW-01 LAN | 10.10.10.1 | OPNsense gateway |
| DHCP range | 10.10.10.100–200 | Dynamic clients |
| VICTIM-01 | 10.10.10.10 | Target endpoint |
| VICTIM-02 | 10.10.10.11 | Target endpoint |
| ATK-01 | 10.10.10.99 | Attacker |

## Outcome
Foundation established. All future phases build on this plan.
