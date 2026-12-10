---
milestone: Namma Bele Product Foundation and Rebuild
version: 1.0.0-draft
updated: 2026-12-10
---

# Namma Bele Roadmap — Draft

> **Current phase:** 0 — Baseline reconciliation and specification review
> **Status:** planning
> **Planning lock:** All phases below are proposals. No implementation work begins until `.gsd/SPEC.md` is reviewed and marked FINALIZED.

## Must-haves from the draft SPEC

- [ ] Preserve existing user data, backend behavior and API contracts unless a change is explicitly planned.
- [ ] Establish one reliable source of truth for product workflows and permissions.
- [ ] Resolve report authorization, PDF availability and dispatch ordering.
- [ ] Verify security and ownership boundaries for every role.
- [ ] Build a coherent, accessible, mobile-first product experience.
- [ ] Prove functionality through automated and browser tests.

## Phases

### Phase 0: Repository baseline and source-of-truth reconciliation
**Status:** 🔄 Documentation foundation created; reconciliation not yet complete  
**Objective:** Establish an accurate snapshot of current code, tests, routes, schema, templates, static assets and product rules.

**Candidate plans:**
- [ ] P0.1 Verify current branch, working tree, entry points and runtime setup.
- [ ] P0.2 Map all registered routes, roles, decorators, request/response shapes and side effects.
- [ ] P0.3 Reconcile app/schema.sql, db.py migration helpers and DATABASE_DESIGN.md.
- [ ] P0.4 Re-run the current test suite safely against isolated databases and record exact results.
- [ ] P0.5 Compare every active template and static asset with actual route usage.
- [ ] P0.6 Resolve the root README stack mismatch and historical documentation drift.
- [ ] P0.7 Review open decisions and finalize SPEC only after explicit approval.

**Exit criteria:** Verified baseline report, reconciled product specification and no unresolved critical contradictions hidden from the user.

### Phase 1: Product contract, design system and navigation foundation
**Status:** ⬜ Not started  
**Depends on:** Phase 0  
**Objective:** Define the complete information architecture, shared layout, design tokens, component behavior and role-specific navigation before large-scale page changes.

**Candidate plans:**
- [ ] P1.1 Audit current user journeys and page-level UX.
- [ ] P1.2 Establish one approved design-token and typography system.
- [ ] P1.3 Define shared layout/navigation patterns for public, farmer and staff experiences.
- [ ] P1.4 Define mobile-first page patterns, status vocabulary and accessibility baseline.
- [ ] P1.5 Produce browser-verifiable design implementation plan.

**Exit criteria:** Approved UI architecture, component patterns and design acceptance criteria.

### Phase 2: Public experience, authentication and farmer core journey
**Status:** ⬜ Not started  
**Depends on:** Phase 1  
**Objective:** Deliver the public information experience, registration/login, account claim and the main farmer task journey without breaking existing backend contracts.

**Candidate plans:**
- [ ] P2.1 Public home, soil education and contact experience.
- [ ] P2.2 Authentication, registration and assisted-account claim interfaces.
- [ ] P2.3 Farmer dashboard and appointment request/history.
- [ ] P2.4 Farmer tracking and report availability/download.
- [ ] P2.5 Farmer profile, farm/plot, crop and address journeys as approved.
- [ ] P2.6 End-to-end farmer browser tests at mobile and desktop widths.

**Exit criteria:** Farmer can complete supported core tasks end to end with accurate status and private data access.

### Phase 3: Staff and operational workflows
**Status:** ⬜ Not started  
**Depends on:** Phase 2  
**Objective:** Deliver coherent role-specific operational workspaces integrated with existing operations APIs.

**Candidate plans:**
- [ ] P3.1 Operator assisted onboarding, search and appointment handling.
- [ ] P3.2 Admin review, appointment transitions and assignment.
- [ ] P3.3 Field-worker assigned visit and sample collection experience.
- [ ] P3.4 Laboratory intake, measurement entry, review and authorization.
- [ ] P3.5 Advisor consultation workspace.
- [ ] P3.6 Role, ownership, laboratory scope and segregation-of-duties tests.

**Exit criteria:** Every staff workflow is usable, role-safe, traceable and proven against real backend state.

### Phase 4: Report publication, dispatch and agricultural service integration
**Status:** ⬜ Not started  
**Depends on:** Phase 3  
**Objective:** Reconcile the full report lifecycle and present additional farm/advisory services coherently.

**Candidate plans:**
- [ ] P4.1 Resolve assay authorization vs PDF report publication sequence.
- [ ] P4.2 Admin report upload and farmer download lifecycle.
- [ ] P4.3 Physical print/dispatch/delivery workflow and manual-vs-live status language.
- [ ] P4.4 Farmer plot, crop, harvest and sales records.
- [ ] P4.5 Advisory threads and report-context presentation.
- [ ] P4.6 Cross-system transactional and failure-recovery tests.

**Exit criteria:** No misleading report availability; records remain consistent through digital and physical report workflows.

### Phase 5: Quality hardening and release readiness
**Status:** ⬜ Not started  
**Depends on:** Phases 2–4  
**Objective:** Verify security, accessibility, performance under expected use, deployment configuration and operational recovery.

**Candidate plans:**
- [ ] P5.1 Full automated regression and adversarial security review.
- [ ] P5.2 Accessibility and keyboard audit.
- [ ] P5.3 Responsive browser verification and visual QA.
- [ ] P5.4 Production configuration, secrets, demo isolation and HTTPS checks.
- [ ] P5.5 Backup/restore and private report storage recovery test.
- [ ] P5.6 Final documentation, demo guide and evidence-backed release report.

**Exit criteria:** Release checklist is satisfied, outstanding risks are disclosed, and no production-readiness claim exceeds tested evidence.

## Deferred work (separate approval required)

- Voice / IVR / speech features.
- Live SMS or WhatsApp delivery.
- Direct laboratory instrument or LIMS connection.
- Live postal/courier tracking.
- Autonomous AI agronomic diagnosis or fertilizer prescriptions.
- Payment and marketplace modules.
- Live worker-location tracking.
- Infrastructure changes such as Redis, Kafka, a new database or multi-instance scaling.

## Progress summary

| Phase | Status | Completed plans |
|---|---|---:|
| 0 — Baseline and specification | 🔄 In progress | Documentation foundation created; source reconciliation pending |
| 1 — Product and design foundation | ⬜ Not started | 0 |
| 2 — Farmer core experience | ⬜ Not started | 0 |
| 3 — Staff operations | ⬜ Not started | 0 |
| 4 — Report and farm services | ⬜ Not started | 0 |
| 5 — Quality and release | ⬜ Not started | 0 |

## Roadmap rules

- Keep phases deliverable-based, not vague time estimates.
- Each implementation task must have clear acceptance criteria and a verification command or browser check.
- Do not parallelize tasks that modify shared files or depend on unmerged schema changes.
- Update this roadmap only when evidence shows a task is complete.
- Do not mark a phase complete because the relevant documentation or UI mockup exists.
- The roadmap is not permission to begin implementation while SPEC remains DRAFT.
