# Security model proposal

**Status:** design principles only. There is no implemented security control or completed security assessment.

## Assets and actors

Potential assets include contact records, relationship history, internal knowledge, credentials, permission configuration, and audit records. Potential actors include owners, staff, service accounts, integrations, and AI agents. The eventual threat model must also account for compromised hosts, stolen sessions, malicious input, misconfigured deployments, and overbroad agent tools.

## Required control objectives

- Authenticate each human, service, and agent principal.
- Authorize each operation by principal, action, resource, and applicable context.
- Deny by default and avoid implicit access inheritance.
- Keep agents behind an application policy boundary; do not grant direct database access.
- Require human confirmation for consequential or externally visible actions where policy calls for it.
- Record actor, action, target reference, decision, timestamp, and correlation identifier in an audit trail without copying unnecessary sensitive payloads.
- Define retention, access, export, deletion, and backup behavior for audit data.
- Protect secrets through runtime injection or an appropriate secret store, with rotation and least privilege.
- Document network exposure, updates, backup protection, and restore procedures for self-hosted operators.

## Agent operation lifecycle

A future agent request should be authenticated, mapped to a principal, validated against an allow-listed operation, checked by policy against the target resource, and either denied or executed through an application service. The decision and result should be auditable. A denied request must not partially apply changes. Human review requirements must be explicit for each operation class.

## Unresolved work

Specify threat actors and trust assumptions, data classification, cryptographic requirements, session lifecycle, policy administration, audit integrity, incident response, and abuse testing before real data is stored or agent access is enabled.
