# Day 01 — User Accounts

### Objective
Assessing user accounts

### Commands
Event Viewer: 4720, 4624

### Observations
- A suspicious holiday offer has emptied town, leaving behind only McSkidy to defend it.
- Town emptied on 18:00 30th Nov.
- SOC detects another person in the town. Could be from the town, or an intruder.
- People:
  - Buzz: new intern
  - Holly: off until 2 Jan, carefree
  - Vihari: will work on holidays too
  - *Betti Dangs -> no explanation*
- christmas party at 7 PM, Town Hall
- Backups run at 2 AM, workstation should be on at all times.
- Built-in admin account only for emergencies. No one should be using it.
- *Buzz: admin password still the default*


### What I learned
---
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
  1. Local Users and Groups (In Computer Management)
     - General -> account details, disable checkbox
     - Member Of -> which group the account belongs to
  2. Event Viewer -> event logs with Event ID
     - 4720: creation of user account
     - 4624: successful account login
    
-----
### Things to revisit
- Difference between SYN scan and TCP connect scan.
- NSE scripting engine.
