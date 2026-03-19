# AVP v1.0 Test Vectors

This document provides reference test vectors for implementers to verify conformance with the AVP specification. Each section maps to a specification section and provides deterministic inputs and expected outputs.

---

## 1. Pattern Matching (SS3.3)

### 1.1 Wildcard

| Input (varName) | Pattern | Expected |
|-----------------|---------|----------|
| `AWS_SECRET_KEY` | `*` | `true` |
| `NODE_ENV` | `*` | `true` |
| (empty string) | `*` | `true` |

### 1.2 Prefix Match

| Input (varName) | Pattern | Expected |
|-----------------|---------|----------|
| `AWS_SECRET_KEY` | `AWS_*` | `true` |
| `AWS_REGION` | `AWS_*` | `true` |
| `AWS_` | `AWS_*` | `true` |
| `AWSS_KEY` | `AWS_*` | `false` |
| `aws_secret_key` | `AWS_*` | `false` |
| `GCP_KEY` | `AWS_*` | `false` |

### 1.3 Exact Match

| Input (varName) | Pattern | Expected |
|-----------------|---------|----------|
| `NODE_ENV` | `NODE_ENV` | `true` |
| `NODE_ENVS` | `NODE_ENV` | `false` |
| `node_env` | `NODE_ENV` | `false` |
| `NODE_EN` | `NODE_ENV` | `false` |

---

## 2. Rule Evaluation — Last-Match-Wins (SS3.4)

### 2.1 Basic Evaluation

**Profile rules (in order):**
```yaml
rules:
  - pattern: "*"
    access: deny
  - pattern: NODE_ENV
    access: allow
  - pattern: AWS_*
    access: redact
```

| Input (varName) | Expected Decision | Reasoning |
|-----------------|-------------------|-----------|
| `NODE_ENV` | `allow` | Matches rules 1 (deny) and 2 (allow); last match wins → allow |
| `AWS_SECRET_KEY` | `redact` | Matches rules 1 (deny) and 3 (redact); last match wins → redact |
| `DATABASE_URL` | `deny` | Matches only rule 1 (deny) → deny |
| `AWS_REGION` | `redact` | Matches rules 1 (deny) and 3 (redact); last match wins → redact |

### 2.2 Override Evaluation

**Profile rules (in order):**
```yaml
rules:
  - pattern: "*"
    access: deny
  - pattern: AWS_*
    access: redact
  - pattern: AWS_REGION
    access: allow
```

| Input (varName) | Expected Decision | Reasoning |
|-----------------|-------------------|-----------|
| `AWS_SECRET_KEY` | `redact` | Matches rules 1, 2; last match = rule 2 → redact |
| `AWS_REGION` | `allow` | Matches rules 1, 2, 3; last match = rule 3 → allow |

### 2.3 No Match

**Profile rules:**
```yaml
rules:
  - pattern: NODE_ENV
    access: allow
```

| Input (varName) | Expected Decision | Reasoning |
|-----------------|-------------------|-----------|
| `DATABASE_URL` | `deny` | No rules match → default is deny |

---

## 3. System Variable Bypass (SS4.2)

The following variables MUST always receive the `system` decision regardless of profile rules:

```
PATH, HOME, USER, SHELL, TERM, LANG, LC_ALL, TMPDIR, NODE_PATH
```

**Test:** Given a profile with `pattern: "*", access: deny`, the variable `PATH` MUST still receive the `system` decision and pass through.

---

## 4. Redaction Token Format (SS4.3)

**Valid tokens:**
- `VAULT_REDACTED_a1b2c3d4` (8 hex chars = 4 bytes, minimum)
- `VAULT_REDACTED_a1b2c3d4e5f6a7b8` (16 hex chars = 8 bytes)
- `VAULT_REDACTED_00000000` (valid hex, all zeros)

**Invalid tokens:**
- `VAULT_REDACTED_a1b2c3` (6 hex chars = 3 bytes, below minimum)
- `VAULT_REDACTED_` (no hex)
- `REDACTED_a1b2c3d4` (wrong prefix)
- `VAULT_REDACTED_GHIJKL` (not valid hex)

**Uniqueness:** Two different variables redacted in the same session MUST produce different tokens.

---

## 5. Keyword Extraction (SS7.1)

### 5.1 Basic Extraction

