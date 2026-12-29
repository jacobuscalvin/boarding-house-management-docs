# Boarding House Management System — Development Roadmap

| Field | Value |
| --- | --- |
| Status | **Proposed for approval** — Phase 0 is in progress; no implementation phase has started |
| Document version | 1.0 |
| Date | 2026-12-29 |
| Release planned here | Release 1: staff back-office operations |
| Companion documents | [System architecture](./architecture.md) · [Database design](./database-design.md) · [API specification](./api-specification.md) |

> **Roadmap amendment — 2026-12-29.** The interactive 2D room floor-plan feature was implemented as a verified vertical slice ahead of the planned phases. Its implementation record and limitations are in [floor-plan-feature.md](./floor-plan-feature.md). This does **not** complete Phases 1–8 of Release 1; the slice includes a minimal auth/room/leasing/maintenance/finance foundation plus the new floor-plan module. Use the feature document for what is currently built and the phased plan below for what remains.

This roadmap turns the approved architecture into small, independently verifiable phases. It is a plan, not evidence that any phase is complete. A phase starts only after its dependencies are approved and verified. A phase is complete only when its deliverables exist and the required checks have actually run and passed.

---

## 1. How phases are executed

### 1.1 Working rules

1. **No implementation before architecture approval.** Phase 0 ends with product-owner approval of scope, rules, schema, and API contract.
2. **One contract, two applications.** Phase 1 publishes the OpenAPI 3.1 artifact for Release 1. Frontend integration starts only after the relevant OpenAPI artifact exists and generated types are checked in.
3. **Backend rules first.** For a feature, backend endpoints and tests are verified before the frontend calls them. The frontend never fills a missing backend rule with local logic.
4. **Vertical verification.** Each phase ends with a written report: completed items, files changed, tests run and results, validation evidence, remaining/deferred items, and contract changes. Statements must be traceable to executed checks.
5. **No silent scope growth.** Deferred items stay deferred. Adding a feature changes the architecture/API/schema documents first and records an explicit scope decision.
6. **Forward-only database migrations.** A phase adds a new numbered migration; it does not edit an already released migration. New constraints are tested against a fresh database and an upgrade from the prior released schema.
7. **No false completion.** A UI screen without its API integration and tests is not complete. A backend endpoint without authorization, audit, and persistence tests is not complete.

### 1.2 Definition of Done for every phase

- The phase's listed files/modules exist and are reviewable.
- Required migrations apply on a fresh PostgreSQL database and on an upgrade from the prior phase's schema.
- Unit, integration, contract, concurrency, and/or UI tests that apply to the phase have run with recorded results. Tests are automated unless a step explicitly says manual.
- Authorization, input validation, error envelope, audit coverage, and idempotency (where money or occupancy is involved) are tested.
- The OpenAPI file and generated frontend types are updated for any contract-affecting work; openapi lint and contract tests pass.
- Lint, formatting, static analysis, and dependency/secret scans configured by that phase pass.
- Documentation reflects actual behavior; no known critical defect is left unrecorded.
- The phase report distinguishes completed, verified, remaining, and deferred work.

### 1.3 Phase dependency overview

```mermaid
flowchart LR
    P0["Phase 0<br/>Architecture approval"] --> P1["Phase 1<br/>Backend foundation and identity"]
    P1 --> P2["Phase 2<br/>Frontend foundation and auth"]
    P1 --> P3["Phase 3<br/>Backend properties, rooms, residents"]
    P3 --> P4["Phase 4<br/>Backend leasing and billing engine"]
    P4 --> P5["Phase 5<br/>Backend payments, refunds, dashboard"]
    P2 --> P6["Phase 6<br/>Frontend operations console"]
    P4 --> P6
    P5 --> P7["Phase 7<br/>Frontend finance and dashboard"]
    P6 --> P7
    P7 --> P8["Phase 8<br/>Hardening and Release 1"]
    P5 --> P8
```

The numbered order is the default execution order. After Phase 4's backend contract is verified, Phase 6 frontend work may run in parallel with Phase 5 backend work if two engineers are available; Phase 7 still needs the Phase 5 API. No frontend work may start against an unpublished contract.

