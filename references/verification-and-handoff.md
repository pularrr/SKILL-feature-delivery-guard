# Verification and handoff checklist

Select checks based on the changed behavior, affected interfaces, and project conventions. Use a representative environment with approved test data. Share evidence across gates when it proves the required outcomes on the applicable candidate.

| Change | Feature checks | System integration or acceptance checks |
| --- | --- | --- |
| UI | User-visible state, input validation, accessibility where affected | Representative browser journey with the backend, including a relevant error or recovery path |
| API | Request validation, response and error contract | Real consumer/provider compatibility, authorization and resulting state |
| Persistence or migration | Transformation rules and relevant invalid inputs | Representative existing data, consistency, rerun behavior and recovery where required |
| Background work | Handler outcomes, retry policy and idempotency | Producer through queue, worker and visible result, including relevant partial failure |
| AI/Agent | Parsing, routing and deterministic regression checks | Real model and relevant services, semantic result and resulting state. See [AI verification](ai-verification.md). |

For acceptance, compare observed behavior with the requirement criteria. Check the test runner selected and completed the intended tests. A build, open port, or zero-test run cannot establish behavioral acceptance. Label controlled dependencies, and record the exact boundary when a required real path cannot run.

Include the deliverables that apply to the request.

- Change summary, affected scope, and candidate revision or artifact.
- Usage and verification instructions with reproducible commands or user journeys.
- Configuration names and prerequisites, with secret values kept in the authorized secret store.
- Release, migration, recovery, and rollback instructions where the change requires them.
- Acceptance evidence, known limitations, unresolved decisions, and follow-up owners.

Confirm each referenced item exists, matches the candidate, and can be shared with its intended audience. Keep sensitive data and developer diagnostics out of user-facing handoff material.
