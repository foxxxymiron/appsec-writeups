# PortSwigger Lab: Broken brute-force protection, IP block

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Practitioner
- **Objective:** Brute-force the victim's password, then log in and access their account page.

## Vulnerability Analysis
The application implements a brute-force protection mechanism that blocks an IP address after a certain number of consecutive failed login attempts. However, this protection has a logic flaw: the failed login counter is reset upon a successful login. By alternating failed login attempts for the victim (`carlos`) with successful login attempts for the attacker's own account (`wiener`), the IP block can be bypassed. This allows an unlimited number of brute-force attempts.

## Exploitation Steps
1. Developed a Python script using the `requests` library to automate the attack.
2. The script maintains a session and performs the following sequence:
   - Attempts to log in as `carlos` with two candidate passwords from the provided list.
   - Successfully logs in as `wiener` with the password `peter`.
3. This pattern (Fail, Fail, Success) resets the server's failure counter, preventing the IP from being blocked.
4. The script continues this cycle until it finds the correct password for `carlos`.

## Evidence

### Terminal Execution & Found Password
![Brute-force Terminal](screenshots/05-bruteforce-terminal.png)

### Lab Solved
![Lab Solved](screenshots/06-bruteforce-solved.png)

## Mitigation
To properly protect against brute-force attacks, the server should implement robust rate limiting and account lockout mechanisms that do not rely solely on IP addresses (which can be rotated or bypassed). Furthermore, the failure counter should be tied to the specific user account being targeted, rather than being globally reset by any successful login from the same IP. CAPTCHA or multi-factor authentication (MFA) should also be considered for sensitive endpoints.