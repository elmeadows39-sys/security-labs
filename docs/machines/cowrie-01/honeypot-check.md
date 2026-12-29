# "REAL or FAKE?": An Attacker Tests My Honeypot

*Meadows Lab — December 26, 2026*

## Summary

While labeling two leftover files on my known-malware list, I traced one of them back to an attacker who had **tested whether my server was real**. Cowrie passed two of the three tests and failed the third.

- **One IP address, 13 sessions** on December 14 and 15, 2026.
- **The goal was mining Monero** with XMRig, set to restart on every reboot.
- **Four automated runs about nine hours apart**, with what looks like a person troubleshooting in between.
- **They kept coming back after the failed test**, for two more full runs.

Nothing was ever mined or infected. Cowrie only pretends to run what it's given, and it sits in an isolated DMZ ([how it's contained](goes-live.md#containment-before-exposure)).

## It started with an unlabeled file

The file was a 5 MB Linux program written in Go, downloaded under the name `v1a`:

```
95e6acafc68c2310597bb72e685cd1645a7ce25876fabafd5d0a09a360aaed4e
```

Antivirus engines gave it a generic name, and a web search found nothing. My own logs did better. The attacker's script downloads `v1a` and saves it as `/tmp/p2s_deface`, a name I had already seen on files from early December. So it was a known tool under a new name. I haven't worked out what it does.

The same server also handed out:

| File | What it is |
|---|---|
| `sys_update.sh` | Script that downloads the miner, runs it and adds it to the startup jobs |
| `installer` | The miner's installer, flagged as a miner by antivirus engines |
| `install` | A PowerShell downloader for Windows |

The Windows file isn't a mistake. Some of the commands check whether the machine is Linux or Windows and have a version for each.

## The three tests

| Test | How it works | Cowrie's answer | Result |
|---|---|---|---|
| Are the processes real? | List the running programs, then check that each one has a folder in `/proc` | `REAL` | Passed |
| Can I write here? | Save a small file in `/root` | `WROTE` | Passed |
| Does it last? | Disconnect, reconnect and look for that file | `RESET` | **Failed** |

The first test, tidied up:

```sh
if [ -d /proc/1 ]; then
  m=0
  for p in $(ps aux | awk 'NR>1{print $2}' | head -20); do
    [ -d /proc/$p ] || m=$((m+1))
  done
  [ $m -eq 0 ] && echo REAL || echo FAKE_PS
else
  echo FAKE_PROC
fi
```

One caution about that pass: if the process list came back empty, there would be nothing to compare and the answer would still be `REAL`. I haven't checked which happened.

The third test catches Cowrie because of how it's built. Every connection gets a fresh copy of the fake system, so anything saved in one session is gone in the next. On a real server, the file would still be there.

## A bot, and probably a person

The four full runs started at 09:27 and 18:43 on December 14, then 03:55 and 13:21 on December 15 (UTC). That's about every nine hours, which looks like a timer.

The time after the second run looks different:

| Time (UTC, Dec 14) | Event |
|---|---|
| 18:43 | Automated run. The installer is never downloaded |
| 19:05 | Process test: `REAL` |
| 19:17 | A new version of the install command |
| 19:25 | Another version. This time the installer downloads |
| 19:36 | Another version, now relaunching the miner every 5 minutes |
| 19:42 | Tries to hold the connection open for 25 minutes |
| 20:02 | Saves a test file, reconnects two seconds later: `RESET` |

The gaps are uneven and each step tries a new idea. That looks like someone working out why the miner wouldn't start. It's my reading of the timing, not proof.

## Did the failed test scare them off?

Not right away. Two more full runs followed on December 15. At 17:43 and 17:44 UTC the attacker logged in twice, ran only `echo AUTH_OK`, and that address never came back.

They may have written the server off, or they may have moved on for another reason. The logs can't tell me.

## What I changed

- **Relabeled both files** in Wazuh. The other leftover was the RISC-V build of RedTail, another Monero miner, identified by its filename.
- **Left the memory gap alone.** It's part of Cowrie's design, and the attacker kept handing over files after seeing it.

## What I learned

- **Search your own logs first.** The web had nothing on this file, but my logs had its other name.
- **Attackers test for honeypots.** This one had named results for each kind of fake.
- **A disguise doesn't have to be perfect.** Failing one test out of three still brought two more visits.
- **Timing tells you who you're dealing with.** Even gaps suggest a timer. Uneven gaps with changing commands suggest a person.

## Check your own server

- Startup jobs (`crontab -l`) that run `/root/installer`.
- A hidden folder at `/var/.c/.s`.
- `xmrig` in `/usr/sbin` or `/usr/local/bin`, or a config folder at `/etc/xmrig`.
- High CPU use you can't explain.

The attacker's addresses and wallet are left out on purpose.

Related: [cowrie-01](README.md) · [One Worm, 23 Fingerprints](panchan.md) · [Honeypot fingerprinting](fingerprinting.md) · [wazuh-04](../wazuh-04/)
