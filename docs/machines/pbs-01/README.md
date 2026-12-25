# pbs-01 — Proxmox Backup Server

| | |
|---|---|
| **Role** | Backup target for every guest in the cluster: deduplicated, incremental, verified |
| **Type** | Proxmox VM 112 on `pve-node3` |
| **OS** | Proxmox Backup Server 4.2 |
| **Resources** | 2 vCPU · 4 GB RAM · 32 GB system disk + **500 GB datastore disk** (`store1`, ext4) |
| **Network** | Trusted — VLAN 10, `192.168.10.112` · `https://pbs.meadows-lab.com` |
| **Status** | Running · every job `TASK OK` since the first full run Dec 7, 2026 |

For the full build story, including the least-privilege token, see the **[backup server write-up](backup-server.md)**.

## What it protects

| Job | Guests | Schedule |
|---|---|---|
| lab-pve | 100, 101, 102, 104, 105, 106, 107, 108, 114, 116 | Every third day, 04:00 |
| pve-node2 | 103, 111 | Every third day, 04:00 |
| pve-node3 | 110, 115, 117, 118, 119 | Every third day, 04:30 |

## Design decisions

- **Separate node from most guests.** It runs on pve-node3, so losing lab-pve doesn't take its backups with it.
- **Backup-only API token.** The cluster logs in as `pve-backup@pbs!pve` with the `DatastoreBackup` role. It can add backups and restore its own, but it **cannot delete or prune**, so a compromised node can't wipe the backups.
- **Retention lives on the server.** A PBS prune job (daily, keep-last 10) and garbage collection do the cleanup; the cluster's jobs are set to "keep all."
- **Daily verify.** Each snapshot is checked against its stored checksums and re-verified every 30 days.
- **Doesn't back itself up** into its own datastore.

## Numbers (Dec 8, before Dionaea, Mealie, Obsidian and Habitica were added)

| | |
|---|---|
| Backup groups | 13 (all verified OK) |
| Deduplication factor | **4.70** |
| Datastore used | ~58 GB of 500 GB (12%) |

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent |
| **Uptime** | Uptime Kuma HTTPS check on port 8007 |
| **Patching** | PBS no-subscription repo; unattended security upgrades |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Next backup would fail with an owner error after the token switch | Backup groups belong to the identity that created them | `proxmox-backup-client change-owner` on all groups |
| Prune failed under the token | The token can't delete (by design) | Retention moved to a PBS prune job |
| PBS login fields read-only in the Proxmox GUI | PVE 9 behavior | `pvesm set pbs --username … --password …` |
| The first change-owner in the loop failed | Fingerprint confirmation prompt | Accepted the fingerprint, reran the loop |

## Still open

- An off-site copy: a PBS sync job to a second location.
- Optional client-side encryption, with the key kept off-box.
- Move the datastore to SSD when pve-node3 gets one.

## Related

[pve-node3](../pve-node3/) · [lab-pve](../lab-pve/) · [pve-node2](../pve-node2/)
