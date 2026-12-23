# mealie-01 — Recipe Manager

| | |
|---|---|
| **Role** | Self-hosted recipe manager and meal planner |
| **Type** | Proxmox LXC 117 on `pve-node3` (unprivileged; nesting + keyctl for Docker) |
| **OS** | Debian 13 |
| **Resources** | 1 vCPU · 2 GB RAM · 8 GB disk |
| **Software** | Mealie **v3.33.0** (Docker Compose, SQLite) |
| **Network** | Trusted — VLAN 10, `192.168.10.117` · `https://recipes.meadows-lab.com` |
| **Status** | Running since Dec 10, 2026 |

## Design decisions

- **Version pinned** (`mealie:v3.33.0` since Dec 22, not `latest`), because Mealie recommends reading the release notes before each upgrade. The version came from the GitHub API, since blog posts disagreed.
- **Sign-up disabled.** The default login was changed right away.
- **Memory limit** on the container (1 GB), so it can't starve its neighbors.
- **IP matches the container ID** (`.117`), following the lab convention.

## Onboarding checklist (same for every new service)

| Step | Done |
|---|---|
| Pi-hole local record + Caddy block | ✅ |
| Wazuh agent (held, retry drop-in), checked **connected** | ✅ |
| Uptime Kuma monitor | ✅ |
| Added to the node's PBS backup job, **verified in `jobs.cfg`** | ✅ |
| Portainer agent | ✅ |
| Unattended security upgrades | ✅ |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Wazuh agent never appeared | The first install printed nothing and never ran | Reran it, and confirmed "installed" + "connected" |
| Missing from the backups | It wasn't actually in the PBS job | Re-added and checked `jobs.cfg` |
| ISO couldn't be used to create the container | An ISO isn't a container template | `pveam download local debian-13-standard_…` |

## Related

[pve-node3](../pve-node3/) · [caddy-01](../caddy-01/) · [pbs-01](../pbs-01/)
