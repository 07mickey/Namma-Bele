# Namma Bele — Project Handbook

**Purpose:** The canonical product and engineering guide for work inside `soil-testing-portal/`.
**Status:** Initial handbook; review against the running application before treating every product decision as finalized.
**Evidence snapshot:** Repository `main` at commit `336e511cd3806c36c37324f2fae8c4887ad65e2d`. This documentation branch is based on that snapshot.

## Why this handbook exists

Namma Bele has accumulated implementation notes, phase reports, architecture specifications, audits and prototype material from different points in its development. Some documents describe the early appointment-and-report portal; later documents describe the expanded agricultural operations platform. Historical test totals and some role/workflow descriptions also differ.

This handbook gives future contributors one place to understand the product, its operating model, engineering boundaries and expected quality. It does not pretend that every feature is production-ready. It separates current implementation, intended product behavior, deferred capabilities and unresolved decisions.

## Read in this order

1. [Product charter](PRODUCT_CHARTER.md) — what the product is, whom it serves and what is in scope.
2. [Roles and end-to-end workflows](ROLES_AND_WORKFLOWS.md) — who does what from onboarding through report delivery.
3. [Domain rules and data concepts](DOMAIN_RULES_AND_DATA.md) — entities, lifecycles, invariants and business rules.
4. [Architecture guardrails](ARCHITECTURE_GUARDRAILS.md) — actual stack, project boundaries and safe change rules.
5. [Security and privacy](SECURITY_AND_PRIVACY.md) — identity, permissions, farmer data, sessions, files and operational security.
6. [UX and design quality](UX_AND_DESIGN_QUALITY.md) — product experience, design direction, accessibility and responsive behavior.
7. [Engineering standards](ENGINEERING_STANDARDS.md) — implementation expectations and rules for AI coding agents.
8. [Testing and definition of done](TESTING_AND_DEFINITION_OF_DONE.md) — required proof before work can be called complete.
9. [Limitations and deferred scope](LIMITATIONS_AND_DEFERRED_SCOPE.md) — what the platform does not currently provide and what must not be claimed.
10. [AI agent playbook](AI_AGENT_PLAYBOOK.md) — how to work from this context with fewer, more useful prompts.

## Evidence labels

Use these labels in plans, code reviews and reports:

- **IMPLEMENTED — SOURCE VERIFIED:** The relevant behavior is visible in the current checked-in implementation. This does not automatically mean it has been tested in the current environment.
- **TEST VERIFIED:** The relevant automated or manual test was actually executed and its output was inspected.
- **DOCUMENTED — VERIFY:** A legacy document describes the behavior, but the current source or runtime has not yet confirmed it.
- **PLANNED:** Agreed product behavior that is not yet implemented.
- **DEFERRED:** Explicitly outside the active implementation scope.
- **OPEN DECISION:** A product, domain, scientific, security or deployment decision that must be resolved before implementation.

Never convert DOCUMENTED, PLANNED or DEFERRED into IMPLEMENTED language.

## Source-of-truth policy

Different sources answer different questions:

1. **Current code, database schema and automated tests** establish what the application actually does today.
2. **This handbook and a finalized product specification** establish the agreed product intent and rules.
3. **Existing detailed technical documents** provide additional contracts and implementation notes, but must be reconciled with the code.
4. **Historical phase reports, screenshots and contributor prototypes** are evidence of past work, not proof of current behavior.

If the implementation conflicts with this handbook, do not silently choose one. Record the mismatch, identify its user or security impact, and resolve it in a plan before changing code. If a handbook rule is outdated, update the handbook in the same change that revises the product contract.

Repository-wide agent methodology remains governed by the root [PROJECT_RULES.md](../../../PROJECT_RULES.md) and [GSD-STYLE.md](../../../GSD-STYLE.md). This handbook adds Namma Bele-specific product and engineering context; it does not replace those files.

## Existing documentation map

The following files remain useful references, but they are not all equally current:

| Existing file | How to use it |
|---|---|
| PROJECT_OVERVIEW.md | Early product background; role and workflow coverage is narrower than the expanded application. |
| REQUIREMENTS.md | Early SRS; its three-role matrix and simple appointment lifecycle are incomplete for the current multi-role system. |
| SYSTEM_ARCHITECTURE.md | Useful architecture introduction, but phase tables and test totals are historical. |
| OPERATIONAL_WORKFLOW_DESIGN.md | Detailed expanded operations proposal; verify every process against current route handlers and tests. |
| API_CONTRACT.md | Endpoint reference; verify route paths, methods, decorators and response fields against registered routes. |
| DATABASE_DESIGN.md | Data dictionary; verify table and column details against app/schema.sql and migrations/helpers. |
| SECURITY.md | Security design and implementation notes; verify status of every control against current code and tests. |
| TESTING.md | Test strategy and historical test matrix; current results must be rerun, never copied forward. |
| VISUAL_QUALITY_AND_UX_AUDIT.md | Historical UI audit; use as a list of issues to recheck, not as proof that issues remain or are fixed. |
| NAMMA_BELE_DESIGN_SYSTEM_AND_REFINEMENT_REPORT.md | Brand palette and visual direction; check actual CSS tokens and rendered screens before claiming consistency. |
| VOICE_ASSISTANT_DESIGN.md | Future voice-service specification; explicitly deferred, not an active implementation requirement. |
| AGRICULTURAL_PLATFORM_UPGRADE_REPORT.md and FINAL_REVIEW_READINESS.md | Historical completion reports. Their dates and counts are not current verification. |

## Canonical application boundary

The authoritative operational Flask application is in `soil-testing-portal/`. Its server-rendered web interface is in `soil-testing-portal/app/templates/` with assets in `soil-testing-portal/app/static/`.

The root README also describes `manya/` and `sidhan/` as contributor design/prototype or documentation areas. Do not assume either folder is the active runtime frontend. Integrate or reuse material from them only after tracing its current relationship to the authoritative application.

## Working rule

Build the smallest coherent change that improves a real farmer or staff workflow. Preserve verified behavior, protect farmer data, test the change, and update the relevant handbook or technical contract. Do not rewrite working systems merely to make the code look new.
