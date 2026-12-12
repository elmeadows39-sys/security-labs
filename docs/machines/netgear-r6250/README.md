# netgear-r6250 — IoT Wi-Fi Access Point

| | |
|---|---|
| **Role** | Main access point for the isolated IoT network (VLAN 20): `IoT-5` for the TVs, `IoT-2.4` for low-bandwidth devices |
| **Type** | Netgear R6250, in **AP mode** |
| **Firmware** | 1.0.4.48 (the **final** release; the model is end of life) |
| **Network** | IoT VLAN 20, `192.168.20.100` (reserved) · switch port 7 (VLAN 20 access) |
| **Status** | Running · **flagged for replacement** |

## Why it works this way

The R6250's VLAN settings are greyed out in AP mode on stock firmware, so it doesn't do VLANs at all. **The switch does it.** Port 7 is a VLAN 20 access port, so everything this AP sends lands on IoT, and the AP never knows VLANs exist. ([IoT VLAN write-up](../../iot-vlan20-build.md))

That means no double NAT, and OPNsense sees every IoT device individually, which is what makes per-device DHCP reservations and firewall rules possible.

## Settings

- **AP mode:** no DHCP, no NAT, no routing.
- Channels **locked** (2.4 GHz ch 1, 5 GHz ch 153) to stay clear of the household AP.
- Guest networks off. The factory-default admin password, which shows up in thousands of public breach lists, was replaced.
- Its admin page is reachable only from the IoT network.

## Security note

The model is end of life. The final firmware still has publicly reported vulnerabilities, and there will be no fix. The exposure is limited because it sits on the isolated IoT VLAN, where nothing can reach the lab. It's on the replacement list.

## History

| When | Change |
|---|---|
| Spring 2026 | Idle |
| Sep | Temporary edge router for a few days after the ASUS died |
| Oct 4 | Repurposed as the IoT access point |
| Oct 31 | Updated to the final firmware |

## Related

[switch-sg108pe](../switch-sg108pe/) · [sweetspot10](../sweetspot10/) · [iot-devices](../iot-devices/) · [opnsense-01](../opnsense-01/)
