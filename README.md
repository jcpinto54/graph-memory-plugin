# graph-memory

A long-term personal memory for coding agents, kept in a [Graphiti](https://github.com/getzep/graphiti)
knowledge graph. One install brings both the skill and the connection to the memory server.

## Install in Claude Code

    claude plugin marketplace add jcpinto54/graph-memory-plugin
    claude plugin install graph-memory@graph-memory

Restart open sessions, then sign in once per machine:

    claude mcp login plugin:graph-memory:memory

## What is in it

- `skills/memory/SKILL.md` is the whole behaviour: how to recall, how to write a fact, how to
  record a change so the old fact ends, and what never goes in. It follows the Agent Skills
  format, so any harness that reads skills can use it.
- `.mcp.json` connects to a stock Graphiti MCP server. The default address is the author's own
  server, which asks for a GitHub sign-in and accepts only the author's account.

## Using your own server

Run a Graphiti MCP server and set `GRAPH_MEMORY_URL` to its address before starting Claude Code:

    export GRAPH_MEMORY_URL=http://localhost:8000/mcp

In another harness, copy `skills/memory/` into its skills folder and register the MCP server
under any name.
