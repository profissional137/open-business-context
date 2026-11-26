# Conceptual architecture proposal

**Status:** early proposal. No components described here are implemented.

## Design goals

Support self-hosted operation, clear data ownership, modular evolution, portable records, and controlled integrations. Keep core domain behavior independent from optional external providers.

## Proposed modules

1. **Domain core:** business entities, relationships, interactions, and knowledge references with provenance and lifecycle rules.
2. **Application services and API:** validated use cases exposed through documented, versioned interfaces.
3. **Identity and policy:** authentication, role and resource permissions, action scopes, and authorization decisions.
4. **Agent gateway:** a bounded MCP adapter that maps a small, explicit set of tools to application services.
5. **Integration adapters:** optional connectors isolated from core workflows and granted only the scopes they need.
6. **Audit and operations:** attributable activity records, retention controls, health, backup, restore, and export facilities.
7. **User interface:** accessible workflows for managing records, permissions, automation, and review.

These are logical boundaries, not a selected deployment topology or technology stack.

## Trust boundaries

External agents and integrations are untrusted callers. They should not connect directly to the database. Requests should pass through authenticated application interfaces and policy checks. A self-hosted operator controls deployment and data storage, while still needing to manage host security, updates, backups, and network exposure.

## Open decisions

The project has not selected a programming language, database, tenancy model, authentication provider, hosting profile, encryption approach, MCP transport, or event system. Decisions should follow validated use cases and documented threat analysis.
