# cowrie-01 — Internet-Facing SSH Honeypot

| | |
|---|---|
| **Role** | SSH honeypot exposed to the internet, alongside [dionaea-01](../dionaea-01/) |
| **Type** | Proxmox LXC 108 on `lab-pve` (**unprivileged**) |
| **OS** | Debian 12 |
| **Resources** | 1 vCPU · 512 MB RAM · 8 GB disk |
| **Network** | DMZ — VLAN 30, `192.168.30.10/24` |
| **Software** | Cowrie **3.1.12** (git install, Python venv, systemd service) |
| **Status** | **Live** — WAN TCP 22 forwarded here since Oct 29, 2026 |

## Why it exists

Cowrie pretends to be a Linux server's SSH. Bots log in, type commands and try to drop malware, but everything runs in an emulated shell and nothing touches the real system. It's the lab's main source of real attacker data: credential spraying, shell fingerprinting and malware samples, all fed into the SIEM.

## Design decisions

- **Unprivileged container.** A container escape would land as an unprivileged user on the Proxmox host.
- **DMZ in both directions.** OPNsense blocks the DMZ from every private network, and blocks the house LAN and the Trusted VLAN from the DMZ. One narrow rule lets Uptime Kuma health-check port 2222.
- **One port forward.** WAN TCP 22 goes to `192.168.30.10:2222` and is logged. The firewall's own SSH server is disabled, so nothing real listens on 22.
- **Public DNS resolvers** (9.9.9.9 / 1.1.1.1). The DMZ never touches the internal Pi-holes.
- **No stock identity.** The default hostname `svr04` is a well-known Cowrie giveaway. It's now `web01`, with a current Debian 12 kernel string ([write-up](fingerprinting.md)).
- **Pinned to `lab-pve`.** Only lab-pve's switch port carries VLAN 30.

## History

| When | Change |
|---|---|
| May 2026 | Built on the flat network, Cowrie 2.9 ([original setup doc](setup.md)), then moved to the DMZ (VLAN 30) |
| Oct 23 | DMZ isolated from the LAN and Trusted networks |
| Oct 29 | **Exposed to the internet**: scanners in one minute, a cryptominer in 24 hours ([write-up](goes-live.md)) |
| Oct 30 | Fresh install on Cowrie 3.x |
| Nov–Dec | Kept current with each release (3.1.5 → 3.1.12), using a snapshot → upgrade → traffic check → delete-snapshot routine |
| Dec 6 | Identity changed `svr04` → `web01`; fingerprinting study |
| Dec 13–14 | Reported the `!` gap upstream ([cowrie/cowrie#40870](https://github.com/cowrie/cowrie/issues/40870)); fixed in 3.1.12, deployed Dec 14. Downloads jumped from 0–4 a day to 29 the same day |

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent ships Cowrie's JSON log. Custom rules keep logins and commands **recorded but quiet** (level 5) and send **malware delivery to Discord** (downloads 100005 and uploads 100007, level 12). |
| **Known-sample list** | A Wazuh CDB list of hashes already reviewed (76 so far). Repeats of a known sample drop to level 5, so Discord only hears about **new** files. |
| **Sample review** | `vt-review.py` on the Wazuh server collects new hashes from the alerts, looks them up on VirusTotal by **hash only** (nothing is uploaded), and prints lines ready to paste into the known list. Files never leave the DMZ. |
| **Uptime** | Uptime Kuma TCP check on 2222, from the one allowed monitoring IP. |
| **Backups** | Proxmox Backup Server, in lab-pve's job. |
| **Patching** | Debian unattended security upgrades; Cowrie upgraded by hand from release tags. |
| **Kill switch** | `pct stop 108`, or untick the NAT rule in OPNsense. |

## What the internet sends

- **Scouts** that read the banner and leave, from professional scanners and compromised home devices.
- **Password spraying** against `root` and `ubuntu`, with keyboard walks, `Admin@123` variants and vendor defaults.
- **Shell fingerprinting** before any payload: arithmetic (`$((19+23))`), `/proc/self/stat` reads and canary strings. Cowrie passes the common checks.
- **Malware:** XMRig cryptominers, trojans, and a family (`kp2s_deface`) that always arrives truncated when it's streamed over SSH stdin.

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Discord flooded with 1,200+ alerts a day | Every login and command alerted at level 10 | Logins and commands moved to level 5 (recorded, not pushed) |
| The first real malware raised no alert | Rules covered downloads but not SFTP **uploads** | New rule 100007 for `cowrie.session.file_upload` |
| The same samples kept alerting | Bots re-send identical files | Known-hash CDB list, so repeats drop to level 5 |
| Time-filtered searches pulled in the wrong sessions | The container clock is UTC | Pass a timezone, or check the event timestamp in `cowrie.json` |
| Most `kp2s` hashes aren't on VirusTotal | Stdin-piped uploads arrive truncated, so no complete file exists anywhere | Labelled as truncated in the known list; root cause still open |

## Still open

- A "probe and leave" counter: sessions that fingerprint the shell and disconnect without sending a file, as an early warning that bots can spot the honeypot.
- More disguise, one change at a time: fake users and filesystem (`honeyfs`), `/proc` contents. The SSH banner already matches Debian 12.
- A log retention policy.

## Related

[dionaea-01](../dionaea-01/) · [wazuh-04](../wazuh-04/) · [opnsense-01](../opnsense-01/) · [uptime-kuma-01](../uptime-kuma-01/) · [pbs-01](../pbs-01/) · [lab-pve](../lab-pve/)
