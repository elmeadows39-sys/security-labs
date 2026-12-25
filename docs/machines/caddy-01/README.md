# caddy-01 — Reverse Proxy (Wildcard TLS)

| | |
|---|---|
| **Role** | Front door for every lab web UI: one place that terminates HTTPS with a trusted certificate and forwards to the right service |
| **Type** | Proxmox LXC 105 on `lab-pve` |
| **OS** | Debian 12 |
| **Software** | Caddy **2.11.9** with the Cloudflare DNS module |
| **Network** | Trusted — VLAN 10, `192.168.10.20` |
| **Status** | Running |

How the domain and wildcard certificate were set up is in the **[wildcard cert migration guide](../../domain-cert-migration.md)**.

## How it works

```
Browser → Pi-hole (name.meadows-lab.com → 192.168.10.20)
        → Caddy (TLS with the *.meadows-lab.com Let's Encrypt cert)
        → the service's internal address
```

- **Let's Encrypt wildcard certificate via the DNS-01 challenge.** Cloudflare only proves domain ownership. **No ports are open to the internet** for the web UIs, and everything resolves only inside the house or over WireGuard.
- **The Cloudflare API token** is scoped to DNS edits on one zone and lives in a root-only environment file loaded by the systemd unit. It isn't in the Caddyfile.
- **Services with their own self-signed HTTPS** (Proxmox, OPNsense, Wazuh, Portainer, Nextcloud AIO) use `tls_insecure_skip_verify` on the internal hop only.

## Sites served

dash (Homepage) · vault · pihole · pihole2 · kuma · wazuh · proxmox · pbs · opnsense · nextcloud · aio · immich · immichframe · actual · portainer · homeassistant · recipes (Mealie) · obsidian · habitica · jellyfin · weight · steps · calories · news · honeypots (history page)

## Design decisions

- **Custom binary, pinned.** The stock package has no DNS modules, so the binary comes from Caddy's official download builder with the Cloudflare module, and the apt package is held so an upgrade can't overwrite it. One previous binary is kept for rollback.
- **Validate before reload.** `caddy validate` run through `pct` fails falsely (the token is only in the service's environment), so changes are checked with `caddy adapt` and applied with `systemctl reload caddy`. A dated Caddyfile backup comes before every edit.

## Monitoring & protection

| Layer | How |
|---|---|
| **SIEM** | Wazuh agent (syscheck file integrity) |
| **Uptime** | Every site behind it has its own Kuma monitor, so Caddy being down shows up everywhere at once |
| **Backups** | Proxmox Backup Server, in lab-pve's job |
| **Patching** | Unattended security upgrades (Caddy itself held; upgraded by hand) |

## Problems hit (and fixes)

| Problem | Cause | Fix |
|---|---|---|
| An apt upgrade replaced the custom binary (Aug) | Package not held | `apt-mark hold caddy` |
| Disk at 87% | Old Go toolchain, xcaddy and build cache from building locally | Switched to the download builder; removed the toolchain, dropping to 26% |
| OPNsense behind Caddy: `400 Bad Request` | OPNsense rejected HTTP/2 from the proxy | `versions 1.1` + `header_up Host {upstream_hostport}` |
| Nextcloud AIO panel rejected by the browser | AIO's self-signed cert | Served through Caddy at `aio.meadows-lab.com` with `header_up Host {host}` |
| Home Assistant refused proxied requests | HA 2026.8+ ignores the YAML `http:` block | Trusted the proxy in HA's UI instead |

## Related

[pihole-01](../pihole-01/) · [lab-pve](../lab-pve/) · [opnsense-01](../opnsense-01/)
