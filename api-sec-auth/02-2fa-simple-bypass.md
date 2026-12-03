# PortSwigger Lab: 2FA simple bypass

## Lab Description
Platform: PortSwigger Web Security Academy
Difficulty: Apprentice
Objective: Bypass the two-factor authentication and access Carlos's account page. Given credentials: wiener:peter; victim's credentials: carlos:montoya.

## Vulnerability Analysis
The lab's two-factor authentication is vulnerable to a simple bypass.
The application marks the session as fully authenticated immediately after the first factor (username and password) is verified, before the 2FA code is checked.
The verification page `/login2` is only a redirect: the server does not enforce completion of the second factor before granting access to protected routes such as `/my-account`.
As a result, an attacker who knows the victim's password can skip the 2FA step entirely.

## Exploitation Steps
1. Logged in to `/login` with the victim's credentials `carlos:montoya`.
2. The application accepted the password and redirected the session to the 2FA verification page `/login2`.
3. Without entering any 2FA code, navigated directly to `/my-account` in the same browser session.
4. The server treated the session as already authenticated and returned Carlos's account page, solving the lab.

## Evidence

### 2FA Bypass & Lab Solved
Direct navigation to `/my-account` without a 2FA code grants access to Carlos's account.
![Account page accessed without 2FA code — lab solved](screenshots/04-bypass-solved.png)

## Mitigation
Enforce the authentication state on the server side: protected endpoints must verify that all MFA steps are completed before serving content.
The session should be marked fully authenticated only after successful 2FA verification; until then, requests to protected routes must be rejected or redirected to the verification page.