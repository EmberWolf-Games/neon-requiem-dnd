# Platform Preparation — Phase 0 and Phase 1

**Status:** Proposed execution plan for owner review (December 5, 2026). **No website code, account service, database, domain, resource reservation or deployment has been created by this document.**

## Phase 0 — Decide, protect, measure

**Goal:** Establish a safe implementation boundary without impacting existing production services.

| Work package | Deliverable / acceptance evidence |
| --- | --- |
| Product boundary | Approve new platform repository name/visibility and ownership of game-design versus platform code. Preserve existing Foundry-derived files, branches, worlds and notices. |
| Capacity and observability | Recheck the [host snapshot](SERVER-RESOURCE-BASELINE-2026-12-05.md) during representative workloads; gather peak CPU/RAM, disk backing, I/O, network, backup windows and growth. Document explicit headroom and approved staging limits. |
| Deployment isolation | Decide **local-only versus separately authorized staging**. For any server staging, approve isolated service identity, storage, grants, service limits, logging and rollback. No shared-service changes until reviewed. |
| Security and privacy | Threat-model registration, credential theft, session abuse, account recovery, email verification, authorization boundaries, personal data, child/age policy where relevant, and operational access. |
| Technology decision | Compare at least two supported approaches for web runtime, frontend, database, identity provider and deployment approach. Record tradeoffs in operational burden, security, portability, cost and future real-time support. |
| Governance | Name decision owners, approval gates, minimal CI checks, secrets policy, release/rollback ownership and incident response contacts. Do not put access details in this public repo. |

**Exit gate:** A reviewed architecture decision, initial threat model, named repository, approved non-production budget/environment, and a bounded Phase 1 backlog. A positive snapshot alone does **not** satisfy this gate.

## Phase 1 — Website and accounts MVP

**Deliver user-visible capabilities only after Phase 0 approval:**

1. **Public website shell:** Responsive home, information, terms/privacy links, accessibility baseline, clear separation of public and signed-in views.
2. **Identity and security:** Registration/sign-in/sign-out, verified email, secure password reset or approved identity-provider equivalent, protected sessions, logout from other sessions, rate limiting and anti-abuse, and privacy-preserving error handling. Select MFA/admin hardening as explicit acceptance criteria before external users are admitted.
3. **Account and profile:** Basic profile, account preferences, account data export/deletion process, privacy controls and support route. Store minimal personal data.
4. **Authorization and administration:** Server-enforced permissions, restricted operator roles, audit events for sensitive actions, and no cross-account data access.
5. **Operational hygiene:** Configuration/secrets separation, migrations, automated checks, structured logging that excludes credentials, error monitoring, backups with tested restore, maintenance instructions and rollback.
6. **Platform seams:** Establish versioned identifiers for future game systems and content; reserve interfaces for characters/campaigns without pretending they are usable features. Keep rules execution out of authentication code.

**Excluded from Phase 1:** Production Neon Requiem mechanics, payment processing, premium entitlements, open community publishing, real-time VTT sessions, 3D rendering, automatic imported Foundry worlds and media-generation pipelines. These need separate approvals.

## MVP completion criteria

- A new user can register, confirm identity, securely sign in, sign out and recover access using the approved flow.
- Protected API operations enforce authorization **on the server**, with automated negative cross-user tests.
- Registration, reset, login and administration include rate limits, monitored failures and sensible operator access.
- A user can view/edit the permitted profile fields and initiate the agreed personal-data export/deletion process.
- Required privacy/legal copy and data-retention decisions have been reviewed before inviting real users.
- Automated tests and deployment pipeline pass; isolated staging is load-tested against the **approved** resource envelope.
- Backup **and a real restore rehearsal** pass for the new application data; rollback is documented and demonstrated.
- Owner explicitly approves launch after production-service health, domain/TLS and security reviews.

## Later milestones (not part of the first implementation)

- **Phase 2 — Multi-game rules/content platform:** Define schema/versioned rules and character data, permission layers, an extension sandbox/trust model and compatibility migrations; implement one Neon Requiem vertical slice.
- **Phase 3 — 2D VTT:** Campaign roles, session state, authoritative rules, maps, tokens, dice, events, reconnection, persistence, permissions and realistic multi-user load tests.
- **Phase 4 — 3D feasibility and prototype:** Benchmark renderer/device reach, asset pipeline, network synchronization and interoperability with the existing state model. Production commitment requires its own decision.

## Not authorized / waiting for owner decisions

Review [the decision register](DECISIONS.md) before initiating implementation. Neither this document nor the current Foundry repository decides the website domain, new repository, language/framework, database provider, auth approach, staging location, persistent storage or host resource allocation.
