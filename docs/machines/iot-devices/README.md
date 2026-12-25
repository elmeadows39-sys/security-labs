# iot-devices — Smart TVs, Thermostat & Camera

Everything on the IoT network (**VLAN 20, `192.168.20.0/24`**): devices with closed firmware, rare updates and chatty vendor clouds. They get the internet and DNS, and nothing else.

How the network was built is in the **[IoT VLAN 20 write-up](../../iot-vlan20-build.md)**. This page is the current list.

## Devices

| Device | Address | Wi-Fi | Notes |
|---|---|---|---|
| **Living room TV** (Roku) | `.102` (reserved) | IoT-5 | In the `IoT_TVs` alias, allowed to reach Plex |
| **Bedroom TV** (Roku) | `.103` (reserved) | IoT-5 | In the `IoT_TVs` alias |
| **Sensi Lite thermostat** | `.104` (reserved) | IoT-2.4 | Controlled from [Home Assistant](../homeassistant-01/) through the vendor cloud (it has no local API or HomeKit) |
| **InstaVision bulb camera** (porch) | `.105` (reserved) | IoT-2.4 | **Effectively offline on the porch**; signal too weak (see below) |
| [netgear-r6250](../netgear-r6250/) | `.100` | — | IoT access point (5 GHz + 2.4 GHz) |
| [sweetspot10](../sweetspot10/) | `.101` | — | Second IoT access point (2.4 GHz) |

Every device has a **DHCP reservation**, which is what makes the per-device firewall rules possible.

## What IoT is allowed to do

| # | Rule | Why |
|---|---|---|
| 1 | DNS → **pihole-01 and pihole-02 only** (port 53) | Filtering, and it stops devices from using hard-coded resolvers inside the lab |
| 2 | **`IoT_TVs` → Plex server** (one port, one host) | The only path from IoT to anything private |
| 3 | **Reject** TVs → the house's own public IP for Plex | Makes Plex pick the local path at once instead of timing out |
| 4 | **Block** IoT → every private network | No lab, no DMZ, no household |
| 5 | Pass → internet | |

An **mDNS repeater** between Trusted and IoT lets phones find the TVs for casting without opening any other path.

## What the Pi-hole sees

Both TVs use the Pi-holes. In one day the living room TV made about 2,700 lookups, including Roku's telemetry endpoint, which is blocked. Some Roku models are known to fall back to hard-coded DNS; a check of the firewall's state table on Dec 13 found nothing going to 8.8.8.8 or 8.8.4.4 from either TV.

## Open issues

- **Porch camera coverage.** The camera's radio can't get out of the light-fixture housing, even with the SweetSpot. Next: move an AP, or replace the camera.
- **One more TV** on the household network is still to be moved onto IoT (its owner's call).
- **netgear-r6250 is end of life**; replace it with a current AP.
- **Packet capture on VLAN 20** to see what each device actually talks to.

## Related

[opnsense-01](../opnsense-01/) · [switch-sg108pe](../switch-sg108pe/) · [pihole-01](../pihole-01/) · [homeassistant-01](../homeassistant-01/)
