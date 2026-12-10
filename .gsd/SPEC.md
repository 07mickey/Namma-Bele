# SPEC.md — Namma Bele Product and Engineering Foundation

> **Status:** DRAFT
>
> **Planning lock:** Do not implement product or code changes until this specification has been reviewed and explicitly changed to FINALIZED in accordance with the root PROJECT_RULES.md.
>
> **Document purpose:** Establish the product and engineering contract before any rebuild or major implementation work.
> **Baseline:** Repository main at `336e511cd3806c36c37324f2fae8c4887ad65e2d`; handbook branch `docs/namma-bele-foundation-handbook`.

## Vision

Namma Bele (ನಮ್ಮ ಬೆಳೆ) is a farmer-first soil-testing and agricultural service platform that coordinates farmers, service operators, field workers, soil-testing laboratories, agricultural advisors and administrators. It should make soil-testing services easier to request, easier to follow and easier to understand, while preserving accountable human operations, trustworthy data, privacy and traceability.

The authoritative application currently lives in `soil-testing-portal/` and uses Flask, SQLite, server-rendered Jinja templates, CSS and vanilla JavaScript. The objective is to improve the complete product without discarding working foundations or misrepresenting prototypes and planned integrations as operational features.

## Goals

1. **Reliable farmer service journey** — support farmer onboarding, soil-testing requests, understandable progress tracking and secure access to available reports.
2. **Coordinated staff operations** — support legitimate assisted onboarding, review, field assignment, sample collection, laboratory processing, report handling and advisory tasks according to role.
3. **Trusted domain data** — preserve ownership, distinct lifecycle states, measurement units, traceable events, report metadata and audit history.
4. **Farmer-first experience** — deliver clear, accessible and responsive interfaces, especially on ordinary mobile devices and for users with basic digital literacy.
5. **Secure by default** — enforce authentication, role and ownership checks, CSRF, input validation, private report storage and safe operational configuration.
6. **Maintainable implementation** — preserve the existing Flask/SQLite/Jinja architecture unless evidence justifies a change; reduce duplication and keep clear product and technical contracts.
7. **Provable quality** — verify meaningful user journeys with automated tests, adversarial permission tests and browser evidence.

## Non-Goals

The following are not automatically approved for the active release:
- Voice calling, IVR, speech recognition or text-to-speech.
- Live SMS or WhatsApp provider delivery.
- Live courier/India Post tracking.
- Direct instrument or LIMS connectivity.
- Autonomous AI diagnosis or fertilizer prescriptions.
- Payment processing, marketplace or e-commerce.
- Live field-worker GPS tracking.
- Multi-region/distributed infrastructure or a premature move away from SQLite.
- Claims of government endorsement, laboratory partnership, accreditation or production readiness without evidence.

## Product roles

The existing application defines these roles: farmer, operator, field_worker, lab_staff, advisor and admin. Exact route-level permissions must be verified in current code and tests.

Public visitors may access public information and the available registration/login journeys. Elevated staff roles must never be granted through public self-registration.

## Core product workflows

1. Farmer self-registration and login.
2. Operator-assisted farmer registration and account claim.
3. Farmer self-service request (currently Pending).
4. Operator-assisted appointment booking (currently creates Approved appointment and schedules a visit; this is a distinct implementation path).
5. Administrative review and field-worker assignment.
6. Assigned field-worker collection recording.
7. Sample receipt and laboratory analysis.
8. Assay submission and independent authorization.
9. Official PDF report upload and authorized farmer download.
10. Physical report print, dispatch and delivery state updates.
11. Farmer farm plot, crop, harvest, sales and delivery-address management.
12. Farmer/advisor consultation threads.

The 13-stage sample timeline is a progress representation, not a replacement for appointment, field-visit, sample, assay, report and dispatch state models.

## Technical constraints

