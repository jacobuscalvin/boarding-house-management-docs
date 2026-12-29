# Boarding House Management System — System Architecture

| Field | Value |
| --- | --- |
| Status | **Proposed for approval** — no implementation has started |
| Document version | 1.0 |
| Date | 2026-12-29 |
| System | Boarding House Management System (BHMS) |
| Release covered | Release 1 (staff operations) |
| Companion documents | [Database design](./database-design.md) · [API specification](./api-specification.md) · [Development roadmap](./development-roadmap.md) |

> **Scope amendment — 2026-12-29.** The interactive 2D room floor plan feature has been implemented as a verified slice ahead of the full Release 1 plan. It adds floors, versioned layouts, public guest read access, minimal maintenance data, room attributes, tenant/reservation actions, and tenant/finance read projections. See [floor-plan-feature.md](./floor-plan-feature.md) for the implemented contract and the exact list of superseded assumptions (including staff-only access, deferred maintenance, layout tables, and the simplified finance/lease behavior of the slice). The rest of this document remains the long-term target architecture, not a claim that all of it is already built.

If two documents disagree, stop and resolve the discrepancy before writing code. Business rules are owned by this document, physical data rules by the database design, and the wire contract by the API specification.

---

## 1. Purpose and requirements analysis

### 1.1 Inputs and constraints

The only supplied requirements are the two application stacks and the two repository folders:

- `bhm-fe-react`: React 19, TypeScript, Vite.
- `bhm-be-go`: Go, PostgreSQL.

No product brief, existing domain model, branding, locale, payment provider, or deployment platform was supplied. The product scope below is therefore a **proposed Release 1**, not a discovered requirement. It is deliberately narrow enough to ship and verify, and it leaves explicit seams for later modules.

Mandatory constraints:

1. Backend and frontend are independent applications with explicit responsibilities.
2. The backend is the sole authority for business rules, calculations, and authorization.
3. The API contract is frozen before frontend integration begins.
4. Naming, errors, dates, money, and state transitions are consistent across both applications.
5. The design favors security, maintainability, and extensibility without adding infrastructure the first release does not need.

### 1.2 Release 1 scope

Release 1 is a **staff back-office application for one boarding-house business operating multiple properties**. It covers the operational loop from room inventory to rent collection.

| Capability | Included in Release 1 |
| --- | --- |
| Identity | Invite-only staff accounts, two roles (`ADMIN`, `MANAGER`), property assignments, secure sessions |
| Property setup | Multiple properties, timezone, grace period, property managers |
| Inventory | Rooms with a default monthly rent; archive and restore |
| Residents | Property-scoped resident records and emergency contacts; archive and restore |
| Tenancy | Whole-room monthly leases; reserve, check in, check out, cancel, planned-end updates |
| Billing | Automatic monthly rent invoices, due at period start, with configurable grace period |
| Collections | Manual receipts, allocation to invoices, unallocated credit, refunds, controlled voids |
| Reporting | One property dashboard with occupancy, lease exceptions, and receivables summary |
| Governance | Append-only audit trail, optimistic concurrency on editable master data, idempotent money commands |

Release 1 deliberately **does not include**:

- resident login or self-service;
- bed-level or shared-room leasing, or multiple primary residents on one lease;
- security-deposit holding, tracking, deduction, or refunds;
- automatic proration, credit notes, manual fee or utility charges, late fees, or tax;
- online payment gateways, bank reconciliation, accounting, expense tracking, or owner distributions;
- maintenance tickets, notifications/reminders, exports, or historical reports;
- multi-currency, foreign exchange, or invoice advance generation.

These are additive domains in §5.4, not hidden features of Release 1. In particular, a lease does not hold deposit money and an early checkout does not calculate a rent refund; both are deferred by rule, not by omission.

### 1.3 Proposed product assumptions

These assumptions require product-owner approval before Phase 1.

| ID | Assumption | Consequence if changed |
| --- | --- | --- |
| A-01 | Users of Release 1 are staff only. Residents are records, not accounts. | A resident role, ownership-scoped APIs, and account-to-resident linking must be designed. |
| A-02 | One business operates many properties. Properties are not separate tenants of a SaaS platform. | Add an organization/tenant boundary above properties. |
| A-03 | A room is rented exclusively to one primary resident. | Bed/room-sharing requires an occupancy model with per-occupant rent and shared balances. |
| A-04 | Rent is a monthly amount billed in advance for a whole monthly period; unused portions are not prorated. | Proration needs date-based daily rates, rounding rules, and credit notes. |
| A-05 | Release 1 currency is Indonesian rupiah (IDR), entered and stored as whole rupiah. Each property has one currency. | Multi-currency requires per-currency ledgers and reporting rules; another single currency needs a controlled schema/data change. |
| A-06 | Payments are recorded manually by staff after money is received outside the system. | A payment gateway adds payment intents, webhooks, reconciliation, and settlement state. |
| A-07 | A lease starts on its `startDate`; it cannot start earlier or later unless the manager first changes the upcoming lease dates. | Allowing late or early check-in without rescheduling changes billing-anchor rules. |
| A-08 | Residents are owned by one property. The same person renting at another property is a separate resident record. | A shared person directory needs cross-property identity and access rules. |
| A-09 | The default property timezone is `Asia/Jakarta`; each property may use another valid IANA timezone. | Fixed business timezone simplifies dates but reduces flexibility. |
| A-10 | Email delivery is available for invitations and password resets. | Without email, an out-of-band invitation flow must be designed. |

### 1.4 Architectural drivers

- **Correctness of money and occupancy.** Double occupancy and double payment are unacceptable. The database, not UI state, must make these failures hard and observable.
- **Operability by a small team.** One deployable backend, one static frontend, one PostgreSQL database. No microservices, message broker, cache, or search engine in Release 1.
- **Clear change boundaries.** Domains own their tables and rules. A future maintenance or deposit module must be addable without rewriting lease and payment logic.
- **Auditability.** Staff need to reconstruct who changed a lease, voided an invoice, or reversed a payment.
- **Security by default.** Least privilege, opaque sessions, CSRF protection, strong password hashing, safe logging, and no sensitive data in browser storage.

---

## 2. Repository baseline

Inspection on 2026-12-29 found:

```text
boarding-house-management/              (not a Git repository)
├── bhm-be-go/                           independent Git repository
│   ├── .git/                            branch main, tracking origin/main
│   └── README.md                        one placeholder line
├── bhm-fe-react/                        independent Git repository
│   ├── .git/                            branch main, tracking origin/main
│   └── README.md                        one placeholder line
└── docs/                                created by this architecture phase
```

