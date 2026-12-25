# pve-node2 — Proxmox Node 2

| | |
|---|---|
| **Role** | Cluster node 2. It keeps the lab's watchers and its backup DNS **off** the main host, so they survive when lab-pve goes down |
| **Type** | Physical: retired HP laptop (released in writing for lab use), Intel i5-5200U, **8 GB DDR3L** |
| **OS** | Proxmox VE 9 (kernel 7.0.14), ext4 root, `local-lvm` |
| **Network** | Trusted — VLAN 10, `192.168.10.6` · switch port 6 (access, VLAN 10 untagged) |
| **Status** | Running · member of cluster `meadows` |

## Guests

| ID | Name | Type | Why it's here |
|---|---|---|---|
| 103 | [uptime-kuma-01](../uptime-kuma-01/) | LXC | The monitor shouldn't live on the host it monitors. From here, a whole-host outage on lab-pve still raises an alert |
| 111 | [pihole-02](../pihole-02/) | LXC | Second DNS server (Pi-hole + its own Unbound). The house keeps resolving when lab-pve reboots |

## Design decisions

- **Cheap hardware, real job.** An old laptop is enough to run two small containers. (Its battery was already worn out, so it doesn't double as a UPS.)
- **Lid closed, still running.** `logind.conf` ignores the lid switch on battery and on AC.
- **Containers only.** VT-x is off in this laptop's BIOS. LXCs don't need it, so it hasn't mattered yet.
- **Access port, no VLAN tagging.** Everything on this node lives in VLAN 10, so the switch port is a plain access port and the bridge stays simple.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent on the host |
| **Uptime** | Uptime Kuma HTTPS check on the node's web UI |
| **Backups** | Its own PBS job (every third day, 04:00) for 103 and 111 |
| **Patching** | Unattended security upgrades; rebooted one node at a time |
| **Reboot check** | Covered by the cluster-wide daily reboot check |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Moving a container off this node took ~15 minutes for 8 GB | The laptop's NIC is **10/100 only** (hardware) | Accepted for now; plan small guests here. The real fix is replacing the node |
| A container meant for node3 was created here | The terminal tab was on the wrong node | `pct migrate` to the right node; always read the hostname in the prompt first |
| Battery no longer holds a charge | Age | Runs on AC only; don't unplug it while it's running |

## Still open

- Replace this node with one that has gigabit Ethernet and room for more RAM. The current plan is a newer used desktop as the main node, with lab-pve taking over this role.

## Related

[lab-pve](../lab-pve/) · [pve-node3](../pve-node3/) · [uptime-kuma-01](../uptime-kuma-01/) · [pihole-02](../pihole-02/)