- Authoritative runtime: `soil-testing-portal/`.
- Current backend: Python 3.10+, Flask 3.x, Flask Blueprints and Python `sqlite3`.
- Current data store: SQLite with foreign-key enforcement, WAL setup and a busy timeout.
- Current presentation: Flask/Jinja server-rendered templates, CSS and vanilla JavaScript.
- Current test framework: pytest.
- Preserve existing routes, schemas, user records, ownership rules and compatibility behavior unless a planned and tested change explicitly revises them.
- Tests must use isolated databases and temporary private file storage.
- Do not introduce paid APIs or new infrastructure without an explicit requirement, cost/security review and failure plan.
- Production must explicitly configure a strong secret, disable demo behavior and use HTTPS/private persistent storage.

## Key open decisions before finalization

These must be resolved through source inspection, product review or qualified domain input:

1. **Report publication sequence:** Define exactly how assay authorization, appointment completion, PDF creation/upload and physical dispatch are related. The UI must not imply a downloadable PDF exists before a report row and private file are available.
2. **Appointment policy:** Decide whether farmer and operator-assisted booking should remain distinct (Pending vs immediately Approved) and document the operational reason.
3. **Lab access scope:** Verify all laboratory queries enforce assigned-laboratory boundaries.
4. **ETA policy:** Decide whether a farmer-facing expected report date is supportable from operational SLA/calendar rules.
5. **Scientific interpretation:** Obtain qualified review of thresholds, methods, units and any farmer-facing recommendations.
6. **Kannada coverage:** Audit the full journey, including validation, status, errors and reports, before claiming bilingual support.
7. **Production configuration:** Define hosting, database persistence, report storage, backups, logging, monitoring, secrets and restore procedure.
8. **Root documentation accuracy:** Reconcile README technology claims with the actual runtime (the current app uses sqlite3; README currently mentions SQLAlchemy ORM).
9. **Data retention:** Define retention, anonymization and deletion rules for farmer records, reports, assays and audit events.

## Success criteria

- [ ] A farmer can complete the supported self-service request flow and see the actual persisted state.
- [ ] Assisted onboarding and booking work without insecure password handling or duplicate farmer creation.
- [ ] Staff roles can perform only their authorized operations.
- [ ] Farmers cannot access another farmer's appointments, tracking records, farm data or reports.
- [ ] A sample's identity and event history remain traceable across field and laboratory steps.
- [ ] Laboratory values, units, interpretation and authorization are presented accurately.
- [ ] A farmer can download a report only after the official report is actually present and access-controlled.
- [ ] Dispatch UI distinguishes manual staff updates from externally confirmed carrier events.
- [ ] Core farmer workflows work on a narrow mobile screen and desktop.
- [ ] Relevant automated tests and browser journeys pass with fresh recorded evidence.
- [ ] Existing working behavior and user data are preserved through reviewed changes.
- [ ] Documentation accurately distinguishes implemented, tested, planned, deferred and unresolved capabilities.

## Requirements priorities

| ID | Requirement | Priority |
|---|---|---|
| NB-01 | Preserve existing data and working application behavior | Must |
| NB-02 | Correct role and ownership enforcement | Must |
| NB-03 | Consistent farmer-to-report journey | Must |
| NB-04 | Traceable field and laboratory workflow | Must |
| NB-05 | Secure private report handling | Must |
| NB-06 | Responsive and accessible farmer experience | Must |
| NB-07 | Functional staff operations | Must |
| NB-08 | Kannada and English end-to-end coverage | Should; scope to verify |
| NB-09 | Farmer-facing report ETA | Open decision |
| NB-10 | Live SMS/voice/carrier/instrument integrations | Deferred until approved |

## Governing documents

Read `soil-testing-portal/docs/handbook/README.md` for the full project handbook and source-of-truth policy. The handbook pages are required context for any future implementation plan.

## Finalization rule

This spec remains DRAFT until the user reviews the open decisions and approves the product scope. Changing this status to FINALIZED is an explicit planning decision, not an automatic action by an AI agent.

---

*Last updated: 2026-12-10*
