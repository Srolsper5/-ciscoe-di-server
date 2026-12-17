# Exotic Integrity Server

## Purpose

The Exotic Integrity Server is a Tier-0 internal service for financial performance validation and transaction-integrity evidence. It is not a transaction authority and must not bypass HSM signing, authorization, reconciliation, or immutable audit controls.

## Technical structure

- Segment: `10.10.5.0/28`
- Correlation zone: `10.50.1.0/28`
- Connectivity: private service link with mutual TLS
- Upstream domains: Treasury Core, HSM Network, and Audit Cluster
- Criticality: Critical / P1
- Availability target: 99.99%
- Failure behavior: degraded mode; validation may stop, but financial posting and security controls are never silently weakened
- Encryption topology: TLS 1.3 mTLS, AES-256-GCM or ChaCha20-Poly1305, ECDHE `secp384r1` (P-384), RSA-PSS 4096 for signing/legacy paths, SHA-256 evidence fingerprints
- Network placement: isolated Tier-0 segment; no direct external ingress; allow-list only from approved treasury, HSM, and audit paths

## Requesting operation

A validation request should include:

1. Correlation ID and requesting service identity.
2. Test window, workload profile, and transaction class.
3. Expected throughput, latency, queue depth, and error-rate thresholds.
4. Integrity checks: hash-chain continuity, signature verification, replay detection, idempotency, and ledger reconciliation.
5. Evidence destination and retention classification.

The request is accepted only in Secure Mode, authenticated using mTLS, authorized by policy, rate-limited, and written to the audit trail. Results must include pass/fail status, measured performance, integrity findings, and an evidence reference.

## Operational safeguards

- Never expose the service directly to an external network.
- Do not include payment credentials, private keys, or production secrets in test payloads.
- Use synthetic or approved masked data for performance testing.
- Preserve ordering and exactly-once/idempotency semantics where applicable.
- Treat a failed integrity check as a release-blocking event until investigated.
- Correlate every request and result across the treasury, HSM, and audit paths.

## Documentation mapping

The application exposes the service in **External Systems** as `EXT-006` and in the dedicated **Exotic Integrity Server** tab as `FIN-INT`. The tab's validation button records a requesting operation in the application audit log; it does not execute a financial posting.