Both application repositories have a single `Initial commit` and no framework code, conventions, tests, or API definitions. There are therefore no legacy decisions to preserve. The remotes are independent GitHub repositories for the backend and frontend.

**Documentation placement risk:** `docs/` sits outside both Git repositories and the workspace root is not a Git repository. The four documents are not version-controlled as written. Before Phase 1, choose one of:

1. create a small documentation/meta repository at the workspace root, or
2. keep this workspace as a parent repository containing both app repositories as subtrees, or
3. assign the docs to one canonical repository and link to them from the other.

Option 1 is recommended; it avoids duplicating contracts into both application repositories. This decision is required before implementation so contract changes have a review history.

---

## 3. Architecture overview

### 3.1 Principles

1. **Modular monolith.** One Go deployable, one PostgreSQL database, domain modules with explicit ownership. This keeps transactions and deployment simple while preserving boundaries.
2. **PostgreSQL is the source of truth.** Business invariants are enforced by constraints plus transaction-scoped service logic, not by the frontend.
3. **Server-authoritative state.** The frontend renders and collects input; it does not calculate balances, payment status, overdue state, occupancy, or eligibility.
4. **Same-origin web delivery.** The browser talks to `/api/v1` on the same origin as the SPA. This makes secure cookie authentication practical. Development uses a Vite proxy; production uses a reverse proxy.
5. **Explicit state machines.** Lease, invoice, payment, and refund transitions are named operations, not arbitrary field updates.
6. **Idempotent or serialized commands for money and occupancy.** The system must behave correctly under retries, two open browser tabs, and multiple staff members.
7. **Boring infrastructure.** PostgreSQL provides durability, concurrency control, and background-job coordination. The billing worker runs in the API process and uses a database lock.

### 3.2 System context

```mermaid
flowchart LR
    Staff["Staff user<br/>ADMIN or MANAGER"]
    subgraph Browser["Browser"]
        SPA["React 19 SPA<br/>bhm-fe-react"]
    end
    subgraph Origin["Same-origin deployment (TLS)"]
        Proxy["Reverse proxy<br/>static host and route /api"]
        API["Go HTTP API<br/>bhm-be-go"]
        Worker["Billing worker<br/>in-process"]
    end
    PG[("PostgreSQL 16+<br/>system of record")]
    SMTP["SMTP provider"]

    Staff -->|"HTTPS"| Proxy
    Proxy -->|"static assets"| SPA
    SPA -->|"JSON /api/v1<br/>session cookie + CSRF header"| Proxy
    Proxy -->|"/api/*"| API
    API -->|"SQL via pgx"| PG
    Worker -->|"SQL + advisory lock"| PG
    API -->|"invitation and reset email"| SMTP
```

The browser never reaches PostgreSQL directly. The backend does not serve the SPA in production; a reverse proxy serves the built frontend and forwards `/api/*`. This keeps the applications independently buildable and deployable while preserving a single browser origin.

### 3.3 Runtime topology

| Component | Runtime | Responsibility |
| --- | --- | --- |
| `bhm-fe-react` | Static assets in a browser | UI, routing, form ergonomics, accessibility, server-state caching, safe display of server-computed data |
| `bhm-be-go` HTTP server | One process, horizontally scalable behind a proxy | REST API, authentication, authorization, validation, transactions, audit writes, JSON serialization |
| Billing worker | Goroutine in the same backend deployable, guarded by a PostgreSQL advisory lock | Idempotently issues rent invoices when billing periods start |
| PostgreSQL | Managed or self-hosted database | Durable state, relational constraints, transactional consistency, backups |
| Reverse proxy | TLS termination and routing | HTTPS, security headers, `/api` routing, static SPA fallback |
| SMTP provider | External service | Invitation and password-reset delivery; no marketing or notification pipeline in Release 1 |

**Scaling:** HTTP handlers are stateless. All session state is in PostgreSQL. Multiple API replicas are safe because billing runs under a lock and invoice creation has a unique constraint. The initial deployment can use one replica. Rate limiting may be per replica in Release 1; put coarse IP limits at the proxy if multiple replicas are used before a shared limiter is added.

### 3.4 Responsibility split

| Concern | Backend | Frontend |
| --- | --- | --- |
| Identity and access | Authenticate, issue/revoke sessions, enforce CSRF, load current role and property assignment on every request, deny by default | Hide unreachable navigation, handle `401`/`403`, never treat hidden UI as security |
| Domain validation | Authoritative validation, state transitions, cross-record rules, availability, money arithmetic | Input constraints and helpful messages only; display server field errors |
| Money or dates | Store integer IDR, derive invoice/payment balances, due/overdue state, billing periods, timezone-aware business dates | Format amounts and dates, parse/emit dates without timezone drift; no local balance arithmetic |
| Persistence | Transactions, row locks, constraints, migrations, backup/restore requirements | No database knowledge; no direct object-storage or SQL access |
| Concurrency | Versions, unique/exclusion constraints, idempotency keys | Send current `version`; disable duplicate submits; generate idempotency keys per money command |
| Documentation | Own machine-readable API contract and migrations | Consume generated API types; keep client usage consistent with the contract |

### 3.5 Key technical decisions

| Decision | Choice | Rationale |
| --- | --- | --- |
| Backend shape | Single Go binary with domain modules | Strong boundaries without distributed-system cost |
| HTTP layer | `net/http` with `chi` router; JSON only | Small, explicit middleware and handlers |
| Data access | `pgx/v5` with SQLC-generated typed queries; numbered SQL migrations (goose) | Type-safe SQL, no ORM magic, clear migrations |
| API description | OpenAPI 3.1 file published in Phase 1, generated TypeScript types | Contract-first frontend integration and drift checks |
| Authentication | Opaque server-side session in an `HttpOnly` cookie; CSRF token in memory | Revocable, no JWT key management, no token in browser storage |
| Money | Integer whole IDR in `BIGINT` and JSON integers | No floating-point errors; matches Release 1 currency rule |
| Concurrency | `version` on editable master data; row locks and constraints for state and money | No lost edits; safe financial transitions |
| Background billing | In-process worker + PostgreSQL advisory lock + unique invoice key | No extra scheduler or queue in Release 1 |
| Frontend state | TanStack Query for server state; React Router; local/context state for UI only | Avoids a global store duplicating server data |
| Forms | React Hook Form + Zod for UX; server remains authoritative | Good form ergonomics without duplicating business rules |
| Styling | Tailwind CSS with a small local accessible component layer | Consistent UI without coupling domains to a heavy kit |
| Frontend authorization | Route guards and conditional navigation are convenience only | Every API call is independently authorized |

---

## 4. Business domains and dependencies

### 4.1 Module map

