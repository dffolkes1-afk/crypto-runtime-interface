# Crypto Runtime Interface

Public interface-only contracts for blockchain, crypto payments, wallets, and custody systems.

**Repository status: INTERFACE FOUNDATION ONLY — NOT A LIVE CRYPTO SERVICE.**

## Scope
- Wallet and transaction boundaries
- Smart contract interaction interfaces
- Custody and signing abstractions
- Versioned, language-neutral runtime integration contracts

## Exclusions
- No private keys or seed phrases
- No signing logic or key custody implementation
- No chain execution or transaction broadcasting
- No customer state or memory
- No exchange, trading, token issuance, lending, staking or bridge implementation

All executable implementations belong in separately scoped private or sovereign runtimes. This repository must remain safe to publish and must never contain production secrets or customer financial data.

## Architecture and delivery documents

- [Architecture and implementation boundaries](docs/ARCHITECTURE-AND-IMPLEMENTATION-BOUNDARIES.md)
- [Crypto console UX and frontend deployment design](docs/CRYPTO-CONSOLE-UX-DESIGN.md)
- [Security threat model and minimum controls](docs/SECURITY-THREAT-MODEL-AND-CONTROLS.md)
- [Launch readiness register](docs/LAUNCH-READINESS-REGISTER.md)

## Runtime separation

This repository is the crypto interface boundary in the wider runtime family. Government, banking and crypto interfaces remain separate. Shared runtime infrastructure may provide common adapter conventions, identity, observability and policy enforcement, but must not create cross-domain access or shared financial state.

The contracts are language-independent. Implementations may use appropriate polyglot runtimes, including Node.js, Python, Nimrod, Rust, Go or other reviewed languages. No language is mandated for every component.

## Launch status

The current repository contains interface documentation and a launch/design baseline. It does not demonstrate a working wallet, live balances, transaction execution, custody, signing, mainnet integration or production deployment.

The initial implementation should be a read-only/testnet vertical slice. Production value movement requires explicit feature-scoped approval, independent security review, provider due diligence, operational readiness and applicable jurisdiction-specific authorization.

A frontend may later be hosted on Vercel, but frontend hosting does not make the runtime production-ready. See the UX design and launch register before implementation or deployment.
