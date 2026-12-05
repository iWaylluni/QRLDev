# Security Policy — QRLDev Ecosystem

## Post-Quantum Security First
`QRLDev` is engineered for **QRL 2.0 (Project Zond)** using NIST-standardized **ML-DSA-87** (FIPS 204) post-quantum cryptography and 64-byte (`Q` + 128 hex) addresses. Security of smart contracts, Layer-2 settlement bridges, non-custodial wallets, and compliance perimeters is our highest priority.

## Scope
This policy covers all code and specifications in `QRLDev`, including:
* `subprojects/stablecoin` (QRVM/Hyperion smart contracts & peg/solvency mechanics)
* `subprojects/fast-coin` (L2 execution, batching & L1↔L2 bridge/forced-exit safety)
* `subprojects/wallet-sdk` (ML-DSA-87 local key custody, encryption & dApp provider SDK)
* `subprojects/compliance-kit` (Geoblocking-Over-KYC middleware & zero-PII guarantees)
* `subprojects/apps/*` (User-facing dApps)

## Reporting a Vulnerability
**Please DO NOT report security vulnerabilities via public GitHub Issues or Pull Requests.**

Instead, please use **GitHub Private Vulnerability Reporting** on this repository (*Security → Advisories → Report a vulnerability*).

When submitting a report, please include:
1. Affected component or sub-project path.
2. Clear reproduction steps or proof-of-concept (Testnet V3 only — never test against production funds).
3. Potential impact assessment (e.g., fund loss, classical cryptographic downgrade, bridge insolvency, key leakage, or geoblocking bypass).
4. Suggested mitigation or patch, if available.

## Secret Hygiene
Never submit real `hex seed` values, 34-word mnemonics, encrypted wallet files, or private keys in issues, PRs, or vulnerability reports.