```mermaid
flowchart BT
    IAM["Identity and Access<br/>users, sessions, assignments"]
    Property["Property and Room<br/>properties, rooms, settings"]
    Resident["Residents<br/>resident records"]
    Leasing["Leasing<br/>leases and occupancy"]
    Billing["Billing<br/>rent invoices"]
    Payments["Payments and Credits<br/>receipts, allocations, refunds"]
    Dashboard["Dashboard<br/>read-only summary"]
    Audit["Audit<br/>append-only evidence"]
    Workflows["Application workflows<br/>cross-module use cases"]

    Leasing --> Property
    Leasing --> Resident
    Billing --> Leasing
    Billing --> Property
    Payments --> Billing
    Payments --> Leasing
    Dashboard --> Property
    Dashboard --> Leasing
    Dashboard --> Billing
    Dashboard --> Payments
    Workflows --> Property
    Workflows --> Resident
    Workflows --> Leasing
    Workflows --> Billing
    Workflows --> Payments
```

Arrows mean "may call the target module's public service or query interface." They do not authorize direct access to another module's tables. Application workflows are a composition layer, not a domain: they may depend on all domain modules, but no domain module may import the workflow package. The Audit module receives append-only events from every module and has no domain dependencies. IAM authorization is applied by the HTTP layer and by each module's service boundary using an actor/access context.

### 4.2 Domain catalogue

| Domain | Release 1 responsibilities | Owns | Depends on | Does not own |
| --- | --- | --- | --- | --- |
| Identity and Access (IAM) | Staff invitations, credentials, login/logout, session lifecycle, CSRF, roles, property assignments, authorization policy | `users`, `sessions`, `auth_tokens`, `property_assignments` | Property identifier for assignment validation | Resident identities; tenancy records |
| Property and Room | Property profile, timezone, grace period, room inventory, default rent, archive lifecycle | `properties`, `rooms` | Nothing in the write model | Lease availability (derived by Leasing) |
| Residents | Property-scoped resident contact and emergency-contact records | `residents` | Nothing in the write model | Accounts, leases, balances |
| Leasing | Lease scheduling, room hold, state machine, check-in/check-out transitions, check-in and checkout exception flags | `leases` | Property/Room, Residents, property-local clock | Invoice totals, payments, overdue money state, cross-module transaction ownership |
| Billing | Monthly billing anchors, invoice generation, invoice lines, invoice voiding, invoice payment-state projection, financial document numbering | `invoices`, `invoice_line_items`, `document_sequences` for all financial document types | Leasing, property settings | Receipts, allocations, refunds |
| Payments and Credits | Receipts, allocations to invoices, unallocated credit, refunds, voids, payment/credit projections, idempotent money-command records for its endpoints | `payments`, `payment_allocations`, `refunds`, `idempotency_keys` | Billing, Leasing | Changing invoice totals, lease status, or document numbering |
| Dashboard | Read-only property summary for staff | No write tables | Public query interfaces of Property, Leasing, Billing, Payments | Stored balance snapshots |
| Audit | Append-only event capture and administrative investigation support | `audit_events` | Actor context passed by callers | Domain state; it is never used to authorize a request |

Every property-owned record includes `property_id`. Rooms, residents, leases, invoices, payments, and refunds must agree on that property. The database design uses composite foreign keys and application checks to prevent cross-property references.

### 4.3 Domain dependency rules

- Domain-to-domain dependencies point in the direction shown above. The only module that may depend on several write domains without creating a domain cycle is `internal/workflow`; no domain module imports it. Shared repositories that create cycles between domain modules are forbidden.
- Cross-module reads use exported query/service methods, not another module's SQL package. Read-only dashboard composition may call multiple query interfaces; it never writes.
- `internal/workflow` owns cross-module use cases and their transaction boundaries. In Release 1 these include lease check-in (Leasing transition plus Billing first-invoice issuance), checkout (Billing catch-up plus Leasing end), lease account summary (Billing and Payments projections), and property/room/resident archive or restore when dependent lease or finance records must be checked. HTTP handlers for these use cases call the workflow; lower-level domain services accept a transaction-scoped context and never begin or commit nested transactions. Dashboard remains a read-only module composed from domain query interfaces.
- A module owns its public domain errors. The HTTP layer maps them to stable API error codes; another module does not inspect SQL errors.
- Modules may share platform packages for IDs, time, money validation, configuration, transactions, and mail transport. Platform code contains no domain rules.
- Direct foreign keys across module-owned tables are allowed for database integrity. Code must still use the owning module's service to mutate those tables.

### 4.4 Extension domains (not in Release 1)

| Future domain/surface | Dependency | Integration seam |
| --- | --- | --- |
| Deposits and adjustments | Leasing, Billing, Payments | Separate deposit liability ledger and credit-note/invoice-adjustment records; never mutate issued invoice totals or add a mutable deposit-balance column |
| Maintenance | Property/Room, Residents, Leasing | Ticket aggregate referencing property, optional room, optional resident, optional lease; does not block room availability unless a future rule explicitly says so |
| Notifications | Leasing, Billing, Payments | Add a transactional outbox when asynchronous delivery is introduced; do not send from inside database transactions |
| Resident portal | IAM, Residents, Leasing, Billing, Payments | Add a `RESIDENT` role and an explicit user-to-resident link; use separately scoped read/command endpoints for the resident's own leases and documents |
| Expenses and accounting | Property | A new ledger module; it must not be mixed into invoice/payment tables |
| Reporting and exports | All read models | Build read-only projections or materialized views after real query shapes are known; do not pre-optimize in Release 1 |

---

## 5. Backend architecture

### 5.1 Shape and request lifecycle

The backend is organized by business capability, not by generic controller/service/repository layers across the whole codebase. A typical module contains HTTP handlers, request/response mapping, application services, domain rules, and its SQL-backed store. Platform concerns are separate.

A request passes through:

1. Request-ID, structured logging, panic recovery, body-size and timeout limits.
2. Authentication: hash the session cookie and load a live session and `ACTIVE` user from PostgreSQL. Role and property assignments are read from current state on every request, never trusted from the cookie.
3. CSRF validation for unsafe methods on authenticated routes.
4. Handler decoding and syntactic validation.
5. Delegation to a single domain service or to an application workflow for the use case; authorization and business validation run under a transaction where needed.
6. Persistence with parameterized SQL and explicit row locks/constraints.
7. Audit write in the same transaction for auditable mutations.
8. Domain result mapped to the standard success or error envelope.

Handlers do not contain SQL or financial arithmetic. Store packages do not decide business policy.

### 5.2 Transactions and concurrency

