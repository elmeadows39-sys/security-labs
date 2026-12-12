# immich-01 — Photo & Video Backup

| | |
|---|---|
| **Role** | Self-hosted Google Photos replacement: the iPhone backs up here, and ImmichFrame shows a slideshow |
| **Type** | Proxmox VM 114 on `lab-pve` |
| **OS** | Ubuntu 22.04 LTS |
| **Resources** | 8 GB RAM · 32 GB system disk (ssd-thin, discard on) · photos on NFS |
| **Software** | Immich **3.4** (Docker Compose: server, machine learning, PostgreSQL, Redis) + ImmichFrame |
| **Network** | Trusted — VLAN 10, `192.168.10.70` · `https://immich.meadows-lab.com` · `https://immichframe.meadows-lab.com` |
| **Status** | Running |

The original build (VM, Docker and NFS) is in the **[setup guide](setup.md)**.

## Design decisions

- **Photos live on the 4 TB HDD** (`/mnt/pve/storage/immich`), NFS-mounted from lab-pve on the same VLAN. The VM disk holds only the OS and containers.
- **ImmichFrame has its own API key** with only the permissions it needs (read assets, view, read albums, statistics).
- **Image tag pinned to the major version** (`v3`), so updates are deliberate: `docker compose pull && up -d`.
- **Not on the internet:** the phone backs up at home or over WireGuard.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent |
| **Uptime** | Kuma monitors for Immich and ImmichFrame |
| **Backups** | Proxmox Backup Server, in lab-pve's job (VM); Immich's own nightly database dumps go to the photo storage |
| **Patching** | Ubuntu unattended security upgrades; monthly Docker image prune |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Disk at 85% | 9 GB of old Docker images | Pruned (down to 56%); monthly prune cron |
| ImmichFrame crash-looped | Config folder owned by root, image runs as uid 1000 | `chown 1000:1000` |
| Immich wouldn't start on new storage | Each media folder needs a `.immich` marker file | Created them |
| Some Google Photos videos never imported | Unknown; still open | Google Photos kept until resolved |
| Videos in one album freeze after ~1 second | Unknown; parked | — |

## Still open

- A full stop/start so its disk's discard takes effect, then a trim.

## Related

[lab-pve](../lab-pve/) · [nextcloud-aio-02](../nextcloud-aio-02/) · [caddy-01](../caddy-01/)
