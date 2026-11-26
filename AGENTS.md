# Guidance for coding agents

This repository is currently a documentation and discovery project. Do not imply that product code, services, integrations, tests, or deployments exist unless they are present and verified.

## Working rules

- Read the README, roadmap, and relevant architecture or security documents before proposing changes.
- Keep changes within the user's requested scope. Do not access or modify unrelated repositories, services, accounts, or deployments.
- Never copy proprietary code, private data, credentials, or operational details from another project.
- Do not add dependencies, run installers, access production systems, publish releases, or deploy unless explicitly requested.
- Do not create, expose, or commit secrets. Treat all repository content as public. Use synthetic examples and placeholders that cannot authenticate.
- Do not place real records or local data in fixtures, logs, screenshots, examples, or documentation.
- Preserve bilingual README content and update linked documentation when its claims change.
- Distinguish implemented behavior from proposals, planned work, and assumptions.

## Security and agent operations

For any future change involving agent access, identify the authenticated principal, authorized resources and actions, policy enforcement point, human approval requirements, audit fields, and denial behavior. Do not treat prompt instructions as authorization. External side effects must remain within the explicitly authorized scope.

For credential handling, prefer documented secret stores or environment injection at runtime. Keep local environment files, keys, certificates, database files, backups, uploads, and logs out of version control. Never print secret values.

## Review

Before finishing, inspect the changed files for unsupported implementation claims, sensitive data, broken relative links, and changes outside scope. Report what was changed and what remains conceptual. Do not claim tests passed unless they were actually run.
