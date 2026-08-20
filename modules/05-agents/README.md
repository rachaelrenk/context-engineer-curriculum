# Lab 5: Build an Agent That Uses Your MCP Server

## Objective

Wire up a simple agent loop that calls the MCP server built in Module 4, with an explicit stopping condition — making the autonomy risks named in the module (unintended actions, recursive loops, excessive autonomy) concrete rather than abstract.

## Instructions

1. Build a minimal agent loop (using the Claude Agent SDK, OpenAI Agents SDK, or a hand-rolled loop calling the API directly) that can call your Module 4 MCP server's tools.
2. Give it a real, multi-step documentation task — e.g. "answer this user question, searching the docs as many times as needed, and tell me which pages you used."
3. Add an explicit stopping condition: a max iteration count, or a clear terminal state the agent must reach.
4. Deliberately test a case likely to cause looping or wasted tool calls (e.g. an ambiguous or unanswerable question) and observe what happens.
5. Note what you'd add to prevent that from happening in production.

## Deliverables

- Agent code in this folder
- A transcript of at least one successful multi-step run and one run that hit your stopping condition
- `failure-notes.md`: what happened in step 4 and what you'd change

## Reflection Questions

- What did your stopping condition actually prevent — and what would have happened without it?
- Where's the line, in your agent, between "the model deciding what to do next" and "code deciding what to do next"? Was that line where you expected?
- This lab is what Module 6's tracing and observability tooling will be built to watch — what would you most want visibility into if this agent were running unattended?
