# Day 05 — OSINT

### Objectives:
- Understand what OSINT is and why attackers start there
- Find pages a website did not intend you to visit
- Read the hidden details stored inside a file
- Follow a username to the person behind it

### Tools
1. exiftool
2. Sherlock
3. WhatsMyName

---
### What I learned
- OSINT -> Open Source Intelligence, info out in the open for anybody to access
- Examples:
  - Reading someone's public profile
  - Looking up company's staff page
 
- By looking at a collection of email addresses/phone numbers on a company's staff page, an attacker can identify the pattern and try impersonation.

- **robots.txt** -> a file for the search engines to not list the specified pages in the search results. They are public and can be accesses by just visiting them in the URL. Examples:
  - Allow: /
  - Disallow: /archive/

- **File metadata** -> info about the file
  Eg:
  - Photo -> info about the camera + GPS Location
  - Document -> info on the program that made it + account name
  - **exiftool** -> tool for reading the metadata
    
- **Username:**
  - Reused in multiple websites by a person for years
  - An attacker can search for the username everywhere and start finding more info
  - * Automated search Tools:*
    - **Sherlock**
    - **WhatsMyName**
-----
### Things to revisit
- None
