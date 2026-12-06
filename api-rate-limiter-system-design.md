# System Design & API Specification: API Rate Limiter & Usage Analytics Service

> **Document Type:** Technical Architecture & API Design Brief  
> **Stack:** Java 21, Spring Boot 3.x, MySQL 8, Redis 7, Flyway, Postman  
> **Status:** Active Implementation (Modules 1 & 2: Client Management & API Key Auth)

---

## 1. Why This Service Exists
When an application exposes REST APIs to external clients, relying on good behavior is not enough. A buggy retry loop or a single misconfigured script can flood the backend and degrade performance for every other user.

I designed the **API Rate Limiter & Usage Analytics Service** to sit in front of protected endpoints and answer three practical questions on every incoming request:
1. **Who is calling?** (API key authentication against hashed credentials)
2. **Are they within their quota?** (Atomic per-client request counting in Redis)
3. **What happened?** (Structured request logging and usage analytics in MySQL)

---

## 2. Core Architectural Decisions

### Splitting Fast Counters (Redis) from Durable Records (MySQL)
Running a `SELECT COUNT(*)` query on MySQL for every incoming API call slows down the request path and introduces race conditions when multiple requests arrive at the exact same millisecond. Instead, the architecture splits storage by workload:
* **Redis (In-Memory State):** Tracks active request counters and time-window expirations atomically.
* **MySQL (Persistent Storage):** Stores registered client profiles, SHA-256 hashed API keys, rate-limit configurations, historical request logs, and security audit trails (`api_clients`, `api_keys`, `rate_limit_configs`, `request_logs`, `audit_logs`).

### Fixed Window vs. Sliding Window Rate Limiting
* **Fixed Window Counter:** Increments a counter tied to a fixed time bucket (for example, 5 requests per 60 seconds) and sets a TTL on the first request. It is fast and straightforward, though traffic spikes right at the window reset boundary can temporarily allow double the intended burst.
* **Sliding Window Counter:** Uses Redis Sorted Sets (`ZSET`) and an atomic Lua script to evict timestamps older than the rolling window before counting active requests—eliminating boundary bursts while keeping enforcement atomic across concurrent calls.

### Security & Fail-Closed Defaults
* **No Plain-Text Keys in Storage:** Raw API keys (prefixed with `rl_live_`) are generated using a cryptographically secure random generator, shown once upon creation, and stored strictly as **SHA-256 hashes** alongside a short lookup prefix.
* **Fail-Closed Policy:** If Redis becomes temporarily unreachable on a rate-limited route, the service rejects requests rather than silently allowing unbounded traffic through.

---

## 3. Request Lifecycle
1. **Authentication Filter (`ApiKeyAuthenticationFilter`):** Extracts the `X-API-Key` header, hashes it, and verifies that the key is active, unrevoked, and unexpired. Invalid or missing keys immediately return `401 Unauthorized`.
2. **Rate-Limit Check:** Evaluates the client's configured threshold (`request_limit` per `window_seconds`) in Redis.
   * **Within limit:** Passes the request to the controller (`200 OK`) and attaches `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` headers.
   * **Limit exceeded:** Short-circuits with `429 Too Many Requests` and a calculated `Retry-After` header.
3. **Logging & Analytics:** Persists the outcome (`ALLOWED` or `BLOCKED`), HTTP status, endpoint, and latency in `request_logs` so clients can query usage summaries and success rates.

---

## 4. REST API Surface (`/api/v1`)

### Client & Key Management (Admin Protected)
* `POST /api/v1/clients` — Register a new API client and set its request limit and window duration (`201 Created`).
* `GET /api/v1/clients` & `GET /api/v1/clients/{id}` — Retrieve registered clients (`200 OK` / `404 Not Found`).
* `POST /api/v1/clients/{id}/deactivate` — Disable an active client.
* `POST /api/v1/clients/{id}/keys` — Issue a new API key (returns raw key once; persists SHA-256 hash).
* `POST /api/v1/keys/{id}/revoke` — Revoke a compromised or outdated key and record the event in `audit_logs`.

### Protected & Analytics Endpoints
* `GET /api/v1/protected/ping` — Protected test endpoint validating API key auth and rate-limit enforcement.
* `GET /api/v1/analytics/{clientId}` — Returns total calls, allowed vs. blocked (`429`) counts, and overall success rate.
* `GET /api/v1/logs/{clientId}` — Paginated request history for debugging and auditing.

---

## 5. Verification & Edge-Case Testing Plan
To prove the service behaves reliably under real traffic rather than just happy-path clicks, each module is verified in Postman and Newman across five scenarios:
* **Positive Flow:** Valid active API key receives `200 OK` with accurate rate-limit headers.
* **Authentication Failures:** Missing, malformed, expired, or revoked keys consistently return `401 Unauthorized`.
* **Exact Boundary Threshold:** Firing $N + 1$ requests within a 60-second window confirms the first $N$ succeed (`200 OK`) and request $N + 1$ immediately switches to `429 Too Many Requests` with a valid `Retry-After` header.
* **Window Recovery:** Waiting for the window TTL to expire restores `200 OK` responses cleanly.
* **Concurrency Check:** Sending simultaneous requests against a single client key verifies that Redis atomic operations prevent extra requests from slipping past the limit.
