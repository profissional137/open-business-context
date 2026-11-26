# MCP agent boundary proposal

**Status:** proposed integration boundary. No MCP server, tools, or agent integration is implemented.

MCP is intended as an interoperability interface, not as an authorization system by itself. Any future MCP server should call application services through a policy enforcement point. It should not expose database queries or unrestricted shell, filesystem, or network access.

## Design requirements

- Authenticate the connected client and bind requests to a distinct principal.
- Publish only documented, purpose-specific tools.
- Validate input and authorize every action against the principal's current resource and action scopes.
- Return the minimum data needed for the requested task.
- Require explicit confirmation for consequential changes, external communications, or bulk operations when configured by policy.
- Audit authorization decisions and outcomes with actor, tool, target reference, time, and correlation ID.
- Make revocation, expiry, rate limiting, and tool disablement operationally available.
- Fail closed when identity, policy, or audit requirements cannot be satisfied.
- Keep prompts and agent output separate from trusted policy and application instructions.

Compatibility with Claude and other clients depends on future implementation and the MCP specification version adopted. No compatibility claim is made today.
