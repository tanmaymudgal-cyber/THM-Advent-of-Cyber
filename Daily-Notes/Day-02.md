# Day 02 — Password Security

### Objectives:
- Understanding:
  - what makes a password truly strong.
  - best practices
  - password managers & MFA

### Commands
None

### Observations
- Dozens of SOC alerts:
  - Main alert focus -> unauthorised access confirmed [town's gfit-tracking system]
- Common attribute in all the compromised accounts -> terrible passwords.
  1. Elf Frosty's account -> snowflake123
  2. Elf Jingle -> santa
  3. Elf Tinsel -> wareville1
 
- Guessing Elf Maya's password by tracking her social media:
  - Likes Coco
  - Age 32
  - Likes Tigers team
  - Sunsets, Bristol
  - *Match: C0co1994*
 
- Guessing Elf Jake's password:
  - Bessie (Mustang's name, bought 4 days back)
  - Moved to Denver recently
  - Graduated in 2015
  - Likes Nickels band
  - Likes Friday pizza night
  - **Possible Passwords:**
    - Bessie2026
    - Bessie26
    - Jake2015
    - GoNickels
    - Nickelsforever
    - Denver26
   
- Guessing Elf Priya's password:
  - Visited Bali 2 weeks back
  - Likes biking
  - Likes wine, and friends (girls)
  - married in 2019
  - pet name -> Milo
   
- Guessing Elf Tom's password:
  - Gaming
  - New job
  - MOvies
  - 2011 champs
  - coffee
---
### What I learned

- Weak password: a password that can be easily guessed, cracked or found out with minimal effort.
- Examples of weak passwords:
  1. Simple numeric pattern [#1 most common globally] -> 123456, 2468
  2. A dictionary word (appears on every attacker's list) -> password
  3. Firstname and birth year (can be easily guessed using social media data)
  4. Keyboard walk patterns -> qwerty
  5. Common phrases [top 20 leaked passwords every year] -> iloveyou
  6. Pet name + a number -> Fluffy99
 
- How attackers get hold of passwords:
  - Brute force:
    - tries every character combination systematically
    - Exploits short passwords with limited character variety
   
  - Dictionary attack:
    - Tests a pre-built list of common words, phrases, and leaked passwords
    - Exploits dictionary words, common and predictable patterns
   
  - Credential stuffing:
    - Reuses stolen username/password pairs across multiple services
    - Exploits reuse of passwords across accounts

#### Building strong passwords:
3 attributes:
1. Length -> min. 16 characters
2. Complexity -> Mix of characters (lower/upper case, numbers, special char)
3. Uniqueness -> No reusing passwords

#### Password Managers:
- A password manager is a secure vault which creates and stores unique, random password for every account.
- We need to remember only the *master password*
- Benefits:
  - Reduced reuse
  - Autofill
  - Stronger passwords
  - Increased security
  - Convenient
 
- Examples: 1Password (stores on cloud), KeePass (stores offline on machine)

  #### MFA (Multi-Factor Authentication)
- Credentials can be leaked via phishing sites built to look identical to the real ones. Advantage of password complexity disappears then.
- MFA solves this by asking you to prove yourself using 1 or more factors:
  - Something you know -> password, PIN
  - Something you have -> your phone, authenticator app, hardware key
  - Something you are -> fingerprint, face
    
-----
### Things to revisit
- Password managers
- MFA
