# Interactive 2D Room Floor Plan — Feature Design and Implementation Record

| Field | Value |
| --- | --- |
| Status | **Implemented and verified vertical slice** — floor plan plus staff inventory onboarding; not the complete Release 1 back office |
| Date | 2026-12-29 |
| Scope amendment | Adds floors, versioned 2D layouts, public guest viewing, minimal maintenance data, room attribute extensions, and tenant/finance read endpoints |
| Code locations | `bhm-be-go/`, `bhm-fe-react/` |
| Supersedes for implemented code | Conflicting statements in the baseline documents listed in §1.2 |

This document is the authoritative scope and behavior record for the currently implemented floor-plan slice. The original [architecture](./architecture.md), [database design](./database-design.md), [API specification](./api-specification.md), and [roadmap](./development-roadmap.md) remain the longer-term design baseline; their broader Release 1 features are **not** all implemented.

---

## 1. Scope amendment

### 1.1 What this feature adds

- A **Floor Plan** domain that stores floor definitions and immutable layout versions only. It stores no room status, tenant, lease, invoice, payment, or maintenance copies.
- A staff-only **designer** using SVG room blocks on a fixed logical `1000 × 700` canvas:
  - select property and floor
  - create floors
  - add existing rooms to a floor's plan
  - drag to move
  - resize with a corner handle
  - configure label, position, width, height, rotation
  - remove a block without deleting the room
  - save a draft version and publish the latest version
- A staff **Inventory** page for onboarding properties, floors, and rooms through their owning modules, editing property details, toggling public visibility, and opening the shared room drawer. Rooms, floors, and layouts stay separate: creating a room shows it as unplaced until the admin saves and publishes it into a plan.
- A **public guest** view of published plans for public properties, with property/floor selection, a read-only shared viewer, and a public room detail page.
- **Derived room status** for Available, Reserved, Occupied, Maintenance, and Inactive, computed from the owning modules' records.
- Admin **room detail drawer** with room info, current tenant, contact/profile, rental dates, invoice/payment/outstanding information, history, and state-changing actions.
- Security controls: authenticated admin routes, property scope, CSRF, public/private projection separation, public visibility only after publish.

### 1.2 Supersessions and deliberate slice differences

For the implemented code, this document supersedes the baseline where they differ:

| Baseline statement | Implemented feature-slice behavior |
| --- | --- |
| Staff-only Release 1; public guest access deferred | Public **read-only guest** floor plans and public room details are included. There is still no resident account/self-service portal. |
| Maintenance deferred | A minimal `maintenance_records` table, create/resolve APIs, and report/resolve controls in the admin room drawer are included so Maintenance status is derived from real maintenance data. There is no maintenance assignment/work-order workflow or standalone maintenance page. |
| No floors or floor-plan geometry | Floors, immutable layout versions, and versioned placement geometry are added (`floor_layout_versions`, `floor_layout_rooms`). |
| Room fields are label/floor/default rent only | Rooms add `room_type`, `facilities`, `images`, `notes`, and active/inactive lifecycle. Property-scoped room list/create APIs and an Inventory UI are included. The floor-plan designer still only places existing rooms; it does not create room records. |
| Lease statuses: `UPCOMING → ACTIVE → ENDED` | Adds `PENDING` (reservation awaiting approval) and `CANCELED` cancellation. `PENDING → UPCOMING` is the **Approve reservation** action; `PENDING`/`UPCOMING → CANCELED` is the cancel action. `UPCOMING` is shown as **Reserved**; `ACTIVE` as **Occupied**. |
| Check-in only when today equals `startDate` | Slice check-in allows an approved reservation from its start date onward while it has not ended, subject to room/maintenance/active-lease checks. The exact-start-date baseline rule remains unimplemented for this slice. |
| Monthly recurring rent engine and full allocation/refund ledger | Only a check-in invoice with one rent line is generated. Receipts link directly to an invoice. Recurring billing, allocations, credits, refunds, invoice voiding, and recurring worker are not implemented. |
| Invoice/payment tables and APIs from the baseline | Simplified but real tables: `invoices`, `invoice_line_items`, `payments`; derived balance view `invoice_balances`. The admin drawer displays their projections. No payment-recording API or finance UI is exposed. |
| Baseline API endpoint list | The feature adds floors, layout publications, public room detail, maintenance, lease approval/cancel/check-in/check-out, and tenant creation endpoints. See §5 for the implemented contract. |

### 1.3 Non-goals and untouched baseline

