# HLA P-07.5 — RT-01 Read-only ARM64 package inventory checkpoint

**Date:** 2026-12-22  
**Global stage:** Stage 3/16 — Data Model, In Progress  
**Track:** P-07.5 — Unified Evidence Closure & Physical Model Re-Audit

## Owner authorization

The owner authorized download of the necessary OCI layers and read-only inspection of the package database for the exact pinned ARM64 child digest:

`sha256:fef1bf0551bb3484ded65b80d46c43ac63aad610c92c162baccf0350554ece72`

The authorization excluded image execution, package installation, provisioning and build activity.

## Completed work

- GitHub Actions workflow [#50899714792](https://github.com/shubinlabs/human-life-architecture/actions/runs/50899714792) completed SUCCESS.
- Verified OCI index digest `sha256:608ead88b4be5e5f73e861b3fc7cc07076c9565a907051140a252e4d7be36534` and exact ARM64 child digest above.
- Verified config platform `linux/arm64`; downloaded four OCI layers and verified each blob digest and size.
- Reconstructed only selected dpkg/APT database paths; no image command/entrypoint was executed and no container/VM was started.
- Artifact #17481295994; ZIP SHA-256 `ab75a4a30cf55fa9c3356256fe7c64b1b4b9b022e503d82051d9d7221905c985`.
- Dpkg status: 87 installed records; 74 arm64 and 13 all. `status` and `status-old` byte-identical, SHA-256 `fe4cce1f787a07f532c4eec2f1d22af33d52b8ed54495e48beb3c1875c3eb870`.
- APT `extended_states` present, SHA-256 `0b4e49a4a831504a83c4fb788151a7dde6d98b472211c3504d6e24e0d0200146`: 60 auto-marked; 27 not listed as auto; no hold selections.
- Durable package inventory: HLA `docs/data-model/p07-workstreams/evidence/WS_C_RT01_PINNED_ARM64_DPKG_INVENTORY_V1.json`, SHA-256 `c9a46a7339f0324e2a1108242ef0fce832925fa4b8fd68f675ec17e0dae54d8f`.

## SBOM reconciliation

- SPDX contains 169 package records, 148 Debian PURL rows and 122 unique Debian PURLs.
- The 122 unique PURLs are 87 architecture-qualified binary-package PURLs and 35 architecture-unqualified source-package PURLs.
- All 87 installed dpkg package/version/architecture tuples match the 87 qualified binary PURLs exactly.
- All 35 unqualified source PURLs map through Debian Snapshot source-to-binary metadata to at least one exact-version installed binary package.
- Correction: the prior “35 missing architecture qualifiers” were source-package references, not missing architecture values for installed binary packages.

## Status

- RT-01: **CLOSED — INSTALLED INVENTORY VERIFIED**.
- RT-02: OPEN; next workstream is base-aware APT simulation against the verified 87-package baseline. No package archive download or installation was performed or included in the read-only inspection authorization.
- RT-04: CLOSED — owner accepted metadata-only evidence.
- Runtime recipe: NOT BUILD-READY until remaining WS-C gates close.
- R-10 OPEN; R-16 PARTIAL; R-17 OPEN; P07-G04 OPEN; P07-G10 NOT PASSED.
- Revision-007: FROZEN / UNCHANGED.

## Files and PRs

- HLA inspection branch: `audit/p07-rt01-readonly-dpkg-inspection`.
- HLA PR #75: stacked Draft PR against crosswalk branch; no merge.
- HLA PR #74 remains Draft / Open / Unmerged.
- PCS PR #8 carries the prior RT-04 and RT-01 metadata checkpoint; this file is the new read-only inspection addendum.
- No PR merged; no main branch changes.

## Safety checks

No image command/entrypoint executed; no container or VM started; no package manager invoked; no package installed, removed or upgraded; no image build or provisioning; no PostgreSQL/OpenSearch startup; no endpoint test, candidate load or benchmark.


## Subsequent checkpoint — RT-02 completed (2026-12-22)

This RT-01 document records the state immediately after inventory inspection, when RT-02 was still open. That historical statement is superseded by the later RT-02 checkpoint in P07-RT02-BASE-AWARE-APT-SIMULATION-2026-12-22.md: RT-02 is now CLOSED — BASE-AWARE APT SIMULATION VERIFIED (10 new packages; zero upgrades/removals/not-upgraded). RT-01 and RT-04 remain CLOSED. The runtime recipe remains NOT BUILD-READY pending remaining WS-C gates. See the latest dated section in HLA/CHAT_HANDOFF.md for the current combined status.
