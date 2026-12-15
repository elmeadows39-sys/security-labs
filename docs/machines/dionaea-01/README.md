# dionaea-01 — Malware-Capture Honeypot

| | |
|---|---|
| **Role** | Second honeypot (malware capture), alongside [cowrie-01](../cowrie-01/) |
| **Type** | Proxmox VM 116 on `lab-pve` |
| **OS** | Debian 13 (trixie), kernel 6.12 |
| **Resources** | 2 vCPU · 2 GB RAM · 16 GB disk (local-lvm) |
| **Network** | DMZ — VLAN 30, static `192.168.30.11/24` |
| **Software** | Dionaea (`dinotools/dionaea:nightly`) in Docker |
| **Status** | **Live since Dec 13, 2026** — WAN TCP 21, 23, 80, 445, 1433, 3306 forwarded |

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
| **Disk** | The agent runs `df -P /` every 6 minutes; manager rule **100111** (level 10, at most once an hour) alerts at 90% or more. |
| **Uptime** | Uptime Kuma TCP check on port 445. A narrow OPNsense rule lets **only** Kuma's IP reach the DMZ on that port, placed above the "Block Trusted → DMZ" rule. |
| **Backups** | Nightly to Proxmox Backup Server, in lab-pve's job. |
| **Patching** | Debian unattended-upgrades (security). The Dionaea image is a nightly tag, so container updates are done by hand and never auto-pulled. |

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
- A **daily cleanup** cron that deletes bistreams and captured binaries older than 14 days.
- The **SQLite logger turned off** (it grows without limit, and the JSON log already feeds Wazuh).
- The **disk alert** (rule 100111) and the **capture alert** (realtime FIM + VirusTotal).

**Exposure.** One OPNsense port alias, `Dionaea_ports` (21, 23, 80, 445, 1433, 3306), and one Destination NAT rule: WAN, TCP, destination *WAN address* port `Dionaea_ports` → `192.168.30.11` port `Dionaea_ports`, logged, with an associated pass rule. Using the alias on both sides maps each port 1:1. **Kill switch:** untick the rule and apply, or stop VM 116.

**First results.**
- First connections within a minute (MySQL 3306 and SMB 445).
- **First capture 14 minutes after go-live:** a WannaCry DLL (5,267,459 bytes, 65 of 70 engines on VirusTotal, spread through the EternalBlue SMB exploit, CVE-2017-0144).
- About a dozen more copies over the next day, all the same size with different hashes: the worm re-packs itself per victim.
- Telnet (23) gets the most connections (Mirai-style botnets), but every capture so far arrived over SMB.
- Disk use stayed under 20%.

**Seen from outside.** An nmap scan from a phone hotspot showed only the expected ports open. It also **named ports 445 and 1433 "Dionaea honeypot"**: the stock service banners are well-known fingerprints. Worms like WannaCry don't check, but a human attacker would. Disguising those banners is a possible next step.

Still to do:
- A write-up of the first weeks of captures.
- Possibly change the fingerprinted banners.

## Related

[cowrie-01](../cowrie-01/) · [wazuh-04](../wazuh-04/) · [opnsense-01](../opnsense-01/) · [uptime-kuma-01](../uptime-kuma-01/) · [pbs-01](../pbs-01/) · [lab-pve](../lab-pve/)
