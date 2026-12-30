# Architecture

The bridge uses public data boundaries only. It reads IAC state or an exported report and emits a versioned task contract for swarm-it. It imports sanitized result summaries instead of raw execution logs.

## Safety rules

- Human approval is required before execution.
- Research tasks use an empty `write_scope` by default.
- No credentials, prompt bodies, private paths, or raw logs are stored.
- The bridge cannot reset quotas or authorize paid pools.
- Upstream internals and databases are never imported directly.

## Ownership model

The bridge is independent until maintainers of both upstream projects agree to review or co-maintain it. Schema changes require compatibility tests and review from both sides when available.
