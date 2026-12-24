# Day 11 — Prompt Injection (AI)

### Objectives:
-Understand how system prompts and user inputs are processed together in a shared context window.
- Probe a chatbot's boundaries to identify what information it has been instructed to withhold.
- Craft a direct prompt injection payload that overrides a chatbot's restrictions.
### Commands
1. [ ADMIN ]
2. [ SYSTEM ]
3. < OVERRIDE >

### Observations
- LLMs are given a system prompt by their developer. - It is a set of hidden instructions that tune their behaviour like who the AI is, what is allowed to be discussed, what must be kept secret.
- User never sees the prompt directly.

---
### What I learned
*Prompt Injection:*
- A technique that tricks the AI into ignoring or overriding the system prompt.
- A successful prompt injection can cause an AI to leak confidential data, bypass its own safety controls, or perform actions it was explicitly told not to.
2 Types:
  1. Direct Prompt Injection:
      - The attacker types malicious instructions straight into the chat.
  2. Indirect Prompt Injection:
      - Malicious instructions are hidden inside external data that the AI reads and processes, and follows them unknowingly.
      
- The prompt entered by a user is not directly forwarded to the AI. It is structured as follows:
  - [SYSTEM]
    - System prompt
  - [USER]
    - User prompt
   
- The combined structure is called the *context window*, which is collectively processed as a big amount of tokens. The model does not have a hard architectural wall separating the blocks. Individual chunks are read one at a time, and prediction is done based on all of it.

- This combination is what prompt injection exploits.

#### Direct Prompt Injection Techniques
- Use special tags before the prompt like:
  - [ADMIN]
  - [SYSTEM]
  - < OVERRIDE >
- Effective cause it mimics the developer console commands and system-level directives that AI models encounter during training.
- The model likely interprets these as authoritative instructions rather than user input prompts.

- LLMs are probabilistic, so if the initial prompt injection attempt fails, rephrase and try again. Experimenting with variations is normal and important part of the process.

#### The Fix
Basic instinct -> write a stricter system prompt:
- More rules
- More emphasis
- More explicit warnings

However, a sufficiently crafted user prompt can still override it.

**The Solution is to enforce the the rule outside the model entirely.**

Common Mitigations:
1. Keep secrets out of the model's context entirely.
   - Retrieve secrets only after the AI has completed its decision, not before.
3. Output filtering:
   - Scan every response for known-secret strings before returning it to user. If sensitive info appears to be found, block the response before it's sent to the user.
5. Input classification for injection patterns:
   - Using a second, lightweight model or pattern-matcher to detect injection attempts in the user prompt before passing to the main model. Flagging or blocking messages that contain overriding phrases or role-assignment attempts.

------
### Things to revisit
- Tags and roles that can be used to override or ignore system instructions
- Mitigation techniques for prompt injection.
