# PortSwigger Lab: Bypassing rate limits via race conditions

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Practitioner
- **Objective:** Exploit a race condition in the login rate-limiting mechanism to bypass the 3-attempt lockout and brute-force the password for the user `carlos`.

## Vulnerability Analysis
The application is vulnerable to a race condition (TOCTOU — Time-of-Check to Time-of-Use) in the login mechanism's rate-limiting logic. The server blocks an account after 3 consecutive failed login attempts.

However, the check of the failed-attempts counter and its increment are performed as two separate operations. Between reading the counter and writing the incremented value, a time window exists during which multiple parallel requests can read the same counter value (e.g., 0 failed attempts), all pass the rate-limit check, and all proceed to password verification. This allows an attacker to bypass the 3-attempt limit and brute-force the password in a single burst of parallel requests.

## Target (Initial State)
Before the attack:
- Target user: `carlos`
- Attacker session: logged in as `wiener` (credentials `wiener:peter`)
- Login endpoint: `POST /login`
- Rate limit: account locks after 3 failed attempts
- Password list: 30 common passwords provided by the lab

Each login request requires a valid CSRF token bound to the active session.

## Exploitation Steps
1. Logged in as `wiener` and obtained a valid CSRF token.
2. Configured Burp Suite Turbo Intruder to send 30 parallel POST requests to `/login`, each with `username=carlos` and a different password from the provided list.
3. Used the single-packet attack technique (`Engine.BURP2` with `concurrentConnections=30`) to release all requests simultaneously, minimizing the inter-request delay.
4. All 30 requests read "0 failed attempts" simultaneously. One request (with password `abc123`) matched the correct password and returned HTTP 302 with `Location: /my-account?id=carlos`.
5. The remaining 29 requests returned HTTP 200 with "Invalid username or password", but the rate limit never triggered because the counter was never incremented past 0 before the successful login.
6. Logged in as `carlos`, accessed the Admin panel, and deleted the user `carlos` to solve the lab.

## Evidence

### Turbo Intruder Attack (30 requests, row 15 with status 302)
![Turbo Intruder Attack](screenshots/03-turbo-intruder-attack.png)

### Successful 302 Response (password=abc123, Location: /my-account?id=carlos)
![Successful Response](screenshots/04-successful-response.png)

### Lab Solved
![Lab Solved](screenshots/05-lab-solved.png)

## Mitigation
To fix the vulnerability, the check-and-increment of the failed-attempts counter must be made atomic at the database level.

1. **Atomic UPDATE:** Replace the separate `SELECT` + `UPDATE` pattern with a single atomic `UPDATE` statement:
   ```sql
   UPDATE users
   SET failed_attempts = failed_attempts + 1
   WHERE username = ? AND failed_attempts < 3;
   ```
2. **Row-level Lock:** The DBMS acquires a row-level lock during the `UPDATE`, serializing concurrent requests. Only the first 3 requests succeed in incrementing the counter. All subsequent requests see `rows_affected == 0` and are rejected before password verification.
3. **Time-based Reset:** Add a time-based reset of the counter (e.g., `failed_attempts_window = NOW() - INTERVAL 15 MINUTE`) so that legitimate users are not permanently locked out, while still preventing rapid brute-force bursts.