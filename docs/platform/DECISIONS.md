# EmberWolf Platform — Decision Register

**As of December 5, 2026.** The product pivot and broad phase order are owner-directed. The decisions below are **OPEN** unless expressly noted otherwise. An option listed here is not an authorization.

| ID | Decision | Current state / required choice |
| --- | --- | --- |
| PLATFORM-001 | Dedicated platform repository | **Open.** Recommended: separate clean repository from the Foundry-derived `neon-requiem-dnd` tree; approve name, visibility, maintainers and GDD linking/migration. |
| PLATFORM-002 | Branding and hostname | **Open.** Select product name, public domain/subdomain and exact deployment boundaries; confirm there are no conflicts with existing services. |
| PLATFORM-003 | Site/API stack | **Open.** Compare maintainable current frameworks and language/tooling with operational, testing and security tradeoffs. No stack selected. |
| PLATFORM-004 | Authentication and account policy | **Open.** Choose trusted managed versus self-hosted identity, MFA, session, email verification, reset and abuse defenses; determine age/privacy requirements. |
| PLATFORM-005 | Data storage and isolation | **Open.** Choose app database, data model ownership, backups, recovery, retention and least-privilege permissions. Do not assume an existing production DB is available. |
| PLATFORM-006 | Staging and resource budget | **Open.** Measure representative load, agree on conservative service limits, reserve production headroom and authorize isolated environment and change window. |
| PLATFORM-007 | Multi-game rules interface | **Open.** Define versioned rule packages, shared character identity, schema evolution, system-specific logic and plugin trust boundaries. |
| PLATFORM-008 | Asset and license provenance | **Open.** Inventory reusable original GDD/art and inherited third-party terms; do not copy Foundry/upstream content into platform without approval. |
| PLATFORM-009 | VTT architecture / 3D | **Open.** Define later-state synchronization and 2D client; separately evaluate 3D/client rendering, accessible fallbacks and operating costs. |
| PLATFORM-010 | Existing Foundry development branches | **Open.** Preserve PR #13 and #15 and historical issue records; owner decides archival/close/merge handling. No auto-merge or release. |

## Explicit standing safeguards

- **Confirmed owner direction:** Build a multi-game EmberWolf Games platform, starting with a website and accounts; then a game-system framework; then a 2D VTT, with optional 3D exploration.
- **Confirmed preservation requirement:** Do not delete or disrupt legacy source, worlds, production mail/DNS/web/game hosting or backups.
- **Planning-only status:** No code migration, production deployment, system version change or compatibility claim is authorized.
- **Approval discipline:** Link a decision to its rationale, owner and date before promoting it to `Approved`. Review the [Phase 0 gate](PHASE-0-AND-1-PLAN.md) before any implementation assignment.

Useful references: [platform charter](README.md), [sanitized server baseline](SERVER-RESOURCE-BASELINE-2026-12-05.md), [Neon Requiem GDD](../project/gdd/README.md).
