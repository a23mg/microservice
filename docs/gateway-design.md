# API Gateway design

The gateway (port 8080) is the only public entry point. The three services publish no ports and are
reachable only on the Docker network `backend`.

## 1. Route table

| Public path | Methods | Service | Internal path | Access |
|---|---|---|---|---|
| `/api/products/**` | GET | product :3001 | `/products/**` | public |
| `/api/products/**` | POST, PUT, DELETE | product :3001 | `/products/**` | admin |
| `/api/cart/**` | all | cart :3002 | `/cart/**` | user |
| `/api/orders/**` | all, including `POST /:id/cancel` | order :3003 | `/orders/**` | user |
| `/internal/**` | none | no route | | never from outside |
| `/auth/login` | POST | gateway | | public |
| `/auth/me` | GET | gateway | | user |
| `/healthz` | GET | gateway (liveness) | | public |
| `/health` | GET | gateway (checks all services) | | public |

Routes are data in `gateway/src/config.js`. A new service needs one entry under `services` and one
under `routes`.

## 2. Responsibilities

| Concern | Owner | Reason |
|---|---|---|
| Verify the JWT and role | gateway | One place to get it right; services never handle tokens. |
| Rate limit (100/min per IP, 10/min on login) | gateway | It sees all outside traffic. |
| Request ID and access log | gateway creates it, every service logs it | One ID traces a request end to end. |
| Security headers, CORS, body size limit (100 kB) | gateway | Edge concerns. |
| "Does this order or cart belong to this user?" | order and cart services | Only they know who owns their data. |
| Input validation | each service | The service owns its data rules. |
| Stock consistency | product service | The atomic `UPDATE ... WHERE stock >= ?` must sit next to the data. |
| Saga and idempotency | order service | It orchestrates the order. |
| Timeout, retry, circuit breaker | calling service | Only the caller knows whether a call is safe to repeat. |

## 3. Header policy

**Forwarded from the client (allow-list):** `content-type`, `accept`, `idempotency-key`,
`x-simulate-payment` (a test hook for this lab; a real system would not expose it).

**Set by the gateway:** `x-request-id` (the client's value, or a new UUID), `x-user-id` and
`x-user-role` (from the verified token only).

**Dropped:** everything else, including `authorization`, `cookie` and any client-sent `x-user-id` or
`x-user-role`.

**Copied back from services:** `content-type` and `idempotent-replayed`.

## 4. Error contract

All errors are JSON with an `error` code.

| Situation | Status | Body |
|---|---|---|
| Malformed JSON | 400 | `{"error":"BAD_REQUEST"}` |
| Path escapes its service prefix | 400 | `{"error":"BAD_PATH"}` |
| Missing, invalid or expired token | 401 | `{"error":"UNAUTHORIZED","message":"..."}` |
| Not an admin | 403 | `{"error":"FORBIDDEN"}` |
| Unknown path | 404 | `{"error":"ROUTE_NOT_FOUND"}` |
| Rate limit exceeded | 429 | `{"error":"TOO_MANY_REQUESTS"}` |
| Service cannot be reached | 503 | `{"error":"SERVICE_UNAVAILABLE","service":"cart"}` |
| Service too slow | 504 | `{"error":"GATEWAY_TIMEOUT","service":"cart"}` |
| `/health` with a service down | 503 | `{"status":"DEGRADED","services":{...}}` |

Other 4xx and 5xx answers from a service pass through unchanged.

**Timeout budget.** The gateway waits 8 s. A service can spend about 6.3 s on its own retries
(3 attempts of 2 s plus backoff), so a shorter gateway limit would replace the service's answer
with a 504.
