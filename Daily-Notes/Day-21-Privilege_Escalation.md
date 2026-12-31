# Day 21 — Privilege Escalation

### Objectives:
- What privilege escalation is, and why a low-privilege foothold isn't the same as controlling a machine
- How trusted, privileged Linux components can become the route to root
- How to enumerate a machine to find and confirm a weakness before exploiting it
- How to escalate from an ordinary user to root, verify it, and understand the defense

### Commands

### Observations
-  **PwnKit (CVE-2021-4034)**, a bug in pkexec, part of the polkit toolkit, which ships by default on every major Linux distribution and quietly runs with full administrator power. Any ordinary user could turn it into complete control of the machine, and the flaw had been sitting there, in those default installs, since 2009.

-   **Baron Samedit (CVE-2021-3156)**, disclosed in 2021, abused the very command people trust to safely run things as an administrator: **sudo**.

-   A flaw in how sudo parsed its arguments let almost any local user, even accounts with no special rights at all, become root without a password. Like PwnKit, it had been hiding for years inside a default, trusted component.



 - **Unprivileged Account** is called a foothold. 
---
### What I learned

- **Privilege Escalation:**
   -  It is the act of moving from a lower-permission account to a higher-permission one by abusing a flaw or a leftover misconfiguration. Local privilege escalation means climbing that ladder on a machine we are already on.
   - 2 Directions:
       1. **Vertical Privilege Escalation:**
            - Straight up, from an ordinary account to the admin account on the very same machine
         
       2. **Horizontal Privilege Escalation:**
    
   - At the top of that ladder sits root, the all-powerful Linux account. Root carries user ID 0 (UID 0), and it can read, write, or run anything on the machine with no restrictions.

#### SUID Mechanism:
- Most compromises are a forgotten shortcut.
- SUID is a normal and necessary Linux feature.
- Normally, a program runs with the privileges of the person who launched it. The SUID (set user ID) bit changes that. When it is set on a program, the program runs with the privileges of the file's owner instead. You can spot it in a file listing:


**$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 Mar 23  2024 /usr/bin/passwd**

- The **s** is where you would normally expect an **x**. That single letter means SUID is set.
- Because **/usr/bin/passwd** is owned by root, any user who runs it briefly gains root's power, just long enough to update their password file. This is deliberate and safe here. It becomes dangerous when a program with the SUID bit can be tricked into running arbitrary commands, because then anyone who runs it becomes root.


- **-rwsr-xr-x** -> A lowercase **s** means the SUID bit is set and the file is executable.



- _The route to root was not an exotic kernel exploit. It was a trusted, everyday tool with a hidden flaw. Attackers rarely break down walls; they find the door someone left unlocked_


- Experienced attackers enumerate first, meaning they gather facts about the machine before touching anything. **You cannot pick the right key until you know the shape of the lock.**



<ins>Enumeration:</ins>
- **id** -> answers " who am I right now? " with **uid, gid, groups**

- **sudo --version** -> _CVE-2025-32463_ affects sudo versions 1.9.14 till 1.9.17.

- **sudo -l** -> lists the commands the account is permitted to run as root.



<ins>**CVE-2025-32463**</ins>
- Picture sudo as a security guard checking ID at a restricted door. This particular guard has a bad habit: he starts reading your paperwork while you are still walking through the doorway, before he has actually confirmed you are allowed in. Hand him a stack of paperwork you wrote yourself, with an instruction buried inside that reads "give this person the master key," and because he is still holding that key while he reads, he follows the instruction before he ever reaches the part where he should have turned you away. That ordering mistake, checking too late, is exactly what CVE-2025-32463 abuses.
- sudo is itself a **SUID-root binary**. It is owned by root and carries the set user ID bit, which is exactly why a flaw in sudo's own logic can hand out root access.
- The abused option is **--chroot**, short form **-R**.
  - Normally --chroot tells sudo to treat a named directory as the fake root of the filesystem.
  - The flaw is one of ordering: sudo resolves paths inside that user-controlled fake root before it checks the sudoers policy that should authorize the request.
  - An attacker builds a fake root directory, then plants a malicious **nsswitch.conf** inside it. That file normally lives in **/etc** and tells the system where to look up _users, groups, and hosts_.
  - The rogue copy points those lookups at an attacker-supplied shared object. When sudo resolves paths against the fake root, it loads that library as root and runs the attacker's code. No sudoers entry required, which is why the sudo -l refusal above is irrelevant.


- The sudo maintainers patched this in release **1.9.17p1**


#### <ins>Exploit</ins>
- **library.c** -> only job is one function marked as a **constructor**, meaning it runs automatically the instant the library is loaded, before any other code gets a chance to run. That function calls **setreuid(0,0)** and **setregid(0,0)** to become root, then launches **/bin/bash**.
- **exploit.sh** stages the trap around it:
  1. It creates a scratch directory and builds a fake root inside it, copying **/etc/group** in so group lookups keep resolving normally.
  2. It plants a malicious **nsswitch.conf** in that fake root that tells the system to look up passwords from a directory we own.
  3. It compiles **library.c** into a rogue shared object named to match that lookup.
  4. It fires the trigger: **sudo -R woot woot**, pointing sudo's chroot resolution at our fake root so it loads that rogue library, and its constructor runs with root's privileges.








-----
### Things to revisit
- CVEs to exploit sudo
- How sudo works
- How to exploit sudo
