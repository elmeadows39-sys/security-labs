# ax1300 — Household Wi-Fi Access Point

| | |
|---|---|
| **Role** | Wi-Fi for the household network (phones, laptops) |
| **Type** | TP-Link Archer AX1300 (Wi-Fi 6), in **access-point mode** |
| **Firmware** | 1.5.1 (current) |
| **Network** | Household LAN, `192.168.1.2` (DHCP reservation) · switch port 1 |
| **Status** | AP since Oct 10, 2026 |

## Design decisions

- **AP mode, no routing.** No DHCP, no NAT. It bridges Wi-Fi onto the LAN, so OPNsense handles addressing, DNS and firewalling for every client.
- **Fixed channels** (2.4 GHz ch 11 at 20 MHz, 5 GHz ch 36). On Auto it had drifted onto channels overlapping the IoT access point.
- **Default admin password replaced**; config backed up after the switch to AP mode.

## History

| When | Change |
|---|---|
| Sep 25 | Bought (~$32) as an emergency **edge router** when the old ASUS died ([write-up](../../z240-cutover-and-edge-router-failure.md)) |
| Sep 25 – Oct 10 | Edge router; it exposed OPNsense's dual-homed routing bug ([write-up](../../router-replacement-opnsense-routing.md)) |
| Oct 10 | Switched to AP mode **last**, after every cutover checkpoint passed ([cutover](../../z240-edge-cutover.md)) |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| In AP mode its admin page vanished | AP mode stops serving DHCP, so its own address changed | Plugged straight back into the switch during the reboot; DHCP reservation for a known address |
| Wi-Fi slowdowns | Auto channels overlapped the IoT AP | Channels fixed |

## Related

[switch-sg108pe](../switch-sg108pe/) · [opnsense-01](../opnsense-01/) · [netgear-r6250](../netgear-r6250/)