### 1.4 Indicative size (not a schedule commitment)

| Phase | Relative size | Indicative effort, one experienced engineer |
| --- | --- | --- |
| 0 | — | Already delivered as this documentation set; approval time excluded |
| 1 | Large | 5–7 engineer-days |
| 2 | Medium | 4–6 |
| 3 | Medium | 4–6 |
| 4 | Large | 7–10 |
| 5 | Large | 7–10 |
| 6 | Large | 6–9 |
| 7 | Medium–Large | 5–8 |
| 8 | Medium | 4–6 |
| **Total** | | **42–62 engineer-days** |

Estimates include automated tests and documentation but exclude product-owner delay, procurement, SMTP account setup, hosting setup, and production data migration (none exists yet). Re-estimate after Phase 1 when the working environment and CI are known.

---

## 2. Phase 0 — Architecture and contract approval (current)

**Status:** documents created; awaiting product-owner approval. No application code has been written.

### Deliverables

- [System architecture](./architecture.md): scope, assumptions, domain boundaries, auth/RBAC, rules, edge cases, frontend structure, risks.
- [Database design](./database-design.md): tables, relationships, constraints, derived values, transaction notes.
- [API specification](./api-specification.md): release contract, endpoints, errors, idempotency, validation.
- This roadmap.

### Exit criteria

- Scope and the assumptions in architecture §1.2–§1.3 are explicitly approved or amended.
- Decisions on staff-only access, IDR-only, billing policy, leasing policy, authorization, and documentation placement are recorded.
- Cross-document consistency has been checked: rule IDs, field names, statuses, error codes, permissions, and deferred features agree.
- The documentation repository placement decision is made (§2 repository baseline in architecture).

### Verification performed in this phase

- Repository inspection: only two placeholder READMEs and two independent Git repositories; no pre-existing code or conventions.
- Structural checks on the four-document baseline set before the later 2026-12-29 floor-plan amendment: 24 internal links/anchors resolved; all 21 business-rule IDs were defined; 57 API endpoint rows were catalogued; Markdown tables and code fences were consistent; all 9 Mermaid diagrams in that baseline were extracted and rendered successfully with a Mermaid renderer. The floor-plan feature's own validation record is in [floor-plan-feature.md](./floor-plan-feature.md#8-verification-evidence).
- Contract review: an independent architecture review checked the four documents for rule, field, enum, permission, concurrency, and roadmap conflicts. Its actionable findings, including archive/admin/token races, application-workflow ownership, idempotency scoping and re-authorization, planned-end/flag boundaries, billing-period ends, invitation status rules, fixture arithmetic, readiness semantics, and security headers, were resolved in this document set.
- Repository state after this phase: the two application repositories remain clean and unchanged; only the four root-level documentation files were created. The documentation is not yet version-controlled (see the architecture repository risk).

This is a documentation-validation record, not evidence of application behavior. No application tests exist yet because no application code exists.

**Do not begin Phase 1 until this phase is approved.** If changes are requested, update architecture first, then schema/API, then this roadmap.

---

## 3. Phase 1 — Backend foundation and identity

**Depends on:** Phase 0 approval and documentation placement.

### Goal

A runnable, tested Go backend foundation with secure staff authentication and user administration, plus the frozen Release 1 OpenAPI document and generated frontend types. No property, lease, or financial endpoints yet.

### Implementation deliverables

