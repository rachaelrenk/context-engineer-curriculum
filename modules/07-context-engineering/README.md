# Lab 7: Build the Context Assembly Engine

## Objective

Bring together the RAG system (Module 3), MCP server (Module 4), and agent (Module 5) into one system that assembles context from all three sources coherently — with an explicit instruction hierarchy and at least one deliberate defense against untrusted content.

## Instructions

1. Combine your existing components into a single system: the agent should be able to retrieve from the RAG index *and* call MCP tools within the same task.
2. Define an explicit instruction hierarchy: decide, in writing, how the system should prioritize the system prompt vs. user input vs. retrieved/tool content when they conflict.
3. Add at least one concrete defense against untrusted content entering the context — e.g., clearly delineating retrieved/tool output from trusted instructions (tags, structured fields), and testing that the model doesn't follow an instruction embedded inside a retrieved document.
4. Test for context rot: run a task with a small amount of context, then the same type of task with much more context stuffed in. Compare quality.

## Deliverables

- Working combined system in this folder (or linked from here)
- `instruction-hierarchy.md`: your written priority rules
- A test case demonstrating your untrusted-content defense working (e.g. a "poisoned" doc that tries to inject an instruction, and proof the agent didn't follow it)
- Notes from the context rot comparison in step 4

## Reflection Questions

- What did you learn by trying to actually break your own instruction hierarchy?
- Where did context assembly choices (what to include, what to leave out) matter more than anything about the model itself?
- How would you explain "context engineering" vs. "prompt engineering" to someone using only this lab as evidence?
