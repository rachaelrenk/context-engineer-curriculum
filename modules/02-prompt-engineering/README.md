# Lab 2: Build a Reusable Prompt Library for Documentation Tasks

## Objective

Design a small set of reusable, structured prompts for real documentation work — not one-off chat messages, but templates you (or someone forking this curriculum) could actually reuse across projects.

## Instructions

1. Pick 3–4 recurring documentation tasks you actually do (e.g. "summarize a PR into release notes," "turn engineering notes into a how-to doc," "review a doc for clarity and flag unclear sections," "generate a first-draft FAQ from a set of support tickets").
2. For each task, write a structured prompt template that includes:
   - A clear role/system framing
   - XML or otherwise structured input slots (so it's reusable, not a wall of prose)
   - At least one example (few-shot) where it meaningfully improves output quality
   - A defined output format (plain text, structured JSON, or markdown — be explicit)
3. Test each prompt against a real (or realistic) input and record the output.
4. Note where you'd add tool calling if this were wired into a live system (e.g. "fetch the PR diff automatically" instead of pasting it in).

## Deliverables

- `prompt-library.md` in this folder, with each prompt template, its example input/output, and a one-line note on when to use it.

## Reflection Questions

- Which of your prompts needed few-shot examples to work reliably, and which worked fine with just clear instructions?
- Where did structured output (vs. free text) actually make the result more useful downstream?
- If you were versioning these prompts on a team, what would you want to track about each version (model used, date, why it changed)?