- Go module, repository tooling, lint/format, CI, environment configuration, structured logging, graceful shutdown, DB connection pool, health endpoints.
- Numbered migrations and migration runner for identity/audit foundations; test and development database setup.
- `cmd/api` HTTP server with request IDs, panic recovery, body limits, JSON only, error envelope, security headers, and route registration; readiness checks database connectivity and the applied schema version.
- `cmd/bhm-admin` bootstrap command to create the first administrator without a default password.
- Identity module: users, invitations, hashed single-use auth tokens, login/logout, password reset/change, opaque sessions, idle/absolute expiry, CSRF, rate limiting, current-role checks; user-row locking and conditional token consumption with a one-outstanding-token partial unique index.
- User admin endpoints: list, create/invite, detail, patch role/status/name, resend invitation; admin-only guards, self/last-admin protections, session revocation.
- Audit table/package and auth/admin audit actions; initial least-privilege database roles, with the application role allowed only `INSERT`/`SELECT` on `audit_events` (no `UPDATE`/`DELETE`).
- Transaction manager and platform packages (IDs, clock, password hashing, mailer abstraction, rate limiter, validation error model).
- `api/openapi.yaml` for the complete approved Release 1 contract, not only implemented endpoints; generated TypeScript types checked into a clearly designated artifact location for Phase 2.
- Local mail sink for development/tests; SMTP adapter configuration without real credentials.

### Tests and validation

- Unit: password policy/hashing wrapper, session expiry math with fake clock, CSRF comparison, role/self/last-admin rules, token generation/hash storage, error mapping.
- PostgreSQL integration: migrations; invitation → accept → login; reset flow; logout; suspension/password change revocation; duplicate email; stale version; unknown fields; body limit; rate limit; generic login failures; no raw tokens in DB/API; concurrent last-admin demotions/suspensions (exactly one winner when only two active admins exist); concurrent acceptance/reset of one token (one winner); concurrent resend/forgot issuance (one outstanding token); invited-account status transition rejection; forgot-password sends only for active accounts; readiness fails when the applied migration version differs.
- HTTP security checks: cookie attributes, CSRF rejection, role guards, admin-only user routes, `401` vs `404` behavior for auth.
- Contract checks: OpenAPI lint; implemented auth/user responses validated against schemas; no unimplemented endpoint documented as available in the client.
- CI runs the full backend suite and static/security checks.

### Exit criteria

- Fresh database migrates; prior Phase 0 (no schema) is a fresh start.
- Admin can be bootstrapped, invite a manager, and the manager can log in with a session and use only permitted identity routes.
- All tests above pass in CI and results are recorded.
- Complete OpenAPI artifact is approved as the frontend integration contract.

### Not included

Property/manager-assignment endpoints, rooms, residents, leases, invoices, payments, dashboard, frontend applications.

---

## 4. Phase 2 — Frontend foundation and authentication

**Depends on:** Phase 1's OpenAPI artifact and verified auth/user endpoints.

### Goal

A buildable React 19/TypeScript/Vite application with secure session handling, routing, typed API access, and the public auth and admin user-management screens. No property or financial screens yet.

### Implementation deliverables

- Vite React 19 TypeScript project, strict compiler settings, lint/format, test setup, Tailwind and local accessible component primitives.
- App providers, error boundary, router, query client, app shell/layouts, navigation, route guards, 401/403/session-expiry handling.
- Typed API client generated from OpenAPI, JSON request wrapper, CSRF header injection, standard error mapping, request ID display support, credentials same-origin.
- Auth screens: login, forgot password, reset password, accept invitation, change password; memory-only CSRF token; session bootstrap on reload.
- Invitation/reset token handling: read once from the URL, remove it from browser history, never persist it, and use `Referrer-Policy: no-referrer` on those pages.
- Admin user screens: list/search/filter, invite user, edit name/role/status, resend invitation; role/status action UX with last-admin/self constraints surfaced from server errors.
- Shared formatters: IDR formatting, date-only handling that avoids UTC shift, timestamp display in property timezone support where known.
- Frontend environment configuration with names only; Vite development proxy for `/api`.

### Tests and validation

- Type generation and typecheck; lint.
- Vitest + React Testing Library with MSW generated/validated from the contract: login success/failure, session bootstrap, CSRF on unsafe requests, logout, token invite/reset flows, admin user forms, server validation mapping, 401 cache clearing.
- Playwright smoke against the real Phase 1 backend: bootstrap admin login, invite manager, accept invitation, login, logout.
- Accessibility smoke for auth and user forms (labels, focus, keyboard, error announcement).

### Exit criteria

