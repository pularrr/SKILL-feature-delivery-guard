# AI and Agent verification

Define success through observable semantics and product behavior. Specify what the response or action must achieve, what evidence it must use, and what side effects are permitted. Use representative inputs and evaluate required facts, provenance, and state. Exact wording is a criterion only where the product contract requires it.

Use fixtures for deterministic parser, router, and recovery checks. For acceptance of a required AI journey, exercise the configured real model and the relevant real tools, retrieval, persistence, and delivery surface. Verify the input reaches the intended components, the result is understandable, and any required data or action is persisted or approved correctly. Record the model or deployment and relevant settings where available and appropriate.

Select applicable negative cases such as empty retrieval, malformed model output, provider or tool failure, timeout, cancellation, retry, or a denied action. Verify the visible recovery path and resulting state, especially when retry may duplicate an action. Use controlled failures when appropriate and label their scope. If a required service is unavailable, record which real behavior remains unverified and resume that check after access returns.

Generalize user feedback through intent handling, validation, routing, or recovery. Keep durable product rules grounded in the actual requirements. Preserve technical details in authorized diagnostic surfaces. In the product UI, show the meaningful action, result, and recovery option. Keep raw prompts, tool payloads, stack traces, credentials, and sensitive diagnostic content out of user-facing surfaces and shared evidence.
