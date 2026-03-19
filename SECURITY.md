# Security Policy

## Reporting Vulnerabilities

If you discover a security vulnerability in the AVP specification or its reference implementation, please report it responsibly.

**Do NOT open a public GitHub issue for security vulnerabilities.**

Instead, email security concerns to: **security@agentvaultprotocol.org**

Include:
- Description of the vulnerability
- Which section of the spec or which component is affected
- Steps to reproduce (if applicable)
- Potential impact assessment

We will acknowledge receipt within 48 hours and provide an initial assessment within 7 business days.

## Scope

This policy covers:
- The AVP specification (`spec/avp-v1.0.md`)
- JSON Schemas (`schema/v1.0/`)
- Cryptographic design (encryption algorithms, key derivation, IV handling)
- Access control model (profile evaluation, sandbox filtering)
- The reference implementation ([AgentVault](https://www.npmjs.com/package/agent-vault))

## Threat Model

### What AVP is designed to protect against

| Threat | Mitigation |
|--------|------------|
| Agent reads credentials it shouldn't have | Profile-based access decisions (allow/deny/redact) filter credentials before agent sees them |
| Credentials exposed on disk in plaintext | AES-256-GCM encryption at rest with scrypt key derivation and per-file random salts |
| No visibility into what an agent accessed | Immutable append-only audit trail logs every access decision before enforcement |
| Runaway agent session | Session TTL enforcement with automatic revocation; emergency kill switch for all sessions |
| Agent correlates redacted values | Cryptographically random redaction tokens (unique per variable) |
| Memory content leaked via index files | Search operates entirely in-memory; no plaintext index written to disk |
| Vault file copied without passphrase | Encrypted at rest; attacker would need to brute-force scrypt-derived key |
| Portable vault passphrase reuse | Export requires independent passphrase, separate from source vault |

### What AVP does NOT protect against

| Threat | Explanation |
|--------|-------------|
| Compromised host OS | If an attacker has root access, they can read process memory, intercept decrypted credentials, or modify the vault binary. AVP relies on OS-level security for process isolation. |
| Malicious agent with code execution | An agent running in the sandbox could attempt to read `/proc/self/environ` or similar OS mechanisms. AVP filters the child process environment but cannot prevent all OS-level leaks. Implementations SHOULD use additional OS sandboxing (seccomp, AppArmor, etc.) for high-security deployments. |
| Side-channel attacks on encryption | AES-256-GCM and scrypt are well-studied but not immune to timing attacks in all implementations. AVP does not mandate constant-time implementations. |
| Brute-force of weak passphrases | scrypt provides computational resistance (N=16384), but a weak passphrase (e.g., "password") remains vulnerable. Implementations SHOULD enforce minimum passphrase strength. |
| Local license tampering | License files (`license.json`) are stored in plaintext on disk. A determined user can reset `remainingAccesses`. For high-value content, use server-side access tracking. |
| Network-level attacks on SSE transport | AVP specifies token-based authentication for SSE but does not mandate TLS. Implementations MUST use TLS for SSE transport in production. |

## Responsible Disclosure Timeline

1. Report received — acknowledgment within 48 hours
2. Initial assessment — within 7 business days
3. Fix developed — coordinated with reporter
4. Advisory published — after fix is available
5. Credit given — reporters are credited in the changelog (unless they prefer anonymity)

## Supported Versions

| Version | Supported |
|---------|-----------|
| v1.0    | Yes       |
