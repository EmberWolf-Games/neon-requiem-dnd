# EmberWolf Platform — Architecture Candidates (Decision Proposal)

**Date:** December 5, 2026  
**Status:** PROPOSED, not selected. Consult [decision register](DECISIONS.md), [charter](README.md), and [Phase 0–1 plan](PHASE-0-AND-1-PLAN.md). Do not scaffold production or reserve resources without approval.

## Recommended starting point

A **single modular TypeScript application repository** with a static web client, one server-side API, and an isolated relational data store. Keep it boring to operate and independently testable. Design seams for rules and multiplayer without deploying those subsystems now.

```text
                    Browser / mobile browser
                              |
                   HTTPS on approved hostname
                              |
                  Reviewed shared reverse proxy
                       /               \
               Static web assets    /api/* (loopback)
                  React + Vite       Fastify + TypeScript
                                         |
                                   authorization
                                         |
                          isolated application DB/schema
                            + approved auth/session tables
```

**This is logical topology only.** No hostname, port, proxy configuration, database grant, filesystem path, or server role is assigned.

### Candidate A — lean modular SPA + API (preferred for evaluation)

| Layer | Candidate | Why consider it | What to verify |
| --- | --- | --- | --- |
| Client | React + TypeScript + Vite | Good ecosystem for dashboard UI and future interactive canvas/3D UI; static website shell is inexpensive to serve | Accessibility, content indexing/SEO for public pages, browser support, build size |
| Backend | Fastify + TypeScript | Lightweight HTTP/API service; schema validation and strong testability | Security plugins, operational profile, runtime compatibility |
| Shared contracts | TypeScript + runtime schema validation | Aligns API request/response contracts across client/server | Boundary validation, migration/versioned identifiers |
| Runtime | Maintained Node.js LTS | Existing team familiarity; compatible with frontend/backend tooling | Select and pin an actively supported release and upgrade policy |
| Database | Dedicated MariaDB database + least-privilege app account **if approved** | Reuse existing operational knowledge without another database engine | Isolation, backup/restore, concurrency, grants, migrations, production headroom |
| Authentication | Evaluate **Better Auth** against a dedicated standards-based OIDC provider | Avoid writing own cryptography, password/session and recovery machinery | MariaDB adapter compatibility in a disposable DB, Fastify integration, security updates, operator MFA, recovery and rate limits |

**Special auth caveat:** Better Auth documents Fastify integration, MySQL adapters and 2FA, but this does **not** demonstrate an approved MariaDB production integration. Prove the actual selected versions and migrations in an isolated database. Keep the ability to change providers without rewriting the rest of the platform.

**Alternative B — integrated full-stack framework:** Evaluate a supported Next.js-style React full-stack implementation with its compatible authentication layer. It can simplify public-content rendering and one-app deployment, but adds framework-specific operational constraints and may couple future game/VTT APIs more tightly. A separate standalone API is still possible. Do a written comparison before deciding.

## Candidate repository organization

```text
emberwolf-platform/               # suggested name; do not create until owner approval
├── apps/
│   ├── web/                      # public marketing + authenticated portal
│   └── api/                      # server-enforced identity/profile/permission API
├── packages/
│   ├── contracts/                # request/response validation, shared types
│   ├── ui/                       # accessible, reusable site components
│   └── database/                 # migrations and application data-access code
├── docs/
│   ├── decisions/                # dated ADRs and security decisions
│   ├── product/                  # Phase 1 stories / accessibility requirements
│   └── operations/               # runbook, restore, rollback, observability
├── infra/                        # reviewed local/staging definitions; no secrets
└── .github/workflows/            # small CI for static checks and tests
```

Do **not** copy the existing Foundry system source, bundled assets, release workflows or migration assumptions into this repository.

## Core boundaries to establish now

1. **Identity:** Authentication-provider-owned user and session records, with a stable internal user ID. No custom password hashing, recovery tokens or session algorithms.
2. **Profile:** Separate profile/preferences schema referencing an authenticated user. New user-facing fields require privacy/retention decisions.
3. **Authorization:** Every protected API query is scoped to the caller; administration must enforce permissions server-side, not via a UI toggle. Operator access requires strong MFA.
4. **Audit & privacy:** Audit sensitive administrator/account events without storing passwords, reset tokens, raw session cookies or excessive personal data. Define export/deletion workflow before inviting users.
5. **Game-system boundary:** Later system definitions need game-system IDs, immutable revision IDs, migrations, bounded execution/trust, and a character schema that can survive system updates.
6. **Future VTT boundary:** The backend, not clients, owns authoritative campaign/session actions. Later add reconnectable state synchronization; no websocket gateway or 3D engine is needed to prove Phase 1.
7. **Data integrity:** Database migrations are explicit, reversible where practical, reviewed and rehearsed against a restored non-production backup.

## Resource posture

The read-only Contabo snapshot is promising but **does not establish an allocation**. Prefer a single limited application process and static web files, without Kubernetes, microservices, queue clusters, a new GPU runtime, or dedicated cache service in Phase 1. Only propose numerical CPU/RAM/disk envelopes after representative production peaks, actual backing storage, backups and concurrency have been measured.

Develop locally or in isolated, explicitly authorized staging. If approved for server installation, bind application services to loopback/private sockets and use a reviewed reverse-proxy configuration; never take ownership of shared ports or services.

## Research references checked December 5, 2026

- Vite guide: https://vite.dev/guide/
- Fastify TypeScript and validation: https://fastify.dev/docs/latest/Reference/TypeScript/ and https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/
- Better Auth Fastify integration, MySQL adapter and MFA: https://better-auth.com/docs/integrations/fastify , https://better-auth.com/docs/adapters/mysql and https://better-auth.com/docs/plugins/2fa
- OWASP authentication and session-management checklists: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html and https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- MariaDB privileges: https://mariadb.com/docs/server/reference/sql-statements/account-management-sql-statements/grant

**Decision gate:** Approve the repository boundary, stack/auth/database choice, version policy and isolated staging resource envelope **before implementation**. Architectural preference alone is not an authorization to touch production.
