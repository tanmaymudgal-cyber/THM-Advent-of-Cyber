# Day 08 — Directory Brute-Forcing (Web)

### Objectives:
- Explain what a "hidden" web page or folder actually is
- Understand what directory brute-forcing means
- Use a real brute-forcing tool to discover hidden pages on a website
- Find an exposed configuration file and use it to log into an admin panel

### Commands
None

---
### What I learned
- There are multiple files (in a folder) for a website that run on the same server. Some of them are made accessible to the public via buttons that direct to them, and some are kept private (hidden from the public but still present in the folder)
- These hidden pages can still be accessed if directly typed in the URL -> /admin, /staff, /backup
- Takes time to guess a few pages like that. Solution -> directory brute-forcing

#### Directory Brute-Forcing
1. *Dictionary Attack:*
  Instead of trying each name, a tool automatically tries it for thousands of common names, and reports which ones exist. 
  - Tool: Gobuster
2. *Pure Brute-force:*
    - Slower, more stubborn
    - Takes far longer, but guarantees to work eventually.
    - Tries every single combination, does not work on "most likely" list
    - 
-----
### Things to revisit
- 
