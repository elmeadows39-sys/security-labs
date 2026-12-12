# jellyfin-02 — Media Server (Powered Off)

| | |
|---|---|
| **Role** | Open-source media server, an alternative to Plex |
| **Type** | Proxmox VM 107 on `lab-pve` |
| **OS** | Ubuntu 22.04 LTS |
| **Software** | Jellyfin 10.11 (native apt install) |
| **Network** | Trusted — VLAN 10, `192.168.10.60` · `https://jellyfin.meadows-lab.com` |
| **Status** | **Off, on purpose** (start on boot disabled) |

## Why it's off

lab-pve's 32 GB of RAM was overcommitted in the fall, and unattended upgrades were hanging from memory starvation. Jellyfin was the easiest thing to switch off, since Plex on the desktop already serves the TVs. It was shut down Sep 25.

The VM is kept intact. Its Kuma monitor shows red and its Wazuh agent shows "disconnected," both expected while it's off. It's still in the backup job.

## Before it comes back

- Start it, update the OS, hold and update the Wazuh agent, and add the retry drop-in.
- Install the QEMU guest agent, so the daily reboot check covers it.
- Point its media share at the right address and rebuild the libraries (TV, Movies, Exercise, Kids).
- Consider moving it to Docker or to another node, since lab-pve is still the tightest node.

## Related

[lab-pve](../lab-pve/) · [caddy-01](../caddy-01/)
