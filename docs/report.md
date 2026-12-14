# Lab report: Microservices with Node.js and MySQL

Full command output: [experiments.txt](evidence/experiments.txt) and [e2e.txt](evidence/e2e.txt)
(26 passed, 0 failed).

## Step 5.6 experiments

### 1. Product Service stopped

| Call | Result |
|---|---|
| `GET /health` | 503 `DEGRADED`, product `DOWN`, cart and order `UP` (1.5 s) |
| `GET /api/cart` | 200 with `degraded: true`, items without names or prices (6.3 s) |
| `POST /api/orders` | 503 `UPSTREAM_UNAVAILABLE`, upstream `cart-service` (6.3 s) |

The cart is slow the first time because it tries three times, 2 s each. The order request fails
while reading the cart, so no order is created. Order Service gives the cart only 2 s per try, less
than the cart itself needs while Product Service is down, so it reports the cart as unavailable and
never sees `degraded: true`.

### 2. Circuit breaker

The next `GET /api/cart` took 6.3 s; the ones after it took 5 to 10 ms. Cart health showed
`productCircuit: "OPEN"`, and a further request answered in 6 ms.

### 3. Recovery

After starting Product Service and waiting more than 10 s, `GET /api/cart` returned names and prices
again (200, 12 ms) and the circuit was `CLOSED`.

### 4. Payment failure

Stock of product 2 was 50. The order with `X-Simulate-Payment: fail` returned 402, status `FAILED`,
reason `PAYMENT_DECLINED`. Stock was 50 afterwards: the compensation released the reservation.

### 5. Same Idempotency-Key twice

The first call returned 201 (order 5). The second returned 200 with `Idempotent-Replayed: true` and
the same order 5. Stock dropped by 2 only once (50 to 48).

## Questions

### Level 1: Why a connection pool? What if every service sets a large `connectionLimit`?

A single connection runs one query at a time, so requests queue behind each other, and if it drops
the service is broken until it reconnects. A transaction on a shared connection would also mix in
other requests' queries. A pool reuses several open connections, runs requests in parallel and gives
each transaction its own connection.

All services share one MySQL server, which has a global `max_connections` (151 by default). If the
limits of all services and their replicas add up to more than that, new connections fail with
`Too many connections`, and one busy service can starve the others. Each open connection also costs
memory. Here the total is 3 services x 10 = 30.

### Level 2: Why is a client-supplied `X-User-Id` dangerous, and how does Level 4 fix it?

The header is only a claim. Anyone can send `X-User-Id: u1` and read or empty that user's cart,
place orders for them and see their order history. In Level 4 the client proves identity by logging
in for a signed JWT. The gateway verifies the signature, drops any client-sent `X-User-Id` and sets
it from the token. Test: alice's token plus `X-User-Id: u2` still returns `u1`.

### Level 3: What if the proxy forwarded all headers?

1. A client could send `x-user-id` or `x-user-role` and, on any path where the gateway does not
   overwrite them (public routes), a service would trust forged identity.
2. `authorization` and `cookie` would reach every service, so a compromised or over-logging service
   could leak valid tokens.

Headers such as `host`, `content-length` and `connection` could also break the forwarded request,
because the gateway re-serialises the body.

### Level 4: How to stop a forged `X-User-Id` sent from inside the network?

1. **Shared internal token.** The gateway and services add `X-Internal-Token` from a secret, and every
   service rejects requests without it. Simple, but one leaked secret opens everything.
2. **Verify the JWT again in each service.** The gateway forwards the token, and services take the
   user from it instead of from `X-User-Id`. An attacker would need a validly signed token. With an
   asymmetric key (RS256), services hold only the public key and cannot mint tokens.

mTLS is a third option: each service accepts only callers with a trusted certificate. It identifies
the calling service, not the end user.

### Level 5: Why is "release just in case" safe, but retrying `POST /orders` is not?

`release` is idempotent and tied to one `orderRef`. With no reservation it returns 404 and changes
nothing; already released, it returns the same result; reserved, it returns the stock exactly once.
`POST /orders` without an Idempotency-Key has nothing that identifies a repeat, so each retry creates
a new order and can deduct stock again. With the key, `UNIQUE (user_id, idempotency_key)` makes the
repeat return the first order.

One gap remains. If a delayed reserve reaches Product Service *after* the release, the release finds
nothing and the stock stays reserved. A fix is for release to record a `RELEASED` row even when no
reservation exists, so the late reserve is ignored.

## Changes from the lab guide

| Change | Why |
|---|---|
| `allowPublicKeyRetrieval: true` in the three `db.js` files | The installed `mysql2` 3.26.1 refuses MySQL 8.4 logins without it (`PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED`). Acceptable only because the traffic stays on the private Docker network; production should use TLS. |
| `UPSTREAM_TIMEOUT_MS` set to 8000 in `docker-compose.yml` | With the 5 s default, requests during experiment 1 returned 504 before the cart could answer. |
| Each service logs one JSON line per request with `reqId` | The rubric asks for the request ID in every service. |
| Cancel forwards `x-request-id` to Product Service | So cancellations can be traced too. |
