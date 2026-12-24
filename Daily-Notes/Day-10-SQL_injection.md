# Day 10 — SQL Injection (Web)

### Objectives:
- Understand what an authentication bypass is and why login pages are prime targets
- Understand what SQL injection is and why it's dangerous
- Bypass a login using a basic SQL injection payload
- Understand how parameterised queries prevent SQL injection
### Commands
' OR 1=1 --

### Observations
- All the important data and controls are protected behind a login.
- Attackers use authentication bypass techniques to get in anyway
- High payoff when the attacker slips by an admin account. Therefore, *Authentication Failures* is in the OWASP Top 10 list.
---
### What I learned
- Many ways to sneak past authentication:
  - Default/Weak Credentials
    - admin / admin, not changing the defaults
  - Logic Flaws
    - Page forgetting to check the login status, or tampering with the value [isAdmin=true], on its way to the server
  - Session & Token tricks
    - Guessing, replaying, forging the cookie or token the app uses to remember you.
  - SQL Injection
    - Using inputs in the login form that rewrites the database queries behind it.
   
#### SQL Injection
- To talk to their databases, web apps use SQL (Structured Query Language)
- Typically, the web apps directly drops the credentials input into the query.
  - Eg: SELECT * FROM users WHERE username = '[username input]' AND password = '[password input]';
  - If the database finds a matching row, the user is allowed in.
 
- *Trouble* -> no sanitising the input.
  - Attacker uses his own SQL to rewrite what the query actually does.
 
**Example Query:**
- Normal usage for the query: SELECT * FROM users WHERE username = ' mcskidy ' AND password = ' letmein ';
- Input rewrite:
  - ' OR 1=1 --
  - SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';

  - Dissection:
  1. username = ' ' is closed off early using the (') in the input. Makes it an empty string.
  2. OR 1=1 -> 1=1 is always true [*tautology*] & OR makes the whole condition true, regardless of the credentials input.
  3. -- ' AND password = ' ' -> -- is an SQL comment, so that the database throws away everything after it [including the password check]

  - Instead of "find the user whose username and password both match", the query now reads as "find any user where the username is empty or where 1=1", and since 1=1 is always true, that matches every row in the table.
  - The web app sees rows come back and assumes that the credentials are valid.


#### Solution - Parameterised Queries
- Parameterised queries are also known as prepared statements.
- User input is always treated as data, and never as executable SQL code.

------
### Things to revisit
- Manufacturing SQL scripts to manipulate the background queries.
- Parameterised queries
