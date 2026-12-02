# Day 01 — User Accounts

### Objective
Assessing user accounts

### Commands
nmap -sV -sC <target-ip>

### Observations
- A suspicious holiday offer has emptied town, leaving behind only McSkidy to defend it.
- SOC detects another person in the town. Could be from the town, or an intruder.



### What I learned
----
- The OS keeps a list of everyone allowed to use the computer -> each person on the list has an account and its logs.
- User account ---(made up of)--> username & password
- Each account -> own files, settings, desktop
  
- 2 types of user accounts:
  - Standard user -> can't change how the machine is set up
  - Administrator -> gets the master key (can create, change, disable other accounts, and install software & change settings)

- Groups:
  - Standard users get assigned to "Users"
  - Admins to "Administrators"

- Windows comes with 2 built-in accounts:
  - Administrator -> meant for setup and recovery
  - Guest -> occasional visitors

  - Both generally left unused. If sudden business detected, should be monitored.

---- 

#### Checking the accounts:
- 2 Useful tools to assess/monitor accounts:
  1. Local Users and Groups {In Computer Management}
-----
### Things to revisit
- Difference between SYN scan and TCP connect scan.
- NSE scripting engine.
