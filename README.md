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

## Contributing / keeping docs in sync

- Update the relevant document in the same change as the code it describes.
- When a feature slice changes implemented scope, update [floor-plan-feature.md](floor-plan-feature.md) (or add a new feature record) and note the change in both repositories' `AGENTS.md` if it affects how the systems are worked on.
- Never commit secrets, `.env` files, or real credentials. Example values only.
- Each code repository has an `AGENTS.md` at its root that points agents here and summarizes the non-obvious project rules.
