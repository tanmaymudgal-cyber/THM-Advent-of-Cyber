# Day 12 — Race Conditions (Web)

### Objectives:
- Explain how race conditions occur when concurrent requests access and modify the same backend state.
- Identify the sensitive web request responsible for issuing an investigation token.
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.
### Commands
1. 
### Observations
- Race Condition -> concurrent requests can pass the same validation before the system updates its state, allowing multiple executions of an operation meant to be executed once.
---
### What I learned
- Race Condition:
  - Multiple requests interact with the same resource before the application finishes updating its state.
  - In a web application, this involves checking whether an action is allowed, acting, and then recording the state change.
  - Each step may appear correct in isolation, but timing between them can allow an action that should happen only once to occur multiple times.

- When the ' issue token' button is clicked in the frontend, the browser sends a request to the backend. The request tells the server to perform the token-generation process.

  - Example: POST /api/reports/12/issue-token
    - POST -> tells the server to perform an action that may change application data
    - /api/reports/12/issue-token -> identifies the token-generation endpoint
    - The response contains the newly generated token, only one token generated.
 
**Sending Concurrent requests:**

import concurrent.futures
import requests

URL = "http://10.49.187.225/api/reports/12/issue-token"

def issue_token():
    response = requests.post(URL)
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10)))

for result in results:
    print(result)

- The script generates 10 requests at a time.


#### Mitigation:
- One report can have only 1 valid token generated.

1. Atomic Operations:
   - Handle validation and state changes as a single indivisible operation, preventing other requests from interfering between these steps.
2. Database Locking:
   - Coordinate concurrent access to prevent multiple requests from processing the same report simultaneously.
3. Transactions & Uniqueness Constraints:
   - Maintain consistent database records and enforce the one-token-per-report rule.
4. Idempotency Controls:
   - Ensure that repeated requests for the same logical operation do not generate additional tokens.
  

------
### Things to revisit
- Main reason behind a race condition
- Race condition mitigation
