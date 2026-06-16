# Taplid

Audit and validate AI output and structured artifacts before you trust them.

Taplid helps teams run audits, retrieve saved audit results, and verify signed attestations across the web app, SDK, HTTP API, CLI, MCP, CI pipelines, and OpenAI-compatible integrations.

## Start here

- Website: https://taplid.com
- Documentation: https://taplid.com/docs
- SDK package: https://www.npmjs.com/package/@taplid/client
- CLI package: https://www.npmjs.com/package/@taplid/cli
- MCP package: https://www.npmjs.com/package/@taplid/mcp

## What Taplid does

Taplid has three core operations:

1. **Run an audit**  
   Run a Standard or Artifact audit against supplied context, schema, code, config, or policy.

2. **Retrieve an audit**  
   Retrieve a persisted public audit result by `auditId`.

3. **Verify an audit**  
   Verify the signed attestation, issuer, signed fields, and result hash for a saved audit.

## Artifact and schema validation

Artifact mode checks structured outputs such as code, SQL, configs, schemas, API contracts, Docker, Kubernetes YAML, Terraform, security rules, JSON Schema, and technical review claims against the supplied spec or source context.

## Packages

| Package | Purpose |
| --- | --- |
| [`@taplid/client`](https://www.npmjs.com/package/@taplid/client) | Server-side SDK |
| [`@taplid/cli`](https://www.npmjs.com/package/@taplid/cli) | Local and CI audit checks |
| [`@taplid/mcp`](https://www.npmjs.com/package/@taplid/mcp) | MCP server for Claude, Cursor, and other agents |

## Documentation

The full integration guide, request examples, response format, CLI commands, MCP setup, OpenAI-compatible usage, retrieval, and verification examples are maintained here:

https://taplid.com/docs

This README intentionally stays small so the official documentation remains the source of truth.
