# Open Business Context

**English** | [Português](#open-business-context-português)

Open Business Context is an early-stage open source initiative to explore a self-hosted foundation for business relationships and organizational knowledge. Its long-term direction includes privacy-preserving automation and interoperability with the Model Context Protocol (MCP), so people may connect Claude and other AI agents under explicit, reviewable access controls.

This repository currently contains project documentation and an initial architecture proposal. **The CRM, MCP server, integrations, and other product capabilities are not implemented.** No user base, deployment, performance, or adoption claims are made.

## Purpose

Business relationship data and organizational knowledge should remain portable and under the control of the organization that creates them. The project is intended to investigate a modular system that can be operated on infrastructure chosen by its owner and connected to external tools through documented, permission-aware interfaces.

## Proposed technology direction

The architecture is conceptual and open to revision. It separates a domain core and stable APIs from deployment adapters and optional integrations. An MCP adapter is proposed as a controlled interface for agents. A policy boundary should mediate every agent action, and an audit record should make those operations reviewable. No implementation language, database, hosting provider, or MCP transport has been selected.

See [the architecture proposal](docs/architecture/overview.md) and [the agent boundary](docs/mcp/agent-boundary.md).

## Principles

- **Interoperability:** documented APIs and standards-based integration points.
- **Privacy:** minimize collection and disclose data flows and retention.
- **Data portability:** provide documented export formats and a path away from the system.
- **Accessibility:** make core workflows perceivable and operable by people with diverse abilities.
- **Granular permissions:** scope access by identity, resource, action, and context.
- **Agent accountability:** authorize and audit agent operations, with human review where appropriate.

These are design commitments, not claims about delivered functionality.

## Current stage

**Stage: project foundation and discovery.** This repository establishes principles, a conceptual architecture, contribution guidance, and a roadmap. The next work is to validate requirements and threat assumptions before selecting implementation technologies. See [ROADMAP.md](ROADMAP.md).

## Documentation

- [Documentation index](docs/README.md)
- [Conceptual architecture](docs/architecture/overview.md)
- [Security model proposal](docs/security/security-model.md)
- [Data portability proposal](docs/data/portability.md)
- [MCP agent boundary proposal](docs/mcp/agent-boundary.md)

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a contribution. Please report suspected vulnerabilities through GitHub's private vulnerability reporting feature when available; see [SECURITY.md](SECURITY.md). Do not publish credentials, personal data, customer records, or private operational details in issues or pull requests.

## License

Licensed under the [Apache License 2.0](LICENSE).
