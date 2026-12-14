# Day 13 - Neighbourhood Watch
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1
 
---
 
## Overview
This write-up covers my approach to completing Day 13 of Advent of Cyber (AOC) 2026 on TryHackMe.
 
Day 13 is a blue-team / SIEM room. Instead of attacking, you're on the defending side: reading logs, understanding what alerts and incidents actually are, and working through an event to decide whether it's a real problem or just noise. The lesson in the flag says it all, evidence before claims.
 
> ⭐ **My favourite room so far.** The blue-team side clicked with me more than the attacking rooms. Noting it here for myself.
 
---
 
## Key Concepts
A few definitions the room builds on:
 
| Term | Meaning |
|---|---|
| **Host source** | The devices themselves (logs from the machine) |
| **Network source** | Sits *between* devices and watches the traffic passing between them |
| **Alert** | A signal that a rule has flagged some activity for a person to check |
| **Incident** | A security problem that has been **confirmed** and needs handling |
| **SIEM** | The system that collects logs and runs detection rules against them |
 
The difference between an **alert** and an **incident** is the whole point of the room: an alert is "a rule fired, go look", an incident is "yes, this is real".
 
---
 
## Task 1 — Reading the Connection
| Q | Answer |
|---|---|
| What started the connection? | `School-Laptop-03` |
| Where does it go? | `school.wareville.local` |
 
The source device opened the connection, and the destination is where it was headed.
 
---
 
## Task 2 — The Tools
| Q | Answer |
|---|---|
| Q1 | `SIEM` |
| Q2 | `host` |
| Q3 | `detection rules` |
| Q4 | `log` |
 
This task covered how a SIEM pulls in **logs** from **host** sources and runs **detection rules** over them to raise alerts.
 
---
 
## Task 3 — Alert or Not?
| Q | Answer |
|---|---|
| Q1 | `Event` |
| Q2 | `Maintenance Schedule` |
| Q3 | `No` |
 
Checking the activity against the **maintenance schedule** showed it was expected, so it was **not** a real incident. Context turned an alert into a non-event.
 
---
 
## Task 4 — Investigating
| Q | Answer |
|---|---|
| Offending IP | `10.10.24.19` |
| What happened? | The controller heartbeat stopped |
| What now? | Escalate for investigation |
 
A device went quiet (its **heartbeat stopped**), which couldn't be explained away, so the right call was to **escalate**.
 
---
 
## Task 5 — The Decision
| Q | Answer |
|---|---|
| Q1 | `lead` |
| Q2 | `No` |
 
The final task was about not jumping to conclusions, hence the flag:
 
<details>
<summary><b>🚩 Click to reveal flag</b></summary>
 
<br>
 
`THM{EV1DENCE_B4_CL41MS}`
 
</details>
 
---
 
## Summary
- **Host sources** are the devices; **network sources** watch traffic between them
- A **SIEM** collects logs and runs detection rules to raise alerts
- An **alert** just means a rule fired. An **incident** is a *confirmed* problem
- **Context matters:** checking the maintenance schedule turned one alert into a non-event
- **Escalate what you can't explain**, like a controller heartbeat dropping
- **Evidence before claims.** Don't call something an incident until the logs back it up
 