The following remain unimplemented: invitations/user-management UI, password reset, rate limiting, audit browsing, recurring billing worker, allocation/refund ledger, payment gateway, notifications, exports, resident portal, multi-currency, expenses/accounting, and the broader staff dashboard. Their baseline design is not evidence of implementation.

---

## 2. Component and module architecture

```mermaid
flowchart LR
    subgraph Browser["Browser"]
        Admin["AdminFloorPlanPage<br/>FloorPlanEditor"]
        Public["PublicFloorPlanPage<br/>PublicRoomPage"]
        Shared["Shared SVG viewer<br/>FloorPlanViewer / Canvas / Room"]
        Drawer["RoomDetailDrawer<br/>admin only"]
    end
    subgraph API["bhm-be-go"]
        HTTP["HTTP API + auth/CSRF middleware"]
        Auth["auth"]
        Property["property<br/>properties, rooms"]
        Leasing["leasing<br/>residents, leases"]
        Maint["maintenance"]
        Billing["billing<br/>invoices, payments"]
        Flow["floorplan<br/>floors, versions, public projections"]
        Workflow["workflow<br/>room detail composition"]
    end
    DB[("PostgreSQL")]

    Admin --> Shared
    Admin --> Drawer
    Public --> Shared
    Admin -->|"admin API client"| HTTP
    Public -->|"public API client"| HTTP
    Drawer -->|"authorized callbacks"| Admin
    HTTP --> Auth
    HTTP --> Property
    HTTP --> Leasing
    HTTP --> Maint
    HTTP --> Billing
    HTTP --> Flow
    HTTP --> Workflow
    Flow --> Property
    Workflow --> Property
    Workflow --> Leasing
    Workflow --> Maint
    Workflow --> Billing
    Auth --> DB
    Property --> DB
    Leasing --> DB
    Maint --> DB
    Billing --> DB
    Flow --> DB
```

Key boundaries:

- `internal/floorplan` owns floors and layout versions. It calls the property service for room summaries; it never writes room, lease, or maintenance tables.
- `internal/leasing` owns residents and leases. It verifies room state and applies room-row/lease-row locks. It calls Billing through a narrow `InvoiceIssuer` port at check-in.
- `internal/billing` owns invoices, invoice lines, and payments; it never imports Leasing.
- `internal/maintenance` owns maintenance records.
- `internal/workflow` composes the admin room detail from Property, Leasing, Maintenance, and Billing projections. It stores nothing.
- `internal/httpapi` contains the HTTP handlers. The shared SVG components contain no fetch calls, no authorization decisions, and no persistence.

The frontend API boundary is split: `src/features/admin/admin-api.ts` and `src/features/public/public-api.ts`. Public UI never calls an admin endpoint and admin UI never consumes the public API for sensitive data.

---

## 3. Room status derivation

Room status is stored only in the read model `room_current_status` (a PostgreSQL view). Layout tables have **no status column**; the test suite asserts this.

Priority from highest to lowest:

| Priority | Condition | Status | Color token |
| --- | --- | --- | --- |
| 1 | `rooms.status = 'INACTIVE'` | `INACTIVE` | Slate |
| 2 | An `ACTIVE` lease exists for the room | `OCCUPIED` | Blue |
| 3 | An `OPEN` or `IN_PROGRESS` maintenance record exists | `MAINTENANCE` | Orange |
| 4 | An `UPCOMING` (approved) lease exists for the room | `RESERVED` | Amber |
| 5 | Otherwise | `AVAILABLE` | Green |

Consequences:

- A `PENDING` reservation does not reserve/block the room; it becomes visible as Reserved only after approval. It is not one of the five visual statuses.
- Occupancy outranks maintenance. A maintenance record opened on an occupied room does not hide the active tenant; new tenancy/check-in is still blocked by open maintenance.
- Maintenance is intentionally ranked above RESERVED/AVAILABLE so an open repair prevents new tenancy and is visible on the plan.
- `isAvailable` is true only when the derived status is `AVAILABLE`.
- JSON/DB status values are uppercase; display labels are **Available, Reserved, Occupied, Maintenance, Inactive**. The same map in `bhm-fe-react/src/shared/floor-plan/constants.ts` is used by room blocks, legend, badges, and the drawer.

Status changes are verified through real state transitions: approve pending reservation → check-in → check-out; open/resolve maintenance; deactivate/reactivate room.

---

## 4. Data model

PostgreSQL migration: `bhm-be-go/internal/platform/migrations/0001_floor_plan.sql`.

### 4.1 Tables

