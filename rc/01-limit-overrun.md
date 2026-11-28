# PortSwigger Lab: Limit overrun race conditions

## Lab Description
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Practitioner
- **Objective:** Exploit a race condition in the coupon application functionality to apply the same discount multiple times and purchase an item that exceeds the available store credit.

## Vulnerability Analysis
The application is vulnerable to a race condition (TOCTOU — Time-of-Check to Time-of-Use) in the coupon application functionality (`/cart/coupon`). 

The root cause is that the check ("has the coupon already been applied?") and the action ("apply the coupon") are performed as two separate operations. Between the check and the write, a time window exists during which multiple parallel requests can read the same "not applied" state, all pass the check, and all execute the coupon application. This results in the same discount being applied multiple times to a single order.

## Target (Initial State)
Before the attack, the cart contained:
- Lightweight "l33t" Leather Jacket: $1337.00
- Store credit: $50.00
- Promo code `PROMO20` (20% off) — not yet applied
- Total: $1337.00

Since the store credit is only $50, the jacket cannot be purchased at full price. The goal is to apply the `PROMO20` discount multiple times so that the total drops below $50.

## Exploitation Steps
1. Added the "Lightweight l33t Leather Jacket" to the cart and obtained the `PROMO20` coupon.
2. Configured Burp Suite Turbo Intruder to send 100 parallel POST requests to `/cart/coupon` with the same session cookie and CSRF token.
3. Used the single-packet attack technique (`Engine.BURP2` with `concurrentConnections=100`) to release all requests simultaneously, minimizing the inter-request delay.
4. Multiple parallel requests passed the "already applied" check simultaneously and each applied the 20% discount.
5. The total dropped from $1337.00 to approximately $15.00, well below the $50 store credit.
6. Placed the order successfully, solving the lab.

## Evidence

### Turbo Intruder Script
![Turbo Intruder Script](screenshots/01-turbo-intruder-script.png)

### Lab Solved
![Lab Solved](screenshots/02-lab-solved.png)

## Mitigation
To fix the vulnerability, the coupon application must be made atomic at the database level.

1. **Atomic UPDATE:** Replace the separate check-then-write pattern with a single `UPDATE` statement that includes a conditional `WHERE` clause:
   ```sql
   UPDATE cart_coupons
   SET applied = 1
   WHERE cart_id = ? AND coupon_code = ? AND applied = 0;
   ```
2. **Row-level Lock:** The DBMS acquires a row-level lock during the `UPDATE`, serializing concurrent requests. Only the first request succeeds; all others see `applied = 1` and fail the `WHERE` condition (`rowcount == 0`).
3. **Defense in Depth:** Add a `UNIQUE` constraint on `(cart_id, coupon_code)` at the schema level to reject duplicate applications even if the application-level check is bypassed.