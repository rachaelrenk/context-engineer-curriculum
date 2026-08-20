# Lab 6: Instrument and Evaluate Your Agent

## Objective

Add offline evaluation and basic tracing to the Module 5 agent, so you can answer two questions with evidence rather than a gut feeling: "did this change make things better or worse?" and "did this agent ever do something it shouldn't have?"

## Instructions

**Offline evaluation**
1. Build a small golden dataset: 5–10 representative queries against your documentation corpus, each with an expected answer or explicit grading criteria.
2. Run the full set against your Module 5 agent and record pass/fail (or a graded score) per query.
3. Make one deliberate change (a prompt tweak, a different retrieval setting) and re-run the same set. Confirm you can now detect a regression, not just a vibe.

**Tracing**
4. Add basic structured logging to the agent loop: every tool call, its arguments, and its result.
5. Use the trace log to answer: did the agent ever call the wrong tool, loop, or take more steps than necessary on any of your test queries?

## Deliverables

- Your golden dataset and grading criteria (`eval-set.md` or similar)
- Before/after results from the deliberate change in step 3
- A sample trace log from step 4–5, with any anomalies flagged

## Reflection Questions

- Did your offline eval set actually catch the regression you introduced? If not, what was missing from it?
- What did tracing surface that you wouldn't have noticed just by reading the final answers?
- If this agent were in production, what would you want production monitoring to alert you about, versus what's fine to just review later?
