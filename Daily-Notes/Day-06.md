# Day 06 — LLM Fundamentals

### Objectives:
- Explain how a large language model generates text
- Define the concept of next-token prediction
- Use an LLM for security research and email analysis


---
### What I learned

- **How LLMs Generate Text:**
  - These models are trained on billions of sentences -> recognise patterns
  - Each next word is chosen because it is the most likely, given everything that came before it.
 
  - **Next-Token Prediction:**
    - 1 token ~1 word (short words can share a token, longer words may split into 2 or 3)
    1. The model reads everything before it and picks the most probable next token.
    2. Adds that token to the sentence
    3. Reads the entire sentence again, and the cycle repeats

- **Transformer:**
  - LLMs are built on an architecture called *transformer*.
  - It reads the whole input at once, instead of older left to right.
  - Considers every word's relation to every other word simultaneously
 
- **Hallucination:**
  - LLMs can cause mistakes, because they look for patterns, not concrete data. An LLM can modify some text based on the next-token prediction it learnt instead of the original sentence provided to it.


#### LLM for email analysis:
- LLMs are applied to a wide variety of security tasks -> support research, automate routine tasks
- 

-----
### Things to revisit
- Multi-stage prompting
