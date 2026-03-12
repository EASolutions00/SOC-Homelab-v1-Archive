# SOC Homelab — Detection, Investigation, and Documentation

## Purpose

This homelab was built to develop and demonstrate practical SOC analyst skills.
The goal is to be able to confidently say:

- "I know how alerts are generated."
- "I know how to investigate them."
- "I know what good logging looks like."
- "I know how to collect evidence."
- "I know how to document my work."

## Architecture

| VM | OS | IP | Role |
|----|----|----|------|
| FW-01 | OPNsense | WAN: DHCP / LAN: 10.10.10.1 | Firewall / Router |
| SOC-01 | Ubuntu Server | 192.168.58.60 | Wazuh SIEM/XDR |
| IR-01 | Ubuntu Server | 192.168.58.61 | Velociraptor DFIR |
| DOC-01 | Ubuntu Server | 192.168.58.62 | BookStack Documentation |
| VICTIM-01 | Windows 10 Enterprise | 10.10.10.10 | Target Endpoint |
| VICTIM-02 | Windows 10 Enterprise | 10.10.10.11 | Target Endpoint |
| ATK-01 | Kali Linux | 10.10.10.99 | Attacker (Phase 7) |

## Network Design

- **Home LAN (192.168.58.0/24):** Infrastructure management — Proxmox, Wazuh, Velociraptor, BookStack
- **Lab LAN (10.10.10.0/24):** Isolated attack/victim network behind OPNsense firewall

## Tools

| Tool | Purpose | Location |
|------|---------|----------|
| Wazuh | SIEM / XDR / Log Analysis | SOC-01 |
| Velociraptor | DFIR / Endpoint Collection | IR-01 |
| BookStack | Documentation / Runbooks / SOPs | DOC-01 |
| Sysmon | Endpoint Telemetry | VICTIM-01, VICTIM-02 |
| OPNsense | Network Segmentation / Firewall Logs | FW-01 |

## Phases

| Phase | Description | Status |
|-------|-------------|--------|
| [Phase 1](phase-1-planning/phase-1-summary.md) | Planning, host prep, lab structure | ✅ Complete |
| [Phase 2](phase-2-infrastructure/phase-2-summary.md) | Virtualization and infrastructure | ✅ Complete |
| [Phase 3](phase-3-soc-tools/phase-3-summary.md) | SOC tools deployment | ✅ Complete |
| [Phase 4](phase-4-endpoints/phase-4-summary.md) | Windows endpoint deployment | ✅ Complete |
| [Phase 5](phase-5-wazuh-agents/phase-5-summary.md) | Wazuh agent enrollment | 🔲 Next |
| [Phase 6](phase-6-velociraptor-clients/phase-6-summary.md) | Velociraptor client deployment | 🔲 Planned |
| [Phase 7](phase-7-attack-simulation/phase-7-summary.md) | Attack simulation and detection | 🔲 Planned |
| [Phase 8](phase-8-investigations/phase-8-summary.md) | Investigation, evidence, portfolio | 🔲 Planned |

## Key Troubleshooting Wins

See [troubleshooting/issues-and-fixes.md](troubleshooting/issues-and-fixes.md) for every problem encountered and resolved during the build.

## Disclaimer

This lab is for educational and professional development purposes only.
All attacks are performed in an isolated environment against systems I own.
