# Production Host — Sanitized Capacity Baseline

**Source:** Owner-provided read-only Codex server handoff, observed **December 5, 2026 at 08:31 CST / 14:31 UTC**. These are **snapshot values, not reserved capacity, continuous telemetry, deployment permission, or a security audit**.

**Security:** The original operational handoff is deliberately **not committed here**. This public repository must not contain host addresses, SSH identities/keys/fingerprints, local key paths, internal/public listener maps, mail routes, recovery details or credentials.

## Reported inventory

| Resource | Point-in-time observation |
| --- | --- |
| Production host | Contabo VPS, Ubuntu 26.04.1 LTS, x86-64 |
| CPU | 12 AMD EPYC virtual CPUs; 1/5/15-minute load averages **0.04 / 0.33 / 0.30** |
| RAM | **46.04 GiB** total; **2.63 GiB** used; **43.41 GiB** available including reclaimable cache |
| Swap | **8.00 GiB** configured; none used |
| Root filesystem | **389.70 GiB** total; **154.49 GiB** used; **215.34 GiB** available to unprivileged processes |
| Existing Foundry loop-backed filesystem | **136.45 GiB** filesystem; **23.15 GiB** used; **113.28 GiB** free **inside that filesystem** |

All sizes above are binary **GiB**, not decimal GB. The Foundry filesystem is loop-backed: **do not add its reported free space to the root filesystem's capacity**. Its real physical backing and reserve behavior require independent verification. Existing per-instance quotas and allocations remain protected.

The host already supports active production web, DNS, mail, database, game hosting, security and backup services, plus staging components. Their apparent presence is not an end-to-end health guarantee. **Do not stop, restart, reconfigure, repurpose or expose existing services** for this initiative.

## Preliminary inference — not an approved budget

The snapshot is encouraging for a limited account/website proof of concept. It cannot yet justify a named CPU/RAM/storage allocation, maximum user count, real-time session capacity, or 3D hosting commitment. Spare RAM at one instant is not spare RAM during peaks; storage must preserve operating-system, application, backup and recovery headroom. No GPU capability, network throughput, I/O load or sustained CPU peaks were established.

**A future 3D VTT could render on users' devices**, which does not necessarily imply a server GPU. This is a possible architecture to benchmark, not a verified capability.

## Recheck before allocating resources

1. Collect representative baseline and peak **CPU, RAM, swap, disk, I/O, network and connection** use across production workloads, including backups and game sessions.
2. Verify real physical disk backing, storage growth, database/log volume, backup retention, restoration needs and safe reserve margins. Treat existing game-instance storage as unavailable for the new project.
3. Identify resource ceilings and production service priorities. Propose **explicit, conservative limits** for development/staging workloads and a rollback path; have the owner approve them.
4. Verify live service bindings, firewall policy, TLS/DNS routing, application users and database grants **privately and read-only** before selecting deployment endpoints. Do not publish these inventory details.
5. Develop/test locally or in isolated staging; deploy only with an authorized project identity, restricted filesystem permissions, isolated database privileges, bound-to-loopback backend and reviewed reverse-proxy configuration where applicable.
6. Define metrics, alerting, backup/restore tests, rollback conditions, and before/after production-health checks.

**Change-control rule:** This planning PR authorizes **no server access, user/account creation, DNS/TLS/firewall/Nginx change, database change, deployment or secret handling**. The owner decides when and where to authorize implementation.

The source handoff also states that pre-existing backup, restore and version-control enhancement candidates should not be treated as completed capabilities. No dependency on an unverified restore or failover process is permitted.