| Operation | Transaction boundary and guards |
| --- | --- |
| Create/update master data | Transaction; check version with `UPDATE ... WHERE id = $1 AND version = $expected`; increment version; reject stale writes with `VERSION_CONFLICT` |
| User role/status changes | Take a transaction-scoped advisory lock for administrator membership, re-check the last-active-admin rule under that lock, then update; this prevents two concurrent demotions from leaving zero admins |
| Create lease / change upcoming dates | Lock the room and resident rows against concurrent archive/restore; validate property, room, resident, date, and overstay rules; rely on the room exclusion constraint for interval overlap; reject conflicts with `ROOM_UNAVAILABLE` |
| Check-in | Workflow transaction locks lease; verify `UPCOMING`, today equals `startDate` in property timezone, no other active lease; Leasing sets `ACTIVE`; Billing creates the first rent invoice idempotently |
| Checkout | Workflow transaction locks lease; verify `ACTIVE`; Billing catches up missing invoices for started billing periods; Leasing then sets `ENDED`; checkout is not blocked by a receivable or credit |
| Recurring invoice generation | Worker takes advisory lock; for each active lease, lock the lease row, insert the missing period's invoice under the unique `(lease_id, billing_period_start)` constraint; concurrent checkouts and workers serialize on the lease lock |
| Create payment with allocations | One transaction; take the property lock and lock the lease row (serializing with check-in/checkout); insert the receipt; validate and lock invoices in ID order; enforce available credit, ended-lease full-allocation, and invoice balances; insert immutable allocations; audit |
| Allocate existing credit | Lock payment and invoice; enforce posted payment, same lease, sufficient unallocated credit, issued invoice with enough balance; insert allocation |
| Void payment | Lock payment; reject if any posted refund exists; mark void and release allocations atomically; invoices reopen without changing invoice rows/status |
| Create/void refund | Lock payment (and refund for void); enforce unallocated credit and posted state; write audit |
| Archive/restore property, room, or resident | Lock the target property, room, or resident row, then validate dependent leases and finance records. Dependent commands take compatible locks on those rows before validating that the parent is active. An exclusive property lock for archive/restore therefore serializes against all property-scoped mutations. |

PostgreSQL isolation is `READ COMMITTED` by default. Correctness comes from explicit row locks and database constraints, not from hoping reads are isolated. Commands acquire locks in a global hierarchy: property, then room/resident, then lease, then payment, then invoices in ascending ID order. Commands that do not need a parent lock simply enter the hierarchy at the first row they need. This documented order avoids deadlocks. Administrator-membership changes use a separate transaction-scoped advisory lock. Financial aggregate invariants are tested under concurrent requests and are not left solely to UI button disabling.

### 5.3 Background billing worker

The worker is part of `bhm-be-go`, started by `cmd/api`. It runs periodically (for example, every minute) and is idempotent, not a one-shot midnight job.

For every `ACTIVE` property, it finds `ACTIVE` leases with missing rent invoices for billing periods whose `billingPeriodStart` is on or before the current date in the property's timezone. New periods stop once a lease is `ENDED`. When a worker is down across a period boundary, the next run catches up on the missing period. The unique invoice-period constraint prevents duplicates, and the worker takes a PostgreSQL advisory lock so replicas do not duplicate work.

Check-in creates the first invoice in its own transaction so a resident is never checked in without a bill. Checkout performs a final catch-up for started periods while still active. The complete timing rule is BR-07 and BR-08 in §7.1.

### 5.4 Planned backend layout

```text
bhm-be-go/
├── cmd/
│   ├── api/                    # HTTP server, worker wiring, graceful shutdown
│   └── bhm-admin/              # one-time bootstrap admin creation; no default password
├── internal/
│   ├── auth/                   # users, sessions, tokens, CSRF, assignments, policy
│   ├── property/               # properties, rooms
│   ├── resident/
│   ├── leasing/
│   ├── billing/
│   ├── payment/
│   ├── dashboard/
│   ├── audit/
│   ├── workflow/               # cross-module transactions and composed reads
│   └── platform/               # config, db, ids, clock, mailer, HTTP middleware, errors
├── migrations/                 # numbered SQL migrations
├── api/openapi.yaml            # frozen machine-readable contract from Phase 1
├── queries/                    # sqlc inputs; generated code stays out of hand edits
├── go.mod
└── README.md                   # setup, env, test commands, migration procedure
```

Each domain package may contain `handler.go`, `service.go`, `store.go`, `model.go`, and focused files for complex rules. Keep files cohesive; do not create a generic repository abstraction over SQL. Tests live beside the package they test, with full HTTP/database suite tests under the appropriate package or a `tests/` package at the repository root.

### 5.5 Naming conventions

| Surface | Convention | Example |
| --- | --- | --- |
| Go packages and files | Lowercase, no underscores in package names | `internal/payment`, `service.go` |
| Database | `snake_case`; plural tables; singular columns; `_id` foreign keys | `payment_allocations.lease_id` |
| JSON and query parameters | `camelCase` | `plannedEndDate`, `propertyId` |
| REST paths | Plural, lowercase, kebab-case for multiword resources; IDs as path segments | `/api/v1/leases/{leaseId}` |
| Enum values | `UPPER_SNAKE_CASE` | `PARTIALLY_PAID` |
| Money fields | Integer amount, no suffix; currency is explicit on resources that carry money | `monthlyRent`, `amount`, `currency` |
| Timestamps | `...At`, RFC 3339 UTC in JSON, `TIMESTAMPTZ` in PostgreSQL | `checkedInAt` |
| Business dates | `...Date`, `YYYY-MM-DD`, `DATE` in PostgreSQL | `billingPeriodStart` |
| Error codes | `UPPER_SNAKE_CASE` | `ROOM_UNAVAILABLE` |
| TypeScript | `camelCase` values, `PascalCase` components/types, `useX` hooks | `LeaseStatus`, `useLease` |
| Routes/files | Feature folders; files kebab-case unless a component file | `features/leases/pages/lease-detail-page.tsx` |

---

## 6. Authentication and authorization

### 6.1 Session model

- Successful login creates a random 256-bit session token, returned only in a cookie. The database stores only its SHA-256 hash.
- Cookie attributes: `HttpOnly`, `Secure` in production, `SameSite=Lax`, `Path=/`, no `Domain`. Production name uses the `__Host-` prefix. Local development may disable `Secure` and use a non-prefixed name over localhost.
- The session also holds a random CSRF token. It is returned only in the login/session JSON response and kept in frontend memory. State-changing authenticated requests must send it in `X-CSRF-Token`.
- Idle timeout is 8 hours; absolute lifetime is 24 hours. `last_seen_at` is updated at most every five minutes to limit write amplification.
- Login always issues a new session. Logout revokes the current session. Suspension, password reset, and a password change revoke the affected sessions; a password change keeps the current session and revokes the others. Suspension also revokes outstanding invitation/reset tokens.
- Role and property assignments are resolved from the database per request. A role change or property unassignment takes effect immediately without waiting for session expiry.