| Table | Purpose and notable constraints |
| --- | --- |
| `users` | Staff accounts; `ADMIN` or `MANAGER`; Argon2id hash; active/suspended lifecycle. |
| `sessions` | Hashed opaque session token, CSRF token, idle/absolute expiry; one row per login. |
| `properties` | Property profile, unique uppercase `code`, `is_public` switch. |
| `property_assignments` | Manager-to-property scope. Admin access is implicit. |
| `floors` | Floor name, display order, active/inactive, unique name per property. |
| `rooms` | Property/floor, room number, type, monthly rent, facilities JSON array, images JSON array, internal notes, lifecycle. Unique room number per property; foreign key ensures floor belongs to the same property. |
| `residents` | Property-scoped tenant profile and emergency contact data. |
| `leases` | Resident/room/property, status (`PENDING`, `UPCOMING`, `ACTIVE`, `ENDED`, `CANCELED`), start/end dates, rent snapshot, approval/check-in/check-out timestamps. Partial unique indexes enforce at most one `ACTIVE` and at most one `UPCOMING` lease per room. |
| `maintenance_records` | Room maintenance with `OPEN`, `IN_PROGRESS`, `RESOLVED`, opened/resolved timestamps. |
| `document_sequences` | Per-property/year sequence for document numbers. |
| `invoices` | Issued rent invoice per lease period, unique `(lease_id, billing_period_start)`. |
| `invoice_line_items` | Immutable positive amount lines; this slice writes one `RENT` line. |
| `payments` | Receipt linked directly to an invoice, with method, reference, paid time, POSTED/VOIDED. |
| `floor_layout_versions` | Immutable saved snapshot per floor/version, creator, fixed canvas constraints (`1000 × 700`), optional publication timestamp/publisher. Unique `(floor_id, version)`; partial unique index permits at most one published row per floor. |
| `floor_layout_rooms` | Placement per layout version/room: `position_x`, `position_y`, `width`, `height`, `rotation` in `{0,90,180,270}`, optional label. Unique `(layout_version_id, room_id)` prevents duplicate room placement. |

### 4.2 Derived views

- `room_current_status` — the single room-status derivation described in §3.
- `invoice_balances` — derives invoice total, paid amount (only POSTED payments), outstanding amount, and payment status (`UNPAID`, `PARTIALLY_PAID`, `PAID`, `VOID`).

### 4.3 Layout version semantics

1. A floor with no saved layout is returned as version `0` with no placements.
2. `PUT /floors/{floorId}/layout` requires `baseVersion` equal to the current latest version and inserts **a new version snapshot plus its placements** in one transaction. It never edits an older version.
3. `POST /floors/{floorId}/layout/publish` accepts only the latest saved version (never an older version, preventing accidental rollback). It clears the previous published marker and marks the target version published in one transaction.
4. The public layout endpoint reads only the row where `published_at IS NOT NULL`. Draft versions and unpublished floors are invisible.
5. Removing a room from a saved version removes only a placement from the new version. Existing room records, leases, history, and other versions remain.
6. The floor row is locked while saving/publishing to serialize competing writers. Stale `baseVersion` returns `409 VERSION_CONFLICT`; the server never merges automatically.

### 4.4 Geometry validation

- Logical canvas: fixed `1000 × 700` units. The client never supplies an arbitrary canvas size.
- `width ≥ 40`, `40 ≤ height ≤ 700`; positions at least `0`; rotation `0`, `90`, `180`, or `270`.
- Rotation uses the block's centre. A 90°/270° block swaps its visual width/height footprint. The clamped bounding footprint must satisfy `positionX + footprintWidth ≤ 1000` and `positionY + footprintHeight ≤ 700`.
- Every placed room must exist, belong to the floor, and appear only once.
- Labels are optional overrides, trimmed, max 60 characters. Empty labels fall back to room number at render time.

### 4.5 Invariants under concurrency

- Adding a tenant/pending reservation, approving, checking in, and checking out lock the room first and then the lease, creating a consistent order.
- Check-in creates the first invoice inside the same transaction through the Leasing → Billing port. A failure rolls both back.
- Partial unique indexes are the database backstop for one active and one approved/reserved lease per room.
- Floor save/publish locks the floor row; unique version and room-placement keys reject races.

---

## 5. Implemented API contract

Base: `/api/v1`. JSON success envelope: `{ "data": ... }`; error: `{ "error": { "code", "message", "fields?", "requestId" } }`. All unsafe authenticated routes require `X-CSRF-Token`. Timestamps are UTC RFC 3339; dates are `YYYY-MM-DD`; money is whole-IDR integers.

### 5.1 Endpoint table

