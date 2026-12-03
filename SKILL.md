---
name: feature-delivery-guard
description: Guide an explicitly requested software delivery from requirement clarification through planning, implementation, testing, acceptance, and handoff. Track requirements to evidence and apply AI-specific checks when relevant.
---

# Feature Delivery Guard

Use this skill when the user explicitly names it or asks to follow it. It applies to software delivery across product domains. Match the depth of the workflow to the change and the user's authorized scope. If the user asks for review, planning, or acceptance only, execute that scope and record the remaining stages.

## Start from the project

- Read the request, repository instructions, related work items, existing behavior, and relevant test and release conventions. Use the team's tracker, plan, or pull request as the working record when available. Keep a small change in one checklist. For work spanning sessions, maintain a durable record in the project's customary location. See [the tracking template](references/tracking-template.md).
- Identify the normal entry points, available environments and fixtures, test commands, acceptance owner, and required deliverables. Where a project convention is missing, choose a reversible default and record it. Use existing permissions for work in scope and follow the team's authorization process for consequential actions.
- Give each requirement a stable identifier or reuse its tracker ID. Map requirements to work items, observable acceptance criteria, evidence, and deliverables. Update the record when a meaningful result, decision, or blocker occurs. When resuming, start from the latest record, confirm the candidate and open dependencies, and continue from the first outstanding action.

## Delivery workflow

### 1. Clarify requirements

Identify the intended users, business outcome, current workflow, in-scope behavior, exclusions, and relevant constraints. Translate requests into observable outcomes, including applicable failure and recovery paths. Record the source, assumptions, and open questions. Ask focused questions when an answer materially changes scope, acceptance, risk, or an irreversible decision. Continue independent work while waiting.

Proceed with confirmed criteria or documented reversible assumptions for the work at hand. Keep affected work pending while a material decision remains unresolved.

### 2. Decompose and plan

Split work into deliverable slices with stable IDs, dependencies, intended user outcomes, implementation boundaries, and verification methods. Identify milestones when the work spans separately reviewable outcomes. Sequence shared prerequisites and prioritize a small representative user journey early.

Before implementation, map every required criterion to a work item and verification method. Identify which checks belong at the feature, system integration, and acceptance levels, and who can approve any required business sign-off. Reuse existing test and CI commands. Record which stages can share a run and why any check is inapplicable.

### 3. Implement and test features

Implement in dependency order through the normal entry points. First verify observable feature behavior and relevant regression, boundary, failure, and recovery cases. Use focused checks with controlled dependencies where appropriate. Preserve existing callers' behavior outside the agreed scope and address the underlying cause when incorporating user feedback.

After each meaningful attempt, record the change, observed results, defects, and next action. Move independent work forward when a check is blocked. Keep any required real dependency verification open until it runs.

### 4. Test system integration

Verify how changed components and dependencies work together in a representative environment. Check applicable contracts, authorization, data and state transitions, persistence, side effects, retries, and partial failures. Exercise a representative cross-component journey and observe its resulting state. Record the candidate, environment, scenario, and results. Use [the verification and handoff checklist](references/verification-and-handoff.md) for domain-specific checks and [the AI guidance](references/ai-verification.md) for AI/Agent behavior.

Proceed when required integrated journeys pass. Keep failed and blocked checks visible and continue unaffected work.

### 5. Accept the milestone

Review the milestone's required criteria against feature and integration evidence. Demonstrate the representative user journeys and surface deviations and their user impact. Reuse valid evidence. Record the acceptance decision, its scope, and the responsible reviewer when sign-off is required. Technical evidence can support a pending decision. An approved partial delivery must identify its accepted scope, deferred requirements, owners, and conditions for follow-up.

### 6. Accept the complete delivery

Identify the candidate revision or artifact and reconcile every required criterion with the latest agreed scope. Verify critical end-to-end journeys and regressions across milestones. Reuse prior evidence when intervening changes leave it applicable to the candidate. Rerun affected checks and record any unresolved failures, omitted scope, and pending decisions.

Record overall acceptance only when all remaining required criteria have applicable passing evidence and applicable sign-off is recorded. A scope change requires authorization from the responsible decision-maker and a traceable update to the criteria.

### 7. Prepare handoff and close

Assemble the requested deliverables and the applicable usage, verification, release, configuration, migration, and recovery material. Check links, artifact versions, and instructions against the accepted candidate. Record outstanding work with an owner or required decision-maker, user impact, and the condition for resuming. Publish or deploy only when authorized and record the observed outcome separately from readiness.

Report what was delivered, what was verified and where, acceptance and handoff status, and any remaining action. Close the full delivery once overall acceptance, required handoff items, and any in-scope release work are complete.

## Handle changes and setbacks

- Track implementation, verification, and acceptance independently. Keep passed, failed, blocked, skipped, and unrun checks distinct. Record applicability for stages and checks that do not apply. A test command must exercise the intended scenario and observe its expected result. Keep failed attempts for traceability.
- Route problems to the point that owns the decision. Return to clarification for ambiguous criteria, planning for broken dependencies, implementation for feature defects, and integration for cross-component failures. For an unavailable prerequisite, record the affected check and what will unblock it.
- After two consecutive attempts on the same issue, reassess the diagnosis, evidence, and cost. Choose a different hypothesis, continue independent work, or request a scope decision when warranted. This checkpoint does not grant permission to relax a criterion or approve an MVP.
- On confirmed changes to scope or design, preserve the previous decision, update affected requirements and work items, identify evidence made stale, and reopen the affected checks and acceptance decisions. Carry forward evidence for unaffected criteria.
- For small changes, combine execution and reviews when the same evidence supports them. For higher-risk changes, keep distinct checkpoints where they catch different failures. Use the project tracker and existing reporting surfaces to avoid duplicate status records.
