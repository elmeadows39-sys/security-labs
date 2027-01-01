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
| **Homepage** | 3000 | dash | Lab dashboard, in five tabs: Lab / Security / Health / Calendar / Home |
| **Portainer CE** | 9443 | portainer | Docker UI for this host plus agents on Vaultwarden, Immich, Nextcloud, Mealie, Obsidian and Habitica ([setup](portainer-setup.md)) |
| **Bills ping** | — | — | Python + systemd timer. At 7 AM it pushes bills due today, tomorrow or **overdue** to my phone (Pushover) |
| **Bills calendar feed** | 5008 | — | Hourly script that turns Actual's scheduled bills, paydays and rents into an iCal feed for the dashboard calendar |
| **Weight + exercise** | 5010 | weight | Self-written tracker (Python stdlib + SQLite) |
| **Steps** | 5011 | steps | Daily steps pushed from Apple Health by an iPhone Shortcut |
| **Calories** | 5012 | calories | Calories card for the dashboard |
| **Cyber news** | 5013 | news | Security and AI headlines card |
| **Bedroom screen** | 5014 | — | Self-written page for a tall monitor: weather, clock, calendar and bills, one line for the lab's health, and a few headlines. It dims at night (Python stdlib, no login, home network only) |

## Homepage dashboard

Every widget has its **own limited account or token**: a read-only Wazuh user, a view-only Proxmox API token, a two-privilege OPNsense user, a Pi-hole app password, a token from a non-admin Home Assistant user, and Kuma's public status page. The dashboard holds no admin credential, asks for a password, and keeps its secrets in a root-only file ([write-up](../../homepage-dashboard.md)).

| Tab | What's on it |
|---|---|
| **Lab** | Cluster (Kuma, Proxmox nodes), Network (both Pi-holes, OPNsense), Storage (backups, thin-pool usage) |
| **Security** | **Honeypot history**: a full-width table of Cowrie and Dionaea activity per day (logins, commands, downloads, connections, captures, disk), built hourly on [wazuh-04](../wazuh-04/) from Wazuh alerts · Wazuh serious-alert count and latest alert · Cyber news headlines |
| **Health** | Weight, exercise, steps, calories |
| **Calendar** | One month grid with two feeds: Personal (Nextcloud) and Money (the bills calendar feed above) |
| **Home** | Thermostat card (Home Assistant) |

Each tab has its own color, set in Homepage's `custom.css`, and the page tints to match the active tab. Two tabs also carry a Star Wars touch from images I picked: a faint watermark behind the Security tab, and a small repeating symbol pattern on the Lab tab (the cards there are made solid so the pattern only shows in the gaps). The pattern sits on `#inner_wrapper`, the element that actually scrolls, so it moves with the page.

## Design decisions

- **Small apps are Python standard library + SQLite** behind systemd. No frameworks, nothing to patch but Python.
- **Moved to pve-node3** (Dec 5) to take load off lab-pve.
- **`--init` on Homepage**, so its health-check processes get reaped.
- **Secrets in root-only env files** (Pushover keys and every dashboard key, `chmod 600`).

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
| Portainer login "Origin invalid" behind Caddy | Proxy origin not trusted | `--trusted-origins https://portainer.meadows-lab.com` (scheme required since 2.41) |
| Dashboard held a Home Assistant admin token and had no login (Dec 26) | Token made from my own account; login added in Homepage 2.0 and never turned on | Non-admin user and token, dashboard login on, keys moved out of `services.yaml` ([write-up](../../homepage-dashboard.md)) |
| Steps couldn't sync automatically | iOS blocks Health reads while locked | One-tap Home Screen shortcut |

## Related

[pve-node3](../pve-node3/) · [caddy-01](../caddy-01/) · [homeassistant-01](../homeassistant-01/) · [uptime-kuma-01](../uptime-kuma-01/)
