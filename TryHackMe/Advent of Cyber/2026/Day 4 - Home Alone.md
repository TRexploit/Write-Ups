# Day 4 - /home Alone
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg

---

## Overview
This write-up covers my approach to completing Day 4 of Advent of Cyber (AOC) 2026 on TryHackMe.

Day 4 is a hands-on Linux room. You work through a set of basic terminal commands to get your bearings on the machine, then navigate the file system to find and read a script that holds the flag.

---

## Step 1 — Getting Your Bearings
The room starts with a list of commands to run, each telling you something about the system you're on:

| Command | What it does |
|---|---|
| `whoami` | Shows which user you're logged in as |
| `hostname` | Shows the name of the machine |
| `uptime -p` | Shows how long the system has been running, in a readable format |

The list keeps going in the same style, building up to moving around the file system with `cd`.

---

## Step 2 — Navigating to the Web Directory
I moved into the web directory and listed what was there:

```bash
cd /var/www/
ls
```

There was a directory called `ecto1`, so I went in and listed that too:

```bash
cd ecto1
ls
```

Inside was a script called `call-ecto1.sh`.

---

## Step 3 — Reading the Script
Since it's a script, I read its contents instead of running it blind:

```bash
cat call-ecto1.sh | less
```

- `cat` prints the contents of the file
- `| less` pipes that output into `less`, so I can scroll up and down through the script instead of it all flying past at once

> **Tip:** `less call-ecto1.sh` does the same thing in one step.

Reading through the script, one line printed out the flag:

<details>
<summary><b>🚩 Click to reveal flag</b></summary>

<br>

```
Flag you asked, I have something for you: THM{m3rry_chr1stm4s_mcsk1dy}
```

`THM{m3rry_chr1stm4s_mcsk1dy}`

</details>

---

## Summary
- **`whoami`, `hostname` and `uptime -p`** are quick ways to work out where you are and what you're logged in as
- **`cd` and `ls`** are how you move around and see what's in each directory
- **`/var/www/`** is where web content usually lives on Linux, so it's always worth a look
- **Read scripts before running them.** `cat` and `less` let you see exactly what a script does without executing it
- **Piping with `|`** sends one command's output into another, like `cat` into `less` for easy scrolling
