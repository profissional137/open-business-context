# Data portability proposal

**Status:** intended design direction. Export and import functions do not exist yet.

Data owners should be able to obtain a complete, documented copy of their records in a stable format, including relationships, provenance, timestamps, and references between records. The format should be versioned and machine-readable, with a human-readable inventory and clear treatment of attachments.

A future export specification should define:

- Included record types and fields, including which derived values are omitted.
- Stable identifiers and relationship preservation.
- Encoding, date/time conventions, schema version, and attachment manifests.
- Handling of redacted, deleted, and retention-limited records.
- Integrity checks and safe transport for sensitive exports.
- Import validation, conflict handling, and migration between schema versions.

Portability also includes a practical exit path. Operators should be able to restore from backups, migrate to another compatible system, and delete hosted copies according to documented policy. No export format or compatibility guarantee has been established yet.
