# nextcloud-aio-02 — Files, Calendar & Office

| | |
|---|---|
| **Role** | Self-hosted replacement for OneDrive/Google Drive and Google Calendar: files, calendar, contacts, tasks and in-browser Office |
| **Type** | Proxmox VM 106 on `lab-pve` |
| **OS** | Ubuntu 22.04 LTS |
| **Resources** | 4 GB RAM · 32 GB system disk (ssd-thin, discard on) · data on NFS |
| **Software** | Nextcloud **All-in-One** (Docker: Apache, PostgreSQL, Redis, Collabora Office, Client Push) |
| **Network** | Trusted — VLAN 10, `192.168.10.90` · `https://nextcloud.meadows-lab.com` · admin panel `https://aio.meadows-lab.com` |
| **Status** | Running |

The original build and the reasons the first manual install was retired are in the **[setup guide](setup.md)**.

## What it's used for

- **Calendar** (the household's source of truth), synced to the iPhone over CalDAV, plus a US holidays subscription and contact birthdays.
- **Contacts**, imported from the phone.
- **Files:** documents, lab journals and the **OPNsense config backups**, which the firewall uploads automatically on every change.
- **Office:** document editing in the browser (built into AIO).

## Design decisions

- **AIO instead of a manual install.** Two weeks fighting a hand-built Nextcloud and a separate Collabora container ended in favor of AIO, which bundles and updates everything together.
- **Data lives on the 4 TB HDD**, NFS-mounted from lab-pve on the same VLAN. The VM disk holds only the OS and containers.
- **App passwords per device** (phone CalDAV, desktop client, firewall backups). A lost device gets its own password revoked and nothing else changes.
- **Not on the internet:** home or WireGuard only.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent |
| **Uptime** | Kuma monitors for Nextcloud and the AIO panel |
| **Backups** | Proxmox Backup Server, in lab-pve's job (VM); the data disk is on the HDD |
| **Patching** | Ubuntu unattended security upgrades; AIO updates every container from its panel |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Containers started on empty folders after a host reboot | They came up before the NFS mount | `mount -a` + restart; check mounts after any lab-pve reboot |
| VM paused overnight (Nov 8) | The shared SSD pool filled from a forgotten snapshot | Freed space and resumed; same-day snapshot rule |
| Browser rejected the AIO panel's certificate | AIO's self-signed cert | Served through Caddy at `aio.meadows-lab.com` |
| AIO kept redirecting to a different address | `AIO_URL` follows the address used when you click "Start containers" | Start containers from the Caddy name |
| The button to the AIO panel opened AIO's GitHub page instead (Jan 1) | Not found | Stopped AIO's Apache container, logged in to the panel directly with its passphrase, updated, and started the containers from the Caddy name. The button worked again |
| Contact birthdays didn't update | Only edits made in Nextcloud Contacts feed the birthday calendar | Edit contacts in Nextcloud |

## Related

[lab-pve](../lab-pve/) · [caddy-01](../caddy-01/) · [immich-01](../immich-01/) · [opnsense-01](../opnsense-01/)
