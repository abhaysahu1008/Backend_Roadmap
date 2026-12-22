# Backend & PostgreSQL First-Principles Roadmap

Anchored to **Node.js** and **PostgreSQL**. Rule for every topic: trigger at least one failure on purpose, diagnose it without AI, and write down what gave it away.

## Phase 1: Machine and OS

- [ ] **01. Bytes, binary and encodings** — *What:* How numbers and text become bytes (hex, UTF-8, endianness). *Why:* Files, packets and database values are all bytes. *Debug:* Garbled text, byte vs. string length mismatch, invalid `UTF8` byte sequence.
- [ ] **02. Shell, processes and signals** — *What:* How the OS runs, isolates and stops programs (PIDs, exit codes, env vars, permissions). *Why:* Your server and database are processes you control. *Debug:* `EACCES`, missing env vars, stubborn processes, exit code 137.
- [ ] **03. Memory and CPU** — *What:* Virtual memory, stack, heap, cores, threads and context switching. *Why:* Crashes and slowness look random without it. *Debug:* Stack overflow, OOM kills, one core pegged while others sit idle.
- [ ] **04. System calls and file descriptors** — *What:* Asking the kernel to open, read and write resources. *Why:* Files and sockets both sit behind descriptors. *Debug:* `EMFILE`, `EBADF`, descriptor leaks (`lsof`, `strace`).
- [ ] **05. Filesystem and durability** — *What:* Paths, inodes, page cache, buffering and `fsync`. *Why:* Defines what "saved" means for storage engines. *Debug:* `ENOENT`, `ENOSPC`, half-written files, crash data loss.
- [ ] **06. Blocking and non-blocking I/O** — *What:* Waiting on one op vs. kernel readiness notifications. *Why:* Node's execution model depends on it. *Debug:* `EAGAIN`, servers freezing on one slow call.

## Phase 2: Networking

- [ ] **07. IP addresses, ports and routing** — *What:* Reaching a host and a listening program. *Why:* No connection can be reasoned about without it. *Debug:* `EADDRINUSE`, `EHOSTUNREACH`, `127.0.0.1` vs. `0.0.0.0`.
- [ ] **08. TCP and sockets** — *What:* Reliable, ordered byte streams. *Why:* HTTP/1.1 and Postgres wire traffic ride on it. *Debug:* `ECONNREFUSED`, `ECONNRESET`, `EPIPE`, `ETIMEDOUT`, split/merged frames.
- [ ] **09. UDP and DNS** — *What:* Connectionless datagrams and hostname lookup. *Why:* Clients connect by name, not hardcoded IPs. *Debug:* `ENOTFOUND`, `EAI_AGAIN`, stale DNS records.
- [ ] **10. HTTP** — *What:* Methods, headers, status codes, bodies and keep-alive. *Why:* The core request/response contract. *Debug:* Bad status codes, wrong `Content-Type`, length mismatches, hung responses.
- [ ] **11. TLS** — *What:* Encryption and certificate identity checks. *Why:* Production HTTP and DB links require it. *Debug:* `CERT_HAS_EXPIRED`, `UNABLE_TO_VERIFY_LEAF_SIGNATURE`, hostname mismatch.

## Phase 3: Node.js runtime

