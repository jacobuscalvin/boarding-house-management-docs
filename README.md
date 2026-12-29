# Boarding House Management — Documentation

Source of truth for the boarding house management system's architecture, contracts, data model, roadmap, and feature records. This repository is meant to be cloned as the sibling `docs/` folder next to the two code repositories:

```text
boarding-house-management/
├── bhm-be-go/      # Go backend  — github.com/jacobuscalvin/boarding-house-management-be
├── bhm-fe-react/   # React frontend — github.com/jacobuscalvin/boarding-house-management-fe
└── docs/           # this repository
```

Both READMEs in the code repositories link to `../docs/...`, so the sibling layout is required for those links to resolve.

## Reading order

1. [floor-plan-feature.md](floor-plan-feature.md) — the **current implemented slice** (Interactive 2D Room Floor Plan + inventory). Start here. It records what is actually built, the amended scope, and known limitations.
2. [architecture.md](architecture.md) — the broader Release 1 system architecture: domains, backend/frontend structure, auth, business rules, testing strategy.
3. [api-specification.md](api-specification.md) — the full wire-level REST contract baseline.
4. [database-design.md](database-design.md) — schema, invariants, locking, constraints.
5. [development-roadmap.md](development-roadmap.md) — phased delivery plan and verification protocol.

## How to interpret these documents

- The architecture, API, database, and roadmap documents describe the **Release 1 target design**. They are not evidence that every feature is implemented.
- **Current behavior** is defined by the code plus [floor-plan-feature.md](floor-plan-feature.md). Where the target design and the implementation differ, the implementation and that feature record describe what exists today; the target design describes where the system is going.
- Scope limits are explicit — see [floor-plan-feature.md §9](floor-plan-feature.md#9-remaining-work-and-known-limitations) and the READMEs.

## New machine setup

Prerequisites: Go 1.26+, PostgreSQL 16+ (tested 18), Node.js 20+ (tested 24) + npm, optional GNU Make. Chrome or Edge is only needed for the optional UI smoke test.

1. **Clone the three repositories side by side** (from the folder that will contain `bhm-be-go/`, `bhm-fe-react/`, and `docs/`):

   ```powershell
   git clone https://github.com/jacobuscalvin/boarding-house-management-be.git bhm-be-go
   git clone https://github.com/jacobuscalvin/boarding-house-management-fe.git bhm-fe-react
   git clone https://github.com/jacobuscalvin/boarding-house-management-docs.git docs
   ```

2. **Backend** (`bhm-be-go`):

   ```powershell
   cd bhm-be-go
   Copy-Item .env.example .env     # then set ADMIN_EMAIL and ADMIN_PASSWORD (>= 12 chars)
   # create the bhm_feature and bhm_feature_test databases once (see README "Run locally")
   go run ./cmd/seed               # idempotent demo data
   go run ./cmd/api                # or: make run
   ```

3. **Frontend** (`bhm-fe-react`):

   ```powershell
   cd ../bhm-fe-react
   npm install
   npm run dev
   ```

   Open <http://127.0.0.1:5173/floor-plans>; the API runs on `127.0.0.1:8080` (the Vite proxy forwards `/api`).

4. **AI agents / contributors:** open the workspace folder that contains all three repositories. Each code repo has an `AGENTS.md` at its root that is picked up automatically and points here; start reading with [floor-plan-feature.md](floor-plan-feature.md).

Not committed by design: `.env`, PostgreSQL data, `node_modules/`, `dist/`, and `test-results/` — they are recreated by the steps above. Verification: `make check` in the backend (uses the dedicated `TEST_DATABASE_URL`) and `npm test`, `npm run typecheck`, `npm run build` in the frontend.

## Contributing / keeping docs in sync

- Update the relevant document in the same change as the code it describes.
- When a feature slice changes implemented scope, update [floor-plan-feature.md](floor-plan-feature.md) (or add a new feature record) and note the change in both repositories' `AGENTS.md` if it affects how the systems are worked on.
- Never commit secrets, `.env` files, or real credentials. Example values only.
- Each code repository has an `AGENTS.md` at its root that points agents here and summarizes the non-obvious project rules.
