# Day 8 - Behind Every Door
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp
 
---
 
## Overview
This write-up covers my approach to completing Day 8 of Advent of Cyber (AOC) 2026 on TryHackMe.
 
Day 8 is about web enumeration: finding the pages and files a website doesn't link to, but are still sitting there for anyone who knows where to look. Behind one of those doors was a config file holding the admin login in plain text.
 
---
 
## Step 1 — Setup
I started the **Lab Machine** (the target) and the **AttackBox** (the machine I attack from).
 
> The target IP will be different for everyone, so I've used `<MACHINE_IP>` throughout.
 
---
 
## Step 2 — Enumerating with Gobuster
**Gobuster** brute-forces a website's directories and files. It takes a wordlist of common names (`admin`, `login`, `backup`, `config`...) and requests each one, reporting back whatever exists.
 
I ran the command given in the room with `sudo`:
 
```bash
sudo gobuster dir -u http://<MACHINE_IP> -w <wordlist>
```
 
- `dir` puts gobuster in directory/file brute-force mode
- `-u` is the target URL
- `-w` is the wordlist to try
 
The results showed an **`/admin`** page.
 
---
 
## Step 3 — The Admin Page
```
http://<MACHINE_IP>/admin
```
 
As expected, this was an **admin login page**. No credentials yet, so I needed to find some.
 
---
 
## Step 4 — The Exposed Config File
Web apps often store their settings in a `.env` file. It should never be reachable from the browser, so I checked:
 
```
http://<MACHINE_IP>/config.env
```
 
It loaded, showing the app's settings, including the admin login in plain text:
 
```
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=<hidden>
```
 
<details>
<summary><b>🔑 Click to reveal password</b></summary>
 
<br>
 
`Gazette2026!`
 
</details>
 
---
 
## Step 5 — Logging In
With the username and password from `config.env`, I logged in at `/admin` and got the flag.
 
<details>
<summary><b>🚩 Click to reveal flag</b></summary>
 
<br>
 
`THM{WEBSITE_HACKED001}`
 
</details>
 
---
 
## Summary
- **Gobuster** finds hidden pages and files by trying common names from a wordlist
- **Unlinked doesn't mean hidden.** `/admin` and `config.env` weren't linked anywhere, but they were still public
- **`.env` files must never be web-accessible.** This one handed over the admin username and password in plain text
- **One misplaced file = full admin access.** No cracking or exploits needed, just knowing where to look
 
**For defenders:** keep config files outside the web root, block access to `.env` files on the server, and never store passwords in plain text.