- [ ] **12. JavaScript execution model** — *What:* Call stack, heap, scope, closures and references. *Why:* Async flows are unreadable without it. *Debug:* `RangeError: Maximum call stack size exceeded`, shared mutation, lost `this`.
- [ ] **13. Event loop and libuv** — *What:* Callback queues, microtasks, timers and worker threads. *Why:* Connects non-blocking I/O to your code. *Debug:* Wrong ordering, blocked event loop, thread-pool starvation.
- [ ] **14. Promises and async/await** — *What:* Composing delayed outcomes. *Why:* Most I/O helpers return promises. *Debug:* Unhandled rejections, missing `await`, accidental serial loops, unbounded `Promise.all`.
- [ ] **15. Errors, EventEmitter and debugger** — *What:* Error propagation and live inspection. *Why:* Sockets and streams emit failures as events. *Debug:* Unhandled `'error'` events, swallowed errors, noisy traces.
- [ ] **16. Modules and npm** — *What:* Resolution, semver and lockfiles. *Why:* Code splits across files and packages. *Debug:* `ERR_MODULE_NOT_FOUND`, ESM/CJS clashes, cycles, lockfile drift.
- [ ] **17. Buffers and streams** — *What:* Chunked bytes with backpressure. *Why:* Payloads arrive in pieces. *Debug:* Memory spikes, split multibyte chars, `ERR_STREAM_WRITE_AFTER_END`.

## Phase 4: Raw servers

- [ ] **18. TCP server with `node:net`** — *What:* Accepting sockets and framing messages. *Why:* Shows what `node:http` hides. *Debug:* Partial reads, leaked sockets, stuck idle connections.
- [ ] **19. HTTP server with `node:http`** — *What:* Routing, parsing bodies and writing responses. *Why:* Base primitive under every framework. *Debug:* `ERR_HTTP_HEADERS_SENT`, hanging requests, bad JSON crashes.
- [ ] **20. API design and input validation** — *What:* Resource shapes, error contracts and strict parsing. *Why:* Untrusted input must fail before storage. *Debug:* `TypeError` on missing fields, oversized bodies, coercion bugs.
- [ ] **21. Timeouts, cancellation and graceful shutdown** — *What:* Bounds on work and clean drain on exit. *Why:* Slow DB calls can hang servers and deploys. *Debug:* Stuck requests, dropped traffic, non-exiting processes.

## Phase 5: PostgreSQL

- [ ] **22. Relational modelling** — *What:* Tables, keys, relations and normal forms. *Why:* Queries depend on schema shape. *Debug:* Contradictory rows, awkward many-to-many tables.
- [ ] **23. Core SQL, types and constraints (in `psql`)** — *What:* DDL/DML and database-enforced invariants. *Why:* Master SQL before wrapping it in code. *Debug:* Unique/FK errors, `NULL` surprises, floats for money, TZ bugs.
- [ ] **24. Joins, aggregation, subqueries, CTEs and window functions** — *What:* Combining and summarizing row sets. *Why:* Real reads span multiple tables. *Debug:* Row duplication, inflated sums, `GROUP BY` errors.
- [ ] **25. Node to PostgreSQL with `pg`** — *What:* Wire protocol driver and parameterized queries. *Why:* Connects server to Postgres. *Debug:* SQL injection, auth failures, `numeric`/`bigint` as strings.
- [ ] **26. Connection pools** — *What:* Reusing bounded backend connections. *Why:* Concurrent requests can't open unlimited sockets. *Debug:* `too many clients already`, acquire timeouts, leaked clients.
- [ ] **27. Transactions** — *What:* Atomic statement groups on one pooled client. *Why:* Multi-step writes need all-or-nothing guarantees. *Debug:* Partial writes, aborted transactions, `idle in transaction`.
- [ ] **28. Pages, heap, WAL and MVCC** — *What:* Storage layout, crash recovery and row versions. *Why:* Explains isolation, vacuum and bloat. *Debug:* Table bloat, WAL growth, stale reads.
- [ ] **29. Isolation levels** — *What:* Concurrency rules and anomalies. *Why:* Transactions alone don't stop every race. *Debug:* Lost updates, write skew, serialization failures.
- [ ] **30. Locks and deadlocks** — *What:* Wait graphs, lock modes and ordering. *Why:* Controls conflicting writes. *Debug:* `deadlock detected`, lock timeouts, double bookings.
- [ ] **31. Indexes** — *What:* B-trees and write overhead. *Why:* Faster reads, heavier writes. *Debug:* Slow scans, ignored indexes, write stalls.
- [ ] **32. EXPLAIN ANALYZE, statistics and vacuum** — *What:* Execution plans and planner stats. *Why:* Verifies whether indexes actually help. *Debug:* Bad seq scans, wrong estimates, N+1s, deep `OFFSET`.
- [ ] **33. Migrations and backups** — *What:* Schema evolution, dumps and restores. *Why:* Databases evolve and must survive loss. *Debug:* Lock queues, env drift, failed restores.

