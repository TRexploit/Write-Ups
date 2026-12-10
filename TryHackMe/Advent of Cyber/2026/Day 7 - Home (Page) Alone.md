# Day 7 - Home (Page) Alone
**Author:** TRexploit (Rex)  
**Room:** https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an
 
---
 
## Overview
This write-up covers my approach to completing Day 7 of Advent of Cyber (AOC) 2026 on TryHackMe.
 
Day 7 covers web fundamentals from two sides. First you open up a web page's source code to see how it's built, then you switch to the analyst's view and look at what happens behind the scenes when someone visits it.
 
---
 
## Part 1 — Opening the Code
Viewing the page source shows the raw code the browser turns into the page you see.
 
### The building blocks
| Language | What it does |
|---|---|
| **HTML** | Defines the structure and content of the page |
| **CSS** | Controls how it looks, written inside the `<style>` section |
| **JavaScript** | Adds behaviour and movement, like animations |
 
### What stood out
Two lines in the source are worth a closer look:
 
```html
<form method="post" action="/submit">
```
- This is a **form** that sends data to the server
- `method="post"` means the data goes in the body of the request, not in the URL
- `action="/submit"` is where on the server the data is sent
 
```html
<input type="password" />
```
- A **password field**. The browser masks whatever is typed (`••••••`) so nobody can read it over your shoulder
- Masking only hides it on screen. It doesn't encrypt anything, which is why the page also needs HTTPS
 
---
 
## Part 2 — The Analyst's Side
Switching views, I looked at the details of a request to the site:
 
| Detail | Value | What it tells us |
|---|---|---|
| Server IP address | `10.10.87.42` | The machine hosting the site |
| User-Agent | `Mozilla/5.0 ...` | The visitor is using **Firefox** |
| Status code | `200` | **OK**: the site is up and the request succeeded |
 
### A bit more on these
- **User-Agent:** every request includes a string identifying the browser. Almost every browser starts with `Mozilla/5.0` for historical reasons, so the actual browser is identified further along the string (Firefox includes `Firefox/<version>`)
- **Status codes:** the server's short reply about how the request went. Common ones:
  - `200` OK
  - `301` / `302` Redirect
  - `404` Not Found
  - `500` Server Error
 
---
 
## Summary
- **HTML** builds the page, **CSS** (`<style>`) styles it, and **JavaScript** makes it move
- **Forms** send data to the server. `POST` keeps it out of the URL
- **Password fields** hide input on screen, but only HTTPS actually protects it in transit
- **Every request leaves a trail:** the server's IP, the visitor's browser (User-Agent), and a status code showing whether it worked
- **Status `200`** means everything's working as it should
 
