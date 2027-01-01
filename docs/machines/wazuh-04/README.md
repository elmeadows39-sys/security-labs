# wazuh-04 — SIEM

| | |
|---|---|
| **Role** | The lab's SIEM: every machine's logs, file-integrity changes and honeypot activity land here |
| **Type** | Proxmox VM 100 on `lab-pve` |
| **OS** | Ubuntu 22.04 LTS |
| **Resources** | 4 vCPU · 8 GB RAM · 100 GB disk (ssd-thin, discard on) |
| **Network** | Trusted — VLAN 10, `192.168.10.80` · `https://wazuh.meadows-lab.com` |
| **Software** | Wazuh **4.14.12** all-in-one: manager, indexer (OpenSearch), dashboard, Filebeat |
| **Status** | Running · 20 agents, 18 active (Jellyfin's and Habitica's are offline while those guests are off) |

## Why it exists

A homelab with no visibility is just a pile of services. Wazuh collects logs, file-integrity events and rootcheck results from every Linux host, the firewall and the honeypots, then runs them through the stock ruleset plus my own rules. Anything level 10 or higher goes to Discord on my phone.

## Design decisions

- **All-in-one on one VM.** Manager, indexer and dashboard share one box. That's plenty for ~20 agents and keeps upgrades simple.
- **Indexer bound to localhost** (`127.0.0.1:9200`). Only the dashboard and Filebeat talk to it.
- **Versions pinned.** The Wazuh packages are `apt-mark hold` on the server and on every agent. Upgrades run server first, then agents, on purpose and never by accident. Agents are never newer than the manager.
- **Agents retry on boot.** A systemd drop-in restarts an agent that starts before the network is ready.
- **Read-only dashboard user** for the Homepage widget (alert count and latest alert), separate from the admin account.
- **90-day index retention** so the indexer can't fill the disk.

## Agents

| Where | Agents |
|---|---|
| **Proxmox nodes** | lab-pve, pve-node2, pve-node3 |
| **Firewall** | opnsense-01 (Wazuh plugin; Suricata alerts come through it) |
| **DNS** | pihole-01, pihole-02, unbound-01 |
| **Core services** | caddy-01, vaultwarden-01, uptime-kuma-01, actual-01, pbs-01 |
| **Apps** | nextcloud-aio-02, immich-01, mealie-01, obsidian-01, habitica-01 (off), jellyfin-02 (off) |
| **Honeypots (DMZ)** | cowrie-01, dionaea-01 |

Home Assistant OS doesn't support the agent; it's covered by Kuma and backups instead.

## Custom rules

