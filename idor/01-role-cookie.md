# PortSwigger Lab: User role controlled by request parameter

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Objective:** Access the admin panel and delete the user `carlos`. The application identifies administrators using a forgeable cookie.

## Vulnerability Analysis
The application is vulnerable to privilege escalation through a client-controlled role parameter. The admin panel at `/admin` determines whether a user is an administrator based on a cookie value (`Admin`), which is fully controlled by the client.

The root cause is that the server trusts a client-supplied cookie to determine user privileges instead of storing the role server-side in the session or database. Any authenticated user can modify the `Admin` cookie value from `false` to `true` and gain full administrative access.

## Exploitation Steps
1. Logged in to the application using the provided credentials (`wiener:peter`) and attempted to access `/admin`. Access was denied because the `Admin` cookie was set to `false`.
2. Opened browser DevTools (Application -> Cookies) and found the `Admin` cookie with the value `false`.
3. Modified the `Admin` cookie value to `true`.
4. Refreshed the `/admin` page. The server accepted the forged cookie and granted access to the admin panel.
5. Deleted the user `carlos` from the admin interface, solving the lab.

## Evidence

### Forged Admin Cookie
![Admin Cookie](screenshots/01-role-cookie-admin.png)

### Lab Solved
![Lab Solved](screenshots/02-role-lab-solved.png)

## Mitigation
To fix the vulnerability, the server must not rely on client-supplied cookies for privilege determination. The user role should be stored server-side in the session or database and retrieved from there during authorization checks. In the fixed logic, the `/admin` route first verifies that a username exists in the session, then queries the database for the role of that session user, and returns HTTP 403 if the role is not admin. The key difference is that the role is retrieved from the database using the authenticated session username, not from a client-controlled cookie, which makes privilege escalation impossible without compromising the session itself.