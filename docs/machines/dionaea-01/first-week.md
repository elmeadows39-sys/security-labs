# Dionaea's First Week on the Internet

**Date:** December 13–18, 2026
**Result:** ✅ Live: a malware-capture honeypot on six WAN ports, 66 WannaCry samples caught in the first five days, one outage handled and automated away
**Builds on:** [dionaea-01](README.md) (the build) and [Cowrie Goes Live](../cowrie-01/goes-live.md) (the first honeypot)

## Overview

[Cowrie](../cowrie-01/) catches attackers who log in over SSH and type commands. Dionaea covers different traffic: worms and scanners that attack Windows file sharing, databases, FTP, Telnet and web servers, and try to push a malware file onto the target. On December 13 I forwarded six ports to it and watched what came in.

The first malware sample arrived **14 minutes** after go-live. For the rest of the week the internet kept delivering the same thing, WannaCry, re-packed so that every copy had a new hash. Most of the work was not about the malware. It was about running a honeypot that never stops getting traffic: keeping logs from filling the disk, getting exactly one alert per capture, making sure VirusTotal lookups weren't silently dropped, and recovering when the honeypot froze.

## Topology

```mermaid
flowchart LR
    NET[Internet worms & scanners] -->|TCP 21 23 80 445 1433 3306| Z[OPNsense<br/>WAN]
    Z -->|Destination NAT<br/>alias Dionaea_ports| D[dionaea-01<br/>VM 116<br/>DMZ VLAN 30]
    D -->|captured files<br/>realtime FIM| A[Wazuh agent]
    A --> W[Wazuh manager<br/>VLAN 10]
    W -->|hash lookup only| VT[VirusTotal]
    W -->|level ≥ 10| DC[Discord]
    D -. blocked .-x LAN[House LAN / Trusted / IoT]
```

## Guardrails before exposure

A honeypot that attracts worms can fill its own disk in a day. Everything below was in place before any port opened:

| Guardrail | Why |
|---|---|
| **logrotate** on the text and JSON logs (daily, 7 kept, 200 MB cap) | Logs grow with every connection |
| **Daily cleanup** of captured files and stream recordings older than 14 days | Captures pile up forever otherwise |
| **SQLite logger off** | It grows without limit, and the JSON log already feeds Wazuh |
| **Disk alert** (rule 100111, ≥ 90%) | A last warning before the VM stops working |
| **Capture alert** (realtime file monitoring + VirusTotal) | See "One alert per capture" below |
| **Kill switch** | Untick one NAT rule, or stop VM 116 |

Containment is the same as Cowrie's: the DMZ can't reach any private network, the house and lab networks can't reach the DMZ, and there is no management path into the VM except the Proxmox guest agent (SSH is off).

## Going live

One OPNsense port alias, `Dionaea_ports` (21, 23, 80, 445, 1433, 3306), used on both sides of one Destination NAT rule, so each port maps 1:1 to `192.168.30.11`. Logged, with an associated pass rule.

- **Within a minute:** connections on MySQL (3306) and SMB (445).
- **After 14 minutes:** the first capture, a **WannaCry DLL** (5,267,459 bytes, flagged by 65 of 70 engines), delivered through the EternalBlue SMB exploit (CVE-2017-0144). WannaCry has been loose since 2017, and unpatched Windows machines are still spreading it.

## What came in

Counts per UTC day, from the dashboard's honeypot history table:

| Day | Connections | Source IPs | Captures | Disk |
|---|---|---|---|---|
| Dec 13 (from 16:43 local) | 108 | 36 | 3 | — |
| Dec 14 | 3,570 | 315 | 21 | — |
| Dec 15 | 8,574 | 343 | 19 | — |
| Dec 16 | 2,690 | 354 | 9 | 23% |
| Dec 17 | 4,310 | 335 | 14 | 25% |

