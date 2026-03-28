# TOON Specification — v1.0

**Token-Oriented Object Notation**
Apache License 2.0

---

## Overview

TOON is an open, model-agnostic format for representing AI context as a portable, structured document. It enables seamless context transfer between AI assistants, sessions, and tools — preserving the semantic value of a conversation rather than just its raw text.

**Core principle:** every segment has an `injection_priority` that lets any compliant runtime decide what to include when the context window is limited.

---

## Document Structure

```json
{
  "version": "1.0",
  "format": "toon",
  "metadata": {
    "cluster_id": "uuid-v4",
    "session_ids": ["uuid-v4", "..."],
    "created_at": "ISO-8601",
    "total_tokens": 12400,
    "source_models": ["gpt-4o", "claude-3-5-sonnet"]
  },
  "segments": [ /* ToonSegment[] */ ]
}
```

---

## ToonSegment

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `string` (UUID v4) | ✅ | Unique segment identifier |
| `role` | `"user" \| "assistant" \| "system" \| "tool"` | ✅ | Message role |
| `content` | `string` | ✅ | Raw text content |
| `token_count` | `number` | ✅ | Estimated token count for this segment |
| `source_model` | `string` | ✅ | Model that generated (or received) this segment |
| `source_session_id` | `string` (UUID v4) | ✅ | Session this segment originated from |
| `timestamp` | `string` (ISO-8601) | ✅ | When the segment was created |
| `injection_priority` | `number` (1–100) | ✅ | **Never null.** Higher = injected first when trimming. |
| `pinned` | `boolean` | — | Phase 2. If `true`, never trimmed regardless of priority. |

### injection_priority

`injection_priority` is **mandatory and must never be null**. Recommended values:

| Range | Meaning |
|---|---|
| 90–100 | Critical system context, identity, hard constraints |
| 70–89 | Active task context, recent decisions |
| 50–69 | Supporting context, background info |
| 30–49 | Historical context, older sessions |
| 1–29 | Archival — included only if budget allows |

Runtimes MUST respect injection_priority when trimming segments to fit a context window.

---

## Compliance Levels

| Level | Requirement |
|---|---|
| **Read** | Can parse a TOON document and extract segments |
| **Write** | Can produce a valid TOON document with all required fields |
| **Runtime** | Implements injection_priority-based trimming |
| **Full** | Read + Write + Runtime + preserves `pinned` field |

---

## Versioning

The `version` field is `"1.0"` for this specification. Future versions will be additive (new optional fields). Breaking changes will increment the major version.

---

## License

Apache License 2.0. See [LICENSE](../LICENSE).
