# Security and Privacy Rules

Security is a product requirement, not a final cleanup phase. Apply these rules to every route, UI change, database change and file workflow.

## 1. Authentication and account lifecycle

The current authentication module uses Flask signed sessions and Werkzeug password hashing. Preserve these controls:

- Store only password hashes; never store or log plaintext passwords.
- Verify passwords using the matching Werkzeug password-check function.
- Public self-registration must create a farmer role only.
- Provision elevated staff through authorized operational/CLI flows, never through a public role selector.
- Treat UNCLAIMED and SUSPENDED account states as meaningful security states.
- Clear the session on logout.
- Reload the current user and authoritative role from the database when enforcing access.
- Never accept user role, account status or owner ID as trusted browser input.

The current source has a development fallback for SECRET_KEY. Production configuration must provide a strong secret. A checked-in development default is not production security.

## 2. Session and request protections

The application configures HttpOnly and SameSite=Lax session cookies and enables Secure cookies for production configuration. Preserve these settings and verify the deployment actually runs over HTTPS.

Cookie-authenticated state-changing requests require CSRF protection. The frontend obtains the CSRF token from the application and sends it in the expected request header. Do not exempt a mutation route merely to make a UI request work.

Treat GET as read-only. Do not implement state changes through GET query parameters.

Use the existing authentication helpers and error response format. Maintain predictable status behavior:
- 401 for an unauthenticated request.
- 403 for an authenticated user who lacks permission.
- 404 where hiding the existence of another farmer's object is part of the anti-enumeration policy.
- 409 for conflicting or disallowed state transitions.
- 400 for invalid input.
- 413 for requests exceeding the upload limit.

## 3. Authorization and ownership

Authorization must be enforced on the server at the point of data access.

- Farmer queries must be scoped to the authenticated farmer.
- Check ownership through the complete parent-child relationship before reading or mutating a nested object.
- Field workers must be restricted to assigned visits, except for explicitly authorized administrator behavior.
- Laboratory users must be restricted to appropriate laboratory/sample access.
- Advisors, operators, staff and administrators must only receive the records needed for their job.
- Keep segregation-of-duties checks: an assay submitter must not approve their own assay.
- UI route guards and hidden buttons are usability features, not security controls.

For every new endpoint, test an authenticated user from the wrong role and a valid user attempting to access another farmer's ID.

## 4. Sensitive data minimization

Personal data includes farmer names, phone numbers, land and residential addresses, account identifiers, sample details and reports.

Rules:
- Return only fields required by the current role and task.
- Do not expose residential delivery addresses to field or laboratory roles unless a documented operational need and authorization exist.
- Keep laboratory work focused on sample identity and measurements; avoid exposing farmer contact information unnecessarily.
- Do not leak password hashes, activation hashes, OTPs, session tokens, environment values or filesystem paths.
- Avoid logging full request bodies or personal details.
- Use generic authentication errors where account enumeration would be possible.
- Keep report downloads private and non-cacheable.

## 5. OTP and account claiming

The repository documents a local/mock OTP flow for assisted account claiming. No verified external SMS gateway integration is part of the current application baseline.

Until a real provider is implemented and tested:
- Call the feature an account-claim verification flow, not SMS delivery.
- Keep OTPs short-lived and attempt-limited.
- Store verification material as hashes.
- Never expose production OTPs in API responses or logs.
- Test expiry, wrong-code attempts, replay, repeated initiation and account ownership.
- Do not insert a real SMS service key into source control.

A future SMS integration needs provider credentials, delivery failure handling, rate limits, audit rules, privacy review and tests.

## 6. Secure report handling

The current report upload implementation requires administrator authorization, a Completed appointment, one report per appointment and PDF validation. It streams to a staging file, computes a SHA-256 checksum and uses a random UUID-based storage name.

Preserve and test:
- Extension and MIME checks as defense-in-depth, not as the only file validation.
- PDF signature and end-marker validation.
- Maximum file size; the route currently targets a 10 MB report while the app request limit allows multipart overhead.
- Safe server-generated storage names.
- Storage outside public static directories.
- Atomic database/file handling and cleanup after failures.
- Authorized download routes for the owning farmer and permitted administrator.
- Private no-cache response headers.
- No user-controlled filesystem path.

Never trust a filename, MIME header or browser validation by itself. Never serve private reports by exposing the instance directory.

## 7. Database and injection safety

- Use parameterized SQL for all user-controlled values.
- Do not build SQL from raw user input.
- When dynamic SQL fragments are unavoidable, use strict allowlists for column names, sorting directions and enum filters.
- Preserve foreign-key enforcement and transaction boundaries.
- Validate numeric values, units, ranges, dates and enum values on the server.
- Avoid unsafe HTML interpolation in JavaScript. Prefer textContent and DOM construction for untrusted values.
- Preserve Jinja autoescaping; do not mark user content safe without a security review.

## 8. Demo and production separation

The application factory currently selects a demo database and demo report folder by default outside production unless environment configuration overrides it. The login view also has demo-mode credential behavior.

Therefore:
- Demo credentials and demonstration data are test-only.
- Never use the demo database as a production data store.
- Never point a test run at the production database.
- Explicitly disable demo mode in production.
- Configure SECRET_KEY, cookie security, storage and database paths.
- Remove demo account panels and preview credentials from production UI.
- Confirm seeded reference records are clearly identified as seed/reference data.

## 9. Security verification expected for each feature

At minimum test:
- Missing session.
- Wrong role.
- Correct role with wrong object owner.
- Tampered IDs and hidden fields.
- Missing and invalid CSRF tokens for mutations.
- Invalid input and boundary values.
- Duplicate/replayed operations.
- Failure during multi-step database/file operations.
- Unauthorized file download.
- Sensitive data absent from responses and logs.

Do not write “secure,” “fixed,” “protected” or “production-ready” in a completion report unless the relevant control is inspected and its tests pass.
