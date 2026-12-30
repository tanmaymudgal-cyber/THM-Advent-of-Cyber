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
  - A link in the email or on a website, when clicked, executes JavaScript code that copies a PowerShell command into the user's clipboard, and the text on the site/email provides instructions to execute it in PowerShell.

<ins>**Investigating LOTL**</ins>

- Event logs in Windows are stored in .evtx and contain *Sysmon* event logs.

<ins>Event Logs:</ins>
1. **Event ID = 1** -> Process Creation
2. **Event ID = 3** -> Network Connection Established
3. **Event ID = 11** -> File Created


- The event logs can help in knowing if any code reached out to the web (via URL) to grab a code file to run immediately.

- The script is handed to a command called **Invoke-Expression (IEX)** which runs everything straight from the computer's memory.

<ins>**Signals to look for**</ins>
1. **explorer.exe** spawning **powershell.exe**:
  - Looks legitimate, but means a copy-pasted command in *Win + R* window.

2. **-EncodedCommand / -enc / -ec:**
  - Obfuscates commands from log review and simple string-matching detections.

3. **-w hidden, -nop:**
  - Attacker hiding the window, keeping it silent and not letting the user see what's executing in the background.

4. **IEX (...).DownloadString(...):**
  - Fileless download and execution. Code never lands on the disk.


#### Downloading Files with LOLBins

- **update.ps1** -> fetches the second stage of the attack.
  - To do this, it uses another LOLBin **certutil.exe [certutil.exe -urlcache -split -f]**, which is a normal Windows tool meant for working with certificates, but it also happens to be able to download files using a parameter called **-urlcache**. Attackers like it cause the tool is already on the system and looks harmless, and rarely raises alarms.
 

<ins>Other Legitimate Tools That can Do Something Similar</ins>

- **bitsadmin.exe:**
    - A tool for managing background file transfers (like Windows updates), which can be told to download a file from a web address.

- **curl.exe:**
    - A legitimate download tool built into Windows, commonly used to grab files from websites.
 
- **mshta.exe:**
    - Designed to run HTML application files, but can fetch and execute content straight from a URL.



- While investigating a memory-only attack, a combination of fields like **parent process, arguments, and destination address** should be looked at to spot the attacker using a legitimate tool to download their malicious code.

#### Keeping Access Using LOLBins
- The attackers need to survive a reboot or a cleanup. This is called **persistence**, and to achieve this, they register a _scheduled task_, designed to blend in, disguised just like another admin tool.

- A scheduled task runs automatically when triggered (user login, computer start) or at a specific time.

- Windows & businesses use it harmlessly for backups, but attackers use it to relaunch their malware, even after a reboot or a kill.


<ins>Clues:</ins>
- **/tn WindowsUpdateCheck** -> task name, chosen to look boring and blend in with system processes.
- **/ru SYSTEM** -> runs the task as SYSTEM, the most powerful account on Windows.
- **/tr (task run)**


-----
### Things to revisit
- Memory-only attacks
- Windows event ID logs
- Downloading files, keeping access with LOLBins
