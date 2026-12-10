# Product Charter — Namma Bele

**Product name:** Namma Bele (ನಮ್ಮ ಬೆಳೆ)
**Meaning used by the project:** Our Crop / Our Harvest
**Product category:** Farmer-facing soil-testing and agricultural service platform
**Status:** Product direction established; detailed scope and delivery order require final review.

## 1. Product purpose

Namma Bele connects farmers with the people and operational services involved in soil testing. It gives farmers a clear way to request service, understand what is happening to a sample, access a verified result and maintain useful farm records. It gives authorized staff a coordinated workspace for onboarding, appointments, field collection, laboratory work, advisory conversations and physical report delivery.

The product should reduce uncertainty and administrative fragmentation. It must not make the farmer learn laboratory terminology just to understand the next step.

## 2. Problem being addressed

Farmers can face a disconnected service journey:

- Booking may depend on a visit, phone call or paper record.
- The farmer may not know whether a request was received, accepted or scheduled.
- Collection, transport, testing and report publication involve different people.
- Physical reports can be difficult to retrieve or may arrive later than expected.
- Historical plot, crop and soil information may be scattered across notebooks or separate systems.
- Staff may repeat data entry or lose context when a request moves between departments.

Namma Bele aims to make the service journey traceable and the information understandable. It does not replace the laboratory, agricultural officer or physical sampling process.

## 3. Target users

The current application schema and authorization code define six account roles:

| Role | Core responsibility |
|---|---|
| Farmer | Requests soil testing, tracks own samples, accesses own reports, and maintains farm information. |
| Operator | Assists farmers with onboarding and booking, searches farmer records, and records operator actions. |
| Field worker | Executes assigned field visits and records sample collection details. |
| Laboratory staff | Receives samples, records laboratory measurements and participates in authorization under segregation-of-duties rules. |
| Agricultural advisor | Handles agricultural consultation and advice workflows. |
| Administrator | Oversees the platform, manages administrative operations and performs restricted supervisory actions. |

Public visitors can access public information and the available registration/login flows. A user role is not a user-interface preference; it is a server-enforced permission boundary.

## 4. Product capabilities

The checked-in application is broader than a basic appointment form. Its domain includes:

- Public information, soil education and contact pages.
- Farmer registration, login and assisted-account claiming.
- Farmer appointment requests and appointment history.
- Staff-assisted farmer registration and appointment booking.
- Administrative review and field-worker assignment.
- Field visits, soil sample identification and event-based tracking.
- Laboratory intake, assay entry and review/authorization.
- Private PDF report upload and authorized download.
- Farm plot, crop, harvest and sales records.
- Farmer delivery addresses and physical report dispatch.
- Agricultural consultations and threaded messages.
- Operational audit records for assisted operator actions.

The exact active behavior of each capability must be confirmed in its route handler, templates and tests before redesign or extension.

## 5. Product principles

1. **Farmer clarity before operational convenience.** The farmer should always understand the current status, the next expected action and who is responsible.
2. **Real workflow, not decorative UI.** A button must perform a real operation or clearly state that the action is unavailable.
3. **One trustworthy record.** Staff should work against the same appointment, sample, assay and report records rather than parallel demo data.
4. **Traceability.** Important workflow changes must be attributable to an actor and time where the domain requires it.
5. **Privacy by role.** Each role receives only the information needed to perform its work.
6. **Human accountability.** Physical collection, scientific measurements, certification and advice remain accountable human activities.
7. **Accessible simplicity.** Interfaces must work for users with basic digital literacy and on ordinary mobile devices.
8. **Evidence over claims.** The product must not claim official partnerships, scientific validation, delivery guarantees or production readiness without evidence.

## 6. Product scope boundaries

### In scope for the web platform

- A complete farmer service journey from request to digital report access.
- Operational workspaces for authorized staff.
- Sample and report status visibility.
- Farm records that support the farmer's soil-testing context.
- Human expert consultation workflows.
- Secure digital and physical report logistics records.
- A consistent, responsive and understandable product experience.

### Not automatically in scope

The items below require explicit product approval and a separate implementation plan: payment collection, marketplace/e-commerce, automatic crop disease diagnosis, an autonomous agronomy chatbot, direct laboratory instrument control, live carrier tracking, voice calling/IVR, external government-system integration, and production SMS delivery.

A feature appearing in a design report or future specification does not make it approved for the active release.

## 7. Success criteria

Do not invent vanity metrics. Measure the product through observable task outcomes:

- A farmer can create a request without staff intervention, or receive clearly assisted service.
- Farmers cannot access another farmer's private records.
- Staff can identify the next operational action without maintaining a duplicate spreadsheet.
- A sample has one traceable identity across collection, lab processing and report handling.
- Laboratory values and their units are presented accurately.
- A published report can be accessed only by an authorized owner or authorized staff role.
- Mobile users can complete the essential tasks without horizontal scrolling or tiny controls.
- Tests and browser checks provide evidence that the workflow works from beginning to end.

Set numerical service-level objectives only after the project has a defined operating environment and enough real usage data.

## 8. Product promise

Namma Bele should make soil-testing services easier to access, easier to follow and easier to understand. It must never promise a test result, collection visit, dispatch date or agricultural outcome that the actual people and systems cannot guarantee.
