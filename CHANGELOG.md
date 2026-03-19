# AVP Specification Changelog

## v1.0.1 — 2026-03-17

### Fixes
- Fixed LICENSE file (Apache 2.0 → MIT to match spec header)
- Fixed spec status from "Draft" to "Stable"
- Fixed schema filename references in Appendix A (`portable-memory` → `memory-portable`, `license` → `license-descriptor`, `mcp-error` → `mcp-response`)
- Fixed bank descriptor schema: `previewEntries` now uses `contentPreview` and `tags` fields to match spec examples; `price` field changed from string to object with `amount`, `currency`, `chain`
- Fixed conformance levels in README (correctly shows 3 levels with proper feature grouping)
- Fixed MCP tool count in README (11 → 12)
- Increased minimum redaction token entropy from 4 bytes to 8 bytes (16 hex characters)

### Spec Clarifications
- Keyword extraction: specified ECMAScript regex semantics, clarified "fewer than 3" means strictly < 3, added diacritics note for stopword matching, defined CJK unigram/bigram extraction algorithm with Unicode ranges
- Concurrency protocol: added lockfile mechanism options, 5-second timeout requirement, stale lock detection, and failure handling rules
- Passphrase resolution: added edge case handling for empty env vars, empty/unreadable passphrase files, and non-TTY stdin
- MCP tool catalog: expanded from summary table to full parameter specifications with types, required/optional, and return value schemas for all 12 tools
- Audit query interface: clarified AND semantics for combined filters, added SHOULD for action and timestamp range filtering
- Added SSE transport security section (SS14.9) requiring TLS in production

### New Files
- Added `SECURITY.md` with threat model, responsible disclosure process, and known limitations
- Added `tests/test-vectors.md` with reference inputs/outputs for pattern matching, rule evaluation, keyword extraction, query hash, scoring algorithm, and schema validation

## v1.0 — 2026-03-17

- Initial release: profiles, access decisions, encrypted vault, audit trail, sessions, encrypted agent memory, memory search, portable vault format, memory banks & licensing, MCP server interface
