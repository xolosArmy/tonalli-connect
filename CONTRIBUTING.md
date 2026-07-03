# Contributing

Tonalli Connect is specification-first.

## Before writing code

1. Read `docs/tcips/TCIP-0001.md`.
2. Read `docs/decisions/D-001-D-008.md`.
3. Identify the TCIP that authorizes the behavior.
4. Avoid resolving open protocol questions silently in implementation code.

## Branches

Use focused branches:

```text
codex/tcip-0002-bootstrap
codex/tcip-0003-noise-model
codex/protocol-types
codex/memory-transport
```

## Commit style

Use Conventional Commits:

```text
docs(tcip): define pairing bootstrap invariants
feat(protocol): add branded session identifiers
test(vectors): reject expired pairing fixture
fix(memory): make duplicate delivery deterministic
```

## Pull request requirements

A pull request should include:

- scope and non-goals;
- linked TCIP or decision;
- security impact;
- tests;
- commands run;
- unresolved questions.

Do not mix a protocol decision, implementation, relay deployment, and wallet UI in one pull request.