Unauthenticated unsafe routes (login, forgot/reset password, accept invitation) validate `Origin` against the configured public origin where present and do not rely on an authenticated CSRF token. Authenticated unsafe routes require both a valid session and CSRF token. All state-changing browser requests are same-origin; CORS is not enabled for Release 1. A Vite development proxy makes frontend and API same-origin during development.

### 6.2 Login flow

```mermaid
sequenceDiagram
    actor User
    participant SPA
    participant API
    participant DB

    User->>SPA: Submit email and password
    SPA->>API: POST /api/v1/auth/login
    API->>DB: Load user by normalized email
    API->>API: Verify Argon2id hash and ACTIVE status
    API->>DB: Create session with hashed token and CSRF token
    API-->>SPA: 200 user, csrfToken, expiresAt and Set-Cookie
    SPA->>SPA: Keep CSRF token in memory only
    SPA->>API: GET /api/v1/auth/session after reload
    API->>DB: Validate session token, TTL, revocation and user status
    API-->>SPA: 200 user, csrfToken, expiresAt
    SPA->>API: Unsafe request with cookie and X-CSRF-Token
    API->>DB: Verify session, CSRF and current role/assignments
```

Failed logins return one generic error and are rate limited by IP and normalized account identifier. Invited or suspended accounts cannot log in. Passwords are hashed with Argon2id using a per-password salt and calibrated parameters; hashes are re-encoded on successful login when parameters change.

### 6.3 Invitations and password reset

- An `ADMIN` creates an `INVITED` user. The backend creates a single-use, hashed, 48-hour invitation token and emails a link to the public frontend route that accepts it. The API never returns the raw token.
- Accepting an invitation sets the password, marks the user `ACTIVE`, consumes the token, and invalidates other outstanding invitation tokens. The user then logs in normally. Acceptance locks the user row and consumes the token with a conditional update that requires it to be unused, unrevoked, and unexpired; concurrent acceptance attempts therefore have exactly one winner.
- Forgot-password always returns `202`, whether or not the email exists. A reset email is sent only for an `ACTIVE` account that already has a password; invited and suspended accounts get the same generic response without an email. A reset token is single-use, hashed, valid for 30 minutes, and delivered by email. Reset consumes the token, sets the new password, and revokes all sessions. It also locks the user row and uses the same single-use conditional consumption as invitation acceptance.
- Admin-triggered resend and forgot-password issuance lock the user row, revoke earlier outstanding tokens of the same purpose, and insert the replacement in one transaction. A partial unique index allows at most one unrevoked, unused token per user and purpose. Email delivery failure is logged without the token; the admin can resend. Invitations cannot be withdrawn in Release 1; they are superseded by resend or expire.
- The initial administrator is created by the `bhm-admin` CLI with an interactively supplied password or a generated one-time credential. There is no default password and no public signup endpoint. It is never exposed through an unauthenticated API route.

### 6.4 Authorization model

Authorization combines a role with property scope:

- **ADMIN** can perform all operations, manage users, create/archive/restore properties, change property settings, and assign managers. Admin-only operations are called out in the API contract.
- **MANAGER** can operate only on assigned properties: rooms, residents, leases, invoices, payments, and refunds within those properties. A manager cannot create or configure properties, manage users or assignments, or change property settings.
- Authorization is deny-by-default. A manager requesting a record in an unassigned property receives `404` to avoid confirming the record exists. A manager attempting an admin-only action on an assigned property receives `403`.
- A manager can access a property only while the assignment exists and both user and property are active for the command. Archived properties are read-only for managers.

| Action | ADMIN | MANAGER (assigned property) |
| --- | --- | --- |
| Login, session, own password change | Yes | Yes |
| List/view properties | All | Assigned only |
| Create/archive/restore property; update property settings | Yes | No |
| Assign/remove property managers | Yes | No |
| Create/invite/suspend users; change roles; resend invitations | Yes | No |
| Create/edit/archive rooms and residents | Yes | Yes |
| Create/edit leases, check in, check out, cancel | Yes | Yes |
| Issue automatic invoices via worker | System | System |
| Void invoice | Yes | Yes |
| Record payment, allocate credit, create refund | Yes | Yes |
| Void payment or refund | Yes | Yes |

Future resident access must be a separate role with ownership-based policies, not a reuse of `MANAGER`.

### 6.5 Account safety rules

- The last `ACTIVE` administrator cannot be suspended or demoted.
- An administrator cannot suspend or demote themselves.
- Changing a user from `MANAGER` to `ADMIN` removes property assignments; changing an `ADMIN` to `MANAGER` grants no property access until assignments are added.
- Administrator membership changes serialize through a transaction-scoped advisory lock: the last-active-admin check and all role/status updates happen while holding it, so two administrators cannot concurrently demote or suspend each other into an empty administrator set.
- Account status transitions are explicit: `INVITED` can move only to `ACTIVE`, and only by accepting a valid invitation; generic user updates cannot change an invited account's status. `ACTIVE` and `SUSPENDED` accounts may move between those two states through admin updates. An invited account may be renamed or assigned a different role, but cannot sign in and is not counted as an active administrator. Invitations are not withdrawable in Release 1.
- `SUSPENDED` users retain their history and assignments but cannot authenticate; suspension revokes sessions and outstanding invitation/reset tokens. Reactivation restores login; assignments are intentionally not deleted on suspension.
- Users are never hard-deleted. History must remain attributable.

### 6.6 Security controls

- HTTPS only in production; HSTS at the proxy; secure cookie flags; strict Content-Security-Policy and standard security headers.
- No session token, password, invitation/reset token, or CSRF token in `localStorage`, `sessionStorage`, logs, audit metadata, or URLs except the one-time email-link query parameter on the public acceptance page.
- Login, session, and all authenticated API responses set `Cache-Control: no-store`; public acceptance/reset pages send `Referrer-Policy: no-referrer`. The frontend reads a one-time token from the URL, removes it from browser history, and proxy logs must redact query strings on those page routes.
- Request size limit (1 MiB), JSON-only, unknown request fields rejected, bounded string lengths, parameterized SQL, server-side timeouts, graceful shutdown.
- Structured logs include request ID, route template, status, latency, and actor ID where available. Never log request bodies for auth, resident, or money routes.
- Rate limiting on login, forgot/reset password, invitation acceptance, and money mutations, with `429` and `Retry-After`. Proxy-level IP limits complement application limits.
- SMTP credentials, database URL, and signing/session material come from environment or a secret manager, never committed. Example environment files contain names only.
- Dependency vulnerability scanning, secret scanning, and static analysis are CI gates from Phase 1.
- Resident contact details are personal data: list/detail access is restricted by role and property, and logs/exports must not expose them unnecessarily.

