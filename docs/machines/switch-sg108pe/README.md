# switch-sg108pe — Managed Switch

| | |
|---|---|
| **Role** | Carries every network on one box: trunks to the firewall and lab-pve, access ports for the other nodes and the IoT access points |
| **Type** | TP-Link TL-SG108PE (hardware v5), 8-port gigabit, PoE |
| **Firmware** | 1.0.1 (Mar 2026, fixes a stored-XSS bug in the web UI) |
| **Management** | Household LAN (web UI) |
| **Location** | Rack top, on the rack's surge-protected strip |

## Port map

| Port | Device | Mode | VLANs |
|---|---|---|---|
| 1 | [ax1300](../ax1300/) (household Wi-Fi) | Access | 1 |
| 2 | Desktop (Plex server) | Access | 1 |
| 3 | [pve-node3](../pve-node3/) | Access | **10** untagged (PVID 10) |
| 4 | [sweetspot10](../sweetspot10/) (IoT, 2.4 GHz) | Access | **20** untagged (PVID 20) |
| 5 | [lab-pve](../lab-pve/) | **Trunk** | 1 untagged · 10, 20, 30 tagged |
| 6 | [pve-node2](../pve-node2/) | Access | **10** untagged (PVID 10) |
| 7 | [netgear-r6250](../netgear-r6250/) (IoT Wi-Fi) | Access | **20** untagged (PVID 20) |
| 8 | [opnsense-01](../opnsense-01/) LAN | **Trunk** | 1 untagged · 10, 20, 30 tagged |

## How an access port works on this switch

On this model, making a port belong to one VLAN takes **three** settings, not one:

1. **Untagged member** of the VLAN
2. **PVID** set to that VLAN, so untagged frames coming *in* are assigned to it
3. **Removed from VLAN 1**, so household broadcasts (including DHCP) can't leak onto it

Miss the PVID and the device's traffic lands on the wrong network. Miss step 3 and the IoT network sees household DHCP. ([IoT VLAN write-up](../../iot-vlan20-build.md))

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| The whole lab dropped off VLAN 10 | lab-pve's cable came out of port 5 during a move | Port 5 is the only port that works for lab-pve, because it's the trunk |
| `RxBadPkt` counters on the trunk ports | Investigated: 0.06–0.08% over two days, only VLAN-tagged and Realtek loop-detect frames | Harmless; closed |
| VLAN changes vanished | *Add/Modify* saves a VLAN; *Apply* only toggles 802.1Q globally, and the session times out quickly | Click Add/Modify, then verify |
| The SweetSpot couldn't take power from the switch | It uses passive PoE, not 802.3af/at | Uses its own injector |

## Backups

Config exported after every change and kept in Nextcloud.

## Related

[opnsense-01](../opnsense-01/) · [lab-pve](../lab-pve/) · [netgear-r6250](../netgear-r6250/) · [sweetspot10](../sweetspot10/) · [ax1300](../ax1300/)
