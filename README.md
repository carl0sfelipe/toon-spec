# TOON — Token-Oriented Object Notation

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Spec Version](https://img.shields.io/badge/spec-v1.0-green.svg)](spec/toon-v1.md)
[![Status](https://img.shields.io/badge/status-draft-yellow.svg)]()

**An open standard for portable AI context.**

TOON lets you move your thinking between AI assistants, sessions, and tools without losing what matters. It's model-agnostic, runtime-agnostic, and designed to be simple enough for anyone to implement in an afternoon.

---

## The problem

You have a deep conversation with an AI assistant. You switch tools, start a new session, or collaborate with a teammate — and everything is gone. Your decisions, your reasoning, your context: lost.

TOON is a structured format that captures AI conversations as portable documents, with priority metadata so any runtime can decide what to keep when the context window is limited.

---

## Quick look

```json
{
  "version": "1.0",
  "format": "toon",
  "metadata": {
    "cluster_id": "b3d7e1a2-...",
    "session_ids": ["a1b2c3d4-..."],
    "created_at": "2025-06-15T14:30:00Z",
    "total_tokens": 847,
    "source_models": ["claude-3-5-sonnet"]
  },
  "segments": [
    {
      "id": "seg-0001",
      "role": "system",
      "content": "We decided to use Kafka for the event bus.",
      "token_count": 12,
      "source_model": "claude-3-5-sonnet",
      "source_session_id": "a1b2c3d4-...",
      "timestamp": "2025-06-15T14:00:00Z",
      "injection_priority": 85
    }
  ]
}
```

The key field is `injection_priority` (1–100). Every compliant runtime uses it to trim context intelligently — high-priority segments survive, low-priority ones get dropped first.

---

## Spec

→ [spec/toon-v1.md](spec/toon-v1.md)

---

## Examples

→ [examples/basic.toon.json](examples/basic.toon.json)

---

## Compliance levels

| Level | What it means |
|---|---|
| **Read** | Parse a TOON document, extract segments |
| **Write** | Produce a valid TOON document with all required fields |
| **Runtime** | Trim by `injection_priority` to fit a context window |
| **Full** | All of the above + `pinned` field support |

---

## Implementing TOON

The spec is intentionally minimal. Required fields on every segment: `id`, `role`, `content`, `token_count`, `source_model`, `source_session_id`, `timestamp`, `injection_priority`.

`injection_priority` is **mandatory and must never be null.**

---

## Reference implementation

[Oraculum](https://github.com/oraculum-ai/oraculum) is the reference implementation. It produces and consumes TOON documents natively.

---

## Contributing

Open an issue or PR. This is an open standard — we want broad adoption, not control.

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

Apache License 2.0. Use it, build on it, ship it.
