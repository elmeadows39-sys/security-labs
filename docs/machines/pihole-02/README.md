# pihole-02 — Secondary DNS (Pi-hole + Unbound)

| | |
|---|---|
| **Role** | Second DNS server, so the house keeps resolving when lab-pve (and pihole-01) are down |
| **Type** | Proxmox LXC 111 on `pve-node2` (unprivileged) |
| **OS** | Debian 13 |
| **Resources** | 1 vCPU · 512 MB RAM · 4 GB disk |
| **Software** | Pi-hole v6 + its **own Unbound** on `127.0.0.1:5335` · [pihole-sync](https://github.com/Tntdruid/pihole-sync) |
| **Network** | Trusted — VLAN 10, `192.168.10.111` · `https://pihole2.meadows-lab.com` |
| **Status** | Running |

## Why it exists

One DNS server means one point of failure for the whole house. Every lab-pve reboot used to take DNS down with it. This server runs on a **different node** with its **own recursive resolver**, so it shares nothing with the primary except its settings.

## Design decisions

- **Self-contained.** Pi-hole and Unbound in one small container, so it doesn't depend on unbound-01 on lab-pve.
- **Settings sync, not a copy.** [pihole-sync](https://github.com/Tntdruid/pihole-sync) copies blocklists, allow/deny lists, local DNS records, groups, clients and DNS settings from pihole-01 **every 15 minutes**. It compares both servers through the API and changes only what differs, so when nothing changed it changes nothing and DNS never restarts. Upstream servers are excluded (`CONFIG_KEYS=-dns.upstreams`) so this server keeps its own resolver. The script is one Python file, read before installing and pinned to that exact commit. (Replaced Nebula Sync on Dec 20, 2026.)
- **Handed out everywhere.** OPNsense's DHCP gives both Pi-holes to the household and IoT networks, with an IoT firewall rule for `.111`, and every lab guest lists both.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent |
| **Uptime** | Uptime Kuma DNS check, Retries 2 (the old 03:14–03:25 maintenance window for Nebula Sync is being retired) |
| **Self-healing** | A 5-minute watchdog restarts the DNS engine if it stops answering (kept as a safety net for the first weeks of the new sync) |
| **Backups** | Proxmox Backup Server, in pve-node2's job |
| **Patching** | Unattended security upgrades |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| DNS hung ~27 minutes at a time after a sync | Nebula Sync imports a full Teleporter backup, which restarts the DNS engine (FTL) every run; sometimes it stalled | First: sync nightly, watchdog, Kuma window. **Fix (Dec 20):** switched to pihole-sync, which only changes what differs; tested with a dry run and an add/remove test entry, and the FTL process ID stayed the same across a real sync |
| Teleporter import overwrote this server's web password and upstream | Teleporter restores everything | Reset both after the import; selective sync from then on |
| Log times didn't line up with the rest of the lab | Container clock was UTC | Set to Eastern |

## Related

[pihole-01](../pihole-01/) · [unbound-01](../unbound-01/) · [pve-node2](../pve-node2/) · [Pi-hole + Unbound write-up](../../pihole-unbound-setup.md)