---

## 7. Critical business rules and edge cases

### 7.1 Business rules

| ID | Rule |
| --- | --- |
| BR-01 | Every room, resident, lease, invoice, payment, and refund belongs to exactly one property. Cross-property references are rejected. Managers can access only assigned properties. |
| BR-02 | Release 1 uses whole IDR. Monetary JSON values and database columns are integers; rents, receipts, allocations, refunds, and invoice line amounts must be greater than zero. Division and floating-point money are forbidden. |
| BR-03 | A lease is created `UPCOMING`; valid transitions are `UPCOMING → ACTIVE → ENDED` and `UPCOMING → CANCELED`. No transition is reversible. |
| BR-04 | Check-in requires status `UPCOMING`, property-local today equal to `startDate`, an active property, an active room, an active resident, and no other `ACTIVE` lease on the room. It records the actual server time as `checkedInAt`. |
| BR-05 | Check-in is allowed only on `startDate`. To check in later, staff must first change the upcoming lease's `startDate` to today, subject to availability rules. A missed start is flagged, never auto-canceled or auto-billed. |
| BR-06 | No two `UPCOMING` or `ACTIVE` leases on one room may have overlapping planned intervals `[startDate, plannedEndDate)`, with no end meaning open-ended. When an `ACTIVE` lease is open-ended or its planned end is today or earlier, no new `UPCOMING` lease for that room may be created until it is checked out. Checkout of the previous active lease is always required before a later lease can check in, even if planned dates do not overlap. The overstay guard applies to creation of a new upcoming lease, not to editing an existing upcoming lease; an existing upcoming lease still may not overlap another planned interval. |
| BR-07 | Rent is monthly, billed in advance for the full period, due on `billingPeriodStart`. Let `A` be lease `startDate` and `P(n)` be the date in month(`A`) + *n* whose day is `min(day(A), last day of target month)`; the original anchor day is preserved across periods. Period *n* is `[P(n), P(n+1))`: it starts at `P(n)`, ends at `P(n+1)` exclusive, and the invoice's `billingPeriodEnd` is `P(n+1)`. For a Jan 31 anchor, P0=Jan 31, P1=Feb 28 (or Feb 29), P2=Mar 31; periods are `[Jan 31, Feb 28)`, `[Feb 28, Mar 31)`, and `[Mar 31, Apr 30)`. There is no proration and no automatic late fee. |
| BR-08 | An invoice is created automatically for each monthly rent period starting while a lease is `ACTIVE`, except the first, which is created atomically at check-in. Billing continues past `plannedEndDate` for as long as the lease remains `ACTIVE`; the planned end is an expectation, not an automatic checkout. On checkout, any missing invoices for periods starting on or before the checkout local date are created before the lease ends. A rent invoice is unique per lease and period; it is issued immediately and is never edited. Voiding is only allowed with no posted allocations, requires a reason, is irreversible, and does not auto-regenerate that period. |
| BR-09 | Checking out is never blocked by an unpaid invoice or unallocated credit. It stops future periods but does not reverse or prorate a period that has started. Future-dated periods were never invoiced. |
| BR-10 | There is one invoice line of type `RENT` per Release 1 invoice. Invoice totals, paid amounts, outstanding balances, and payment status are derived from immutable lines and posted allocations; they are not client-supplied or stored as editable totals. |
| BR-11 | Receipts can be recorded only for `ACTIVE` or `ENDED` leases. A receipt may allocate at most its amount and may not overallocate an invoice or span leases. Any remainder is unallocated credit on that payment. For an `ENDED` lease, a new receipt must be fully allocated at creation; existing credit may still be allocated to open invoices or refunded. No receipts or credits exist for `UPCOMING` or `CANCELED` leases. |
| BR-12 | Allocations are immutable rows. Voiding a posted payment releases all of its allocations atomically and reopens those invoices. A payment with any posted refund cannot be voided until those refunds are voided. A refund is created only from a payment's unallocated credit, reduces that credit, and may be voided to restore credit. Credit never transfers automatically between leases. |
| BR-13 | An issued invoice is overdue when it has a positive outstanding balance and property-local today is later than `dueDate + gracePeriodDays`. Grace changes evaluation immediately; there is no stored overdue flag and no automatic fee. |
| BR-14 | All business-day decisions use the property's IANA timezone. Timestamps are stored as UTC instants; invoice, lease, and business dates are `DATE` values. Month-end and leap-year dates use direct anchor arithmetic, not repeated month addition. |
| BR-15 | Rooms and residents cannot be archived while they have an `UPCOMING` or `ACTIVE` lease, and cannot be edited while archived. An archived property is read-only: no operational or financial mutations are allowed until it is restored. A property can be archived only with no `UPCOMING`/`ACTIVE` leases, no issued invoice with an outstanding balance, and no unallocated credit. |
| BR-16 | A receipt, an allocation of existing credit, or a refund is created only with an idempotency key. Retrying the same key and payload returns the original result; reusing the key with a different payload is rejected. Recurring invoices are idempotent through the lease-period unique constraint. |
| BR-17 | Every material mutation writes an audit event in the same transaction. Audit events are append-only, identify actor (or system worker), action, entity, property where applicable, time, and request ID, and omit credentials and unnecessary personal data. |
| BR-18 | Master-data edits use optimistic concurrency: the client sends the current `version`; a stale version returns `409 VERSION_CONFLICT`. State actions do not rely on client `version`; database locks and state checks serialize them. |
| BR-19 | Invoice numbers, payment numbers, and refund numbers are non-reused sequential document numbers per property, document type, and local calendar year: `INV-{propertyCode}-{YYYY}-{NNNNNN}`, `PAY-...`, `REF-...`. Sequence allocation happens in the same transaction as document creation. |
| BR-20 | Records with financial or occupancy history are never hard-deleted. Archiving and voiding preserve history. A canceled lease with no check-in has no invoices; a lease that has been checked in can never be canceled, only checked out. |
| BR-21 | The room and resident on a lease are immutable. While `UPCOMING`, staff may edit `startDate`, `plannedEndDate`, and `monthlyRent` subject to the same date, rent, and interval-conflict rules as creation; the overstay creation guard does not apply when editing an existing upcoming lease. While `ACTIVE`, staff may edit only `plannedEndDate` (including clearing it), subject to overlap rules; rent and the billing anchor are fixed. `ENDED` and `CANCELED` leases are not editable. |

### 7.2 Edge-case handling

