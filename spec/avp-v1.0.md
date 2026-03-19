# Agent Vault Protocol (AVP) v1.0

**Version:** 1.0
**Date:** 2026-03-17
**Status:** Stable
**License:** MIT
**Reference Implementation:** [AgentVault v2](https://github.com/agentvault/agentvault)

---

## Abstract

The Agent Vault Protocol (AVP) defines a protocol for controlling how AI agents access credentials, memory, and environment variables. It specifies a profile-based permission model, a three-state access decision system, an encrypted secret vault format with per-file random salts, an immutable audit trail, a session management lifecycle, an encrypted agent memory store with keyword-based search, a portable vault interchange format, a memory bank licensing model, and a Model Context Protocol (MCP) server interface. AVP enables any tool, framework, or platform to implement consistent, auditable, and revocable credential and knowledge access for AI agents.

---

## Status of This Document

This document is the **Stable** v1.0 specification. It has been published for implementation and community adoption. Non-breaking clarifications and errata may be issued; breaking changes will be reserved for future major versions.

---

## 1. Introduction

### 1.1 Purpose

AI agents — including coding assistants (Cursor, Claude Code, GitHub Copilot), orchestration frameworks (LangChain, CrewAI, AutoGPT), and autonomous systems — routinely execute with full access to the host environment's credentials. There is no standard mechanism to scope, audit, or revoke this access.

AVP addresses this gap by defining:

1. **Permission Profiles** — declarative rules that determine which credentials an agent can access
2. **Access Decisions** — a three-state model (allow, deny, redact) applied to each credential
3. **Encrypted Vault** — a format for storing secrets encrypted at rest with per-file random salts
4. **Audit Trail** — an immutable log of every access decision
5. **Session Management** — a lifecycle for tracking and revoking agent access
6. **Encrypted Agent Memory** — a format for storing and querying agent knowledge, cached results, and operational data encrypted at rest
7. **Portable Vault Format** — an interchange format for transferring encrypted vaults and memories between systems
8. **Memory Banks and Licensing** — a model for distributing and licensing curated memory collections

### 1.2 Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://datatracker.ietf.org/doc/html/bcp14) [[RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)] [[RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)] when, and only when, they appear in all capitals, as shown here.

**Definitions:**

- **Agent** — An AI system that executes actions on behalf of a user, potentially requiring access to credentials.
- **Credential** — Any sensitive value: API key, database URL, access token, secret key, or environment variable containing sensitive data.
- **Profile** — A named set of permission rules that determines how credentials are exposed to an agent.
- **Sandbox** — An execution environment where credential access is filtered according to a profile.
- **Session** — A bounded execution context linking an agent invocation to a profile and audit trail.
- **Vault** — An encrypted store of credentials on the local filesystem.
- **Memory** — An encrypted store of agent knowledge, query caches, and operational data on the local filesystem.
- **Memory Entry** — A single unit of stored agent knowledge with metadata (key, type, tags, keywords, confidence, expiry).
- **Memory Bank** — A curated, distributable collection of memory entries with an associated license.
- **Portable Vault** — A self-contained encrypted file (.avault) containing credentials and/or memories, encrypted with an independent passphrase.
- **Keyword** — A normalized token extracted from content for search indexing.

### 1.3 Design Principles

1. **Local-first** — All data stays on the user's machine. No network calls required.
2. **Deny by default** — Credentials are denied unless explicitly allowed by a profile rule.
3. **Audit everything** — Every access decision MUST be logged before enforcement.
4. **Simple to implement** — The core algorithm (pattern matching + last-match-wins) is implementable in any language in under 50 lines.
5. **Framework-agnostic** — AVP works with any agent, tool, or runtime that uses environment variables.
6. **Human-readable** — Profiles are YAML. Audit logs are queryable SQL. Vault entries have clear JSON structure.

---

## 2. Architecture Overview

### 2.1 Components

An AVP-compliant implementation MUST provide the following core components and MAY provide the extended components:

| Component | Responsibility |
|---|---|
| **Vault** | Encrypted storage of credentials (secrets) at rest |
| **Profiles** | Declarative permission rules controlling access |
| **Sandbox** | Runtime environment filtering based on profile evaluation |
| **Audit** | Immutable log of all access decisions |
| **Sessions** | Lifecycle tracking and revocation of agent access |
| **Memory** | Encrypted storage and keyword-based retrieval of agent knowledge |
| **Portable** | Import/export of self-contained encrypted vault files |
| **License** | Enforcement of access terms for purchased memory banks |
| **MCP Server** | Tool interface for agents to interact with vault, memory, and audit |

### 2.2 Execution Flow

The standard execution flow for a sandboxed agent invocation:

```
1. User invokes agent with a profile
2. Create session (UUID, agent ID, profile name, PID, timestamp)
3. Load credentials from vault + host environment
4. For each credential:
   a. Check if system variable -> passthrough
   b. Evaluate profile rules (last-match-wins)
   c. Log access decision to audit trail
   d. Apply decision: allow (pass value), deny (exclude), redact (replace with token)
5. Inject session metadata into environment
6. Spawn agent process with filtered environment
7. On exit: mark session inactive
```

Alternatively, agents MAY interact with AVP components via the MCP server interface (see SS13). In this mode, the MCP server acts as the entry point, exposing vault, memory, and audit operations as tools. The agent connects via stdio or SSE transport and issues tool calls instead of running within a sandboxed subprocess.

```
+--------------+     +--------------+     +--------------+
|   AI Agent   |---->|   Sandbox    |---->|    Vault     |
|  (child proc)|     |  (evaluate   |     |  (encrypted  |
|              |<----|   + filter)  |<----|   secrets)   |
+--------------+     +------+-------+     +--------------+
                            |
                     +------+-------+
                     |   Profile    |
                     |  (rules +   |
                     |  trust level)|
                     +------+-------+
                            |
                     +------+-------+
                     |  Audit Trail |
                     |  (every      |
                     |   decision)  |
                     +------+-------+

Alternative entry point (MCP):

+--------------+     +--------------+     +--------------+
|   AI Agent   |---->|  MCP Server  |---->|    Vault     |
| (MCP client) |     |  (stdio/SSE) |     |   + Memory   |
|              |<----|              |<----|   + Audit    |
+--------------+     +--------------+     +--------------+
```

---

## 3. Permission Profiles

### 3.1 Profile Schema

A profile MUST be a YAML document conforming to the following schema:

```yaml
name: <string>           # REQUIRED. Unique identifier. Lowercase alphanumeric + hyphens.
description: <string>    # REQUIRED. Human-readable purpose statement.
trustLevel: <integer>    # REQUIRED. 0-100 inclusive. Higher = more trusted.
ttlSeconds: <integer>    # REQUIRED. Maximum session duration in seconds. 0 = unlimited.
rules:                   # REQUIRED. Ordered array of permission rules.
  - pattern: <string>    #   REQUIRED. Match pattern (see SS3.3).
    access: <string>     #   REQUIRED. One of: "allow", "deny", "redact".
```

**Constraints:**

- `name` MUST match the regex `^[a-z0-9][a-z0-9-]*$`
- `trustLevel` MUST be an integer in the range [0, 100]
- `ttlSeconds` MUST be a non-negative integer
- `rules` MUST contain at least one rule
- A profile SHOULD begin with a `pattern: "*"` rule to set a default policy

### 3.2 Permission Rules

Each rule defines a pattern-to-access mapping:

```yaml
- pattern: "*"            # Match all variables -> deny by default
  access: deny
- pattern: NODE_ENV       # Exact match -> allow
  access: allow
- pattern: AWS_*          # Prefix match -> redact
  access: redact
```

The `access` field MUST be one of:

| Value | Behavior |
|---|---|
| `allow` | The credential value is passed to the agent unchanged |
| `deny` | The credential is excluded from the agent's environment entirely |
| `redact` | The credential name is present but the value is replaced with a redaction token |

### 3.3 Pattern Matching

Implementations MUST support three pattern types:

| Pattern | Type | Matches | Examples |
|---|---|---|---|
| `*` | Wildcard | All variable names | Matches everything |
| `PREFIX_*` | Prefix | Names starting with `PREFIX_` | `AWS_*` matches `AWS_SECRET_KEY`, `AWS_REGION` |
| `EXACT` | Exact | Only the exact name | `NODE_ENV` matches only `NODE_ENV` |

**Algorithm:**

```
function matchRule(varName: string, pattern: string) -> boolean:
    if pattern == "*":
        return true
    if pattern ends with "*":
        return varName starts with pattern[0..length-1]
    return varName == pattern
```

Implementations MUST NOT support regular expressions or any pattern syntax beyond these three types. This constraint ensures deterministic, cross-implementation consistency.

### 3.4 Rule Evaluation

Rules MUST be evaluated using **last-match-wins** semantics:

```
function checkAccess(profile: Profile, varName: string) -> "allow" | "deny" | "redact":
    result = "deny"                           # Default if no rules match
    for each rule in profile.rules:           # Iterate in order
        if matchRule(varName, rule.pattern):
            result = rule.access              # Overwrite with latest match
    return result
```

**Rationale:** Last-match-wins allows profiles to start with a broad default (`*` -> deny) and layer specific overrides. This is the same evaluation model used by `.gitignore`, CSS specificity, and firewall rules.

### 3.5 Trust Levels

The `trustLevel` field is an integer from 0 to 100 indicating the degree of trust granted to the agent:

| Range | Label | Typical Use |
|---|---|---|
| 0-25 | Restrictive | Untrusted or unknown agents. Minimal access. |
| 26-50 | Moderate | Known agents with limited access. Redact sensitive credentials. |
| 51-75 | Elevated | Trusted agents with broad access. Allow most credentials. |
| 76-100 | Permissive | Fully trusted agents. Allow everything, audit all access. |

Implementations MAY use `trustLevel` for runtime decisions (e.g., blocking operations above a threshold). The value MUST be injected into the sandbox environment as `AGENTVAULT_TRUST` (see SS9.3).

### 3.6 Session TTL

The `ttlSeconds` field specifies the maximum duration of a sandboxed session:

- When `ttlSeconds > 0`, the session MUST be terminated after the specified duration
- When `ttlSeconds == 0`, the session has no timeout (runs until the agent process exits)
- Implementations SHOULD terminate sessions by sending `SIGTERM` (Unix) or equivalent

---

## 4. Access Decision Model

### 4.1 Decision Types

For every credential evaluated, the sandbox MUST produce one of four decision types:

| Decision | Meaning | Behavior |
|---|---|---|
| `allow` | Credential is permitted | Pass the original value to the agent |
| `deny` | Credential is forbidden | Exclude the variable entirely from the agent's environment |
| `redact` | Credential is masked | Pass the variable name with a redaction token as the value |
| `system` | System variable bypass | Pass the original value unconditionally (not logged) |

### 4.2 System Variables

The following environment variables MUST always pass through sandboxing with the `system` decision. They are essential for process execution and MUST NOT be subject to profile rules:

```
PATH
HOME
USER
SHELL
TERM
LANG
LC_ALL
TMPDIR
NODE_PATH
```

Implementations MAY extend this list with platform-specific variables but MUST include at minimum the variables listed above.

System variable decisions SHOULD NOT be written to the audit trail, as they generate noise without security value.

### 4.3 Redaction Format

When a credential is redacted, the implementation MUST replace its value with a token in the following format:

```
VAULT_REDACTED_<hex>
```

Where `<hex>` is a cryptographically random hexadecimal string of at least 16 characters (8 bytes). RECOMMENDED: 32 characters (16 bytes) for stronger unguessability. Each redaction MUST generate a unique token per variable within a session to prevent agents from correlating redacted values across variables.

**Example:**
```
AWS_SECRET_KEY=VAULT_REDACTED_a1b2c3d4
DATABASE_URL=VAULT_REDACTED_e5f6a7b8
```

---

## 5. Vault Encryption

### 5.1 Encryption Algorithm

Credentials stored in the vault MUST be encrypted using **AES-256-GCM** (Galois/Counter Mode). This provides both confidentiality and authenticity (authenticated encryption).

### 5.2 Key Derivation

The encryption key MUST be derived from a user-provided passphrase using **scrypt** with the following parameters:

| Parameter | Value |
|---|---|
| Algorithm | scrypt |
| Cost (N) | 16384 (2^14) |
| Block size (r) | 8 |
| Parallelization (p) | 1 |
| Salt | Random 32 bytes, unique per file |
| Output length | 32 bytes (256 bits) |

Each encrypted file (vault.json, memory.json, bank.encrypted, .avault) MUST generate its own random salt at creation time. Implementations MUST NOT share a single salt across files or use a deterministic salt derivation. The salt MUST be stored in the encrypted envelope alongside the ciphertext (see SS5.3).

**Passphrase resolution order:**

1. Environment variable (`AGENTVAULT_PASSPHRASE`) — highest priority
2. Passphrase file (`.agentvault/.passphrase`) — set during initialization
3. Interactive prompt (OPTIONAL) — for CLI implementations

Implementations MUST NOT ship a hardcoded default passphrase. There is no fallback beyond the three resolution methods listed above.

**Edge case handling:**

- If `AGENTVAULT_PASSPHRASE` is set but empty (zero-length string), the implementation MUST treat it as unset and proceed to the next resolution method.
- If `.agentvault/.passphrase` exists but is empty or unreadable (e.g., permission denied), the implementation MUST return an error. It MUST NOT silently fall through to the next resolution method, as this may indicate a misconfiguration or security issue.
- If interactive prompt is the only remaining method and stdin is not a TTY (e.g., in a CI/CD pipeline or subprocess), the implementation MUST return an error rather than attempting to read from a non-interactive stdin.

### 5.3 Ciphertext Format

The encrypted vault file MUST be a JSON document with the following structure:

```json
{
  "salt": "<hex-encoded random salt>",
  "iv": "<hex-encoded initialization vector>",
  "tag": "<hex-encoded authentication tag>",
  "data": "<hex-encoded ciphertext>"
}
```

| Field | Type | Description |
|---|---|---|
| `salt` | string | Hex-encoded random salt used for key derivation (MUST be 32 bytes / 64 hex characters) |
| `iv` | string | Hex-encoded initialization vector (MUST be at least 12 bytes, RECOMMENDED: 16 bytes) |
| `tag` | string | Hex-encoded GCM authentication tag |
| `data` | string | Hex-encoded ciphertext (encrypted JSON payload) |

A new random IV MUST be generated for every write operation. Reusing IVs with the same key is a critical security vulnerability. The salt is generated once at file creation and persists across writes; the IV MUST change on every write even when the salt remains the same.

### 5.4 Vault Entry Schema

The decrypted vault contains a JSON array of entry objects:

```json
[
  {
    "key": "AWS_SECRET_KEY",
    "value": "sk-abc123...",
    "addedAt": "2026-03-03T10:30:00Z"
  }
]
```

| Field | Type | Required | Description |
|---|---|---|---|
| `key` | string | Yes | The credential name (environment variable name) |
| `value` | string | Yes | The credential value (plaintext when decrypted) |
| `addedAt` | string | Yes | ISO 8601 timestamp of when the entry was added or last updated |

### 5.5 Vault Limits

- Maximum entries: 1,000
- Maximum file size: 10 MB
- Implementations SHOULD emit a warning when the vault reaches 80% of either limit

---

## 6. Encrypted Agent Memory

### 6.1 Overview

Agent memory provides encrypted, queryable storage for three categories of agent data:

1. **Knowledge** — Long-lived facts, documentation excerpts, learned patterns, and domain-specific information that the agent accumulates over time.
2. **Query Cache** — Short-lived cached results from API calls, web searches, or computations that avoid redundant work within or across sessions.
3. **Operational** — Medium-lived operational state such as workflow progress, user preferences, and configuration snapshots.

All memory entries are encrypted at rest using the same encryption envelope defined in SS5. The memory store shares the vault's passphrase but MUST maintain its own independent random salt.

### 6.2 Memory Entry Schema

Each memory entry MUST conform to the following schema:

| Field | Type | Required | Description |
|---|---|---|---|
| `key` | string | Yes | Unique identifier for this memory entry |
| `vaultType` | string | Yes | MUST be `"memory"` |
| `memoryType` | string | Yes | One of: `"knowledge"`, `"query_cache"`, `"operational"` |
| `tags` | string[] | Yes | Classification tags (MAY be empty array) |
| `queryHash` | string | No | SHA-256 hex digest of the original query for exact cache lookup |
| `keywords` | string[] | Yes | Auto-extracted and/or user-provided search tokens |
| `content` | string | Yes | The memory content (plaintext when decrypted) |
| `confidence` | number | Yes | Confidence score in the range [0.0, 1.0] |
| `source` | string | No | Origin identifier (e.g., tool name, URL, agent ID) |
| `expiresAt` | string | No | ISO 8601 timestamp after which the entry is considered expired |
| `accessCount` | number | Yes | Number of times this entry has been returned in search results |
| `addedAt` | string | Yes | ISO 8601 timestamp of when the entry was created |

**Example:**

```json
{
  "key": "api-rate-limits-openai",
  "vaultType": "memory",
  "memoryType": "knowledge",
  "tags": ["api", "openai", "rate-limits"],
  "queryHash": null,
  "keywords": ["openai", "rate", "limits", "tokens", "minute"],
  "content": "OpenAI GPT-4 rate limits: 10,000 tokens per minute for tier 1...",
  "confidence": 0.95,
  "source": "openai-docs",
  "expiresAt": "2026-06-01T00:00:00Z",
  "accessCount": 3,
  "addedAt": "2026-03-09T14:00:00Z"
}
```

### 6.3 Memory Types

| Type | Typical TTL | Use Case |
|---|---|---|
| `knowledge` | Long (weeks to months) | Facts, documentation, learned patterns |
| `query_cache` | Short (minutes to hours) | Cached API responses, search results |
| `operational` | Medium (hours to days) | Workflow state, user preferences, session context |

Implementations SHOULD set default TTLs per memory type but MUST allow per-entry overrides via the `expiresAt` field.

### 6.4 Limits

- Maximum entries: 10,000
- Maximum file size: 50 MB
- Implementations SHOULD emit a warning when the memory store reaches 80% of either limit

### 6.5 Key Uniqueness

The `key` field is the primary uniqueness constraint. Storing an entry with an existing key MUST use upsert semantics: the existing entry is replaced with the new one.

The `queryHash` field is NOT a uniqueness constraint. Multiple entries MAY share the same `queryHash` value as long as they have different `key` values. When searching by query hash, the implementation returns all matching entries.

### 6.6 Expiration

- Entries with an `expiresAt` timestamp in the past MUST be excluded from search results
- Expired entries SHOULD be lazily filtered (removed during the next read-modify-write cycle) rather than eagerly purged
- Expired entries MUST NOT count toward the entry or size limits defined in SS6.4

### 6.7 Concurrency

Memory operations involve read-modify-write cycles on an encrypted file. To prevent data corruption:

1. Implementations MUST acquire an **in-process async mutex** FIRST
2. Then acquire a **file-level lock** SECOND
3. Perform the read-modify-write operation
4. Release the file lock
5. Release the mutex

This ordering MUST NOT be reversed. Acquiring the file lock before the in-process mutex can lead to deadlocks when multiple async operations within the same process contend for the same file.

The same concurrency model applies to vault.json operations.

**File lock mechanism:** Implementations MUST use one of the following file-level lock strategies:

- **Lockfile** (RECOMMENDED): Create a sibling lockfile (e.g., `memory.json.lock`) using atomic file creation (`O_CREAT | O_EXCL` or equivalent). The lockfile SHOULD contain the PID and timestamp of the locking process.
- **Advisory lock**: Use OS-level advisory file locking (`fcntl` on Unix, `LockFileEx` on Windows).

**Timeouts and failure handling:**

- File lock acquisition MUST time out after **5 seconds**. If the lock cannot be acquired within this period, the operation MUST fail with an error rather than blocking indefinitely.
- Before failing, implementations SHOULD check whether the lockfile's PID is still alive. If the process is dead, the implementation MAY remove the stale lockfile and retry once.
- On any failure during the read-modify-write cycle, implementations MUST release all held locks before propagating the error.

---

## 7. Memory Search Algorithm

### 7.1 Keyword Extraction

The `extractKeywords` function converts arbitrary text content into a set of normalized search tokens:

1. Convert the input string to lowercase
2. Split on whitespace and Unicode punctuation (`/[\s\p{P}]+/u`). This pattern MUST be interpreted using ECMAScript (JavaScript) regular expression semantics with the Unicode flag. Implementations in other languages MUST produce equivalent splits.
3. Filter out tokens with length strictly less than 3 characters (i.e., tokens of length 1 or 2 are removed; tokens of length 3 or more are kept)
4. Remove stopwords (see Appendix D). Stopword matching is case-insensitive and does not consider diacritics (e.g., `"café"` is NOT matched by the stopword `"cafe"`)
5. Deduplicate the remaining tokens (preserve first occurrence order)
6. Truncate to a maximum of 40 keywords

For CJK (Chinese, Japanese, Korean) text, implementations SHOULD extract character-level unigrams and bigrams instead of relying on whitespace splitting, as CJK languages do not use spaces between words. The algorithm for CJK extraction is:
1. Identify CJK character runs (Unicode ranges: U+4E00–U+9FFF, U+3040–U+309F, U+30A0–U+30FF, U+AC00–U+D7AF)
2. For each CJK run, emit all single characters (unigrams) and consecutive two-character pairs (bigrams)
3. Non-CJK segments within the same text are processed using the standard whitespace/punctuation splitting above

**Critical constraint:** Keyword matching MUST be exact. The keyword `"web"` MUST NOT match the keyword `"webhook"`. There is no prefix matching, stemming, or fuzzy matching in the search algorithm.

### 7.2 Query Hash (O(1) Cache Hit)

Before performing keyword-based search, the implementation MUST check for an exact cache hit:

```
queryHash = SHA-256(query.trim().toLowerCase()) as hex string
```

If any entry's `queryHash` field matches the computed hash, that entry is returned immediately with a score of 1.0. Keyword-based ranking is skipped entirely.

If multiple entries share the same `queryHash` (allowed per SS6.5), all matching entries are returned.

### 7.3 Scoring Algorithm

For entries that do not match via query hash, the implementation MUST compute a relevance score:

```
score = matchRatio * confidence * freshnessMultiplier * recencyBoost
```

Where:

- **matchRatio** = `matchingKeywords / queryTokens.length`
  - `matchingKeywords` is the count of query tokens that appear in the union of `entry.keywords` and `entry.tags` (lowercased)
  - `queryTokens` is the set of keywords extracted from the query string using the algorithm in SS7.1
  - If `queryTokens.length` is 0, the entry receives a matchRatio of 0

- **confidence** = `entry.confidence` (a value in the range [0.0, 1.0])

- **freshnessMultiplier** = `max(0, 1 - ageHours / ttlHours)`
  - `ageHours` is the number of hours since `entry.addedAt`
  - `ttlHours` is the number of hours between `entry.addedAt` and `entry.expiresAt`
  - If the entry has no `expiresAt` (no TTL), the freshnessMultiplier is 1.0
  - If `ageHours >= ttlHours`, the entry is expired and MUST be excluded (see SS6.6)

- **recencyBoost** = `1 + (0.1 * min(accessCount, 10) / 10)`
  - Ranges from 1.0 (never accessed) to 1.1 (accessed 10+ times)
  - Rewards entries that have been frequently useful

### 7.4 Filtering and Sorting

After computing scores for all non-expired entries:

1. Entries with a score below **0.1** MUST be excluded from results
2. Sort remaining entries by score in descending order
3. Break ties by `addedAt` in descending order (newer entries first)
4. Return at most `limit` entries (default limit: 10)

### 7.5 Access Count Increment

Every entry returned in a search result (whether via query hash hit or keyword ranking) MUST have its `accessCount` field incremented by 1. The memory file MUST be re-encrypted and written back to disk after incrementing.

This write operation MUST follow the concurrency protocol defined in SS6.7.

---

## 8. Audit Trail

### 8.1 Entry Schema

Every non-system access decision MUST be logged as an audit entry with the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | integer | Auto | Sequential identifier, auto-incremented |
| `sessionId` | string | Yes | UUID of the active session |
| `agentId` | string | Yes | Identifier of the agent |
| `profileName` | string | Yes | Name of the profile used for evaluation |
| `varName` | string | Yes | The credential name that was evaluated |
| `action` | string | Yes | The access decision: `"allow"`, `"deny"`, or `"redact"` |
| `timestamp` | string | Yes | ISO 8601 timestamp of the decision |

### 8.2 Storage Requirements

- The audit trail MUST be append-only. Entries MUST NOT be modified after creation.
- Implementations SHOULD use SQLite for storage. The RECOMMENDED schema:

```sql
CREATE TABLE audit (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sessionId TEXT NOT NULL,
    agentId TEXT NOT NULL,
    profileName TEXT NOT NULL,
    varName TEXT NOT NULL,
    action TEXT NOT NULL,
    timestamp TEXT NOT NULL
);
```

- Alternative storage backends (PostgreSQL, flat files, etc.) are permitted if they maintain append-only semantics and support the query interface defined in SS8.3.

### 8.3 Query Interface

Implementations MUST support querying audit entries by:

- `sessionId` — all decisions for a specific session
- `agentId` — all decisions for a specific agent
- Combination of both — when both filters are provided, results MUST match both (AND semantics)
- Most recent N entries (reverse chronological)

Implementations SHOULD also support filtering by `action` (allow, deny, redact) and by timestamp range. Pagination is OPTIONAL but RECOMMENDED for implementations that may accumulate large audit logs.

### 8.4 Export Formats

Implementations SHOULD support exporting audit data in:

- **JSON** — array of audit entry objects
- **CSV** — with headers matching the field names in SS8.1

---

## 9. Session Management

### 9.1 Session Schema

A session represents a bounded agent execution context:

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | UUID v4 uniquely identifying this session |
| `agentId` | string | Yes | Identifier of the agent |
| `profileName` | string | Yes | Name of the profile applied |
| `pid` | integer | Yes | Operating system process ID of the agent |
| `startedAt` | string | Yes | ISO 8601 timestamp of session creation |
| `active` | boolean | Yes | Whether the session is currently running |

### 9.2 Lifecycle

```
+---------+     +-----------+     +-----------+
| Created  |---->|  Active   |---->| Revoked / |
|          |     |           |     |  Expired  |
+---------+     +-----------+     +-----------+
     |                |                  |
     |                |                  |
  session ID      audit logging      PID signaled
  assigned        in progress        (SIGTERM)
```

1. **Create:** A session MUST be created before any access decisions are evaluated. The session ID MUST be a UUID v4.
2. **Active:** While active, all access decisions are correlated to this session via `sessionId`.
3. **Revoke:** Revocation MUST set `active = false` and SHOULD send `SIGTERM` to the process identified by `pid`.
4. **Expire:** If `ttlSeconds > 0`, the session MUST be automatically revoked after the TTL expires.
5. **Revoke All:** Implementations MUST support revoking all active sessions simultaneously (emergency kill switch).

### 9.3 Runtime Metadata Injection

The sandbox MUST inject the following environment variables into the agent's environment:

| Variable | Value | Purpose |
|---|---|---|
| `AGENTVAULT_SESSION` | Session UUID | Allows the agent to identify its session |
| `AGENTVAULT_PROFILE` | Profile name | Allows the agent to know which profile is active |
| `AGENTVAULT_TRUST` | Trust level (string) | Allows the agent to know its trust level |

These variables MUST NOT be subject to profile rules.

---

## 10. Portable Vault Format

### 10.1 Overview

The portable vault format provides a self-contained, encrypted interchange format for transferring credentials and/or memories between systems, users, or implementations. A portable vault is encrypted with a passphrase that is independent of the source vault's passphrase, allowing secure transfer without exposing the source vault's key material.

### 10.2 File Extension

Portable vault files MUST use the `.avault` file extension.

### 10.3 Encryption

Portable vault files use the same encryption envelope defined in SS5.3, with the following requirements:

- The file MUST generate its own random salt at export time (independent of the source vault's salt)
- The encryption passphrase MUST be provided by the user at export time and is independent of the vault passphrase
- The same passphrase MUST be required at import time for decryption

### 10.4 Full Vault Schema

When exporting both credentials and memories, the decrypted payload MUST conform to:

```json
{
  "schema": "agentvault-portable/1.0",
  "exportedAt": "2026-03-09T14:00:00Z",
  "entries": [
    {
      "key": "AWS_SECRET_KEY",
      "value": "sk-abc123...",
      "addedAt": "2026-03-01T10:00:00Z"
    }
  ],
  "memories": [
    {
      "key": "api-rate-limits",
      "vaultType": "memory",
      "memoryType": "knowledge",
      "tags": ["api"],
      "keywords": ["rate", "limits"],
      "content": "...",
      "confidence": 0.9,
      "accessCount": 0,
      "addedAt": "2026-03-05T12:00:00Z"
    }
  ]
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `schema` | string | Yes | MUST be `"agentvault-portable/1.0"` |
| `exportedAt` | string | Yes | ISO 8601 timestamp of export |
| `entries` | VaultEntry[] | Yes | Array of credential entries (MAY be empty) |
| `memories` | MemoryEntry[] | Yes | Array of memory entries (MAY be empty) |

### 10.5 Memory-Only Schema

When exporting only memories (e.g., for memory bank distribution), the decrypted payload MUST conform to:

```json
{
  "schema": "agentvault-memory/1.0",
  "exportedAt": "2026-03-09T14:00:00Z",
  "memories": [
    {
      "key": "best-practices-auth",
      "vaultType": "memory",
      "memoryType": "knowledge",
      "tags": ["security", "authentication"],
      "keywords": ["oauth", "jwt", "tokens"],
      "content": "...",
      "confidence": 0.95,
      "accessCount": 0,
      "addedAt": "2026-03-09T14:00:00Z"
    }
  ]
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `schema` | string | Yes | MUST be `"agentvault-memory/1.0"` |
| `exportedAt` | string | Yes | ISO 8601 timestamp of export |
| `memories` | MemoryEntry[] | Yes | Array of memory entries |

### 10.6 Import Behavior

When importing a portable vault file:

1. The implementation MUST validate the `schema` field and reject unknown schema identifiers
2. Both `agentvault-portable/1.0` and `agentvault-memory/1.0` schemas MUST be supported
3. Credential entries (from `entries`) MUST be merged into the local vault using upsert semantics (matching on `key`)
4. Memory entries (from `memories`) MUST be merged into the local memory store using upsert semantics (matching on `key`)
5. The `accessCount` of imported memory entries SHOULD be reset to 0

### 10.7 Security

- Exported `.avault` files MUST have filesystem permissions mode `0600` (owner read/write only)
- The export passphrase MUST be independent of the vault passphrase
- Plaintext export (unencrypted) MUST require explicit user confirmation (e.g., `--confirm-plaintext` flag)
- Implementations MUST NOT write plaintext exports to stdout unless explicitly requested

---

## 11. Memory Banks and Licensing

### 11.1 Overview

Memory banks are curated, distributable collections of memory entries with associated access restrictions. They enable a marketplace model where publishers create specialized knowledge collections (e.g., "Secure API Authentication Patterns", "AWS Cost Optimization Tips") and consumers purchase access under defined terms.

### 11.2 Bank Directory Structure

Purchased memory banks MUST be stored under the following directory structure:

```
.agentvault/purchased-banks/<bank-name>/
  descriptor.json
  license.json
  bank.encrypted
```

- `<bank-name>` MUST match the regex `^[a-z0-9][a-z0-9-]*$`
- `descriptor.json` describes the bank's contents and metadata
- `license.json` defines the access terms
- `bank.encrypted` contains the encrypted memory entries using the envelope from SS5.3

### 11.3 Bank Descriptor Schema

The `descriptor.json` file MUST conform to:

```json
{
  "schema": "agentvault-bank-descriptor/1.0",
  "name": "secure-api-auth-patterns",
  "description": "Best practices for API authentication including OAuth 2.0, JWT, and API key management",
  "entryCount": 47,
  "contentHash": "a1b2c3d4e5f6...",
  "tags": ["security", "authentication", "api"],
  "accessModel": "access_limited",
  "previewEntries": [
    {
      "key": "oauth2-pkce-flow",
      "tags": ["oauth", "pkce"],
      "contentPreview": "The PKCE (Proof Key for Code Exchange) flow extends..."
    }
  ],
  "createdAt": "2026-03-01T00:00:00Z",
  "sellerWallet": "0x2673871De4f4DC28ceA570F5E710a286aFa7b641",
  "price": {
    "amount": "0.05",
    "currency": "USDC",
    "chain": "base-sepolia"
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `schema` | string | Yes | MUST be `"agentvault-bank-descriptor/1.0"` |
| `name` | string | Yes | Bank identifier (lowercase alphanumeric + hyphens) |
| `description` | string | Yes | Human-readable description |
| `entryCount` | number | Yes | Number of memory entries in the bank |
| `contentHash` | string | Yes | SHA-256 hex digest of the decrypted bank content for integrity verification |
| `tags` | string[] | Yes | Classification tags for discoverability |
| `accessModel` | string | Yes | One of the access types defined in SS11.5 |
| `previewEntries` | object[] | No | Preview snippets of selected entries (unencrypted) |
| `createdAt` | string | Yes | ISO 8601 timestamp of bank creation |
| `sellerWallet` | string | No | Blockchain wallet address of the publisher |
| `price` | object | No | Price information (amount, currency, chain) |

### 11.4 License Descriptor Schema

The `license.json` file MUST conform to:

```json
{
  "name": "secure-api-auth-patterns",
  "accessType": "access_limited",
  "issuedAt": "2026-03-09T14:00:00Z",
  "expiresAt": null,
  "remainingAccesses": 95,
  "maxAccesses": 100,
  "subscriptionId": null,
  "buyerWallet": "0xA97538f1ef8c834b0d74e9F12134CE9e7050E132",
  "sellerWallet": "0x2673871De4f4DC28ceA570F5E710a286aFa7b641",
  "txHash": "0x39af1b52...",
  "signature": null
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Bank name (MUST match descriptor.json name) |
| `accessType` | string | Yes | One of the access types defined in SS11.5 |
| `issuedAt` | string | Yes | ISO 8601 timestamp of license issuance |
| `expiresAt` | string | No | ISO 8601 expiry timestamp (required for time-based types) |
| `remainingAccesses` | number | No | Remaining access count (required for access-limited types) |
| `maxAccesses` | number | No | Original maximum access count |
| `subscriptionId` | string | No | Identifier for subscription management |
| `buyerWallet` | string | No | Blockchain wallet address of the purchaser |
| `sellerWallet` | string | No | Blockchain wallet address of the publisher |
| `txHash` | string | No | Transaction hash of the purchase on-chain |
| `signature` | string | No | Cryptographic signature for license verification |

### 11.5 Access Types

| Access Type | Has Expiry | Has Access Limit | Description |
|---|---|---|---|
| `unlimited` | No | No | Perpetual access with no restrictions |
| `time_locked` | Yes | No | Access permitted until expiry timestamp |
| `access_limited` | No | Yes | Fixed number of accesses (decremented on each use) |
| `time_and_access` | Yes | Yes | Both time and access restrictions apply |
| `subscription` | Yes | No | Recurring access with periodic renewal |

### 11.6 License Enforcement

Before returning entries from a purchased memory bank, the implementation MUST:

1. Load and parse the `license.json` file
2. Check the `accessType` and validate against the applicable constraints:
   - For types with expiry (`time_locked`, `time_and_access`, `subscription`): verify `expiresAt` is in the future
   - For types with access limits (`access_limited`, `time_and_access`): verify `remainingAccesses > 0`
3. If the license check fails:
   - Expired licenses MUST return error code `LICENSE_EXPIRED`
   - Exhausted access limits MUST return error code `ACCESS_LIMIT_REACHED`
4. If the license check passes:
   - For access-limited types: decrement `remainingAccesses` by 1 and persist the updated `license.json`
   - Return the requested entries

---

## 12. Directory Structure

### 12.1 .agentvault/ Layout

An AVP-compliant implementation MUST store all data under a `.agentvault/` directory relative to the project root:

```
.agentvault/
  profiles/
    restrictive.yml
    moderate.yml
    permissive.yml
  vault.json
  memory.json
  sessions.json
  audit.db
  mcp-budget.json
  purchased-banks/
    <bank-name>/
      descriptor.json
      license.json
      bank.encrypted
  .passphrase
  .gitignore
```

### 12.2 File Formats

| File | Format | Description |
|---|---|---|
| `profiles/*.yml` | YAML | Permission profiles (see SS3) |
| `vault.json` | JSON (encrypted) | Encrypted credential vault (see SS5.3) |
| `memory.json` | JSON (encrypted) | Encrypted memory store (see SS5.3, SS6) |
| `sessions.json` | JSON | Array of Session objects (see SS9.1) |
| `audit.db` | SQLite | Audit trail database (see SS8.2) |
| `mcp-budget.json` | JSON | MCP rate limiting and budget tracking (see SS13.6) |
| `purchased-banks/*/descriptor.json` | JSON | Memory bank metadata (see SS11.3) |
| `purchased-banks/*/license.json` | JSON | Memory bank license terms (see SS11.4) |
| `purchased-banks/*/bank.encrypted` | JSON (encrypted) | Encrypted memory bank entries (see SS5.3) |
| `.passphrase` | Plain text | Encryption passphrase. MUST have mode 0600. |
| `.gitignore` | Text | MUST contain `*` and `!.gitignore` to prevent accidental commits |

---

## 13. MCP Server Interface

### 13.1 Overview

AVP implementations MAY expose vault, memory, and audit operations via the Model Context Protocol (MCP). This enables AI agents to interact with AVP components programmatically through tool calls rather than requiring sandboxed subprocess execution.

The MCP server acts as a secure intermediary between the agent and the AVP data stores, enforcing rate limits, budget constraints, and authentication.

### 13.2 Transport

Implementations SHOULD support the following transports:

- **stdio** (RECOMMENDED) — The MCP server communicates via standard input/output streams. This is the primary transport for local agent integrations (e.g., Claude Code, Cursor).
- **SSE** (Server-Sent Events) — For remote or multi-client scenarios. When using SSE transport, authentication MUST be enforced (see SS13.7).

### 13.3 Tool Catalog

The MCP server MUST expose the following 12 tools:

#### `vault.secret.get`

Retrieve a single secret by key.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `key` | string | Yes | The credential key to retrieve |

Returns: `{ "key": string, "value": string, "addedAt": string }` or error `KEY_NOT_FOUND`.

#### `vault.secret.list`

List all secret keys. Values are NOT returned.

No parameters.

Returns: `{ "keys": string[] }`.

#### `vault.memory.store`

Store or update a memory entry using upsert semantics.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `key` | string | Yes | Unique identifier for the memory entry |
| `content` | string | Yes | The memory content |
| `memoryType` | string | Yes | One of: `"knowledge"`, `"query_cache"`, `"operational"` |
| `tags` | string[] | No | Classification tags (defaults to empty array) |
| `confidence` | number | No | Confidence score 0.0–1.0 (defaults to 1.0) |
| `source` | string | No | Origin identifier |
| `expiresAt` | string | No | ISO 8601 expiry timestamp |

Returns: `{ "key": string, "action": "created" | "updated" }`.

#### `vault.memory.query`

Search memory entries by natural language query.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | Natural language search query |
| `limit` | number | No | Maximum results to return (defaults to 10) |

Returns: `{ "results": MemoryEntry[], "totalMatched": number }`.

#### `vault.memory.list`

List all memory entry keys with metadata.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tag` | string | No | Filter entries by tag |

Returns: `{ "entries": { key: string, memoryType: string, tags: string[], addedAt: string }[] }`.

#### `vault.memory.remove`

Remove a memory entry by key.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `key` | string | Yes | The memory entry key to remove |

Returns: `{ "key": string, "removed": true }` or error `KEY_NOT_FOUND`.

#### `vault.audit.show`

Query audit trail entries.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sessionId` | string | No | Filter by session UUID |
| `agentId` | string | No | Filter by agent identifier |
| `limit` | number | No | Maximum entries to return (defaults to 50) |

When both `sessionId` and `agentId` are provided, results MUST match both (AND semantics).

Returns: `{ "entries": AuditEntry[] }`.

#### `vault.status`

Return vault and memory status.

No parameters.

Returns: `{ "vault": { "entryCount": number, "sizeBytes": number }, "memory": { "entryCount": number, "sizeBytes": number }, "activeSessions": number }`.

#### `vault.profile.show`

Show a profile's rules.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | No | Profile name (defaults to active profile) |

Returns: the full Profile object.

#### `vault.preview`

Preview sandbox decisions for all credentials without executing.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `profileName` | string | Yes | The profile to evaluate |

Returns: `{ "decisions": { varName: string, action: "allow" | "deny" | "redact" }[] }`.

#### `vault.export`

Export vault and/or memory as a portable vault.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `format` | string | No | Export format: `"encrypted"` (default) or `"plaintext"` |
| `includeMemories` | boolean | No | Whether to include memory entries (defaults to true) |

Returns: `{ "path": string, "schema": string, "entryCount": number, "memoryCount": number }`.

#### `vault.sign_x402`

Sign an x402 payment payload using a wallet key stored in the vault.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `paymentPayload` | object | Yes | The x402 payment payload containing `amount` (string), `currency` (string), `chain` (string), and `recipient` (string) |

Returns: `{ "signature": string, "wallet": string }`.

### 13.4 Error Contract

All MCP tool responses MUST conform to one of two shapes:

**Success:**
```json
{
  "success": true,
  "data": "<response payload>"
}
```

**Failure:**
```json
{
  "success": false,
  "error": "<human-readable error message>",
  "code": "<error code>"
}
```

The `data` field type varies by tool. The `error` field MUST contain a message suitable for display to the user or agent. The `code` field MUST be one of the error codes defined in SS13.5.

### 13.5 Error Codes

| Code | Meaning |
|---|---|
| `KEY_NOT_FOUND` | The requested secret or memory key does not exist |
| `VAULT_LOCKED` | The vault could not be decrypted (wrong passphrase or corrupt file) |
| `VAULT_FULL` | The vault or memory store has reached its entry or size limit |
| `BUDGET_EXCEEDED` | The MCP budget for this period has been exhausted |
| `RATE_LIMITED` | Too many requests in the current time window |
| `UNAUTHORIZED` | Authentication failed (SSE transport) or insufficient permissions |
| `INVALID_INPUT` | The tool call parameters are malformed or missing required fields |
| `DECRYPTION_FAILED` | The encrypted data could not be decrypted (integrity check failed) |
| `INTERNAL_ERROR` | An unexpected internal error occurred |
| `LICENSE_EXPIRED` | The memory bank license has expired or the subscription has lapsed |
| `ACCESS_LIMIT_REACHED` | The memory bank's remaining access count has reached zero |

### 13.6 Rate Limiting

The MCP server MUST enforce rate limiting to prevent runaway agent behavior:

- Default limit: **60 calls per minute** per connected client
- Rate limit state SHOULD be persisted to `mcp-budget.json` to survive server restarts
- When the rate limit is exceeded, the server MUST return error code `RATE_LIMITED`
- The `mcp-budget.json` file SHOULD include a PID lock to detect stale budget files from crashed processes

### 13.7 SSE Authentication

When using SSE transport, the MCP server MUST authenticate each connection:

- The authentication token MUST be read from the `AGENTVAULT_MCP_TOKEN` environment variable
- Clients MUST include the token in connection headers
- Connections without a valid token MUST be rejected with error code `UNAUTHORIZED`
- stdio transport does not require authentication (the connecting process is implicitly trusted)

### 13.8 Graceful Shutdown

The MCP server MUST handle termination signals gracefully:

1. On receiving `SIGTERM` or `SIGINT`:
   a. Stop accepting new connections and tool calls
   b. Drain in-flight requests (maximum drain period: 5 seconds)
   c. Flush rate limit and budget state to `mcp-budget.json`
   d. Release all file locks
   e. Exit with code 0

If the drain period expires with requests still in-flight, the server SHOULD log a warning and proceed with shutdown.

---

## 14. Security Considerations

### 14.1 Encryption at Rest

- All credentials MUST be encrypted at rest using AES-256-GCM (see SS5)
- The vault file MUST NOT contain plaintext credentials
- Decrypted credentials MUST only exist in memory during sandbox evaluation or MCP tool execution

### 14.2 Passphrase Management

- The `.passphrase` file MUST have filesystem permissions mode `0600` (owner read/write only)
- Implementations SHOULD validate passphrase strength (RECOMMENDED: minimum 8 characters)
- Implementations MUST NOT ship a hardcoded default passphrase

### 14.3 Process Isolation

- The sandboxed agent MUST run as a child process, not in the same process
- Environment variables denied by the profile MUST NOT be present in the child process environment
- Redacted values MUST use cryptographically random tokens (see SS4.3)

### 14.4 Audit Integrity

- Audit entries MUST be written before the access decision is enforced
- The audit trail MUST be append-only
- Implementations SHOULD NOT allow deletion of individual audit entries (bulk clear is permitted for maintenance)

### 14.5 .gitignore Protection

- The `.agentvault/.gitignore` file MUST contain rules to prevent accidental commit of sensitive data
- At minimum: `*` followed by `!.gitignore` (ignore everything except the .gitignore itself)

### 14.6 Memory Encryption at Rest

- All memory entries MUST be encrypted at rest using the same AES-256-GCM envelope as the vault (see SS5.3)
- The memory file (memory.json) MUST use its own random salt, independent of the vault salt
- Decrypted memory content MUST only exist in memory during search, store, or export operations
- Memory keywords and tags are stored within the encrypted envelope; they are NOT visible without decryption

### 14.7 Memory Search Privacy

- The search algorithm operates on decrypted data in memory; no plaintext index files are written to disk
- Query hashes (SHA-256) are stored within the encrypted envelope and do not leak information about query content when the file is at rest
- Implementations MUST NOT log query strings or memory content to the audit trail. Only the fact that a memory operation occurred MAY be logged.

### 14.8 Portable Vault Security

- Portable vault files (.avault) MUST be encrypted with a passphrase independent of the source vault
- The export passphrase MUST NOT be stored alongside the .avault file
- Plaintext export requires explicit confirmation to prevent accidental credential exposure
- Implementations SHOULD warn users about the security implications of transferring .avault files over unencrypted channels

### 14.9 SSE Transport Security

- When using SSE transport for the MCP server (see SS13.2), implementations MUST use TLS (HTTPS) in production environments to protect the authentication token and all data in transit.
- Implementations MUST NOT transmit the `AGENTVAULT_MCP_TOKEN` over unencrypted HTTP connections in production.
- For local development, plaintext HTTP MAY be used when the server binds exclusively to `127.0.0.1` (loopback).

### 14.10 License Integrity

- License files (license.json) are stored in plaintext on the local filesystem. They rely on filesystem permissions for integrity.
- Implementations SHOULD support cryptographic license signatures (the `signature` field in SS11.4) to detect tampering
- The `remainingAccesses` field is decremented locally; a determined user can reset it. For high-value content, implementations SHOULD use server-side access tracking.
- Implementations SHOULD verify the `contentHash` in the bank descriptor against the decrypted bank content to detect corruption or tampering

---

## 15. Conformance

### 15.1 Conformance Levels

AVP v1.0 defines three conformance levels:

**Level 1 — Core (REQUIRED):**
- Permission profiles with pattern matching (SS3)
- Three-state access decisions (SS4)
- Sandbox environment filtering (SS2.2, SS4)
- Audit trail logging (SS8)

**Level 2 — Full (RECOMMENDED):**
- Everything in Level 1, plus:
- Encrypted vault with random per-file salt (SS5)
- Session management with revocation (SS9)
- Runtime metadata injection (SS9.3)
- Encrypted agent memory (SS6)
- Memory search algorithm (SS7)
- Standard directory structure (SS12)
- TTL enforcement (SS3.6, SS6.6)

**Level 3 — Extended (OPTIONAL):**
- Everything in Level 2, plus:
- Portable vault format (SS10)
- Memory banks and licensing (SS11)
- MCP server interface (SS13)

### 15.2 Required vs Optional Features

| Feature | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Profile schema and rule matching | REQUIRED | REQUIRED | REQUIRED |
| Three-state access model | REQUIRED | REQUIRED | REQUIRED |
| System variable passthrough | REQUIRED | REQUIRED | REQUIRED |
| Audit trail | REQUIRED | REQUIRED | REQUIRED |
| Encrypted vault (random salt) | OPTIONAL | REQUIRED | REQUIRED |
| Session management | OPTIONAL | REQUIRED | REQUIRED |
| Session revocation | OPTIONAL | REQUIRED | REQUIRED |
| TTL enforcement | OPTIONAL | REQUIRED | REQUIRED |
| Runtime metadata injection | OPTIONAL | REQUIRED | REQUIRED |
| Directory structure | OPTIONAL | REQUIRED | REQUIRED |
| Encrypted agent memory | OPTIONAL | REQUIRED | REQUIRED |
| Memory search algorithm | OPTIONAL | REQUIRED | REQUIRED |
| Memory expiration | OPTIONAL | REQUIRED | REQUIRED |
| Portable vault format | OPTIONAL | OPTIONAL | REQUIRED |
| Memory banks | OPTIONAL | OPTIONAL | REQUIRED |
| License enforcement | OPTIONAL | OPTIONAL | REQUIRED |
| MCP server interface | OPTIONAL | OPTIONAL | REQUIRED |
| Audit export (JSON/CSV) | OPTIONAL | OPTIONAL | OPTIONAL |

---

## Appendix A: JSON Schemas

Machine-readable JSON Schemas for all AVP v1.0 data types are available at:

- [`profile.schema.json`](schema/v1.0/profile.schema.json) — Permission profile
- [`vault-entry.schema.json`](schema/v1.0/vault-entry.schema.json) — Credential vault entry
- [`memory-entry.schema.json`](schema/v1.0/memory-entry.schema.json) — Memory entry
- [`audit-entry.schema.json`](schema/v1.0/audit-entry.schema.json) — Audit log entry
- [`session.schema.json`](schema/v1.0/session.schema.json) — Session tracking
- [`encrypted-envelope.schema.json`](schema/v1.0/encrypted-envelope.schema.json) — Ciphertext envelope (salt + iv + tag + data)
- [`portable-vault.schema.json`](schema/v1.0/portable-vault.schema.json) — Full portable vault format
- [`memory-portable.schema.json`](schema/v1.0/memory-portable.schema.json) — Memory-only portable format
- [`bank-descriptor.schema.json`](schema/v1.0/bank-descriptor.schema.json) — Memory bank descriptor
- [`license-descriptor.schema.json`](schema/v1.0/license-descriptor.schema.json) — License descriptor
- [`mcp-response.schema.json`](schema/v1.0/mcp-response.schema.json) — MCP tool response contract

---

## Appendix B: Example Profiles

### Restrictive (Trust Level: 10)

Denies everything except system variables. For untrusted or unknown agents.

```yaml
name: restrictive
description: Minimal access — denies everything except system vars
trustLevel: 10
ttlSeconds: 300
rules:
  - pattern: "*"
    access: deny
```

### Moderate (Trust Level: 50)

Allows common development variables, redacts cloud credentials.

```yaml
name: moderate
description: Balanced — allows dev vars, redacts secrets, denies cloud credentials
trustLevel: 50
ttlSeconds: 3600
rules:
  - pattern: "*"
    access: deny
  - pattern: NODE_ENV
    access: allow
  - pattern: NPM_*
    access: allow
  - pattern: DEBUG
    access: allow
  - pattern: LOG_LEVEL
    access: allow
  - pattern: PORT
    access: allow
  - pattern: HOST
    access: allow
  - pattern: DATABASE_URL
    access: redact
  - pattern: AWS_*
    access: redact
  - pattern: OPENAI_*
    access: redact
  - pattern: ANTHROPIC_*
    access: redact
```

### Permissive (Trust Level: 90)

Allows everything with full audit trail. For trusted agents.

```yaml
name: permissive
description: Full access with audit trail — allows everything, logs all access
trustLevel: 90
ttlSeconds: 86400
rules:
  - pattern: "*"
    access: allow
```

### CI Read-Only (Trust Level: 30)

Allows CI variables, denies all secrets.

```yaml
name: ci-readonly
description: Read-only CI environment — allows CI vars, denies all secrets
trustLevel: 30
ttlSeconds: 600
rules:
  - pattern: "*"
    access: deny
  - pattern: CI
    access: allow
  - pattern: CI_*
    access: allow
  - pattern: GITHUB_*
    access: allow
  - pattern: NODE_ENV
    access: allow
  - pattern: NPM_*
    access: allow
```

### Cloud Redact (Trust Level: 40)

Allows dev vars, redacts all cloud provider credentials.

```yaml
name: cloud-redact
description: Allows dev vars, redacts all cloud provider credentials
trustLevel: 40
ttlSeconds: 1800
rules:
  - pattern: "*"
    access: deny
  - pattern: NODE_ENV
    access: allow
  - pattern: PORT
    access: allow
  - pattern: HOST
    access: allow
  - pattern: DEBUG
    access: allow
  - pattern: AWS_*
    access: redact
  - pattern: GCP_*
    access: redact
  - pattern: AZURE_*
    access: redact
  - pattern: OPENAI_*
    access: redact
  - pattern: ANTHROPIC_*
    access: redact
  - pattern: DATABASE_URL
    access: redact
```

---

## Appendix C: Reference Implementation

The reference implementation of AVP v1.0 is [AgentVault v2](https://github.com/agentvault/agentvault), a TypeScript CLI tool and MCP server that implements **Level 3 (Extended)** conformance.

**Install:**
```bash
npm install -g agentvault
```

**Usage:**
```bash
# Core vault operations
agentvault init                              # Initialize vault
agentvault secret add AWS_KEY "sk-..."       # Add encrypted credential
agentvault wrap -p moderate "claude-code ."  # Run agent in sandbox
agentvault audit show                        # View access log
agentvault revoke --all                      # Emergency kill switch

# Memory operations
agentvault memory store my-key \
  --type knowledge \
  --tags "api,auth" \
  --content "OAuth 2.0 best practices..."    # Store a memory entry
agentvault memory query "oauth authentication" # Search memories
agentvault memory list                        # List all memory keys
agentvault memory remove my-key --dry-run     # Preview removal

# Portable vault
agentvault vault export --output backup.avault # Export encrypted vault
agentvault vault import backup.avault          # Import from portable vault

# MCP server
agentvault mcp start                          # Start MCP server (stdio)
```

---

## Appendix D: Stopword List

The following words MUST be excluded from keyword extraction (see SS7.1). Implementations MUST treat this list as case-insensitive.

```
the, a, an, and, or, but, in, on, at, to, for, of, with, by, from, as,
is, was, are, were, been, be, have, has, had, do, does, did, will, would,
could, should, may, might, can, shall, not, no, nor, so, if, then, else,
when, where, how, what, which, who, whom, this, that, these, those, it,
its, he, she, they, them, their, his, her, my, your, our, all, each,
every, both, few, more, most, other, some, such, than, too, very, just,
about, above, after, again, also, any, because, before, between, into,
only, over, same, still, through, under, until, while
```

Implementations MAY extend this list with additional language-specific stopwords but MUST include at minimum the words listed above.

---

## Appendix E: Search Algorithm Pseudocode

The following language-agnostic pseudocode defines the normative behavior of the memory search algorithm described in SS7.

### extractKeywords(content)

```
function extractKeywords(content: string) -> string[]:
    text = content.toLowerCase()
    tokens = split(text, /[\s\p{P}]+/u)       // split on whitespace + punctuation
    tokens = filter(tokens, t => length(t) >= 3) // remove short tokens
    tokens = filter(tokens, t => t not in STOPWORDS) // remove stopwords
    tokens = deduplicate(tokens)                // remove duplicates
    tokens = tokens[0..39]                      // truncate to max 40
    return tokens
```

### computeQueryHash(query)

```
function computeQueryHash(query: string) -> string:
    normalized = query.trim().toLowerCase()
    return hexEncode(SHA256(normalized))
```

### freshnessMultiplier(entry)

```
function freshnessMultiplier(entry: MemoryEntry) -> number:
    if entry.expiresAt is null:
        return 1.0
    ageHours = hoursSince(entry.addedAt)
    ttlHours = hoursBetween(entry.addedAt, entry.expiresAt)
    if ttlHours <= 0:
        return 0.0
    return max(0, 1 - ageHours / ttlHours)
```

### recencyBoost(entry)

```
function recencyBoost(entry: MemoryEntry) -> number:
    return 1 + (0.1 * min(entry.accessCount, 10) / 10)
```

### scoreEntry(entry, queryTokens)

```
function scoreEntry(entry: MemoryEntry, queryTokens: string[]) -> number:
    if length(queryTokens) == 0:
        return 0.0

    // Build searchable token set from keywords and lowercased tags
    entryTokens = set(entry.keywords)
    for tag in entry.tags:
        entryTokens.add(tag.toLowerCase())

    // Count matching tokens (exact match only)
    matchCount = 0
    for token in queryTokens:
        if token in entryTokens:
            matchCount = matchCount + 1

    matchRatio = matchCount / length(queryTokens)
    confidence = entry.confidence
    freshness = freshnessMultiplier(entry)
    boost = recencyBoost(entry)

    return matchRatio * confidence * freshness * boost
```

### searchMemories(entries, query, limit)

```
function searchMemories(entries: MemoryEntry[], query: string, limit: number = 10) -> MemoryEntry[]:
    now = currentTimestamp()

    // Step 0: Filter expired entries
    active = filter(entries, e => e.expiresAt is null or e.expiresAt > now)

    // Step 1: Check for exact query hash match
    queryHash = computeQueryHash(query)
    hashMatches = filter(active, e => e.queryHash == queryHash)
    if length(hashMatches) > 0:
        // Increment access counts for returned entries
        for entry in hashMatches:
            entry.accessCount = entry.accessCount + 1
        return hashMatches

    // Step 2: Extract query keywords
    queryTokens = extractKeywords(query)
    if length(queryTokens) == 0:
        return []

    // Step 3: Score all active entries
    scored = []
    for entry in active:
        score = scoreEntry(entry, queryTokens)
        if score >= 0.1:                        // Minimum threshold
            scored.append((entry, score))

    // Step 4: Sort by score DESC, then by addedAt DESC (newer first)
    sort(scored, by: (-score, -entry.addedAt))

    // Step 5: Truncate to limit
    results = scored[0..limit-1]

    // Step 6: Increment access counts for returned entries
    for (entry, score) in results:
        entry.accessCount = entry.accessCount + 1

    return [entry for (entry, score) in results]
```

---

*AVP is an open standard. Contributions welcome at [github.com/agentvault/agentvault](https://github.com/agentvault/agentvault).*
