# vaultwarden-01 — Password Manager

| | |
|---|---|
| **Role** | The household's only password manager: a self-hosted, Bitwarden-compatible server |
| **Type** | Proxmox LXC 104 on `lab-pve` |
| **OS** | Debian 12 |
| **Software** | Vaultwarden (Docker Compose) + Portainer agent |
| **Network** | Trusted — VLAN 10, `192.168.10.11` · `https://vault.meadows-lab.com` |
| **Status** | Running |

## Design decisions

- **Not on the internet.** It's reachable only inside the house or over WireGuard. The official Bitwarden apps on the phone and in the browser point at it.
- **Admin panel token is hashed.** The `ADMIN_TOKEN` is an Argon2 hash, not plaintext, and the copy in `data/config.json` (which silently overrides the environment) was removed.
- **Every lab secret lives here:** root passwords, API tokens (Proxmox, PBS, Cloudflare, VirusTotal, Home Assistant) and app passwords, saved **before** a site's password is changed.
- **`init: true`** in the compose file, so the image's health-check processes get reaped.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent (syscheck file integrity) |
| **Uptime** | Uptime Kuma |
| **Backups** | Proxmox Backup Server, in lab-pve's job |
| **Patching** | Unattended security upgrades; Vaultwarden image updated by hand; monthly Docker image prune |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| 977 zombie processes (Sep) | The container's PID 1 doesn't reap the health-check's `curl` children | `init: true` → 0 zombies |
| The admin token showed up in a chat log | Plaintext in the compose file | Rotated, then Argon2-hashed |
| The new admin token didn't take effect | `data/config.json` overrides environment variables | Removed the token from `config.json` |
| `docker compose` not found | This host has the older `docker-compose` v1 | Use `docker-compose` |

## Related

[caddy-01](../caddy-01/) · [lab-pve](../lab-pve/) · [actual-01](../actual-01/) (Portainer)