| Edge case | Expected behavior |
| --- | --- |
| Two staff create leases for the same room and dates concurrently | The exclusion constraint permits at most one; the other transaction gets `409 ROOM_UNAVAILABLE`. |
| Current tenant stays past `plannedEndDate` while a later lease is `UPCOMING` | Later lease may exist but cannot check in until the active one checks out. Both show exception flags; the manager must check out the active lease or cancel the upcoming one. An existing upcoming lease may be given new dates during the overstay (overlap rules still apply), but no new upcoming lease may be created for that room until the active stay is checked out. |
| Staff forget to check in on `startDate` | Lease remains `UPCOMING`, room stays held, and `isCheckInOverdue` becomes true. Staff reschedules `startDate` to today (subject to conflicts) and checks in, or cancels. |
| An earlier upcoming lease misses its start while a later upcoming lease is scheduled | The earlier lease stays `UPCOMING` and flagged until staff reschedule or cancel it; it does not auto-expire. The later lease may check in on its own start date only if no lease is `ACTIVE` and no planned interval overlaps. |
| Check-in and cancel/check-in on two tabs race | Lease row lock and state checks allow exactly one transition; the loser gets `409 INVALID_STATE`. |
| Month-end anchor across February or leap year | Period boundaries are computed from the original anchor: P0=Jan 31, P1=Feb 28 (or 29), P2=Mar 31, P3=Apr 30. Each invoice covers `[P(n), P(n+1))`; intermediate clamping does not shift later anchors. |
| Checkout during an already-started period | That period's invoice stands in full. No new invoice is generated for a period starting after checkout. Checkout on a period-start date still owes that started period; checkout catch-up runs before the lease becomes ended. |
| Worker is down on a billing date | The next worker run issues the missing invoice with the period's due date; a lease-level unique key prevents a second invoice. A later checkout also catches up started periods. |
| Worker and checkout race on the period-start date | Both lock the lease row. Either the invoice is created before checkout catch-up or checkout creates it; the result is exactly one invoice for the started period. If checkout commits first on a later date, the worker sees `ENDED` and does not bill future periods. |
| Payment request is retried after a timeout | A repeated `Idempotency-Key` with the same payload returns the stored response; the payment and allocations are not duplicated. |
| Two payments try to consume the same unallocated credit or pay the last invoice balance | Payment/invoice row locks serialize them; the second gets a validation failure if it would exceed available credit/balance. |
| A receipt for an active lease races with checkout | Both commands lock the lease row. If checkout wins, the receipt sees an ended lease and must be fully allocated at creation; if the receipt wins, it may create credit while the lease is still active, and checkout then proceeds with that existing credit. An ended lease can never gain new unallocated credit. |
| Payment is voided after allocations, before any refund | Payment becomes `VOIDED`; its allocations stop counting, invoices reopen, audit records the reversal. Re-recording a corrected receipt is a new payment. |
| Refund exists, then staff try to void the payment | Rejected with `409 PAYMENT_HAS_REFUNDS`; void the refund first if correction is intended. |
| Invoice has a partial payment, then staff try to void it | Rejected until the posted payment is voided, releasing its allocations. A refund consumes only unallocated credit and cannot remove an allocation from an invoice. |
| Lease reaches `ENDED` with no refundable credit but a balance due | Allowed. The resident/lease remains collectible; later receipts for that ended lease must be fully allocated. |
| Manager accesses a property they are not assigned to | `404 NOT_FOUND`, regardless of whether the ID exists. |
| Last active admin tries to self-suspend/demote, or another admin tries to demote them | Self-operations are rejected with `409 INVALID_OPERATION`; an operation that would remove the final active administrator is rejected with `409 LAST_ADMIN`. At least one active admin always remains. |
| Role or assignment changes while a session is open | Next request reloads current role/assignments and enforces them immediately. |
| System/browser clock differs around midnight | Lease/billing/overdue decisions use backend time in the property timezone, not browser time. |

---

## 8. Frontend application architecture

### 8.1 Technology and structure

React 19 with strict TypeScript and Vite. React Router handles routes, TanStack Query owns server-state caching and invalidation, React Hook Form with Zod provides form UX, and Tailwind CSS with a small local accessible component layer handles presentation. The API layer is typed from the backend's OpenAPI document; hand-written fetch calls with ad-hoc response types are not allowed for domain resources.

```text
bhm-fe-react/
├── src/
│   ├── app/                    # providers, router, layouts, error boundary, query client
│   ├── features/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── properties/
│   │   ├── rooms/
│   │   ├── residents/
│   │   ├── leases/
│   │   ├── billing/
│   │   ├── payments/
│   │   └── dashboard/
│   │       # each: api/, components/, pages/, schemas/, hooks as needed
│   ├── shared/
│   │   ├── api/                # generated schema/types, fetch wrapper, error class, CSRF handling
│   │   ├── components/         # accessible primitives and layout pieces
│   │   ├── hooks/
│   │   ├── lib/                # idempotency key, formatting, date-only helpers
│   │   └── config/
│   ├── styles/
│   ├── main.tsx
│   └── vite-env.d.ts
├── tests/                      # feature integration and end-to-end tests as added per phase
├── env.example                 # names only
├── package.json
└── vite.config.ts
```

Feature folders may depend on `shared/` and `app/` composition points, not on another feature's internals. Cross-feature navigation goes through routes and URL parameters. No generic global store is introduced unless a concrete cross-feature problem requires it.

### 8.2 Routes

Public routes:

- `/login`
- `/forgot-password`
- `/reset-password?token=...`
- `/accept-invitation?token=...`

Authenticated staff routes:

```text
/app
└── /properties/:propertyId
    ├── /dashboard
    ├── /rooms
    ├── /residents               and /residents/:residentId
    ├── /leases                  and /leases/:leaseId
    ├── /invoices                and /invoices/:invoiceId
    ├── /payments                and /payments/:paymentId
    └── /refunds
/app/properties                 property list / entry point
/app/users                      ADMIN only
```

The property ID is in the URL, not hidden in global state. Switching properties navigates to the same section under another property when that section exists. Route guards redirect unauthenticated users and show a not-found/forbidden state for inaccessible properties. These guards are usability only.

### 8.3 Server state, forms, and auth

