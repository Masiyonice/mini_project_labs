# MASTER PLAN — Microservice Mastery Labs

> Owner: Jhiro (Java backend, 3 yrs) · Mentor: Claude · Started: 2026-12-02
> Stack baseline: Java 21 · Maven · Spring Boot · PostgreSQL · Docker on Ubuntu VM (`ssh veronica`)

---

## 0. How we work (mentor protocol)

1. **One lab at a time.** Each lab = one small, finished, working thing. No lab starts until the previous "Done when" checklist is green.
2. **You type the code, I guide.** I explain the concept, give you the goal and the steps, review what you wrote, and unblock you. I only hand over full code when you're stuck after trying.
3. **Stuck ladder** (use in order, don't skip):
   - L1 *Hint*: a question or pointer ("what does the gateway do with the `Authorization` header?")
   - L2 *Direction*: which class/config/doc to look at
   - L3 *Skeleton*: code outline with blanks
   - L4 *Solution + explanation*: full answer, then you re-implement it from memory next day
4. **Every lab ends with**: a demo command that proves it works, a note in `LEARNING_LOG.md`, **a lab test (see below)**, then a git tag (`lab-XX-done`). **No next lab until the test is passed.**

### The lab test (gate at the end of every lab)
Three parts, ~30–45 min. Mentor grades it.
1. **Written (5 questions, closed book):** concepts and "why", not memorised commands. Pass = 4/5 or better.
2. **Practical (2 tasks):** one *build* task (do a small variation of the lab from scratch) and one *break-fix* task (the mentor describes a symptom; you find and fix the cause).
3. **Explain it:** 2 minutes, out loud or in writing, to the mentor as if they were a new teammate.

If you miss the pass mark: no penalty. We go back over the weak topic, you retry the missed items with new questions. The goal is to be sure it stuck, not to judge you.
Questions live in each lab file under "Lab test". Mentor may add extra ones based on where you struggled.
**Before grading, the mentor states what a complete answer must contain** (answer checklist), so nobody is graded on details they were never asked for.

### Summary after every lab
After a lab passes its test, we write `summaries/lab-XX-summary.md` (from `templates/LAB_SUMMARY_TEMPLATE.md`): what we built, key concepts, commands, mistakes made, and "must remember" facts. These summaries are the **study material for the checkpoint exam**.

### Checkpoint exam (every 3 labs)
A cumulative exam that covers the last three labs together. It is a gate: **the next lab does not start until it is passed.**

| Checkpoint | After lab | Covers | Tag |
|---|---|---|---|
| CP1 | 02 | Labs 00, 01, 02 | `checkpoint-1` |
| CP2 | 05 | Labs 03, 04, 05 | `checkpoint-2` |
| CP3 | 08 | Labs 06, 07, 08 | `checkpoint-3` |
| CP4 | 11 | Labs 09, 10, 11 | `checkpoint-4` |
| CP5 | 14 | Labs 12, 13, 14 | `checkpoint-5` |

Format (~60–90 min):
1. **Written (10 questions, closed book):** concepts across the three labs, at least 3 questions per lab, plus at least 2 that connect labs ("how does X from Lab A affect Y from Lab B?"). Pass = 8/10 or better.
2. **Integrated break-fix (1 task):** a symptom whose cause crosses lab boundaries (for example, a request fails somewhere between laptop, tunnel, VM, container, and database). You trace it hop by hop.
3. **Rebuild from memory (1 task):** recreate one small piece from the three labs without looking at the lab files.
4. **Explain the whole system:** draw/describe the architecture built so far and walk one request through it.

Study material is the three lab summaries. Missed pass mark → review the weak topic and retake with new questions, same as the lab test. Result is recorded in `LEARNING_LOG.md`.
5. **VM access**: I will **always ask before I run `ssh veronica`** so you can switch the VPN first. I never touch the VM without your yes.
6. **Pace**: estimates below assume ~6 h/week. Total ≈ 4–5 months. Speed up or slow down freely.

---

## 1. Skill-gap map (what the market asks → where we cover it)

| Market topic | Why it matters | Lab |
|---|---|---|
| Linux server, Docker, Compose | Every deployment job | 00, 11 |
| Spring Cloud: Eureka, Gateway, Config, Feign | Classic Java microservice stack | 02 |
| Resilience (timeouts, retry, circuit breaker) | What breaks first in production | 02 |
| Keycloak, OAuth2, OIDC, JWT | Auth is *the* complicated part | 03, 04 |
| Microservice security best practice | Zero-trust, least privilege | 04, 13 |
| Redis cache / rate limit | Performance + abuse protection | 05 |
| Custom annotations + AOP | Clean cross-cutting code | 06 |
| Date/time handling | Source of silent bugs | 01 |
| RabbitMQ (queues) vs Kafka (streams) | Know *when* to use which | 07, 08 |
| Audit log system | Compliance, banking/enterprise must-have | 09 |
| Prometheus, Grafana, tracing, logs | "You build it, you run it" | 10 |
| AI integration: Spring AI, MCP, RAG | Newest differentiator | 12 |
| CI/CD, load test, k8s basics | Senior-level finish | 14 |

---

## 2. Target system: **"Veronica Shop"** (a small marketplace)

Small enough to finish, rich enough to need every technology above.

| Service | Responsibility | Talks to | Data |
|---|---|---|---|
| `discovery-server` | Eureka registry | all | — |
| `config-server` *(optional, Lab 02)* | Central config | all | git/file |
| `api-gateway` | Single entry, JWT validation, rate limit, routing | Keycloak, all services | Redis |
| **Keycloak** | Identity provider (realm `veronica`) | gateway, services | own Postgres schema |
| `catalog-service` | Products, categories | Postgres, Redis | `catalog_db` |
| `order-service` | Create/track orders; Feign → catalog & inventory | Kafka, RabbitMQ | `order_db` |
| `inventory-service` | Stock; reacts to order events | Kafka | `inventory_db` |
| `notification-service` | Email/SMS simulation | RabbitMQ | — |
| `audit-service` | Consumes audit events, immutable store, query API | Kafka | `audit_db` |
| `ai-assistant-service` | Spring AI + MCP server exposing tools ("find order", "stock of X"), RAG over catalog | pgvector, LLM | `ai_db` |
| Observability | Prometheus, Grafana, Loki, Tempo/Zipkin | all | volumes |

### Big picture

```mermaid
flowchart LR
  C[Client / Postman] -->|HTTPS + JWT| GW[API Gateway]
  GW -->|OIDC discovery / JWKS| KC[Keycloak]
  GW --> CAT[catalog-service]
  GW --> ORD[order-service]
  GW --> AI[ai-assistant-service]
  CAT --- R[(Redis)]
  GW --- R
  ORD -->|Feign + client creds token| CAT
  ORD -->|Feign| INV[inventory-service]
  ORD -- OrderCreated --> K{{Kafka}}
  K --> INV
  K --> AUD[audit-service]
  CAT -- AuditEvent --> K
  ORD -- tasks --> MQ{{RabbitMQ}}
  MQ --> NOT[notification-service]
  AI -- MCP tools --> ORD
  AI -- MCP tools --> CAT
  AI --- PGV[(pgvector)]
  CAT & ORD & INV & AUD --- PG[(PostgreSQL)]
  EUR[Eureka] -.register.- CAT & ORD & INV & GW
  P[Prometheus] -.scrape.- CAT & ORD & INV & GW
  P --> G[Grafana]
```

**Why both RabbitMQ and Kafka?** Deliberate: RabbitMQ = *tasks/commands* (send email once, retry, DLQ). Kafka = *facts/events* (order happened, replayable, many consumers, audit stream). Interviewers love this distinction.

### Scalability principles baked in
- Stateless services → scale horizontally behind Eureka/gateway load balancing.
- Database per service; no cross-service joins; sync via events.
- Outbox pattern for reliable event publishing (Lab 08).
- Idempotent consumers; every message has an ID.
- Config via env/Config Server, never in the jar. Secrets never in git.
- Everything observable: metrics, structured logs with `traceId`, health endpoints.

---

## 3. Tech baseline (pin in Lab 01, verify compatibility matrix first)

- Java 21 (virtual threads available), Maven multi-module with a parent POM + BOM
- Spring Boot 3.5.x + matching Spring Cloud release train (check the official compatibility table in Lab 01 — don't mix versions blindly; Boot 4.x is possible later)
- PostgreSQL 17 · Flyway · Testcontainers for tests
- Keycloak (Quarkus distribution) · Redis 7 · RabbitMQ 3.13 mgmt · Kafka (KRaft, no ZooKeeper)
- Prometheus · Grafana · Loki · Zipkin/Tempo · Micrometer/OpenTelemetry
- Spring AI + MCP Java SDK · pgvector

### VM resource budget (old laptop — we'll check real specs in Lab 00)
Rough RAM: Postgres 0.3 GB · Keycloak 0.8 GB · Kafka 0.8 GB · RabbitMQ 0.3 GB · Redis 0.1 GB · Grafana+Prometheus+Loki 0.8 GB · each Spring service 0.3–0.5 GB.
**Strategy:** infra (Postgres, Keycloak, Redis, brokers, monitoring) lives on the VM; during development you run Spring services from IntelliJ on Windows and connect through an SSH tunnel. In Lab 11 we move the services onto the VM too. If RAM < 8 GB, we run infra in profiles (`docker compose --profile kafka up`) and only what the current lab needs.

---

## 4. Repository layout

**`D:\My labs\mini_project_labs` is the project root** (one git repo for plan, labs and code).

```
mini_project_labs/
├── MASTER_PLAN.md  LEARNING_LOG.md  TASK_FOR_PLAN.md
├── templates/               # LAB_TEMPLATE.md
├── labs/                    # lab-00-foundation/, lab-01-.../ (one README per lab)
├── pom.xml                  # parent + dependencyManagement
├── common/                  # shared lib: error model, audit annotation, date utils (kept SMALL)
├── services/
│   ├── discovery-server/
│   ├── api-gateway/
│   ├── catalog-service/
│   ├── order-service/
│   ├── inventory-service/
│   ├── notification-service/
│   ├── audit-service/
│   └── ai-assistant-service/
├── infra/
│   ├── compose.yml  compose.kafka.yml  compose.monitoring.yml
│   ├── postgres/init/       # one DB per service
│   ├── keycloak/            # realm export json
│   ├── prometheus/ grafana/ loki/
│   └── .env.example         # real .env is git-ignored
└── docs/                    # ADRs, diagrams, lab notes
```

### Branching: documents and code are kept apart

Both branches start from `main`. **`dev/doc` is never merged into `main`**: it is the planning notebook. Documents are never copied into `dev/code` either.

| Branch | Holds | Examples |
|---|---|---|
| `dev/doc` | Planning and documentation only | `MASTER_PLAN.md`, `LEARNING_LOG.md`, `TASK_FOR_PLAN.md`, `templates/`, `labs/*/README.md`, `docs/` |
| `dev/code` | Source and infrastructure code only | `pom.xml`, `common/`, `services/`, `infra/` (compose files, `.env.example`, Dockerfiles) |
| `main` | Stable code (from `dev/code`) | — |

#### Two folders, one repository (git worktree)
```
D:\My labs\mini_project_labs        → branch dev/code   (type code here)
D:\My labs\mini_project_labs_docs   → branch dev/doc    (read and write docs here)
```
Created once with:
```
git switch dev/code
git worktree add ..\mini_project_labs_docs dev/doc
```
The docs folder always shows the latest `dev/doc`, so there is nothing to copy and nothing to keep in sync. Open it next to the code folder as a reference.

#### Rules
- Docs are committed and pushed **from the `_docs` folder** (branch `dev/doc`). Code is committed and pushed **from the main folder** (branch `dev/code`).
- Never edit or commit a document on `dev/code`, and never commit code on `dev/doc`.
- Never run `git switch` between the two branches in either folder; each folder stays on its own branch.
- Never commit `.env` or any secret on either branch.
- When a lab is finished: code goes to `dev/code` (tag `lab-XX-done` there), and the lab README and learning log update go to `dev/doc`.

---

## 5. Roadmap (15 labs)

| # | Lab | Mini outcome ("done when…") | Est. |
|---|---|---|---|
| 00 | Foundation: dev machine + VM + Docker + Postgres | `docker compose up` on VM, Postgres reachable via SSH tunnel | 1 wk |
| 01 | Service skeleton: Maven multi-module, Postgres, Flyway, **date/time**, error model | `catalog-service` CRUD with migrations; all timestamps UTC `Instant` | 1–2 wk |
| 02 | Spring Cloud: Eureka, Gateway, Feign, Resilience4j (+Config) | Call catalog through gateway by service name; circuit breaker opens when catalog is down | 2 wk |
| 03 | Keycloak & OIDC fundamentals | Realm, clients, roles, users; get a token with curl, decode it by hand | 1 wk |
| 04 | Secure the microservices | Gateway + services validate JWT; role/scope-based access; service-to-service via client-credentials | 2 wk |
| 05 | Redis: caching + rate limiting | `@Cacheable` catalog with TTL + invalidation; gateway rate limit per user | 1 wk |
| 06 | Custom annotations & AOP | `@Audited`, `@RequireOwner` (or similar) working via aspects with tests | 1 wk |
| 07 | RabbitMQ | Order → notification via queue with retry + DLQ | 1 wk |
| 08 | Kafka + outbox | `OrderCreated` event → inventory + audit consumers; idempotent; outbox table | 2 wk |
| 09 | Audit log system | Every `@Audited` call becomes an immutable, queryable audit record (who/what/when/before/after) | 1–2 wk |
| 10 | Observability | Grafana dashboard: RED metrics, JVM, Kafka lag; trace one request across 3 services | 1–2 wk |
| 11 | Containerize & deploy on VM | All services as images, reverse proxy + TLS, ufw, systemd/restart policy | 2 wk |
| 12 | AI: Spring AI + MCP + RAG | An MCP server exposing order/catalog tools, used from Claude; RAG over product docs | 2 wk |
| 13 | Security hardening | Secrets handling, mTLS or network policy, dependency/image scan, OWASP API Top 10 checklist | 1 wk |
| 14 | Capstone | GitHub Actions CI, k6 load test, chaos drill, (optional) k3s; write the architecture doc | 2 wk |

---

## 6. Part-by-part detail

Each part follows `templates/LAB_TEMPLATE.md`. Full lab files are generated **just in time** (before you start each one) so they reflect what you actually built and learned.

### Lab 00 — Foundation *(ready: `labs/lab-00-foundation/README.md`)*
Windows toolchain, VM check + hardening, Docker Engine, Postgres in Compose, SSH tunnel, repo init.

### Lab 01 — Service skeleton + Date handling
- Parent POM with `dependencyManagement`; `catalog-service` (Web, JPA, Validation, Actuator, Flyway)
- Entities with `Instant createdAt/updatedAt` (auditing), Jackson ISO-8601 UTC, `spring.jackson.time-zone=UTC`, `hibernate.jdbc.time_zone=UTC`, DB column `timestamptz`
- Global `@RestControllerAdvice` with RFC 7807 `ProblemDetail`
- Concepts: `Instant` vs `LocalDateTime` vs `ZonedDateTime` vs `OffsetDateTime`, DST traps, injecting `Clock` for testable time
- Testcontainers integration test

### Lab 02 — Spring Cloud
- Eureka server + client registration; Gateway routes with `lb://`; OpenFeign client `order → catalog`; Resilience4j timeout/retry/circuit breaker/bulkhead; (opt.) Config Server
- Concepts: client-side load balancing, why gateways, what *not* to retry (non-idempotent POST)

### Lab 03 — Keycloak fundamentals
- Run Keycloak with its own Postgres schema; realm, clients (public SPA, confidential backend, service account), realm/client roles, groups, mappers
- Flows to understand: Authorization Code + PKCE, Client Credentials, refresh; JWT anatomy (`iss`, `aud`, `exp`, `azp`, `realm_access`)
- Export realm JSON into git (without secrets)

### Lab 04 — Secure the microservices
- Gateway as resource server (or token-relay); each service **also** validates the JWT (never trust the network)
- Custom `JwtAuthenticationConverter` mapping Keycloak roles → `GrantedAuthority`
- `@PreAuthorize`, scopes vs roles, resource ownership checks
- Service-to-service with client credentials (Feign interceptor); user context propagation
- Best practices: validate `aud`/`iss`, short token TTL, no PII in tokens, CORS, deny-by-default

### Lab 05 — Redis
- Spring Cache abstraction, TTL, serialization (JSON, not Java serialization), cache stampede, invalidation on update
- Gateway `RequestRateLimiter` keyed by JWT `sub`

### Lab 06 — Custom annotations & AOP
- Build `@Audited(action="...")`, `@RequireOwner`; `@Aspect`, pointcuts, `@Around`, `ProceedingJoinPoint`, SpEL in annotation attributes
- Gotchas: self-invocation bypasses proxy, ordering with `@Transactional`, annotation processing at runtime vs compile time

### Lab 07 — RabbitMQ
- Exchange types (direct/topic/fanout), durable queues, manual ack, retry with backoff, DLX/DLQ, publisher confirms
- Notification consumer; poison-message handling

### Lab 08 — Kafka + Outbox
- Topics, partitions, keys, consumer groups, offsets, lag; JSON/Avro (start JSON w/ schema discipline)
- Transactional outbox in `order-service` + relay; idempotent consumer table in `inventory-service`
- Concepts: at-least-once, exactly-once myth, ordering per key

### Lab 09 — Audit log system
- Event schema: `eventId, occurredAt(UTC), actor(sub, username), action, resourceType/Id, outcome, ip, traceId, before/after(JSON diff)`
- `@Audited` aspect → Kafka topic `audit.events` → `audit-service` (append-only table, no UPDATE/DELETE grants) → search API with pagination and filters
- Tamper-evidence idea: hash chain (stretch)

### Lab 10 — Observability
- Actuator + Micrometer → Prometheus → Grafana; Loki + JSON logs with `traceId`; Zipkin/Tempo via OpenTelemetry
- Dashboards: RED, JVM, Hikari pool, Kafka consumer lag; one alert rule

### Lab 11 — Containerize & deploy
- Multi-stage Dockerfile or Jib/buildpacks, non-root user, healthchecks, `.dockerignore`, layered jars
- Compose for the full system; Nginx/Traefik reverse proxy + TLS (self-signed or Let's Encrypt if public); `ufw`; log rotation; restart policies; backups of Postgres volume
- Linux skills drilled: `systemctl`, `journalctl`, `ss`, `top/htop`, `df/du`, `chmod/chown`, `ssh` config & tunnels

### Lab 12 — AI integration
- Spring AI basics (chat client, prompt templates, structured output), embeddings + pgvector RAG
- **MCP server** (Streamable HTTP/stdio) exposing tools: `find_order`, `check_stock`; secured with the same Keycloak tokens; connect it to Claude and watch it call your services
- Guardrails: tool permissions, prompt-injection awareness, audit every tool call

### Lab 13 — Security hardening
- Secrets: env/Docker secrets → (stretch) Vault; rotate DB passwords
- Trivy image scan, OWASP Dependency-Check, SAST basics; headers; mTLS between gateway and services (stretch)
- Checklist against OWASP API Security Top 10

### Lab 14 — Capstone
- GitHub Actions: build, test (Testcontainers), image, scan; k6 load test; kill a service and watch resilience; write `docs/ARCHITECTURE.md`; optional k3s on the VM

---

## 7. Security & authorization reference model (the "big picture" for Labs 03/04/13)

```
Client ──(1) login──▶ Keycloak ──(2) access token (short-lived JWT)──▶ Client
Client ──(3) Bearer JWT──▶ Gateway ──validate sig/iss/aud/exp──▶ route
Gateway ──(4) forward JWT──▶ Service ──validate again──▶ @PreAuthorize (role/scope) + ownership check
Service ──(5) client-credentials token──▶ other Service   (machine identity, not the user's)
Every sensitive action ──(6)──▶ @Audited ──▶ Kafka ──▶ audit-service
```
Rules we will follow: authenticate at the edge **and** in each service; authorize in the service that owns the data; least privilege roles; deny by default; no secrets in tokens or git; log who did what.

---

## 8. Definition of Done (every lab)

- [ ] Demo command/script in the lab README works from a clean start
- [ ] At least one automated test (unit or Testcontainers) for the new behaviour
- [ ] Config via env vars; no secrets committed
- [ ] You can explain the lab in 2 minutes without notes (use the "Explain it" section)
- [ ] **Lab test passed** (written ≥ 4/5, both practical tasks, explain-it)
- [ ] `LEARNING_LOG.md` updated; `summaries/lab-XX-summary.md` written; git tag `lab-XX-done`
- [ ] After labs 02, 05, 08, 11, 14: **checkpoint exam passed** (see section 0) and tag `checkpoint-N` created

---

## 9. Risks & open questions

| Risk / question | Plan |
|---|---|
| VM RAM/CPU unknown | Lab 00 measures it; profiles in Compose to run only what's needed |
| VPN needed for VM | I ask before each SSH session |
| Version mismatch Boot ↔ Cloud ↔ Spring AI | Pin once in parent POM; check official matrices in Lab 01 and Lab 12 |
| Scope creep | Features of Veronica Shop stay tiny; depth is in the *infrastructure*, not the business logic |
| LLM for Lab 12 | **Decided: no local model.** MCP server needs no LLM (Claude Desktop/Code is the client). Optional chat endpoint uses **the owner's own API key** (separate lab key with a spend limit; env var only, never committed or pasted in chat; only `ai-assistant-service` reads it). Embeddings for RAG: hosted API or small in-process model; choose in Lab 12 |

---

## 10. Next action

→ Open `labs/lab-00-foundation/README.md`. Start with **Part A** (Windows tooling). When you reach **Part B**, tell me and I'll ask for the VPN switch before connecting to `veronica`.
