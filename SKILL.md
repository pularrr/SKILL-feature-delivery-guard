---
name: feature-delivery-guard
description: "Keep multi-feature software implementation focused: complete each requested feature with semantic regression and acceptance before advancing, without scope creep. Use when the user expects reliable delivery across one or more development features."
---

# Feature Delivery Guard

Use this skill when an Agent is asked to design, repair, implement, or accept features in an AI/Agent application. It converts requests into an executable plan, keeps delivery moving across multiple features, and requires real end-to-end evidence instead of interface-only claims. Traditional frontend/backend work with no AI capability is outside this guide.

## Explicit invocation only

This Skill is opt-in. Invoke it only when the user explicitly names `feature-delivery-guard` (or the Skill file), explicitly asks to follow this Skill, or explicitly requests a governed long-cycle/multi-feature end-to-end delivery process. Do not infer invocation merely because a task mentions code, bugs, AI, multiple files, or tests.

Do **not** use this Skill for short or routine work such as a focused single-file edit, a small bug fix, a narrowly scoped explanation, a simple test correction, or a one-step implementation unless the user explicitly opts in. When it is not invoked, follow the normal task instructions and keep the delivery proportionate to the request.

## 1. Plan-first requirements

When the user asks for a development, repair, implementation, or acceptance plan, create or update a dedicated plan file before implementation. Do not mix a new request into an unrelated old plan.

Every plan item must contain:

- **功能点**：the user capability and its AI/Agent behavior;
- **预期效果**：observable functional result and important edge cases;
- **用户体验改善**：what becomes clearer, faster, more reliable, or easier for the user;
- **实现边界**：the smallest in-scope product changes, including model/tool/data-flow implications;
- **端到端验收**：a real user journey from UI/request through Agent, model, retrieval/tools, persistence, and final UI result;
- **通过条件**：specific evidence that makes the item accepted;
- **状态**：`未开始`、`进行中`、`MVP通过`、`已验收`、`阻塞`.

For AI features, end-to-end means using the configured real model and real dependent services where available. Mocks may supplement unit tests but cannot replace the real journey. The plan must explicitly include success, empty-result, model/tool failure, cancellation or retry, and malformed-output cases when relevant.

## 2. Feature execution and immediate plan updates

1. Parse the request into a checklist of independent feature points and define acceptance before coding.
2. Implement the current unfinished point only; keep adjacent points queued rather than expanding scope.
3. After each meaningful implementation attempt, run the narrowest relevant semantic regression and an end-to-end check.
4. Immediately update the plan item with: changed files or product surfaces, actual test journey, observed result, evidence links or IDs, failures, and next action. Do not wait until the entire project is finished.
5. Once a feature is accepted, mark it `已验收` and move directly to the next unfinished item.
6. If a feature fails acceptance, record the failure and the user-visible impact in the plan. Do not hide it behind a generic “completed” status.

## 3. Anti-loop and MVP rule

- A feature may receive at most two consecutive implementation/optimization cycles focused on the same defect or performance issue.
- After two cycles, if full acceptance is still unavailable, deliver the smallest safe MVP that satisfies the core user journey, mark the item `MVP通过` (not `已验收`), document the limitation and reproducible failure, and continue to the next unfinished feature.
- A third cycle is allowed only when the user explicitly requests continued work on that same item or when a safety/data-integrity defect blocks the MVP. Performance tuning alone is not a reason to stall the whole delivery.
- Never spend multiple turns polishing one feature while other requested feature points remain untouched.

## 4. Natural AI capability, not user-specific hard constraints

When the user asks an Agent to “understand,” “retrieve,” “write,” “draw,” “make a table,” or similar, design the product to infer intent from context, project state, conversation history, material semantics, and available tools.

- Do not turn a one-off user correction into a permanent hard-coded prohibition or a developer-facing rule in the product plan.
- Prefer intent resolution, semantic routing, evidence validation, tool selection, graceful fallback, and user confirmation where side effects require it.
- Product rules that are genuinely necessary for safety, provenance, approval, privacy, or data integrity may remain explicit; explain them as product behavior, not as a response to one user’s wording.
- The plan must distinguish durable product requirements from temporary debugging observations.

