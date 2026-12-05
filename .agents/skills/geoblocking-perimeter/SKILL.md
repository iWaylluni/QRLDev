---
name: geoblocking-perimeter
description: >-
  Guides the implementation and verification of QRLDev's mandatory multi-layer
  Geoblocking-Over-KYC compliance perimeter across web frontends, mobile/desktop
  Apps, backend APIs, relayers, and hosted RPC gateways. Use whenever building,
  integrating, or auditing any user-facing application or hosted service.
---

# Geoblocking-Over-KYC Perimeter Skill

## Purpose
Implements and audits consistent, non-custodial, zero-PII jurisdiction restrictions across all `QRLDev` Apps by consuming `subprojects/compliance-kit` and enforcing `subprojects/compliance-kit/docs/QRL_CMP_Jurisdiction_Policy.md`.

---

## Mandatory Implementation Steps

1. **Consume Single Source of Truth Policy:**
   * Load the restricted jurisdiction list exclusively from `subprojects/compliance-kit` (never duplicate hardcoded country lists across individual Apps).
   * Baseline blocked regions MUST include:
     * `US` (United States & territories)
     * `CA-ON` (Ontario, Canada)
     * Sanctioned territories: `IR` (Iran), `KP` (North Korea), `CU` (Cuba), `SY` (Syria), and sanctioned Ukrainian regions (Crimea, Donetsk, Luhansk).

2. **Layer 1 — Edge / Server Geoblocking Middleware:**
   * Inspect geolocation country and region/subdivision headers (e.g., Cloudflare `CF-IPCountry` + region/subdivision, or trusted GeoIP2 database at Edge/API gateway).
   * Fail-closed on restricted matches with HTTP `451 Unavailable For Legal Reasons` and a clean legal notice page/JSON payload.
   * Apply equally to frontend pages, backend REST/WebSocket APIs, L2 relayers, and hosted RPC proxies.

3. **Layer 2 — UI Contractual Acceptance Gate:**
   * Before permitting wallet connection or transaction signing, display the `compliance-kit` Terms & Jurisdiction Attestation modal.
   * Explicitly state:
     * Non-custodial software; no identity documents / KYC collected.
     * User attests they are not located in, resident of, or acting on behalf of a restricted jurisdiction.
     * Circumvention via VPN, proxy, or spoofing is strictly prohibited and shifts full legal liability onto the user.
   * Record only an anonymous local acknowledgment flag (versioned Terms hash)—never PII.

4. **Layer 3 — Verification & Zero-PII Audit:**
   * Test simulated requests with headers for `US`, `CA-ON`, `IR`, `KP` -> MUST return HTTP `451` and block UI/API actions.
   * Test simulated request from a permitted jurisdiction (e.g., `PE`, `CH`, `SG`) -> MUST load Terms modal and allow normal non-custodial connection after acceptance.
   * Verify server logs strip or anonymize raw client IPs and never correlate IPs with QRL `Q...` wallet addresses.