## Phase 6: Real applications

- [ ] **34. Project structure and configuration** — *What:* Separating transport, domain logic and data access. *Why:* Each layer now has a clear job. *Debug:* Cycles, leaked secrets, untestable handlers.
- [ ] **35. Testing** — *What:* Unit/integration tests with `node:test` and Postgres. *Why:* Concurrency and auth need regression checks. *Debug:* Flaky timing, shared test state.
- [ ] **36. Authentication** — *What:* Hashing, cookies, sessions and tokens. *Why:* Identity must exist before permissions. *Debug:* Dropped cookies, expiry bugs, broken persistence.
- [ ] **37. Authorization and web security** — *What:* Access checks, CORS, CSRF, XSS and SSRF. *Why:* Authenticated users still need boundaries. *Debug:* IDOR leaks, CORS failures, internal fetches.
- [ ] **38. Idempotency, retries and rate limiting** — *What:* Safe duplicates, backoff and throttling. *Why:* Clients retry and abuse endpoints. *Debug:* Double charges, retry storms, `429` mishandling.
- [ ] **39. Caching and background jobs** — *What:* Result reuse and `FOR UPDATE SKIP LOCKED` queues. *Why:* Offloads slow/repeat work cleanly. *Debug:* Stale data, stampedes, lost/duplicate jobs.
- [ ] **40. File and object storage** — *What:* Streams, presigned URLs, checksums and orphan cleanup. *Why:* Needs auth, idempotency and jobs already in place. *Debug:* Orphaned blobs, multipart spikes, bucket leaks.
- [ ] **41. WebSockets and SSE** — *What:* `101 Upgrade`, heartbeats, backpressure and streams. *Why:* Needs timeouts, shutdown and auth for long-lived sockets. *Debug:* Dead proxies, slow-consumer OOMs, duplicate events.
- [ ] **42. Reverse proxy mechanics** — *What:* `X-Forwarded-*`, upstream keep-alive and draining. *Why:* Edge servers sit before Node. *Debug:* Sporadic `502`s, wrong IP/scheme.
- [ ] **43. Deployment** — *What:* Linux hosts, supervisors and rollouts. *Why:* Ships the full stack. *Debug:* `502`/`504` cascades, crash loops, drift.
- [ ] **44. Zero-downtime migrations** — *What:* Expand-and-contract, dual writes and safe drops. *Why:* Only testable once old/new app versions coexist. *Debug:* Old-code crashes on drops, lock piles.
- [ ] **45. Correlation IDs, health checks and logging** — *What:* Trace IDs, `/healthz` vs `/readyz` and structured logs. *Why:* Ties requests and dependencies together in prod. *Debug:* Uncorrelated errors, LB flapping.
- [ ] **46. Profiling and observability** — *What:* Metrics, CPU profiles and heap snapshots. *Why:* Diagnoses live issues without a debugger. *Debug:* Leaks, p99 spikes, blind incidents.

## Phase 7: Abstractions and interviews

- [ ] **47. Express or Fastify** — *What:* Frameworks over `node:http`. *Why:* You can now audit what they hide. *Debug:* Middleware order bugs, skipped error handlers.
- [ ] **48. Query builder, Prisma and system design** — *What:* ORM/SQL trade-offs plus single-app scaling & boundaries. *Why:* Unifies SQL, pools, locks and when to add replicas/Redis. *Debug:* Hidden N+1s, misjudging CPU vs. lock vs. pool bottlenecks.
