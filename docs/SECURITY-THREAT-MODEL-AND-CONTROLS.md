# Crypto Runtime — Security Threat Model and Minimum Controls

**Status:** Baseline for engineering review; not an audit or certification.  
**Launch posture:** No mainnet value movement until all applicable controls and independent reviews pass.

## 1. Assets to protect

- User wallet sessions and public account identifiers.
- Transaction intents, decoded payloads and signatures.
- API credentials, RPC credentials and service identities.
- Runtime configuration, deployment permissions and audit records.
- User personal data and any regulated financial information.
- Availability and integrity of network/provider data.

Private keys and seed phrases are explicitly outside the public interface repository and must not be collected by the web application.

## 2. Threat actors and failure sources

- Phishing sites, malicious browser extensions and compromised devices.
- Malicious or compromised dependencies and build pipelines.
- Compromised RPC, indexer, bridge, oracle or wallet providers.
- Account takeover, session theft, CSRF, injection and authorization bypass.
- Incorrect chain selection, token impersonation, address poisoning and malicious approvals.
- Frontend compromise or mismatch between displayed transaction and actual calldata.
- Insider misuse, leaked credentials and excessive privileges.
- Provider outage, stale data, chain reorganization and duplicate submission.

## 3. Mandatory controls

### Identity and access
- Strong authentication for privileged users; phishing-resistant MFA for production administrators and transaction approvers.
- Least privilege and separate duties for code, infrastructure, policy and treasury administration.
- Short-lived sessions, secure cookies, CSRF protections and revocation.
- No shared administrator accounts.

### Wallet and signing
- Never request or store seed phrases/private keys in the web app or public runtime interface.
- Signing occurs in the user's wallet, hardware device or independently assessed custody/MPC service.
- Human-readable transaction decoding and independent simulation for supported value-moving operations.
- Stop on mismatch, undecodable payload, unsupported chain or unavailable critical verification.
- Apply transaction limits, destination controls and token approval scope restrictions where relevant.
- Separate deployment, test and treasury credentials.

### Runtime and API
- Authenticate and authorize every request; validate schema and size.
- Rate limit and apply abuse detection.
- Use idempotency keys for submission paths.
- Strict chain ID and network allowlists.
- Validate RPC responses and cross-check critical data through independent providers where practical.
- Timeouts, bounded retries, circuit breakers and fail-closed behavior.
- No public admin/debug endpoints.

### Supply chain and deployment
- Dependency lockfiles, automated vulnerability scanning and secret scanning.
- Reproducible builds and deployment provenance.
- Review third-party providers that can access keys, user data or production infrastructure.
- Separate development, staging and production accounts, credentials, data and endpoints.
- Preview environments never receive production secrets or mainnet signing authority.

### Privacy and audit
- Minimize collected personal data.
- Redact secrets and sensitive payloads from logs.
- Log actor, timestamp, request/correlation ID, policy decision, provider, chain, transaction hash and result.
- Define retention, access and incident-response procedures before production.

## 4. Operational safety

- Document incident roles and escalation paths.
- Have tested disable/pause procedures for affected capabilities.
- Monitor provider health, chain lag, failed transactions, unusual request volume and privileged changes.
- Rehearse key-provider outage, RPC disagreement, frontend compromise, account takeover and erroneous transaction scenarios.
- Maintain a tested recovery and rollback plan.
- No single person or key should be able to silently change production custody or protocol-critical settings.

## 5. Security references

Use the OWASP Smart Contract Security project and its current handbooks as living review references, including UX security, operational security, infrastructure security and attack-vector mapping. Use the current NIST digital identity and cryptographic guidance where relevant. These references support review; they do not replace an independent audit or jurisdiction-specific legal advice.

## 6. Stop-ship conditions

Do not launch value-moving functionality if any of the following is true:
- Any private key or seed phrase is collected by the application.
- A transaction can be signed without a clear, decoded review.
- Displayed transaction details can diverge from the signed payload.
- Mainnet and testnet credentials/environments are mixed.
- Critical admin access is controlled by one unprotected account.
- Unknown chain IDs or unverified assets are accepted silently.
- Audit logging leaks credentials or cannot reconstruct privileged actions.
- No incident owner, disable procedure or recovery plan exists.
- Required regulatory classification, authorization or provider assurance is unresolved.
