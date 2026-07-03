# Tonalli Connect

**Tonalli Connect** is an open, transport-agnostic protocol for establishing encrypted, explicitly authorized sessions between eCash applications and compatible wallets.

> WalletConnect can remain the bridge to external ecosystems. Tonalli Connect is the sovereign communication layer for Tonalli, xolosArmy, eCash applications, and future agents.

## Project status

**Research and specification phase — no production funds.**

Version `0.1` is limited to:

- pairing bootstrap;
- cryptographic session establishment;
- explicit account authorization;
- explicit human-approved message signing;
- session expiry and revocation;
- transport-independent protocol behavior.

Version `0.1` does **not** include:

- XEC transaction signing or broadcasting;
- ALP, SLP, Agora, aliases, or NFTs;
- delegated spending;
- autonomous agents;
- mainnet custody;
- custom cryptographic constructions.

## Security principles

1. Never invent cryptographic primitives.
2. The transport is not the protocol.
3. A pairing is not an authorized session.
4. A handshake is not user consent.
5. Wallet UI must derive meaning from the real payload.
6. Default deny for every capability.
7. Financial keys and Tonalli Connect identity keys are separate.
8. Static wallet identity is pairwise, not globally correlatable.
9. Every handshake uses fresh ephemeral keys.
10. Specifications and test vectors precede production networking.

## Repository layout

```text
docs/
  decisions/          Accepted architectural decisions
  tcips/              Tonalli Connect Improvement Proposals
packages/
  protocol/           Shared protocol types and transport contract
  transport-memory/   Deterministic in-memory transport for tests
  test-vectors/       Executable interoperability vectors
```

Planned later, after the TCIPs stabilize:

```text
packages/crypto-noise/
packages/dapp-sdk/
packages/wallet-sdk/
services/relay/
apps/interop-lab/
```

## Current roadmap

1. `TCIP-0001` — terminology, trust model, and threats.
2. `TCIP-0002` — pairing URI and bootstrap.
3. `TCIP-0003` — handshake, identity, and key lifecycle.
4. `TCIP-0004` — encrypted envelopes.
5. `TCIP-0005` — sessions and capabilities.
6. Test vectors.
7. Reference implementation using in-memory transport.
8. WebSocket relay only after the protocol works without a network.

## Development

Requirements:

- Node.js 20 or newer
- pnpm 10

```bash
pnpm install
pnpm typecheck
pnpm test
pnpm build
```

## Packages

### `@xolosarmy/tonalli-connect-protocol`

Contains transport-independent types and contracts. It intentionally contains no network or cryptographic implementation.

### `@xolosarmy/tonalli-connect-transport-memory`

A minimal test transport used to prove that protocol state is independent of WebSocket connection state.

### `@xolosarmy/tonalli-connect-test-vectors`

Schemas and fixtures for deterministic positive and negative interoperability vectors.

## License

MIT. See [LICENSE](LICENSE).

## Security

Do not use this repository to protect real funds. See [SECURITY.md](SECURITY.md).
