# Crypto Runtime — Architecture and Implementation Boundaries

**Status:** Architecture baseline; not an implemented or live financial service.  
**Repository role:** Public interface contracts and architecture handoff.  
**Related repositories:** `core-runtime-interface`, `runtime-adapter-kit`, `runtime-interface-map`, `bank-runtime-interface`, `gov-runtime-interface`.

## 1. Product intent

Build a modular, provider-independent crypto runtime that can connect approved blockchain networks, wallets, transaction services, custody providers, and smart-contract integrations through explicit interfaces.

The goal is a reliable runtime boundary, not a single monolithic blockchain engine. The architecture must remain polyglot: contracts are language-neutral and implementations may use suitable runtimes, including Node.js, Python, Nimrod, Rust, Go, or other reviewed languages. No language is mandated for every component.

## 2. Repository truth

The current repository is a small public interface-only repository. Its README defines wallet and transaction boundaries, smart-contract interaction interfaces, and custody/signing abstractions. It explicitly excludes private keys, signing logic, chain execution, state, and memory.

Therefore:
- This repository is not a deployed runtime.
- It does not currently prove that wallet connection, balances, transfers, custody, or smart-contract calls work.
- Do not place private keys, signing code, customer records, transaction execution, or secrets in this public interface repository.
- Put executable services in a separately scoped private implementation repository after the owner approves its creation and access model.

## 3. Logical architecture

1. **Client experience** — web/mobile application; presents balances, activity, network status, transaction intents and security warnings.
2. **API edge** — authenticated API boundary, rate limits, request validation, idempotency and abuse controls.
3. **Runtime coordinator** — routes typed requests to capability adapters; enforces policy, timeouts, retries and audit metadata.
4. **Chain adapters** — network-specific read/broadcast interfaces; validate chain identity and provider health.
5. **Wallet adapters** — connect to user-controlled wallets or approved wallet providers. The application must not ask users to paste seed phrases or private keys.
6. **Signing boundary** — signing remains in a user-controlled wallet, hardware wallet, or independently assessed custody/MPC provider. The runtime receives only the minimum response needed to continue.
7. **Transaction policy** — validates destination, chain, asset, amount, fee, limits, simulation result and approval requirements before a transaction can be presented for signing.
8. **Event and reconciliation service** — tracks submitted, pending, confirmed, failed and replaced transactions; reconciles provider data against chain state.
9. **Audit and observability** — records actor, request ID, policy decision, provider, chain ID, transaction hash and outcome. Never log secrets, seed phrases, private keys, authentication tokens or unredacted sensitive payloads.

## 4. Trust boundaries

- A browser or mobile client is untrusted.
- RPC providers, indexers, bridges, oracles and third-party APIs are external dependencies, not sources of unquestioned truth.
- A connected wallet is the signing authority; the runtime must not misrepresent what it is asking the wallet to sign.
- The interface, decoded transaction and independently simulated transaction must agree before high-risk actions are enabled.
- Test, staging and production environments must be isolated. Test credentials and test assets must never authorize mainnet value movement.
- Public interface repositories and private implementation repositories must remain separate.

## 5. Core request lifecycle

1. Authenticate the user and authorize the requested capability.
2. Resolve and validate the target chain/network and asset.
3. Fetch required state from configured providers; record provider and freshness.
4. Construct a typed transaction intent without signing it.
5. Apply policy: destination rules, amount limits, fees, token approval scope, risk flags and user permissions.
6. Simulate or independently inspect the proposed state change where supported.
7. Render a human-readable review showing chain, asset, amount, recipient/contract, fee, approval scope and consequences.
8. Obtain explicit user approval through the connected wallet or approved custody workflow.
9. Submit only the approved payload; enforce idempotency and prevent accidental duplicate submission.
10. Track confirmation and reconcile the final result. Surface failures and uncertain states honestly.

Any mismatch between the human-readable review, decoded payload and simulation is a stop condition.

## 6. Initial delivery sequence

### Phase 0 — contract and threat-model baseline
- Define versioned, language-neutral schemas for health, capabilities, network, wallet session, asset balance, transaction intent, quote/fee, simulation, approval, transaction status and audit event.
- Define error taxonomy, idempotency semantics, pagination, timestamps and correlation IDs.
- Define supported networks and explicitly unsupported operations.
- Complete threat model and security review.

### Phase 1 — read-only runtime
- Network health and chain identity checks.
- Wallet connection through supported wallet standards/providers.
- Read-only account and asset views.
- Transaction history with provider/source and freshness indicators.
- No custody, private-key handling, signing service, bridge or transfer execution.

### Phase 2 — user-approved transaction flow
- Build transaction intent and fee quote.
- Decode and simulate transaction.
- Display a clear review.
- Request signing in the user's wallet.
- Broadcast and reconcile only after explicit approval.
- Start on testnets and test assets only.

### Phase 3 — controlled production capability
- Independent security assessment and operational rehearsal.
- Jurisdiction and service classification review.
- Provider assurance and incident agreements.
- Limited rollout with strict limits, monitoring, pause/disable controls and support procedures.
- Expand only after measurable release gates pass.

Custody, exchange, fiat conversion, token issuance, lending, staking, bridging and investment features are separate product decisions. They are not implied by this runtime baseline.

## 7. Polyglot runtime rules

- Contracts must not depend on a specific implementation language.
- Adapters declare supported capabilities, chain IDs, versions, limits and health.
- Use stable serialization (JSON over HTTP initially; protocol choice can evolve with measured need).
- Every adapter must have contract tests and conformance fixtures.
- Runtime coordinator owns policy and request lifecycle; adapters do not bypass policy.
- Fail closed for unknown networks, unknown assets, invalid signatures, stale critical data and policy failures.
- A provider outage must not silently trigger a different chain or unreviewed signing path.

## 8. Required implementation evidence

Do not mark a feature complete without:
- source code and versioned contract,
- automated tests and reproducible CI result,
- security and failure-mode review,
- documented environment configuration,
- logs/metrics with sensitive-data redaction,
- test evidence on the intended network,
- operational owner and rollback/disable procedure.

## 9. Non-goals for this repository

This public repository must not become:
- a wallet that stores seed phrases,
- a key vault or signing service,
- an exchange or trading engine,
- a custody provider,
- a bridge implementation,
- a token issuer,
- a live production service.

Those capabilities, if ever approved, require separate product, legal, security and operational design.
