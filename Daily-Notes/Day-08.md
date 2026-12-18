# Day 08 — Directory Brute-Forcing (Web)

### Objectives:
- Explain what a "hidden" web page or folder actually is
- Understand what directory brute-forcing means
- Use a real brute-forcing tool to discover hidden pages on a website
- Find an exposed configuration file and use it to log into an admin panel

### Commands
1. gobuster dir -u http://10.49.129.230 -w /usr/share/wordlists/dirb/common.txt
2. gobuster dir -u http://10.49.129.230 -w /usr/share/wordlists/dirb/common.txt -x env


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

#### Using Gobuster:
- *Requirements:*
  1. A target website
  2. A wordlist [A text file with one name guess per line]
 
- Run the search in the terminal:
  - **gobuster dir -u http://10.49.129.230 -w /usr/share/wordlists/dirb/common.txt**
  - *gobuster dir* -> search for hidden folders and files
  - *-u* -> website's IP address
  - *-w* -> wordlist location
 
- Gobuster tries all the names in the wordlist and returns the names that exist.

**Status Codes:**
- 200 -> Found, open, real page to visit
- 301 -> found, redirects to somewhere else, still worth a look
- 403 -> found, but locked

An admin login page is found.
- Still need the credentials
- **gobuster dir -u http://10.49.129.230 -w /usr/share/wordlists/dirb/common.txt -x env**
  - *-x env* -> try every name on the list with .env stuck on the end [config.env, backup.env]
  - Finds .env files in the same folder
 
- .env files are small settings files used by developers to store things like database logins, admin passwords. Site's own code reads them automatically.
- Not meant to be opened by a visitor's browser, but some sit in the public folder.
- .env files can be opened in the browser using the URL [like the hidden pages]
- .env files may contain the credentials for the hidden pages, which can be used to gain access.


#### Protection:
- Never rely on a page being 'hidden'. If it exists, someone can find it.
- A proper login should exist in front of anything sensitive
- Remove the leftover config and backup files
- A brute-forcing attack creates a recognising pattern of rapid requests to watch for.

-----
### Things to revisit
- Gobuster commands
- Protection against brute-forcing dictionary attacks
