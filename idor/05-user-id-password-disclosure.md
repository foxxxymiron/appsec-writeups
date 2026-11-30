# PortSwigger Lab: User ID controlled by request parameter with password disclosure

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Objective:** Retrieve the administrator's password, then use it to delete the user `carlos`. The lab has a user account page that contains the current user's existing password, prefilled in a masked input.

## Vulnerability Analysis
The application is vulnerable to horizontal privilege escalation (IDOR) combined with password disclosure. The user account page determines which user's data to display based on a client-controlled parameter (`id`) in the URL.

The root cause is twofold:
1. The server does not verify that the requested user ID belongs to the authenticated session user.
2. The account page includes the user's existing password in the HTML source, prefilled in a masked input field.

An attacker can change the `id` parameter to `administrator`, retrieve the administrator's password from the HTML source, and then log in as the administrator to delete the user `carlos`.

## Exploitation Steps
1. Logged in to the application using the provided credentials (`wiener:peter`) and navigated to the account page.
2. Observed the URL contained a user ID parameter (e.g., `/my-account?id=wiener`).
3. Modified the `id` parameter to target the administrator (e.g., `/my-account?id=administrator`).
4. Inspected the HTML source of the response and found the administrator's password prefilled in a masked input field.
5. Logged in as `administrator` using the retrieved password.
6. Accessed the admin panel and deleted the user `carlos`, solving the lab.

## Evidence

### Administrator Password Leak
![Password Leak](screenshots/07-idor-password-leak.png)

### Lab Solved
![Lab Solved](screenshots/08-idor-admin-login-solved.png)

## Mitigation
To fix this vulnerability, the server must address both issues:
1. **Authorization Check:** The server must verify that the requested user ID belongs to the authenticated session user. Unauthorized requests should be rejected with a `403 Forbidden` response.
2. **Avoid Password Disclosure:** The server must never include the user's password in the HTML source, even in a masked input field. Passwords should be stored as hashes and never displayed to the user.