- The SPA builds, serves locally through the Vite proxy, and completes the verified auth/user journeys against the real backend.
- No token is stored in web storage; no business rule is duplicated in client code.
- Tests pass and the phase report is complete.

### Not included

Property switcher, property settings, rooms, residents, leases, billing, payments, dashboard.

---

## 5. Phase 3 — Backend property, room, and resident management

**Depends on:** Phase 1 identity/admin/RBAC foundation and the published contract.

### Goal

Property/room/resident master data that is scoped to assigned properties and prepared for leasing. Archive operations that require later lease/finance knowledge are deliberately completed in Phase 4/5 when those dependencies exist, not faked with permissive checks.

### Implementation deliverables

- Migrations for properties, property assignments, rooms, residents, and related keys/indexes plus any deferred foreign-key additions for audit scoping.
- Property endpoints: list, create, detail, update settings, manager list/assign/remove; admin-only write operations; manager scoping.
- Room endpoints: list/create/detail/update (label, floor, default rent); property scoping.
- Resident endpoints: list/create/detail/update; property scoping; search/filter.
- Shared validation: property code, timezone, grace period, money, email/phone, unique business keys, `version` concurrency.
- Audit actions for property, assignment, room, and resident mutations.
- OpenAPI updates only via change control; implementation against the published contract.

### Tests and validation

- Unit: property code/timezone validation, duplicate/field rules, scope policy, version increment.
- Integration: admin and manager access matrix, cross-property references rejected, manager unassigned gets 404, archive property read-only not yet exposed, room label case-insensitivity, default-rent snapshot independence, property settings update audit, listener/transaction rollback.
- Contract tests for implemented property/room/resident endpoints.
- Migration tests on fresh DB and upgrade from Phase 1 schema.

### Exit criteria

- All implemented Phase 3 endpoints pass tests, including authorization and scoping.
- Property managers can list and operate only assigned properties; admin-only paths return 403/404 per contract.
- Room/resident archive, property archive, availability, and lease-dependent constraints remain explicitly pending for Phase 4/5 and are **not** reported as complete yet.

### Not included

Leases, check-in/out, invoices, payments, refunds, dashboard, frontend property screens. Room/resident/property archive/restore endpoints and `/rooms/availability` wait for lease dependencies; lease-aware and finance-aware guards are completed in Phases 4–5.

---

## 6. Phase 4 — Backend leasing and billing engine

**Depends on:** Phase 3 property/room/resident modules and verified contract.

### Goal

The occupancy state machine, room reservations, check-in/check-out, automatic rent invoicing, invoice read/void endpoints, and worker/catch-up behavior. Payment and refund endpoints are not yet exposed.

### Implementation deliverables

- Migrations for leases/billing plus the finance tables needed to derive invoice payment state and idempotent money commands, with constraints: lease interval exclusion, single-active-lease partial unique index, composite property/lease FKs, one invoice per lease-period, document sequences, invoice line items, and the audit property FK.
- `internal/workflow` package owning cross-module transactions and composed reads: check-in, checkout, lease account summary (zero-payment state until Phase 5 writes payments), and lease-aware property/room/resident archive or restore. Domain modules do not import workflow.
- Lease endpoints: list/detail/create/update/cancel, check-in, check-out, and account summary.
- Lease rules: date/rent validation, property-timezone local date, overstay guard, room/resident immutability, active planned-end edits, row locks/constraints, optimistic version.
- Availability endpoint (`/rooms/availability`), room/resident archive/restore with lease-aware checks, and property archive/restore with lease-and-invoice checks (credit check becomes fully exercisable when payments exist).
- Billing engine: anchored monthly period calculation, line item creation, first invoice at check-in, atomic catch-up at checkout, periodic in-process worker with advisory lock, unique-period idempotency.
- Invoice endpoints: list/detail with derived totals/statuses and detail lines; void rules (issued only, no effective allocations, reason, audit, no regeneration).
- Audit for lease and invoice actions; scoped manager and admin access as specified by the contract.
- OpenAPI/contract updates only if approved; generated types refreshed for Phase 6.

