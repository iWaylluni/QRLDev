---
name: geoblocking-perimeter
description: >-
  Guides the implementation and verification of QRLDev's mandatory multi-layer
  Geoblocking-Over-KYC compliance perimeter across web frontends, mobile/desktop
  Apps, backend APIs, L2 relayers, and hosted RPC gateways. Use whenever building,
  integrating, or auditing any user-facing application or hosted service.
---

# Geoblocking-Over-KYC Perimeter Skill

## Purpose
Implements and audits consistent, non-custodial, zero-PII jurisdiction restrictions across all QRLDev-operated Apps and hosted services by consuming `subprojects/compliance-kit` and enforcing `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`.

---

## Mandatory Implementation Steps

1. **Consume Single Source of Truth Policy:**
   * Load the restricted jurisdiction list exclusively from `subprojects/compliance-kit` (never duplicate hardcoded country/region lists across individual Apps).
   * Baseline blocked regions MUST match `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`:
     * `US` (United States & territories: `PR`, `VI`, `GU`, `AS`, `MP`)
     * `CA-ON` (Ontario, Canada)
     * Sanctioned territories (OFAC / UN / EU): `IR` (Iran), `KP` (North Korea), `CU` (Cuba), `SY` (Syria), and sanctioned Ukrainian regions (`UA-43` Crimea, `UA-40` Sevastopol, `UA-14` Donetsk, `UA-09` Luhansk).

2. **Layer 1 — Edge / Server Geoblocking Middleware:**
   * Inspect geolocation country and region/subdivision headers (e.g., Cloudflare `CF-IPCountry` + region/subdivision, or trusted GeoIP2 database at Edge/API gateway).
   * Fail-closed on restricted matches with HTTP `451 Unavailable For Legal Reasons` and a clean legal notice page/JSON payload.
   * Apply equally to all QRLDev-operated frontend pages, backend REST/WebSocket APIs, L2 relayers, and hosted RPC proxies.
   * **Operator Boundary Check:** Never conflate QRLDev-hosted RPC proxies (geofenced) with third-party public RPCs (e.g., `qrlwallet.com`, outside operator control) in code, configs, or architecture diagrams.

3. **Layer 2 — UI Contractual Acceptance Gate:**
   * Before permitting wallet connection or transaction signing, display the `compliance-kit` Terms & Jurisdiction Attestation modal.
   * Explicitly state:
     * Non-custodial software; no identity documents / KYC collected.
     * User attests they are not located in, resident of, or acting on behalf of a restricted jurisdiction.
     * Circumvention via VPN, proxy, Tor, or spoofing is strictly prohibited and shifts full legal liability onto the user.
   * Record only an anonymous local acknowledgment flag (versioned Terms hash)—never PII.

4. **Layer 3 — Full-Matrix Verification & Zero-PII Audit (Preventive Gate):**
   * Test simulated requests with headers covering **every** restricted entry in `QRL_CMP_Jurisdiction_Policy.md`: `US`, US territories (`PR`, `VI`, `GU`, `AS`, `MP`), `CA-ON`, `IR`, `KP`, `CU`, `SY`, `UA-43`, `UA-40`, `UA-14`, and `UA-09` -> ALL MUST return HTTP `451` and block UI/API/relayer/RPC actions.
   * Test simulated requests from permitted jurisdictions (e.g., `PE`, `CH`, `SG`, and a non-Ontario Canadian province such as `CA-BC` to verify subdivision accuracy) -> MUST load Terms modal and allow normal non-custodial connection after acceptance.
   * Verify server logs strip or anonymize raw client IPs and never correlate IPs with QRL `Q...` wallet addresses.
   * Verify any architecture diagram or spec touching the app/gateway depicts it inside the `compliance-kit` perimeter.
