# Crypto Runtime — Console UX and Frontend Deployment Design

**Status:** Design specification only. No frontend has been built or deployed by this document.  
**Target:** Responsive web console, with a Vercel-hosted frontend considered for a later approved deployment.  
**Principle:** Read-only by default; explicit, informed approval for every value-moving action.

## 1. Experience direction

A professional financial technology interface: calm, precise, high-trust, accessible and mobile-first. Use a restrained graphite/charcoal foundation, clear typography, strong contrast, crisp surfaces and disciplined status colors. Avoid casino styling, speculative price hype, flashing charts, manipulative urgency or ambiguous action labels.

The interface must make network, asset, recipient, amount, fee, approval scope and transaction status unmistakable.

## 2. Information architecture

Primary navigation:
- Overview
- Wallets
- Assets
- Activity
- Networks
- Security
- Settings

Do not show features that are not implemented and enabled for the current environment. Custody, exchange, trading, bridge, staking and fiat rails must not appear as available actions unless separately approved, built and legally cleared.

## 3. Overview page

Header:
- Product name and environment indicator (DEVELOPMENT / TESTNET / STAGING / PRODUCTION).
- Active network and connection health.
- Wallet connection state.
- Account menu and security status.

Main content:
- Total portfolio value only when reliable prices and valuation timestamps are available; otherwise show token quantities and clearly label valuation unavailable.
- Asset summary with token, network, balance, source and last-updated time.
- Recent activity with pending/confirmed/failed states and explorer links.
- Network/provider health panel with last successful check.
- Security notices and actionable warnings.

Never imply balances are guaranteed, real-time or complete if the source is delayed, partial or unavailable. Show the source and freshness.

## 4. Wallets page

- Connect wallet using a supported wallet connector.
- Display public account address with copy and truncation controls.
- Show connected network and chain ID.
- Explain whether the account is user-controlled or provider-custodied.
- Provide disconnect and session-revoke actions.
- Never request a seed phrase or private key in the web page, form, support chat or telemetry.

## 5. Assets page

- Token symbol and full name.
- Network and contract address where applicable.
- Quantity, decimals and valuation source/time when available.
- Token metadata verification status.
- Unknown or unverified tokens clearly marked; do not promote them as trusted assets.
- No trade or swap button in the initial read-only release.

## 6. Activity page

Each activity row/detail must include:
- Transaction hash and explorer link.
- Chain/network and chain ID.
- From/to or contract.
- Asset and amount where decoded reliably.
- Network fee and fee asset where available.
- Submission and confirmation timestamps.
- State: draft, awaiting approval, submitted, pending, confirmed, failed, replaced, or unknown.
- Data source and last reconciliation time.

Do not label a transaction confirmed based only on a wallet popup or RPC submission response.

## 7. Transaction review flow — later phase, initially disabled

1. User selects an explicitly supported action.
2. Show network, asset, amount, recipient/contract, fee estimate and any token approval.
3. Decode calldata and display human-readable effects.
4. Show simulation result, warnings and data freshness.
5. Require explicit confirmation in the connected wallet or approved custody workflow.
6. Show submitted hash and monitor confirmation.

If decoding, simulation or provider checks fail, disable approval rather than hiding the warning. No blind signing. No unlimited token approvals by default. Destination allowlists and amount limits should be available where the product risk model requires them.

## 8. Responsive layout and accessibility

- Mobile-first; all key actions usable at 320px width and above.
- No horizontal overflow for tables; use stacked activity cards on narrow screens.
- Keyboard navigation, visible focus, semantic labels and accessible dialogs.
- Do not rely on color alone for statuses.
- Provide clear empty, loading, offline, stale-data and error states.
- Confirm destructive actions and provide a clear cancellation path.

## 9. Frontend architecture recommendation

When implementation is authorized:
- Build a separate frontend application; do not add UI code to this interface-only repository.
- Use TypeScript and a maintained React/Next.js stack, with schema validation shared through versioned contracts.
- Keep provider credentials and secrets server-side; never expose private API keys in browser bundles.
- Frontend calls an authenticated API edge. It must not connect directly to privileged runtime services.
- Add environment banners and separate configuration for local development, testnet, staging and production.
- Add automated accessibility, component, integration and end-to-end tests.

## 10. Vercel deployment boundary

Vercel may host the public frontend after the app exists and security review permits it. Hosting the frontend on Vercel does not make the crypto runtime secure or production-ready.

- Do not put signing keys, seed phrases, custody secrets, private RPC credentials or privileged service tokens in client-side environment variables.
- Use separate Vercel projects/environments or equivalent isolation for preview, staging and production.
- Preview deployments must use mock data or testnet-only credentials.
- Production promotion must be explicit and audited.
- Configure domain protection, headers, rate limits/WAF as appropriate, dependency scanning and secret scanning.
- Keep transaction execution, signing and sensitive policy enforcement behind separately secured services.

No deployment, domain change, production credential setup or paid service activation is authorized by this document.

## 11. Design acceptance criteria

The page design is ready for implementation only when:
- The supported product use cases and user roles are approved.
- The API contracts and data provenance are defined.
- Read-only and value-moving features are visually distinct.
- All states (including stale/offline/unknown) are designed.
- Wallet connection and transaction review threat models are reviewed.
- Accessibility and mobile checks are included.
- Unimplemented controls are hidden or visibly disabled with a reason.