### Tests and validation

- Unit: anchor function including period end (`billingPeriodEnd = P(n+1)`) for Jan 31/Feb 28/leap-year/month-end and year boundaries; exact-day planned-end/overdue flag boundary; local-date check-in/checkout decisions using property timezones; lease state and edit rules; overstay creation guard versus editing an existing upcoming lease; period status derivations; document number formatting.
- PostgreSQL integration: lease creation conflicts, exclusion constraint under concurrency, two concurrent check-ins, active overstay vs upcoming check-in, rescheduling an existing upcoming lease during overstay subject only to overlap rules, cancel/check-in race, checkout catch-up, worker rerun, worker/checkout race, invoice void rules with no allocations yet, property/resident archive conflicts, and archive-vs-dependent-create races.
- Worker tests with fake clock: downtime catch-up, no future invoices, idempotent multiple runs, multiple worker instances/one advisory lock.
- Contract tests for all Phase 4 endpoints; authz/scoping tests; audit verification.
- Migration tests fresh and upgrade from Phase 3.

### Exit criteria

- A lease can be created, edited while upcoming, checked in on its start date, invoiced, checked out, and voided under the allowed rules; every path has automated tests.
- Exactly one rent invoice exists per started lease-period under concurrent worker/checkout tests.
- Room/resident/property archive and availability pass lease/invoice-aware tests; any credit-dependent check is marked pending Phase 5.
- No payment/refund endpoints are exposed or claimed complete yet.

### Not included

Payment/receipt/refund endpoints and UI, dashboard totals, property archive credit checks requiring payments, frontend screens.

---

## 7. Phase 5 — Backend payments, credits, refunds, and dashboard

**Depends on:** Phase 4 billing/invoice behavior.

### Goal

The complete Release 1 money-in/money-out surface and read models, verified under retries and concurrency.

### Implementation deliverables

- Payment endpoints: create receipt with optional allocations, list/detail, allocate existing credit, void with allocation release; required Idempotency-Key handling and response replay.
- Refund endpoints: create against a payment's unallocated credit, list/detail, void; required Idempotency-Key.
- Ledger invariants implemented transactionally under the property/lease/payment/invoice lock hierarchy: no overallocation, no cross-lease allocation, no new credit on ended leases (payment creation serializes with checkout on the lease row), refund limits, void blocking rules, credit restoration.
- Lease account summary with effective allocations/refunds; invoice payment statuses/balances reflect payments; dashboard endpoint with occupancy/lease exception/receivables snapshot.
- Property archive/restore final prerequisites including outstanding receivables and unallocated credit; archived property read-only enforcement across all domain mutations.
- Audit for payment/refund/allocation/void actions; idempotency key repository with expiry cleanup.
- OpenAPI updates only via change control; regenerate TypeScript types for Phase 7.

### Tests and validation

- Unit: integer money arithmetic, credit/refund/void rules, payment status projections, dashboard formulas, idempotency hash/replay decisions.
- PostgreSQL integration: partial payment, split allocation, over-allocation rejection, duplicate `invoiceId` within one create request rejected, ended-lease allocation rules, payment void releasing allocations, payment void blocked by posted refund, refund limits, refund void restoring credit, invoice void blocked while effectively allocated, invoice void succeeds after its payment is voided, refunding unallocated credit does not release an allocation, property archive credit/outstanding checks.
- Concurrency: double allocation of the last credit, two payments competing for last invoice balance, payment void vs allocation/refund/create, payment creation vs checkout (no new credit on an ended lease), worker/checkout unchanged.
- Idempotency: same key/same payload replays once; same key/different body conflicts; same key/body against a different payment ID in an allocation path conflicts because the resolved path is in the hash; replay after losing property scope is rejected by normal authorization; failed attempt does not consume; 24-hour expiry decision tested.
- Contract tests for all Phase 5 endpoints; authz/scoping; dashboard snapshot consistency.
- Migration tests fresh and upgrade from Phase 4.

### Exit criteria

