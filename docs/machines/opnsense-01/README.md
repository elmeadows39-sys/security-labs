# opnsense-01 — Edge Firewall / Router

| | |
|---|---|
| **Role** | The edge of the network: routing, firewall, DHCP, VPN, IDS and port forwards for every network in the house |
| **Type** | Physical: HP Z240 SFF, Intel I340 4-port NIC (igb), 500 GB HDD (ZFS) |
| **OS** | OPNsense **26.7.11p1** (FreeBSD 15) |
| **Interfaces** | WAN `igb0` (ISP fiber, DHCP) · LAN `igb1` trunk: household `192.168.1.1` untagged + VLAN 10 `.10.1`, VLAN 20 `.20.1`, VLAN 30 `.30.1` tagged · WireGuard `wg0` |
| **Status** | Edge router since Oct 10, 2026 |

## What it does

| Function | How |
|---|---|
| **Segmentation** | Four networks. Household LAN; **Trusted** (VLAN 10, lab); **IoT** (VLAN 20, internet + DNS only); **DMZ** (VLAN 30, honeypots, isolated in both directions) |
| **DHCP** | Kea on every network. Household and IoT clients get both Pi-holes as DNS |
| **Remote access** | **WireGuard built in** (since Nov 1; replaced a separate wg-easy container). One WAN port; phone and laptop peers |
| **Dynamic DNS** | `os-ddclient` keeps a DNS-only Cloudflare record on the current WAN IP, using a token scoped to one zone |
| **IDS** | **Suricata on WAN and IoT**, detect-only, 8 Emerging Threats rulesets, updated daily. Alerts ship to Wazuh, and malware, coin-miner, C2, trojan and attack-response signatures go to Discord |
| **Honeypot exposure** | Destination NAT: WAN TCP 22 → Cowrie; TCP 21, 23, 80, 445, 1433, 3306 → Dionaea (port alias `Dionaea_ports`). Both logged |
| **Discovery** | mDNS repeater between Trusted and IoT (casting to the TVs) |
| **Config backups** | Uploaded to Nextcloud on every change (last 5 kept), plus dated save points and ZFS boot-environment snapshots before upgrades |
| **Outage evidence** | Gateway monitoring records WAN latency and loss continuously |

## Firewall policy highlights

- **WAN:** private and bogon networks blocked. Inbound only for WireGuard and the honeypot forwards.
- **DMZ:** can reach the internet (and the Wazuh ports), nothing private. LAN and Trusted are blocked *from* the DMZ, with two narrow exceptions so Uptime Kuma can health-check each honeypot.
- **IoT:** DNS to the two Pi-holes only, internet, and one alias rule letting the TVs reach Plex. Everything else private is blocked.
- **All rules on the new rules engine** (migrated from legacy Nov 7). OPNsense's own SSH server is off.

## Design decisions

- **Dedicated hardware, not a VM.** The firewall used to be a Proxmox VM behind a consumer router, which meant double NAT and a firewall that went down whenever the host rebooted. Dedicated hardware removed both problems.
- **Intel NICs only.** The onboard NIC failed in the first attempt. **VLAN hardware filtering is disabled** on the igb card; that one change ended the "ARP works, traffic doesn't" failure from August.
- **Upgrade safely.** A ZFS snapshot and a config download come first, then the upgrade, then every service is checked; old snapshots are deleted afterward.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent (OPNsense plugin), which also carries the Suricata alerts. A rule silences a rootcheck false positive on the FAT `/boot/efi` partition |
| **Uptime** | Uptime Kuma checks the web UI |
| **Power** | BIOS set to power back on after an outage; the cord was moved after it got bumped loose twice |

## History

| When | Change |
|---|---|
| Spring 2026 | OPNsense runs as VM 111 behind a consumer router |
| Aug | First move to the Z240: dead NIC, VLANs never passed traffic, rolled back ([write-up](../../z240-cutover-and-edge-router-failure.md)) |
| Sep | The old edge router died, which exposed a dual-homed routing bug ([write-up](../../router-replacement-opnsense-routing.md)) |
| Oct 6–10 | Fresh install, config imported by USB, cut over with ~56 minutes of downtime ([write-up](../../z240-edge-cutover.md)) |
| Oct 23 | DMZ isolated from LAN and Trusted |
| Oct 26–30 | 26.1 (end of life, PHP remote-code-execution advisory) → **26.7** |
| Oct 29 | Cowrie forwarded to the internet |
| Nov 1–7 | WireGuard moved in; Suricata on WAN; rules migrated; Suricata → Wazuh |
| Dec 11 | Rule for Kuma → Dionaea |
| Dec 13 | 26.7.10 → 26.7.11p1 (Wazuh agent 4.14.11); Dionaea forwarded to the internet |
| Dec 14 | Suricata added on the IoT VLAN; outside port scan confirmed only the honeypot ports are open |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| VLANs: ARP worked, no traffic crossed (Aug) | VLAN hardware filtering on the igb card (the one change between attempts) | Disabled; passed on the first try in October |
| Config backups to Nextcloud re-uploaded old copies on every save | Backup count was set in the wrong place | Backup Count = 5 in the main Backups section |
| Firewall lost power twice | A bumped power cord | Moved and reseated; BIOS power-on after loss |
| Default route went out the LAN instead of the WAN (Sep, VM era) | Two interfaces on one subnet | Removed the overlap ([write-up](../../router-replacement-opnsense-routing.md)) |

## Related

[lab-pve](../lab-pve/) · [cowrie-01](../cowrie-01/) · [dionaea-01](../dionaea-01/) · [wazuh-04](../wazuh-04/) · [pihole-01](../pihole-01/) · [pihole-02](../pihole-02/)
