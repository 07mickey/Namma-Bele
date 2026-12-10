# AI Agent Playbook — Namma Bele

This file explains how an AI coding agent should use the project context. It is intentionally procedural so future prompts can be shorter without losing important requirements.

## 1. Required context load

Before any implementation task, read:

1. Repository root PROJECT_RULES.md.
2. Repository root GSD-STYLE.md when authoring plans or workflows.
3. This handbook README.md.
4. The specific handbook pages for the requested feature.
5. The relevant existing technical contract (API, database, security or testing).
6. The actual source files and tests for the affected behavior.

Do not load every document for every task. Read the smallest set that covers the task, then search for relevant symbols and dependencies.

## 2. Determine what kind of work is requested

Classify the task before editing:

- **Documentation:** change only the relevant Markdown/diagram/specification files unless asked otherwise.
- **Design:** inspect the active templates, CSS and screenshots before proposing new UI.
- **Frontend:** trace the template, JavaScript, endpoint and response contract.
- **Backend:** trace route, decorator, validation, database transaction, side effects and tests.
- **Database:** inspect schema, existing data, migrations/helpers and every affected query.
- **Security:** inspect actual request path and tests; never rely on a UI-only restriction.
- **Bug fix:** reproduce first, identify root cause, add a regression test, then fix and re-run.
- **New feature:** write acceptance criteria and workflow rules before implementation.

Do not turn a small request into a repository-wide redesign.

## 3. Required execution loop

Use the repository's Spec → Plan → Execute → Verify → Commit protocol.

### Inspect
- Confirm branch and working tree.
- Search before reading whole files.
- Identify actual code paths and affected roles.
- Check relevant docs for conflicting contracts.
- Record assumptions and unknowns.

### Plan
- Define observable behavior.
- List exact files or modules likely to change.
- Define valid and invalid paths.
- Define authorization and data invariants.
- Specify tests and visual evidence.
- Keep the task small enough to verify in one execution cycle.

### Execute
- Make only the planned changes.
- Preserve current contracts unless a deliberate contract change is part of the task.
- Avoid unrelated refactoring.
- Do not create fake backend data or inert buttons.
- Update documentation when the product contract changes.

### Verify
- Run focused tests, then relevant regression tests.
- Exercise the real browser workflow when a UI changes.
- Capture screenshots for visual changes.
- Inspect logs and network failures.
- Verify wrong-role and wrong-owner cases for protected data.
- Review the final diff.

### Commit and report
- Commit only verified work.
- Use the repository's conventional commit format.
- Confirm the commit exists.
- Report changed files, actual verification, known gaps and next dependency.

## 4. AI output quality bar

An acceptable implementation must be:
- Correct against the agreed product behavior.
- Secure on the server.
- Consistent with database ownership and transaction rules.
- Understandable to a future maintainer.
- Usable on mobile and desktop.
- Accessible by keyboard and assistive technology.
- Integrated with existing APIs and data.
- Covered by tests that prove actual behavior.
- Documented where contracts changed.

The following are unacceptable:
- A screenshot-only prototype presented as a working feature.
- Hardcoded arrays presented as database data.
- Success toasts shown before an API succeeds.
- Fake report files, fake tracking activity or fake metrics.
- New roles or business rules invented by the agent.
- A new framework or paid service with no justification.
- Broad rewrites that break working features.
- Claims of tests, screenshots, audit or deployment that were not executed.
- Silent removal of existing functionality.

## 5. Prompting pattern for fewer, better prompts

Prompts should identify the goal and constraints, not re-explain the entire codebase. The handbook is the shared context.

A good task request supplies:
- One user-visible outcome.
- The relevant role and workflow.
- The specific scope.
- What must not change.
- Acceptance conditions.
- Required test and evidence.
- Whether the agent may modify backend, database or dependencies.

For a broad feature, ask the agent to inspect and produce a scoped plan before implementation. For a well-understood small change, combine implementation and verification in one focused task. Avoid a giant “build the whole platform” request: it creates too many simultaneous assumptions and makes failures difficult to isolate.

## 6. Stop conditions

Stop and report a blocker instead of guessing when:
- Existing code and the product rule conflict.
- The correct permission boundary is unclear.
- A database migration could destroy or misinterpret real data.
- A scientific threshold or recommendation lacks qualified approval.
- A paid or external integration requires credentials/consent that are not available.
- The UI would make a promise the operations team cannot fulfill.
- A requested change would weaken an existing security control.

Do not ask the user to re-provide information already present in the repository or handbook. Ask only for a decision that cannot be resolved from evidence.

## 7. Completion report format

Every implementation report must state:
1. User outcome delivered.
2. Actual files changed.
3. Backend/API/database impact.
4. Permission and privacy impact.
5. Tests and commands executed, with exact results.
6. Browser/viewport evidence, if UI changed.
7. Known limitations or unverified behavior.
8. Commit reference, if committed.

Never hide a failing test inside a large passing total. Never use an old report as fresh verification.
