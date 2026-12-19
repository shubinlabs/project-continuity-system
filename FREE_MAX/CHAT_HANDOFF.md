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
- Closed the capability-filtering boundary review: the existing CLI Task Router routes people to official tools, while API provider selection is a separate layer. ProviderRegistry.find(capability=...) must filter candidates before FallbackEngine receives them.
- Added two integration-style tests proving incompatible providers are never dispatched, compatible providers retain fallback order, and an empty compatible set causes zero provider calls.
- Documented the routing boundary and explicitly deferred a production API Task Router/Provider Selector until an API execution entry point exists.

### Files
- `freemax/providers/quota.py` — unique reservation IDs; backward-compatible boolean `acquire()`; reservation-specific usage reconciliation.
- `freemax/providers/fallback.py` — reserve/reconcile each provider attempt by ID; preserve narrow RuntimeError fallback behavior.
- `tests/test_fallback_engine.py` — expanded fallback edge cases, including failed-call token reservation.
- `tests/test_quota_manager.py` — out-of-order and isolated reservation reconciliation tests.
- `docs/06_PROVIDER_ARCHITECTURE.md` — updated quota/fallback semantics and documented the separation between human task recommendations and API provider selection.
- `docs/07_COLLABORATION_PROTOCOL.md` — collaboration protocol previously added and read back.

### Commits
- Latest FREE MAX branch head: `374ec24b07376b0c35da009fed2ed72c67a7c14c`.
- Latest changes in this checkpoint: `13b8eba` (reservation IDs), `5891008` (fallback integration), `2ae7b69` (fallback tests), `89ca18d` (quota tests), `9439017` (architecture documentation), `1572697` (failed-call test), `16c774a` (failed-call documentation).
- Branch: `feature/provider-architecture`, 55 commits ahead of `main`, 0 behind.
- `main` remains at `b1587172fd23ed1d96202d2a4ceb6d73640356ee`.

### Checks
- Previously verified GitHub Actions runs [50537668135](https://github.com/shubinlabs/free-max-system/actions/runs/50537668135) and [50537670736](https://github.com/shubinlabs/free-max-system/actions/runs/50537670736) passed 4/4 jobs on the earlier head.
- New capability-boundary commits `d48c61b` and `374ec24` were read back from GitHub.
- Push run [50538439442](https://github.com/shubinlabs/free-max-system/actions/runs/50538439442): Python 3.12 PASS, Python 3.14 PASS.
- Pull-request run [50538444966](https://github.com/shubinlabs/free-max-system/actions/runs/50538444966): Python 3.12 PASS, Python 3.14 PASS.
- Current head CI: 4/4 jobs PASS. Full unit-test suite step completed successfully in all jobs.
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
- The current MVP has no production API Provider Selector; this is intentionally deferred until an API execution entry point exists.
- Token estimation remains approximate.
- Quota state is not persistent across process restarts and is not shared across processes.
- Full eight-register PCS set for FREE MAX has not yet been initialized.

### Next step
- Capability-filtering boundary is verified and current-head CI passes 4/4. Provider Architecture technical review is complete for the current MVP scope.
- Next development track: Local Web Edition, preserving the approved hybrid/free-only architecture and local-first development order. PR #1 remains Draft/Open/Unmerged pending owner approval.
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
