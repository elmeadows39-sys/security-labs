# The Two-Byte Lie: Why My Honeypot Kept Freezing

*Meadows Lab — January 1, 2027*

## Summary

My malware honeypot, Dionaea, kept freezing. It was still running, but it stopped answering on every port. For two weeks a watchdog script restarted it each time. I finally found the cause, and the fix was **one line**.

- **The cause:** a single broken packet to the fake SQL Server port (1433) can put Dionaea into an endless loop.
- **Why everything froze:** Dionaea handles all of its fake services in one thread. When one gets stuck, they all do.
- **The fix:** reject any packet whose header claims to be shorter than a header can be.
- **Still open elsewhere:** the two maintained forks I checked had the same line on January 1, 2027.

I didn't find the bug myself. Another honeypot owner had already [traced it and written it up](https://github.com/Xore-Inc/APIARY/issues/3658). My part was matching it to my own freezes, checking the code, patching and testing.

## The symptom

The program never crashed, so "is it running?" always said yes. The sign was in the connection queue:

```
LISTEN 21  20  192.168.30.11:445   ...  dionaea
```

That's 21 connections waiting in a line that holds 20. Dionaea had stopped picking them up.

It first happened on [December 17](README.md#incident-smb-listener-hang-dec-17-2026). I suspected the SMB code, because port 445 gets constant WannaCry traffic. I set up a watchdog that checks the queue every 5 minutes and restarts Dionaea when it's full. By January 1 it had done that at least 12 times, including 4 times in the last two days.

The watchdog kept the honeypot useful, but it didn't explain anything.

## The cause

SQL Server messages start with an 8-byte header, and two of those bytes say how long the message is. That length includes the header, so an honest one is never below 8.

Dionaea only checked for zero:

```python
if p.Length == 0:
    return
```

If a packet claims a length of **1 or 2**, this happens:

1. It isn't zero, so it passes the check.
2. Dionaea cuts out a piece that's only 1 or 2 bytes long and reads the header again from that.
3. The length field isn't in that tiny piece, so this time the length comes back as 0.
4. Dionaea moves ahead by 0 bytes and starts over on the same packet, forever.

So I had been looking at the wrong port. SMB was just where I noticed the problem.

## The fix

In `mssql.py`:

```diff
- if p.Length == 0:
+ if p.Length < 8:
```

Then I restarted the VM and sent Dionaea one of these broken packets on purpose. Eight seconds later:

| Check | Result |
|---|---|
| CPU | 0.07% |
| Port 445 | Answered |
| Connection queue | 0 |

**What I can't prove:** I never captured the exact packet that froze my honeypot. The code, the full queue and the behavior all match, and the patched version survives the packet. The real test is whether the watchdog stays quiet from here on.

## Why I didn't just upgrade

That was the first plan. The image I run is built from old code, and two teams maintain newer versions. Before switching, I read the same file in both:

| Version | Same bug? |
|---|---|
| `cowrie/dionaea` 0.12.9 | Yes |
| `telekom-security/dionaea` 0.12.5 (T-Pot) | Yes |

Upgrading would have taken an evening, and the freezes could have carried on.

## What I learned

- **A restart script buys time. It isn't an answer.** It also made the problem easy to ignore.
- **Where it hurts isn't always where it's broken.** Port 445 looked guilty, and port 1433 did it.
- **Search for the exact symptom.** The other owner's report had the same number in it: 21 waiting, room for 20.
- **Read the code before upgrading.** Newer doesn't mean fixed.
- **Never trust a length someone sends you.** Check that it's possible before using it.

## If you run Dionaea

Look for `if p.Length == 0:` in `mssql.py`. If you run it in Docker, a change made inside the container is lost when the container is replaced, so patch it again after every image update.

Related: [dionaea-01](README.md) · [Dionaea's First Week](first-week.md) · [cowrie-01](../cowrie-01/) · [wazuh-04](../wazuh-04/)
