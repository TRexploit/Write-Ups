# Day 16 - Footprints in the Snow
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7fx

---

## Overview
This write-up covers my approach to completing Day 16 of Advent of Cyber (AOC) 2026 on TryHackMe.

Day 16 is a log investigation room. You SSH into a compromised host and work through its authentication logs to figure out whether it was really under a brute-force attack, who was targeted, and when the attacker finally got in.

> I've redacted the investigation answers (Q3 onward) on purpose, so you work through the logs yourself.

---

## Setup
SSH into the machine:

```bash
ssh analyst@<MACHINE_IP>
```

Password: `Analyst123!`

> **Key tip:** the useful data is in **`/var/log/auth.log.1`**, *not* `/var/log/auth.log`. The current log had almost nothing; the rotated `.1` file is where the attack actually lives. Check the rotated logs.

---

## Task — Working the Logs

### Q1 — What UID number do you see after running `id` on the compromised host?
```bash
id
```
**Answer:** `1002`

### Q2 — Which tool do attackers regularly use for brute-force attacks?
**Answer:** `hydra`

Hydra throws username/password combinations at a service (like SSH) as fast as it can, which is exactly the pattern you then go hunting for in the logs.

### Q3 — Was the server actually under a brute-force attack?
*Answer redacted — read the logs.*

### Q4 — Which IP address was used for the brute-force attack?
*Answer redacted — read the logs.*

### Q5 — Which users were targeted?
*Answer redacted — read the logs.*

### Q6 — Which of those accounts actually exists on the system?
*Answer redacted — read the logs.*

### Q7 — When was the user's password first cracked?
*Answer redacted — read the logs.*

---

## Summary
- SSH in and run `id` to confirm your context (UID `1002`)
- **Brute-force tools like hydra** leave a clear trail: lots of failed logins, fast, from one IP
- **Check rotated logs** (`auth.log.1`), not just the live `auth.log`
- A burst of failures from one IP = brute-force attack
- **Failed logins for non-existent users look different** from failures against a real account, which helps you spot which target was real
- The attack ends at the first **`Accepted password`** entry, which gives you the exact time of compromise

**For defenders:** rate-limit or lock out repeated failed SSH logins (fail2ban), disable password auth in favour of keys, and alert on a successful login that follows a burst of failures from the same IP.