- **Every capture was the same WannaCry DLL**, always 5,267,459 bytes, always a different SHA-256, flagged by 64–68 engines. The worm changes a few bytes in each copy it sends, so a hash list can't recognize the next one. That's why Dionaea's captures are checked on VirusTotal one by one instead of going through the known-hash list Cowrie uses.
- **Telnet (23) got the most connections**, mostly Mirai-style botnets trying default passwords on what they hope is a router or camera. None of them delivered a file. Every capture came over SMB.
- **Disk use grows about 2% a day** and should level off once the 14-day cleanup starts deleting the oldest captures, well under the 90% alert.

## Problems hit

### Logs: 450 MB a day

The stock config logs everything (`default.levels=all`). After about 12 hours of real traffic the text log was 469 MB. Logging went down to `warning,error`, which made the problem go away and, as it turned out, made the outage below harder to diagnose.

### One alert per capture

Dionaea's JSON log records connections but **never records an SMB capture**, so there was no event for a "malware received" rule to match. Instead, Wazuh watches the folder where captured files land (realtime file-integrity monitoring), hashes each new file and looks the hash up on VirusTotal. A detection raises rule 87105 (level 12) and goes to Discord.

The first capture produced **three** Discord alerts: the file arrives as `smb-XXXX.tmp`, is written to, then renamed. Ignoring `.tmp$` in the agent's file monitoring brought it down to one alert per capture.

### Missing VirusTotal results

On Dec 14 there were about 20 captures but only 14 VirusTotal detections. On Dec 18 the alert log showed why: the free VirusTotal API allows 4 lookups a minute, and Wazuh was sending **every file change on all 20 agents** to it. In one day, 106 lookups were refused and 47 went through, most of them on ordinary system files. Limiting the integration to dionaea-01 (`<event_location>dionaea-01</event_location>`) fixed it: no refused lookups for the rest of the day.

### Fingerprinted by nmap

A scan from outside (a phone hotspot) showed only the expected ports open, but nmap's service detection **named 445 and 1433 "Dionaea honeypot"**. The stock banners are known fingerprints. Worms like WannaCry don't check, but a person would. Changing them is on the list.

### The honeypot froze (Dec 17)

At 19:23 Uptime Kuma reported dionaea-01 down: its check of port 445 failed. The VM and the Dionaea process were both still running. `ss -ltn` showed the cause:

```
LISTEN 21  20  192.168.30.11:445   ...  dionaea
LISTEN 21  20  192.168.30.11:1433  ...  dionaea
```

21 finished connections were waiting for a program that had stopped accepting them, in a queue with room for 20. Dionaea's event loop had frozen around 19:07, and the kernel was dropping every new connection, Kuma's included. `docker restart dionaea` cleared it. The cause couldn't be pinned down, because logging had been turned down. The most likely culprit is Dionaea's SMB code under constant WannaCry traffic.

Bigger honeypot platforms handle this kind of failure by restarting automatically (T-Pot ships *Autoheal*). dionaea-01 now does the narrow version: a cron job checks the port-445 queue every 5 minutes and restarts the container if it's full. A check the next morning showed every queue at 0 and no restarts yet. The full details are on the [machine page](README.md#incident-smb-listener-hang-dec-17-2026).

## Lessons

1. **Plan for volume before exposure.** Log rotation, cleanup and a disk alert were in place before the first packet, and the disk never got close to full.
2. **"Running" isn't "working."** The process was up the whole time. The accept queue showed the real state.
3. **Check what the logs leave out.** Dionaea's JSON never mentioned an SMB capture, so the capture alert had to come from the file system instead.
4. **Count what gets dropped.** A shared free API quietly refused two of every three lookups until the counts were compared.
5. **Quiet logs cost evidence.** Turning logging down saved disk and lost the clue to the freeze. If it happens again, SMB logging goes up for a while.

## Next

- Review the watchdog's restarts after a few weeks. (**Update:** it restarted the honeypot on its own for the first time on Dec 21.) (**Solved Jan 1, 2027:** it wasn't the SMB code. [The Two-Byte Lie](freeze.md) has the cause and the one-line fix.)
- ~~Change the banners nmap recognizes, one at a time~~ Done Dec 19–21 for SMB and HTTP. MSSQL's version is hard-coded in Dionaea, so nmap can still name port 1433.
- Watch for anything that isn't WannaCry.
