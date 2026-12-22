# gnav-kg-memory

**Version 0.1.1 · Apache-2.0 · AI-Builder MCP tool node · CPU-only**

gnav-kg-memory is a **knowledge-graph memory with sources** for agents built with the
AI-Builder **LLM-Connector**. It is packaged as an MCP (Model Context Protocol) tool node.
It can replace a generic vector memory when an agent must say where its answers come from:
every node and relation says which source supports it, and forgetting a source removes
everything that source contributed.

## Intended use

- An assistant that answers questions on a set of documents and always cites the source.
- Removing a source document on request: `forget_document` removes what that document
  contributed and keeps what other sources still support.
- It stores **knowledge from sources, never data about people**. It has no user, session
  or preference tools.

## Tools

| Tool | What it does |
| --- | --- |
| `remember_fragment` | Stores a graph fragment produced by [gnav-kg-builder](gnav-kg-builder.md). Storing the same fragment twice changes nothing |
| `remember_fact` | Stores one fact stated by a source. The source URL is required |
| `recall` | Finds remembered concepts by name. It is a lookup, not a recommendation |
| `neighbors` | Connected concepts, with the sources that support each link |
| `sources` | Every source behind a concept |
| `forget_document` | Removes what a source contributed. Elements also supported by other sources stay |
| `memory_status` | Size of the memory and the configured request limit |

Concepts stored here and concepts built by gnav-kg-builder from the same terms meet on the
same node.

## How it connects

```
[ LLM-Connector ] --McpClientOut--> McpUplink   [ gnav-kg-memory ]
                  <--McpClientIn--- McpDownlink  (AI-Builder tunnel, port 8061)
```

In the Design Studio, wire the two MCP edges between the LLM-Connector and gnav-kg-memory.
Only the tunnel port (8061) is exposed. The MCP server itself is reachable only from inside
the container. As with other AI-Builder nodes, the gRPC port has no authentication, so the
deployment must make it reachable only from the pipeline.

## Storage

| Mode | Behaviour |
| --- | --- |
| In memory (default) | Nothing persists after the container stops. The size is bounded, and a write over the budget is refused whole |
| Neo4j | Read-only unless writes are enabled. Each owner's data is kept separate, and only allowed labels and relations can be stored |

## Configuration

| Variable | Purpose |
| --- | --- |
| `KG_MEMORY_BACKEND` | `memory` (default) or `neo4j` |
| `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`, `KG_MEMORY_TENANT` | Database connection and owner (Neo4j only) |
| `KG_MEMORY_APPLY` | `true` to allow writes on Neo4j |
| `RATE_LIMIT_PER_MINUTE`, `RATE_LIMIT_PER_DAY` | Request limit for public demos. Over the limit a tool answers `rate_limited` |

## Status

Version 0.1.1 onboarded on AI-Builder on 11 December 2026 and published in the public
AI-Builder catalogue on 17 December 2026. A demo with the LLM-Connector runs on AI-Runner
since 21 December 2026.

## Licence

Apache-2.0. The MCP tunnel and its proto come unchanged from the Eclipse Graphene
tutorials. The source code is published by the end of Stage 2 (January 2027).
