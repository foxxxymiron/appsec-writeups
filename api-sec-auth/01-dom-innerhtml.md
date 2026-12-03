# PortSwigger Lab: Username enumeration via different responses

## Lab Description
Platform: PortSwigger Web Security Academy
Difficulty: Apprentice
Objective: Enumerate a valid username, brute-force this user's password, then access their account page.

## Vulnerability Analysis
The login form is vulnerable to username enumeration via different responses.
The server returns distinguishable error messages:
- `Invalid username` — the account does not exist;
- `Incorrect password` — the account exists, but the password is wrong.

The difference is observable in the response body and its length, which allows an attacker to confirm which usernames are valid. Since the login endpoint has no rate limiting, the confirmed username's password can then be brute-forced from a wordlist.

## Exploitation Steps
1. Intercepted the `POST /login` request with Burp Proxy and sent it to Burp Intruder.
2. **Attack 1 (username enumeration):** Sniper attack, payload position on the `username` parameter, static invalid password. Loaded the candidate usernames wordlist. Sorted results by the Length column: the response for the username `acid` was longer than the others and contained `Incorrect password` instead of `Invalid username` — a valid account was enumerated.
3. **Attack 2 (password brute-force):** Sniper attack, `username` fixed to `acid`, payload position moved to the `password` parameter. Loaded the candidate passwords wordlist. Sorted results by the Status column: a single response returned `302` (redirect to `/my-account`) while all others returned `200` — the correct password was identified.
4. Logged in with the enumerated credentials and accessed the `/my-account` page, solving the lab.

## Evidence

### Username enumeration (Intruder, attack 1)
Response for `acid` differs in length and contains `Incorrect password`.
![Intruder attack 1 — valid username acid identified by response length](screenshots/01-intruder-username.png)

### Password brute-force (Intruder, attack 2)
Single `302` response among `200`s reveals the valid password.
![Intruder attack 2 — 302 status on the correct password](screenshots/02-intruder-password.png)

### Successful login & Lab Solved
Session established with the enumerated credentials, account page accessed.
![My account page — lab solved](screenshots/03-lab-solved.png)

## Mitigation
Return a single generic error message (e.g. "Invalid username or password") regardless of which credential part failed, so responses do not reveal account existence.
Enforce rate limiting, progressive delays or account lockout on failed logins, and monitor for enumeration/brute-force patterns (many distinct usernames or repeated failures from one source).