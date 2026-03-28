# Contributing to TOON

TOON is an open standard. Contributions are welcome and encouraged.

## What we're looking for

- **Compliance implementations** — parsers, serializers, or runtime trimmers in any language
- **Spec clarifications** — ambiguities, edge cases, or missing guidance
- **New examples** — real-world `.toon.json` files showing different use cases
- **Tooling** — validators, converters, SDKs

## Process

1. Open an issue to discuss before submitting large changes
2. For spec changes, explain the use case and why the current spec doesn't cover it
3. PRs for new compliance implementations welcome — we'll link them from the README

## Spec change criteria

Changes to `spec/toon-v1.md` that add **optional** fields are low-friction — open a PR.

Changes that affect **required** fields or **runtime behavior** need broader discussion first — open an issue.

Breaking changes increment the major version (`2.0`). We aim to avoid them.

## Code of conduct

Be direct, be kind. We're building infrastructure for AI context portability — the goal is adoption, not ego.
