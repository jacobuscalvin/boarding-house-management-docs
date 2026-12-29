# Boarding House Management System — REST API Specification

| Field | Value |
| --- | --- |
| Status | **Proposed contract for approval** — not yet implemented |
| Contract version | `1.0` (Release 1) |
| API version | `v1` |
| Date | 2026-12-29 |
| Base path | `/api/v1` on the application origin |
| Machine-readable form | OpenAPI 3.1 document to be published as `bhm-be-go/api/openapi.yaml` in Phase 1, before any frontend integration |
| Companion documents | [System architecture](./architecture.md) · [Database design](./database-design.md) · [Development roadmap](./development-roadmap.md) |

> **Scope amendment — 2026-12-29.** The current code implements only the floor-plan feature slice, whose actual endpoints, payloads, permissions, and limitations are documented in [floor-plan-feature.md](./floor-plan-feature.md). That amendment adds floors, layouts and publication, public guest routes, maintenance, tenant/reservation actions, and admin room detail. Endpoints in this baseline that are not listed in the amendment (users/invitations, payments allocations/refunds, invoice void, etc.) are **not implemented yet**. Where they conflict, the amendment governs the current slice.

This document is the agreed wire behavior for Release 1. It defines request and response fields, authorization, status codes, idempotency, and error codes. Business rules are stated in the [architecture](./architecture.md); this document applies them to the HTTP surface. After approval, changes follow [§9 Change control](#9-change-control).

---

## 1. Conventions

### 1.1 Transport and format

- JSON only for `/api/v1`. Requests use `Content-Type: application/json`; responses use UTF-8 JSON.
- The browser origin serves both the SPA and `/api/v1`; CORS is not enabled. A Vite development proxy provides the same layout locally.
- Every authenticated unsafe request (`POST`, `PATCH`, `PUT`, `DELETE`) requires `X-CSRF-Token`. Public auth endpoints are the exceptions listed in §2.
- Request bodies are limited to 1 MiB. Unknown JSON fields are rejected with `400 MALFORMED_REQUEST`.
- Timestamps are RFC 3339 strings in UTC, for example `2026-12-29T09:15:00Z`. Business dates are `YYYY-MM-DD` and are not converted through UTC.
- IDs are UUID strings. Invalid or inaccessible resource IDs return `404 NOT_FOUND`.
- Money values are integers in whole IDR. The API accepts amounts from `1` through `1,000,000,000,000`; floating-point values, strings, and exponents are rejected. All monetary responses are integers. Every money-bearing resource states `"currency": "IDR"`.
- Enum values are uppercase strings. Clients must tolerate a future unknown enum value by showing a safe fallback; they must ignore unknown response fields.
- In responses, nullable fields are present with `null`, not omitted. In requests, omitted optional fields mean "leave unchanged" on `PATCH`; `null` clears a nullable field where explicitly allowed. Required fields cannot be null.
- Lists use page-based pagination: `page` (minimum 1, default 1) and `pageSize` (1–100, default 20), plus documented filters. No client-selected sorting exists in Release 1; each list has a fixed, deterministic order documented below.
- `X-Request-Id` is returned on every response and echoed in error bodies. Clients may send `X-Request-Id`; otherwise the backend generates one.
- ETags are not used. Editable master data uses the `version` field for optimistic concurrency.

### 1.2 Envelopes

Single resource or action success:

```json
{
  "data": {
    "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b10"
  }
}
```

List success:

```json
{
  "data": [],
  "meta": {
    "page": 1,
    "pageSize": 20,
    "total": 0
  }
}
```

Error:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more fields are invalid.",
    "fields": {
      "monthlyRent": "Must be greater than zero."
    },
    "requestId": "01JQ9T7YV0G8C8V5B9R2M3N4P5"
  }
}
```

`message` is explanatory and may change; code logic must use `error.code`. `fields` is present for field-level validation and duplicate conflicts keyed by request field path (for example `allocations[0].amount`). `requestId` is always present on errors.

`204 No Content` has no body. `202 Accepted` responses return `{"data": null}` when no resource is created. `/health/*` endpoints are outside `/api/v1` and return their own minimal JSON.

### 1.3 Validation and status semantics

- `400 MALFORMED_REQUEST`: unparsable JSON, an unknown request member, or a structural mistake (for example an array where an object is required). A non-JSON content type is `415 UNSUPPORTED_MEDIA_TYPE`; an oversized body is `413 PAYLOAD_TOO_LARGE`.
- `422 VALIDATION_FAILED`: syntactically valid JSON with invalid field values, violated business validation, or constraints that are field-addressable.
- `409` state/conflict codes: a valid request that conflicts with current state or another concurrent request. See §8.
- `401 UNAUTHENTICATED`: no valid session (missing/expired/revoked cookie, inactive user). Login failures use `401 INVALID_CREDENTIALS`.
- `403 FORBIDDEN`: authenticated actor lacks the role for the operation (for example a manager attempting to create a property), or CSRF is missing/invalid (`403 CSRF_INVALID`). Inaccessible property-scoped resources return `404 NOT_FOUND`, not `403`.
- `429 RATE_LIMITED`: rate limit exceeded; `Retry-After` header is included.
- Password fields are accepted only in auth requests and are never returned. Tokens are never returned except the CSRF token and the session-set cookie on login.

Lookups are always performed inside the actor's property scope. A referenced resource that does not exist or is not visible to the actor (including another property's record) returns `404 NOT_FOUND`. If all referenced resources are visible but violate a same-property, active-state, or relationship rule, the response is `422 VALIDATION_FAILED` on the offending field. A property-scoped list/detail request whose property is outside the actor's scope returns `404`, not an empty list.

---

## 2. Authentication, sessions, and CSRF

### 2.1 Cookie session

- Login creates an opaque session token delivered as an `HttpOnly` cookie. In production it is `Secure`, `SameSite=Lax`, `Path=/`, no `Domain`, and uses the `__Host-` prefix. The database stores only the token hash.
- The same response returns a random `csrfToken`. The browser holds it in memory only. Every authenticated unsafe request sends `X-CSRF-Token`.
- `GET /api/v1/auth/session` is the reload/bootstrap call. It returns the current user and CSRF token when the cookie is valid. A `401` means the frontend must clear server-state caches and route to login.
- Idle expiry is 8 hours; absolute expiry is 24 hours. The backend enforces both. Session validity also requires the user to be `ACTIVE`, so suspension invalidates access immediately.
- Logout revokes the current session and clears the cookie. Password reset revokes all sessions. Password change keeps the current session and revokes all others. Role/assignment changes take effect on the next request because they are loaded from current data.
- State-changing auth calls without an existing authenticated session (login, forgot password, reset password, accept invitation) validate `Origin` against the configured public origin when the header is present. Authenticated unsafe auth calls (logout, change password) require CSRF.
- Session cookie names are configuration-driven per environment; clients must not depend on the `Secure` attribute or cookie prefix during local development.

### 2.2 Authorization summary

`PUBLIC` means no session. `AUTH` means any active authenticated user. `ADMIN` means an active administrator. `SCOPED` means an administrator or an active manager assigned to the resource's property. For scoped resources, a manager with no assignment gets `404`.

| Area | Create / write | Read |
| --- | --- | --- |
| Auth/session | Own session; own password | Own session |
| Users, roles, invitations | ADMIN | ADMIN |
| Properties and settings | ADMIN | SCOPED |
| Property manager assignments | ADMIN | ADMIN |
| Rooms, residents, leases, invoices, payments, refunds | SCOPED (except automatic invoice issuance by the backend) | SCOPED |
| Dashboard | — | SCOPED |
| Health | — | PUBLIC |

All operations still enforce their documented state rules; authorization is necessary but not sufficient.

---

## 3. Resource representations

These are response shapes. Requests use subsets described in §4. All fields are always present unless marked nullable; nullable fields carry `null`.

### 3.1 User and session

```json
{
  "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b10",
  "email": "manager@example.com",
  "fullName": "Ayu Lestari",
  "role": "MANAGER",
  "status": "ACTIVE",
  "version": 1,
  "createdAt": "2026-12-29T09:15:00Z",
  "updatedAt": "2026-12-29T09:15:00Z"
}
```

`role`: `ADMIN` | `MANAGER`. `status`: `INVITED` | `ACTIVE` | `SUSPENDED`. `version`: positive integer. `passwordHash` never appears.

Session response (`POST /auth/login` and `GET /auth/session`):

```json
{
  "data": {
    "user": { "id": "...", "email": "manager@example.com", "role": "MANAGER", "status": "ACTIVE", "version": 1, "fullName": "Ayu Lestari", "createdAt": "...", "updatedAt": "..." },
    "csrfToken": "opaque-random-token",
    "expiresAt": "2026-12-30T09:15:00Z"
  }
}
```

`expiresAt` is the absolute session expiry. The backend may expire the session earlier due to idle timeout or revocation.

### 3.2 Property and manager assignment

```json
{
  "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b11",
  "code": "KST01",
  "name": "Kost Melati",
  "addressLine1": "Jl. Melati No. 10",
  "addressLine2": null,
  "city": "Bandung",
  "province": "Jawa Barat",
  "postalCode": "40115",
  "timezone": "Asia/Jakarta",
  "currency": "IDR",
  "gracePeriodDays": 3,
  "status": "ACTIVE",
  "version": 1,
  "createdAt": "2026-12-29T09:15:00Z",
  "updatedAt": "2026-12-29T09:15:00Z"
}
```

`code` matches `^[A-Z0-9]{2,10}$` and is unique; `timezone` is a valid IANA timezone; `gracePeriodDays` is `0–30`; `currency` is always `IDR`; `status` is `ACTIVE` | `ARCHIVED`. `code`, `timezone`, and `currency` are immutable after creation.

Property manager assignment:

```json
{
  "userId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b10",
  "fullName": "Ayu Lestari",
  "email": "manager@example.com",
  "assignedAt": "2026-12-29T09:15:00Z"
}
```

### 3.3 Room and resident

```json
{
  "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b12",
  "propertyId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b11",
  "label": "A-101",
  "floor": "1",
  "defaultMonthlyRent": 1500000,
  "status": "ACTIVE",
  "version": 1,
  "createdAt": "2026-12-29T09:15:00Z",
  "updatedAt": "2026-12-29T09:15:00Z"
}
```

Room `label` is 1–30 characters and unique case-insensitively within the property; `floor` is nullable (max 20 characters); `defaultMonthlyRent` is a positive integer and is only a prefill/default, never a historical lease price.

```json
{
  "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b13",
  "propertyId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b11",
  "fullName": "Budi Santoso",
  "phone": "+6281234567890",
  "email": null,
  "address": null,
  "emergencyContactName": "Siti Santoso",
  "emergencyContactPhone": "+6281234567891",
  "notes": null,
  "status": "ACTIVE",
  "version": 1,
  "createdAt": "2026-12-29T09:15:00Z",
  "updatedAt": "2026-12-29T09:15:00Z"
}
```

Resident `fullName` (1–120), `phone` (required, max 30), `email` (optional valid email), address/notes (bounded); `status` is `ACTIVE` | `ARCHIVED`. Residents are property-scoped records, not user accounts.

### 3.4 Lease

```json
{
  "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b14",
  "propertyId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b11",
  "roomId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b12",
  "residentId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b13",
  "status": "UPCOMING",
  "startDate": "2027-01-01",
  "plannedEndDate": "2027-06-30",
  "monthlyRent": 1500000,
  "version": 1,
  "checkedInAt": null,
  "checkedOutAt": null,
  "canceledAt": null,
  "cancelReason": null,
  "isCheckInOverdue": false,
  "isCheckoutOverdue": false,
  "createdAt": "2026-12-29T09:15:00Z",
  "updatedAt": "2026-12-29T09:15:00Z"
}
```

`status`: `UPCOMING` | `ACTIVE` | `ENDED` | `CANCELED`. `startDate` and `plannedEndDate` are property-local business dates; `plannedEndDate` may be `null` (open-ended). `monthlyRent` is a positive integer fixed for the active lease. `checkedInAt`, `checkedOutAt`, and `canceledAt` are UTC timestamps set by the server. `isCheckInOverdue` is true only when `UPCOMING` and the property-local today is after `startDate`. `isCheckoutOverdue` is true only when `ACTIVE`, `plannedEndDate` is non-null, and property-local today is on or after `plannedEndDate`; this matches the half-open stay interval and the overstay guard. These flags are computed by the backend on every read.

Lease account summary (`GET /leases/{leaseId}/account`):

```json
{
  "leaseId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b14",
  "currency": "IDR",
  "totalInvoiced": 9000000,
  "outstandingBalance": 3000000,
  "unallocatedCredit": 500000,
  "openInvoiceCount": 2,
  "overdueInvoiceCount": 1
}
```

`totalInvoiced` includes all `ISSUED` invoices (paid or unpaid); `outstandingBalance` includes only positive balances; `unallocatedCredit` is the sum of effective credit on posted payments; counts are for invoices with a positive balance / overdue. Voided invoices and voided payments are excluded.

### 3.5 Invoice

List item and base detail fields:

```json
{
  "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b15",
  "invoiceNumber": "INV-KST01-2027-000001",
  "propertyId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b11",
  "leaseId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b14",
  "status": "ISSUED",
  "paymentStatus": "PARTIALLY_PAID",
  "issueDate": "2027-01-01",
  "dueDate": "2027-01-01",
  "billingPeriodStart": "2027-01-01",
  "billingPeriodEnd": "2027-02-01",
  "currency": "IDR",
  "totalAmount": 1500000,
  "paidAmount": 1000000,
  "balanceAmount": 500000,
  "isOverdue": false,
  "voidedAt": null,
  "voidReason": null,
  "createdAt": "2027-01-01T00:00:07Z",
  "updatedAt": "2027-01-01T00:00:07Z"
}
```

`status` is the stored invoice state, `ISSUED` | `VOID`. `paymentStatus` is derived: `UNPAID`, `PARTIALLY_PAID`, `PAID`, or `VOID`. `isOverdue` follows BR-13 using the property's current grace period and local date. `totalAmount = SUM(lines.amount)`, `paidAmount` is the sum of effective allocations from posted payments, and `balanceAmount = totalAmount - paidAmount` for issued invoices. For voided invoices, `paymentStatus` is `VOID`, `paidAmount = 0`, `balanceAmount = 0`, and `isOverdue` is false. Detail responses add:

```json
{
  "lines": [
    {
      "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9c01",
      "lineType": "RENT",
      "description": "Monthly rent 2027-01-01 to 2027-01-31",
      "amount": 1500000
    }
  ]
}
```

`lines` always contains exactly one `RENT` line in Release 1; its description is inclusive (`{billingPeriodStart} to {billingPeriodEnd minus one day}`) while the `billingPeriodEnd` field remains exclusive. Periods are `[P(n), P(n+1))` as defined in BR-07: for a start anchored on the 29th–31st, each boundary is that anchor day clamped to the target month's length while the original anchor day is preserved for later periods. List responses omit `lines`. Invoices have no create, edit, or regenerate endpoint; they are issued by check-in and the automatic billing process. Only voiding is exposed. `updatedAt` reflects the last direct change to the invoice row: creation, or voiding. Payment allocations change derived balances without updating the invoice row, so `updatedAt` is not a cache version for `paidAmount`/`balanceAmount`.

### 3.6 Payment and allocation

List/summary representation:

```json
{
  "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b16",
  "paymentNumber": "PAY-KST01-2027-000001",
  "propertyId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b11",
  "leaseId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b14",
  "amount": 1500000,
  "method": "BANK_TRANSFER",
  "externalReference": "TRX-77881",
  "receivedAt": "2027-01-02T03:00:00Z",
  "status": "POSTED",
  "allocatedAmount": 1000000,
  "refundedAmount": 250000,
  "unallocatedCredit": 250000,
  "voidedAt": null,
  "voidReason": null,
  "createdAt": "2027-01-02T03:10:00Z",
  "updatedAt": "2027-01-02T03:10:00Z"
}
```

`method`: `CASH` | `BANK_TRANSFER` | `OTHER`; `status`: `POSTED` | `VOIDED`. Effective amounts for a posted payment satisfy `allocatedAmount + refundedAmount + unallocatedCredit = amount`. For a voided payment, all three effective amounts are `0` even though original `amount` remains. `updatedAt` reflects the last direct change to the payment row: creation or voiding. Allocations and refunds change derived amounts without updating the payment row. Detail responses add the effective allocations and refunds:

```json
{
  "allocations": [
    {
      "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9c02",
      "invoiceId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b15",
      "amount": 1000000,
      "createdAt": "2027-01-02T03:10:00Z"
    }
  ],
  "refunds": [
    {
      "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b17",
      "refundNumber": "REF-KST01-2027-000001",
      "amount": 250000,
      "method": "BANK_TRANSFER",
      "externalReference": null,
      "refundedAt": "2027-02-01T04:00:00Z",
      "status": "POSTED",
      "voidedAt": null,
      "voidReason": null,
      "createdAt": "2027-02-01T04:00:00Z",
      "updatedAt": "2027-02-01T04:00:00Z"
    }
  ]
}
```

For a voided payment, `allocations` is empty because prior allocations are no longer effective; history remains in the database and audit trail. `refunds` contains refunds in any status that belong to the payment. List responses omit `allocations` and `refunds`.

### 3.7 Refund

```json
{
  "id": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b17",
  "refundNumber": "REF-KST01-2027-000001",
  "propertyId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b11",
  "leaseId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b14",
  "paymentId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b16",
  "amount": 250000,
  "method": "BANK_TRANSFER",
  "externalReference": null,
  "refundedAt": "2027-02-01T04:00:00Z",
  "status": "POSTED",
  "voidedAt": null,
  "voidReason": null,
  "createdAt": "2027-02-01T04:00:00Z",
  "updatedAt": "2027-02-01T04:00:00Z"
}
```

`status`: `POSTED` | `VOIDED`. A refund's `paymentId` identifies the posted payment whose unallocated credit it consumes. A refund is made against that payment's credit, not against a lease-wide pool.

### 3.8 Dashboard

```json
{
  "propertyId": "019b64c8-6a54-7d1d-9e7c-2f3e5f0a9b11",
  "asOf": "2027-02-01T04:05:00Z",
  "propertyDate": "2027-02-01",
  "currency": "IDR",
  "occupancy": {
    "activeRooms": 10,
    "occupiedRooms": 7,
    "occupancyRate": 0.7
  },
  "leases": {
    "upcomingCount": 2,
    "activeCount": 7,
    "checkInOverdueCount": 1,
    "checkoutOverdueCount": 0
  },
  "receivables": {
    "outstandingAmount": 4500000,
    "overdueAmount": 1500000,
    "openInvoiceCount": 4,
    "overdueInvoiceCount": 1
  }
}
```

`propertyDate` is the business date in the property timezone at `asOf`. `occupancyRate` is `occupiedRooms / activeRooms`, rounded to four decimal places, or `0` when there are no active rooms. Counts and amounts are computed in the same read snapshot as `asOf`; no stored dashboard cache exists. `occupiedRooms` equals the number of active leases in Release 1 because each room has at most one active lease. `outstandingAmount` sums positive balances of issued invoices; `overdueAmount` sums positive balances of overdue issued invoices. Unallocated credit is not netted against receivables.

Lease exception counts use the flag definitions in §3.4: `checkInOverdueCount` counts `UPCOMING` leases whose start date is before `propertyDate`, and `checkoutOverdueCount` counts `ACTIVE` leases with a non-null `plannedEndDate` on or before `propertyDate`. `upcomingCount` and `activeCount` include leases that also carry an exception flag.

---

## 4. Endpoint catalogue

All paths below are relative to `/api/v1` unless stated. All unsafe authenticated calls require `X-CSRF-Token`. “ADMIN” and “SCOPED” are defined in §2.2. Default list order is part of the contract.

### 4.1 Health (outside `/api/v1`)

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/health/live` | PUBLIC | 200 `{"status":"ok"}` | Process liveness; no database call |
| GET | `/health/ready` | PUBLIC | 200 `{"status":"ready"}` | Checks database connectivity and that the database schema/migration version matches the running build; 503 `{"status":"not_ready"}` otherwise |

### 4.2 Authentication

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| POST | `/auth/login` | PUBLIC | 200 | Body `{email,password}`. Sets session cookie; returns Session. Invalid email/password or non-active account: `401 INVALID_CREDENTIALS` (generic). |
| GET | `/auth/session` | AUTH | 200 | Returns Session (user + current CSRF token + absolute expiry). Bootstrap after reload. |
| POST | `/auth/logout` | AUTH + CSRF | 204 | Revokes current session and clears cookie. |
| POST | `/auth/forgot-password` | PUBLIC | 202 | Body `{email}`. Always accepted with `{"data":null}`, whether or not the account exists. Sends a reset link only when the account is `ACTIVE` and already has a password; invited or suspended accounts receive no email but the same response. |
| POST | `/auth/reset-password` | PUBLIC | 204 | Body `{token,newPassword}`. Consumes token, sets password, revokes all sessions. Invalid/expired/used token: `400 AUTH_TOKEN_INVALID`. |
| POST | `/auth/change-password` | AUTH + CSRF | 204 | Body `{currentPassword,newPassword}`. Wrong current password: `422 VALIDATION_FAILED` field `currentPassword`. Keeps current session, revokes other sessions. |
| POST | `/auth/accept-invitation` | PUBLIC | 204 | Body `{token,newPassword}`. Activates the invited user; then the user logs in normally. Invalid/expired/used token: `400 AUTH_TOKEN_INVALID`. |

Auth field rules:

- `email` is trimmed and compared case-insensitively; max 254 characters. Passwords are 12–128 characters, any Unicode, no forced composition rules. New password must differ from current where a current password is checked.
- Invitation/reset tokens are single-use opaque strings from the email link. They are sent in the JSON body and never logged. Acceptance and reset consume a token with one conditional, locked update: concurrent attempts against the same token have exactly one winner.
- Login, forgot-password, reset-password, invitation acceptance, and money endpoints are rate limited. `429 RATE_LIMITED` includes `Retry-After` seconds. Responses do not reveal whether a login email exists.
- `POST /auth/login` and `GET /auth/session` return the same session schema. On login, the `Set-Cookie` header is present; on session bootstrap it is not required.
- Login, session, and authenticated API responses include `Cache-Control: no-store`.

### 4.3 Users and invitations

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/users` | ADMIN | 200 list | Filters: `q` (email or full name), `role`, `status`, `page`, `pageSize`. Default order: `fullName ASC, id ASC`. |
| POST | `/users` | ADMIN | 201 User | Body `{email, fullName, role}` where role is `ADMIN` or `MANAGER`. Creates an `INVITED` user and sends a 48-hour invitation. Email delivery failure does not roll back creation; admin can resend. Duplicate email: `409 RESOURCE_CONFLICT` with `fields.email`. |
| GET | `/users/{userId}` | ADMIN | 200 User | |
| PATCH | `/users/{userId}` | ADMIN | 200 User | Body contains required `version` plus at least one of `fullName`, `role`, `status`. `status` accepts only `ACTIVE` or `SUSPENDED` and only for a user who already has a password (`ACTIVE`/`SUSPENDED`). An `INVITED` account's status cannot be changed here; invitation acceptance is the only way out of `INVITED`. Suspension revokes sessions and outstanding invitation/reset tokens. |
| POST | `/users/{userId}/resend-invitation` | ADMIN | 202 | User must be `INVITED`; revokes outstanding invitation tokens and sends a new link. Non-invited: `409 INVALID_STATE`. |

User update rules:

- Self-suspension and self-demotion from `ADMIN` are forbidden (`409 INVALID_OPERATION`).
- The last active administrator cannot be suspended or demoted (`409 LAST_ADMIN`). At least one active `ADMIN` always remains.
- Changing a user to `ADMIN` removes property assignments. Changing an `ADMIN` to `MANAGER` grants no properties until assignments are added. Role/status changes take effect on the user's next request.
- Status transitions are explicit: `ACTIVE ↔ SUSPENDED` through this endpoint; `INVITED → ACTIVE` only through invitation acceptance; no other transition exists. A status change on an `INVITED` user returns `409 INVALID_STATE`. Invited accounts may be renamed or re-roled but cannot sign in and do not count as active administrators.
- An invitation cannot be withdrawn in Release 1; it can be superseded with resend or left to expire. Suspension applies only to accounts that have accepted an invitation.
- Email is immutable through the API. There is no delete endpoint. A `PATCH` without any mutable field other than `version` is `422 VALIDATION_FAILED`.
- Stale `version`: `409 VERSION_CONFLICT`.

### 4.4 Properties and manager assignments

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/properties` | AUTH | 200 list | Admin sees all; manager sees assigned properties only. Filters: `q` (name/code), `status`, `page`, `pageSize`. Default order: `name ASC, id ASC`. |
| POST | `/properties` | ADMIN | 201 Property | Body `{code, name, addressLine1, addressLine2?, city, province?, postalCode?, timezone?, gracePeriodDays?}`. `timezone` defaults to `Asia/Jakarta`, `gracePeriodDays` to `0`. Currency is server-set to `IDR`. Starts `ACTIVE`, `version=1`. Duplicate code: `409 RESOURCE_CONFLICT` field `code`. |
| GET | `/properties/{propertyId}` | SCOPED | 200 Property | |
| PATCH | `/properties/{propertyId}` | ADMIN | 200 Property | Body has required `version` and at least one of `name`, `addressLine1`, `addressLine2`, `city`, `province`, `postalCode`, `gracePeriodDays`. Code, timezone, currency, and status are not editable here. Nullable address fields may be cleared with `null`. |
| POST | `/properties/{propertyId}/archive` | ADMIN | 200 Property | Body `{version}`. Allowed only with no `UPCOMING`/`ACTIVE` leases, no issued invoice with positive balance, and no unallocated credit; otherwise `409 ARCHIVE_BLOCKED`. |
| POST | `/properties/{propertyId}/restore` | ADMIN | 200 Property | Body `{version}`. Requires `ARCHIVED`; otherwise `409 INVALID_STATE`. |
| GET | `/properties/{propertyId}/managers` | ADMIN | 200 list | Data is an array of manager assignments (§3.2), ordered by `fullName ASC, userId ASC`; no pagination. |
| POST | `/properties/{propertyId}/managers` | ADMIN | 201 assignment | Body `{userId}`. Target must be an `ACTIVE` `MANAGER` (otherwise `422 VALIDATION_FAILED` field `userId`); duplicate is `409 RESOURCE_CONFLICT`. |
| DELETE | `/properties/{propertyId}/managers/{userId}` | ADMIN | 204 | Removes an existing assignment; absent assignment is `404 NOT_FOUND`. |

An `ARCHIVED` property is read-only for all domain mutations, including payments, refunds, invoice voids, rooms, residents, leases, and assignments, until an admin restores it. Auth/session endpoints are unaffected. A manager can still read an archived property and its history. Changing `gracePeriodDays` applies to future/current overdue evaluation immediately and is audited.

### 4.5 Rooms

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/rooms` | SCOPED | 200 list | Requires `propertyId`; optional `status`, `q` (label), `page`, `pageSize`. Default order: `label ASC, id ASC`. |
| POST | `/rooms` | SCOPED | 201 Room | Body `{propertyId, label, floor?, defaultMonthlyRent}`. Property must be `ACTIVE`; label unique within property. Starts `ACTIVE`, `version=1`. |
| GET | `/rooms/availability` | SCOPED | 200 list | Query `propertyId` (required), `startDate` (required), `endDate` (optional). Returns active rooms that can be reserved for `[startDate, endDate)` (`endDate` exclusive; omitted means open-ended). No pagination. See below. |
| GET | `/rooms/{roomId}` | SCOPED | 200 Room | |
| PATCH | `/rooms/{roomId}` | SCOPED | 200 Room | Body has required `version` and at least one of `label`, `floor`, `defaultMonthlyRent`. Archived rooms are not editable. Changing default rent never changes existing leases. |
| POST | `/rooms/{roomId}/archive` | SCOPED | 200 Room | Body `{version}`. Rejected with `409 ARCHIVE_BLOCKED` while an `UPCOMING` or `ACTIVE` lease references the room. |
| POST | `/rooms/{roomId}/restore` | SCOPED | 200 Room | Body `{version}`. Requires an `ARCHIVED` room and an `ACTIVE` property. |

Availability rules: the property must be `ACTIVE`; `startDate` must be today or later in the property timezone; `endDate`, if present, must be after `startDate`. Results are active rooms with no overlapping `UPCOMING`/`ACTIVE` planned interval. If a room has an `ACTIVE` lease with no planned end or a planned end on/before property-local today, that room is excluded for every requested range until checkout. If an active lease has a future planned end, dates from that end onward may be returned, subject to actual checkout before a later lease can check in. `endDate: null`/omitted requires an indefinitely available room. Availability is advisory; lease creation rechecks rules atomically. The room create `propertyId` must reference a scoped `ACTIVE` property.

### 4.6 Residents

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/residents` | SCOPED | 200 list | Requires `propertyId`; optional `status`, `q` (name/phone/email), `page`, `pageSize`. Default order: `fullName ASC, id ASC`. |
| POST | `/residents` | SCOPED | 201 Resident | Body `{propertyId, fullName, phone, email?, address?, emergencyContactName?, emergencyContactPhone?, notes?}`. Property must be `ACTIVE`. Starts `ACTIVE`, `version=1`. |
| GET | `/residents/{residentId}` | SCOPED | 200 Resident | |
| PATCH | `/residents/{residentId}` | SCOPED | 200 Resident | Body has required `version` and at least one of `fullName`, `phone`, `email`, `address`, `emergencyContactName`, `emergencyContactPhone`, `notes`. Nullable fields may be cleared with `null`. Archived residents are not editable. |
| POST | `/residents/{residentId}/archive` | SCOPED | 200 Resident | Body `{version}`. Rejected with `409 ARCHIVE_BLOCKED` while an `UPCOMING` or `ACTIVE` lease references the resident. Old debt does not prevent archival; the lease and invoices remain collectible. |
| POST | `/residents/{residentId}/restore` | SCOPED | 200 Resident | Body `{version}`. Requires an `ARCHIVED` resident and an `ACTIVE` property. |

Search and validation: emails are validated when present; names/phone/notes are length-bounded. Creating a resident for a property outside the actor's scope returns `404 NOT_FOUND` (or `403` for an admin-only operation), never a cross-property reference.

### 4.7 Leases

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/leases` | SCOPED | 200 list | Requires `propertyId`; optional `status`, `roomId`, `residentId`, `page`, `pageSize`. Default order: `startDate DESC, createdAt DESC, id DESC`. |
| POST | `/leases` | SCOPED | 201 Lease | Body `{roomId, residentId, startDate, plannedEndDate?, monthlyRent}`. Creates `UPCOMING`, `version=1`, reserves the room. |
| GET | `/leases/{leaseId}` | SCOPED | 200 Lease | |
| PATCH | `/leases/{leaseId}` | SCOPED | 200 Lease | Body has required `version`; see edit rules below. |
| POST | `/leases/{leaseId}/check-in` | SCOPED | 200 Lease | No body. `UPCOMING` only and only when property-local today equals `startDate`; atomically creates first rent invoice. |
| POST | `/leases/{leaseId}/checkout` | SCOPED | 200 Lease | No body. `ACTIVE` only; records server time; catch-up-generates missing invoices for started periods, then ends. |
| POST | `/leases/{leaseId}/cancel` | SCOPED | 200 Lease | `UPCOMING` only. Optional JSON body `{reason?}` (`reason` max 500); send `{}` or omit the body. Releases the room hold; no invoices exist yet. |
| GET | `/leases/{leaseId}/account` | SCOPED | 200 account | Returns Lease account summary (§3.4), recomputed at request time. |

Lease creation rules:

- Property and room and resident must all be `ACTIVE` and belong to the same property in scope.
- `startDate` must be today or later in the property local calendar. `plannedEndDate`, when present, must be after `startDate`; omit or null for open-ended.
- `monthlyRent` is required and is a positive integer; the client may prefill it from the room's default rent, but the API records the submitted value.
- The room must have no overlapping `UPCOMING`/`ACTIVE` planned interval. An `ACTIVE` lease with no planned end or a planned end on/before property-local today blocks creating any new upcoming lease for the room until checkout (BR-06). A future upcoming lease after a future planned end of an active lease is allowed, but later check-in still requires the current active lease to have ended.
- Conflict: `409 ROOM_UNAVAILABLE`.

Lease edit rules (`PATCH`):

- `UPCOMING` leases may change `startDate`, `plannedEndDate`, and `monthlyRent`, subject to the same date, rent, and planned-interval conflict rules as creation. The overstay guard applies only when creating a new upcoming lease; it does not block editing an existing upcoming lease, though an existing upcoming lease still cannot overlap another planned interval. `roomId` and `residentId` are immutable and not accepted by `PATCH`. Changing `startDate` changes the billing anchor; no invoice exists yet.
- `ACTIVE` leases may change only `plannedEndDate` (to a date at least property-local today and after `startDate`, or to `null` to make open-ended). The date must not overlap another `UPCOMING`/`ACTIVE` lease on the room. `monthlyRent` and `startDate` are immutable after check-in.
- `ENDED` and `CANCELED` leases cannot be edited; return `409 INVALID_STATE`.
- After authentication, scope, and version checks, a field not permitted for the current state returns `422 VALIDATION_FAILED`; a stale `version` returns `409 VERSION_CONFLICT` before field/state evaluation; date overlap returns `409 ROOM_UNAVAILABLE`.
- If no editable field is present besides `version`, return `422 VALIDATION_FAILED`.

Action rules:

- **Check-in:** only `UPCOMING`; property-local today must equal `startDate`; an active property/room/resident are required; no other `ACTIVE` lease may exist on the room. Repeated, wrong-date, or otherwise invalid-state check-ins return `409 INVALID_STATE`. First rent invoice is created in the same transaction; due date equals period start. Check-in response is the updated Lease; the invoice is available from invoice lists.
- **Cancel:** only `UPCOMING`; releases the room hold; sets `canceledAt` and optional `cancelReason`. It has no invoices or payments to reverse. An `ACTIVE` lease cannot be canceled; use checkout.
- **Checkout:** only `ACTIVE`; uses backend current time and the property's local checkout date. It creates any missing invoices for periods with `billingPeriodStart <= checkoutLocalDate` before setting `ENDED`; this includes a period that starts on the checkout date. Checkout succeeds even with unpaid invoices or unallocated credit. Once `ENDED`, no further rent invoices are generated. Absence of future-dated invoices means no future-period credit exists; the current period is not prorated.
- **Planned end:** `plannedEndDate` is an expectation, not an automatic checkout. While the lease remains `ACTIVE`, monthly invoices continue to be generated beyond that date and the room stays occupied for check-in guards until staff records checkout or changes the planned end within the rules above.
- No client-supplied timestamps are accepted for these actions. They are serialized by row locks and state checks; repeated actions return `409 INVALID_STATE` rather than repeating effects.

### 4.8 Invoices

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/invoices` | SCOPED | 200 list | Requires `propertyId`; optional `leaseId`, `status` (`ISSUED`/`VOID`), `paymentStatus` (`UNPAID`/`PARTIALLY_PAID`/`PAID`/`VOID`), `overdue` (`true`/`false`), `page`, `pageSize`. Default order: `dueDate DESC, createdAt DESC, id DESC`. |
| GET | `/invoices/{invoiceId}` | SCOPED | 200 Invoice detail | Includes `lines` and void metadata. |
| POST | `/invoices/{invoiceId}/void` | SCOPED | 200 Invoice detail | Body `{reason}`. Requires `ISSUED`. If any effective allocation from a `POSTED` payment exists, returns `409 INVOICE_HAS_ALLOCATIONS`; if the invoice is already `VOID`, returns `409 INVALID_STATE`. Allocation rows belonging to a `VOIDED` payment are not effective and do not block voiding. Reason 3–500 characters. Irreversible, audited, and the period is not regenerated. |

There is no invoice create, edit, pay, or regenerate endpoint. Payments/allocation are separate resources. `overdue=true` filters to issued invoices with positive balance and property-local today beyond grace; `overdue=false` returns the complement. The default list includes voided invoices unless filtered out.

### 4.9 Payments

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/payments` | SCOPED | 200 list | Requires `propertyId`; optional `leaseId`, `status` (`POSTED`/`VOIDED`), `page`, `pageSize`. Default order: `receivedAt DESC, createdAt DESC, id DESC`. |
| POST | `/payments` | SCOPED | 201 Payment detail | Requires `Idempotency-Key`. Body `{leaseId, amount, method, externalReference?, receivedAt?, allocations?}`. |
| GET | `/payments/{paymentId}` | SCOPED | 200 Payment detail | Includes effective `allocations` and all associated `refunds`. |
| POST | `/payments/{paymentId}/allocations` | SCOPED | 200 Payment detail | Requires `Idempotency-Key`. Body `{invoiceId, amount}`. Allocates existing unallocated credit of a posted payment. |
| POST | `/payments/{paymentId}/void` | SCOPED | 200 Payment detail | Body `{reason}`. Requires `POSTED`; rejected with `409 PAYMENT_HAS_REFUNDS` if a posted refund exists. Releases all allocations atomically and marks `VOIDED`. Reason 3–500 characters. |

Payment creation rules:

- Lease must be `ACTIVE` or `ENDED`, property `ACTIVE`. `UPCOMING` and `CANCELED` leases reject receipts with `409 INVALID_STATE`.
- `amount` is positive integer IDR. `method` is `CASH`, `BANK_TRANSFER`, or `OTHER`. `externalReference` and reasons are length-bounded strings; empty strings are normalized by validation rules where allowed.
- `receivedAt` is optional; default server now. If supplied, it must not be in the future by more than five minutes (clock skew). No lower date bound is imposed, but audit records the recording time separately.
- `allocations` defaults to `[]`. Each item is `{invoiceId, amount}`. Invoices must belong to the same lease, be `ISSUED`, and have sufficient outstanding balance at commit. Total allocated must not exceed the payment amount. Duplicate `invoiceId` values within one request are rejected with `422 VALIDATION_FAILED`; a later allocation command may allocate more credit to the same invoice.
- For an `ENDED` lease the sum of allocations must equal the receipt amount; no new unallocated credit may be created. For an `ACTIVE` lease the remainder becomes unallocated credit. Splitting one payment across several invoices is allowed; the ledger applies each allocation atomically.
- A receipt affects the lease account only; credit is never transferred automatically to another lease or resident.
- If any allocation fails validation, the whole receipt is rejected and no payment or allocation is stored. On success, all rows and the idempotency record commit together.
- Allocating existing credit: the payment must be `POSTED`, have sufficient unallocated credit, the invoice must be `ISSUED`, belong to the same lease, and have sufficient outstanding. For an `ENDED` lease this may use existing credit but cannot create new credit (a new receipt is still required to be fully allocated).
- Voiding with allocations succeeds only if there are no posted refunds; allocations no longer count because payment status becomes `VOIDED`, invoices reopen, and the action is audited. A subsequent correction is a new receipt. A voided payment cannot be allocated or refunded.

### 4.10 Refunds

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/refunds` | SCOPED | 200 list | Requires `propertyId`; optional `leaseId`, `paymentId`, `status` (`POSTED`/`VOIDED`), `page`, `pageSize`. Default order: `refundedAt DESC, createdAt DESC, id DESC`. |
| POST | `/refunds` | SCOPED | 201 Refund | Requires `Idempotency-Key`. Body `{paymentId, amount, method, externalReference?, refundedAt?}`. |
| GET | `/refunds/{refundId}` | SCOPED | 200 Refund | |
| POST | `/refunds/{refundId}/void` | SCOPED | 200 Refund | Body `{reason}`. Requires `POSTED`; restores the consumed credit. Reason 3–500 characters. |

Refund creation rules:

- The source payment must be `POSTED`; amount is positive and at most that payment's current unallocated credit. A refund consumes only that payment's credit, not another payment's credit on the same lease.
- Property must be `ACTIVE` and lease/payment in scope. For `ENDED` leases, refunds of existing credit remain allowed.
- `method` is `CASH`, `BANK_TRANSFER`, or `OTHER`. `refundedAt` defaults to server now and, if supplied, must not be more than five minutes in the future. Refunds record actual money returned outside the system; no gateway call occurs.
- Creating a refund and recording its idempotency response happen in the same transaction. Voiding a refund stops it reducing credit; a voided refund cannot be voided again. A posted refund blocks voiding its payment until the refund is voided.

### 4.11 Dashboard

| Method | Path | Access | Success | Notes |
| --- | --- | --- | --- | --- |
| GET | `/dashboard` | SCOPED | 200 Dashboard | Query `propertyId` required. Returns the snapshot in §3.8. |

Dashboard totals include all issued invoices with outstanding balances regardless of lease status. Voided invoices, voided payments, and voided refunds contribute nothing. Overdue uses the property's current grace period and local date. The response is generated in one read snapshot; no cached or client-computed aggregates are accepted.

### 4.12 Deferred surfaces

The following are **not** endpoints in Release 1 and must not be added to the Release 1 OpenAPI document until their rules and schema are approved: creating/regenerating invoices manually, editing/voiding invoice line items, adding arbitrary fees, security deposits, proration/credit notes, late fees, maintenance tickets, notifications, audit-log browsing, exports, user self-registration, resident/resident-portal access, and payment-gateway webhooks. An audit-log read API may be added as an additive admin feature in a later phase.

---

## 5. Idempotency, concurrency, and retry semantics

### 5.1 Idempotency-Key

Required on:

- `POST /payments`
- `POST /payments/{paymentId}/allocations`
- `POST /refunds`

The key is an opaque 8–128 character printable ASCII string; clients should generate a fresh UUID per user command intent and reuse it only when retrying that exact request. It is scoped to `(current user, canonical operation, key)`, where the canonical operation is the route template (for example `POST /payments/{paymentId}/allocations`). The request hash covers the HTTP method, canonical route, **resolved path parameter values**, and the canonicalized request body. A key reused with a different payment/invoice ID in the path therefore does not replay an earlier response.

- Authentication, CSRF validation, and the actor's current property-scope authorization for the concrete target are checked before an idempotency record is looked up or replayed. Losing access to a property after the original success means a replay is rejected with the normal `401`/`403`/`404`; stored responses are never an authorization bypass.
- Missing key: `400 IDEMPOTENCY_KEY_REQUIRED`.
- Same key, same route, same request hash: return the originally stored status and JSON body, without repeating the command. An `Idempotent-Replayed: true` response header is set. This works for 24 hours from the original success.
- Same key with a different request hash: `409 IDEMPOTENCY_KEY_REUSED`.
- Failed/rolled-back attempts do not store a response; the client may correct the request and retry with the same key (a changed payload is then a new first attempt, since no stored response exists).
- Responses containing a newly created resource have the same body and identifiers on replay. Retry only after the original request has completed or timed out; do not fire concurrent duplicates as a normal workflow, although the database's unique key protects against races.
- State actions (`check-in`, `checkout`, `cancel`, `void`) are not keyed. They are serialized and repeat attempts return their state-conflict error; clients should refetch after any timeout.

### 5.2 Optimistic concurrency

`PATCH` requests for users, properties, rooms, residents, and leases require the resource's current `version` in the body. `POST` archive/restore actions on these resources also require `version`. The API increments `version` atomically for successful mutable updates/transitions. After authentication and scope lookup, a stale value yields `409 VERSION_CONFLICT` before field/state validation; the client must refetch, review, and resubmit, never blindly retry with an old version. State actions do not accept a client version; they rely on server-side state validation and row locks. Monetary amounts and counts are derived after each successful mutation.

### 5.3 Check-in and payment flows

```mermaid
sequenceDiagram
    participant UI as Staff UI
    participant API
    participant DB as PostgreSQL

    UI->>API: POST /leases/{id}/check-in with CSRF
    API->>DB: BEGIN, lock lease and inspect state
    API->>DB: Verify UPCOMING, local today = startDate, no other ACTIVE lease
    API->>DB: Set ACTIVE and checkedInAt
    API->>DB: Insert first RENT invoice and line item with period anchor
    API->>DB: Commit, audit lease.checked_in and invoice.generated
    API-->>UI: 200 Lease
```

```mermaid
sequenceDiagram
    participant UI as Staff UI
    participant API
    participant DB as PostgreSQL

    UI->>API: POST /payments with Idempotency-Key, receipt, allocations
    API->>DB: BEGIN, insert idempotency record and receipt
    API->>DB: Lock invoices in ascending id order
    API->>DB: Check same lease, issued status, outstanding and payment credit
    API->>DB: Insert immutable allocations and audit
    API->>DB: Commit idempotency response with payment rows
    API-->>UI: 201 Payment detail
    Note over API,DB: Same key and payload replays stored 201 without re-executing
```

---

## 6. Validation reference

Representative limits (all are server-enforced; exact max lengths are part of the OpenAPI schema):

| Field group | Rule |
| --- | --- |
| Emails | Trimmed; valid address syntax; max 254 characters; uniqueness for users |
| Names | Full names 1–120 characters after trimming; manager/resident names required |
| Phones | 1–30 printable characters; no format rewriting beyond trimming |
| Passwords | 12–128 characters; never trimmed; never echoed |
| Room labels | 1–30 characters; unique case-insensitively within property |
| Property codes | 2–10 characters, uppercase A–Z/0–9 only |
| Timezones | Valid IANA timezone identifier |
| Dates | ISO `YYYY-MM-DD`; valid calendar date; lease dates follow BR-04/BR-07 and edit rules |
| Money | Integer (not decimal/string), positive where required, ≤ 1,000,000,000,000 IDR |
| Reasons | 3–500 characters for voids; cancel reason optional up to 500 |
| Notes/external reference | Bounded text; external reference max 100 characters |
| Strings | Trim surrounding whitespace where semantically appropriate; reject NUL/control characters where unsupported |
| Pagination | `page >= 1`; `1 <= pageSize <= 100` |

When multiple validation failures occur, the API may return all field errors in `fields`; clients must display the field-level messages tied to those keys. Unknown/malformed request members are rejected rather than ignored. Missing required fields are `422 VALIDATION_FAILED` with a field message.

---

## 7. HTTP status usage

| Status | Used for |
| --- | --- |
| 200 | Successful reads and successful state/update actions with a response body |
| 201 | Created user (invited), property, room, resident, lease, assignment, payment, refund |
| 202 | Accepted forgot-password and resend-invitation requests with no resource body |
| 204 | Successful no-content operations: logout, password reset/change, acceptance, removing an assignment |
| 400 | Malformed JSON/structure/unknown members; missing idempotency key; invalid auth token |
| 401 | Missing/expired/revoked session; invalid login credentials |
| 403 | Missing/invalid CSRF token; authenticated role not allowed |
| 404 | Unknown resource, or resource outside the actor's property scope |
| 409 | State conflicts, version conflicts, room overlap, duplicate unique business keys, idempotency reuse, blocked archive/void, last-admin protection |
| 413 | Request body larger than 1 MiB |
| 415 | Non-JSON content type |
| 422 | Semantic/field validation failures |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error (no internal details in body) |
| 503 | Readiness failure or temporarily unavailable dependency |

---

## 8. Error code catalogue

| Code | Typical HTTP | Meaning |
| --- | --- | --- |
| `MALFORMED_REQUEST` | 400 | Request is not valid JSON or violates structural rules / contains unknown members |
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | Required `Idempotency-Key` header is missing |
| `AUTH_TOKEN_INVALID` | 400 | Invitation/reset token is unknown, expired, used, or revoked |
| `INVALID_CREDENTIALS` | 401 | Login rejected; same response whether email or password is wrong, or account cannot authenticate |
| `UNAUTHENTICATED` | 401 | Session cookie missing, expired, revoked, or user inactive |
| `CSRF_INVALID` | 403 | CSRF header missing/mismatched for an authenticated unsafe request |
| `FORBIDDEN` | 403 | Authenticated actor's role is not allowed for this operation |
| `NOT_FOUND` | 404 | Resource does not exist or is outside the actor's scope |
| `METHOD_NOT_ALLOWED` | 405 | Method not supported for the path |
| `PAYLOAD_TOO_LARGE` | 413 | Request body exceeds 1 MiB |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Request is not JSON |
| `VALIDATION_FAILED` | 422 | Field/business validation failure; inspect `fields` |
| `VERSION_CONFLICT` | 409 | `version` does not match current resource version |
| `INVALID_STATE` | 409 | Operation is not valid for the resource's current state |
| `ROOM_UNAVAILABLE` | 409 | Dates overlap an existing hold/lease or the overstay guard blocks a new upcoming lease |
| `RESOURCE_CONFLICT` | 409 | Duplicate email, property code, room label, manager assignment, or similar unique business key |
| `INVOICE_HAS_ALLOCATIONS` | 409 | Invoice cannot be voided while effective posted allocations exist |
| `PAYMENT_HAS_REFUNDS` | 409 | Payment cannot be voided while posted refunds exist; void them first |
| `ARCHIVE_BLOCKED` | 409 | Archive prerequisites are not met (active/upcoming leases, outstanding receivables, credit, or room/resident dependencies) |
| `LAST_ADMIN` | 409 | Operation would leave no active administrator |
| `IDEMPOTENCY_KEY_REUSED` | 409 | Same scoped key was already used with a different request payload |
| `INVALID_OPERATION` | 409 | A disallowed self-operation or other named business-state rule with no more specific code |
| `RATE_LIMITED` | 429 | Too many requests; observe `Retry-After` |
| `INTERNAL_ERROR` | 500 | Unexpected backend failure; `requestId` supports log lookup |
| `SERVICE_UNAVAILABLE` | 503 | Readiness/dependency problem; safe to retry with backoff |

`fields` is a map from request field path to a human-readable message and may include nested paths. Clients should show a form-level error when no field mapping exists. Error `code` names above are stable inside API v1; new codes may be added for new operations, and clients must handle unknown codes with a generic message.

---

## 9. Change control

- The API is versioned in the path (`/api/v1`). The contract version (`1.0`) tracks this document and the OpenAPI file, not the backend binary version.
- Backward-compatible changes within v1: adding new endpoints, new optional response fields, new optional request fields that older clients may omit, and new enum values that clients can tolerate. Existing fields keep their meaning and type.
- Breaking changes (renaming/removing/retyping fields, changing validation, changing state rules or currency semantics, altering pagination) require a new major API path (`/api/v2`) or an explicit approval recorded in all four documents before implementation.
- The OpenAPI 3.1 file is the machine-readable artifact checked into `bhm-be-go/api/openapi.yaml` in Phase 1. Frontend TypeScript types are generated from it. CI validates the OpenAPI document, runs contract tests against HTTP responses, and fails on drift between the document and the implementation.
- Request examples and constants must match the [architecture business rules](./architecture.md) and [database invariants](./database-design.md). If a change affects a business rule, update architecture first, then schema/API, then code and tests.
- No endpoint in §4.12 may be implemented ahead of its approved design unless scope is amended and the necessary domain/documentation updates are made.

---

## 10. Open questions for contract approval

1. Confirm the staff-only Release 1 API surface and the absence of deposit, maintenance, notification, and resident endpoints.
2. Confirm full-period billing and checkout-date behavior, including generating the started period when checkout occurs on its start date.
3. Confirm that a receipt/credit allocation requires an `Idempotency-Key` and that the ledger retains stored responses for 24 hours.
4. Confirm the role matrix, especially that managers may void invoices, payments, and refunds within their assigned properties while property settings and user administration remain admin-only.
5. Confirm the fixed list ordering and offset pagination approach; no client sorting is planned in Release 1.

On approval, Phase 1 publishes the OpenAPI artifact and tests. Frontend integration must wait for that artifact and generated types.
