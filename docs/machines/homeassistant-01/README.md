# homeassistant-01 — Home Assistant

| | |
|---|---|
| **Role** | Smart-home hub. Today it covers the thermostat and both TVs; it's the base for future automations |
| **Type** | Proxmox VM 115 on `pve-node3` |
| **OS** | Home Assistant OS 19 (UEFI, q35) |
| **Resources** | 2 vCPU · 4 GB RAM · 32 GB disk |
| **Network** | Trusted — VLAN 10, `192.168.10.115` (DHCP reservation) · `https://homeassistant.meadows-lab.com` |
| **Status** | Running since Dec 5, 2026 |

## Integrations

| Device | How | Notes |
|---|---|---|
| **Sensi Lite thermostat** (on the IoT VLAN) | Community "Sensi" integration (cloud, refresh token) | The Sensi Lite has no HomeKit or local API, so a cloud integration is the only route |
| **Both Roku TVs** (on the IoT VLAN) | Built-in Roku integration (local) | Each TV needs *Control by mobile apps → Network access* set to **Permissive** |

The Homepage dashboard has a **Home** tab with a thermostat card (current, target, mode, running), read with a token from a separate non-admin `homepage` user (since Dec 26; [why](../../homepage-dashboard.md)).

## Design decisions

- **HAOS in a VM**, not a container. It's the supported way to run it, with add-ons and OS updates handled by HA itself.
- **Behind Caddy.** The proxy is trusted in HA's UI (Settings → System → Network → Reverse proxy), not in YAML.
- **Analytics off.** Local admin account; credentials in Vaultwarden.
- **No Wazuh agent.** HAOS doesn't support one, so coverage is Kuma plus backups.

## Monitoring & protection

| Layer | How |
|---|---|
| **Uptime** | Uptime Kuma HTTP check |
| **Backups** | Proxmox Backup Server, in pve-node3's job (the whole VM, so HA's own backups aren't needed) |
| **Patching** | HA OS and Core updates from HA's own UI |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| Couldn't find the UI on port 8123 | New HAOS releases listen on **port 80** | Use port 80 |
| Reverse proxy settings in `configuration.yaml` ignored | HA 2026.8+ ignores the YAML `http:` block | Set the trusted proxy in the UI; removed the YAML |
| Roku integration: "Failed to connect", though the TV answered on port 8060 | The TV's network access setting was on Default | Set it to Permissive on the TV |
| No local control of the thermostat | Sensi Lite has no HomeKit or local API | Cloud integration |

## Still open

- Move its disk to an SSD when pve-node3 gets one.

## Related

[pve-node3](../pve-node3/) · [actual-01](../actual-01/) (Homepage) · [caddy-01](../caddy-01/)
