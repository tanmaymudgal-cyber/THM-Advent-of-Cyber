# Day 18 — Living Off The Land

### Objectives:
- Understand what Living Off the Land (LOTL) is and why attackers abuse trusted Windows tools (LOLBins) instead of custom malware.
- Learn why LOTL attacks evade traditional antivirus and blend into normal admin activity.
- Analyze Sysmon logs to reconstruct a fileless attack chain from execution to download to persistence.
### Commands

### Observations
- LOTL (Living Off The Land):
  - Using the pre-installed, legitimate, trusted OS processes (called **LOLBins** *[Living Off the Land Binaries]*) to execute malicious code, move inside networks, or exfiltrate data, instead of bringing in new malware.
  - A quiet and patient tradecraft

---
### What I learned

- LOTL works very well against defenses because:
  - Microsoft, the **trusted vendor**, digitally signs the process, which can lure the defenders into thinking that it is fully legitimate.
  - Traditional antiviruses look for known bad files, not known good tools being misused.
  - The activity blends into normal admin noise. The same tools are used by system admins for legitimate work
  - It leaves less forensic residue. No new executable to reverse-engineer, especially in the case of fileless/memory-onl attacks.

- Detection: Shifted from " is this file bad? " to " is this an abnormal use of the tools? "

- **LOLBAS project** -> Windows processes with documented abuse potential. For Unix/Linux, **GTFOBins**

#### LOTL Execution
- Starts with phishing, most commonly.
- Eg (**ClickFix:** fake captcha with a paste-and-run ):
  - A link in the email or on a website, when clicked, executes a JavaScript code that copies a Powershell command into the user's clipboard, and the text on the site/email provides instructions to execute it in PowerShell.

<ins>**Investigating LOTL**</ins>

- Event logs in Windows are stored in .evtx, and contain *Sysmon* event logs.

- The event logs can help in knowing if any code reached out to the web (via URL) to grab a code file to run immediately.

- The script is handed to a command called **Invoke-Expression (IEX)** which runs everything straight from the computer's memory.





-----
### Things to revisit
- 