- All Release 1 backend endpoints in the approved API are implemented and contract-tested; no backend feature beyond scope is exposed.
- Concurrency and idempotency tests pass; no duplicate receipts/allocations/refunds under retries.
- Dashboard and lease account values match independently computed fixtures.
- Backend Release 1 API is feature-complete relative to the approved scope.

---

## 8. Phase 6 — Frontend operations console

**Depends on:** Phase 2 frontend foundation and Phase 4 verified backend endpoints. May overlap Phase 5 if two engineers work in parallel.

### Goal

Usable, accessible staff workflows for properties, rooms, residents, and the lease lifecycle. Finance screens wait for Phase 7.

### Implementation deliverables

- Property list/selector and property context routes; property create/edit (admin), settings, manager assignment (admin), archive/restore.
- Room pages: list, filters, create/edit, availability lookup, archive/restore.
- Resident pages: list/search, create/edit, archive/restore.
- Lease pages: list/filter, detail timeline/status, create with availability check, edit upcoming terms, reschedule, cancel, check-in/check-out actions, account summary display.
- Confirmations showing consequences for archive/cancel/check-out; exception flags from backend; property timezone-aware date displays.
- Server error mapping for conflicts (room unavailable, version conflict, invalid state, archive blocked, last admin where relevant), CSRF/session expiry handling.
- Navigation appropriate to role; admin-only routes guarded and rendered conditionally.

### Tests and validation

- Vitest/RTL/MSW: forms, date-only handling, availability presentation, edit restrictions by lease state, state action confirmation, error mapping, route guards, hidden navigation vs API denial.
- Playwright against real Phase 4 backend and Phase 2 auth: admin creates property/managers/rooms/resident; manager sees only assigned property; schedules lease; checks in on the property-local date; checks out; verifies invoice appears and room is released; overlap conflict shown safely.
- Accessibility: keyboard/focus/dialog/label checks for lease and archive workflows.
- Typecheck/lint; no business arithmetic in components.

### Exit criteria

- Critical operations workflows work end-to-end against the real backend with verified tests.
- The UI never computes balances, payment status, availability eligibility, or overdue flags; it renders server results.
- Finance screens are explicitly not delivered yet.

---

## 9. Phase 7 — Frontend finance and dashboard

**Depends on:** Phase 5 verified backend and Phase 6 frontend patterns.

### Goal

Complete Release 1 staff finance UX: invoices, receipts, allocations, refunds, voids, lease account summary, and dashboard.

### Implementation deliverables

- Invoice list/filter (status, payment status, overdue), detail with lines and server totals, void confirmation/reason.
- Record payment flow: lease selection from detail/context, amount/method/reference/received date, allocation editor over outstanding invoices, credit remainder preview **from server responses only**, idempotency key generated once per intent and reused on retry.
- Payment detail with allocations/refunds; allocate existing credit with a per-command idempotency key reused on retry; void payment with warning that allocations are released; refund creation from payment credit; void refund.
- Lease account summary panel used consistently on lease and finance pages; dashboard cards for occupancy, lease exceptions, outstanding/overdue receivables.
- Clear double-submit prevention, server result handling after timeout (refetch, replay-safe retry), no optimistic money updates.
- ADMIN-visible user/management navigation from Phase 2 remains intact; no audit browser in Release 1.

### Tests and validation

- Vitest/RTL/MSW: payment form allocation math only as presentation of server values, ended-lease full-allocation rules shown from server errors, refund/void state handling, idempotency key reuse on retry for receipts, credit allocations, and refunds, regeneration for a new intent, dashboard rendering.
- Playwright with real backend: receive partial payment, allocate remainder, refund, void refund, void payment with allocation release, invoice void rejection when allocated, attempt double-submit and verify single receipt.
- Accessibility smoke for finance forms and destructive confirmations.
- Typecheck/lint; no floating-point money calculations.

### Exit criteria

- Every Release 1 finance workflow is usable end-to-end and verified against real endpoints.
- All money displays/statuses match server responses; retry behavior is demonstrated by tests.
- Dashboard and lease account are consistent with backend-computed fixtures.

