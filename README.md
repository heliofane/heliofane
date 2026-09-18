# Heliofane

Persistent Knowledge Graph Memory for AI Agents.

An MCP-native knowledge graph memory server backed by ArcadeDB. Entities, observations, and relations stored in a graph database that persists across conversations.

## Status

Heliofane is built, running, and stable. It is currently in **private beta under an invite-only arrangement**, where it is undergoing extensive evaluation for stress, stability, quality, performance, and correctness.

The software will be made public once those very high-bar quality gates are met. Until then the source code remains private; documentation, deployment guides, and project information live at [heliofane.org](https://heliofane.org).

Want in? A beta invite request form is coming shortly at [heliofane.org](https://heliofane.org) — check back, or reach out via the contact details there.

## Features

- **17 MCP Tools + 5 Meta Tools** — Knowledge graph CRUD, vector + graph search, feedback, and Tier-2 document memory over standard MCP protocol
- **Hebbian Learning** — Edges strengthen with co-retrieval, decay when unused, promote L1 → L2 → L3 → LTP
- **Vector-First Recall** — Query-relative relevance gating with matched-fact rendering, labeled recency context, and temporal priming
- **Consistency Maintenance** — Observation dedup and interference handling at write time
- **Consolidation Daemon** — Sleep/wake state machine for decay, pruning, promotion, clustering, fact extraction, and LLM compression with archive tiering
- **Query-Scoped Feedback** — Rate facts globally or per-query; recall honors both
- **Prometheus Metrics** — Full pipeline visibility (gates, tiers, compression classes, daemon state machine)
- **Zero Dependencies** — Pure PHP 8.4+, no Composer packages
- **ArcadeDB Backend** — Multi-model graph database with SQL interface and vector indexes

## License

BSD 2-Clause + Commons Clause. See [LICENSE](LICENSE) for details.

Commercial licensing: daniel@morante.net