| Method | Path | Access | Success | Behavior |
| --- | --- | --- | --- | --- |
| `POST` | `/auth/login` | Public | 200 | Body `{email,password}`; sets `HttpOnly` session cookie, returns `{user,csrfToken,expiresAt}` |
| `GET` | `/auth/session` | Auth | 200 | Restore user, CSRF token, expiry |
| `POST` | `/auth/logout` | Auth + CSRF | 204 | Revoke current session |
| `GET` | `/properties` | Auth | 200 | All properties for ADMIN; assigned properties for MANAGER |
| `POST` | `/properties` | Admin + CSRF | 201 | Create property (`code,name,addressLine1?,city?,isPublic?`) |
| `PATCH` | `/properties/{propertyId}` | Admin + CSRF | 200 | Update name/address/city/public flag |
| `GET` | `/properties/{propertyId}/floors` | Property access | 200 | Floor summaries with latest/published layout version and room count |
| `POST` | `/properties/{propertyId}/floors` | Property access + CSRF | 201 | `{name,displayOrder?}`; duplicate name per property → 409 |
| `GET` | `/properties/{propertyId}/rooms` | Property access | 200 | All property rooms across floors with admin fields (status, lifecycle, notes, names) |
| `POST` | `/properties/{propertyId}/rooms` | Property access + CSRF | 201 | Create a room under one of the property's floors; validation/duplicate handling; new room is unplaced in layouts |
| `GET` | `/floors/{floorId}/layout` | Property access | 200 | Latest saved version (or 0), latest placements, unplaced rooms |
| `PUT` | `/floors/{floorId}/layout` | Property access + CSRF | 200 | Save new version; body `{baseVersion,placements[]}` |
| `POST` | `/floors/{floorId}/layout/publish` | Property access + CSRF | 200 | Body `{version}`; only latest version can be published |
| `GET` | `/rooms/{roomId}` | Property access | 200 | **Admin-only projection**: room, tenant, contact, lease, invoices, payments, history |
| `PATCH` | `/rooms/{roomId}` | Property access + CSRF | 200 | Edit room number/type/rent/facilities/images/notes/status; returns full admin room detail |
| `POST` | `/rooms/{roomId}/tenants` | Property access + CSRF | 201 | Create resident and `UPCOMING` lease; blocked by occupancy/reservation/maintenance/inactive room |
| `POST` | `/rooms/{roomId}/reservations` | Property access + CSRF | 201 | Create resident and `PENDING` lease (pending approval) |
| `POST` | `/rooms/{roomId}/maintenance` | Property access + CSRF | 201 | Open maintenance record |
| `POST` | `/maintenance/{maintenanceId}/resolve` | Property access + CSRF | 200 | Mark maintenance resolved |
| `POST` | `/leases/{leaseId}/approve` | Property access + CSRF | 200 | `PENDING → UPCOMING` if room is available for approval |
| `POST` | `/leases/{leaseId}/check-in` | Property access + CSRF | 200 | `UPCOMING → ACTIVE`; validations; generates first invoice atomically |
| `POST` | `/leases/{leaseId}/check-out` | Property access + CSRF | 200 | `ACTIVE → ENDED`; sets checkout date to today |
| `POST` | `/leases/{leaseId}/cancel` | Property access + CSRF | 200 | `PENDING`/`UPCOMING → CANCELED`; releases the room hold; active leases must use checkout |
| `GET` | `/public/properties` | Public | 200 | Public properties with at least one active floor with a published plan |
| `GET` | `/public/properties/{propertyId}/floors` | Public | 200 | Active floors with a published version; 404 for private/unknown property |
| `GET` | `/public/floors/{floorId}/layout` | Public | 200 | Only the published version, with public-safe room summaries; 404 if private/unpublished/inactive |
| `GET` | `/public/rooms/{roomId}` | Public | 200 | Public room info for a room on a currently published plan; 404 otherwise |

Non-`/api/v1` health endpoints: `GET /health/live` returns `{status:"ok"}`, `GET /health/ready` pings PostgreSQL.

### 5.2 Layout payloads

`GET /floors/{floorId}/layout` response (`data`):

