# Machines

One page per machine in the lab: what it is, how it's built, how it's monitored and backed up, and what went wrong along the way. For the network layout and the overall picture, see the [main README](../../README.md).

## Physical

| Machine | Role | Network |
|---|---|---|
| [opnsense-01](opnsense-01.md) | Edge firewall/router — OPNsense on an HP Z240 SFF | WAN · LAN · VLANs 10/20/30 |
| [lab-pve](lab-pve.md) | Proxmox node 1 — the main hypervisor | VLAN 10 |
| [pve-node2](pve-node2.md) | Proxmox node 2 — HP laptop | VLAN 10 |
| [pve-node3](pve-node3.md) | Proxmox node 3 — Dell Inspiron 3668 | VLAN 10 |

## Virtual machines

| Machine | VMID / Node | Role | Network |
|---|---|---|---|
| [wazuh-04](wazuh-04.md) | 100 · lab-pve | Wazuh SIEM — manager, indexer, dashboard | VLAN 10 |
| [nextcloud-aio-02](nextcloud-aio-02.md) | 106 · lab-pve | Nextcloud AIO — files, calendar, tasks | VLAN 10 |
| [jellyfin-02](jellyfin-02.md) | 107 · lab-pve | Jellyfin media server (powered off) | VLAN 10 |
| [immich-01](immich-01.md) | 114 · lab-pve | Immich — photo and video backup | VLAN 10 |
| [dionaea-01](dionaea-01.md) | 116 · lab-pve | Dionaea malware-capture honeypot | VLAN 30 (DMZ) |
| [pbs-01](pbs-01.md) | 112 · pve-node3 | Proxmox Backup Server | VLAN 10 |
| [homeassistant-01](homeassistant-01.md) | 115 · pve-node3 | Home Assistant OS | VLAN 10 |

## LXC containers

| Machine | CTID / Node | Role | Network |
|---|---|---|---|
| [pihole-01](pihole-01.md) | 101 · lab-pve | Pi-hole — primary DNS filter | VLAN 10 |
| [unbound-01](unbound-01.md) | 102 · lab-pve | Unbound — recursive DNS resolver | VLAN 10 |
| [vaultwarden-01](vaultwarden-01.md) | 104 · lab-pve | Vaultwarden password manager | VLAN 10 |
| [caddy-01](caddy-01.md) | 105 · lab-pve | Caddy reverse proxy (wildcard TLS) | VLAN 10 |
| [cowrie-01](cowrie-01.md) | 108 · lab-pve | Cowrie SSH honeypot (internet-facing) | VLAN 30 (DMZ) |
| [uptime-kuma-01](uptime-kuma-01.md) | 103 · pve-node2 | Uptime Kuma monitoring | VLAN 10 |
| [pihole-02](pihole-02.md) | 111 · pve-node2 | Pi-hole + Unbound — secondary DNS | VLAN 10 |
| [actual-01](actual-01.md) | 110 · pve-node3 | Actual Budget, Homepage, Portainer, small apps | VLAN 10 |
| [mealie-01](mealie-01.md) | 117 · pve-node3 | Mealie recipe manager | VLAN 10 |
| [obsidian-01](obsidian-01.md) | 118 · pve-node3 | CouchDB sync server for Obsidian | VLAN 10 |

## Retired

| Machine | What it was | Replaced by |
|---|---|---|
| wireguard-01 (LXC 109) | wg-easy VPN | WireGuard built into OPNsense (Nov 2026) |
| OPNsense VM 111 | Firewall as a Proxmox VM | opnsense-01 on dedicated hardware (Oct 2026) |
