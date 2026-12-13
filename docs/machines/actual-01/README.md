# actual-01 — Budget, Dashboard & Small Apps

| | |
|---|---|
| **Role** | The "apps" container: personal finance, the lab dashboard, Docker management, and a handful of small apps I wrote myself |
| **Type** | Proxmox LXC 110 on `pve-node3` |
| **OS** | Debian 12 |
| **Resources** | 1 vCPU · 1.5 GB RAM |
| **Network** | Trusted — VLAN 10, `192.168.10.40` |
| **Status** | Running |

## What runs here

| App | Port | Name | What it does |
|---|---|---|---|
| **Actual Budget** | 5006 | actual | Personal finance and bill tracking |
| **actual-http-api** | 5007 | — | Small API in front of Actual, used by the bills ping |
| **Homepage** | 3000 | dash | Lab dashboard, in tabs: Lab / Home / Health / Calendar |
| **Portainer CE** | 9443 | portainer | Docker UI for this host plus agents on Vaultwarden, Immich, Nextcloud, Mealie and Obsidian ([setup](portainer-setup.md)) |
| **Bills ping** | — | — | Python + systemd timer. At 7 AM it pushes bills due today, tomorrow or **overdue** to my phone (Pushover) |
| **Weight + exercise** | 5010 | weight | Self-written tracker (Python stdlib + SQLite) |
| **Steps** | 5011 | steps | Daily steps pushed from Apple Health by an iPhone Shortcut |
| **Calories** | 5012 | calories | Calories card for the dashboard |
| **Cyber news** | 5013 | news | Security and AI headlines card |

## Homepage dashboard

Every widget reads through a **dedicated read-only account or token**: a read-only Wazuh user, a Proxmox API token, a Pi-hole app password, a Home Assistant long-lived token, and Kuma's public status page. The dashboard never holds an admin credential.

## Design decisions

- **Small apps are Python standard library + SQLite** behind systemd. No frameworks, nothing to patch but Python.
- **Moved to pve-node3** (Dec 5) to take load off lab-pve.
- **`--init` on Homepage**, so its health-check processes get reaped.
- **Secrets in root-only env files** (e.g. Pushover keys, `chmod 600`).

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent (syscheck file integrity) |
| **Uptime** | Kuma monitors for Actual, Homepage, Portainer and each small app |
| **Backups** | Proxmox Backup Server, in pve-node3's job; data tarball before every Actual upgrade |
| **Patching** | Unattended security upgrades; Actual and actual-http-api upgraded together; monthly Docker image prune |
| **Bills ping** | systemd retry drop-in for brief failures |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Container starved during the weekly AIDE scan | 768 MB RAM was too little | Raised to 1.5 GB (AIDE was later removed lab-wide, Dec 2026) |
| 26 zombie processes | Homepage's health-check `wget`s never reaped | Recreated with `--init` |
| Bills ping failed once (HTTP 500) | Actual was briefly unavailable | systemd retry |
| Portainer login "Origin invalid" behind Caddy | Proxy origin not trusted | `--trusted-origins` |
| Steps couldn't sync automatically | iOS blocks Health reads while locked | One-tap Home Screen shortcut |

## Related

[pve-node3](../pve-node3/) · [caddy-01](../caddy-01/) · [homeassistant-01](../homeassistant-01/) · [uptime-kuma-01](../uptime-kuma-01/)
