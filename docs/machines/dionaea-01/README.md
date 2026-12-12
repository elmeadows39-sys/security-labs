# dionaea-01 — Malware-Capture Honeypot

| | |
|---|---|
| **Role** | Second honeypot (malware capture), alongside [cowrie-01](../cowrie-01/) |
| **Type** | Proxmox VM 116 on `lab-pve` |
| **OS** | Debian 13 (trixie), kernel 6.12 |
| **Resources** | 2 vCPU · 2 GB RAM · 16 GB disk (local-lvm) |
| **Network** | DMZ — VLAN 30, static `192.168.30.11/24` |
| **Software** | Dionaea (`dinotools/dionaea:nightly`) in Docker |
| **Status** | Built and monitored — **not yet exposed to the internet** |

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

## Going live (planned)

Exposure will be a **destination NAT on the OPNsense WAN** to `192.168.30.11`, for TCP **21, 23, 80, 445, 1433, 3306**, the same way Cowrie's port 22 is forwarded. Two kill switches are available: untick the NAT rule and apply, or stop VM 116.

Still to do:
- A high-severity Wazuh rule (Discord alert) for malware downloads, written once real traffic shows the field names.
- A write-up of the first week of captures.

## Related

[cowrie-01](../cowrie-01/) · [wazuh-04](../wazuh-04/) · [opnsense-01](../opnsense-01/) · [uptime-kuma-01](../uptime-kuma-01/) · [pbs-01](../pbs-01/) · [lab-pve](../lab-pve/)
