# VLAN Migration: Moving a Live Lab Off a Flat Network

*April – October 2026*

Every machine in the lab started on one flat network, `192.168.1.0/24`, alongside the household's phones, laptops and TVs. An SSH honeypot shared a subnet with the password manager. This write-up covers moving the lab onto separate VLANs one machine at a time while the house kept using it: the repeatable procedure, what broke, and how the isolation was tested.

Related write-ups cover the parts on either side of this one: the [IoT VLAN build](iot-vlan20-build.md), the [dual-homed routing bug](router-replacement-opnsense-routing.md) and the [move to a hardware firewall](z240-edge-cutover.md).

---

## Design

| VLAN | Subnet | What goes there | Policy |
|---|---|---|---|
| none (LAN) | 192.168.1.0/24 | Household devices | Default |
| **10, Trusted** | 192.168.10.0/24 | Lab services | Open outbound, including to the household LAN |
| **20, IoT** | 192.168.20.0/24 | Smart devices | Internet and DNS only |
| **30, DMZ** | 192.168.30.0/24 | Honeypot | Internet, DNS and its Wazuh manager only |

At the time, OPNsense ran as a Proxmox VM on the household LAN, behind a consumer router (an ASUS). It was the gateway for the VLANs only, so household traffic never passed through it. That kept the house online while the VLANs were built, but it also caused most of the routing trouble below.

```mermaid
flowchart TB
    ISP[Internet] --> R[ASUS router<br/>192.168.1.1]
    R --> FLAT[Household LAN<br/>192.168.1.0/24]
    FLAT --> OPN[OPNsense VM<br/>192.168.1.254]
    OPN --> V10[VLAN 10 Trusted]
    OPN --> V20[VLAN 20 IoT]
    OPN --> V30[VLAN 30 DMZ]
```

## Building the VLANs (April 14)

- **OPNsense:** three VLAN interfaces on the LAN parent, each with a `.1` gateway and a Kea DHCP pool.
- **Switch (TL-SG108PE):** 802.1Q enabled, with VLANs 10, 20 and 30 tagged on port 5, the Proxmox trunk. All ports stayed untagged in VLAN 1, so nothing changed for the house.

Nothing moved that day. The VLANs existed, but every machine was still on the flat network.

## The first move: a honeypot into the DMZ (May 9)

Cowrie went first because it had the most to gain from isolation. It wasn't exposed to the internet yet, so mistakes were cheap. It turned up five problems:

| Problem | Cause | Fix |
|---|---|---|
| **The DMZ and IoT weren't isolated** | OPNsense uses the first matching rule, and "allow to any" sat above "block private networks". The block could never match | Moved the block above the allow. Found in a rule audit **before** anything was moved in |
| Tagged traffic never reached OPNsense | The Proxmox bridge wasn't VLAN-aware, so Proxmox put Cowrie on a separate bridge, `vmbr0v30` | Turned on **VLAN aware** for `vmbr0`; it took effect after a host reboot |
| Cowrie couldn't reach its own gateway | `192.168.30.1` is inside the blocked `192.168.0.0/16` | Allow rule for the gateway `/32`, above the block |
| DNS queries got no answer | Pi-hole's replies went to the ASUS, which had no route to VLAN 30 | Static route on the ASUS: `192.168.30.0/24` via OPNsense |
| Return traffic was dropped | The container's Proxmox firewall had an input policy of DROP | Set to ACCEPT, leaving OPNsense to do the filtering |

Final DMZ rules, first match wins:

| # | Action | Destination | Why |
|---|---|---|---|
| 1 | Pass | 192.168.30.1/32 | Its own gateway |
| 2 | Pass | Pi-hole, port 53 | DNS |
| 3 | Pass | Wazuh manager, ports 1514–1515 | SIEM agent |
| 4 | **Block** | 192.168.0.0/16 | Everything private |
| 5 | Pass | any | Internet |

## The repeatable procedure

That first move became the template for the rest.

**Before**
1. Check the VLAN's rules: specific allows first, then the block, then the internet rule.
2. Make sure the household router has a static route for the VLAN's subnet.
3. Confirm console login works. `pct enter <ID>` from the host is the way in if it doesn't.
4. Search the machine for hardcoded addresses, especially NFS mounts in `/etc/fstab`.
5. For VMs, take a snapshot.

**Move**
1. Shut the guest down and set **VLAN Tag** on its network device.
2. Set the static address. For a container, that's in the Proxmox network settings. For a VM, it's inside the guest, in netplan.
3. For VMs using cloud-init, stop it from rewriting the network config:
   ```bash
   echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
   ```

**Verify**
1. Ping the gateway, ping the internet, then resolve a name through Pi-hole.
2. Test isolation: a DMZ guest must **fail** to reach the Proxmox host. A Trusted guest is allowed to.
3. Update the Caddy upstream and any monitor that uses an IP address.
4. Confirm the Wazuh agent reconnects.

Lab names all resolve to Caddy, so moving a service meant changing one Caddy line and no DNS records. Only moving Caddy itself meant changing DNS, for 12 names at once.

## Migration order

| Date | Machine | New address |
|---|---|---|
| May 9 | cowrie-01 | 192.168.30.10 |
| May 12 | uptime-kuma-01, vaultwarden-01 | .10.10, .10.11 |
| May 16 | unbound-01, actual-01, caddy-01 | .10.30, .10.40, .10.20 |
| May 18 | wireguard-01, jellyfin-02 | .10.50, .10.60 |
| May 20 | immich-01 | .10.70 |
| May 21–22 | wazuh-04, nextcloud-aio-02 | .10.80, .10.90 |
| May 22–23 | pihole-01 (second attempt) | .10.110 |
| Oct 16 | lab-pve, the Proxmox host | .10.5 |

