# Day 1 - Who's Home?
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91
 
---
 
## Overview
This write-up covers my approach to completing Day 1 of Advent of Cyber (AOC) 2026 on TryHackMe.
 
Day 1 is a user account audit. Someone has slipped an imposter account into the system, and the job is to work out who should be there, who shouldn't, and lock the intruder out. My approach was to build a picture of every account first, then compare it against what the staff notes say should be happening.
 
---
 
## Recon — Building the Account Picture
 
### Who has access?
| Account | Admin? |
|---|---|
| Administrator | ✅ |
| betti_user | ✅ |
| buzz | |
| Guest | |
| holly | |
| McSkidy_Admin | ✅ |
| svc_backup | |
| vihari | ✅ |
 
### Who's new?
| Account | Created |
|---|---|
| buzz | 30/11/26 |
| betti_user | 29/11/26 |
| holly | 18/11/26 |
 
### Who was active last night?
| Time | Account |
|---|---|
| 22:15 | vihari |
| 02:00 | svc_backup |
| 03:12 | betti_user |
 
### Staff notes
- Employee of the Month: **Vihari**
- Holly is out until 2 January
- Backups run at 2am every night
- Buzz is in his first week (intern)
- Christmas party moved to Wareville Town Hall, 7pm
- Vihari mentioned the built-in admin account is for emergencies only
 
---
 
# Q1 — Who is Employee of the Month?
 
This came straight from the staff notes.
 
**Answer:** `Vihari`
 
---
 
# Q2 — Who is the new intern?
 
Three accounts were created recently, but the notes say Buzz is in his first week. His account (30/11/26) is also the newest, which lines up.
 
**Answer:** `buzz`
 
---
 
# Q3 — What is the flag you receive after disabling the imposter's account?
 
I checked each account against the notes to see if its activity had a legitimate explanation:
 
- **svc_backup** active at 02:00 → explained, backups run at 2am every night
- **vihari** active at 22:15 → a known admin and Employee of the Month, late but plausible
- **holly** → out until January, no activity
- **buzz** → the intern, no admin rights, no overnight activity
- **betti_user** → doesn't fit anywhere
 
`betti_user` was the one that stood out:
1. Created on 29/11/26, just days ago
2. Has **admin rights**, which a brand new account has no reason to have
3. Was active at **03:12**, with nothing in the notes to explain it
4. Isn't mentioned by any staff member
 
New account + admin privileges + unexplained 3am activity = imposter. I disabled `betti_user` and got the flag.
 
<details>
<summary><b>🚩 Click to reveal flag</b></summary>
 
<br>
 
`THM{b3tt1_d4ngs_l0ck3d_0ut}`
 
</details>
 
---
 
## Summary
This room was all about the basics of user account auditing:
 
- **List every account** and note which ones have admin rights
- **Check creation dates.** New accounts with high privileges are a red flag
- **Compare activity against what's expected.** Service accounts running on schedule are normal, a fresh admin logging in at 3am is not
- **Use context.** Staff notes explained every account except the imposter's
 
The key takeaway is that an attacker who creates their own admin account leaves a trail. You just need to know what "normal" looks like so the odd one out stands out.
 
