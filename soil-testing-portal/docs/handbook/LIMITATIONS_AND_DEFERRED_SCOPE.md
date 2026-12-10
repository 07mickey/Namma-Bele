# Limitations, Deferred Scope and Open Decisions

This page prevents future contributors from turning a proposal, local demo or historical report into a false product claim. Recheck these items before each release.

## 1. Known boundaries in the current repository

### No verified external SMS delivery

The account-claim workflow exists, but the checked-in application does not demonstrate a live SMS gateway integration. Treat OTP delivery as mock/local until a real provider is configured and end-to-end delivery is verified.

### Voice and IVR are deferred

VOICE_ASSISTANT_DESIGN.md describes a future voice-service architecture and explicitly defers it from the active web application milestones. Do not add telephony, Kannada voice recognition, text-to-speech, caller verification or IVR as part of an ordinary UI redesign.

### No direct laboratory instrument or LIMS integration

The application records laboratory measurements through authorized staff workflows. The repository does not demonstrate live connectivity to spectrometers, analyzers, laboratory information systems or other physical instruments. Do not claim automatic measurement acquisition.

### No live carrier tracking

The dispatch workflow records print, dispatch and delivery state changes and validates tracking-number formats. The checked-in dispatch logic does not demonstrate an India Post or courier tracking API, live scan updates or full UPU S10 check-digit verification. A valid-looking tracking code is not proof of dispatch or delivery.

### No proven live location tracking

Field visit data can store GPS coordinates when supplied during collection. This is not continuous GPS tracking, worker location streaming or automatic route monitoring.

### No guaranteed report turnaround estimate

The platform has dates and workflow events, but a reliable farmer-facing ETA requires an agreed laboratory service policy, working-day/calendar logic, capacity data and historical completion metrics. Do not display a generated “expected report date” unless those rules are defined and tested.

### Scientific interpretation is limited

The current lab code applies fixed rule-based categories to pH, EC, organic carbon and NPK values. These labels are not an AI model, a full scientific diagnosis or a fertilizer prescription. Thresholds and explanations must be validated by qualified agricultural experts and supported by appropriate scientific references before public use.

### No demonstrated official government integration or endorsement

Seeded laboratory reference records and project documentation do not prove a live partnership, data exchange, accreditation or government endorsement. Do not use official logos or claim institutional approval without documentary authorization.

### Production operations need independent verification

The repository contains an application and a demo-mode path. The checked-in source alone does not prove production-grade hosting, monitoring, backup/restore, disaster recovery, operational support, high availability or load capacity. These need a separate deployment review.

## 2. Platform and scaling constraints

The current application uses SQLite and local filesystem report storage. SQLite WAL supports useful concurrent read behavior for a small deployment, but it is not a distributed database or a replacement for a multi-node operational data platform.

Before moving to multiple application instances or substantial concurrent write volume, evaluate:
- Database hosting and write concurrency.
- Backup, restore and retention.
- Shared/private file storage.
- Application session and secret management.
- Deployment orchestration and monitoring.
- Migration and rollback strategy.

Do not introduce a larger infrastructure stack until actual workload and deployment requirements justify it.

## 3. Demo-mode risks

The application factory defaults to demo mode outside production unless environment configuration overrides it. The demo path uses separate database and report directories, and the login view contains demo credential behavior.

This is for local evaluation only. Every deployment must explicitly configure:
- Production mode and demo mode off.
- A strong secret key.
- Secure HTTPS cookies.
- A private persistent database path.
- A private report storage path.
- Safe demo-account behavior.
- Logging and backup policy.

Do not publish demo credentials or use demonstration records as evidence of real farmer activity.

## 4. Historical documentation conflicts

The repository contains test totals such as 159, 170, 173, 183, 186 and 187 in reports written at different points. These are historical snapshots and may refer to different code states. They must not be presented as the current test count.

Other known documentation drift:
- The root README describes SQLAlchemy ORM, while the active application code in app/db.py uses Python sqlite3 directly.
- Early PROJECT_OVERVIEW.md and REQUIREMENTS.md describe a simpler farmer/admin portal and do not represent all current roles.
- Early SYSTEM_ARCHITECTURE.md has phase and test information from an earlier version.
- Some technical reports describe completion status without a fresh verification run.
- The existing visual audit and design report should be reconciled against the actual active CSS and rendered pages.

Resolve these discrepancies through source inspection and tested documentation updates, not by selecting the most impressive historical claim.

## 5. Open decisions before major implementation

| Decision | Why it matters | Required resolution |
|---|---|---|
| Appointment, assay authorization and PDF publication ordering | Prevents a farmer or dispatch operator from seeing a report as available before the file exists. | Trace endpoints, database rows and tests; define one canonical state model. |
| Report ETA policy | Prevents misleading delivery promises. | Define lab service targets, business days, pause conditions and calculation rules. |
| SMS provider | Enables account claim and notifications outside local demo. | Choose a permitted provider, costs, consent, retention and delivery failure behavior. |
| Kannada translation coverage | A language toggle is only useful if the whole journey is translated. | Audit every page, validation message, status and report label. |
| Scientific thresholds and recommendations | Incorrect agronomic guidance can cause real-world harm. | Obtain qualified review and authoritative references. |
| Laboratory assignment and data isolation | Prevents staff at one laboratory from seeing another lab's work. | Verify all API queries and tests enforce assigned_lab_id. |
| Postal delivery evidence | Separates manual staff updates from carrier-confirmed events. | Decide whether manual updates suffice or a provider integration is required. |
| Data retention/deletion | Protects auditability and farmer privacy. | Define retention, anonymization and deletion policy. |
| Production deployment | Determines database, storage, secret, backup and monitoring design. | Choose the target host and document operational controls. |
| Root README accuracy | Avoids misleading contributors about the active runtime. | Reconcile root README with current app structure and dependencies. |

## 6. Deferred features

The following are not part of routine feature work unless explicitly promoted into the roadmap:
- IVR, telephony, speech-to-text and text-to-speech.
- Live SMS and WhatsApp gateway delivery.
- Direct instrument or LIMS integration.
- Real-time carrier tracking.
- Autonomous AI agronomy recommendations.
- Payment processing and marketplace functionality.
- Multi-tenant cloud scaling infrastructure.
- Live worker location tracking.

## 7. Release claim rule

Before claiming a capability is operational, identify its source implementation, its role/permission checks, a successful end-to-end test and the relevant environment configuration. A mock, seed record, local preview or design file does not satisfy this rule.
