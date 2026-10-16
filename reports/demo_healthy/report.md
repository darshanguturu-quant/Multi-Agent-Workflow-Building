# Website Health Audit Report

**Target URL**: `http://127.0.0.1:62565/healthy`  
**Timestamp**: `2026-10-15T14:39:38.477770+00:00`  
**Total Duration**: `5803.1ms`  
**Health Index**: **`81.2 / 100`** [DEGRADED]

---

## 1. Executive Summary & Dimensional Health

| Dimension | Score (0-100) | Weight | Weighted Score | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Reachability** | 100.0 | 35% | 35.0 | PASS |
| **Security** | 25.0 | 25% | 6.2 | WARN |
| **Performance** | 100.0 | 20% | 20.0 | PASS |
| **Client Integrity** | 100.0 | 20% | 20.0 | PASS |
| **Composite Health** | **81.2** | **100%** | **81.2** | **DEGRADED** |

---

## 2. Cognitive Root Cause Diagnosis (AI SRE Tier 3)

- **Engine**: `deterministic-fallback`
- **Incident Category**: `CONFIG_DEFECT`
- **Severity**: `LOW`
- **Confidence**: `90%`
- **Triage Trigger**: `Sub-score degradation detected (minimum dimension score: 25.0/100)`

### Root Cause Hypothesis
> Security posture deficiency: target website is missing recommended OWASP defense-in-depth headers.

### Impact Assessment
> Increased vulnerability to clickjacking, MIME-sniffing, and cross-site scripting (XSS) vectors.

### Prescribed Remediation Plan
1. Configure Strict-Transport-Security (HSTS) with 'max-age=31536000; includeSubDomains'
2. Add 'X-Content-Type-Options: nosniff' and 'X-Frame-Options: SAMEORIGIN'
3. Deploy a restrictive Content-Security-Policy (CSP) header

---

## 3. Observed Deterministic Evidence (Ground Truth)

### A. Network & Reachability
- **Resolved IP**: `127.0.0.1`
- **DNS Status**: `PASS` (Query time: `0.0ms`)
- **IPv4 Addresses**: `127.0.0.1`
- **HTTP Status**: `200` (Latency: `1.9ms`, TTFB: `1.9ms`)
- **Redirect Chain**: `0 hops`

### B. Security & Cryptography
- **SSL Status**: `PASS`
- **TLS Version**: `N/A`
- **Certificate Issuer**: `N/A`
- **Certificate Expiration**: `N/A` (0 days remaining)
- **Missing OWASP Security Headers**: `None (All Present)`

### C. Client Browser Execution
- **Browser Launched**: `No (Skipped via fast-path)`
- **DOM Hydrated**: `Yes`
- **Console Errors**: `0`
- **Uncaught Exceptions**: `0`
- **Failed Network Requests**: `0`

---

## 4. Cost & Compute Accountant

| Resource | Incurred | Estimated Cost (USD) |
| :--- | :--- | :--- |
| **Tier 1 Sockets/HTTP** | 2 calls | $0.000004 |
| **Tier 2 Browser Compute** | Skipped | $0.000000 |
| **Tier 3 LLM Tokens** | 0 in / 0 out | $0.000000 |
| **Total Scan Cost** | - | **$0.000004** |
