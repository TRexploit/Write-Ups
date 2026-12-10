# Day 2 - Key Under the Mat
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12
 
---
 
## Overview
This write-up covers my approach to completing Day 2 of Advent of Cyber (AOC) 2026 on TryHackMe.
 
Day 2 is all about passwords: how attackers crack them, how your public posts make the job easier, and why reusing one password everywhere is like leaving a key under the mat. The room is split into three parts, each ending in a flag.
 
---
 
# Part 1 — The Break-In
 
Elf Robin, a friendly hacker, walks through the order attackers try things in when cracking a password:
 
1. **Famous passwords list.** The most common passwords go first
2. **Every word in the dictionary**
3. **A word + a number or year**
4. **Letter-for-symbol swaps** (`a → @`, `o → 0`, etc.)
5. **Every possible combination.** Brute force, the last resort
 
Two elves fell into this trap:
- **Elf Tom** picked `Sunset2019`, a word + a year (step 3)
- **Elf Dana** turned `Password` into `P@ssw0rd!` with symbol swaps (step 4). This doesn't fool the checklist, because attackers already try these swaps
 
### Testing passwords against the checklist
 
| Password | Result | Why |
|---|---|---|
| `123456` | ❌ Cracked | Famous password |
| `qwerty123` | ❌ Cracked | Famous password |
| `iloveyou` | ❌ Cracked | Famous password |
| `dolphin` | ❌ Cracked | Dictionary word |
| `elephant` | ❌ Cracked | Dictionary word |
| `Soccer2019` | ❌ Cracked | Word + year |
| `Tiger2024` | ❌ Cracked | Word + year |
| `Adm1n2020` | ❌ Cracked | Symbol swap + year |
| `P@ssword` | ❌ Cracked | Symbol swap |
| `kX9!q` | ❌ Cracked | Too short, brute forced |
| `otter maple river cloud` | ✅ Survives | Random words, long |
| `gecko harbor lantern comet` | ✅ Survives | Random words, long |
| `quiet glacier violin nine` | ✅ Survives | Random words, long |
| `velvet cactus harbor plum` | ✅ Survives | Random words, long |
| `acorn feather quartz willow` | ✅ Survives | Random words, long |
| `xhqzvupmertbn` | ✅ Survives | Random, long |
| `zprmvqxutbnhskcw` | ✅ Survives | Random, long |
| `jL8wQznFtkPa3xR` | ✅ Survives | Random, long, mixed characters |
| `7yQ$mK2pLxRt9nZ` | ✅ Survives | Random, long, mixed characters |
| `b3Kx9mQwZaFtrQp` | ✅ Survives | Random, long, mixed characters |
 
**Pattern:** every cracked password was either common, a real word, a predictable word + number, or too short. Every survivor was long and random.
 
<details>
<summary><b>🚩 Click to reveal flag</b></summary>
 
<br>
 
`THM{Ch3ckl1st_B34ts_H4ck3rs}`
 
</details>
 
---
 
# Part 2 — The Stalker's Notebook
 
A generic password list won't help against a careful person. But a **targeted** list built from someone's public posts often will.
 
### Elf Maya
Going through Maya's public profile gave me a guess list. The notebook combined her facts and added the obvious symbol swaps automatically, which is exactly what real attacker tools do.
 
**Cracked:** `C0co1994`. Two public posts were enough.
 
A new password for Maya should have **nothing** to do with anything she has posted, will post, or that the public can easily find. Something completely random, like 4 random words mixed with numbers and symbols, is ideal.
 
### Elf Jake
Built a word list from his profile:
- `Denver`
- `Bessie`
- `Mustang`
- `2015` (year of graduation)
 
Then combined them: `BessieMustang`, `Bessie2015`, etc.
 
**Cracked:** `Bessie2015`. Bessie is the name of the Mustang, plus his graduation year.
 
### Elf Priya
Same approach: gather info from her public profile and combine it.
 
**Cracked:** `Milo2019`. Her cat's name + the year she got married.
 
### Elf Tom
Tom needed a bit more digging. People often use their own name, so `Tom` went on the list. His profile also showed he was a **state champ in 2011**.
 
**Cracked:** `Tom2011`
 
<details>
<summary><b>🚩 Click to reveal flag</b></summary>
 
<br>
 
`THM{Y0ur_P0st5_4r3_Clu35}`
 
</details>
 
---
 
# Part 3 — The Spare Key
 
Elf Sam mostly reuses a single password online.
 
When a site is breached, the stolen data is usually just a plain list of emails and passwords. Sam's details turned up in one:
 
```
sam.rivera@example.com
Sunshine2015
```
 
I then tried that login on Sam's other accounts:
 
| Account | Result |
|---|---|
| Email | 🔓 Accessed, same password |
| Snapgram | 🔓 Accessed, same password |
| Banking | 🔒 Different password |
| ShopMart | 🔒 Different password |
| CloudDrive | 🛡️ Same password, but **blocked by MFA** |
 
This is **credential stuffing**: taking one leaked login and trying it everywhere to see what it opens.
 
CloudDrive used the same password, but MFA stopped me getting in, so Sam's files stayed safe even though his password was known.
 
### The fix: a password manager
A password manager keeps track of all your passwords, so every account can have a different one and you never need to reuse an old one. The one rule is that you **must remember the master password**. Lose it and you're locked out of everything.
 
<details>
<summary><b>🚩 Click to reveal flag</b></summary>
 
<br>
 
`THM{MFA_St0ps_Br34ch3s}`
 
</details>
 
---
 
## Summary
- **Attackers follow a checklist:** common passwords → dictionary words → word + number → symbol swaps → brute force. `P@ssw0rd!` isn't clever, it's step 4
- **Your posts are clues.** Pet names, cars, graduation years and wedding dates make targeted guess lists easy to build
- **Length + randomness wins.** Four random words or a long random string survived every attack
- **Never reuse passwords.** One breach can unlock every account that shares it
- **Turn on MFA.** It was the only thing that protected Sam's CloudDrive once his password leaked
- **Use a password manager** so every password can be unique, and remember the master password
 
