# supercomputer — Desktop & Media Server

| | |
|---|---|
| **Role** | Main desktop. It also runs the house's **Plex** media server and **ErsatzTV** (24/7 "TV channels" built from the library) |
| **Type** | Physical: Ryzen 7 2700X, 16 GB RAM, GTX 1070 Ti, 1 TB SSD + **two 10 TB HDDs** (media + mirror) |
| **OS** | Windows 11 (stays Windows; it isn't a Proxmox node) |
| **Network** | Household LAN, `192.168.1.170` (DHCP reservation) · switch port 2 |
| **Location** | Bottom shelf of the rack |
| **Remote access** | RustDesk by direct IP, allowed only from the LAN and the WireGuard subnet |

## What it serves

| Service | Port | Who uses it |
|---|---|---|
| **Plex Media Server** | 32400 | Both TVs on the IoT VLAN, plus friends via Plex Relay |
| **ErsatzTV** | 8409 | Feeds Plex's **Live TV & DVR** as a virtual HDHomeRun tuner, with NVENC hardware transcoding and themed shuffle channels |

## How the IoT TVs reach it

This is the one place the isolated IoT network is allowed to touch a private address ([iot-devices](../iot-devices/), [opnsense-01](../opnsense-01/)):

- An **`IoT_TVs` alias** (the two TVs' reserved addresses) may reach **only this host, only port 32400**.
- A **reject rule** stops the TVs from trying the house's own public IP. Without it, Plex menus took 30+ seconds while that path timed out.
- Plex's **LAN Networks** list includes the household, Trusted and IoT subnets, so the TVs stream as **Local** (direct play) instead of Remote.
- Windows Firewall allows ErsatzTV on the **Private** profile only, from the household and Trusted networks.

## Lab roles it has played

- **Wired test client for the firewall cutover.** It was the PC on the private cable during the Z240 prep, and the test machine on cutover day ([cutover](../../z240-edge-cutover.md)).
- **Setup station** for the SweetSpot (Winbox) and for switch and AP firmware uploads.
- **Local AI.** Since Jan 1, 2027 it runs a small assistant on the 8 GB GPU, the only one in the house (Ollama with qwen3:8b, Open WebUI). Its voice (Kokoro) runs on the processor, because both together filled the card. It answers from a copy of the lab notes and has no access to the lab itself.

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| TVs buffered constantly | Plex treated them as **Remote** (LAN Networks empty) and burned in subtitles | LAN Networks set; the TVs play Local |
| Plex menus took 30+ seconds on the TVs | The TVs tried the public address first | Reject rule on IoT + a custom server access URL |
| Laptop couldn't reach ErsatzTV | No Windows Firewall rule for port 8409 (the network profile was already Private) | Added an inbound rule, scoped to local networks |
| ErsatzTV still unreachable from the laptop over WireGuard | The rule doesn't include the VPN's subnet | Known fix, not applied yet: add `10.9.0.0/24` to the rule |
| Plex web playback in the browser fails | Still open (not DNS-rebind; Unbound ruled out) | — |

## Related

[iot-devices](../iot-devices/) · [opnsense-01](../opnsense-01/) · [switch-sg108pe](../switch-sg108pe/)
