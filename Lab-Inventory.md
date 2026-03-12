Lab Name: SOC-Homelab-2026

1. Physical Hosts
- PVE-01
  - Hardware: OptiPlex 3090
  - CPU: i5-10500T
  - RAM: 32GB
  - Storage: 256GB NVMe, 500GB HDD
  - Role: Always-on SOC infrastructure

- LAB-WS-01
  - Hardware: Ryzen 9 7950X workstation
  - RAM: 64GB
  - Storage: 512GB OS NVMe, 1TB NVMe, 5TB HDD, 2TB HDD, external SSD
  - Role: Enterprise/test VM host + analyst workstation

2. Naming Standard
- Infrastructure: FW-01, SOC-01, IR-01, DOC-01
- Enterprise: DC-01, WIN11-01, WIN11-02, LINUX-01, ATTACK-01, FORENSICS-01

3. Storage Layout
- Active VMs: E:\Lab-VMs-Active
- Archives/ISOs: D:\...
- Evidence: F:\Lab-Evidence
- Offline backup: G:\...

4. Planned Networks
- MGMT
- CORP
- SERVER
- ATTACK

5. Always-On Systems
- PVE-01
- later: FW-01, SOC-01, IR-01, DOC-01

6. On-Demand Systems
- DC-01
- WIN11-01
- WIN11-02
- LINUX-01
- ATTACK-01
- FORENSICS-01


FW-01
- VM ID: 100
- Role: Firewall / Router
- WAN Interface: vtnet0 -> vmbr0
- WAN Addressing: DHCP
- WAN IP: <write the actual IP shown on console>
- LAN Interface: vtnet1 -> vmbr1
- LAN IP: 10.10.10.1/24
- LAN DHCP Range: 10.10.10.100 - 10.10.10.200

7. Proxmox Infrastructure VMs

- FW-01
  - VM ID: 100
  - Role: Firewall / Router
  - WAN: vmbr0 -> DHCP on 192.168.58.0/24
  - LAN: vmbr1 -> 10.10.10.1/24

- SOC-01
  - VM ID: 110
  - Role: SIEM / central logging
  - IP: 192.168.58.60
  - OS: Ubuntu Server

- IR-01
  - VM ID: 120
  - Role: Incident response / evidence collection
  - IP: 192.168.58.61
  - OS: Ubuntu Server

- DOC-01
  - VM ID: 130
  - Role: Documentation / wiki / case notes
  - IP: 192.168.58.62
  - OS: Ubuntu Server
  
- Service: BookStack
- Role: Documentation / runbooks / case notes / SOPs
- URL: http://192.168.58.62:6875
- App path: /opt/bookstack

- Service: Wazuh
- URL: https://192.168.58.60
- Role: SIEM / central logging / alerting

- Service: Velociraptor
- Role: DFIR / evidence collection / endpoint response
- URL: https://192.168.58.61:8889
- Frontend: 192.168.58.61:8000
- GUI: 192.168.58.61:8889
