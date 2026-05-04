# Heliofane

Persistent Knowledge Graph Memory for AI Agents.

An MCP-native knowledge graph memory server backed by ArcadeDB. Entities, observations, and relations stored in a graph database that persists across conversations.

## Status

Heliofane is in active development. The source code will be published here when:

1. The software is fully tested and stable
2. Core features are complete
3. The commercial SaaS offering is operational

In the meantime, visit [heliofane.org](https://heliofane.org) for documentation, deployment guides, and project information.

## Features

- **12 MCP Tools** — Full knowledge graph CRUD over standard MCP protocol
- **Hebbian Learning** — Edges strengthen with co-retrieval, decay when unused
- **Temporal Validity** — Observations with validFrom/validTo timestamps
- **Consolidation Daemon** — Sleep/wake state machine for memory maintenance
- **Zero Dependencies** — Pure PHP 8.3+, no Composer packages
- **ArcadeDB Backend** — Multi-model graph database with SQL interface

## License

BSD 2-Clause + Commons Clause. See [LICENSE](LICENSE) for details.

Commercial licensing: daniel@morante.net
