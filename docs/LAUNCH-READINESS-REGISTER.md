# Crypto Runtime — Launch Readiness Register

**Current status: PRE-LAUNCH / INTERFACE FOUNDATION ONLY**  
**Production value movement: NOT APPROVED**  
**Frontend deployment: NOT STARTED / NOT APPROVED**

This register is evidence-based. Do not change a status to complete without a verifiable artifact, test, approval or named accountable owner.

| ID | Requirement | Status | Evidence required |
|---|---|---|---|
| CR-01 | Confirm product scope, user roles and jurisdictions | NOT STARTED | Approved product brief and jurisdiction assessment |
| CR-02 | Public interface boundary documented | PARTIAL | Existing README plus architecture document |
| CR-03 | Versioned API/schema contracts | NOT STARTED | Schemas, compatibility policy and contract tests |
| CR-04 | Private implementation repository and ownership boundary | NOT STARTED | Approved repository, access model and README |
| CR-05 | Read-only runtime and provider adapters | NOT STARTED | Working code, tests and testnet/read-only evidence |
| CR-06 | Wallet connection integration | NOT STARTED | Supported-wallet matrix and tested connection/disconnect |
| CR-07 | Network and asset verification | NOT STARTED | Chain allowlist, token verification and provider cross-check |
| CR-08 | Transaction intent, decoding and simulation | NOT STARTED | Test fixtures and mismatch stop-condition tests |
| CR-09 | Signing/custody model | NOT STARTED | Approved non-custodial or independently assessed custody design |
| CR-10 | Identity, session security and admin controls | NOT STARTED | Security tests, MFA and least-privilege evidence |
| CR-11 | Threat model and independent security review | PARTIAL | Threat-model baseline; independent review still required |
| CR-12 | Frontend console design | DOCUMENTED | UX design specification; implementation not started |
| CR-13 | Accessibility and responsive tests | NOT STARTED | Automated and manual test evidence |
| CR-14 | Vercel preview/staging isolation | NOT STARTED | Separate environments and test-only credentials |
| CR-15 | Production infrastructure and monitoring | NOT STARTED | Approved architecture, runbooks, alerts and recovery tests |
| CR-16 | Legal/regulatory and provider due diligence | NOT STARTED | Qualified jurisdiction-specific review and provider evidence |
| CR-17 | Incident response, pause/disable and rollback | NOT STARTED | Named owners and rehearsed procedures |
| CR-18 | Production release approval | NOT APPROVED | All applicable gates passed and explicit owner approval |

## Release gates

### Gate A — design complete
Product scope, roles, supported networks, custody model, jurisdiction questions, API contracts, UX and threat model reviewed.

### Gate B — testnet/read-only verified
Read-only views and wallet connection tested on supported networks. No production secrets or real funds. Automated tests and monitoring pass.

### Gate C — transaction flow verified
Testnet transaction construction, decoded review, simulation, wallet approval, submission, confirmation and reconciliation tested. Negative and failure cases pass.

### Gate D — production readiness
Independent security assessment, provider assurance, operational drills, legal/regulatory review, monitoring, support and recovery procedures complete.

### Gate E — controlled production activation
Explicit approval for named networks, features, limits, jurisdictions and operators. Rollout is monitored and can be disabled. Passing one feature gate does not approve every financial service.

## Ownership and evidence rules

- Assign a real accountable human owner to each requirement before production.
- Record evidence links, verifier and verification date.
- Keep status scoped to the exact network, service, environment and capability.
- Do not claim regulatory approval, audit completion, custody readiness or production readiness without documentary evidence.
- A repository merge or successful frontend deployment is not proof of financial-service readiness.

## Handoff to the next ChatGPT

1. Read this register, the architecture document, UX design and threat model.
2. Inspect the repository and sibling runtime interfaces before coding.
3. Verify the actual GitHub state; do not assume this documentation PR was merged.
4. Keep the public interface repository free of execution logic and secrets.
5. Propose or inspect a separate private implementation repository before building runtime services.
6. Start with versioned contracts and a read-only/testnet vertical slice.
7. Update this register only with evidence.
8. Do not merge, deploy, activate providers, handle real funds or incur paid usage without explicit authorization.
