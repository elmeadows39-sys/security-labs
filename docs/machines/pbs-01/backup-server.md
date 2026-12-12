# Proxmox Backup Server for a 3-Node Homelab Cluster

*Meadows Lab — December 3–8, 2026*

## Summary

I added a dedicated **Proxmox Backup Server (PBS)** to my 3-node Proxmox VE cluster, moved every guest's backups onto it, and then switched the cluster away from the PBS `root@pam` account to a **least-privilege API token that can write backups but can't delete them**. Old copies are pruned by a job on PBS itself, not by the nodes.

## Why PBS

Before PBS, backups were plain `vzdump` archive files on an external HDD attached to one node. PBS adds:

- **Deduplication:** repeated data is stored once across all backups. Current factor: **4.70**.
- **Incremental backups:** after the first full copy, only changed chunks are sent.
- **Verification:** each backup can be checked against its stored checksums.
- **A separate security boundary:** backups live on a different box with its own logins.

## Layout

| Item | Setting |
|---|---|
| Server | `pbs-01`, VM 112 on `pve-node3` (Dell Inspiron 3668) |
| Version | PBS 4.2 |
| Resources | 2 vCPU / 4 GB RAM, 32 GB system disk |
| Datastore | `store1`, 500 GB (ext4 on a dedicated virtual disk) |
| Cluster storage | `pbs` (type Proxmox Backup Server), shared to all nodes |

PBS runs on a different node than most of the guests it protects, and it doesn't back itself up into its own datastore.

## Backup jobs

One job per node, all writing to `pbs`:

| Node | Guests | Schedule |
|---|---|---|
| lab-pve | 9 guests (DNS, Caddy, Vaultwarden, Wazuh, Nextcloud, Immich, Cowrie, …) | `*-*-1,4,7,10,13,…` at 04:00 |
| pve-node2 | Pi-hole #2, Uptime Kuma | same days, 04:00 |
| pve-node3 | Actual, Home Assistant | `*-*-1/3 04:30` |

The schedules use **calendar days** (1, 4, 7, 10 …), so jobs run every third day. In a 31-day month they run on the 31st **and** the 1st, which is harmless.

**First full run (Dec 7):** all three jobs ended `TASK OK`. 13 backup groups (8 containers, 5 VMs), 57.8 GB stored, and every snapshot **verified OK**.

## Least privilege: retiring root@pam

The cluster's storage entry first logged into PBS as `root@pam`. Any node holds those credentials, so a compromised node could have **deleted every backup**. The fix:

1. **A dedicated user and token on PBS:** `pve-backup@pbs`, with an API token `pve-backup@pbs!pve`. The secret goes straight into the password manager.
2. **Role `DatastoreBackup` on `/datastore/store1`,** granted to **both** the user and the token. In PBS a token's effective rights are limited by its user's rights, so both need the permission. This role can create backups and restore its own, but **can't prune or delete**.
3. **Ownership transfer.** Every backup group has an owner, the identity that created it, and **only the owner can add new snapshots to the group**. All 13 groups belonged to `root@pam`, so they were handed over in one loop in the PBS shell:
   ```bash
   for g in ct/101 ct/102 … vm/115; do
     proxmox-backup-client change-owner "$g" 'pve-backup@pbs!pve' \
       --repository 'root@pam@localhost:store1'
   done
   ```
   Admins like `root@pam` still see, restore and delete everything.
4. **Pruning moved to the server.** The PVE jobs had **keep-last 10** in their own Retention tab, so each job ran a client-side prune after backing up. The token can't delete, so:
   - PVE jobs → **Keep all backups**
   - PBS → **Prune job, daily 06:00, keep-last 10**
   - PBS → the existing **daily garbage collection** frees the space afterwards.
5. **Switched the cluster to the token.** In PVE 9 the storage's username and password are **read-only in the GUI**, so it's done with `pvesm`:
   ```bash
   read -s -p "Token secret: " S; echo
   pvesm set pbs --username 'pve-backup@pbs!pve' --password "$S"; unset S
   pvesm status | grep pbs   # → active
   ```
6. **Tested** with a manual backup of a small container: `Backup job finished successfully`.

`root@pam` stays as the PBS admin login; only the cluster's connection changed.

**First scheduled run under the token (Dec 10):** all three jobs `TASK OK`, no owner or permission errors, and the 06:00 prune job ran on PBS.

## Lessons

- **Ownership is the hidden step.** Changing the login without transferring group ownership makes the next scheduled backup fail with an owner error.
- **Pruning needs delete rights.** A backup-only token plus client-side retention means failed prunes. Put retention on the PBS side; Proxmox's own GUI suggests this too.
- **Some PBS storage fields can't be edited in the PVE GUI.** Use `pvesm set` for credential changes.
- **Read the schedule string.** `1/3` is day-of-month based, not "every 72 hours."
- **The PBS console can't paste.** Set a temporary root password at install and change it in the web UI right away.

## Next

- Decide on the old `vzdump` files on the external HDD: keep them as a second copy, or reclaim the space.
- Optional client-side encryption (key stored in the password manager and off-box).
- An off-site copy: a PBS **sync job** to a second location.
