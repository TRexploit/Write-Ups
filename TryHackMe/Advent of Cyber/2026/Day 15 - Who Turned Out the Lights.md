# Day 15 - Who Turned Out the Lights?
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg

---

## Overview
This write-up covers my approach to completing Day 15 of Advent of Cyber (AOC) 2026 on TryHackMe.

Day 15 is a packet analysis room (Wireshark). You learn the basics of how network traffic is captured and read, then work through a real capture to trace how an attacker logged into Wareville's power grid and cut the lights.

---

## Task 1 — Network Basics
| Q | Answer |
|---|---|
| What do we call a single "envelope" of data sent across a network? | `packet` |
| What acts like the "from" and "to" address on that envelope? | `IP address` |
| What is the name for a saved recording of network traffic? | `PCAP` |

A **packet** is one envelope of data, the **IP address** is the from/to on it, and a **PCAP** is a saved recording of traffic you can open and analyse later.

---

## Task 2 — Reading Traffic in Wireshark
| Q | Answer |
|---|---|
| Which display filter shows only website traffic? | `http` |
| Which column tells us which computer a packet was sent to? | `destination` |
| Using Follow HTTP Stream on the training file, what single word appears in the page title? | `welcome` |
| The staff login page rejects one request and accepts the next. What credentials does the accepted request use? | `townhall:gingerbread` |

Key techniques here:
- **Display filters** (`http`) cut a huge capture down to just the traffic you care about
- The **Destination** column shows where each packet was headed
- **Follow HTTP Stream** reassembles a whole conversation so you can read it like a transcript, which is how the accepted login (`townhall:gingerbread`) was spotted right after a rejected one

---

## Task 3 — Tracing the Attacker
| Q | Answer |
|---|---|
| What User-Agent is the attacker using? | `GET-Bandits/1.0` |
| What page did the attacker request to cut power? | `/admin/blackout` |
| What credentials did the attacker use on the Power Grid admin page? | `gridops:black0ut` |

The **User-Agent** (`GET-Bandits/1.0`) was the giveaway. The attacker's tool identified itself in every request, so filtering on it isolated their whole session. From there the trail was clear: they logged into the grid admin page with `gridops:black0ut` and requested `/admin/blackout` to kill the power.

Following the streams revealed the flag.

**Flag:** `THM{<REDACTED>}`

---

## Summary
- A **packet** is one unit of data, addressed by **IP address**, and a **PCAP** is a saved capture
- **Display filters** like `http` narrow a capture to the relevant traffic
- **Follow HTTP Stream** rebuilds a full request/response conversation so you can read it
- **User-Agent strings identify the client**, and a custom one (`GET-Bandits/1.0`) made the attacker trivial to isolate
- The attacker logged in with `gridops:black0ut` and hit `/admin/blackout` to cut the power

**For defenders:** credentials sent over plain HTTP are readable by anyone with the capture. This whole attack is visible because nothing was encrypted, which is exactly why HTTPS matters.
