# HLA P-07.5 — RT-02 Base-aware ARM64 APT simulation checkpoint

**Date:** 2026-12-22  
**Global stage:** Stage 3/16 — Data Model, In Progress  
**Track:** P-07.5 — Unified Evidence Closure & Physical Model Re-Audit

## Inputs

- RT-01 closed with the verified installed inventory for exact pinned ARM64 child digest `sha256:fef1bf0551bb3484ded65b80d46c43ac63aad610c92c162baccf0350554ece72`.
- Base dpkg status SHA-256: `fe4cce1f787a07f532c4eec2f1d22af33d52b8ed54495e48beb3c1875c3eb870`.
- Base APT `extended_states` SHA-256: `0b4e49a4a831504a83c4fb788151a7dde6d98b472211c3504d6e24e0d0200146`.
- Installed base state: 87 records (74 arm64, 13 all); 60 Auto-Installed=1; 27 not listed as auto; no holds.

## Simulation

- Workflow [#50901007187](https://github.com/shubinlabs/human-life-architecture/actions/runs/50901007187), SUCCESS.
- Target: `libpq5=17.12-0+deb13u1:arm64`.
- Signed Debian snapshot: `20261219T084158Z`, `trixie` + `trixie-security`, component `main`.
- Both pinned Debian archive key fingerprints and SHA-256 values verified; signed `apt-get update` succeeded.
- Resolver: `apt-get -s --no-install-recommends` with exact pinned base dpkg status and APT extended_states.
- Result: **10 newly installed, 0 upgraded, 0 removed, 0 not upgraded**.
- Exact incremental archive metadata total: **1,070,980 bytes** (1,045.88 KiB).
- Eight of the original empty-status 18-package closure were already present in the base; delta reduced by 6,669,820 bytes / 86.16%.
- Base status and extended_states hashes unchanged after simulation.
- No `.deb` payload downloaded; no package installed.

## Exact incremental package set

| Package | Version | Size (bytes) | SHA-256 |
|---|---|---:|---|
| `libcom-err2` | `1.47.2-3+b12` | 24,932 | `1acba7e14a17a3f4b8008454e1a75840a5cdff4259d3c1d369092d82089ea0d8` |
| `libgssapi-krb5-2` | `1.21.3-5+deb13u2` | 127,872 | `10eed2ae453ec56135bf23fbf8b2b19cc6536017a3fe7702814c2bc6e185bf8c` |
| `libk5crypto3` | `1.21.3-5+deb13u2` | 82,180 | `1982449c930a9b52de8f976cb53af9e8aafb4382e63d7f619659a1e408a2cc5c` |
| `libkeyutils1` | `1.6.3-6` | 9,716 | `5e680f317a6613161986417fb3ed63007c9228343f5ac2348551b103cc7fd7b4` |
| `libkrb5-3` | `1.21.3-5+deb13u2` | 309,152 | `613608b23bf38abc0ddbf167e6498e443e3cfb3d48e397f01a1af4d3497779f7` |
| `libkrb5support0` | `1.21.3-5+deb13u2` | 33,236 | `637bc4633e83c7d46c08aa00e1680440bd63a1329e5e552955dab59579ddf1d4` |
| `libldap2` | `2.6.10+dfsg-1` | 179,312 | `38fae6af20d41e4b0a8ea1b96d0b81a7a5551a61595bc866c9af870eadfdf1bd` |
| `libpq5` | `17.12-0+deb13u1` | 228,808 | `bd9032e803a1513fa85aea93e9b239cf4ecbebf9ec0f87b5ecd70448f9c1c3bb` |
| `libsasl2-2` | `2.1.28+dfsg1-9` | 55,628 | `6431628c62524c8397255c1c4a7c7ef63661b801f3be9a59ad41e7a2e46e6210` |
| `libsasl2-modules-db` | `2.1.28+dfsg1-9` | 20,144 | `ed6eb05f8ded71ab16a0369845805b373fc8a71c0e7d33f73fa2fb11e83a1977` |

## Artifacts and durable HLA evidence

- Artifact #17479054903; ZIP SHA-256: `b4543d745934d9ef5094dda6a2ce263cae301a289ba783f312a3b1d9eb8798f3`.
- Normalized JSON: `WS_C_RT02_BASE_AWARE_LIBPQ5_APT_SIMULATION_V1.json`; SHA-256 `6eb8be254dd72b1125a80be41769684054f3a5e1dc79323cccac70bc36320132`.
- HLA closure document §8 and runtime recipe RT-02 row updated; RT-01 evidence doc synchronized.

## Status and safety

- RT-01: **CLOSED — INSTALLED INVENTORY VERIFIED**.
- RT-02: **CLOSED — BASE-AWARE APT SIMULATION VERIFIED**.
- RT-04: CLOSED — owner accepted metadata-only evidence.
- Runtime recipe remains NOT BUILD-READY until remaining WS-C gates close.
- R-10 OPEN; R-16 PARTIAL; R-17 OPEN; P07-G04 OPEN; P07-G10 NOT PASSED.
- Revision-007 FROZEN / UNCHANGED.
- No package archives downloaded or installed; no image build, provisioning, container/engine startup, PostgreSQL/OpenSearch startup, endpoint test, candidate load or benchmark.

## Next step

Prepare the next WS-C readiness/evidence review for the remaining runtime recipe and hardening gates. Any package download/installation or derived image build still requires separate explicit authorization.
