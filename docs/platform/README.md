# EmberWolf Games Platform — Charter and Direction

**Status:** Direction confirmed by project owner on December 5, 2026; architecture, technology choices, project/repository boundary, deployment, and resource limits **not yet approved**.

## Product mission

Build an EmberWolf Games-owned tabletop roleplaying platform that can host **multiple game systems**, beginning with **Neon Requiem**. The user-facing experience should eventually combine a digital character/game library with integrated game sessions and a virtual tabletop. D&D Beyond, Foundry VTT, Fantasy Grounds, and TaleSpire are **inspiration/reference points, not code or content sources**; no feature or 3D performance parity is promised.

## Phased direction

1. **Website and identity:** Public website, registration/sign-in, safe account recovery, profiles, account settings, basic platform administration and a secure foundation for owned game content. Keep the first release deliberately small.
2. **Reusable rules and content framework:** Independently versioned game-system definitions, character data, validation and permissions, so Neon Requiem is a consumer of the framework rather than a special case hard-wired into it.
3. **In-house multiplayer 2D VTT:** Campaigns, sessions, encounters, maps, tokens, dice, permissions, synchronized actions and GM tools, with appropriate testing for connection and persistence behavior.
4. **Optional 3D client:** Separately prove feasibility of a TaleSpire-like visual experience. Prefer testing client-rendered graphics rather than assuming a server GPU is required. Evaluate browser/device performance, art production, synchronization and cost before selecting an approach.

**The order is intentional.** Phase 1 must not require a finished VTT or a finished Neon Requiem rules engine.

## Scope and boundaries

- **Multi-game first:** The platform's account, authorization, content ownership, audit and game-system APIs should not assume a single ruleset.
- **Neon Requiem stays alive:** Its GDD and original visual direction remain active design assets. Rules work may resume against the new architecture when authorized.
- **Legacy Foundry prototype is preserved:** This repository currently contains a substantial D&D 5e/Foundry-derived source tree and notices. No deletion, uncontrolled rewrite, merge of pending Foundry PRs, release, or migration is implied by the pivot.
- **Plan a separate platform repository:** A new clean repository is the recommended implementation boundary so inherited upstream software and licensing assumptions do not accidentally become the core of a new platform. The owner must approve its name, visibility and creation. This repository can retain design records and the historical prototype until migration/cross-repo ownership is explicitly decided.
- **No licensing shortcut:** Respect the Foundry/upstream software, artwork, SRD, fonts and other third-party terms. Do not transplant bundled code or assets into the new platform without a provenance and rights review.
- **No production deployment assumed:** Server capacity is a point-in-time snapshot, not assigned infrastructure. Production isolation, recovery and deployment need separate authorization.

## Candidate architecture principles — not stack selections

- Prefer a **modular, testable web backend** with explicit APIs for identity, profiles, catalogs, characters, campaigns and sessions.
- Keep game rules **versioned, declarative where practical and testable without the UI**, with clear authority for canonical character and encounter state.
- Treat authentication, authorization, tenant/campaign boundaries, account recovery, content entitlements and auditability as core—not later add-ons.
- Plan for a **single authoritative game state** used by web character management and future 2D/3D VTT clients; choose real-time transport and renderers only after prototypes.
- Start with a **small, observable, reversible deployment**, not a distributed microservice fleet.
- Design accessibility, mobile usability, privacy, moderation and abuse defenses from the first website release.

## Immediate reading

- [Phase 0 and Phase 1 preparation / acceptance plan](PHASE-0-AND-1-PLAN.md)
- [Sanitized production-host capacity baseline](SERVER-RESOURCE-BASELINE-2026-12-05.md)
- [Owner decision register](DECISIONS.md)
- [Neon Requiem GDD index](../project/gdd/README.md)
- [Historic Foundry handoff index](../project/handoffs/README.md)

This document records **intent and preliminary design guidance**, not a commissioned build, guaranteed host capacity, production-security certification or decision to abandon existing production Foundry hosting services.
