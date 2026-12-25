# One Worm, 23 Fingerprints: Tracking Panchan Through My Honeypot

*Meadows Lab — December 25, 2026*

## Summary

I replayed one recorded session from my SSH honeypot and ended up identifying **Panchan**, a self-spreading cryptomining worm that has been around since 2022. Then the logs showed how much of my "malware collection" was really this one program:

- **61 attempts from 57 different IP addresses** between October 30 and December 25, 2026.
- **26 complete copies**, all the same file.
- **22 other files with 22 different hashes**, which turned out to be the same worm cut off partway through its upload. I proved it byte by byte.
- **13 empty files** from uploads that never sent any data.
- Most of the cut-offs weren't the attackers' fault. **A timer bug in Cowrie** was hanging up on slow uploads after 5 minutes. It was already fixed in 3.1.12, and my logs show the difference.

Nothing in the lab was ever infected. Cowrie only pretends to run what it's given, and it sits in an isolated DMZ ([how it's contained](goes-live.md#containment-before-exposure)).

## It started with one recording

Cowrie records every session so it can be replayed. This was one of the larger recordings from December 24:

```
chmod +x ./.231082925724596759/sshd;nohup ./.231082925724596759/sshd <51 IP addresses> &
```

Three things stand out:

| Piece | What it does |
|---|---|
| `./.231082925724596759/` | The leading dot hides the folder, and the name is a random number |
| `sshd` | Named after the real SSH service, so it doesn't look odd in a process list |
| 51 IP addresses | A list handed to the program at startup |

The log for that session filled in the rest (UTC):

| Time | Event |
|---|---|
| 19:09:24 | Connected and logged in as `root` / `ubuntu` |
| 19:09:25 – 19:13:09 | Uploading a 30 MB file named `sshd` over SFTP |
| 19:13:10 | Ran the command above and disconnected |

It logged in, uploaded, ran one command and left within a second. That's a script, not a person.

## Naming it

The uploaded file's SHA-256:

```
94f2e4d8d4436874785cd14e6e6d403507b8750852f7f2040352069a75da4c00
```

Another honeypot owner had [published the same hash](https://klavansec.substack.com/p/we-mapped-a-live-p2p-botnet-from) and identified it as Panchan. They saw the same hidden number-named folder, the same `nohup` launch, and a list of 51 addresses that turned out to be the botnet's own members.

My logs back that up: **one of the 51 addresses in this session had attacked my honeypot with Panchan seven weeks earlier.** So these are infected machines, and the list is how a new victim finds the rest of the botnet.

### What Panchan does

[Akamai discovered it in 2022](https://www.akamai.com/blog/security/new-p2p-botnet-panchan). In short:

- **Makes money by mining crypto** on other people's servers, using two miners that run from memory and are never saved to disk.
- **Hides** by stopping the miners when it sees `top` or `htop` running.
- **Spreads by itself** over SSH, by guessing common passwords and by using any SSH keys it finds on the victim.
- **Has no central server.** Infected machines talk to each other directly.

Akamai's 2022 sample called itself `xinetd`. The copies I caught all use `sshd`.

## 22 "different" files that were one worm

Searching every saved log for uploads named `sshd` gave 24 different hashes:

| Result | Uploads | Different hashes |
|---|---|---|
| Complete Panchan | 26 | 1 |
| Something else | 22 | 22 |
| Empty file | 13 | 1 |

Those 22 had each shown up exactly once. Eighteen were already on my known-malware list under a mix of labels, most of them from antivirus engines calling it "Multiverze", which is a generic name. The other four weren't on the list at all.

If they were cut-off uploads, each one should match the complete file byte for byte until it stops. That's easy to test without running anything:

```bash
full=94f2e4d8…                       # the complete 30,304,472-byte copy
size=$(stat -c%s "$file")
cmp -s -n "$size" "$file" "$full" && echo "cut-off copy"
```

**All 22 matched**, from 98 KB up to 26 MB. Every cut makes a different hash, so one worm looked like 23 pieces of malware.

## Why the uploads were being cut off

I compared how long each session lasted:

| Result | Session length |
|---|---|
| Complete | 61 – 322 seconds |
| Cut off | **17 of 22 ended at 301 – 308 seconds** |
| Empty | 301 – 327 seconds |

That isn't a flaky network. Something was hanging up at 5 minutes.

It was Cowrie. Its `interactive_timeout` setting is 300 seconds and is meant to end *idle* connections, but the timer started at login and was never reset. A slow upload got cut off in the middle, even with data still arriving.

I was ready to report it, but checked the source first. It had [already been fixed on December 5](https://github.com/cowrie/cowrie/commit/b7d963d066dd6b6792233f9ae0fa6fbe0004fa0f), and the fix shipped in **Cowrie 3.1.12**, which I installed on December 14. My logs show what it changed:

| | Before Dec 14 | Since Dec 14 |
|---|---|---|
| Attempts | 50 | 11 |
| Complete | 19 (**38%**) | 7 (**64%**) |
| Cut off | 19 | 3 |
| Empty | 12 | 1 |

It's a small sample, but it points the right way. The four failures since then are probably the infected machine stalling or dropping off, which I haven't proven.

## What I changed

- **Relabeled the known-malware list** in Wazuh: the complete copy is now `panchan-worm-sshd`, and all 22 pieces are `panchan-worm-cutoff`. Four of them were missing and have been added, so the list went from 93 to 97.
- **Left the timeout alone.** Since the fix, 5 minutes means 5 minutes of nothing happening, which is what I want.

## What I learned

- **A hash identifies a file, not a piece of malware.** One interrupted upload is enough to make a known worm look brand new. For an unknown file, compare it with the known ones before assuming it's new.
- **Attacking machines are usually victims.** 57 addresses sent me this worm, and they're most likely ordinary servers with weak passwords. That's why blocking individual IPs doesn't achieve much, and why I haven't published them here.
- **Question your own sensor.** The strangest pattern in the data came from the honeypot, not the attackers.
- **Check the latest source before reporting a bug.** It saved the maintainers a duplicate report.
- **The defense is simple.** This copy got in with `root` / `ubuntu`. Key-only SSH with root login turned off stops the password guessing. Protect the private keys too, because Panchan steals those.

## Check your own server

- A process called `sshd` running from a hidden folder with a number for a name.
- A `systemd-worker` service or `/bin/systemd-worker` file (how Akamai's 2022 sample survived reboots).
- High CPU use that disappears when you open `top` or `htop`.

## References

- Akamai: [Panchan's Mining Rig (June 2022)](https://www.akamai.com/blog/security/new-p2p-botnet-panchan)
- Klavan Security: [We Mapped a Live P2P Botnet from a $6 Honeypot](https://klavansec.substack.com/p/we-mapped-a-live-p2p-botnet-from)
- Cowrie: [the timeout fix](https://github.com/cowrie/cowrie/commit/b7d963d066dd6b6792233f9ae0fa6fbe0004fa0f)

Related: [cowrie-01](README.md) · [First 24 hours on the internet](goes-live.md) · [Honeypot fingerprinting](fingerprinting.md) · [wazuh-04](../wazuh-04/)
