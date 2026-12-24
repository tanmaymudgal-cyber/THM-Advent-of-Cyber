# Day 09 — IDOR (Web)

### Objectives:
- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything

### Commands
None

### Observations
- Sites keep data in numbered slots.
- Numbers are sometimes not hidden and are reflected in the web address.
---
### What I learned

- IDOR -> *Insecure Direct Object Reference*
  - When the sites give you the data in the requested number without checking your ownership.
  - The number can be manipulated in the address bar.


Web Address
- Everything before ' ? ' -> the page
- Everything after ' ? ' -> what to show
- Each instruction (called parameter) is a name and value pair joined by ' = '
- Change the parameter, and some other info shows up without checking your ownership of it.

- **Enumeration** -> trying every number in the web address to look for info.
- Usually, lower the number in the parameter, older the info

- Attackers write a script to check the numbers and record whatever comes back. [50,000 numbers in just a few minutes.]

- Millions of customer records are breached this way.

- *Reason* -> missing check for ownership, after login.
  1. Authentication -> login in the account
  2. Authorisation (flawed, given automatically if the user is logged in) -> Permission for something.

### The Fix
- Making the number harder to read -> Not a fix
  - Eg: instead of user_id=54, user_id=NTQ= [number written in base64]-> not too effective
  - Can be bypassed with ' base64 -d ' command, or by copy-pasting into cyberchef.

- **Better Fix:**
1. Instead of natural numbers, the site uses long and random identifiers.

- But this is still vulnerable if the attacker gets hold of the identifier through other sources.

2. **Site Checking** -> only thing that closes the IDOR. Checking the authorisation before it sends anything back. Has to take place on the server, not on the browser. Anything that is dependent on the browser to enforce can be ignored.
------
### Things to revisit
- Enumeration fixing - implementing authorisation
