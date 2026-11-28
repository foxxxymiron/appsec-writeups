# PortSwigger Lab: Single-endpoint race conditions

## Vulnerability Overview

The email-change feature stores **only one** pending address per account: a new request does not append a record, it overwrites the existing one. Processing is split into two steps: (a) write the pending address to the DB and kick off the email-send task; (b) later, the task reads the pending address from the DB to render the email template and sends the email to the address supplied in the request. Between (a) and (b) there is a race window. A parallel request that overwrites the pending address inside this window causes a mismatch: the email is delivered to the address from the first request (our domain → our inbox), but its body is rendered from the DB with the second address (`carlos@ginandjuice.shop`). The token in that email, when clicked, applies the current pending = carlos to the session, and carlos holds a pending administrator invite → privileges transfer to the attacker.

## Exploitation Steps

1. Logged in as `wiener:peter` and identified the endpoint `POST /my-account/change-email`.
2. Confirmed the server keeps a single pending address: a subsequent email change invalidates the previous confirmation link.
3. Via Turbo Intruder, fired a burst of 10 pairs (20 requests) **simultaneously** through gate `race1`: in each pair one request set the pending address to `aaaN@exploit-<ID>.exploit-server.net`, the other to `carlos@ginandjuice.shop`.
4. Caught the collision: a confirmation email arrived in our inbox (To = `aaaN@...`) but its body stated the address `carlos@ginandjuice.shop`.
5. Clicked the confirmation link in that email → the session email became `carlos@ginandjuice.shop`, inheriting the pending administrator invite.
6. Accessed the Admin panel and deleted the user `carlos` → lab solved.

## Evidence

### Turbo Intruder attack script (10 pairs, gate race1)
![Turbo Intruder Script](screenshots/06-turbo-intruder-script.png)

### Collision email (To = aaaN@..., Body = carlos@ginandjuice.shop)
![Email Client Collision](screenshots/07-email-client-collision.png)

### Lab solved
![Lab Solved](screenshots/08-lab-solved.png)

## Mitigation

1. **Atomic write + read:** the "write pending address" + "read it to render the email" pair must be atomic (row lock for the duration of email creation, or record versioning), so a concurrent overwrite cannot substitute the content of an email already being created.
2. **Bind the token to the address at creation time:** the confirmation token must capture the specific email at generation time rather than reading the current pending value from the DB at click time; then overwriting the pending address does not change the meaning of an already-issued token.
3. **Idempotency / per-user queue:** serialize email-change processing per account (queue or per-user mutex) so parallel requests cannot overlap the write→read window.