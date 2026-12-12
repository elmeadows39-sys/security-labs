# sweetspot10 — Outdoor-Rated IoT Access Point (MikroTik)

| | |
|---|---|
| **Role** | A second 2.4 GHz access point for the IoT network, aimed at extending coverage toward the porch camera |
| **Type** | Omni-WiFi "SweetSpot" housing (weatherproof) with a **MikroTik RBGrooveA-52HPn** inside |
| **OS** | RouterOS **6.49.23** + RouterBOARD firmware 6.49.23 |
| **Network** | IoT VLAN 20, `192.168.20.101` (reserved) · switch port 4 (VLAN 20 access) |
| **Status** | Running since Oct 24, 2026 |

## How it was brought back

This was a forgotten "signal booster" from years ago. Opening it up turned up a full MikroTik access point:

| Step | Detail |
|---|---|
| **Power** | Passive PoE (8–30 V) through its own injector. The switch's 802.3af/at PoE can't power it |
| **Factory state** | RouterOS **6.34.3 from 2016**, bootloader 3.33, clock stuck at 1970, vendor IP `192.168.96.8/8` |
| **Backup first** | Original config exported (`.rsc`) and a full backup downloaded before any change |
| **Upgrade** | RouterOS → 6.49.23, then the RouterBOARD firmware to match |
| **Clean-up** | Vendor IP removed; DHCP client on the bridge; wireless country set; SNTP to Cloudflare; renamed |

## Settings

- **AP bridge mode:** Ethernet and Wi-Fi bridged, DHCP client, **no DHCP server, no NAT.** The switch port puts it on VLAN 20.
- SSID `IoT-2.4`, the same name and password as the Netgear's 2.4 GHz network, so devices can roam between the two.
- Channel 6 at 20 MHz, staying clear of the Netgear (ch 1) and the household AP (ch 11).
- Its own admin password; WebFig at `sweetspot.meadows-lab.com`, a Pi-hole record that points straight at the device (plain HTTP).

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| No power from the switch | Passive PoE, not 802.3af/at | Its own injector |
| Clock at 1970 | No time source configured | SNTP client to Cloudflare |
| **The porch camera still can't connect** | The phone sees −80 dBm on the porch, but the camera's radio is much weaker and can't get out of the light-fixture housing | Still open; next options are moving the AP or replacing the camera |

## Related

[netgear-r6250](../netgear-r6250/) · [switch-sg108pe](../switch-sg108pe/) · [iot-devices](../iot-devices/)
