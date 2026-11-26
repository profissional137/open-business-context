# Roadmap

This roadmap describes areas for investigation and sequencing. It is not a delivery promise. No product capabilities listed below should be read as implemented.

## 0. Foundation and discovery (current)

- Establish project purpose, principles, contribution and security guidance.
- Gather use cases for relationship management and organizational knowledge.
- Identify data ownership, tenancy, retention, and portability requirements.
- Define threat assumptions for self-hosted deployments and AI agent access.
- Compare technology options without prematurely binding the project to a stack.

## 1. Domain and interface design

- Model people, organizations, relationships, interactions, and knowledge with explicit provenance.
- Specify stable, documented APIs and versioning expectations.
- Define permissions, roles, consent, retention, deletion, and audit requirements.
- Define accessible interaction and localization requirements.

## 2. Minimal self-hosted foundation

- Select an implementation stack through documented decision records.
- Establish a minimal deployable service and operational configuration.
- Add data backup, restore, export, migration, and deletion workflows.
- Add security review, dependency management, and verification practices.

## 3. Controlled automation and MCP

- Define the MCP integration boundary, supported operations, and authentication model.
- Enforce least privilege and explicit resource/action scopes.
- Add human confirmation for consequential actions where appropriate.
- Record attributable, tamper-evident audit events while minimizing sensitive content.

## 4. Integrations and maturity

- Evaluate external connectors and event-driven automation.
- Document extension points and compatibility expectations.
- Conduct accessibility, security, privacy, and portability reviews.
- Publish stable releases only when implementation and operational guidance support them.

Progress through these stages depends on validated requirements, available maintainers, and review. Timelines and completion dates are intentionally unspecified.
