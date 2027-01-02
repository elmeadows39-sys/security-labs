# security-labs

A home network and homelab built for hands-on learning in infrastructure, security operations and system administration, documented as a portfolio for SOC / blue-team roles.

The edge is a dedicated **OPNsense firewall on bare metal (HP Z240)**, which segments the house into four networks. The lab runs on a **3-node Proxmox VE cluster**, with a SIEM watching every host, two internet-facing honeypots in an isolated DMZ, and backups to a dedicated Proxmox Backup Server.

---

## 🧭 Start here

| | |
|---|---|
| **[🖥️ Machines](docs/machines/)** | One page per machine: what it does now, how it's protected, what went wrong building it. **Start here.** |
| **[📖 Write-ups](#-write-ups)** | Stories of specific projects and incidents, such as the honeypot going live or the firewall cutover |
| **[🔧 Build guides](#-build-guides)** | How things were first set up (older; each machine page says what's changed since) |

---

## Network

![Network diagram: the OPNsense firewall and managed switch, three Proxmox nodes with their containers and VMs, the household LAN, the IoT network and the honeypot DMZ](diagrams/Homelab4.0.png)

*Diagram 4.0, December 2026 ([draw.io source](diagrams/Homelab4.0.drawio)). Thick black lines are trunks that carry every VLAN.*

| Network | Subnet | Purpose |
|---|---|---|
| LAN (household) | 192.168.1.0/24 | Household devices and Wi-Fi |
| **VLAN 10, Trusted** | 192.168.10.0/24 | Every lab service and all three Proxmox nodes |
| **VLAN 20, IoT** | 192.168.20.0/24 | TVs, thermostat, camera: internet + DNS only, plus one narrow rule so the TVs can reach Plex |
| **VLAN 30, DMZ** | 192.168.30.0/24 | Internet-facing honeypots, isolated in **both** directions |
| WireGuard | 10.9.0.0/24 | Remote access, built into OPNsense |

**DNS:** every device resolves through **two Pi-holes on different nodes**, each backed by a recursive, DNSSEC-validating Unbound. No third-party DNS provider is in the chain.
**Names & TLS:** every lab UI is `*.meadows-lab.com` behind Caddy with a Let's Encrypt wildcard certificate (DNS-01 challenge). No web UI is exposed to the internet.

### Firewall highlights ([opnsense-01](docs/machines/opnsense-01/))

- **WAN inbound:** only WireGuard and the honeypot port forwards. Private and bogon networks are blocked.
- **DMZ:** can reach the internet and nothing private. LAN and Trusted are blocked *from* the DMZ, with two single-host rules so Uptime Kuma can health-check each honeypot.
- **IoT:** DNS to the Pi-holes only, internet, and an alias rule for the TVs → Plex.
- **Suricata IDS** on the WAN and the IoT VLAN (detect-only, Emerging Threats rules), feeding Wazuh.
- Config uploaded to Nextcloud on every change; ZFS boot-environment snapshot before upgrades.

---

## Hardware

| Component | Details |
|---|---|
| **Firewall** | HP Z240 SFF, Intel I340 4-port NIC, OPNsense 26.7 ([page](docs/machines/opnsense-01/)) |
| **Proxmox node 1** | i7-2600K, 32 GB DDR3, SSD + HDD pools, 4 TB external HDD for NFS ([lab-pve](docs/machines/lab-pve/)) |
| **Proxmox node 2** | Retired HP laptop, i5-5200U, 8 GB ([pve-node2](docs/machines/pve-node2/)) |
| **Proxmox node 3** | Retired Dell Inspiron 3668, i3-7100, 16 GB, 1 TB ([pve-node3](docs/machines/pve-node3/)) |
| **Desktop / media server** | Ryzen 7, GTX 1070 Ti, 2× 10 TB: Plex + ErsatzTV for the IoT TVs ([page](docs/machines/supercomputer/)) |
| **Switch** | TP-Link TL-SG108PE (managed): 802.1Q trunks to the firewall and lab-pve, access ports for the other nodes and the IoT APs ([page](docs/machines/switch-sg108pe/)) |
| **Wi-Fi, household** | TP-Link Archer AX1300 in AP mode ([page](docs/machines/ax1300/)) |
| **Wi-Fi, IoT** | Netgear R6250 in AP mode, 5 + 2.4 GHz ([page](docs/machines/netgear-r6250/)) · outdoor-rated MikroTik "SweetSpot" 2.4 GHz AP extending IoT coverage ([page](docs/machines/sweetspot10/)) |
| **IoT devices** | Two Roku TVs, a Sensi thermostat, a porch camera, all on VLAN 20 ([page](docs/machines/iot-devices/)) |
| **Rack** | 15U open frame with a dedicated surge-protected strip |

---

## Services

The cluster `meadows` has 3 nodes, 3 votes, and runs about 20 guests. Every service has a [machine page](docs/machines/).

| Area | Machines |
|---|---|
| **Security** | [wazuh-04](docs/machines/wazuh-04/) SIEM · [cowrie-01](docs/machines/cowrie-01/) SSH honeypot (live) · [dionaea-01](docs/machines/dionaea-01/) malware-capture honeypot (live) |
| **Network** | [opnsense-01](docs/machines/opnsense-01/) · [pihole-01](docs/machines/pihole-01/) · [pihole-02](docs/machines/pihole-02/) · [unbound-01](docs/machines/unbound-01/) · [caddy-01](docs/machines/caddy-01/) |
| **Monitoring & backup** | [uptime-kuma-01](docs/machines/uptime-kuma-01/) · [pbs-01](docs/machines/pbs-01/) |
| **Apps** | [vaultwarden-01](docs/machines/vaultwarden-01/) · [nextcloud-aio-02](docs/machines/nextcloud-aio-02/) · [immich-01](docs/machines/immich-01/) · [actual-01](docs/machines/actual-01/) (Actual, Homepage, Portainer, small apps) · [homeassistant-01](docs/machines/homeassistant-01/) · [mealie-01](docs/machines/mealie-01/) · [obsidian-01](docs/machines/obsidian-01/) · [habitica-01](docs/machines/habitica-01/) (off) · [jellyfin-02](docs/machines/jellyfin-02/) (off) |

---

## Security monitoring

- **Wazuh 4.14.12**, with **20 agents**: all three nodes, the firewall, every Linux guest and both honeypots. Packages are version-held, so upgrades go manager first, then agents.
- **Custom rules:** honeypot logins and commands are recorded quietly; **malware delivery** (download or upload), **Suricata malware/C2/coin-miner** signatures and **`/etc/hosts` tampering** go to Discord. A CDB list of already-reviewed malware hashes keeps repeats quiet. [Full rule table →](docs/machines/wazuh-04/#custom-rules)
- **Malware review by hash only:** `vt-auto` looks new honeypot samples up on VirusTotal every 6 hours without uploading anything and adds them to the known list; files never leave the DMZ.
- **Honeypot history:** a dashboard table of Cowrie and Dionaea activity per day, rebuilt hourly from Wazuh alerts.
- **Uptime Kuma** (~28 monitors) runs on a different node from the main host, and a **Healthchecks.io heartbeat** catches whole-house outages.
- **Daily reboot check:** one push notification when any VM, container or node needs a reboot.

## Backups

- **Proxmox Backup Server** on node 3: deduplicated (4.7×), incremental, verified daily. One job per node, every third day.
- The cluster connects with a **backup-only API token** that can't delete or prune. Retention runs on the PBS side.
- OPNsense, switch and AP configs are kept in Nextcloud.

---

## Recently completed (Nov 2026 – Jan 2027)

- **3-node Proxmox cluster**, with workloads spread so the monitor and the backups don't live on the host they protect.
- **Proxmox Backup Server** with a least-privilege token ([write-up](docs/machines/pbs-01/backup-server.md)).
- **Redundant DNS:** a second Pi-hole with its own Unbound on a different node.
- **Second honeypot live (Dec 13):** Dionaea in the DMZ caught its first WannaCry sample 14 minutes after go-live. Every new capture is checked on VirusTotal and alerted to Discord ([page](docs/machines/dionaea-01/)).
- **Honeypot fingerprinting study:** how bots test whether a shell is real ([write-up](docs/machines/cowrie-01/fingerprinting.md)). A gap it found was reported upstream as [cowrie/cowrie#40870](https://github.com/cowrie/cowrie/issues/40870) and fixed in Cowrie 3.1.12.
- **Critical-file alerts:** changes to `/etc/passwd`, `shadow`, `sudoers`, `sshd_config` and cron on any agent go to Discord.
- **Backup failure alerts:** Proxmox VE and PBS post warnings and errors to Discord.
- **Self-healing honeypot, then the real fix:** a watchdog restarted Dionaea whenever it froze ([incident](docs/machines/dionaea-01/#incident-smb-listener-hang-dec-17-2026)) until the cause turned up: one malformed packet and a one-line patch ([write-up](docs/machines/dionaea-01/freeze.md)).
- **Suricata → Wazuh**, and **WireGuard moved into OPNsense** (one less container).
- **Home Assistant**, **Mealie**, **Habitica**, and an **Obsidian sync server** ([write-up](docs/machines/obsidian-01/livesync.md)).
- **Thin-pool cleanup:** discard + trim took the SSD pool from 82% to 40%.

## In progress

- A second SSD for lab-pve.
- Connecting the Obsidian clients to the sync server (the laptop has a local vault; the phone is next).

## Planned

- An off-site backup copy, encrypted before it leaves the house (PBS sync job).
- A newer desktop as the main node, with lab-pve taking over from the laptop node (which only has 100 Mb Ethernet).

---

## 📖 Write-ups

**Network & infrastructure**
- [Z240 Edge Cutover: OPNsense on Dedicated Hardware](docs/z240-edge-cutover.md)
- [Z240 Cutover Attempt & Edge Router Failure](docs/z240-cutover-and-edge-router-failure.md) (the failed first try)
- [Router Replacement & the Dual-Homed OPNsense Routing Bug](docs/router-replacement-opnsense-routing.md)
- [VLAN Migration: Moving a Live Lab Off a Flat Network](docs/vlan-migration.md)
- [IoT VLAN 20: Isolated Wi-Fi for Smart Devices](docs/iot-vlan20-build.md)
- [Pi-hole + Unbound: Self-Hosted Recursive DNS](docs/pihole-unbound-setup.md)
- [Proxmox Backup Server for a 3-Node Cluster](docs/machines/pbs-01/backup-server.md)
- [Self-Hosted Obsidian Sync (CouchDB + LiveSync)](docs/machines/obsidian-01/livesync.md)
- [One Dashboard, Many Small Keys: Least Privilege for a Lab Dashboard](docs/homepage-dashboard.md)

**Security**
- [Cowrie Honeypot Goes Live: First 24 Hours on the Internet](docs/machines/cowrie-01/goes-live.md)
- [Cowrie vs. the Bots: Honeypot Fingerprinting in the Wild](docs/machines/cowrie-01/fingerprinting.md)
- [One Worm, 23 Fingerprints: Tracking Panchan Through My Honeypot](docs/machines/cowrie-01/panchan.md)
- ["REAL or FAKE?": An Attacker Tests My Honeypot](docs/machines/cowrie-01/honeypot-check.md)
- [Dionaea's First Week on the Internet](docs/machines/dionaea-01/first-week.md)
- [The Two-Byte Lie: Why My Honeypot Kept Freezing](docs/machines/dionaea-01/freeze.md)
- [Active Directory Attack Lab: Brute Force & Kerberoasting](docs/ad-kerberoasting-lab.md)
- [VirusTotal + File Integrity Monitoring](docs/virustotal-fim-integration.md)

## 🔧 Build guides

Older guides from the first builds. IP addresses and versions in them are from the time of writing.

- [Domain + Wildcard Cert Migration](docs/domain-cert-migration.md)
- [WireGuard (wg-easy)](docs/wireguard-setup.md) (retired Nov 2026; WireGuard now runs in OPNsense)
- [Wazuh](docs/machines/wazuh-04/setup.md) · [Cowrie](docs/machines/cowrie-01/setup.md) · [Uptime Kuma](docs/machines/uptime-kuma-01/setup.md) · [Nextcloud AIO](docs/machines/nextcloud-aio-02/setup.md) · [Immich](docs/machines/immich-01/setup.md) · [Portainer](docs/machines/actual-01/portainer-setup.md)
- [External HDD partition layout](docs/machines/lab-pve/hdd-layout.md)