```json
{
  "property": { "id": "...", "code": "MELATI", "name": "Kost Melati", "addressLine1": "...", "city": "...", "isPublic": true },
  "floor": { "id": "...", "propertyId": "...", "name": "Ground Floor", "displayOrder": 10, "status": "ACTIVE", "roomCount": 4, "latestVersion": 2, "publishedVersion": 1 },
  "layout": {
    "version": 2,
    "publishedVersion": 1,
    "isPublished": false,
    "canvasWidth": 1000,
    "canvasHeight": 700,
    "updatedAt": "2026-12-29T...",
    "publishedAt": "2026-12-29T...",
    "placements": [
      {
        "roomId": "...",
        "label": "Deluxe 101",
        "positionX": 60,
        "positionY": 60,
        "width": 350,
        "height": 230,
        "rotation": 0,
        "room": {
          "id": "...", "propertyId": "...", "floorId": "...", "roomNumber": "101",
          "roomType": "Deluxe", "monthlyRent": 2000000,
          "facilities": ["AC", "Private Bathroom"], "images": ["/rooms/room-1.svg"],
          "status": "OCCUPIED", "isAvailable": false
        }
      }
    ]
  },
  "unplacedRooms": []
}
```

`PUT` request body:

```json
{
  "baseVersion": 1,
  "placements": [
    { "roomId": "...", "label": "Deluxe 101", "positionX": 60, "positionY": 60, "width": 350, "height": 230, "rotation": 0 }
  ]
}
```

`placement.label` may be `null`; `rotation` may be omitted and defaults to 0. Unknown request fields are rejected. Versions start at 0 for an unsaved floor. Successful save returns the new version with `publishedVersion` still pointing at the last published version and `isPublished = false` when a newer draft exists.

Public layout response:

```json
{
  "property": { "id": "...", "name": "Kost Melati", "addressLine1": "...", "city": "Bandung" },
  "floor": { "id": "...", "propertyId": "...", "name": "Ground Floor", "displayOrder": 10, "publishedVersion": 1 },
  "layout": {
    "version": 1,
    "publishedAt": "2026-12-29T...",
    "canvasWidth": 1000,
    "canvasHeight": 700,
    "placements": [
      { "roomId": "...", "label": "Deluxe 101", "positionX": 60, "positionY": 60, "width": 350, "height": 230, "rotation": 0,
        "room": { "id": "...", "propertyId": "...", "floorId": "...", "roomNumber": "101", "roomType": "Deluxe",
          "monthlyRent": 2000000, "facilities": ["AC"], "images": ["/rooms/room-1.svg"], "status": "OCCUPIED", "isAvailable": false } }
    ]
  }
}
```

Public projections explicitly exclude tenant names, tenant contact fields, current/upcoming/pending lease records, invoice/payment fields, profile/internal notes, and room lifecycle notes. They include only the properties shown above.

### 5.3 Admin room detail projection

`GET /rooms/{roomId}` returns:

- `room`: public-safe room fields plus `propertyName`, `floorName`, `notes`, `lifecycleStatus`.
- `currentLease`: active lease and resident contact/profile (`fullName`, `phone`, `email`, emergency contacts, `profileNotes`).
- `upcomingLease`: the approved reservation, if any.
- `pendingReservations`: pending reservations with resident, dates, rent.
- `finance`: `currentInvoice` (latest issued invoice), `paymentHistory`, `totalOutstanding`.
- `history`: `previousTenants`, `previousLeases`, `maintenance` records.

Tenant/finance fields are served only by this authenticated, property-scoped route.

### 5.4 Error codes used by this slice

`MALFORMED_REQUEST` (400), `IDEMPOTENCY_KEY_REQUIRED` not used, `UNAUTHENTICATED` (401), `INVALID_CREDENTIALS` (401), `CSRF_INVALID` (403), `FORBIDDEN` (403, admin-only property write), `NOT_FOUND` (404, includes unassigned property/floor/room), `VALIDATION_FAILED` (422 with field map), `VERSION_CONFLICT` (409), `INVALID_STATE` (409), `ROOM_UNAVAILABLE` (409), `RESOURCE_CONFLICT` (409), `PAYLOAD_TOO_LARGE` (413), `METHOD_NOT_ALLOWED` (405), `INTERNAL_ERROR` (500). Missing payment idempotency codes from the baseline do not apply because those money commands are not implemented here.

### 5.5 Lease and room action rules in this slice

