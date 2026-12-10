# Testing and Definition of Done

A feature is complete only when its behavior is demonstrated. A successful edit or a passing subset of tests is not enough to claim the whole application is verified.

## 1. Testing principles

- Test against the actual product contract and real backend operations.
- Test both successful and unsuccessful paths.
- Include role and ownership boundaries in every protected workflow.
- Keep automated tests isolated from user and production data.
- Prefer deterministic fixtures over external network calls.
- Verify the browser experience as well as API responses.
- Record exact commands and results.
- Do not reuse a historical test count as today's result.

## 2. Test environment safety

The project testing strategy uses isolated temporary SQLite databases. Preserve this pattern.

Before running tests:
1. Confirm the test configuration overrides the database path.
2. Confirm the tests do not read/write the real instance/soil_testing.db or private production report directory.
3. Confirm demo seed scripts are not being run against a real database.
4. Keep uploaded test files and reports in temporary directories.
5. Clean up temporary artifacts after the run.

A test passing against a developer's populated database is not an acceptable substitute for an isolated test.

## 3. Automated test layers

### Unit and validation tests
Cover phone normalization, passwords, dates, time slots, status enums, scientific input ranges, calculations, file validation, serialization and utility behavior.

### Database tests
Cover schema initialization, constraints, indexes, foreign keys, unique constraints, rollback, data preservation during migration and connection cleanup.

### API integration tests
Cover request payloads, response schemas, HTTP status codes, sessions, CSRF, pagination, filtering and database side effects.

### Security/adversarial tests
Cover missing sessions, wrong roles, cross-farmer access, unassigned field workers, lab assignment boundaries, IDOR, tampered IDs, input injection, file traversal, invalid PDF content, oversized uploads, replay and duplicate operations.

### Workflow tests
Cover a complete path:
- Farmer self-registration and booking.
- Operator-assisted onboarding and booking.
- Appointment review and assignment.
- Field-worker collection.
- Lab intake and assay submission.
- Independent assay authorization.
- PDF report upload and farmer download.
- Dispatch updates and tracking timeline.
- Farmer farm records and consultation interactions.

Include the alternate path and failure points, not only the happy path.

## 4. Browser and visual verification

For every significant UI change:
- Open the real application against the intended test/demo backend.
- Complete the workflow with the relevant role.
- Check console and network errors.
- Capture narrow mobile and desktop screenshots.
- Verify loading, empty, error, disabled, success and retry states.
- Check keyboard navigation and focus visibility.
- Confirm no user action is represented as successful before the server confirms it.

Suggested viewport checks: 360px, 390px, 768px, 1024px and 1366px. Add any viewport required by the actual audience.

Do not use a screenshot of a static mockup as evidence that a workflow works.

## 5. Required workflow acceptance tests

### Farmer
- Cannot register as staff or choose an elevated role.
- Can create a valid request.
- Cannot set another farmer's ID or force an appointment status.
- Cannot read another farmer's appointment, tracking timeline or report.
- Sees the actual status and only sees a download action when a report exists.
- Can manage only their own plots, crops, harvests, sales and addresses.

### Operator
- Cannot create duplicate farmers silently.
- Assisted accounts have the correct claim state.
- Cannot assign an arbitrary role or invent a password.
- Assisted bookings create the expected appointment/visit/timeline records.
- Audit information identifies the actor and action.

### Field worker
- Sees assigned visits only.
- Cannot collect a visit assigned to another worker.
- Collection updates visit/sample/timeline records consistently.
- Personal delivery address information is not unnecessarily disclosed.

### Laboratory
- Receives the correct sample.
- Rejects invalid or missing measurements.
- Stores values with units and actor identity.
- Does not allow a lab technician to authorize their own assay.
- Authorized results cannot be silently edited.

### Administrator
- Can review and manage only permitted state transitions.
- Cannot create duplicate reports for an appointment.
- Can upload valid PDFs and retrieve metadata.
- Cannot expose files to unauthorized users.

### Dispatch and tracking
- Timeline states correspond to actual persisted events.
- Printing, dispatch and delivery actions update the correct dispatch and event records.
- A tracking number that passes syntax validation is not presented as live carrier verification.

## 6. Definition of done

A feature is DONE only when all applicable items are true:

- [ ] Product requirement and affected role are identified.
- [ ] Existing behavior and compatibility impact are understood.
- [ ] Backend authorization and ownership checks are implemented.
- [ ] Server-side input validation is implemented.
- [ ] Database and file operations preserve consistency.
- [ ] Frontend success, loading, empty and error states work.
- [ ] Responsive and keyboard behavior has been checked.
- [ ] Unit, integration and security tests are added or updated.
- [ ] Relevant existing tests pass.
- [ ] Browser workflow was exercised where UI changed.
- [ ] Screenshots or command output prove the result.
- [ ] API, schema, workflow and handbook documentation are updated.
- [ ] No unrelated files or secrets were added.
- [ ] The final diff was reviewed.
- [ ] Remaining gaps are listed honestly.

## 7. How to report verification

Use a factual report with:
- Exact command executed.
- Working directory.
- Test count and actual pass/fail/skip totals.
- Browser route and role used for manual checks.
- Viewport sizes inspected.
- Screenshot/evidence location.
- Known failures and limitations.
- What was not tested.

Never say “all tests pass” when only one test module passed. Never say “zero regressions” without a full relevant regression run. Never report a historical result as a fresh result.
