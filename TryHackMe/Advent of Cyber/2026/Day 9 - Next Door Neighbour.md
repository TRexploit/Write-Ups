# Day 9 - Next Door Neighbour
**Author:** TRexploit (Rex)   
**Room:** https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v
 
---
 
## Overview
This write-up covers my approach to completing Day 9 of Advent of Cyber (AOC) 2026 on TryHackMe.
 
Day 9 is about **IDOR (Insecure Direct Object Reference)**, one of the simplest and most common web vulnerabilities. If a website uses an ID in the URL to decide what to show you, and never checks that the data is actually *yours*, you can just change the number and walk into your neighbour's account.
 
---
 
## Step 1 — Logging In
I opened the website and logged in with McSkidy's details:
 
| Field | Value |
|---|---|
| Username | `mcskidy` |
| Password | *(click below)* |
 
<details>
<summary><b>🔑 Click to reveal password</b></summary>
 
<br>
 
`h0meAl0ne2026`
 
</details>
 
---
 
## Step 2 — Spotting the ID
Once logged in, I noticed the URL of the account page:
 
```
/account.php?user_id=54
```
 
The page was deciding whose account to show based on the `user_id` in the URL. McSkidy is user `54`, so what's behind the other numbers?
 
---
 
## Step 3 — Changing the Number
I changed the URL to:
 
```
/account.php?user_id=1
```
 
The site loaded **user 1's account** without any complaint. It never checked whether I was allowed to see it, and the flag was right there.
 
<details>
<summary><b>🚩 Click to reveal flag</b></summary>
 
<br>
 
`THM{n3v3r_ch3ck3d_th3_t1ck3t}`
 
</details>
 
---
 
## Why This Works
The site checked **who I was** (logged in as McSkidy) but not **what I was allowed to access**. That's the difference between:
 
- **Authentication:** proving who you are (logging in)
- **Authorisation:** checking whether you're allowed to see a specific thing
 
The flag says it best: the site *never checked the ticket*. Being logged in got me through the front door, and after that every account was open.
 
User `1` is also a good first guess, since the first account on a system is often the admin or owner.
 
---
 
## Summary
- **IDOR** happens when a site uses an ID from the user (like `user_id=54`) to fetch data without checking ownership
- **Exploiting it can be as simple as editing the URL.** No tools needed
- **Being logged in isn't enough.** Every request needs an authorisation check
- **Low numbers like `1`** are worth trying first, as they're often admin accounts
 
**For defenders:** check on the server that the logged-in user owns the record they're requesting, and avoid predictable sequential IDs in URLs.
