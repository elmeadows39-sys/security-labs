# dionaea-01 — Malware-Capture Honeypot

| | |
|---|---|
| **Role** | Second honeypot (malware capture), alongside [cowrie-01](../cowrie-01/) |
| **Type** | Proxmox VM 116 on `lab-pve` |
| **OS** | Debian 13 (trixie), kernel 6.12 |
| **Resources** | 2 vCPU · 2 GB RAM · 16 GB disk (local-lvm) |
| **Network** | DMZ — VLAN 30, static `192.168.30.11/24` |
| **Software** | Dionaea (`dinotools/dionaea:nightly`) in Docker, with a [one-line patch](freeze.md#the-fix) applied inside the container |
| **Status** | **Live since Dec 13, 2026** — WAN TCP 21, 23, 80, 445, 1433, 3306 forwarded |

**Write-ups:** [Dionaea's First Week on the Internet](first-week.md) · [The Two-Byte Lie: Why My Honeypot Kept Freezing](freeze.md)

## Why it exists

Cowrie catches attackers who log in over SSH. Dionaea covers a different part of the internet's noise: automated worms and scanners that go after **SMB, FTP, Telnet, HTTP, MSSQL and MySQL**, and that often try to drop a malware sample. With it running next to Cowrie, the lab sees both the "log in and type commands" attacks and the "exploit the service and push a binary" attacks, and both feed the same SIEM.

## Design decisions

- **A VM, not an LXC container.** Running Docker inside an LXC needs nesting, which weakens the wall between the container and the Proxmox host. Anything that attracts worms gets the stronger boundary, so this is a full VM.
- **DMZ only.** It sits on VLAN 30 with the existing honeypot. OPNsense blocks DMZ → Trusted, so a compromised Dionaea can't reach the lab's internal services.
- **No management path from the trusted side.** There's no Portainer agent, no reverse-proxy name and no dashboard card. **SSH is disabled.** The VM is managed only from the Proxmox host through the QEMU guest agent (`qm guest exec 116`).
- **Public DNS resolvers** (9.9.9.9 / 1.1.1.1). The DMZ is not allowed to query the internal Pi-holes.
- **Pinned to `lab-pve`.** Only lab-pve's switch port carries VLAN 30, so this VM doesn't migrate around the cluster.

## Build summary

1. Debian 13 netinst VM: VirtIO NIC tagged VLAN 30, QEMU guest agent enabled, start on boot.
2. Static IP in `/etc/network/interfaces`, with DNS set by hand.
3. Installed `qemu-guest-agent` first. Every later command was run from the Proxmox host with `qm guest exec`, instead of being typed into the noVNC console.
4. Docker plus the official Dionaea image, on host networking, with config, data and logs bind-mounted from `/opt/dionaea`:

```bash
docker run -d --name dionaea --restart unless-stopped --network host \
  -v /opt/dionaea/etc:/opt/dionaea/etc \
  -v /opt/dionaea/lib:/opt/dionaea/var/lib/dionaea \
  -v /opt/dionaea/log:/opt/dionaea/var/log/dionaea \
  dinotools/dionaea:nightly
```

5. Enabled the JSON log handler (`ihandlers-enabled/log_json.yaml`, `flat_data: true`) so Wazuh can parse the events.
6. Unattended security upgrades on; SSH server disabled.

**Emulated services:** FTP 21, Telnet 23, HTTP 80/443, MSRPC 135, SMB 445, MSSQL 1433, PPTP 1723, MQTT 1883, MySQL 3306, SIP 5060, printer 9100, Memcached 11211, MongoDB 27017, plus a few more.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent reads `/opt/dionaea/lib/dionaea.json`. Custom manager rules in `dionaea_rules.xml`: **100100** (base match on the log location) and **100101** (level 3, one alert per accepted connection; Uptime Kuma's health checks are filtered out). First alert fired Dec 11, 2026. |
| **Malware captures** | Wazuh file-integrity monitoring in **realtime** on `/opt/dionaea/lib/binaries` (temporary `.tmp` files ignored). Each new file is looked up on VirusTotal by hash; a detection raises rule **87105 (level 12) → Discord**. Dionaea's JSON log has no download record for SMB captures, so the file system is the reliable signal. |
| **Disk** | The agent runs `df -P /` every 6 minutes; manager rule **100111** (level 10, at most once an hour) alerts at 90% or more. Rule **100112** (level 3, once an hour) records the normal reading, so the honeypot history page shows disk use per day. It matches only the line with the percentage (`\d+%\s+/`): without that, it matched df's header line first, and the hourly limit then hid the real reading. |
| **Self-healing** | A watchdog cron (`/usr/local/bin/dionaea-watchdog`, every 5 minutes) restarts the container when the SMB listener's accept queue is full. See *Incident* below. Each restart is logged to the journal with the tag `dionaea-watchdog`. |
| **Uptime** | Uptime Kuma TCP check on port 445. A narrow OPNsense rule lets **only** Kuma's IP reach the DMZ on that port, placed above the "Block Trusted → DMZ" rule. |
| **Backups** | Proxmox Backup Server, in lab-pve's job (every third day). |
| **Patching** | Debian unattended-upgrades (security). The Dionaea image is a nightly tag, so container updates are done by hand and never auto-pulled. A new container needs the [freeze patch](freeze.md#the-fix) again. |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Installer failed with "Bad archive mirror" | The DMZ's DHCP hands out the firewall as DNS, and DNS from the DMZ is blocked | Installed without a mirror, then set public DNS by hand |
| `/etc/resolv.conf` emptied after every shutdown | `dhcpcd` was still managing resolv.conf on a static host | `nohook resolv.conf` in `/etc/dhcpcd.conf` |
| Dionaea: "attempt to write a readonly database" | Bind-mount folders were root-owned; the container runs as uid 1000 | `chown -R 1000:1000 /opt/dionaea` |
| JSON log never appeared | `file://var/lib/...` was parsed as a host called "var" | Use three slashes: `file:///opt/dionaea/var/lib/dionaea/dionaea.json` |
| Long `qm guest exec` commands cut off | The default 30-second timeout | `--timeout N`, or poll with `qm guest exec-status` |
| No Wazuh event for SMB captures | Dionaea only writes connection records to JSON | Realtime FIM on the binaries folder + VirusTotal |
| Three Discord alerts per capture | The `smb-XXXX.tmp` file was added, changed, then renamed | `<ignore type="sregex">.tmp$</ignore>` in the agent's syscheck |
| `dionaea.log` grew ~450 MB a day once exposed | `default.levels=all` | `warning,error` in `dionaea.cfg` |

## Going live (Dec 13, 2026)

**Guardrails first.** Before any port was opened:
- **logrotate** for `dionaea.log`, `dionaea-errors.log` and `dionaea.json` (daily, 7 kept, 200 MB cap, compressed, `copytruncate`).
- A **daily cleanup** cron that deletes bistreams and captured binaries older than 14 days. (Since Dec 31, bistreams are kept for 7 days: one MSSQL brute-force bot was adding about 690 MB of recordings a day. That took the disk from 55% to 39%.)
- The **SQLite logger turned off** (it grows without limit, and the JSON log already feeds Wazuh).
- The **disk alert** (rule 100111) and the **capture alert** (realtime FIM + VirusTotal).

**Exposure.** One OPNsense port alias, `Dionaea_ports` (21, 23, 80, 445, 1433, 3306), and one Destination NAT rule: WAN, TCP, destination *WAN address* port `Dionaea_ports` → `192.168.30.11` port `Dionaea_ports`, logged, with an associated pass rule. Using the alias on both sides maps each port 1:1. **Kill switch:** untick the rule and apply, or stop VM 116.

**First results.**
- First connections within a minute (MySQL 3306 and SMB 445).
- **First capture 14 minutes after go-live:** a WannaCry DLL (5,267,459 bytes, 65 of 70 engines on VirusTotal, spread through the EternalBlue SMB exploit, CVE-2017-0144).
- About a dozen more copies over the next day, all the same size with different hashes: the worm re-packs itself per victim.
- Telnet (23) gets the most connections (Mirai-style botnets), but every capture so far arrived over SMB.
- Disk use stayed under 20%.

**Seen from outside.** An nmap scan from a phone hotspot showed only the expected ports open. It also **named ports 445 and 1433 "Dionaea honeypot"**: the stock service banners are well-known fingerprints. Worms like WannaCry don't check, but a human attacker would. Disguising those banners is a possible next step. **SMB done (Dec 19):** the domain and server name were changed in `smb.yaml` (`WORKGROUP` / `FILESRV01`), which removes the `HOMEUSER-xxxxxx` string nmap matches on. WannaCry captures continued the same day. **HTTP done (Dec 21);** only MSSQL still gives itself away (see *Still to do* below).

**First five days (Dec 13–17, UTC days).**

| Day | Connections | Source IPs | Captures | Disk |
|---|---|---|---|---|
| Dec 13 (from 16:43 local) | 108 | 36 | 3 | — |
| Dec 14 | 3,570 | 315 | 21 | — |
| Dec 15 | 8,574 | 343 | 19 | — |
| Dec 16 | 2,690 | 354 | 9 | 23% |
| Dec 17 | 4,310 | 335 | 14 | 25% |

Every capture so far is the same WannaCry DLL family (64–68 engines on VirusTotal), re-packed per victim. Disk grows about 2% a day until the 14-day cleanup starts removing the oldest captures, then levels off well under the 90% alert.

## Incident: SMB listener hang (Dec 17, 2026)

**Symptom.** At 19:23 Uptime Kuma reported dionaea-01 down: the TCP check on port 445 got "Connection failed", and every check after it failed too.

**What it wasn't.** The VM had been up for 7 days, and the Dionaea process for 3 days 14 hours, so nothing had crashed or rebooted. Disk was at 25%.

**What it was.** `ss -ltnp` inside the VM showed the problem in the queue columns:

```
LISTEN 21  20  192.168.30.11:445   ...  dionaea
LISTEN 21  20  192.168.30.11:1433  ...  dionaea
LISTEN  9  20  192.168.30.11:80    ...  dionaea
```

For a listening socket, `Recv-Q` is the number of connections the kernel has completed and that are waiting for the program to `accept()` them, and `Send-Q` is the maximum. **21 waiting with room for 20** means Dionaea had stopped accepting connections on SMB and MSSQL. The kernel queued them until the backlog filled, then dropped new ones, Kuma's included. A local test against `127.0.0.1:445` still passed, because that is a separate socket with an empty queue.

**When.** After a restart, Dionaea's log held only shutdown messages, all stamped **00:07:28 UTC (19:07 local)**, about an hour before the restart. Dionaea runs on an event loop that caches its clock, so the frozen timestamp points to the loop hanging at about 19:07. Kuma noticed 16 minutes later, once the queue was full.

**Ruled out.** logrotate: it uses `copytruncate`, which never signals the process, and it had last run 19 hours earlier. The real cause could not be found, because logging had been turned down to `warning,error` to stop ~450 MB a day of logs. The most likely candidate is Dionaea's SMB code under constant WannaCry traffic. **(Solved Jan 1, 2027: it was the MSSQL code on port 1433. See [the write-up](freeze.md).)**

**Fix.** `docker restart dionaea` brought both queues back to 0. Containment held the whole time: the honeypot is isolated in the DMZ, and a hung listener only means missed captures.

**Prevention.** Larger honeypot platforms handle this class of failure with automatic restarts: T-Pot ships *Autoheal* to restart containers that fail their health checks, and SANS DShield sensors reboot on a schedule. This VM now does the narrow version of that:

```sh
#!/bin/sh
q=$(ss -ltnH | grep "192.168.30.11:445 " | tr -s " " | cut -d" " -f2)
if [ "${q:-0}" -ge 20 ]; then docker restart dionaea >/dev/null && logger -t dionaea-watchdog "restarted, 445 Recv-Q was $q"; fi
```

It runs from `/etc/cron.d/dionaea-watchdog` every 5 minutes. In normal operation the queue sits at 0, so it only acts when the listener is really stuck. `journalctl -t dionaea-watchdog` lists every restart; this VM has no `/var/log/syslog`.

**Lessons.**
- "Process running" is not the same as "service working": check the accept queue, not just the PID.
- Quiet logging saves disk but removes the evidence. If the hang repeats, turn SMB logging up for a while to catch it.
- The Kuma check already retries twice, so this alert was a real outage, not a blip.

Still to do:
- ~~Disguise the FTP, HTTP and MSSQL banners~~ Done Dec 21 except MSSQL: SMB renamed Dec 19; FTP already answers `220 DiskStation FTP server ready.`; HTTP now serves an nginx welcome page instead of a directory listing. The MSSQL version is hard-coded in Dionaea's `tds.py`, so it stays (nmap can still name port 1433).
- ~~Review the watchdog's restarts after a few weeks.~~ Done Jan 1, 2027: at least 12 restarts since Dec 18, cause found and [patched](freeze.md). Watching that the log stays empty. **First automatic restart: Dec 21, 04:45**, with the 445 queue at 21, on a day with 62,088 connections (52,494 of them MSSQL password guessing on port 1433).

## Related

[cowrie-01](../cowrie-01/) · [wazuh-04](../wazuh-04/) · [opnsense-01](../opnsense-01/) · [uptime-kuma-01](../uptime-kuma-01/) · [pbs-01](../pbs-01/) · [lab-pve](../lab-pve/)