---

## 10. Phase 8 — Hardening and Release 1

**Depends on:** Phases 1–7 and a feature-complete Release 1.

### Goal

A deployable, operable, security-reviewed Release 1 with evidence.

### Workstreams and deliverables

- **Contract:** confirm every implemented endpoint has OpenAPI schema coverage; contract tests run for success and representative errors; no documented Release 1 endpoint is missing; no deferred endpoint is exposed.
- **Security review:** auth/session fixation, CSRF, cookie flags, CORS/Origin behavior, RBAC matrix with real requests, property-scope 404s, password/invitation/reset flows, rate limits, input/size limits, IDOR scans, safe logs/audit, dependency and secret scan, security headers/CSP, `Cache-Control: no-store` on authenticated/login/session responses, and `Referrer-Policy: no-referrer` on token pages.
- **Data operations:** backup/restore drill, documented restore time/objective, migration apply procedure on a copy, forward-fix/rollback decision tree, expired-session/idempotency cleanup job, and verification that the initial least-privilege database roles from Phase 1 still deny `UPDATE`/`DELETE` on audit and other prohibited table operations.
- **Reliability:** worker restart/catch-up test in a deployed environment; readiness behavior during DB outage and schema-version mismatch; graceful shutdown; timeouts; log/request-ID tracing; no external mail inside transactions.
- **UX/accessibility:** Playwright suite for critical paths, cross-browser smoke, responsive staff workflows, accessibility checks on forms/tables/dialogs; consistent empty/loading/error states.
- **Performance sanity:** realistic sample data for list pages, invoice generation, dashboard; verify no unbounded queries in list endpoints; pagination enforced. No premature caching/microservices.
- **Delivery docs:** READMEs with setup, environment variable names, migration/seed/bootstrap, test commands, local mail sink, deployment topology, backup/restore, runbook, known limitations.
- **Release checklist:** version/tag, build artifacts, config/secrets checklist, release notes, rollback decision, final test evidence.

### Exit criteria

- All checks pass on the release candidate and are recorded.
- A backup restore has been demonstrated; a fresh environment can be set up from READMEs.
- Known limitations are published (staff-only, IDR-only, full-period non-prorated rent, no deposits/maintenance/portal/etc.).
- Product owner signs off Release 1. Only then is a feature labeled delivered.

---

## 11. Test matrix by phase

| Phase | Unit / pure rules | PostgreSQL integration and constraints | Concurrency / retry | HTTP contract and security | UX / E2E / accessibility |
| --- | --- | --- | --- | --- | --- |
| 0 | — | schema review | — | contract review | documentation checks |
| 1 | auth rules, expiry, policy | users, sessions, tokens, invitations, audit | duplicate invitations, last-admin updates | auth, CSRF, RBAC, OpenAPI lint | — |
| 2 | formatting, date-only helpers | — | duplicate submit guard | API client + MSW from OpenAPI | auth/admin UI, Playwright auth smoke |
| 3 | validation, scope policy | properties, assignments, rooms, residents, versions | duplicate/version updates | implementation contract tests | — |
| 4 | anchor dates, lease states, period/status formulas | leases, exclusion, invoices, sequences, audit | overlap, check-in race, worker/checkout | lease/invoice contract tests, scoping | — |
| 5 | ledger rules, refund/void rules, dashboard formulas | payments, allocations, refunds, idempotency | allocation/refund/void races, replays | money endpoint contracts, scoping | — |
| 6 | — | — | UI double-action prevention | — | property/lease flows, accessibility |
| 7 | server-value presentation, key reuse logic | — | double submit, retry replay | — | finance flows, voids, accessibility |
| 8 | — | restore/migration drill | deployed worker recovery | full regression and security review | full E2E, browser/a11y sweep |

Concurrency and ledger invariants require real PostgreSQL tests; they are never accepted on mocks alone. Frontend MSW handlers are generated from or checked against the OpenAPI schema so tests cannot drift into fictional responses.

---

## 12. Reporting and verification protocol