- A single `QueryClient` owns server data. Query keys include the resource and relevant scope/filter, for example `['leases', propertyId, filters]`. A mutation invalidates affected lists and details and the lease account/dashboard as appropriate.
- The API client uses `credentials: 'same-origin'`, JSON content type, and adds `X-CSRF-Token` on unsafe methods. The CSRF token lives in memory, populated from login or the session bootstrap query. On `401`, it clears cached user data and routes to login while preserving only non-sensitive return navigation.
- Money mutations and state transitions are never optimistically applied. The UI disables duplicate submission, sends an `Idempotency-Key` for receipt creation, existing-credit allocation, and refund creation (generated once per form intent, reused on retry), and renders the server's returned or refetched state.
- Invoice, payment, lease, and dashboard amounts/status flags are displayed exactly as returned. Client code may format them but must not recompute overdue state, payment status, outstanding balance, occupancy, or availability eligibility.
- Date-only values are kept as `YYYY-MM-DD` strings. They are never converted through a UTC `Date` and formatted back, which can shift the day. Timestamps are displayed in the property's timezone with the property timezone shown where ambiguity matters.
- Resident, lease, payment, and user forms map server field errors onto fields. A server `422` remains visible even if the same field passed client-side validation.

### 8.4 UI conventions

- Use explicit loading, empty, error, and permission-denied states per page; never render stale financial data as if it were current after a failed mutation.
- Destructive or irreversible actions (archive, void invoice, void payment, void refund, cancel lease) require an explicit confirmation showing consequences and a reason where the API requires one.
- Show server-computed exception flags such as overdue check-in/check-out and invoice overdue prominently; do not derive them from the browser clock.
- Use semantic labels, keyboard-operable primitives, focus management on dialogs/errors, sufficient contrast, and visible focus. Tables have captions/headers; money is right-aligned and consistently formatted as IDR with no decimals.
- Responsive layouts should make core tasks usable on a phone-sized viewport, but Release 1 is a staff console, not a resident mobile app.

---

## 9. Cross-cutting architecture

### 9.1 Audit

`audit_events` is an append-only table written by the backend. Authentication events, master-data changes, lease transitions, invoice voiding, payment/refund creation/allocation/voiding, archive/restore, and role/assignment changes are covered. Metadata stores identifiers, changed field names, reasons, and safe before/after values where useful; it never stores passwords, tokens, full request bodies, or unnecessary resident PII. A read-only admin audit API can be added later without changing the write path.

### 9.2 Errors and observability

Every response has a request ID header and error responses carry the same ID. Logs are structured JSON to stdout with actor ID when known, route template, method, status, latency, and error code. Liveness and readiness endpoints are unauthenticated; readiness checks database connectivity and migration compatibility. No third-party error tracker or metrics stack is required for Release 1, though metrics can be added at the proxy/process level without changing domain code.

### 9.3 Data protection and operations

- Backups use PostgreSQL point-in-time recovery or scheduled encrypted backups with periodic restore drills. Before every production migration, take a verified backup and confirm the rollback procedure.
- Migrations are forward-only, numbered, reviewed SQL. Use expand/contract for changes that cannot be applied and rolled back in one deploy; never rewrite financial history to force a schema change.
- A restore/rollback plan must be documented and exercised before production. Application rollback is not a database rollback.
- Secrets are injected; no production default credentials. TLS terminates at a trusted proxy, and forwarded headers are trusted only from configured proxy addresses.
- Release 1 data retention: sessions and invitation/reset tokens are expired/revoked; documents and audit events are retained with their records. Deletion of historical resident data is a future, audited policy feature, not an ad-hoc SQL operation.

---

## 10. Testing and quality strategy

The backend is verified with:

- **Unit tests** for pure rules: month-end/leap-year anchor arithmetic, per-property overdue dates, lease state checks, document-number formatting, authorization policy, and money/credit arithmetic.
- **PostgreSQL integration tests** for every command and constraint, running real migrations. No mock database for uniqueness, exclusion, locking, or transaction tests.
- **Concurrency tests** for overlapping leases, concurrent check-ins, last-admin changes, one-time-token acceptance/resend, archive-versus-dependent-create, checkout-versus-payment-creation, double allocation, allocating the last credit, and worker/checkout races.
- **HTTP contract tests** against the OpenAPI document, including auth/CSRF/RBAC matrix, error envelopes, pagination, validation, and `404` scoping behavior.
- **Worker tests** using an injected clock and repeated runs, including downtime catch-up and duplicate invocation.

The frontend is verified with:

- Vitest and React Testing Library for feature behavior, forms, error mapping, and route guards.
- Mock Service Worker for API-state tests; the mock contract is generated/validated from OpenAPI so it cannot silently invent fields.
- Playwright for critical flows: login/invite, lease schedule/check-in, invoice/payment/refund, and authorization boundaries.
- Accessibility checks on key forms and tables.

A phase is complete only when its implementation, migrations (if any), contract updates, automated tests, and verification evidence are present. Screens or endpoints without executed relevant tests are not reported as complete. Detailed gates are in the roadmap.

---

## 11. Risks and trade-offs

| Risk | Mitigation |
| --- | --- |
| Scope is invented, not confirmed | Treat §1.2–§1.3 as an approval gate; record any change before Phase 1. |
| Finance correctness bugs under concurrency | Single transaction per command, row locks, DB constraints, derived balances, and dedicated concurrency tests. |
| Billing date bugs around month-end, leap years, or timezones | Pure anchor function with property-timezone clock; boundary tests across months, years, and leap days. |
| Cookie auth deployed across different sites | Keep SPA and `/api` same-origin behind one proxy; do not ship cross-site cookie mode in Release 1. |
| Scheduler outage causes missed bills | Worker is periodic and idempotent, with catch-up at checkout and a unique lease-period key. |
| No resident portal/self-service in Release 1 | Explicitly limited scope; staff can record all operations. Add portal only after core accounting is stable. |
| No deposits/proration may block real-world use for some operators | Explicit limitation; Phase R2 extends the ledger rather than overloading current invoice rows. |
| Docs outside version control | Resolve documentation repository placement before implementation. |
| Overbuilding for future modules | Release 1 contains no placeholder tables or endpoints for maintenance, deposits, or notifications. Extension seams are design boundaries only. |

---

## 12. Approval gate and next steps

No implementation code exists or should be written until this architecture is approved. Please confirm or amend:

1. **Release 1 scope**, especially staff-only access and deferral of deposits, maintenance, proration, and a resident portal.
2. **Currency and locale**: IDR only and per-property IANA timezone with `Asia/Jakarta` default.
3. **Billing policy**: full-period rent billed in advance with no automatic proration or late fees.
4. **Leasing policy**: exclusive whole-room rental, check-in only on the lease start date, full-period checkout behavior.
5. **Authorization policy**: `ADMIN` business-wide; `MANAGER` property-scoped; admin-only property settings and user management.
6. **Documentation repository placement** for `docs/`.

After approval, Phase 0 ends and Phase 1 begins with backend foundations and identity. Before any frontend integration, the API specification will be converted into the versioned OpenAPI file and frontend types generated from it. The planned sequence, deliverables, and test gates are in [development-roadmap.md](./development-roadmap.md).
