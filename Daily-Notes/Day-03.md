# Day 03 — Gone Phishing

### Objectives:
- Understand phishing, email red flags and how to verify if the email is legitimate.


### Commands
None

### Observations
- SOC headquarters sit at wareville.thm
- Personalised phishing email, offering a fully paid December off to the whole town.

---
### What I learned

- Google & Facebook were targeted between 2013 and 2015 -> Business Emain COmpromise -> $120 Million
- Phishing is tricking the user into doing something the attacker wants like clicking a link, typing a password, approving a payment.
  - Does not fight the firewall or crack codes.
  - Targets trusting humans (social engineering)

- **Common Levers:**
  - Authority
  - Tempting offer
  - Urgency

- AI has now enabled attackers to generate thousands of personlised emails with one click, rather than sending the same generic email to a thousand users, attackers personlise the email.

**Campaign Lifecycle:**
1. Pick the target -> can be a group of people/employees
2. Build the bait -> free holiday, free iphone
3. Send it from a lookalike email address
4. Hook -> the users click the link
5. Exploit -> login credentials stolen, malware downloaded


#### 5 Red Flags in Emails:
1. Real sender vs display name mismatch
2. Lookalike domains -> wareville.thm vs wareviIle.thm, wareville-hr.thm, warevile.thm
3. Masked links -> the blue text can point anywhere
4. Urgency & pressure -> designed to stop thinking, real organisations rarely do this.
5. Generic greetings -> "Dear customer" means thousands of people potentially received the same email.
   

#### Checking the link before clicking:
- On a desktop, hover the mouse -> address revealed in the bottom corner
- On a mobile, long press the link -> opens it in a pop-up
- If the request is unexpected, confirm via second channel
  
-----
### Things to revisit
- The red flags to look for in any email.