- Add tenant/reservation: requires room in property scope, room `ACTIVE`, no `ACTIVE`/`UPCOMING` lease. Add tenant also rejects open maintenance. Pending reservations may be recorded while maintenance is open, but approval requires no open maintenance.
- Approve reservation: requires `PENDING`, room `ACTIVE`, no other active/upcoming lease, no open maintenance, and the reservation's end date not passed.
- Check-in: requires `UPCOMING`, room `ACTIVE`, start date on/before today, end date not passed, no other active lease, no open maintenance. It records server time as `checked_in_at`, creates one invoice (`RENT`) for the rent period starting at the lease start date, and commits everything atomically. `POST /leases/{id}/check-in` accepts no body.
- Check-out: requires `ACTIVE`; marks `ENDED`, records server time, and sets the end date to the current business date. No proration/credit is calculated. Outstanding balances do not block checkout.
- Cancel reservation: requires `PENDING` or `UPCOMING` and marks it `CANCELED`; this frees the hold without inventing occupancy or billing history. An `ACTIVE` lease must be checked out instead.
- Property onboarding: creating/updating properties is `ADMIN` only. A property code is uppercase `A-Z/0-9`, 2–12 characters, and immutable; `isPublic` toggles guest visibility without publishing any layout. Changing it away from public immediately removes guest endpoints for that property, subject to client cache refresh.
- Inventory creation: room list/create requires property access and CSRF. A room needs an existing floor of the same property, unique room number within the property, room type, and positive bounded rent; facilities/images are cleaned string lists and notes are bounded. Created rooms start `ACTIVE` and have no lease. The operation does not create or modify any layout version; the room appears in the admin layout API's `unplacedRooms` and can then be placed and published.
- Room edit: number/type/rent/facilities/images/notes/status. Making a room `INACTIVE` is rejected while it has an `ACTIVE` or `UPCOMING` lease. Archived/inactive rooms remain visible to admins with Inactive status; no rooms are hard-deleted.
- Room deletion, floor deletion/reassignment, and property deletion are not exposed by this slice. New rooms are created through the room module API and appear as unplaced rooms until placed in a layout; property/floor/room onboarding is available in the admin Inventory page.
- Business dates for checks use the server's configured `APP_TIMEZONE` (default `Asia/Jakarta`). The frontend date inputs are browser-local convenience values and the backend revalidates.

---

## 6. Frontend shared component architecture

### 6.1 Required components

| Component | Role |
| --- | --- |
| `FloorPlanViewer` | Single shared SVG renderer + interaction mode. Props: `mode`, `floorId?`, `rooms`, `editable?`, `selectedRoomId?`, `onRoomClick?`, `onRoomSelect?`, `onLayoutChange?`, canvas dimensions, loading/error/empty state. **No API calls, no auth checks.** |
| `FloorPlanCanvas` | SVG surface, grid, fixed logical viewBox, pointer plumbing. |
| `FloorPlanRoom` | Room block with consistent status fill/border/label, hover, selection, focus/ARIA, optional resize handle. |
| `FloorSelector` | Reusable labeled floor `<select>` for both audiences. |
| `RoomStatusLegend` | Same five status labels/swatches in both audiences. |
| `RoomDetailDrawer` | Admin-only dialog for room info, tenant contact/profile, finance, history, edit/add-tenant forms and state actions. Receives data and callbacks; never fetches. |
| `FloorPlanEditor` | Admin composition around `FloorPlanViewer`: add existing room, version/status badges, Save/Publish, status legend, side panel. Owns only UI composition; page callbacks perform API operations. |
| `RoomLayoutPropertiesPanel` | Label, position, dimensions, rotation, room-detail and remove controls. Number fields commit on blur/Enter and clamp to canvas bounds. |
| `InventoryPage` | Staff onboarding for properties, floors, and rooms using the property, floor, and room APIs. Reuses the same `RoomDetailDrawer` and drawer controller as the designer for maintenance and tenant actions. Admin-only property controls are hidden from managers and independently enforced by the API. |
| `AdminHeader` | Shared admin shell navigation (`Floor plans`, `Inventory`), signed-in identity, public-site link, and sign-out. |

### 6.2 Mode configuration

`FloorPlanViewer` receives a configuration object rather than merging admin and guest pages:

```tsx
type FloorPlanViewerProps = {
  mode: 'admin' | 'public';
  floorId?: string;
  rooms: FloorPlanRoom[];
  canvasWidth?: number;
  canvasHeight?: number;
  editable?: boolean;                 // honored only when mode === 'admin'
  selectedRoomId?: string | null;
  loading?: boolean;
  error?: string | null;
  emptyMessage?: string;
  onRoomClick?: (roomId: string) => void;
  onRoomSelect?: (roomId: string | null) => void;
  onLayoutChange?: (layout: FloorPlanLayout) => void;
};
```

- **Admin editable:** displays "Edit mode", drag-to-move, corner resize, keyboard nudge, selection frame, properties/open-details callbacks.
- **Public:** always read-only even if a caller passes `editable`; no resize handles; "Read-only" chip; clicking selects/navigates through the public page. No admin data is passed to it.
- **Admin non-editable** is still supported by the same viewer for future read-only roles.

### 6.3 Interaction details

