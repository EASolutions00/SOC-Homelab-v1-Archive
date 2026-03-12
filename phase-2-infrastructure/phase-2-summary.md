# Phase 2 — Virtualization and Infrastructure Build

## Objectives
- Install and configure Proxmox hypervisor
- Build OPNsense firewall VM with dual-NIC design
- Build three Ubuntu Server VMs for SOC tools
- Establish network segmentation

## VMs Created

| VM | ID | OS | IP | Bridge | Purpose |
|----|-----|----|----|--------|---------|
| FW-01 | 100 | OPNsense | WAN: DHCP / LAN: 10.10.10.1 | vmbr0 + vmbr1 | Firewall |
| SOC-01 | 110 | Ubuntu Server | 192.168.58.60 | vmbr0 | Future Wazuh |
| IR-01 | 120 | Ubuntu Server | 192.168.58.61 | vmbr0 | Future Velociraptor |
| DOC-01 | 130 | Ubuntu Server | 192.168.58.62 | vmbr0 | Future BookStack |

## Network Architecture
- **vmbr0** — bridged to physical NIC, home LAN (192.168.58.0/24)
- **vmbr1** — internal only, isolated lab LAN (10.10.10.0/24)

## OPNsense Configuration
- WAN: DHCP from home router
- LAN: 10.10.10.1/24, DHCP 10.10.10.100–200
- Default LAN rule: allow all outbound

## Issues Resolved

### Ubuntu Subnet Format Error
- **Problem:** Entered `255.255.255.0/24` in Ubuntu installer
- **Error:** `192.168.58.60 is not contained in 255.255.255.0/24`
- **Fix:** Use CIDR notation: `192.168.58.0/24`

### QEMU Guest Agent Warning
- **Problem:** `systemctl enable --now qemu-guest-agent` showed scary output
- **Fix:** Checked actual status — service was `active (running)`

## Outcome
Full infrastructure layer operational. Four VMs running with correct networking.
