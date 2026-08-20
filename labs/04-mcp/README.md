# Lab 4: Build a Minimal MCP Server

## Objective

Build a small MCP server that exposes real tools against your own documentation (ideally the same corpus from Module 3), and connect it to an MCP-compatible client end-to-end.

## Instructions

1. Follow the official [Build Servers quickstart](https://modelcontextprotocol.io/docs/develop/build-server) to scaffold a minimal server.
2. Expose at least two tools, e.g.:
   - `search_docs(query)` — semantic or keyword search over your corpus
   - `get_page(title)` — fetch a specific doc by title/ID
3. Connect the server to Claude Desktop or another MCP-compatible client and verify both tools work from a real conversation.
4. Read the official [Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) page and add at least one concrete safeguard to your server (e.g. restricting what paths/queries it will accept, or scoping what data a tool can return).

## Deliverables

- Server code in this folder (or linked from here)
- A short transcript or screenshot showing the connected client successfully calling both tools
- `security-notes.md`: the safeguard you added and why

## Reflection Questions

- What's the actual trust boundary in your server — what could a malicious or malformed request do if you hadn't added your safeguard?
- Where does authentication/authorization become necessary here, even for a toy server, if this were exposed beyond your own machine?
- How would you explain, in one or two sentences, what MCP adds here that a direct function call wouldn't?