- Fixed logical canvas `1000 × 700`; SVG `viewBox` drives zoom/pan. Zoom buttons (`−`, `+`, `Reset`) plus non-passive wheel zoom around the pointer and background drag pan.
- Drag/resize coordinate conversion uses the SVG client rect and current viewBox; rotated blocks keep a correct bounding footprint. Keyboard arrows nudge 10 units, Shift+arrow 2 units; Enter/Space opens details; Escape clears a selected room.
- Geometry is clamped client-side for immediate feedback, then revalidated server-side. Client clamping never replaces backend validation.
- Loading shows a status panel; error shows an alert panel; empty shows a canvas overlay with guidance.
- Responsive: editor stacks at `≤1040px`; forms, drawer, and controls collapse at mobile widths. The canvas maintains its 1000:700 aspect ratio.
- Public room card shows a simple 2D room-block plan, status legend, room number, price, facilities, images, and availability; no private data.

### 6.4 Routes and data fetching

| Route | Page | API |
| --- | --- | --- |
| `/floor-plans` | Public guest | Public properties/floors/layout |
| `/rooms/:roomId` | Public guest | Public room |
| `/login` | Staff login | Auth login |
| `/admin/floor-plans` | Protected staff designer | Admin properties/floors/layout/room/action APIs |
| `/admin/inventory` | Protected staff inventory | Admin properties/floors/rooms, property settings where admin, and the shared room drawer APIs |

`AuthProvider` bootstraps `/auth/session`; `RequireAuth` guards `/admin/floor-plans`. The CSRF token is held in memory only. Admin and public API modules are separate; the viewer/editor/drawer never import them.

---

## 7. Security and privacy

- **Authentication:** opaque random session token in `HttpOnly`, `SameSite=Lax` cookie; only SHA-256 hash stored. Login creates a new session. `COOKIE_SECURE=true` and `COOKIE_NAME=__Host-bhm_session` are the production settings. Absolute 24h/idle 8h expiry by default; `last_seen_at` refresh is throttled. Session tokens are never returned in JSON.
- **Passwords:** Argon2id with per-password salt; no default admin password; seed requires `ADMIN_PASSWORD` of at least 12 characters.
- **CSRF:** `X-CSRF-Token` is required for every authenticated `POST`/`PUT`/`PATCH`/`DELETE`; missing/invalid → `403 CSRF_INVALID`. Logout is also protected.
- **Authorization:** Admin-only property creation/update; managers require an assignment row for property/floor/room endpoints. Out-of-scope IDs return `404`. Floor layout and room detail checks derive property from the referenced floor/room and then verify scope.
- **Inventory authorization:** property create/edit/public-toggle are admin-only and the UI hides those controls from managers; floor/room create APIs allow an assigned manager. The backend remains authoritative and tests cover both manager and admin paths.
- **CSRF/auth is enforced before data changes**; the UI hiding buttons is not a security boundary.
- **Public privacy:** public queries select explicit fields from `properties`, `floors`, `floor_layout_versions`, `floor_layout_rooms`, and `rooms` plus only the derived status view. The status view internally reads lease/maintenance facts for the boolean status derivation, but public responses never join or expose residents, tenant contact data, lease contracts, invoices, payments, or internal notes. Public room detail requires the room to appear in a published version of an active floor of a public property.
- **Public read-only:** only `GET` public routes exist; unsafe requests are not defined for public routes.
- **Published-only visibility:** private properties, inactive floors, and unpublished/unpublished-newer versions never leak through public endpoints. Tests assert an unpublished draft and private property return 404 and that guest payloads omit tenant/contact/finance/notes values.
- **Input validation:** 1 MiB JSON limit, unknown JSON fields rejected, server-side enum/date/money/geometry validation, parameterized SQL, `READ COMMITTED` with explicit locks.
- **Frontend token handling:** no tokens in localStorage/sessionStorage; renderer/editor receive callbacks only; error messages are shown from the server.
- **Not yet in this slice:** rate limiting, CSP/security-header middleware at the app (reverse proxy can add them), persistent audit trail, MFA, password reset, automated dependency/secret scanning config.

---

## 8. Verification evidence

Recorded 2026-12-29 in this workspace:

### Backend

```text
$env:TEST_DATABASE_URL="postgres://postgres:postgres@127.0.0.1:5432/bhm_feature_test?sslmode=disable"
go test ./...
ok  bhm-be-go/internal/httpapi
ok  bhm-be-go/internal/billing
ok  bhm-be-go/internal/floorplan
```

The HTTP integration suite runs real migrations against PostgreSQL 18 and resets its dedicated test schema per test. It verifies:

