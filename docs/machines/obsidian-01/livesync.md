# Self-Hosted Sync Server for Obsidian (CouchDB + LiveSync)

*Meadows Lab — December 11, 2026*

## Summary

I built a **self-hosted sync backend for Obsidian** in my 3-node Proxmox cluster: a small LXC container running **CouchDB 3.5** in Docker, published at `https://obsidian.meadows-lab.com` through my existing Caddy reverse proxy, and onboarded like every other lab service (Wazuh agent, Uptime Kuma, Proxmox Backup Server, Portainer, automatic security updates). It replaces Obsidian's paid Sync with the community **Self-hosted LiveSync** plugin. The server side is done; the client side (laptop + phone) is deliberately parked (see "Next").

## Why

- **Obsidian Sync costs money** ($4–5/month); LiveSync + CouchDB is free and open source.
- **My notes stay on my hardware.** LiveSync supports end-to-end encryption, so even CouchDB only stores encrypted chunks.
- **It fits the lab pattern** I already use: one service per container, a `*.meadows-lab.com` name, monitoring and backups from day one.

## Layout

| Item | Setting |
|---|---|
| Container | `obsidian-01`, CT 118 on `pve-node3` (Dell Inspiron 3668, 16 GB) |
| OS | Debian 13 (Proxmox `debian-13-standard_13.6-1` template), unprivileged |
| Features | `nesting=1, keyctl=1` (needed for Docker in an LXC) |
| Resources | 1 vCPU / 1 GB RAM / 512 MB swap / 8 GB disk |
| Address | `192.168.10.118/24` on the Trusted VLAN (IP = container ID, my convention) |
| App | `couchdb:3.5` (pinned major/minor so a restart can't jump versions) |
| Public name | `https://obsidian.meadows-lab.com` (Pi-hole local DNS → Caddy → `192.168.10.118:5984`) |

It only resolves inside my network, so phones sync at home or over WireGuard.

## Build

**1. Container**

```bash
pct create 118 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst \
  --hostname obsidian-01 --cores 1 --memory 1024 --swap 512 --rootfs local-lvm:8 \
  --net0 name=eth0,bridge=vmbr0,ip=192.168.10.118/24,gw=192.168.10.1 \
  --nameserver "192.168.10.110 192.168.10.111" \
  --unprivileged 1 --features nesting=1,keyctl=1 --onboot 1 --password
pct start 118
pct exec 118 -- bash -c "apt update && apt install -y docker.io docker-compose curl"
```

**2. CouchDB config for LiveSync** — `/opt/couchdb/local.ini`, mounted into `local.d` so it layers on top of the image's defaults:

```ini
[couchdb]
single_node=true
max_document_size = 50000000

[chttpd]
require_valid_user = true
max_http_request_size = 4294967296
enable_cors = true

[chttpd_auth]
require_valid_user = true
authentication_redirect = /_utils/session.html

[httpd]
WWW-Authenticate = Basic realm="couchdb"
enable_cors = true

[cors]
origins = app://obsidian.md,capacitor://localhost,http://localhost
credentials = true
headers = accept, authorization, content-type, origin, referer
methods = GET, PUT, POST, HEAD, DELETE
max_age = 3600
```

What these do: `single_node` skips cluster setup; the size limits let large notes and attachments through; `require_valid_user` means **nothing is readable without a login**; the CORS block allows only the Obsidian desktop (`app://obsidian.md`) and mobile (`capacitor://localhost`) apps.

**3. Secret and compose file**

```bash
echo "COUCHDB_USER=admin" > .env
echo "COUCHDB_PASSWORD=$(head -c 24 /dev/urandom | base64 | tr -d '/+=')" >> .env
chmod 600 .env
```

The password is generated on the box and never printed into chat or logs; it went straight into Vaultwarden.

```yaml
services:
  couchdb:
    image: couchdb:3.5
    container_name: couchdb
    restart: always
    ports:
      - "5984:5984"
    env_file: .env
    volumes:
      - ./data:/opt/couchdb/data
      - ./local.ini:/opt/couchdb/etc/local.d/local.ini
```

`data/` and `local.ini` are owned by **uid 5984**, the user CouchDB runs as inside the image.

**4. Verification**

| Test | Result |
|---|---|
| `GET /_up` with the admin login | `{"status":"ok"}` |
| `GET /_all_dbs` with **no** login | **401** (locked down) |
| CORS origins read back from `/_node/_local/_config` | the three Obsidian origins |
| `https://obsidian.meadows-lab.com/_all_dbs` through Caddy | **401** (name, TLS and proxy all work) |

**5. Publishing** — one Pi-hole record (`obsidian.meadows-lab.com → 192.168.10.20`) and one Caddy block (`reverse_proxy 192.168.10.118:5984`). Caddy fetched a Let's Encrypt certificate on reload.

**6. Onboarding (same as every lab service)**

- **Wazuh agent 4.14.11**, version-held, with a systemd retry drop-in → connected.
- **Uptime Kuma** HTTP(s) check on `/_up`, with **401 added to the accepted status codes** (CouchDB answers 401 without a login, which still means "up").
- **Proxmox Backup Server:** added to pve-node3's backup job.
- **Portainer** agent → environment "Obsidian".
- **Unattended security upgrades** on.

## What went wrong

- **Wrong node.** `pct create` ran on `pve-node2` (the terminal tab was on the wrong host). Fixed with `pct migrate 118 pve-node3 --restart`. Because the disk is on local LVM-thin, migration copies the whole 8 GB volume, and node2 only has a **100 Mb** NIC: about 15 minutes. Lesson: read the hostname in the prompt before creating anything.
- **Portainer form.** The first attempt used the **Edge Agent** form ("Portainer API server URL") and failed. A plain agent on port 9001 needs the **Agent** card, whose field is "Environment address".
- **Pasting a long block over a remote console** scrambled the echoed text on screen, but the files were written correctly. Check with `ls -la` and a test, not by eye.

## Lessons

- **Lock it down first, then expose it.** `require_valid_user` + a 401 test before the Caddy name existed.
- **Pin images** (`couchdb:3.5`, not `latest`) for services that hold data.
- **Generate secrets on the server** and send them straight to the password manager.
- **Monitoring should match the service's behavior:** a 401 is a healthy CouchDB.

## Next

- **Update (Dec 12):** Obsidian is now on the laptop with a local vault, but it isn't connected to this server yet.
- **Client side, parked on purpose:** when this was written, Obsidian wasn't installed on my laptop. The plan was to set it up when the vault folder could also be connected to the Claude desktop app, so the same notes serve me and my AI assistant.
- Then: install the **Self-hosted LiveSync** plugin, point it at `https://obsidian.meadows-lab.com`, set an **end-to-end encryption passphrase** (password manager), and move the phone over with the plugin's Setup URI.
- Back up the vault before the first sync, and never let a second sync tool (iCloud, OneDrive) touch the same folder.
