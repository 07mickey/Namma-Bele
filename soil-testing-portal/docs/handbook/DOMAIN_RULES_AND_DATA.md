# Domain Rules and Data Concepts

This file explains the domain boundaries that must remain clear in the product, database, API and UI. The current schema in app/schema.sql and the behavior of route handlers/tests must be checked before changing any entity.

## 1. Core domain entities

The current schema documents 18 principal relational tables:

| Entity/table | Purpose |
|---|---|
| laboratories | Reference records for laboratories and their operational identity. |
| users | Farmer and staff identities, authentication data, role, account state and preferences. |
| farmer_delivery_addresses | Farmer's residential/postal delivery destinations, separate from farm plots. |
| farmer_account_activations | Hashed activation/claim data for assisted farmer accounts. |
| farm_plots | Farmer-owned agricultural land parcels and plot details. |
| crop_records | Crop and season history linked to a farmer and plot. |
| harvest_records | Harvest batches and quantities associated with crop records. |
| sales_records | Sale transactions and gross revenue records. |
| appointments | Soil-testing service requests and appointment-level lifecycle. |
| field_visits | Assignment, scheduling and field collection details. |
| soil_samples | Sample identity, lab assignment and sample-level status. |
| sample_events | Append-only event history used to construct the 13-stage tracking timeline. |
| lab_test_assays | Measured soil parameters, classifications and authorization metadata. |
| reports | Official report-file metadata and private storage reference. |
| report_dispatches | Physical report print, courier and delivery lifecycle. |
| expert_consultations | Farmer/advisor conversation thread. |
| consultation_messages | Individual messages within a consultation. |
| operator_audit_logs | Attributed records of important assisted operator actions. |

Do not rely on a table count in a historical report. Verify the current schema before adding, removing or renaming fields.

## 2. Identity and ownership rules

- Every user has a database role; browser input must never grant or elevate a role.
- A farmer's own records are derived from the authenticated session.
- A farmer ID, report ID, appointment ID, plot ID or sample code supplied by the browser is not proof of authorization.
- Child records must be checked against their parent ownership before reads or writes.
- A staff role does not imply unrestricted access to every private field.
- Assignment and laboratory boundaries must be enforced by server-side queries and checks, not by hiding rows in HTML.

## 3. Keep addresses distinct

The domain has two different location concepts:

1. **Farm/collection location:** where the plot is located and the field worker collects the sample.
2. **Residential/postal delivery address:** where a physical report can be sent and who receives it.

Do not collapse these into one address field. Keep the appointment's collection context and the farmer's delivery-address record logically separate. If a report dispatch uses an address, preserve the address snapshot needed to explain where that consignment was addressed at the time.

Do not expose the residential delivery address to field workers or laboratory staff simply because they can access the associated sample.

## 4. Separate lifecycle state machines

These state systems are related but not interchangeable.

### Appointment status

The admin appointment handler defines these allowed transitions:

- Pending → Approved
- Pending → Rejected
- Approved → Completed
- Rejected → terminal
- Completed → terminal

A farmer-created request starts as Pending. The operator-assisted booking route currently creates an Approved appointment and schedules a visit. Laboratory authorization also updates the appointment to Completed. Preserve these distinctions unless the business process is deliberately revised.

### Field visit status

Field visits represent the scheduling and execution of a collection visit. Assignment, schedule and visit completion are stored separately from the appointment state.

### Sample status

Sample status represents the physical/laboratory state of a sample, not the appointment's review decision. Current code uses values such as Collected, In_Transit, Received, Testing and Completed.

### Assay status

Assay status represents submission and authorization of measured laboratory values. The authorizing actor and timestamp are separate from the technician who entered the result.

### Report status and storage

A report row represents the stored report artifact and its metadata. Appointment completion or assay authorization alone must not be displayed as proof that a farmer can download a PDF. Verify that the report record and private file both exist.

### Dispatch status

Dispatch represents physical handling of a report. Current code records states such as Queued, Printed, Dispatched and Delivered. These records are operational updates; they are not a live carrier API.

### Sample event timeline

The 13-stage timeline is a farmer/staff-facing reconstruction from sample events and related records. It is a progress view, not a replacement for the underlying entity state machines.

## 5. Important data invariants

- One appointment belongs to one farmer.
- A farmer cannot read or mutate another farmer's private records.
- One soil sample is associated with an appointment in the current model.
- Sample codes are generated by the server; clients cannot choose or spoof them.
- Each appointment is restricted to at most one official report by the current schema/contract.
- Report files are private and accessed through authorized download routes.
- Assay values are numeric and must be validated before persistence.
- Authorized assays are locked against later editing.
- A laboratory user must not authorize their own submitted assay.
- Crop records belong to plots and farmers; validate that plot ownership and crop ownership agree.
- Harvest and sales quantities must not exceed available stock as defined by the current service rules.
- Gross revenue is quantity sold multiplied by sale price. It is not net profit.
- Important operator actions must be attributable in the audit log.

## 6. Soil parameters and scientific interpretation

The laboratory workflow records:
- pH (dimensionless pH scale).
- Electrical conductivity (dS/m).
- Organic carbon (%).
- Available nitrogen (kg/ha).
- Available phosphorus (kg/ha).
- Available potassium (kg/ha).

The current lab module maps measurement values to labels such as Acidic, Neutral / Optimal, Alkaline, Normal, Critical, Saline / Injurious, Low, Medium and High using fixed thresholds.

Rules for future work:
- Never change thresholds based on visual preference or an AI-generated answer.
- Confirm the method, units, soil context, applicable agricultural guidance and source with a qualified soil-science expert.
- Display measured value, unit, interpretation and caveat separately.
- Do not convert an indicator into a fertilizer dosage or crop recommendation unless a reviewed agronomic rule explicitly supports it.
- Keep human authorization visible and attributable.
- Do not describe the rule-based labels as machine learning or AI.

## 7. Data lifecycle and deletion

Farmer service history, reports, samples, assay authorizations and audit data may have legal, operational or academic retention implications. Do not add cascade deletes or hard deletes simply to simplify the UI.

Before introducing deletion:
1. Identify parent and child records.
2. Determine retention and audit requirements.
3. Define whether deactivation, anonymization or deletion is appropriate.
4. Protect foreign-key and report-file consistency.
5. Add tests for both allowed and prohibited cases.

## 8. Transaction boundaries

Any workflow that changes multiple related records must be treated as one logical operation where feasible. Review transaction boundaries and failure cleanup for:
- Appointment status and timeline event updates.
- Field visit completion and sample state transitions.
- Assay submission and event creation.
- Assay authorization, appointment completion and dispatch queue creation.
- Report upload, file move and database metadata insertion.
- Harvest and stock/sales updates.

A partial failure must not leave the UI claiming a step succeeded when its related database or file operation failed.
