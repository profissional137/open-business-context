# Contributing

Thank you for considering a contribution to Open Business Context. This is an early-stage project. Documentation, requirements, threat-model questions, and architecture proposals are useful contributions while the implementation scope is being defined.

## Before you contribute

1. Read the project [README](README.md), [principles](docs/architecture/overview.md), and [roadmap](ROADMAP.md).
2. Search existing issues and pull requests before opening a new one.
3. For a substantial change, open an issue or discussion first so its scope and assumptions can be reviewed.
4. Never include credentials, personal information, customer data, production exports, or other private material.

## Contribution expectations

- Explain the problem and the intended outcome.
- Keep proposals focused and document relevant tradeoffs.
- Do not claim an integration or capability exists unless it is implemented and verifiable.
- Preserve privacy, portability, accessibility, and granular authorization as design constraints.
- For agent-related changes, describe the caller identity, permission checks, data scope, audit event, and failure behavior.
- Avoid adding dependencies or selecting infrastructure without a documented need and review.

## Pull requests

A pull request should include a concise summary, rationale, relevant issue links, and documentation updates. For code changes, include appropriate verification steps and disclose any known limitations. Do not include secrets in examples; use clearly fake placeholders.

Submitting a contribution does not transfer ownership of your work. Contributions are offered under the repository's Apache-2.0 license. By submitting, you confirm you have the right to contribute the material under that license.

## Discussing vulnerabilities

Do not report vulnerabilities in public issues. Follow [SECURITY.md](SECURITY.md).
