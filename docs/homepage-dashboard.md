# One Dashboard, Many Small Keys

*Meadows Lab — December 26, 2026*

## Summary

My lab dashboard shows the firewall, the hypervisors, DNS, security alerts, backups and the calendar on one page. To do that, it has to log in to all of them. That makes it a tempting target: **one config file with a key to everything.**

So I gave each panel its own account and limited it to the least access the service allows. If the dashboard is ever compromised, most of those keys can only look.

Writing this page also made me go back and check my own work. I found an admin key that didn't need to be one, a dashboard with no login, and secrets in a file any account could read. **All three are fixed**, and the fixes are below.

The dashboard is [Homepage](https://gethomepage.dev), running as a Docker container on [actual-01](machines/actual-01/README.md). It's only served inside the lab, over HTTPS through [Caddy](machines/caddy-01/README.md).

## What each panel can do

| Panel | How it connects | What that key allows |
|---|---|---|
| Uptime Kuma | A status page | No login at all |
| Wazuh | Its own user and role | Read the alert indexes, nothing else |
| Proxmox | Its own user and API token | `PVEAuditor`: view, change nothing |
| OPNsense | Its own API user | Two privileges: system activity and traffic |
| Calendar | Nextcloud share link | Read one calendar |
| Pi-hole | App password | **Not read-only** |
| Home Assistant | Token from its own non-admin user | Read states and use basic controls, no admin rights |

## Proxmox: a token that can only look

1. Create a user just for the dashboard: `homepage@pve`.
2. Give it the built-in **PVEAuditor** role on `/`.
3. Create an API token for it with **privilege separation** on.
4. Give the token the same role.

Step 4 is easy to miss. With privilege separation on, a token starts with no access, even if its user has some. It needs its own permission.

The same token covers every Proxmox card: node status, swap, the last backup and storage space.

## OPNsense: two privileges

The firewall is the last place I'd want a powerful key lying around. The dashboard's user has a scrambled password, so nobody logs in with it, and only two privileges:

- Diagnostics: System Activity
- Reporting: Traffic

It can draw a graph. It can't touch a rule.

## Wazuh: the hard one

Homepage has no built-in Wazuh panel, and the obvious ways in had problems:

| Option | Problem |
|---|---|
| Ask the indexer directly (port 9200) | It only listens on its own machine, and I wanted to keep it that way |
| The Wazuh server API (port 55000) | Its login tokens expire quickly, which doesn't suit a dashboard |
| **The Wazuh dashboard's console proxy (443)** | **Works, with nothing new opened** |

I created an internal user with a role that can only read `wazuh-alerts-*`. The panel then asks one question: how many alerts of level 10 or higher in the last 24 hours?

```yaml
widget:
  type: customapi
  url: https://<wazuh>/api/console/proxy?path=wazuh-alerts-%2A%2F_count&method=POST
  method: POST
  username: homepage
  password: <secret>
  headers:
    osd-xsrf: "true"
    Content-Type: application/json
  requestBody:
    query:
      bool:
        filter:
          - range: { rule.level: { gte: 10 } }
          - range: { timestamp: { gte: now-24h } }
  mappings:
    - field: count
      label: Alerts 24h
      format: number
```

To test it end to end, I sent 20 fake SSH login failures from one of my own machines. Discord pinged and the panel went from 0 to 1.

## Home Assistant: from my own key to a limited one

The first version of this panel used a token made from my own login, so the dashboard was holding an admin key just to show the thermostat. Writing this page is what made me fix it:

1. Created a separate `homepage` user: not an administrator, local access only.
2. Made a new token while logged in as that user.
3. Changed three lines of the panel from `template` to plain `state` lookups, so it doesn't rely on an admin-only feature.
4. Checked that the panel worked, then deleted the old admin token.

Home Assistant has no official view-only user, so this key could still change the thermostat. It can't touch settings, users or add-ons.

## Limits on the container

- **No Docker socket.** Homepage can show container status if you give it the socket, but that is close to giving it root on the host. Mine doesn't have it.
- **Only known names.** `HOMEPAGE_ALLOWED_HOSTS` lists the addresses it will answer to.
- **A login.** Homepage added one in version 2.0. Without it, anyone on a network that could reach the page saw everything on it. Now a visitor who isn't signed in is sent to the login page and gets no data.

```
HOMEPAGE_AUTH_ENABLED=true
HOMEPAGE_AUTH_SECRET=<at least 32 random characters>
HOMEPAGE_AUTH_PASSWORD=<password>
HOMEPAGE_EXTERNAL_URL=https://<dashboard address>
```

## Getting the secrets out of the config

The keys used to sit in `services.yaml`, which any account on that machine could read. So could about 20 old backup copies of it.

Homepage can fill in secrets from environment variables that start with `HOMEPAGE_VAR_`, so the config now holds only placeholders:

```yaml
password: "{{HOMEPAGE_VAR_SECRET_3}}"
```

The real values are in one file that only root can read, passed to the container with `--env-file`. The old backups are in a root-only folder.

I made the change with a script that saved a backup, checked that the placeholders turned back into the original file, started the new container and tested it. If the test had failed, it would have put the old setup back by itself.

## The time I leaked my own key

In December I searched the config to see where the Proxmox token was used, and hid the secrets in the output. My filter covered lines with `password:` and `key:`. It didn't cover the `Authorization:` header lines, so **the token printed on my screen.**

I replaced it right away:

1. Regenerated the token in Proxmox, which killed the old one.
2. Saved the new one in Vaultwarden.
3. Swapped it into the config without showing it, using a hidden prompt.
4. Counted both: old token 0 places, new token 6 places.

Because it was a view-only token used by one app, the fix took minutes and nothing else broke. That's the case for small keys.

## What's still weak

- **Root can still read the secrets.** The dashboard needs them to work, so they have to be somewhere. This narrows who can see them.
- **Two keys can do more than look.** Pi-hole's app password can still edit block lists, and Home Assistant's can use basic controls. Neither service offers a true view-only key.

## What I learned

- **Write it down and you'll see the holes.** I started this page to describe a finished setup, and it turned into a to-do list.
- **One key per app.** When one leaks, you replace one.
- **"Read-only" depends on the service.** Some offer a real view-only role and some don't. Check each one.
- **Don't open a port to make a dashboard work.** There was already a safe way in to Wazuh.
- **When hiding secrets, list what may be shown.** Trying to list everything to hide is how I missed one.

Related: [actual-01](machines/actual-01/README.md) · [caddy-01](machines/caddy-01/README.md) · [wazuh-04](machines/wazuh-04/) · [opnsense-01](machines/opnsense-01/README.md)