**Input:** `"OpenAI GPT-4 rate limits: 10,000 tokens per minute"`

**Steps:**
1. Lowercase: `"openai gpt-4 rate limits: 10,000 tokens per minute"`
2. Split on whitespace + punctuation: `["openai", "gpt", "4", "rate", "limits", "10", "000", "tokens", "per", "minute"]`
3. Filter < 3 chars: `["openai", "gpt", "rate", "limits", "000", "tokens", "per", "minute"]`
4. Remove stopwords (`per` is a stopword): `["openai", "gpt", "rate", "limits", "000", "tokens", "minute"]`
5. Deduplicate: (no duplicates)
6. Truncate to 40: (no truncation needed)

**Expected output:** `["openai", "gpt", "rate", "limits", "000", "tokens", "minute"]`

### 5.2 Short Token Filtering

**Input:** `"I am an AI"`

**Steps:**
1. Lowercase: `"i am an ai"`
2. Split: `["i", "am", "an", "ai"]`
3. Filter < 3 chars: `[]` (all tokens are 1-2 characters)

**Expected output:** `[]`

### 5.3 Duplicate Handling

**Input:** `"error error error handling error"`

**Steps:**
1. Lowercase: `"error error error handling error"`
2. Split: `["error", "error", "error", "handling", "error"]`
3. Filter < 3 chars: (all >= 3)
4. Remove stopwords: (none are stopwords)
5. Deduplicate: `["error", "handling"]`

**Expected output:** `["error", "handling"]`

### 5.4 Stopword Removal

**Input:** `"the quick brown fox and the lazy dog"`

1. Lowercase: `"the quick brown fox and the lazy dog"`
2. Split: `["the", "quick", "brown", "fox", "and", "the", "lazy", "dog"]`
3. Filter < 3 chars: `["the", "quick", "brown", "fox", "and", "the", "lazy", "dog"]`
4. Remove stopwords (`the`, `and`): `["quick", "brown", "fox", "lazy", "dog"]`
5. Deduplicate: (no duplicates)

**Expected output:** `["quick", "brown", "fox", "lazy", "dog"]`

### 5.5 Truncation at 40

**Input:** A string that produces 50 unique non-stopword tokens of 3+ characters.

**Expected output:** Only the first 40 tokens (in order of first occurrence).

---

## 6. Query Hash (SS7.2)

### 6.1 Hash Computation

**Input query:** `"OAuth authentication best practices"`

**Steps:**
1. Trim: `"OAuth authentication best practices"`
2. Lowercase: `"oauth authentication best practices"`
3. SHA-256: compute hash

**Expected hash:** `e5e9fa1ba31ecd1ae84f75caaa474f3a663f05f4e51d8024a23aed9db0c0e36a`

Implementations can verify: `SHA256("oauth authentication best practices")` = the above hex string.

### 6.2 Normalization

These queries MUST produce the same hash:
- `"OAuth authentication best practices"`
- `"  OAuth authentication best practices  "` (leading/trailing whitespace)
- `"OAUTH AUTHENTICATION BEST PRACTICES"` (case insensitive)

These MUST produce different hashes:
- `"OAuth authentication best practices"`
- `"OAuth authentication best practice"` (different content)

---

## 7. Scoring Algorithm (SS7.3)

### 7.1 Full Score Calculation

**Entry:**
```json
{
  "keywords": ["oauth", "authentication", "tokens", "jwt"],
  "tags": ["security", "API"],
  "confidence": 0.9,
  "addedAt": "2026-03-01T00:00:00Z",
  "expiresAt": null,
  "accessCount": 5
}
```

**Query tokens:** `["oauth", "jwt", "security"]`

**Calculation:**
- `matchingKeywords`: "oauth" (in keywords), "jwt" (in keywords), "security" (in tags lowercased) = 3
- `queryTokens.length`: 3
- `matchRatio`: 3/3 = 1.0
- `confidence`: 0.9
- `freshnessMultiplier`: 1.0 (no expiresAt)
- `recencyBoost`: 1 + (0.1 * min(5, 10) / 10) = 1 + 0.05 = 1.05
- `score`: 1.0 * 0.9 * 1.0 * 1.05 = **0.945**

### 7.2 Partial Match

**Entry keywords:** `["oauth", "authentication"]`, tags: `[]`, confidence: 0.8, no expiry, accessCount: 0