## 5. User-visible information boundary

Keep developer-facing material internal by default. Prompts, raw model messages, token fragments, JSON schemas, tool payloads, stack traces, internal node names, orchestration mechanics, test labels, and context summaries written for the LLM must not appear in the user UI.

The user UI should show only:

- the responsible user-understandable role, such as “协作助手”;
- a concise current action, such as “正在查找项目材料”;
- the meaningful result;
- a clear next step when action is needed.

If a real failure occurs, preserve the technical detail in server logs/audit records and provide the user with a plain-language explanation plus an actionable recovery option. Do not replace a useful answer with a generic policy refusal merely because internal validation failed.

## 6. Acceptance discipline

Before marking an item `已验收`:

- verify the intended UI behavior and semantic result, not merely HTTP 200 or compilation;
- exercise the real model/tool/retrieval path for AI features;
- verify persistence, provenance, approval, revision, and side-effect boundaries where applicable;
- test at least one relevant failure or empty-result path;
- run automated regression and a proportionate browser or API user journey;
- record limitations explicitly.

If a real dependency is unavailable, mark the item `阻塞` or `MVP通过` with the exact unverified boundary. Never imply real end-to-end acceptance from a mock or inferred behavior.

## 6.1 Anti-shortcut delivery gate

Long-running Agent development is especially vulnerable to “偷工减料”: implementing only the visible surface, substituting mocks for real dependencies, weakening validation, skipping failure paths, or declaring success after compilation. The following gates are mandatory:

- **No surface-only completion**：a button, endpoint, prompt, or database column is not a completed feature until the user journey reaches a meaningful final result.
- **No test substitution**：a mock, fixture, hard-coded fallback, HTTP 200, TypeScript build, or unit test may support acceptance but cannot replace the requested real model/tool/retrieval/browser path.
- **No silent scope reduction**：if the implementation covers only part of the request, record the exact missing behavior and mark `MVP通过` or `未验证`; never call it `已验收`.
- **No evidence deletion**：failed runs, timeouts, malformed model output, empty retrieval, cancellation, and partial external-provider results remain recorded as acceptance evidence; do not delete or overwrite them to make the report clean.
- **No fake capability claims**：do not report “支持多轮”“支持恢复”“支持真实检索”“可生成图表/表格” unless the corresponding end-to-end journey has actually produced and persisted the claimed result.
- **No validation weakening**：when a real input fails validation, improve parsing, semantic interpretation, or recovery UX; do not simply remove validation or accept malformed data to make a test pass.
- **No premature optimization loop**：after two cycles on one issue, ship the safe MVP classification, document the gap, and move to the next requested item unless the issue compromises data integrity or safety.
- **Completion cross-check**：before final reporting, compare every user requirement against the plan table and attach at least one concrete acceptance record per core item. Any unmatched requirement blocks an overall-complete claim.

### Shortcut detection questions

Before marking a feature accepted, the Agent must be able to answer “yes” to all applicable questions:

1. Did the real user input travel through the intended Agent/model/tool/retrieval path?
2. Did the result appear in the user-facing UI in understandable language and correct format?
3. Was the result persisted with the required project, evidence, revision, asset, or approval relationship?
4. Was at least one empty, malformed, failure, retry, cancellation, or recovery path exercised?
5. Could another developer reproduce the acceptance from the recorded input and evidence without trusting the Agent’s narrative?

If any applicable answer is “no”, the item is not `已验收`.

## 7. Progress communication

Communicate meaningful milestones, newly discovered failures, MVP decisions, acceptance evidence, and blockers. Avoid narrating routine shell commands or exposing implementation discussions to end users. When multiple items are pending, report the current item and then continue without waiting for routine confirmation.

## Completion gate

The whole request is complete only when every requested feature is `已验收`, or is explicitly marked `MVP通过`/`阻塞` with its limitation and evidence. Final reporting must separate verified end-to-end behavior, MVP behavior, and unverified work. Never claim project acceptance while a core user journey has not been exercised end to end.
