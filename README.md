# Project Continuity System (PCS)

**PCS protocol:** 1.0.0  
**Common collaboration standard:** Personal Collaboration Protocol (PCP) 1.0.0 — APPROVED  
**Repository status:** Active continuity repository  
**Visibility:** Public — never store secrets or private user data

## Purpose

PCS provides reliable continuity across work sessions and ChatGPT conversations. Project Markdown files stored in Git are the canonical source of durable project state; chats, summaries, and assistant memory are supporting navigation aids only.

## Project boundaries and PCP coverage

The common [Personal Collaboration Protocol (PCP) 1.0.0](protocol/PERSONAL_COLLABORATION_PROTOCOL_1.0.0.md) applies to:

- **HLA** — Human Life Architecture
- **AMS** — AI Mastery System
- **FREE MAX** — FREE MAX System
- **All future projects** explicitly brought under this collaboration standard

PCS also retains **ECQS** continuity material. Project evidence, decisions, requirements, and artifacts must never be mixed across projects.

PCP is the shared execution and interaction standard. It does not replace project-specific governance, approved architecture, acceptance gates, or safety constraints.

## Repository structure

- `protocol/` — normative PCS protocol and common working procedures.
- `templates/` — reusable templates for continuity registers.
- `HLA/` — HLA handoff and roadmap records.
- `AMS/` — AMS continuity registers.
- `ECQS/` — ECQS continuity registers.
- `FREE_MAX/` — dedicated continuity register set not yet initialized; PCP already applies.

Project register coverage is not assumed to be complete merely because a project is listed. Use the project's actual records, mark gaps explicitly, and do not reconstruct unknown history as fact.

## Operating rule

At the start of a continuing task, recover the relevant project's current state and the specific registers/source artifacts needed. Verify referenced artifacts, versions, repository state, and approvals before relying on them.

For each material completed outcome, update only the affected PCS records. Include the outcome, changed artifacts and commit/PR references, verification results, decisions, unresolved issues, and next action where applicable. For requests with no durable project impact, do not create an artificial project update. Never claim a PCS update unless the write has been verified by read-back.

At material checkpoints, update the affected registers and changelog where one exists. Do not mark a decision approved, an artifact stable, or a stage complete without the required approval and evidence.

## Authority

PCS project files are the canonical continuity record. A handoff is a navigation aid, not an independent source of truth. PCP is the approved common working standard; project-specific decisions and controls remain authoritative within their scope.

## Working protocols

- [PCS Protocol 1.0.0](protocol/PROJECT_CONTINUITY_SYSTEM_1.0.0.md)
- [Personal Collaboration Protocol 1.0.0](protocol/PERSONAL_COLLABORATION_PROTOCOL_1.0.0.md)
- [ChatGPT ↔ GitHub Workflow 1.0.0](protocol/CHATGPT_GITHUB_WORKFLOW_1.0.0.md)

