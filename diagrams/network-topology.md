# Network Topology

## ASCII Diagram

                ┌──────────────┐
                │  HOME ROUTER │
                │ 192.168.58.1 │
                └──────┬───────┘
                       │
                ┌──────┴───────┐
                │   vmbr0      │
                │ HOME LAN     │
                │ 192.168.58.0/24
                └──┬───┬───┬───┬──────────┐
                   │   │   │   │          │
               ┌───┴┐ ┌┴──┐┌┴──┐┌────┐  ┌─┴──────┐
               │SOC │ │IR ││DOC││FW-01│  │PROXMOX │
               │ 01 │ │01 ││ 01││WAN │  │  .29   │
               │.60 │ │.61││.62││DHCP│  └────────┘
               └────┘ └───┘└───┘└──┬─┘
                                   │
                            ┌──────┴───────┐
                            │   vmbr1      │
                            │ LAB LAN      │
                            │ 10.10.10.0/24│
                            └──┬───┬───┬───┘
                               │   │   │
                          ┌────┴┐┌─┴──┐┌┴────┐
                          │VIC  ││VIC ││ATK  │
                          │ 01  ││ 02 ││ 01  │
                          │.10  ││.11 ││.99  │
                          └─────┘└────┘└─────┘


## Traffic Flow
- Lab LAN → Home LAN: Through OPNsense NAT (FW-01)
- Wazuh agents (10.10.10.x) → SOC-01 (192.168.58.60): Ports 1514, 1515
- Velociraptor clients (10.10.10.x) → IR-01 (192.168.58.61): Port 8000
- Management access: Main PC → all infra VMs via Home LAN
