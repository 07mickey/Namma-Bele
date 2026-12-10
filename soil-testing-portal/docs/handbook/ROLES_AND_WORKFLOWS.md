# Roles and End-to-End Workflows

This document describes the intended operating model and the workflow boundaries visible in the current application. Route-level authorization in the code remains the final authority for each API operation.

## 1. Roles at a glance

| Actor | What the actor does | Important boundary |
|---|---|---|
| Public visitor | Reads public pages; starts farmer registration or login. | No access to private farmer, sample, assay or report records. |
| Farmer | Creates own request; tracks own sample; manages own farm data and addresses; reads own report; opens consultations. | Ownership is derived from the authenticated session, never trusted from a client-supplied ID. |
| Operator | Creates assisted farmer records, searches farmers, books on behalf of a farmer and views operator audit records. | Assisted actions must identify the operator and target farmer; never invent a farmer password. |
| Field worker | Views assigned visits and records collection details, sampling depth, soil appearance, survey information and available GPS coordinates. | Must not browse or collect unassigned visits. Do not expose a farmer's private residential delivery address unless operationally required and explicitly authorized. |
| Laboratory staff | Receives samples, starts testing and records pH, EC, organic carbon, nitrogen, phosphorus and potassium measurements. | Must not authorize their own submitted assay. Laboratory access must respect lab assignment and privacy boundaries. |
| Agricultural advisor | Handles consultation and advisory workflows. | Advice must be attributable to an authorized human advisor; do not represent it as an automated scientific diagnosis. |
| Administrator | Oversees appointments and staff operations, assigns field workers, handles restricted report and supervisory actions. | Administrative privileges must be enforced on the server; do not expose them through public registration. |

The authentication module implements role decorators for farmer, operator, field worker, lab staff, advisor, admin and general staff. Some routes use additional ownership or assignment checks beyond the decorator.

## 2. Farmer onboarding

### Self-registration

1. A visitor opens the registration experience.
2. The visitor submits name, phone number and password.
3. The server normalizes and validates the phone number.
4. Public registration creates a farmer account only. The browser cannot choose an elevated role.
5. The farmer logs in and receives a session.
6. The farmer can begin using the farmer workspace.

### Assisted registration

1. An authorized operator searches for an existing farmer to avoid duplicates.
2. The operator creates a farmer record and may add address and plot information.
3. The created account is marked UNCLAIMED in the current implementation.
4. The farmer uses the account-claim flow to establish online access.
5. The operator action is recorded in the operator audit log.

The repository documents a local/mock OTP flow. Do not state that an SMS was delivered unless a real SMS provider integration is present and verified.

## 3. Soil-testing request

### Farmer-created request

1. The farmer selects or enters relevant land details.
2. The farmer supplies the field/service address, preferred date, permitted time slot and optional notes.
3. The server validates the values and binds the request to the authenticated farmer.
4. The server assigns the initial appointment status Pending.
5. The request becomes visible to the appropriate administrative workflow.
6. The farmer sees the request and its current status.

The current self-service appointment handler enforces Pending status and does not accept a client-supplied farmer ID or status as authoritative.

### Operator-assisted request

The current operator endpoint can create an appointment on behalf of an existing farmer. In the checked-in implementation it creates the appointment as Approved, schedules a field visit and records initial timeline events. This is intentionally different from farmer self-service booking. Do not unify these paths or change their statuses without an explicit business decision and regression tests.

## 4. Review, scheduling and field collection

1. An administrator or operator reviews operational requests and available staff.
2. An administrator or operator can assign a field worker and scheduled visit date/time.
3. The assignment workflow records the worker and visit schedule.
4. The assigned field worker sees the visit in their own queue.
5. At the farm, the field worker records the collection outcome and supported sampling details.
6. The sample is moved into transit and is traceable through a generated sample code.
7. The event timeline records the operational milestones.

The current field-worker route checks that a non-admin worker is assigned to the visit before accepting a collection update. A GPS coordinate field is recorded when supplied; this is not live vehicle or worker tracking.

## 5. Laboratory workflow

