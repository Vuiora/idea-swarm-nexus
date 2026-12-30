# Idea Swarm Bridge

An optional integration layer between [Idea Auto Collector](https://github.com/Vuiora/idea-auto-collector) and [swarm-it](https://github.com/B1lli/swarm-it).

This is an independent, community-maintained project. It does not change either upstream project or imply official endorsement.

## Purpose

The bridge connects an evidence-backed idea workflow to swarm-it's planning and verification workflow.

```text
Idea Auto Collector -> reviewed idea -> bridge contract -> swarm-it plan
       ^                                                   |
       |                                                   v
       +----------- sanitized evidence and report <--------+
```

The first milestone is read-oriented and human-confirmed. Model-generated ideas never execute automatically.

## Architecture

```text
bridge/
  adapters/       IAC and swarm-it boundary adapters
  contracts/      Versioned bridge schemas
  workflows/      Export and sanitized report import
  tests/fixtures/ Contract and compatibility fixtures
```

Adapters are the only code that knows upstream field names. The contract is the stable boundary. The bridge does not share a database or import upstream internals.

## Initial workflow

1. Select an idea ready for research in Idea Auto Collector.
2. Export a sanitized `bridge-task.v1` document.
3. Review it and run swarm-it's existing `census` and `plan` commands.
4. Execute only after human approval.
5. Import a sanitized report as evidence for the original idea.

Research tasks default to an empty write scope. Credentials, prompt bodies, private paths, and raw logs are excluded from bridge artifacts.

## Status

The repository currently contains the architecture and contract skeleton. The first implementation milestone is the read-only IAC state to `tasks.json` exporter.

## License

MIT. Upstream projects retain their own licenses.
Optional integration bridge between Idea Auto Collector and swarm-it using versioned, sanitized task and evidence contracts.
