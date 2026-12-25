# obsidian-01 — Obsidian Sync Server

| | |
|---|---|
| **Role** | Self-hosted sync backend for Obsidian notes (CouchDB + the Self-hosted LiveSync plugin), replacing the paid Obsidian Sync |
| **Type** | Proxmox LXC 118 on `pve-node3` (unprivileged; nesting + keyctl for Docker) |
| **OS** | Debian 13 |
| **Resources** | 1 vCPU · 1 GB RAM · 8 GB disk |
| **Software** | CouchDB **3.5** (Docker Compose, pinned) |
| **Network** | Trusted — VLAN 10, `192.168.10.118` · `https://obsidian.meadows-lab.com` |
| **Status** | Server running since Dec 11, 2026 · **no clients connected yet** |

The full build (CouchDB config, CORS, secrets and verification) is in the **[LiveSync write-up](livesync.md)**.

## Design decisions

- **Locked down before it had a name.** `require_valid_user` is on, so an unauthenticated request gets **401**, and that was tested before the Caddy name existed.
- **CORS allows only the Obsidian apps** (desktop `app://obsidian.md`, mobile `capacitor://localhost`).
- **Admin password generated on the box** and sent straight to Vaultwarden, never displayed.
- **End-to-end encryption** will be on in the client, so CouchDB only ever stores encrypted chunks.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent |
| **Uptime** | Kuma check on `/_up` with **401 accepted** (a 401 is a healthy CouchDB) |
| **Backups** | Proxmox Backup Server, in pve-node3's job |
| **Patching** | Unattended security upgrades; CouchDB image pinned to 3.5 |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Created on the wrong node | The terminal tab was on pve-node2 | `pct migrate 118 pve-node3 --restart` (~15 min over node2's 100 Mb NIC) |
| Portainer couldn't connect | Used the Edge Agent form | Plain **Agent** form ("Environment address") |

## Still open

- Connect the clients. Obsidian is on the laptop with a local vault (since Dec 12); LiveSync, its encryption passphrase and the phone are still to do. Back up the vault before the first sync.

## Related

[pve-node3](../pve-node3/) · [caddy-01](../caddy-01/) · [pbs-01](../pbs-01/)