After each phase, produce a short report in the final response and, if useful, append it to a project log outside the frozen contract documents. Use this structure:

```text
Phase: <number and name>
Status: <complete | blocked | partially complete>
Completed: <deliverables actually implemented>
Files changed: <paths or repositories>
Contract changes: <none | list with approval reference>
Tests run: <command/type and result counts or link to output>
Validation evidence: <specific behaviors proven>
Not completed / deferred: <items and why>
Known issues/risks: <none or list>
Next phase ready: <yes/no and dependency>
```

Do not write "complete" for a bullet if the test command did not execute successfully. If a check fails, diagnose and fix within the phase; if it cannot be fixed, mark the phase partial and describe the failure. If a requirement change is discovered, pause implementation, update architecture/schema/API/roadmap with approval, then resume.

---

## 13. Risks and phase-level mitigations

| Risk | Where it bites | Mitigation / gate |
| --- | --- | --- |
| Product scope was assumed | Phase 0 approval | Explicit assumptions and approval gate before code |
| SMTP provider not ready | Phase 1 | Mailer interface plus local sink; provider setup is a Phase 8 release prerequisite |
| Auth/cookie security misconfigured | Phase 1/2 | Same-origin topology, cookie/CSRF tests, security review in Phase 8 |
| Lease overlap or overstay bugs | Phase 4 | Database exclusion/partial unique + row locks + concurrent tests; no client reliance |
| Billing date or timezone drift | Phase 4 | Pure anchor function, property timezone clock, boundary/leap tests, worker fake clock |
| Worker downtime or duplicate runs | Phase 4 | Idempotent period key, catch-up at checkout, advisory lock, recovery tests |
| Money duplicate/incorrect under retry | Phase 5/7 | Required idempotency keys, locks, derived balances, concurrency tests, no optimistic UI |
| Contract drift | All phases | OpenAPI artifact + contract tests + generated types; docs change control |
| Scope creep to deposits/maintenance/portal | All phases | Deferred list; new modules require design and roadmap update first |
| Docs outside version control | Phase 0 | Choose documentation placement before Phase 1 |
| No production rollback for data | Phase 8 | Verified backup/restore drill and forward-fix plan |

---

## 14. Release 2 and later backlog (not committed, not part of Release 1)

These items are ordered by suggested value and dependency. Each requires its own architecture/database/API updates and phase breakdown before implementation; no placeholder tables or endpoints are built in Release 1.

1. **Financial adjustments (highest operational value):** security-deposit liability ledger, manual invoice charges (fees/utilities), proration rules, credit notes, late-fee policy, and accounting for partial-period checkout. Requires new finance design, tax/rounding decisions, and invoice adjustment/credit-note rules. It must not mutate issued invoice lines or overload payments.
2. **Maintenance tickets:** requests, priority, status, assignments, property/room/resident links, and optional photos. Depends on Property/Room, Residents, and Leasing references. It should not change room availability unless explicitly designed.
3. **Notifications and reminders:** invoice due/overdue, check-in/check-out reminders, expiry of leases, receipts. Requires a transactional outbox and a delivery worker. No notification side effects inside core transactions.
4. **Resident portal:** resident accounts linked to resident records, separate ownership-scoped APIs, read/download invoices and receipts, maintenance submission. Requires a `RESIDENT` role, user-to-resident linking, and separate authorization matrix.
5. **Reporting and exports:** aging receivables, occupancy history, collections/refunds summaries, CSV/PDF export with sensitive-data controls. Build after real query needs are known.
6. **Operations expansion:** owner distributions, expenses, bank reconciliation, payment gateways, multi-currency, shared-room/bed leasing, organization-level multi-tenancy. These are separate product decisions, not minor increments.

The next decision after Release 1 sign-off should choose at most one of items 1–4 after validating actual operator needs.

---

## 15. Immediate next step

Phase 0 remains open until the product owner approves the scope and the open questions in architecture §12 and API §10, and chooses where the documentation will be version-controlled. After that approval, work starts with **Phase 1 — Backend foundation and identity**; no implementation should begin before that gate.
