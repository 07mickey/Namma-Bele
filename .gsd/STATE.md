---
updated: 2026-12-10
---

# Namma Bele Project State

## Current position

**Milestone:** Product foundation and rebuild preparation  
**Phase:** 0 — Repository baseline and specification review  
**Status:** planning / documentation branch created  
**Current plan:** Review the handbook and complete source-of-truth reconciliation before finalizing the product specification.

## Repository baseline

- **Repository:** `07mickey/Namma-Bele`
- **Base branch:** `main`
- **Base commit:** `336e511cd3806c36c37324f2fae8c4887ad65e2d`
- **Documentation branch:** `docs/namma-bele-foundation-handbook`
- **Authoritative runtime:** `soil-testing-portal/`
- **Primary stack observed in source:** Flask, Python sqlite3, SQLite, Jinja templates, CSS, vanilla JavaScript, pytest.
- **Working tree:** GitHub-based documentation writes were made on the documentation branch. Local working-tree status was not inspected.

## Last action

Created the initial project-specific handbook and draft GSD planning artifacts on the documentation branch.

### Handbook documents created

- `soil-testing-portal/docs/handbook/README.md`
- `PRODUCT_CHARTER.md`
- `ROLES_AND_WORKFLOWS.md`
- `DOMAIN_RULES_AND_DATA.md`
- `ARCHITECTURE_GUARDRAILS.md`
- `SECURITY_AND_PRIVACY.md`
- `UX_AND_DESIGN_QUALITY.md`
- `ENGINEERING_STANDARDS.md`
- `TESTING_AND_DEFINITION_OF_DONE.md`
- `LIMITATIONS_AND_DEFERRED_SCOPE.md`
- `AI_AGENT_PLAYBOOK.md`

### GSD planning artifacts created

- `.gsd/SPEC.md` — DRAFT; planning lock remains active.
- `.gsd/ROADMAP.md` — proposed phases, not approved for execution.
- `.gsd/STATE.md` — this project state snapshot.

## Important verified findings

- The runtime currently uses Python's `sqlite3` directly; the root README's SQLAlchemy ORM claim is inconsistent with the inspected app/db.py.
- The app uses Flask/Jinja/vanilla JavaScript rather than a separate active React/Next.js runtime.
- Six account roles exist in schema/auth logic: farmer, operator, field_worker, lab_staff, advisor and admin.
- Farmer self-service booking starts Pending; operator-assisted booking currently creates Approved and schedules a visit.
- The 13-stage sample timeline is a projection of multiple domain records; it is not one status column.
- Assay authorization, appointment completion, PDF upload and dispatch queue creation are distinct operations and need an end-to-end reconciliation.
- Demo mode defaults on outside production unless explicitly configured; production settings need deliberate verification.
- No live external SMS provider, IVR system, laboratory instrument/LIMS integration or carrier live-tracking integration was verified in the inspected code.
- The current implementation contains a development fallback secret key; production must supply a strong secret.
- Historical documentation contains conflicting test counts. No fresh application test run was performed during this documentation-only task.

## Active decisions and rules

| Item | Current position | Status |
|---|---|---|
| Active app location | `soil-testing-portal/` | Source verified |
| Runtime frontend | Flask/Jinja templates and static assets | Source verified |
| Existing backend | Preserve unless evidence requires change | Agreed guardrail |
| Old standalone prototype | Do not treat as the live application | Agreed guardrail |
| New build process | Docs/spec first, then plan and implementation | Agreed direction |
| Product spec | Must remain DRAFT until user review | Open |
| Report lifecycle | Resolve authorization vs PDF publication vs dispatch | Open |
| Kannada coverage | Full-flow audit required before claiming bilingual readiness | Open |
| ETA policy | No farmer-facing promise until operating rules are defined | Open |
| Production readiness | Requires deployment, backup and security review | Open |

## Next steps

1. Review the handbook and verify every important claim against the local checkout and current tests.
2. Reconcile the API contract, database design, operational workflow, security and test documents with current route code and schema.
3. Resolve the open product decisions in `.gsd/SPEC.md`.
4. Only after explicit review, change SPEC status to FINALIZED.
5. Then produce the first bounded implementation plan; do not begin a broad UI or backend rebuild in one task.

## Blockers

- [ ] The actual local working tree and uncommitted changes have not been inspected during this documentation-only GitHub operation.
- [ ] Full current test suite has not been run in this task.
- [ ] Report authorization, PDF publication and dispatch ordering requires end-to-end proof and product decision.
- [ ] Lab-assignment privacy needs a complete route-level audit.
- [ ] Scientific thresholds and user-facing recommendations require qualified review.
- [ ] Production host, persistence, backup and restore requirements are not established here.

## Session context

This work created documentation only on a new branch. No application source code, database schema, templates, styles, scripts, test files or user data were changed. The `main` branch was not modified by these operations.

The branch uses multiple sequential documentation commits. Before merging, review the complete diff and verify links and technical claims. Do not copy historical test totals into the current state. Do not start implementation until SPEC is finalized.
