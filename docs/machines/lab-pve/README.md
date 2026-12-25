# lab-pve — Proxmox Node 1 (Main Hypervisor)

| | |
|---|---|
| **Role** | The original Proxmox host and the biggest node in the 3-node cluster `meadows`. It runs the SIEM, both honeypots, DNS, storage-backed apps, and the NFS exports |
| **Type** | Physical: ASUS P8P67 Deluxe, Intel i7-2600K, **32 GB DDR3** (board maximum) |
| **OS** | Proxmox VE 9 (kernel 7.0.14) |
| **Storage** | `local-lvm` (~338 GB) for most guests · `ssd-thin` (219 GB SSD) for the heavy VMs · 4 TB external HDD for NFS and old backups |
| **Network** | Trusted — VLAN 10, `192.168.10.5` · switch port 5 is a VLAN trunk (10/20/30 tagged), so it's the only node that can host the DMZ |
| **Status** | Running · cluster quorate (3 votes) |

## Guests

| ID | Name | Type | Storage |
|---|---|---|---|
| 100 | [wazuh-04](../wazuh-04/) | VM | ssd-thin |
| 101 | [pihole-01](../pihole-01/) | LXC | local-lvm |
| 102 | [unbound-01](../unbound-01/) | LXC | local-lvm |
| 104 | [vaultwarden-01](../vaultwarden-01/) | LXC | local-lvm |
| 105 | [caddy-01](../caddy-01/) | LXC | local-lvm |
| 106 | [nextcloud-aio-02](../nextcloud-aio-02/) | VM | ssd-thin |
| 107 | [jellyfin-02](../jellyfin-02/) (off) | VM | ssd-thin |
| 108 | [cowrie-01](../cowrie-01/) | LXC | local-lvm · **DMZ** |
| 114 | [immich-01](../immich-01/) | VM | ssd-thin |
| 116 | [dionaea-01](../dionaea-01/) | VM | local-lvm · **DMZ** |

## External HDD (4 TB)

| Partition | Mount | Use |
|---|---|---|
| sdc1 · 465 GB | `/mnt/pve/backup-hdd` | Old `vzdump` backups (kept as a fallback since the move to PBS) |
| sdc2 · 465 GB | `/mnt/pve/nextcloud-aio` | Nextcloud data, NFS to nextcloud-aio-02 |
| sdc3 · 2.7 TB | `/mnt/pve/storage` | Immich photos and general storage, NFS to immich-01 |

Mounted by UUID. NFS traffic stays inside VLAN 10, with no routing ([partition layout](hdd-layout.md)).

## Design decisions

- **The host lives on VLAN 10** with the services it runs. It moved off the flat household network on Oct 16, so NFS and management never cross the firewall.
- **Two storage tiers.** The busy VMs sit on the SSD pool; containers and the DMZ VM sit on `local-lvm`. `ssd-thin` and `backup-hdd` are restricted to this node in the cluster config.
- **Thin-pool hygiene.** VM disks have `discard=on`, and containers get `pct fstrim`, so space freed inside a guest goes back to the pool. Snapshots are taken only for an upgrade and deleted the same day.
- **Backups leave the box.** Every guest backs up to [pbs-01](../pbs-01/) on a different node using a backup-only API token.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent on the host |
| **Uptime** | Uptime Kuma (running on pve-node2, so it still alerts if this whole host goes down) |
| **Dead-man switch** | Pings Healthchecks.io every 5 minutes. If the pings stop (house power, internet or this host down), I get an email and a high-priority push |
| **Reboot check** | A daily script checks every VM (guest agent), every LXC and the host's own kernel, and sends one push when anything needs a reboot. Silent otherwise |
| **Patching** | Proxmox no-subscription repo and unattended security upgrades. Nodes are rebooted one at a time, keeping the cluster quorate |

## History

| When | Change |
|---|---|
| Early 2026 | Single Proxmox host on the flat network; OPNsense ran here as VM 111 |
| Oct 10 | OPNsense moved to dedicated hardware ([cutover](../../z240-edge-cutover.md)); VM 111 retired |
| Oct 16 | Host moved to VLAN 10 (`192.168.10.5`); restart-tested Oct 19 |
| Nov 8 | A forgotten snapshot filled `ssd-thin` overnight and paused two VMs (Wazuh and Nextcloud). Fixed, and led to the same-day snapshot rule |
| Dec 3 | Formed the cluster `meadows` with [pve-node2](../pve-node2/) and [pve-node3](../pve-node3/) |
| Dec 5–7 | Uptime Kuma and actual-01 moved to other nodes; backups moved to PBS |
| Dec 11–12 | Discard on all VM disks + trims: `ssd-thin` went from **82% to 40%** |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| `ssd-thin` 100% full, VMs paused (`io-error`) | Upgrade snapshots grow as data changes | Delete the snapshot, then `qm resume`; check `lvs` before any snapshot |
| Thin pool looked nearly full when guests weren't | Deleted blocks never returned (no discard, no container trim) | `discard=on` + a full stop/start, then `fstrim`; `pct fstrim` for LXCs |
| Host starved for 1.5 hours | `swapoff` run with all guests up | Never again with guests running |
| Guests came up before their NFS storage | Everything started at once | Check mounts after a host reboot; the firewall no longer lives on this host |
| A cable in the wrong switch port killed VLAN 10 for the house | Port 5 is the trunk | Labelled; port 5 only |

## Still open

- A second SSD as a new pool for the busiest VMs (Nextcloud, Immich).
- A weekly `pct fstrim` timer for containers.

## Related

[pve-node2](../pve-node2/) · [pve-node3](../pve-node3/) · [pbs-01](../pbs-01/) · [opnsense-01](../opnsense-01/) · [wazuh-04](../wazuh-04/)