---

## What broke

### Pi-hole took the whole house down (May 16)

The move itself worked. But Pi-hole was the only DNS server for the house, so the moment its address changed, every household device lost DNS.

Recovery had a circular dependency. The Pi-hole password was in Vaultwarden, Vaultwarden was already on VLAN 10, and the laptop was on a phone hotspot with no route there. The way out was opening Proxmox by IP address and putting Pi-hole back on the flat network.

**The second attempt (May 22–23) succeeded** with a public DNS fallback set on the router, the password retrieved beforehand, Proxmox open by IP, and nearly everything else already moved. It still had one short outage, because the fallback had been typed in but not applied.

### Storage mounts broke silently (May 18–22)

VMs that mounted NFS from the Proxmox host each hit a version of the same problem:

- **Jellyfin** crashed on start. The NFS export only allowed the flat network, and Jellyfin's metadata path pointed at that mount. The path was a leftover, so it was changed to local disk.
- **Immich** moved cleanly, because by then the export was updated to allow VLAN 10 *before* the move.
- **Nextcloud** crash-looped with "Appdata is not present." The export had been updated, but the mount hadn't come back after the address change. `mount -a` and a container restart fixed it.

### Addresses reverted after a reboot (May 21–22)

Immich and Jellyfin each came back from a later reboot on a DHCP address. Cloud-init had rewritten netplan. Disabling its network config became a standard step.

### Moving the SIEM meant touching every agent (May 21)

Wazuh's new address had to be set on all 15 agents. Cowrie stayed disconnected even after its config was right, because the DMZ firewall rule still allowed only the **old** manager address. Updating that one rule brought it back immediately.

### Hardening locked the console (May 16)

After its move, actual-01 refused console logins. The cause was CIS hardening applied the day before, not the VLAN change: its stricter PAM password rules rejected the login. Resetting PAM from the host with `pct enter` and `pam-auth-update --force` fixed it. The other hardened containers were then checked *before* their moves.

### The household lost VLAN 10 for minutes at a time (May – October)

Once Caddy moved, household devices would lose every lab service for a few minutes, then recover. Machines inside VLAN 10 could always reach each other. Several faults were stacked together:

| Found | Fault | Fix |
|---|---|---|
| May 16 | A forgotten WireGuard tunnel on the laptop was carrying traffic to VLAN 10 and **hiding** the problem | Turned it off before testing |
| May 22–23 | OPNsense kept recreating a bad host route that sent Pi-hole traffic back to the ASUS, a routing loop | No gateway on the DNS entry; stopped DHCP on the WAN from overriding DNS |
| May 25 | The router's DHCP reservation gave OPNsense's LAN address to its **WAN** interface, so two interfaces claimed one IP | Corrected the MAC address in the reservation |

The May 25 fix gave a full stable day, but drops were back by June. The remaining problem was the design: a firewall VM behind a second router, with household traffic to the lab crossing both. More memory, more states and longer timeouts didn't solve it.

In October, OPNsense moved to [dedicated hardware at the edge](z240-edge-cutover.md), which removed the double NAT and that path entirely.

## Finishing the job: the Proxmox host (October 16)

The host went last because everything else depended on it. Its address moved from the bridge to a VLAN sub-interface:

```
vmbr0       no address, still VLAN-aware
vmbr0.10    192.168.10.5/24, gateway 192.168.10.1
```

The new config was written to a separate file, reviewed, moved into place and applied in the background, so a dropped session couldn't interrupt it. The host answered on its new address in about 30 seconds. NFS traffic to Nextcloud and Immich now stays inside VLAN 10 instead of crossing the firewall. A full restart test passed on October 19.

## Proving the isolation

**From the DMZ (May 9)**, run on Cowrie:

| Test | Expected | Result |
|---|---|---|
| Ping its gateway | Works | ✅ |
| Resolve a name through Pi-hole | Works | ✅ |
| Ping 8.8.8.8 | Works | ✅ |
| Ping the Proxmox host | **Fails** | ✅ blocked |
| Ping the Wazuh manager | **Fails** | ✅ blocked |

**Into the DMZ (October 23).** Until then, LAN and Trusted could still open connections *to* the honeypot. New rules blocked both, and pings from the Proxmox host and a laptop then failed as intended.

The Trusted block also cut off Uptime Kuma, which promptly reported Cowrie as down. One narrow rule fixed that: Kuma's address to Cowrie's port, and nothing else.

Cowrie was opened to the internet on October 29, after both directions had been tested.

## Lessons learned

- **Audit rule order before trusting a VLAN.** Both restricted VLANs looked isolated and weren't.
- **Move DNS near the end, with a fallback that's been tested.** Everything depends on it, including the tools used to fix it.
- **Keep recovery credentials outside the thing being moved.**
- **An address lives in more places than the machine.** Firewall rules, NFS exports, proxy upstreams, agents, monitors and DHCP reservations all held old ones.
- **Reboot before calling it done.** The cloud-init problem only appeared on the next restart.
- **Test from the network that has the problem,** with any VPN turned off.
- **Some faults are the design.** Several real bugs were fixed before it was clear the layout itself had to change.