| Rule | What it does | Level |
|---|---|---|
| 100003 / 100004 | Cowrie login / command: recorded, not pushed | 5 |
| 100005 / 100007 | Cowrie file download / **upload**: malware delivery | **12** |
| 100006 | Cowrie port-forward / pivot attempt | 8 |
| 100008 / 100009 | Cowrie repeat of an already-known sample (CDB hash list) | 5 |
| 100011 | Cowrie download that failed: nothing was captured, so nothing to push | 5 |
| 100050 | FIM: `/etc/hosts` modified | **12** |
| 100060 | Silence a rootcheck false positive on OPNsense's FAT `/boot/efi` | 0 |
| 100070 | Suricata MALWARE / COINMINER / CNC / TROJAN / ATTACK_RESPONSE from the firewall | **10** |
| 100100 / 100101 | Dionaea base match / accepted connection (Kuma's checks filtered out) | 0 / 3 |
| 100110 | FIM: critical `/etc` file changed (passwd, shadow, sudoers, sshd_config, cron) on any host | **10** |
| 100111 | Dionaea disk at 90% or more (at most once an hour) | **10** |
| 100112 | Dionaea disk reading, recorded hourly for the honeypot history table | 3 |
| 87105 (stock) | VirusTotal flags a new Dionaea capture (realtime FIM on its binaries folder) | **12** |
| 100030 | VirusTotal false-positive suppression | 0 |
| 100010 / 100020 | RDP brute force / Kerberoasting ([AD lab](../../ad-kerberoasting-lab.md), retired) | 12 |

**Malware sample review:** `vt-auto` runs every 6 hours. It finds Cowrie download/upload hashes that aren't on the known list yet, looks each one up on VirusTotal by hash (nothing is uploaded), adds it to the list with a label, reloads the manager and posts a summary to Discord. Samples VirusTotal doesn't know get a `review-` label until I look at them by hand. New samples alert once; repeats stay quiet. The list holds 97 reviewed samples (Dec 2026).

**VirusTotal integration:** Wazuh's built-in integration looks up file-integrity events on VirusTotal, but only for **dionaea-01** (`<event_location>`). The free API allows 4 lookups a minute, and sending every host's file changes used about two-thirds of the day's lookups on routine system files.

**Honeypot history:** a script on this VM counts Cowrie and Dionaea activity per day from the alert logs every hour and serves it as a small web page, which the [Homepage dashboard](../actual-01/#homepage-dashboard) shows on its Security tab. New files and known malware have separate columns, so old samples don't look like new ones.

## History

| When | Change |
|---|---|
| Feb–Mar 2026 | Three failed builds: a broken upgrade, a 50 GB disk that was too small, and an indexer on NFS. wazuh-04 was the fourth try ([original build](setup.md)) |
| May | Moved to VLAN 10; AD attack lab rules |
| Oct 30 | Honeypot rule overhaul after going live ([write-up](../cowrie-01/goes-live.md)) |
| Nov | Suricata → Wazuh working; known-sample CDB list; `vt-review.py` |
| Nov–Dec | 4.14.8 → 4.14.10 → **4.14.11** (server, then every agent) |
| Dec 11 | Dionaea rules; first Dionaea alert |
| Dec 12 | Disk discard enabled and trimmed: its slice of the SSD pool dropped from 95% to 33% |
| Dec 13 | AIDE removed lab-wide (syscheck covers file integrity); rule 100110; Dionaea capture alerts via FIM + VirusTotal; rule 100111 |
| Dec 14 | Honeypot history page |
| Dec 16 | `vt-auto` replaces the manual `vt-review.py` run; rule 100112 |
| Dec 18 | VirusTotal integration limited to dionaea-01 (lookups were being rate-limited) |
| Dec 25 | Rule 100011 for failed downloads; known-malware column on the honeypot history page; known list at 97, with every Panchan copy labelled ([investigation](../cowrie-01/panchan.md)) |
| Dec 31 | **4.14.12**, server first, then every agent except the firewall's, which updates with its OPNsense plugin |

## Monitoring & protection

| Layer | How |
|---|---|
| **Alerts out** | Level ≥ 10 → Discord `#security-alerts` → phone |
| **Uptime** | Uptime Kuma HTTPS check on the dashboard |
| **Backups** | Proxmox Backup Server, in lab-pve's job. Snapshots are only for upgrades and are deleted the same day |
| **Patching** | Ubuntu unattended security upgrades (Wazuh packages held); a daily check pings my phone when a reboot is needed |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Indexer wouldn't start | Data path on NFS breaks the OpenSearch security plugin | Local disk only |
| Install failed | 50 GB disk too small | 100 GB, LVM expanded right after the Ubuntu install |
| VM paused overnight (Nov 8) | An upgrade snapshot left overnight filled the shared SSD pool | Deleted it and resumed; rule: never leave a snapshot overnight |
| `filebeat setup` returned 503 | Run too soon after the indexer restarted | Wait for the cluster to be healthy, then rerun |
| Discord flooded by honeypot logins | Every Cowrie login was level 10 | Logins and commands to level 5; only malware delivery pushes |
| Hundreds of `/boot/efi` rootcheck alerts | FAT partition false positive on the firewall | Rule 100060 (level 0) |
| Three Discord alerts per Dionaea capture | The file arrives as `.tmp`, changes, then is renamed | Agent ignores `.tmp$` in syscheck |
| Disk reading missing from the history table | Rule 100112 first matched `df`'s header line, and the hourly limit hid the real line | Match only the line with the percentage |
| Failed Cowrie downloads treated as malware deliveries | `file_download.failed` events also matched the download rule (100005, level 12) | Rule 100011 (level 5) catches them |
| ~2 of 3 VirusTotal lookups refused | Every host's file changes shared one free key (4/min) with `vt-auto` | `<event_location>dionaea-01</event_location>` on the integration |

## Related

[cowrie-01](../cowrie-01/) · [dionaea-01](../dionaea-01/) · [opnsense-01](../opnsense-01/) · [lab-pve](../lab-pve/) · [pbs-01](../pbs-01/) · [uptime-kuma-01](../uptime-kuma-01/)
