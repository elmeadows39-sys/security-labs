# pihole-02 — Secondary DNS (Pi-hole + Unbound)

| | |
|---|---|
| **Role** | Second DNS server, so the house keeps resolving when lab-pve (and pihole-01) are down |
| **Type** | Proxmox LXC 111 on `pve-node2` (unprivileged) |
| **OS** | Debian 13 |
| **Resources** | 1 vCPU · 512 MB RAM · 4 GB disk |
| **Software** | Pi-hole v6 + its **own Unbound** on `127.0.0.1:5335` · Nebula Sync |
| **Network** | Trusted — VLAN 10, `192.168.10.111` · `https://pihole2.meadows-lab.com` |
| **Status** | Running |

## Why it exists

One DNS server means one point of failure for the whole house. Every lab-pve reboot used to take DNS down with it. This server runs on a **different node** with its **own recursive resolver**, so it shares nothing with the primary except its settings.

## Design decisions

- **Self-contained.** Pi-hole and Unbound in one small container, so it doesn't depend on unbound-01 on lab-pve.
- **Settings sync, not a copy.** [Nebula Sync](https://github.com/lovelaze/nebula-sync) pulls blocklists, local DNS records, groups and clients from pihole-01 **nightly at 03:15**. It skips the upstream and interface settings so this server keeps its own resolver.
- **Handed out everywhere.** OPNsense's DHCP gives both Pi-holes to the household and IoT networks, with an IoT firewall rule for `.111`, and every lab guest lists both.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent |
| **Uptime** | Uptime Kuma DNS check, Retries 2, plus a **nightly maintenance window (03:14–03:25)** that covers the sync |
| **Self-healing** | A 5-minute watchdog restarts the DNS engine if it stops answering |
| **Backups** | Proxmox Backup Server, in pve-node2's job |
| **Patching** | Unattended security upgrades |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| DNS hung ~27 minutes at a time after a sync | The DNS engine (FTL) stalled during its restart after an import | Sync moved from hourly to nightly; 5-minute watchdog; Kuma maintenance window |
| Teleporter import overwrote this server's web password and upstream | Teleporter restores everything | Reset both after the import; selective sync from then on |
| Log times didn't line up with the rest of the lab | Container clock was UTC | Set to Eastern |

## Related

[pihole-01](../pihole-01/) · [unbound-01](../unbound-01/) · [pve-node2](../pve-node2/) · [Pi-hole + Unbound write-up](../../pihole-unbound-setup.md)
