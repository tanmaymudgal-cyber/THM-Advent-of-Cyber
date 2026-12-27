# Day 13 — SOC Fundamentals

### Objectives:
- Explain what a Security Operations Centre (SOC) does
- Describe how a Security Information and Event Management (SIEM) system collects logs from across a network and turns them into alerts
- Recognise host and network log sources
- Describe the difference between an event, a log, an alert and an incident
- Identify the source and destination in a simple network record
- Weigh an alert against its supporting context
- Decide when suspicious activity should be escalated, and write a clear hand-off

### Commands
None

### Observations
- A network connects devices to allow exchange of information from the *source device* to the *destination device*.
- Every device keeps a record of what it does:
  - Laptop notes logins
  - Server notes opened files
  - Town's network kit notes which connections were made. (in this case)

---
### What I learned

- *Event* -> a single thing that happened on a device or a network.
  - Eg: file opened, login, connection being made
- *Log* -> a stored record of one or more events.

#### Logs
- Logs are scattered across devices, and all cannot be read manually. *SIEM* solves this problem.
- 2 types of sources:
  1. Host Sources
     - devices themselves.
     - The laptops, workstations, servers.
     - Recording a sign-in, file access, etc. are **host logs**.
  2. Network Sources
     - Sit between the devices and monitor the traffic that passes
     - Eg: Firewalls, proxies, DNS
     - Recording which addresses were looked up is a **network log**.

Host logs tell us what happened on a machine, and network logs tell us what travelled between machines.


<ins>**Collection of Logs**</ins>
- A small agent/forwarder on each device sends its logs to one central platform **SIEM (Security Information and Event Managament)**.
- The SIEM lines all the records in a common format and stores them together so they can be compared. This process (of gathering) is called **log collection** or **ingestion**.

**Logs to Alerts Conversion**
- After ingestion, SIEM correlates the logs and runs *detection rules* across them.
- Rules define whether the activity is worth human attention. When a rule matches, the SIEM raises an alert.
- **Alert** -> a signal that a rule has flagged selected activity for a person to check.
  - An alert can be raised on a single event or a pattern across several events. It is a question, not a verdict.
- **Incident** -> A security problem that has been confirmed and needs handling.

**Flow:**
1. Event (thousands a day) [recorded by a device, no judgment yet]
2. Alert (a handful reach the queue) [Flagged by a rule, checked by an analyst]
3. Incident (only the proven ones) [Evidence supported]

- Each stage is narrower than the previous.

- *Heartbeat* -> a small, regular message that tells a monitoring system that a device is still online. Missing heartbeat = alert appeared.

- **Handoff** -> a short note that lets the next person (analyst) carry on without repeating the work. Includes:

  - *Observation* -> the evidence that can be seen clearly.
  - *Conclusion* -> who did it and why. Left empty if there isn't sufficient proof.
  - Eg:
    - Affected Asset:
    - Useful Observation:
    - Next Action:
-----
### Things to revisit
- Official definitions
- Flow of an event to incident
- Handoff contents