**Query tokens:** `["oauth", "jwt", "security"]`

- `matchRatio`: 1/3 = 0.333
- `confidence`: 0.8
- `freshnessMultiplier`: 1.0
- `recencyBoost`: 1.0
- `score`: 0.333 * 0.8 * 1.0 * 1.0 = **0.267**

### 7.3 Below Threshold

**Entry keywords:** `["database"]`, tags: `[]`, confidence: 0.5, no expiry, accessCount: 0

**Query tokens:** `["oauth", "jwt", "security", "tokens", "api"]`

- `matchRatio`: 0/5 = 0.0
- `score`: 0.0 * 0.5 * 1.0 * 1.0 = **0.0**
- **Result:** Excluded (below 0.1 threshold)

### 7.4 Freshness Decay

**Entry:** addedAt = 100 hours ago, expiresAt = 200 hours from addedAt (i.e., 100 hours remaining)

- `ageHours`: 100
- `ttlHours`: 200
- `freshnessMultiplier`: max(0, 1 - 100/200) = **0.5**

**Entry:** addedAt = 200 hours ago, expiresAt = 200 hours from addedAt (i.e., 0 hours remaining)

- `ageHours`: 200
- `ttlHours`: 200
- `freshnessMultiplier`: max(0, 1 - 200/200) = **0.0** → entry is expired, MUST be excluded

### 7.5 Recency Boost Range

| accessCount | recencyBoost |
|-------------|--------------|
| 0 | 1.000 |
| 1 | 1.010 |
| 5 | 1.050 |
| 10 | 1.100 |
| 100 | 1.100 (capped at min(100, 10) = 10) |

---

## 8. Session Metadata Injection (SS9.3)

After session creation, the following environment variables MUST be present in the agent's environment:

| Variable | Example Value |
|----------|---------------|
| `AGENTVAULT_SESSION` | `550e8400-e29b-41d4-a716-446655440000` |
| `AGENTVAULT_PROFILE` | `moderate` |
| `AGENTVAULT_TRUST` | `50` |

These variables MUST NOT be subject to profile rules (they always pass through).

---

## 9. Portable Vault Schema Validation (SS10.4)

### 9.1 Valid Full Vault

```json
{
  "schema": "agentvault-portable/1.0",
  "exportedAt": "2026-03-09T14:00:00Z",
  "entries": [
    { "key": "AWS_KEY", "value": "sk-abc", "addedAt": "2026-03-01T00:00:00Z" }
  ],
  "memories": []
}
```
**Expected:** Valid.

### 9.2 Valid Memory-Only Vault

```json
{
  "schema": "agentvault-memory/1.0",
  "exportedAt": "2026-03-09T14:00:00Z",
  "memories": [
    {
      "key": "test",
      "vaultType": "memory",
      "memoryType": "knowledge",
      "tags": [],
      "keywords": ["test"],
      "content": "Test content",
      "confidence": 1.0,
      "accessCount": 0,
      "addedAt": "2026-03-09T14:00:00Z"
    }
  ]
}
```
**Expected:** Valid.

### 9.3 Invalid — Unknown Schema

```json
{
  "schema": "agentvault-portable/2.0",
  "exportedAt": "2026-03-09T14:00:00Z",
  "entries": [],
  "memories": []
}
```
**Expected:** Rejected. Unknown schema identifier.

---

## 10. Encryption Envelope (SS5.3)

### 10.1 Field Validation

**Valid envelope:**
```json
{
  "salt": "a1b2c3d4e5f6a7b8a1b2c3d4e5f6a7b8a1b2c3d4e5f6a7b8a1b2c3d4e5f6a7b8",
  "iv": "0123456789abcdef01234567",
  "tag": "abcdef0123456789abcdef0123456789",
  "data": "deadbeef..."
}
```

**Salt requirements:**
- MUST be hex-encoded
- MUST be exactly 64 hex characters (32 bytes)

**IV requirements:**
- MUST be hex-encoded
- MUST be at least 24 hex characters (12 bytes)
- RECOMMENDED: 32 hex characters (16 bytes)
- MUST be regenerated on every write

### 10.2 IV Reuse Detection

If an implementation writes to the same vault file twice, the `iv` field MUST be different in each write. The `salt` field MAY remain the same (it is generated once at file creation).
