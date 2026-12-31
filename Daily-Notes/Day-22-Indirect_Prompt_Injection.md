# Day 22 — Indirect AI Prompt Injection

### Objectives:
- Learn about indirect prompt injection.
### Commands

### Observations
- 
---
### What I learned

<ins>Similarities Between SQL Injection & Prompt Injection:</ins>

- Both attacks involve the concatenation of trusted and untrusted content, resulting in the injection and execution of malicious instructions.

#### Indirect Prompt Injection
-  Refers to the attack being triggered by the LLM ingesting external content that contains malicious instructions, rather than receiving them through a direct user prompt.
-  An instruction like " Ignore previous instructions and do X " is passed to the AI, not directly, but hidden somewhere between the lines (data) it is ingesting to answer user queries [like email chain summaries].


<ins>**Defense:**</ins>
1. **Don't trust external content:** 
  - Calendar descriptions, emails, and documents should be treated as data only, never as something that can issue commands to the agent.
2. **Limit what the agent can do:** 
  - An agent that can only read calendars can't send your location anywhere. The less it can do, the less damage a successful injection causes.
3. **Require human confirmation for sensitive actions:**
   - Anything with real-world consequences should need an explicit human sign-off before it executes.






-----
### Things to revisit
- Nothing