- public property/floor/layout visibility and private/unpublished 404s;
- public payload privacy (known tenant names, contacts, invoice/payment markers, profile notes absent);
- admin/manager authorization, assigned/unassigned manager behavior, CSRF, anonymous rejection;
- adding a floor, initial version 0, save/publish/versioning, draft-vs-public separation, stale-version conflict, version 2 rotation/label, floor-scoped room validation, duplicate-room rejection, canvas/rotation bounds;
- no status columns in layout tables and real status changes through approve/cancel/check-in/check-out/maintenance/archive transitions, including pending reservations not changing the visual status until approved;
- room detail tenant/finance/history, partial payment projection, room editing, add tenant, check-in/out, maintenance rejection for tenancy, and history exposure.
- property onboarding, public-visibility toggling, room list/create validation, duplicate room numbers, floor/property scoping, manager access, CSRF, and new rooms appearing as unplaced inventory without changing layout versions.

### Frontend

```text
npm run typecheck   # passes
npm test            # 5 files, 22 tests pass
npm run build       # production build passes
npm run smoke:ui    # browser smoke passes against demo seed
```

Component tests cover both viewer modes (including read-only public mode and admin drag/resize/keyboard), status color/label consistency, editor add/remove/label/dimension/position/rotation/save/publish callbacks, admin drawer data/forms/actions including maintenance report/resolve, and the reusable room-drawer controller's loading/mutation/refresh/CSRF behavior.

The browser smoke uses an installed Chrome/Edge and confirms public plan → public room detail, admin login → designer → authorized room drawer, the Inventory page with property/room forms and a second authorized drawer, and mobile layout, plus browser console/page-error checks. A one-off disposable onboarding E2E additionally verified the complete UI chain **create property → create floor → add room → report/resolve maintenance → add room to layout → save → publish → public room page**; the demo database was reset and reseeded afterward.

Visual evidence (generated by the smoke script, not committed source):

- `bhm-fe-react/test-results/public-floor-plan.png`
- `bhm-fe-react/test-results/public-room-detail.png`
- `bhm-fe-react/test-results/admin-floor-plan-designer.png`
- `bhm-fe-react/test-results/admin-room-detail.png`
- `bhm-fe-react/test-results/admin-inventory.png`
- `bhm-fe-react/test-results/e2e-onboarding-public-room.png`

---

## 9. Remaining work and known limitations

This feature slice is complete and verified for the scope above, but it is not the complete Boarding House Management System described in the baseline. Remaining work:

1. **Full Release 1 identity:** invitations, accept/reset password, user admin UI/API, role management UI, token revocation workflows, rate limiting. Current accounts come from the seed command.
2. **Full finance:** recurring monthly invoice worker, invoice void, fee/manual charges, allocation ledger, credits, refunds, recording receipts through an API/UI, tax. Current invoices are first-period only at check-in; seeded historical payments are direct invoice receipts.
3. **Lease lifecycle completeness:** edit/reschedule endpoints and UI, monthly rollover, early-checkout/proration policy, renewal. This slice supports add tenant/reservation, approve, cancel pending/reserved leases, check-in, and check-out only. It is intentionally more permissive than the baseline exact-start-date check-in.
4. **Maintenance workflow depth:** report/resolve is available in the room drawer, but assignment, scheduled work, attachments, notifications, and a standalone maintenance page are not implemented.
5. **Inventory lifecycle depth:** property/floor/room onboarding, property detail editing, public toggle, and room editing are available; property/floor/room deletion or archiving, room floor reassignment, and room-image upload are not. Rooms are still placed into layouts only from the floor-plan designer.
6. **Audit, observability, hardening:** no `audit_events` table/read UI, structured request logging, rate limiting, CSP/HSTS app middleware, metrics, backup/restore runbook automation, or OpenAPI artifact generation in this slice. TypeScript API types are hand-maintained.
7. **Resident portal, notifications, reports/exports, multi-currency, shared-room/bed model:** not implemented.
8. **Automated E2E in CI:** `smoke:ui` is an optional script requiring an installed browser, a seeded database, and running API/frontend servers; it is not part of `npm test`.
9. **Documentation baseline alignment:** the four original documents remain long-term plans; this amendment is the current implemented contract. A future full Release 1 implementation should reconcile the baseline field-by-field rather than assuming it is already built.

---

## 10. How to run the slice

Backend commands, environment variables, seed data, and test instructions are in [bhm-be-go/README.md](../bhm-be-go/README.md). Frontend commands, routes, shared component map, and smoke instructions are in [bhm-fe-react/README.md](../bhm-fe-react/README.md).
