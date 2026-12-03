# PortSwigger Lab: 2FA bypass using a brute-force attack

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Expert
- **Objective:** Exploit a flawed Two-Factor Authentication (2FA) implementation to brute-force the verification code and gain access to the victim's (Carlos) account page.

## Vulnerability Analysis
The application is vulnerable to a brute-force attack on the 2FA verification code due to two critical design flaws:
1. **Short Code Length:** The 2FA code consists of only 4 digits (0000–9999), resulting in a small keyspace of just 10,000 possible combinations.
2. **Lack of Rate Limiting / Lockout:** The server does not block the IP or the user account after multiple failed 2FA attempts. 
3. **Session Reset on Failure:** When an incorrect code is submitted, the server invalidates the current session and redirects the user back to the login page. However, because the server generates a *new* random code upon every successful login, the only way to effectively brute-force is to re-authenticate (obtain a new session and CSRF token) for *each* attempt.

## Target (Initial State)
We already possess valid credentials for the victim:
- **Username:** `carlos`
- **Password:** `montoya`

By logging in manually, we observed that a 4-digit MFA code is required. Attempting an incorrect code invalidates the session, confirming the behavior described above.

## Exploitation Steps

### 1. Automating the Attack with Python
Standard Burp Intruder macros were too slow and cumbersome to configure for this specific session-reset behavior. Instead, a custom Python script using the `requests` library was developed to handle the entire authentication cycle for every code attempt.

### 2. Script Logic
For every code from `0000` to `9999`, the script performs the following steps:
1. `GET /login` — Fetch the login page and extract the initial CSRF token.
2. `POST /login` — Submit `carlos:montoya` credentials. The server responds with a `302` redirect to `/login2` and sets a new session cookie.
3. `GET /login2` — Fetch the 2FA page and extract the new CSRF token associated with the session.
4. `POST /login2` — Submit the current guess for the `mfa-code` parameter.
5. **Analysis:** If the response is a `302` redirect with a `Location` header pointing to `/my-account`, the code is correct. Otherwise, the script loops to the next code.

### 3. Parallelization and Optimization
Because the server enforces a rate limit (returning `429 Too Many Requests` if hit too fast), the script was adjusted to handle `429` errors gracefully (by sleeping for 2 seconds). To speed up the "guessing" process, **multiple instances of the script** were launched in parallel terminals. A file-marker mechanism (`success.txt`) was implemented: the script that finds the correct code creates the file, and all other parallel scripts detect it and terminate instantly to avoid IP bans.

### 4. Execution
The parallel scripts ran successfully. After approximately 768 attempts, the script outputted:
`[+] УСПЕХ! Код: 0767 (Попытка 768, Время: 1170.8 сек)`

The code `0767` was then immediately entered into the browser's 2FA prompt (associated with our logged-in session), successfully completing the login process.

## Evidence

### 1. Correct 2FA Code Found by the Script
![Terminal Output](screenshots/04-terminal-success.png)

### 2. Lab Solved
![Lab Solved](screenshots/04-lab-solved.png)

## Mitigation
To secure the 2FA implementation, the following measures should be implemented:

1. **Strict Rate Limiting:** Implement aggressive rate limiting and account lockout mechanisms. For example, after 3-5 failed attempts, the user should be locked out for a specific period (e.g., 15 minutes) or required to solve a CAPTCHA.
2. **Longer Code Length:** Increase the length of the 2FA code (e.g., 6 to 8 digits) to exponentially expand the keyspace, making brute-force statistically unfeasible.
3. **Session Invalidation on Failure:** While the application currently resets the session on failure (which is good), it should also track failed attempts *across* sessions for a specific user account. Currently, an attacker can reset their session infinitely without penalty.
4. **Do Not Reset the Code:** The 2FA code should remain static for the duration of its lifespan (e.g., 30 seconds) tied to the user, rather than being regenerated upon every login attempt. This prevents the "guessing" scenario but requires rate limiting to prevent a standard brute-force.