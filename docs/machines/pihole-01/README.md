# pihole-01 — Primary DNS Filter

| | |
|---|---|
| **Role** | DNS server for the whole house: ad and tracker blocking, plus the local names for every lab service |
| **Type** | Proxmox LXC 101 on `lab-pve` |
| **OS** | Debian 12 |
| **Software** | Pi-hole v6 (Core, FTL, Web) |
| **Network** | Trusted — VLAN 10, `192.168.10.110` · `https://pihole.meadows-lab.com` |
| **Upstream** | [unbound-01](../unbound-01/) (recursive, DNSSEC-validating). No third-party DNS provider |
| **Status** | Running · primary; [pihole-02](../pihole-02/) is the secondary |

The full DNS design, incidents and testing commands are in the **[Pi-hole + Unbound write-up](../../pihole-unbound-setup.md)**.

## What it does

- **Filters every lookup** in the house. OPNsense's DHCP hands out both Pi-holes to the household LAN and the IoT VLAN, and lab guests list both.
- **Local names:** every `*.meadows-lab.com` service has a Local DNS record pointing at [caddy-01](../caddy-01/), which serves it over HTTPS with a wildcard certificate. A few plain-HTTP devices (switch, IoT access point) point straight at the device.
- **Source of truth for pihole-02.** Blocklists, local records and groups sync from here every 15 minutes.

## Design decisions

- **The IoT VLAN can reach only the Pi-holes** on port 53, nothing else private. A smart TV can't use the lab as a resolver.
- **No SSH.** Password SSH is refused and the only key was retired. The container is managed only from the Proxmox host (`pct enter 101`).
- **Separate app password** for the Homepage dashboard widget. By default it can't change settings, but it can still edit lists.
- **The DMZ never uses it.** The honeypots use public resolvers, so they never touch internal DNS.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent (syscheck file integrity) |
| **Uptime** | Uptime Kuma |
| **Backups** | Proxmox Backup Server, in lab-pve's job |
| **Patching** | Unattended security upgrades; Pi-hole updated by hand (`pihole -up`) |
| **Redundancy** | pihole-02 on a different node keeps the house resolving when this one is down |

## History

| When | Change |
|---|---|
| Early 2026 | Built on the flat network |
| May 22 | Moved to VLAN 10 (`.110`) |
| Sep 26 | Became the household DNS server |
| Oct–Nov | Pi-hole v6 updates; local records added for each new app |
| Dec 3 | pihole-02 built from a Teleporter export of this server |
| Dec 22 | Core 6.7 / Web 6.6.2 / FTL 6.9.1 on both Pi-holes, one at a time. The update rewrites `/etc/cron.d/pihole` (Pi-hole's jobs now run as the unprivileged `pihole` user), so Wazuh's file-integrity check raised an alert a few hours later — expected |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Household DNS broke when pointed here (Sep) | The firewall's default route went out the wrong interface, so Pi-hole couldn't reach the internet | Fixed the routing ([write-up](../../router-replacement-opnsense-routing.md)) |
| Slow console logins and a journal flood | systemd-logind can't run without LXC nesting | `nesting=1` |
| `pihole` not found inside `pct enter` | `/usr/local/bin` isn't on the PATH there | Use the full path |
| Stale records after services moved (e.g. OPNsense) | Records pointed at old addresses | Swept every record; all lab names point at Caddy |

## Related

[pihole-02](../pihole-02/) · [unbound-01](../unbound-01/) · [caddy-01](../caddy-01/) · [opnsense-01](../opnsense-01/)