1. The sample is received and logged by the laboratory.
2. Laboratory staff mark testing as started.
3. Authorized lab staff record the six supported measurement parameters:
   - pH
   - Electrical conductivity (EC)
   - Organic carbon (OC)
   - Available nitrogen (N)
   - Available phosphorus (P)
   - Available potassium (K)
4. The application computes category labels from the configured thresholds.
5. The assay is submitted for review.
6. An authorized reviewer approves the assay.
7. The application records the authorization actor and time and updates the associated appointment and sample state.

The code contains a segregation-of-duties check: a laboratory staff member cannot authorize an assay that the same user submitted. This must remain covered by tests.

Scientific categories are not a substitute for a signed laboratory result or a qualified agronomist's recommendation. Thresholds and explanatory wording require review by a qualified domain expert before real-world advice is published.

## 6. Digital report and physical dispatch

The application has separate concepts for assay authorization, PDF report storage and physical dispatch:

- The assay authorization endpoint moves the appointment to Completed and may create a physical dispatch queue entry when a delivery address is available.
- The administrator PDF upload endpoint accepts a report for a Completed appointment, enforces one report per appointment, and stores the file in private storage.
- Staff can update dispatch progress through print, dispatch and delivery operations.
- The farmer can access their own report through an authenticated download route.

**Integration point requiring explicit verification:** the exact ordering and relationship between assay authorization, PDF creation/upload and dispatch queue creation must be tested before redesigning this journey. Do not display “PDF published,” “printed” or “sent” solely because an assay reached Authorized. The UI must distinguish assay authorization, digital report availability and physical dispatch.

The current dispatch route validates tracking-number syntax and records staff-entered dispatch events. Do not imply live carrier status or official delivery confirmation from a syntactically valid number alone.

## 7. Sample tracking stages

The tracking service defines the following 13-stage timeline:

| Stage | Event | Operational meaning |
|---:|---|---|
| 1 | APPOINTMENT_REQUESTED | Request submitted by farmer or assisted operator. |
| 2 | APPOINTMENT_CONFIRMED | Appointment verified and confirmed. |
| 3 | FIELD_WORKER_ASSIGNED | Technician assigned. |
| 4 | VISIT_SCHEDULED | Collection visit scheduled. |
| 5 | SAMPLE_COLLECTED | Soil sample collected at the farm. |
| 6 | SAMPLE_IN_TRANSIT | Sample dispatched toward the laboratory. |
| 7 | SAMPLE_RECEIVED_LAB | Laboratory intake recorded. |
| 8 | LAB_ANALYSIS_IN_PROGRESS | Sample preparation and analysis started. |
| 9 | TEST_RESULTS_RECORDED | Chemical values recorded. |
| 10 | REPORT_UNDER_REVIEW | Assay submitted for review. |
| 11 | REPORT_AUTHORIZED | Assay/report authorized by an eligible reviewer. |
| 12 | PHYSICAL_REPORT_PRINTED | Hardcopy report printed. |
| 13 | REPORT_DELIVERED | Physical delivery marked complete. |

These event stages are not the same thing as appointment status, sample status, assay status or dispatch status. See [Domain rules and data concepts](DOMAIN_RULES_AND_DATA.md).

## 8. Additional farmer services

The application also contains workflows for:
- Plot registration and plot details.
- Seasonal crop records and crop history.
- Harvest quantities and units.
- Sales records and gross-revenue calculations.
- Postal delivery addresses.
- Consultation threads and messages with advisors.

These should support the soil-testing service rather than overwhelm the core farmer journey. Do not make optional farm-record features mandatory for booking unless a product decision justifies it.

## 9. Required user-visible status behavior

For every status shown:
- Use a human-readable description, not an unexplained database enum.
- Explain what has happened and what the farmer should expect next.
- Distinguish completed work from work currently in progress.
- Do not invent a completion date or turnaround promise.
- Show a helpful empty state when no request, sample, report or consultation exists.
- Use the same status meaning across farmer and staff views.

## 10. Workflow changes require

Before changing a workflow, identify:
1. The initiating role and route.
2. The current database records affected.
3. Allowed prior and next states.
4. Which timeline events are written.
5. Who can view the resulting data.
6. What happens when the operation is retried or fails halfway.
7. Tests that prove valid, invalid, unauthorized and duplicate actions.
