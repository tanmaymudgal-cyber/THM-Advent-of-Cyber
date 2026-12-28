# Day 16 — Log Analysis

### Objectives:
- Understand what SSH is and how remote authentication works
- Learn how attackers perform password brute-force attacks against SSH services
- Recognise brute-force activity inside authentication logs
- Understand how to defend SSH servers against password attacks
### Commands
SSH

### Observations
- 
---
### What I learned

- SSH is a protocol that lets users connect to remote computers securely over a network.
- SSH is used by system administrators every day to manage servers, update software, transfer files, and troubleshoot machines without physically being in front of them.
- When someone connects via SSH, proof of identity (Authentication) is asked by the server. If the credentials provided by the user are matched, access is granted. Else, login is rejected.

<ins>Working of SSH</ins>
1. Connection: A user connects to the SSH service running on a server
2. Username: The account name to be accessed is provided by the user.
3. Password: The user provides the password to prove they own the account.
4. Verification: SSH checks whether the credentials are valid
5. Access: A successful login creates a remote shell session


*Syntax of setting up SSH on Linux:*
- ssh username@server_ip
- Enter the password
- Access gained


#### Password vs Key Authentication
- SSH can use different methods for authentication of the users.
- 2 common types:
  1. <ins>Password Authentication:</ins>
     - Relies on a phrase remembered by the owner.
     - Poses a problem: passwords can be guessed or brute-forced.
     - Simple and easy to deploy
  2. <ins>SSH Key Authentication:</ins>
     - User proves their identity using a pair of cryptographic keys
     - A **private key kept secret by the user** and a **public key stored on the server.**
     - Much harder to crack as the private key cannot be guessed.
     - <ins>Syntax for key authentication:</ins>
         - _ssh -i id_rsa.pem username@server_ip_
           - **-i** tells the ssh client which private key file to use.
          
     -  Strong cryptographic protection but requires careful key management.


#### Brute-Force Attack
- The technique of repeatedly trying passwords until the correct one is found.
- Extremely effective against weak passwords like *password123*, *welcome1*

<ins>**SSH Bruteforce**</ins>
An attacker needs 3 things while performing an SSH brute-force attack:
- The **target server:** The IP address or the hostname running the SSH service.
- The **username:** The account they want to access
- A **list of possible passwords:** A collection of common or stolen passwords to test


<ins>Flow:</ins>
1. Find SSH: Finds a server with an exposed SSH
2. Choose a username: identifies a username to target
3. Try passwords: Manually or via automation tools
4. Find a match: Successful password match provides access.


<ins>**Manual Password Guessing**</ins>
- Slow and unrealistic when 100s of passwords are to be tried.

<ins>**Automated Password Guessing**</ins>
- One of the most common tools used for ssh password brute-force testing is **hydra**.
- It is a fast login cracker that supports various network services, including SSH, FTP, HTTP, etc.
- Used by pentesters to check for weak passwords.
- <ins>Syntax:</ins>
  - hydra -l username -P passwords.txt ssh://server_ip
    - **-l** -> Username to test
    - **-P** -> file containing the password guesses
    - **ssh://** -> the service being tested
    - **server_ip** -> target machine address
 
- Brute-force attacks don't break encryption or bypass SSH security. They succeed when the account protection is weak enough to be broken into by repeatedly guessing the passwords.
- Success of a brute-force attack depends on:
  - **Password Strength:** Short and common are easier to guess
  - **Password Reuse:** A leaked password from another service may work on SSH
  - **Available Information:** Knowing the usernames or some organisation info helps to narrow down the guesses
  - **Automation:** Tools like hydra can perform thousands of guess login attempts much faster than manually.


#### Authentication Logs
- When someone attempts to connect to a Linux server via SSH, the server records important info regarding them. These records are called **Authentication logs**.

- They contain info about failed password attempts, successful logins, invalid usernames, and other authentication-related events.

- These logs are like a security camera. They do not do anything to stop the attacker, but provide evidence on what actually happened and can reveal suspicious behaviour.

- Stored in **/var/log/auth.log** on many Linux systems, which is regularly reviewed during an investigation of a suspicious login.

<ins>**Spotting Brute-Force Behaviour**</ins>
- A single failed login is not unusual, but hundreds of failed login attempts are.
- Patterns noticed by defenders during a brute-force attack:
  1. The same IP address making many login attempts
  2. Repeated attempts against the same username
  3. Attempts against many different usernames
  4. A successful login after many failures



<ins>Filtering the Logs</ins>
- Authentication logs can contain thousands of lines, which can be difficult to read manually. Therefore, investigators use command-line tools to search for useful info:
  1. **grep** -> searches and displays the lines that match the specific keyword.
     - Eg: grep " Failed password " /var/log/auth.log
     - Defenders use it to find the failed and successful attempts, and to find out whether the attacker eventually succeeded.
     - May not provide the same visibility if keys are used instead of passwords.
 



-----
### Things to revisit
- SSH connection flow
- Types of Authentication
- Brute-forcing SSH
- Spotting a brute-force attack
