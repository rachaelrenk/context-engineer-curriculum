# Lab 8: Ship the Context Assembly Engine

## Objective

Take the Module 7 capstone and add the product layer around it: a gradual rollout mechanism, a UX that doesn't leave users staring at a blank wait, and product-level success metrics — not just eval scores.

## Instructions

1. **Gate it.** Add a feature flag (a real one via a tool like PostHog, or a simple config-based stub if you don't have a flagging tool set up) that controls whether a user sees this feature.
2. **Give it a UX.** Add a visible "thinking" or loading state instead of a blank wait during multi-step agent execution. If the system fails, define what the user sees — not a raw error.
3. **Define product metrics.** Write down 2–3 metrics that would tell you whether this feature is actually helping a user, distinct from the eval scores from Module 6 (e.g. "task completed without the user re-asking," "time from question to usable answer," "user didn't abandon mid-response").
4. **Connect the layers.** Note, even hypothetically, how you'd correlate LLM-level data (cost, latency, traces from Module 6) with these product metrics — e.g. "users who complete the flow in under 3 tool calls retain better."

## Deliverables

- Your feature flag config or stub
- A short description or screenshot of the loading/failure UX
- `product-metrics.md`: your 2–3 metrics and why they're the right ones
- Your notes from step 4

## Reflection Questions

- What's the difference between "this passed my Module 6 evals" and "this is a good product feature"? Where do those two things diverge?
- If you were rolling this out gradually, what would make you pause the rollout versus push forward?
- Looking back across all 8 modules, what's the single decision (a chunking choice, an instruction hierarchy rule, a stopping condition) that had the most visible effect on whether this system actually felt trustworthy to use?
