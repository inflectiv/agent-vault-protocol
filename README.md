# Agent Vault Protocol (AVP)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

<h1 align="center">Agent Vault Protocol</h1>

<p align="center">An open protocol for securing how AI agents access credentials, memory, and environment variables</p>

<p align="center">
  <a href="https://agentvaultprotocol.org/documentation">Documentation</a> |
  <a href="https://agentvaultprotocol.org/specification">Specification</a> |
  <a href="https://github.com/inflectiv/agentvaultprotocol/discussions">Discussions</a>
</p>

*New to AVP? Head over to the [official website](https://agentvaultprotocol.org) for an introduction and getting started guides.*

This repository is home to the:

- Protocol specification for AVP v1.0
- JSON Schemas for all AVP data formats
- Reference permission profiles for common use cases
- Test vectors for implementer conformance verification
- Security policy and threat model

All schemas are published in [JSON Schema format](schema/v1.0/) for cross-language compatibility. AVP includes an [MCP server interface](https://modelcontextprotocol.io/specification/2025-11-25) that allows agents to interact with vaults and memory programmatically.

Full documentation and guides are hosted at [agentvaultprotocol.org](https://agentvaultprotocol.org).

## Getting Started

- Read the [Documentation](https://agentvaultprotocol.org/documentation) for guides and tutorials
- Review the [Specification](https://agentvaultprotocol.org/specification) for protocol details
- Explore the [JSON Schemas](schema/v1.0/) for machine-readable data formats
- Try the reference implementation:
  - [AgentVault CLI + MCP Server](https://www.npmjs.com/package/agent-vault) (TypeScript) — `npm install -g agent-vault`

## Problem

AI agents run with full access to your credentials. There's no standard way to:

- **Scope** which secrets an agent can see
- **Encrypt** credentials at rest with per-file random salts
- **Store** agent memory securely with search and expiration
- **Audit** every credential and memory access decision
- **Revoke** agent access in real-time
- **Redact** sensitive values while preserving variable names
- **Exchange** vaults between tools via a portable format

AVP solves this with a framework-agnostic protocol.

## Specification

The full protocol specification is available at [agentvaultprotocol.org/specification](https://agentvaultprotocol.org/specification).

| Document | Description |
|----------|-------------|
| [AVP v1.0 Specification](https://agentvaultprotocol.org/specification) | Full protocol specification |
| [MCP Integration](https://modelcontextprotocol.io/specification/2025-11-25) | Model Context Protocol specification (MCP server interface) |
| [JSON Schemas](schema/v1.0/) | Machine-readable schemas for all data formats |
| [Example Profiles](examples/) | Sample permission profiles (restrictive, moderate, permissive) |
| [Test Vectors](tests/test-vectors.md) | Reference inputs/outputs for implementers |
| [Changelog](CHANGELOG.md) | Version history |

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Encrypted Vault** | AES-256-GCM with scrypt key derivation, random salt per file |
| **Memory Store** | Encrypted agent memory with keyword search, confidence scoring, TTL |
| **Permission Profile** | YAML rules: allow / deny / redact, last-match-wins evaluation |
| **Audit Trail** | Immutable SQLite log of every access decision |
| **Session** | Bounded execution context with revocation support |
| **Portable Vault** | Self-contained `.avault` format for vault exchange |
| **[MCP Interface](https://modelcontextprotocol.io/specification/2025-11-25)** | 12 tools for credential and memory access via Model Context Protocol |
| **Memory Banks** | Packaged knowledge with licensing (unlimited, time-locked, access-limited) |

## Conformance Levels

- **Level 1 (Core):** Profiles, access decisions, sandbox filtering, audit trail
- **Level 2 (Full):** Core + encrypted vault, sessions, revocation, TTL, encrypted memory, memory search, directory structure
- **Level 3 (Extended):** Full + portable vault format, memory banks, licensing, MCP server

## JSON Schemas

All data formats have machine-readable JSON Schemas in [`schema/v1.0/`](schema/v1.0/):

| Schema | Purpose |
|--------|---------|
| `encrypted-envelope.schema.json` | AES-256-GCM encrypted data format |
| `vault-entry.schema.json` | Credential vault entry |
| `memory-entry.schema.json` | Memory store entry |
| `profile.schema.json` | Permission profile |
| `audit-entry.schema.json` | Audit log entry |
| `session.schema.json` | Session lifecycle |
| `portable-vault.schema.json` | Portable vault (.avault) format |
| `memory-portable.schema.json` | Portable memory format |
| `mcp-response.schema.json` | MCP tool response contract |
| `bank-descriptor.schema.json` | Memory bank metadata |
| `license-descriptor.schema.json` | Bank license terms |

## Known Implementations

| Implementation | Type | Install |
|----------------|------|---------|
| [AgentVault](https://www.npmjs.com/package/agent-vault) | CLI + MCP Server (TypeScript) | `npm install -g agent-vault` |

Building an AVP-compliant tool? Open a PR to add it to this list.

## Security

See [SECURITY.md](SECURITY.md) for vulnerability reporting, threat model, and responsible disclosure process.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes to the specification.

## License

This specification is released under the [MIT License](LICENSE).
