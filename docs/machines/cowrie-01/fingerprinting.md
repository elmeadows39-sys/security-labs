# Cowrie vs. the Bots: Honeypot Fingerprinting in the Wild

*Meadows Lab — December 6–7, 2026*

## Summary

Bots hitting my Cowrie SSH honeypot don't just log in and drop malware. Many first **test whether the shell is real** before they commit a payload. I searched all of my saved Cowrie logs for these probes, confirmed that Cowrie answers the most common one correctly, and replaced Cowrie's best-known giveaway: the stock hostname `svr04`.

The idea came from a SANS Internet Storm Center diary (Dec 3, 2026) about shell probes that can expose a honeypot.

## Setup

- **Cowrie 3.1.10** (now 3.1.13) in an unprivileged LXC (`cowrie-01`) on Proxmox, isolated in a **DMZ VLAN**: the DMZ can't reach the rest of the lab, and the lab can't reach it.
- OPNsense forwards **WAN :22 → Cowrie :2222**. My real SSH is not exposed.
- Cowrie's JSON log feeds **Wazuh**. Custom rules alert on file uploads and downloads, and a known-hash CDB list keeps repeat samples quiet.
- New samples are reviewed by a script that queries VirusTotal (`vt-review.py`, automated as `vt-auto` since Dec 16).

## What the bots probe

I counted these probes across every saved Cowrie log (March → Dec 6):

| Probe | Count | What it tests |
|---|---|---|
| `sh -c 'printf '…` wrappers | 10,057 | Does a real `sh` parse quoting and format strings? |
| `/proc/self/stat` reads | 5,108 | Does `/proc` behave like a real kernel's? |
| `value=$((19+23))` | 2,554 | Shell arithmetic expansion |
| `echo P2S_$((1111+2222))_$(uname -m)` | 19 (+19 via `sh -c`) | Arithmetic + command substitution in one line |
| `check_<hash>_control` printf markers | per session | Per-session canary strings: did the output echo back exactly? |

Older sessions show the same pattern: `check_…_small_math $((a*b+c))`, `$$`, positional arguments (`set --`) and shell functions, followed by a payload upload only when the answers looked right.

One recon botnet (Nov 18) ran **only** `uname -s -v -n -r -m`, about 1,280 times per host from three IPs, roughly once a minute. It was fingerprinting targets for later.

## Does Cowrie pass?

For the arithmetic probe, yes. The P2S probe expects exactly 16 bytes back:

```
P2S_3333_x86_64
```

Cowrie returned exactly that, and **all 19 P2S sessions went on to send a file**. The bots that use this check were satisfied.

## Finding: stdin-piped uploads arrive truncated

The P2S bots deliver their payload by streaming a gzip over the SSH exec channel's stdin:

```
mkdir -p /var/.c/.s 2>/dev/null; cat > /tmp/.u.x86_64.gz
```

Cowrie logs these as `cowrie.session.file_download`, but **every copy was truncated**: a partial gzip around an ELF (`kp2s_deface.lin`). Most of these hashes aren't on VirusTotal because no complete file exists anywhere. My best explanation (not yet proven) is that Cowrie stops reading that stdin stream early. Uploads over SFTP and `wget`/`curl` come through complete.

## The fix: change the stock identity

Cowrie's defaults live in `src/cowrie/data/etc/cowrie.cfg.dist` (3.x has no `etc/cowrie.cfg.dist`). The stock hostname **`svr04`** is the most widely known Cowrie fingerprint. My `etc/cowrie.cfg` overrides these values (shown with the Dec 23 correction below):

```ini
[honeypot]
hostname = web01

[shell]
kernel_version = 6.1.0-28-amd64
kernel_build_string = #1 SMP PREEMPT_DYNAMIC Debian 6.1.119-1 (2024-11-22)
```

The stock kernel was `6.1.0-21-amd64` / Debian 6.1.90-1. Only the fake answers change; containment is untouched. I backed up the config first (`cowrie.cfg.bak-dec6`), restarted, and confirmed `:2222` was listening.

### Verifying the change

I searched the session recordings (`var/lib/cowrie/tty/`) for both prompts:

```
1314 root@web01
  26 root@svr04
```

All 26 `svr04` hits came from **one session that started 11 minutes before the restart**.

**Gotcha:** the container clock is **UTC**, so `find -newermt "2026-12-06 20:56"` meant 20:56 UTC, not 20:56 Eastern. That pulled in the older session. Pass a timezone, or check the session's `cowrie.session.connect` timestamp in `cowrie.json`, before trusting a time filter.

## Update (Dec 13–14): the `!` gap, fixed upstream

Later in December a bot family began running shell pipelines that start with `!` (pipeline negation). Cowrie answered `!: command not found`, the bots gave up, and **downloads dropped to nearly zero for three days** (thousands of failed probes an hour at the peak).

I reported it as [cowrie/cowrie#40870](https://github.com/cowrie/cowrie/issues/40870). The maintainer closed it the same day: it was already fixed in pull request #40844, which shipped in **Cowrie 3.1.12**. After the upgrade, downloads went from 0–4 a day to **29** the same day, mostly coin miners plus a dropper that installs itself with an `@reboot` crontab. A check on Dec 18 found no `!` errors in any kept log.

**Lesson:** a sudden drop in downloads can mean the honeypot failed a test, not that attackers went quiet. Watching the "command not found" errors is a cheap early warning.

## Correction (Dec 23): the kernel settings go under `[shell]`

I first put all three overrides under `[honeypot]`. The hostname worked, but Cowrie reads `kernel_version` and `kernel_build_string` from `[shell]`, so it ignored mine and `uname -a` kept giving the stock kernel for two and a half weeks. Moving the two lines to `[shell]` and restarting fixed it, confirmed with `uname -a` in a test session.

My earlier check only searched the recordings for the hostname. **Lesson:** test every value you change, not just the easiest one to search for.

## Lessons

1. **Bots verify before they deploy.** Arithmetic, `/proc`, quoting and canary strings are all cheap tests that catch a lazy emulator.
2. **Change the defaults.** A stock hostname is a free tell; overriding it takes three lines in the config.
3. **Know your clocks.** Cowrie logs in UTC; the hosts may not.
4. **Truncated captures are data too.** A file that's never complete says something about how it was delivered, and about the emulator.

## Next

- ~~**"Probe and leave" counter**~~ Done: it counts sessions that probe and disconnect without sending a file, and it found the `!` gap above.
- Watch the new-sample rate (baseline ~4–8 new hashes a week) to see whether `web01` brings in more payloads.
- More disguise, one change at a time: `/proc` contents next. The SSH banner already matches Debian 12. Fake users and files were done Dec 20 with `fsctl` (Cowrie 3.x has no `honeyfs` folder; file contents live inside the filesystem pickle).
- Find out why stdin-piped uploads are truncated.
