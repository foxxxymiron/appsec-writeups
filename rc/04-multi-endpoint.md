# PortSwigger Lab: Multi-endpoint race conditions

## Vulnerability Overview

The store's purchasing flow relies on two endpoints: `POST /cart` (adds an item to the cart) and `POST /cart/checkout` (submits the order). The checkout process executes a hidden multi-step sequence: (a) validation — checking if the user's balance covers the cart total; (b) confirmation — creating the order and deducting funds. Because the cart is stored server-side and keyed to the session, both endpoints interact with the same record. Between the validation and confirmation steps, there is a race window. A parallel `POST /cart` request can modify the cart after the balance check has passed but before the order is finalized. As a result, an expensive item is added to the order without its price being validated against the user's balance.

## Exploitation Steps

1. Logged in as `wiener:peter`. Identified the two key endpoints: `POST /cart` and `POST /cart/checkout`.
2. Confirmed that the cart is stored server-side in the session (requests to `/cart` without the session cookie return an empty cart). This establishes collision potential.
3. Prepared the initial cart state: added exactly one gift card (a cheap item covered by the $70 balance). The jacket was not in the cart.
4. Used Turbo Intruder to fire two requests **simultaneously** through gate `go`:
   - `POST /cart/checkout` — initiates order processing with the cheap cart (validation passes).
   - `POST /cart` with `productId=1` (Lightweight "l33t" Leather Jacket, $1337) — adds the jacket to the cart.
5. The `POST /cart` request naturally takes longer to process than the checkout request, so when sent concurrently, it lands inside the window between validation and confirmation.
6. On a successful collision, the jacket is added to the cart after the balance check but before order confirmation, causing it to be included in the order without deducting its full price.
7. Repeated the attack (removing the jacket from the cart between failed attempts) until the checkout request returned a 200 response. Navigated to `/my-account` -> Orders, confirmed the presence of the Lightweight "l33t" Leather Jacket, and solved the lab.

## Evidence

### Turbo Intruder attack script (checkout + add in gate go)
![Turbo Intruder Script](screenshots/09-turbo-intruder-multi-endpoint.png)

### Lab solved
![Lab Solved](screenshots/10-lab-solved-multi-endpoint.png)

## Mitigation

1. **Atomic order processing:** Cart validation and order creation must be executed within a single database transaction with a row lock on the cart, preventing parallel modifications between the check and the confirmation.
2. **Re-validation at confirmation time:** Even if the balance check passes initially, the server must verify immediately before finalizing the order that the current cart contents exactly match the cart that was validated (e.g., by comparing a hash or version number).
3. **Idempotency / state freezing:** The server should record the moment checkout begins and reject any subsequent modifications to the cart until the transaction completes, effectively freezing the cart state during order processing.