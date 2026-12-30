# Day 19 — Offensive Fundamentals

### Objectives:
- Identify the goal, scope and stop condition in an assessment brief
- Build an attack path from evidence instead of guesses
- Use the smallest reversible action needed to prove risk, then restore and stop



### Commands

### Observations
- An authorised security test carries written permission from the owner of the systems being tested, and without it the very same actions would be a crime, however skilled the person performing them.

- 3 parts of the brief matter most:
    - The **goal** states what the owner wants tested.
    - The **scope** states which systems and actions are allowed, and which are forbidden.
    - The **stop condition** states when the tester must stop, even when they could keep going.

---
### What I learned

<ins>Steps of Pentesting:</ins>
1. **Confirm Permission:**
  - Establish who authorised the work, which systems are in scope and which actions are forbidden. Where permission is missing or unclear, do not begin.
2. **Define the Goal:**
  - Turn the brief into one precise question. 
3. **Gather Information:**
  - Carry out reconnaissance by reviewing what the assessment supplied before testing anything.
4. **Build and test a path** [in loop with step 3]:
  - Choose the smallest safe action that answers the current question, then read the evidence before deciding what follows. Step 3 decides what the new question is.
5. **Prove Impact Safely:**
  - Demonstrate the risk using the least harmful and most reversible action the brief allows.
6. **Restore, Stop, & Report:**
  - Return the system to its original state, stop once the agreed proof exists, and tell the owner what the evidence supports.
    - The test should be **reversible** (the tester can return the system to its previous state) and **proportionate** (the effect is no larger than the evidence requires).

- Every action taken should either answer a real question or move us closer to proving it. An action that does neither is wasted effort and added risk.



Testing only becomes useful when the owner can see what was demonstrated and what to do about it. A concise security finding usually carries five parts:

- **Finding:** the weakness or behaviour that was demonstrated.
- **Evidence:** the observation that supports it.
- **Impact:** what could happen if the weakness were misused.
- **Recommendation:** a practical action that would reduce the risk.
- **Limitation:** what the assessment did not test or prove.






-----
### Things to revisit
- Report Generation and permissions for EHPT.
