# Day 3 - Gone Phishing
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/phishing-aoc2026-o2380uhfet
 
---
 
## Overview
This write-up covers my approach to completing Day 3 of Advent of Cyber (AOC) 2026 on TryHackMe.
 
Day 3 puts you in McSkidy's shoes. She's the only person left in Wareville, and it's up to her to sort through the Wareville Mail inbox and spot which emails are real and which are phishing attempts.
 
---
 
## The Rules
- You have **2 lives**, so read every email carefully before deciding
- Every real TBFC email comes from **`wareville.thm`**
- If an email address or link **doesn't end in `wareville.thm`**, be suspicious
 
That one rule did most of the work. Checking the sender address and hovering over links before trusting the display name caught almost every fake.
 
---
 
## Sorting the Inbox
 
| Sender | Verdict |
|---|---|
| Sam Whitfield | ✅ Legitimate |
| TBFC IT Helpdesk | ✅ Legitimate |
| TBFC Facilities | ✅ Legitimate |
| TBFC Helpdesk | 🎣 Phishing |
| TBFC IT Security | 🎣 Phishing |
| TBFC Cloud Drive | 🎣 Phishing |
| TBFC Cloud Drive Billing | 🎣 Phishing |
| TBFC Employee Perks | 🎣 Phishing |
| Wareville Parcel Post | 🎣 Phishing |
| Wareville Townhall | 🎣 Phishing |
| Marcus Reyes | 🎣 Phishing |
| Google AI Talent Team | 🎣 Phishing |
 
**3 legitimate, 9 phishing.**
 
### What stood out
- **Display names lie.** Five of the phishing emails used "TBFC" in the sender name to look internal. `TBFC IT Helpdesk` was real, but `TBFC Helpdesk` was fake. The only way to tell was to check the actual address
- **Familiar local names get used too.** Wareville Parcel Post and Wareville Townhall sound local and trustworthy, but neither came from `wareville.thm`
- **Big brands aren't proof.** A "Google" recruiter email is still phishing if the address and links don't check out
 
<details>
<summary><b>🚩 Click to reveal flag</b></summary>
 
<br>
 
`THM{wareville_mcskidy_last_line_of_defense}`
 
</details>
 
---
 
## Summary
- **Check the sender address, not the display name.** Anyone can name themselves "TBFC IT Security"
- **Hover over links before clicking** to see where they actually go
- **Know your organisation's real domain.** Here it was `wareville.thm`, and anything else was suspicious
- **Near-identical names are a red flag.** Attackers rely on you skimming
- **Slow down.** With only 2 lives, reading carefully mattered more than speed, just like in a real inbox
 
