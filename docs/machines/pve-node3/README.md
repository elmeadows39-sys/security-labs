# pve-node3 — Proxmox Node 3

| | |
|---|---|
| **Role** | Cluster node 3. It runs the backup server plus the newer apps, keeping backups on different hardware from most of what they protect |
| **Type** | Physical: retired Dell Inspiron 3668 desktop (released in writing for lab use), Intel i3-7100 (2C/4T, VT-x/VT-d on), **16 GB DDR4** |
| **Storage** | 1 TB HDD: ext4 root (~98 GB) + `local-lvm` thin pool (~794 GB) |
| **OS** | Proxmox VE 9 (kernel 7.0.14) |
| **Network** | Trusted — VLAN 10, `192.168.10.7` · switch port 3 (access), gigabit |
| **Status** | Running · member of cluster `meadows` |

## Guests

| ID | Name | Type | Notes |
|---|---|---|---|
| 110 | [actual-01](../actual-01/) | LXC | Actual Budget, Homepage dashboard, Portainer, small self-written apps |
| 112 | [pbs-01](../pbs-01/) | VM | Proxmox Backup Server (500 GB datastore) |
| 115 | [homeassistant-01](../homeassistant-01/) | VM | Home Assistant OS |
| 117 | [mealie-01](../mealie-01/) | LXC | Recipe manager |
| 118 | [obsidian-01](../obsidian-01/) | LXC | CouchDB sync server for Obsidian |
| 119 | [habitica-01](../habitica-01/) (off) | LXC | Habit and chore tracker |

## Design decisions

- **Backups live away from the main host.** PBS runs here, not on lab-pve, so losing lab-pve doesn't take its backups with it.
- **New services land here.** lab-pve's RAM and SSD are the tightest resources in the lab, so new guests start on this node.
- **Its own backup job** (04:30, every third day) for 110, 115, 117, 118 and 119. PBS doesn't back itself up into its own datastore.
- **IP matches the guest ID** for everything on VLAN 10 (`.110`, `.112`, `.115`, `.117`, `.118`, `.119`), so you can tell what an address is at a glance.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent on the host |
| **Uptime** | Uptime Kuma HTTPS check on the node's web UI |
| **Patching** | Unattended security upgrades; rebooted one node at a time |
| **Reboot check** | Covered by the cluster-wide daily reboot check |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Proxmox installer hung at boot | Graphics driver on this model | Installed with the Terminal UI (`nomodeset`) |
| A container meant for this node was created on node2 | Wrong terminal tab | `pct migrate 118 pve-node3 --restart`; read the hostname in the prompt first |

## Still open

- Add a salvaged 1 TB SSD. Everything here runs on a spinning HDD, and Home Assistant and PBS would benefit most.
- Spare DDR4 could take it past 16 GB.

## Related

[lab-pve](../lab-pve/) · [pve-node2](../pve-node2/) · [pbs-01](../pbs-01/) · [homeassistant-01](../homeassistant-01/)
