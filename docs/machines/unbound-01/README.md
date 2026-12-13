# unbound-01 — Recursive DNS Resolver

| | |
|---|---|
| **Role** | Answers pihole-01's lookups by walking the DNS tree itself (root → TLD → authoritative), so no outside DNS provider sees the house's query stream |
| **Type** | Proxmox LXC 102 on `lab-pve` |
| **OS** | Debian 12 |
| **Software** | Unbound on port **5335** |
| **Network** | Trusted — VLAN 10, `192.168.10.30` |
| **Status** | Running |

Configuration, tests and the incident history are in the **[Pi-hole + Unbound write-up](../../pihole-unbound-setup.md)**.

## Key settings

| Setting | Why |
|---|---|
| **Access control:** household LAN + VLAN 10 only | Everyone else is refused |
| **DNSSEC validation on** (verified with a broken-signature test domain → SERVFAIL) | Forged answers for signed domains are rejected |
| **`serve-expired`** (up to a day old, after 1.8 s) | A short upstream outage no longer takes the house offline |
| **`incoming-num-tcp 40`** | Stopped "connection prematurely closed" errors from Pi-hole |

OPNsense's own resolver forwards to this server too. [pihole-02](../pihole-02/) runs its own Unbound instead, so the two DNS paths don't share a resolver.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent (syscheck file integrity) |
| **Uptime** | Uptime Kuma TCP check on 5335 |
| **Backups** | Proxmox Backup Server, in lab-pve's job |
| **Patching** | Unattended security upgrades |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Internet down, lab fine (Mar) | Two competing Unbound processes after a restart | Restarted cleanly; `serve-expired` now softens short outages |
| A public resolver had to stay as a fallback for months | Access control only allowed the old subnet | Added VLAN 10 |
| House-wide DNS failure at midnight (Oct 16) | ISP-side WAN drop (~14,600 SERVFAILs) | `serve-expired` + gateway monitoring |

Rule of thumb: run `unbound-checkconf` before every restart, because a bad config takes all outside DNS down.

## Related

[pihole-01](../pihole-01/) · [pihole-02](../pihole-02/) · [opnsense-01](../opnsense-01/)
