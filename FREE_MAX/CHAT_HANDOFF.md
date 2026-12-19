# FREE MAX — Chat Handoff

**Continuity status:** Active handoff; current Provider Architecture checkpoint verified against GitHub on 2026-12-20.  
**Common collaboration standard:** PCP 1.0.0 — APPROVED.  
**Canonical source repository:** https://github.com/shubinlabs/free-max-system

## Verified checkpoint — 2026-12-20

### Done
- Continued technical review of the quota-aware Fallback Engine.
- Fixed a concurrency defect: token-usage reconciliation previously updated the latest provider event, which could belong to a different concurrent request. Quota reservations now have unique IDs and reconcile only their own event.
- Expanded edge-case tests for local providers without cloud consent, empty registries, unknown/unavailable providers, missing usage metadata, failed-call accounting, sanitized provider errors, propagation of programming errors, HTTP 429 cooldown behavior, and out-of-order reservation reconciliation.
- Documented conservative token accounting: if a provider call fails before actual usage is known, its token estimate remains charged rather than assuming zero usage.
- Updated PR #1 description and this continuity handoff.

### Files
- `freemax/providers/quota.py` — unique reservation IDs; backward-compatible boolean `acquire()`; reservation-specific usage reconciliation.
- `freemax/providers/fallback.py` — reserve/reconcile each provider attempt by ID; preserve narrow RuntimeError fallback behavior.
- `tests/test_fallback_engine.py` — expanded fallback edge cases, including failed-call token reservation.
- `tests/test_quota_manager.py` — out-of-order and isolated reservation reconciliation tests.
- `docs/06_PROVIDER_ARCHITECTURE.md` — updated quota and fallback semantics.
- `docs/07_COLLABORATION_PROTOCOL.md` — collaboration protocol previously added and read back.

### Commits
- Latest FREE MAX branch head: `16c774a4cc34301e3c3e9c3e1e91738da76094a7`.
- Latest changes in this checkpoint: `13b8eba` (reservation IDs), `5891008` (fallback integration), `2ae7b69` (fallback tests), `89ca18d` (quota tests), `9439017` (architecture documentation), `1572697` (failed-call test), `16c774a` (failed-call documentation).
- Branch: `feature/provider-architecture`, 53 commits ahead of `main`, 0 behind.
- `main` remains at `b1587172fd23ed1d96202d2a4ceb6d73640356ee`.

### Checks
- GitHub Actions push run: [50537668135](https://github.com/shubinlabs/free-max-system/actions/runs/50537668135) — Python 3.12 PASS, Python 3.14 PASS.
- GitHub Actions pull-request run: [50537670736](https://github.com/shubinlabs/free-max-system/actions/runs/50537670736) — Python 3.12 PASS, Python 3.14 PASS.
- Total latest CI evidence: 4/4 jobs PASS on the current head commit.
- These are mocked/unit tests; no cloud API calls or provider quota were used.
- No new Groq live test was run.

### Decisions and confirmed behavior
- Cloud providers still require explicit per-request consent: `metadata={"allow_cloud": True}`.
- Local providers that do not declare `requires_cloud_consent = True` remain usable without cloud consent.
- Only provider `RuntimeError` failures trigger fallback. Programming errors such as `ValueError` propagate instead of being silently retried.
- Failed provider attempts consume a local request slot; when actual token usage is unknown, the reserved estimate remains charged.
- HTTP 429 applies a local cooldown; cooldown state is process-local.
- Quota accounting is in-memory and process-local, not a live provider-account quota reading.
- No paid services, live API calls, local model installation, merge, or deployment were authorized.

### Open issues
- Fallback provider capability matching is not part of the current `FallbackEngine` request contract; the Task Router must select only providers that support the requested capability.
- Token estimation remains approximate.
- Quota state is not persistent across process restarts and is not shared across processes.
- Full eight-register PCS set for FREE MAX has not yet been initialized.

### Next step
- Finish the remaining Fallback Engine review, particularly the boundary between capability filtering in Task Router and ordered provider fallback.
- Then begin Local Web Edition, preserving the approved hybrid/free-only architecture and local-first development order.
- Public Edition follows after the local version is validated.

## Common working standard

The owner approved Personal Collaboration Protocol (PCP) 1.0.0 on 2026-12-20 for HLA, AMS, FREE MAX and all future projects.

Canonical standard: [Personal Collaboration Protocol 1.0.0](../protocol/PERSONAL_COLLABORATION_PROTOCOL_1.0.0.md).

PCP applies to FREE MAX task execution, context recovery, autonomy and approval boundaries, evidence discipline, implementation, verification, reporting and MVP-first scope control. It does not override FREE MAX-specific decisions or release/security constraints.

## Recovered project decisions

- Product direction: a hybrid model combining free cloud APIs, local models and official AI websites; no mandatory paid API dependency.
- Delivery formats: local web application on the user's Mac and a public static edition hosted through GitHub Pages.
- Development order: implement and validate the local version first, then publish a compatible static version.
- Canonical repository: `shubinlabs/free-max-system`.
- MVP-first: implement the smallest useful working system, then add capabilities based on demonstrated need.

These decisions remain subordinate to current source artifacts and explicit owner approvals. Do not infer the current branch, commit, CI state, or deployment state without live verification.

## Next-session recovery

1. Inspect the live FREE MAX repository, current branch/head, PR #1 and CI.
2. Reconcile this handoff against the current source repository before continuing.
3. Continue with the specific next step above; do not recreate completed work.
4. Initialize remaining PCS registers only when their contents can be grounded in verified project evidence.
5. Report discrepancies rather than silently rewriting project history.
