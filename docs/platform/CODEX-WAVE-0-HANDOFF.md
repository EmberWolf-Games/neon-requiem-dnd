# Codex Handoff — EmberWolf Platform Wave 0 (Discovery + Readiness)

**Issued:** December 5, 2026  
**Status:** READY FOR OWNER REVIEW; no operational work authorized by this document.  
**Product:** EmberWolf Games multi-game tabletop platform; Neon Requiem is the first planned game.  
**Governing docs:** [charter](README.md), [candidate architecture](ARCHITECTURE-CANDIDATES.md), [preparation plan](PHASE-0-AND-1-PLAN.md), [decision register](DECISIONS.md), [sanitized host baseline](SERVER-RESOURCE-BASELINE-2026-12-05.md).

## Mission

Prepare an evidence-based Phase 1 website/accounts foundation that **does not disrupt any production host service** and avoids transporting the Foundry derivative into a new platform.

## Authorized scope for a planning assignment

1. **Review the documents above** and list contradictions, missing owner decisions and unnecessary dependencies.
2. **Compare two practical architecture options:** modular React/Vite + Fastify versus a supported full-stack React framework. Cover SSR/SEO, security, maintainability, deployment complexity, accessibility and eventual real-time VTT fit. Propose a TypeScript/Node LTS version policy without assuming inherited Foundry versions.
3. **Compare authentication approaches:** a well-maintained self-hosted auth library (e.g. Better Auth) versus a standards-based OIDC service. Audit account/session/recovery/MFA/rate-limit/verification support, MariaDB integration concerns, privacy and operational risk. Do not implement custom password/session cryptography.
4. **Evaluate data isolation choices:** a dedicated account/database in the existing RDBMS versus a separately isolated DB runtime. No production DB/user creation. Propose explicit migration, access-control, backup and restore policies.
5. **Inventory cross-project integration possibilities at the design level:** shared schemas, map/export formats and original content may be candidates, but assume no code, assets or credentials may be moved from existing projects without provenance/rights review and owner consent.
6. **Design a Phase 1 backlog:** public landing site, registration, email verification, sign-in/out, recovery, profile, privacy, admin MFA, server-side authorization, audit, accessibility, security tests and rollback.
7. **Define a non-production resource-observation method and tentative limit-setting procedure:** record representative peaks, backup-window behavior, root/loop-backed disk backing, growth, network and active-service health. Numbers in the snapshot are not reservations.
8. **Return an explicit decision packet:** recommended repo name/visibility, tech/auth/database choice, security requirements, preliminary test plan, dependencies, alternatives, risk log and approvals needed.

## Hard stop / preservation requirements

- Do **not** modify or connect to the production server under this planning assignment; do not scan public listeners or probe services without separate owner approval.
- Do **not** create accounts, SSH keys, SSH sessions, databases, DNS records, TLS certificates, mail routes, firewall rules, systemd services, nginx configs, containers or public listeners.
- Do **not** start, stop, reboot, update, deploy or migrate any production or existing Foundry service.
- Do **not** create a new GitHub repository, merge/close legacy PR #13/#15, edit `main`, publish packages/releases or copy upstream source into a new project until separately approved.
- Do **not** commit/upload operational handoffs, server addresses, credentials, host fingerprints, keys, private inventory or internal port maps.
- Do **not** treat the date-stamped capacity measurements as a guarantee of spare capacity. Respect backup windows and existing Foundry storage/quotas.
- Report source provenance, test evidence and **uncertainties**; distinguish **recommended**, **owner-approved**, **implemented**, and **verified**.

## Deliverables

- `architecture-decision-proposal.md`: two-option comparison with an explicit recommendation.
- `identity-and-data-security-plan.md`: threat model, auth evaluation, ownership, retention, access tests, incident and recovery handling.
- `phase-1-mvp-backlog.md`: prioritized user stories with acceptance and out-of-scope criteria.
- `resource-validation-plan.md`: read-only observation requests, required measurements, proposed safe envelope methodology and deployment guardrails.
- `owner-decision-packet.md`: unresolved PLATFORM-001 through PLATFORM-010 choices, decision owner, alternatives and next review gate.

Reports may be drafted in a **new planning branch** only if separately assigned, never in `main`. This task is complete once the decision packet is delivered; **do not proceed automatically from research to implementation**.

## Proposed follow-on implementation sprint (not yet authorized)

After approval of the repository, framework, security model, staging budget and rollout process: scaffold empty monorepo; implement lint/typecheck/unit tests/CI; add static page and non-sensitive mocked login UI; integrate real authentication only against a dedicated disposable database and verified recovery-email testing path; conduct auth/authorization tests; request a fresh deployment review before any public exposure.
