# uptime-kuma-01 — Uptime Monitoring

| | |
|---|---|
| **Role** | Watches every service and node in the lab and pings Discord when something goes down or comes back |
| **Type** | Proxmox LXC 103 on `pve-node2` |
| **OS** | Debian 12 |
| **Software** | Uptime Kuma **2.5.14** (native Node.js install under pm2) |
| **Network** | Trusted — VLAN 10, `192.168.10.10` · `https://kuma.meadows-lab.com` |
| **Status** | Running · about 28 monitors |

## Why it exists

Wazuh tells me when something *suspicious* happens. Kuma tells me when something *stops working*. Together they cover both "under attack" and "broken." Kuma's public status page also feeds the Homepage dashboard.

## What it watches

| Group | Monitors |
|---|---|
| **Cluster** | lab-pve, pve-node2, pve-node3 (Proxmox web UI, HTTPS) |
| **Network** | OPNsense, Pi-hole 1, Pi-hole 2, Unbound |
| **Security** | Wazuh dashboard; **Cowrie** (TCP 2222) and **Dionaea** (TCP 445) in the DMZ |
| **Backups** | Proxmox Backup Server |
| **Apps** | Vaultwarden, Nextcloud, Nextcloud AIO, Immich, ImmichFrame, Actual, Homepage, Portainer, Home Assistant, Mealie, Obsidian sync, and the small self-written apps (weight, steps, calories, news) |

Conventions: HTTPS monitors ignore TLS errors (internal certificates); services that answer **401 without a login** (CouchDB) have 401 added as an accepted status, because a 401 still means "up."

## Design decisions

- **It doesn't live on the main host.** Kuma moved to pve-node2 on Dec 5. While it ran on lab-pve, a lab-pve outage took Kuma down with it, so only "back up" messages ever arrived. Now a whole-host outage raises an alert.
- **Narrow firewall holes for the DMZ.** The DMZ is blocked from Trusted in both directions. Two pass rules let **only Kuma's IP** reach each honeypot's port.
- **Maintenance windows over muting.** pihole-02's nightly sync window (03:14–03:25) is a scheduled maintenance window, so planned blips don't page me and nothing else is silenced.
- **Retries before alerting** on monitors that can blip briefly (e.g. Retries 2 on pihole-02 and Dionaea).

## Monitoring & protection

| Layer | How |
|---|---|
| **Alerts out** | Discord `#general` → phone |
| **SIEM** | Wazuh agent |
| **Backups** | Proxmox Backup Server, in pve-node2's job |
| **Patching** | Unattended security upgrades; Kuma updated by hand (data backed up first) |
| **Who watches the watcher** | A Healthchecks.io heartbeat from lab-pve covers whole-house outages, which Kuma can't report on its own |

## History

| When | Change |
|---|---|
| Feb 2026 | Built on the flat network with 4 monitors ([original setup](setup.md)) |
| Spring | Moved to VLAN 10 |
| Oct | Proxmox host monitor added; Kuma 2.5.0 → 2.5.7 |
| Nov | 2.5.12; app monitors added as the small apps arrived; WireGuard monitor removed when wg-easy retired |
| Dec 5 | **Moved to pve-node2** |
| Dec 11 | `pct reboot` left this container stopped. Kuma was unreachable until `pct start` |
| Dec 22 | 2.5.13 (data backed up first, snapshot deleted after) |
| Dec 31 | 2.5.14 (same routine) |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Only "up" alerts after a lab-pve outage, never "down" | Kuma ran on the host that was down | Moved to another node |
| Kuma unreachable after a routine container reboot | `pct reboot` left the container stopped | `pct start`; always check `pct status` after a reboot |
| CouchDB monitor showed red | Unauthenticated requests return 401 by design | Accept 401 as up |
| An upgrade hung (Sep) | Host memory starvation | Killed it, then upgraded after the memory fix |

## Related

[pve-node2](../pve-node2/) · [wazuh-04](../wazuh-04/) · [cowrie-01](../cowrie-01/) · [dionaea-01](../dionaea-01/) · [opnsense-01](../opnsense-01/)
