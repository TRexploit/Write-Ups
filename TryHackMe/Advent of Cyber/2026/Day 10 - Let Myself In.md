# Day 10 - Let Myself In
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp

---

## Overview
This write-up covers my approach to completing Day 10 of Advent of Cyber (AOC) 2026 on TryHackMe.

Day 10 is about **SQL Injection (SQLi)**. When a login form drops whatever you type straight into a database query, you can inject your own SQL and change what that query means, letting you log in as someone else without ever knowing their password.

---

## The Attack
I logged in by putting this into the **username** field:

```sql
' OR 1=1 -- 
```

The **password field was left empty**, and it still signed me straight in, landing me on the flag.

<details>
<summary><b>🚩 Click to reveal flag</b></summary>

<br>

`THM{SN34KED_P45T_TH3_FR0NT_D00R}`

</details>

---

## Why It Works
A normal login runs a database query that looks something like this:

```sql
SELECT * FROM users WHERE username = '<input>' AND password = '<input>';
```

The site expects a username, but it never separates my input from the query itself. Dropping in `' OR 1=1 -- ` rewrites the whole thing:

```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

Breaking that down:
- **`'`** closes off the username string early
- **`OR 1=1`** adds a condition that is *always true*, so the query matches every row
- **`-- `** starts a SQL comment, which deletes the rest of the line, including the entire password check (note the **space after the dashes**, which SQL needs for the comment to work)

The database returns the first matching user, the site sees a "valid" login, and I'm in, no password required.

---

## Summary
- **SQL injection** happens when user input is mixed directly into a database query
- **`' OR 1=1 -- `** turns a login check into a condition that's always true and comments out the password check
- **No password needed.** The attack bypasses the check entirely rather than guessing it
- The trailing **`-- `** (with a space) comments out everything after it

**For defenders:**
- Use **parameterised queries / prepared statements** so input is always treated as data, never as code. This is the real fix
- Validate and sanitise input as a backup layer
- Don't show raw database errors to users, as they help an attacker map the query
