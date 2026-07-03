# Security policy

Tonalli Connect is currently an experimental protocol and reference implementation.

## Current boundary

Do not use this code with:

- real wallet seeds;
- production private keys;
- mainnet transaction signing;
- transaction broadcasting;
- autonomous spending;
- custody of user funds.

## Reporting

Report security issues privately to the xolosArmy maintainers. Do not open a public issue containing an exploit, private key, seed phrase, personal information, or a working attack against a deployed system.

## Design requirements

Security-sensitive changes require:

- a linked TCIP or architectural decision;
- positive and negative test vectors;
- tests for replay, expiry, cross-session confusion, and malformed input;
- explicit size and resource limits;
- independent review before production use.

The repository must not implement custom cryptographic primitives. Cryptographic protocol code must use a reviewed library and a fully specified suite.
