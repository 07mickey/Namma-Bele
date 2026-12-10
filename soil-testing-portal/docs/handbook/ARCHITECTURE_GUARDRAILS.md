# Architecture Guardrails

This document records the current architectural shape and the boundaries future changes must respect. It is not permission to rewrite the application.

## 1. Authoritative runtime

The operational application lives in the repository's soil-testing-portal directory.

The current checked-in application uses:

| Layer | Current implementation |
|---|---|
| Runtime | Python 3.10+ |
| Web framework | Flask 3.x application factory |
| Request handling | Flask Blueprints |
| Persistence | SQLite through Python's sqlite3 module and parameterized SQL |
| Database schema | app/schema.sql plus non-destructive migration helpers in app/db.py |
| HTML rendering | Jinja2 templates rendered by Flask |
| Browser styling | CSS |
| Browser behavior | Vanilla JavaScript and browser fetch APIs |
| Tests | pytest |
| Private files | Instance-directory filesystem storage for reports |

Do not describe this application as using SQLAlchemy or a React/Next.js frontend unless the actual active runtime has been changed and verified. The code in app/db.py uses sqlite3 directly, and app/views.py renders Jinja2 templates.

The package manifest and requirements file are intentionally small. Add dependencies only when a concrete requirement cannot be met safely with the existing stack.

## 2. Application structure

Important paths:

| Path | Responsibility |
|---|---|
| app/__init__.py | Application factory, configuration, blueprint registration and error handlers. |
| app/auth.py | Session identity, role decorators, CSRF and registration/login/account-claim routes. |
| app/db.py | SQLite connection lifecycle, schema initialization, migration helpers and CLI provisioning. |
| app/schema.sql | Relational schema and constraints. |
| app/appointments.py | Farmer appointment creation, listing and detail access. |
| app/admin.py | Administrative appointment review and status transitions. |
| app/operator.py | Assisted farmer registration, lookup, assisted booking and operator audit log. |
| app/tracking.py | Worker assignment, field visits, sample collection and timeline endpoints. |
| app/services/tracking_service.py | Sample identity, event recording and construction of the 13-stage timeline. |
| app/lab.py | Laboratory intake, assay entry and assay authorization. |
| app/reports.py | Private PDF upload, metadata and controlled download. |
| app/dispatch.py | Physical report print/dispatch/delivery state. |
| app/farm.py | Plot, crop, harvest, sales and farm summary operations. |
| app/addresses.py | Farmer delivery-address operations. |
| app/consultations.py | Consultation threads and messages. |
| app/views.py | Server-rendered public and role-specific pages. |
| app/templates/ | Jinja2 HTML templates. |
| app/static/ | Browser CSS, JavaScript, images and other static assets. |
| tests/ | Automated unit, integration, security and workflow tests. |
| instance/ | Runtime database and private report files; must not be committed. |

The application factory currently registers authentication, appointment, administration, reports, operator, addresses, tracking, laboratory, farm, consultation, dispatch, health, web-view and compatibility blueprints. Check app/__init__.py before adding or removing any registration.

## 3. Request and data flow

The normal request path is:

Browser page → Flask view or API route → authentication/CSRF/role checks → validated domain operation → parameterized SQLite query/transaction → structured response → browser updates.

The UI must not invent its own authoritative state. After a mutation, use the server response or reload the relevant resource. Never treat local storage, a hardcoded JavaScript array or an optimistic visual update as proof that a database operation succeeded.

## 4. Database and transaction boundaries

- Database connections are created lazily per Flask application/request context and stored on Flask's g object.
- Foreign-key enforcement and a 5-second busy timeout are configured on connections.
- Database initialization configures SQLite WAL mode.
- The schema includes relational constraints and indexes.
- Existing migrations are implemented through code in app/db.py; do not assume that a full migration framework such as Alembic exists.
- Multi-record operations must use explicit transaction handling.
- Never replace the database file, reset schema or run seed scripts against a real user database as a convenience step.
- Tests must override the database path with an isolated temporary database.

Before changing a schema field, trace every query, insert, update, template and test that depends on it. Preserve existing data through a reviewed migration.

## 5. Frontend boundary

The active application is server-rendered and uses HTML templates, CSS and vanilla JavaScript. A visual redesign may reorganize templates and assets, but must preserve the backend contracts unless the same planned change explicitly updates both sides.

Rules:
- Reuse shared templates, layout and components where they reduce duplication.
- Keep business rules on the server.
- Keep browser code responsible for presentation, interaction and immediate user feedback.
- Use semantic HTML and accessible controls.
- Avoid introducing a second independent frontend application without a documented migration plan.
- Do not assume a separate contributor prototype is wired into Flask.

The root repository contains manya/ and sidhan/ contribution material. They are not automatically the runtime source of truth. Reuse them only after tracing assets, routes and integration status.

## 6. Configuration and environments

The application factory supports a demo database/report directory and a non-demo path. In the current code, demo mode defaults to enabled outside a production environment unless explicitly overridden. This is convenient for local evaluation but is not a safe substitute for deliberate deployment configuration.

Before any deployment:
- Set a high-entropy secret key through environment configuration.
- Set production cookie security and HTTPS.
- Explicitly disable demo mode.
- Ensure demo accounts and demo passwords are not exposed.
- Configure database and private report paths intentionally.
- Confirm logs and errors do not expose secrets or personal data.
- Verify backup and restore procedures.

The current source contains a development fallback secret. Treat it as local-only; never rely on that default in a deployed environment.

## 7. Compatibility and external contracts

The compatibility blueprint and older HTML routes may exist to preserve earlier URLs or prototypes. Do not delete aliases simply because a new route looks cleaner. Search for references, inspect tests and verify actual usage before removing any route, template, field or asset.

The API contract document is a reference, not a substitute for inspecting the registered route decorators and response serialization. Update the contract when endpoint behavior intentionally changes.

## 8. Architecture change checklist

Before adding a framework, database, queue, cache, hosted service or third-party API, document:
1. The concrete user problem it solves.
2. Why the current stack cannot solve it adequately.
3. Operating cost and zero-cost alternatives.
4. Security and data residency implications.
5. Deployment and maintenance burden.
6. Failure behavior and fallback.
7. Test strategy and rollback plan.

Prefer the smallest reliable extension. Do not add Redis, Kafka, Celery, a second database or a frontend build system for theoretical scale.
