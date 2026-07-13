# Relay Curriculum

Stack: TypeScript/Node (Lucas's choice). Everything else is decided by Lucas
per milestone, defended in a design doc, and reviewed Socratically.

Milestones define **what must be true**, never how to build it. Order may be
adjusted; changes are recorded in the journal.

Status legend: `[ ]` not started · `[~]` in progress · `[x]` done

---

## [x] M0 — Foundations (completed 2026-07-13)

**Goal:** a repo a senior colleague would call well-set-up, plus a v0
architecture design doc.

Acceptance criteria:
- [x] Git repository with sensible history (small, purposeful commits).
- [x] TypeScript project builds and type-checks with one command.
- [x] A test runner is wired up with at least one real passing test.
- [x] Lint/format runs locally and in CI; CI runs on every push and fails on
      broken build/tests.
- [x] A README stating what Relay is and how to run/test it.
- [x] **Design doc v0**: the overall architecture as Lucas currently imagines
      it — components, data flow from ingest to delivery, chosen datastore(s)
      and why, what is deliberately deferred. Reviewed by Claude before M1
      coding starts.

## [~] M1 — Ingest (started 2026-07-13)

**Goal:** events can be submitted and are safe once acknowledged.

Acceptance criteria:
- [ ] An HTTP API accepts events; invalid events are rejected with useful
      errors.
- [ ] An accepted (2xx) event survives an immediate process crash —
      demonstrably (test or scripted demo).
- [ ] Lucas can state precisely what "accepted" promises the caller, and what
      it does not promise.
- [ ] Basic API tests exist and run in CI.

## [ ] M2 — Fan-out & delivery

**Goal:** subscribers receive events, at-least-once.

Acceptance criteria:
- [ ] Subscribers can be registered with an endpoint URL (mechanism is
      Lucas's choice) and can subscribe to some subset/topic of events.
- [ ] An ingested event is delivered via HTTP POST to every matching
      subscriber.
- [ ] A test subscriber service exists to prove deliveries (and later,
      failures) end to end.
- [ ] At-least-once is demonstrated: kill the delivery process mid-flight;
      no matching subscriber permanently misses the event.
- [ ] The design doc/ADR states where delivery state lives and why.

## [ ] M3 — Retries, backoff & dead-letter queue

**Goal:** failing endpoints neither lose events nor melt the system.

Acceptance criteria:
- [ ] Failed deliveries are retried with backoff (Lucas defines and justifies
      the policy: schedule, jitter, retry budget).
- [ ] A permanently failing endpoint does not consume unbounded resources or
      delay other subscribers' deliveries.
- [ ] Exhausted deliveries land in a dead-letter store that can be listed and
      inspected; an operator can replay a dead-lettered delivery.
- [ ] Tests cover: transient failure then success; permanent failure to DLQ;
      replay from DLQ.

## [ ] M4 — Idempotency & ordering

**Goal:** duplicates are tamed and the ordering contract is explicit.

Acceptance criteria:
- [ ] Producers can supply an idempotency key; resubmitting the same key does
      not create duplicate deliveries. Key scope and retention are documented.
- [ ] Lucas has written the ordering guarantee Relay offers (and explicitly
      what it does NOT offer), and the implementation matches the document.
- [ ] Since subscribers may still see duplicates (at-least-once), the docs
      tell subscribers how to dedupe on their side.
- [ ] Tests demonstrate dedupe under concurrent resubmission.

## [ ] M5 — Per-subscriber rate limits

**Goal:** one slow or greedy subscriber cannot starve the rest.

Acceptance criteria:
- [ ] Each subscriber has a configurable delivery rate limit; exceeding
      traffic is queued or shed according to a documented policy.
- [ ] A demonstration shows one throttled/slow subscriber while others
      receive normal-latency deliveries at the same time.
- [ ] Interaction between rate limiting and the retry/backoff system is
      documented (do retries count against the limit?).

## [ ] M6 — gRPC

**Goal:** an internal/management API surface in gRPC.

Acceptance criteria:
- [ ] Lucas decides — and defends in an ADR — which operations belong on
      gRPC vs the public HTTP API.
- [ ] A .proto-defined service is implemented and callable; at least one
      real client consumes it (CLI tool, admin script, or inter-service
      call).
- [ ] Errors, deadlines, and versioning of the proto contract are addressed
      in the ADR.

## [ ] M7 — Observability

**Goal:** operate Relay from telemetry, not print statements.

Acceptance criteria:
- [ ] Structured logs with correlation: given an event ID, its full journey
      is traceable through logs.
- [ ] Metrics exposed and visualized: ingest rate, delivery success/failure,
      retry counts, queue depth/lag, per-subscriber latency percentiles.
- [ ] Distributed tracing spans ingest → delivery attempt(s).
- [ ] Lucas can answer, from dashboards alone: "where is event X right now?"
      and "why is subscriber Y's p99 bad?"

## [ ] M8 — Kubernetes

**Goal:** Relay runs on a (local) Kubernetes cluster like it means it.

Acceptance criteria:
- [ ] Containerized services run on a local cluster (kind/minikube/k3d —
      Lucas's choice).
- [ ] Liveness/readiness probes reflect real health, not just "process up".
- [ ] Graceful shutdown: killing a pod mid-delivery loses nothing
      (demonstrated, ties back to M2's at-least-once).
- [ ] Delivery workers can scale horizontally without violating the M4
      ordering contract; config/secrets are handled the Kubernetes way.

## [ ] M9 — Hardening & narrative

**Goal:** stress it, fix it, and tell the story.

Acceptance criteria:
- [ ] A load test pushes Relay past comfort; at least one real bottleneck or
      bug is found, diagnosed from observability, fixed, and written up.
- [ ] Final system-design writeup: the architecture, the guarantees, the
      trade-offs, what breaks at 100x scale and what Lucas would change —
      written as if answering a staff system-design interview.
- [ ] Claude conducts a mock staff-level Q&A on the system; gaps found feed a
      final polish pass.
