# Engineering Standards for Namma Bele

These rules apply to human contributors and AI coding agents. Repository-wide execution methodology remains in the root PROJECT_RULES.md and GSD-STYLE.md.

## 1. Priority order

Use this order when engineering trade-offs conflict:

1. Correctness
2. Security and privacy
3. Data integrity
4. Maintainability
5. Usability and accessibility
6. Performance
7. Scalability
8. Visual polish

Do not sacrifice authorization, data consistency or workflow correctness to ship a visual effect faster.

## 2. Start from evidence

Before changing code:
1. Confirm the current branch and working-tree status.
2. Read the relevant handbook pages.
3. Search for the affected routes, decorators, SQL, schema fields, templates, JavaScript and tests.
4. Trace the complete request from browser to database and back.
5. Identify existing behavior and compatibility requirements.
6. Compare source behavior with the product rule. Record mismatches instead of silently copying them.
7. Define the smallest implementation scope and its acceptance tests.

Do not read or rewrite unrelated folders just to create the impression of a complete audit.

## 3. Preserve working foundations

- Do not rewrite the Flask application factory, authentication, database helper or schema as a convenience.
- Do not replace SQLite, Jinja, vanilla JavaScript or the current application structure without a documented reason and an approved plan.
- Do not delete compatibility routes, templates, assets, migrations or test fixtures without checking their references.
- Do not reset a database or seed data into a database that may contain real user information.
- Do not change role names, status enums, API paths or database column names casually.
- Do not replace a real backend operation with hardcoded frontend data.
- Do not break existing users' records to simplify a new form.

A redesign is not permission for a backend rewrite.

## 4. Backend standards

- Follow the existing Flask application-factory and Blueprint structure.
- Keep request parsing, validation, authorization and response behavior explicit.
- Reuse current auth helpers and consistent error response contracts.
- Use server-side validation even when browser validation exists.
- Use parameterized SQL for values.
- Use transactions for related database mutations.
- Keep read queries bounded and predictable.
- Add indexes only for measured/query-supported needs.
- Use timezone-aware handling consistently; service scheduling should use the product's agreed local timezone and store/display timestamps deliberately.
- Avoid broad exception handlers that hide failures.
- Return useful errors without exposing stack traces, secrets or personal data.
- Keep business logic out of HTML templates and browser JavaScript.

## 5. Frontend standards

- Use semantic HTML and accessible native controls.
- Reuse the existing Jinja layout and shared assets before adding new structure.
- Keep JavaScript organized by page/feature and avoid global variable collisions.
- Use fetch with the correct credentials, CSRF token and expected response handling.
- Treat network errors, non-2xx responses, malformed JSON and empty data as normal states that the UI must handle.
- Use textContent or safe DOM APIs for untrusted content; do not interpolate farmer input into innerHTML.
- Do not assume a button click succeeded until the server confirms it.
- Preserve entered form values when a request fails where practical.
- Ensure keyboard, focus, mobile and reduced-motion behavior.

## 6. API contract standards

For every changed endpoint document:
- HTTP method and route.
- Authentication requirement.
- Role and object ownership rules.
- CSRF requirement for mutations.
- Request fields, types, allowed values and size limits.
- Success status and response shape.
- Validation and conflict responses.
- Side effects and database entities changed.
- Idempotency/retry behavior.
- Tests covering success, invalid input and unauthorized access.

Keep frontend callers and documentation synchronized with the server contract. Do not create a second contract in JavaScript.

## 7. Database standards

- Schema changes must preserve existing data.
- Add explicit constraints when an invariant belongs at the database layer.
- Check foreign keys, delete behavior and indexes.
- Maintain transaction boundaries when multiple records represent one operation.
- Test upgrades against a copy of a representative existing database.
- Do not assume a schema.sql change automatically upgrades every existing database.
- Never commit user databases, private reports, environment files or generated secrets.
- Include rollback/restore considerations for destructive or structural changes.

## 8. Dependency and infrastructure discipline

Prefer standard-library and existing dependencies. Add a package only when it provides a concrete capability that cannot reasonably be implemented with the current stack.

Before adding infrastructure such as Redis, Kafka, Celery, a second database, a JS framework, a hosted AI API or paid messaging service, document the user need, operational cost, failure behavior, security impact and maintenance burden.

Do not add a dependency because it is fashionable, appears in an example or makes a screenshot easier.

## 9. Code quality

Expected output:
- Small modules with clear responsibility.
- Descriptive names and consistent project conventions.
- No duplicated business rules across views and APIs.
- No unused code, dead routes or placeholder handlers.
- No silent fallbacks that turn failed work into fake success.
- No magic values where a named constant or documented domain rule is appropriate.
- No secrets or personal data in source control.
- Comments explain non-obvious reasoning, not every line.
- Documentation updated when behavior or contracts change.

Python should follow readable PEP 8-style conventions. Frontend code should remain understandable without introducing unnecessary tooling.

## 10. Change management

Follow the root repository protocol: SPEC → PLAN → EXECUTE → VERIFY → COMMIT.

- One coherent task per plan.
- Keep changes reviewable.
- Use a feature/docs branch rather than making unreviewed changes directly on main.
- Run verification before committing.
- Use the repository's conventional commit format.
- Inspect the final diff for unrelated changes.
- State exactly what was not completed.

Do not claim a command, test, browser session, screenshot or deployment was run unless it actually was.
