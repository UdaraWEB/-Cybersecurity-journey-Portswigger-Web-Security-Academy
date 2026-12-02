# Lab: Broken brute-force protection, IP block

---

##  How to Solve

### 1. Recon & Identifying the Flaw
* Attempted to log in with invalid credentials multiple times. After **3 consecutive failed attempts**, the application temporarily blocked the IP address.
* Tested the behavior by submitting 2 failed login attempts followed by a valid login (`wiener:peter`).
* **Vulnerability Discovered:** A successful login from the same IP address completely **resets the failed login attempt counter back to `0`**, regardless of which account was targeted previously.

### 2. Configuring Burp Suite Intruder
1. Captured a `POST /login` request in **Burp Proxy** and sent it to **Burp Intruder**.
2. Set the attack type to **Pitchfork** and highlighted both the `username` and `password` parameter values as payload positions.
3. Navigated to the **Resource pool** tab and configured **Maximum concurrent requests** to `1`. *(This ensures requests are sent sequentially rather than concurrently, maintaining the exact reset order).*

### 3. Preparing the Payloads
To bypass the IP block across all 150 candidate passwords, I interleaved my valid credentials (`wiener:peter`) before every brute-force attempt against `carlos`:

* **Payload Set 1 (Usernames - 300 lines total):**
  Alternated `wiener` and `carlos` 150 times:
  ```text
  wiener
  carlos
  wiener
  carlos
  ...
  ```

* **Payload Set 2 (Passwords - 300 lines total):**
  Inserted `peter` before each of the 150 candidate passwords:
  ```text
  peter
  <candidate_password_1>
  peter
  <candidate_password_2>
  ...
  ```

### 4. Execution & Exploitation
1. Started the Intruder attack.
2. Filtered out responses with a `200 OK` status code to isolate successful redirects (`302 Found`).
3. Identified a `302` response for the user `carlos` with the password **`football`**.
4. Logged in as `carlos:football` to complete the lab.

---

##  What I Learned

* **Flawed Rate-Limiting Logic:** Relying solely on IP-based tracking for brute-force protection is ineffective if a successful login globally resets the counter for that IP address. Attackers with at least one valid account can abuse this logic to reset their attempt limit indefinitely.
* **Proper Remediation:** Failed login counters should be tracked per **username/account** (in addition to IP-based rate limiting). A successful login to Account A must never clear or reset the failed attempt counter for Account B.
* **Sequential Intruder Attacks:** When exploiting stateful logic flaws (like counter resets), configuring Burp Intruder's Resource Pool to a single thread (`Maximum concurrent requests = 1`) is critical so race conditions do not break the intended request sequence.
