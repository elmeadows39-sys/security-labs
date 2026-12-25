# habitica-01 — Habit & Chore Tracker

| | |
|---|---|
| **Role** | Self-hosted Habitica — habits, dailies and chores as an RPG |
| **Type** | Proxmox LXC 119 on `pve-node3` (unprivileged; nesting + keyctl for Docker) |
| **OS** | Debian 13 |
| **Resources** | 2 vCPU · 2 GB RAM · 1 GB swap · 16 GB disk |
| **Software** | `awinterstein/habitica-server:5.53.3` + `mongo:7.0` (Docker Compose) |
| **Network** | Trusted — VLAN 10, `192.168.10.119` · `https://habitica.meadows-lab.com` |
| **Status** | Built Dec 12, 2026 · **powered off since Dec 22, on purpose** (not in use yet; its Kuma monitor is paused) |

## Design decisions

- **Versions pinned** (`5.53.3`, `mongo:7.0`, not `latest`), so updates happen by hand and on purpose.
- **Invite-only.** Turned on right after the first account (the admin) registered.
- **MongoDB runs as a replica set** (`--replSet rs`), because Habitica won't run against a standalone `mongod`. The healthcheck initiates the set on first start.
- **Mongo's cache is capped at 0.5 GB** (`--wiredTigerCacheSizeGB 0.5`), because otherwise Mongo sizes its cache from the host's RAM rather than the container's.
- **No mail server.** Self-hosted Habitica has no mail worker, so there are no password resets. The login lives in Vaultwarden.
- **IP matches the container ID** (`.119`), following the lab convention.

## Onboarding checklist (same for every new service)

| Step | Done |
|---|---|
| Pi-hole local record + Caddy block | ✅ |
| Wazuh agent (held, retry drop-in), checked **connected** | ✅ |
| Uptime Kuma monitor (on the status page) | ✅ |
| Added to the node's PBS backup job | ✅ |
| Portainer agent | ✅ |
| Unattended security upgrades | ✅ |

## Related

[pve-node3](../pve-node3/) · [caddy-01](../caddy-01/) · [pbs-01](../pbs-01/) · [mealie-01](../mealie-01/)
