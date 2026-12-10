# Day 5 - Open House
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy

---

## Overview
This write-up covers my approach to completing Day 5 of Advent of Cyber (AOC) 2026 on TryHackMe.

Day 5 is an OSINT (Open Source Intelligence) room. There's no flag, just a website to investigate. The aim is to gather as much useful information as possible from what's publicly available, including things the site owners probably didn't mean to share.

---

## Step 1 — The Front Page
I opened Firefox and browsed to the lab machine's IP:

```
http://<MACHINE_IP>
```

> Your IP will be different. It's whatever your lab machine is assigned.

This loaded the **Wareville Gazette**, the town's local newspaper.

### Names on the front page
| Name | Role |
|---|---|
| Jamie Frostwood | Features Editor |
| Priya Danniston | Harbour Correspondent |
| Ade Marchetti | Business Desk |

### Headlines and notices
- Harbour redevelopment enters its 11th week
- Entire town reports the same holiday offer (the phishing campaign from Day 3)
- Subscriber portal moves in-house?
- Power grid maintenance scheduled for the second week of January
- A set of keys on a green float was handed in at the harbourmaster's office
- Notices are taken at the newsdesk until noon on the Thursday before publication

---

## Step 2 — The Team Page
The site lists the full team along with their email addresses:

| Name | Role | Email |
|---|---|---|
| Marguerite Holloway | Editor | marguerite.holloway@gazette.thm |
| Jamie Frostwood | Features Editor | jamie.frostwood@gazette.thm |
| Priya Danniston | Harbour Correspondent | priya.danniston@gazette.thm |
| Ade Marchetti | Business Desk | ade.marchetti@gazette.thm |
| Tomas Bell | Photography | tomas.bell@gazette.thm |
| Nell Okonkwo | Subscriptions | nell.okonkwo@gazette.thm |

Every address follows the same **`firstname.lastname@gazette.thm`** format, which is useful to an attacker: one known name is enough to guess anyone's email.

---

## Step 3 — robots.txt
Most websites have a `robots.txt` file that tells search engines which pages not to index. It's public, so it often points straight at things the owner would rather keep quiet.

```
http://<MACHINE_IP>/robots.txt
```

It contained:

```
Disallow: /archive/
```

So I went there next:

```
http://<MACHINE_IP>/archive/
```

This loaded a page I hadn't seen anywhere else on the site. What stood out was a PDF: **`Annual reports 2025.pdf`**.

---

## Step 4 — The Annual Report
The PDF mentions:
- Online subscribers passed **4,000** for the first time in August
- The Harbour Redevelopment series ran for **eleven weeks**
- **Two new contributors** joined the features desk in spring
- The subscriber portal was brought **in-house in March**, replacing the third-party system used since 2019
- The full figures are held with the business office

---

## Step 5 — Metadata with exiftool
Files often carry hidden metadata about who made them and how. After downloading the PDF, I ran:

```bash
exiftool "Annual reports 2025.pdf"
```

This showed details like the file size, creation date, creator, and most importantly the **author: `jfrostwood`**.

That's an internal username, which the website itself never shows. It tells us how the Gazette's usernames are likely formed (first initial + surname) and ties the document back to Jamie Frostwood.

---

## Summary
No flag for this one. The goal was to investigate and gather information, and a public website gave up a lot:

- **Staff names, roles and emails**, all following a predictable format
- **Business details** like subscriber numbers and the in-house portal move
- **A hidden `/archive/` directory**, found through `robots.txt`
- **An internal username (`jfrostwood`)**, pulled from the PDF's metadata

**Key takeaways:**
- **`robots.txt` is a signpost, not a lock.** Anything listed there is still publicly reachable
- **Strip metadata before publishing files.** Author fields can leak usernames
- **Predictable email and username formats** make targeted phishing and password attacks much easier
