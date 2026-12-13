# Day 12 - Last Cookie Standing
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p
---

## Overview
This write-up covers my approach to completing Day 12 of Advent of Cyber (AOC) 2026 on TryHackMe.

Day 12 is a session/token room. The task uses a Python script to send investigation tokens to an incident reviewer, and the flag comes back once the right request is made. Most of my notes are about the one gotcha that tripped me up, so I've put that front and centre.

---

## The Gotcha — Reset the Lab First
This is the main thing to know:

> **Click "Reset Lab" before running your Python script.**

I hit an issue where the script **didn't send any investigation tokens** at all. Resetting the lab first fixed it, so the lab needs to be in a clean state before the script runs. Do this before every fresh run if the tokens stop coming through.

---

## The Steps
1. **Create the Python script** as the room describes
2. **Click "Reset Lab"** (see above, don't skip this)
3. **Run the script** so it sends the investigation tokens
4. **Go back to the incident reviewer** and run the command there
5. The flag comes back

<details>
<summary><b>🚩 Click to reveal flag</b></summary>

<br>

`THM{one_token_too_many}`

</details>

---

## Summary
- Day 12 uses a Python script to send investigation tokens to an incident reviewer
- **Reset the lab before running the script**, or no tokens get sent
- Run the command back in the incident reviewer to collect the flag

> **Note to self:** the flag `one_token_too_many` hints at the actual lesson here (a session/token issue). Come back and flesh out *why* the token behaviour matters once I've reviewed the room tasks again.
