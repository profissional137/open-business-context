# Security Policy

## Project status

Open Business Context is in its initial documentation and discovery stage. It is not a finished CRM or a security-reviewed product. The architecture documents describe intended controls, not implemented protections. Do not deploy it to store real business or personal data.

## Reporting a vulnerability

Please use GitHub's **Report a vulnerability** private reporting option in the repository Security tab when it is available. If private reporting is unavailable, contact the repository owner through the public GitHub profile and request a private channel. Do not publish exploit details, credentials, personal data, or customer information in a public issue.

Include only the information needed to understand and reproduce the report. You may redact identifiers and use synthetic data. The project has no published response-time commitment at this stage.

## Scope and responsible disclosure

Reports about this repository's own files and future code are in scope. A report about a third-party service should be directed to that service's security contact. Please allow maintainers a reasonable opportunity to assess and address a report before public disclosure. This request does not create a guarantee of a fix or a bounty.

## Secrets and sensitive data

If a secret is accidentally committed, treat it as exposed: revoke or rotate it at its issuer immediately, then notify the maintainer privately. Removing it from the latest commit does not invalidate it or erase all copies. Never submit real customer records, access tokens, private keys, passwords, session cookies, database dumps, or production logs.
