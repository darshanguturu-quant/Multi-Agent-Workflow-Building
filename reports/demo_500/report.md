# Website Health Audit Report

**Target URL**: `http://127.0.0.1:62565/error-500`  
**Timestamp**: `2026-10-15T14:39:50.995231+00:00`  
**Total Duration**: `5469.3ms`  
**Health Index**: **`50.0 / 100`** [CRITICAL]

---

## 1. Executive Summary & Dimensional Health

| Dimension | Score (0-100) | Weight | Weighted Score | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Reachability** | 0.0 | 35% | 0.0 | FAIL |
| **Security** | 25.0 | 25% | 6.2 | WARN |
| **Performance** | 100.0 | 20% | 20.0 | PASS |
| **Client Integrity** | 95.0 | 20% | 19.0 | PASS |
| **Composite Health** | **50.0** | **100%** | **50.0** | **CRITICAL** |

---

## 2. Cognitive Root Cause Diagnosis (AI SRE Tier 3)

- **Engine**: `deterministic-fallback`
- **Incident Category**: `SERVER_INTERNAL_ERROR`
- **Severity**: `CRITICAL`
- **Confidence**: `90%`
- **Triage Trigger**: `HTTP error response: 500`

### Root Cause Hypothesis
> Upstream server responded with 500: Backend application unhandled exception, uncaught runtime error, or database connection crash.

### Impact Assessment
> End users receive error pages or broken API responses. Core transactional flows are non-functional.

### Prescribed Remediation Plan
1. Inspect backend service logs: 'journalctl -u backend.service -n 100 --no-pager' or 'docker logs <container>'
2. Check upstream reverse proxy upstream status and connection pool limits
3. Verify database connection pools, memory pressure, and restart crashed application workers

---

## 3. Observed Deterministic Evidence (Ground Truth)

### A. Network & Reachability
- **Resolved IP**: `127.0.0.1`
- **DNS Status**: `PASS` (Query time: `0.0ms`)
- **IPv4 Addresses**: `127.0.0.1`
- **HTTP Status**: `500` (Latency: `8.9ms`, TTFB: `8.8ms`)
- **Redirect Chain**: `0 hops`

### B. Security & Cryptography
- **SSL Status**: `PASS`
- **TLS Version**: `N/A`
- **Certificate Issuer**: `N/A`
- **Certificate Expiration**: `N/A` (0 days remaining)
- **Missing OWASP Security Headers**: `strict-transport-security, content-security-policy, x-frame-options, x-content-type-options, referrer-policy`

### C. Client Browser Execution
- **Browser Launched**: `Yes`
- **DOM Hydrated**: `Yes`
- **Console Errors**: `1`
- **Uncaught Exceptions**: `0`
- **Failed Network Requests**: `0`

---

## 4. Cost & Compute Accountant

| Resource | Incurred | Estimated Cost (USD) |
| :--- | :--- | :--- |
| **Tier 1 Sockets/HTTP** | 2 calls | $0.000004 |
| **Tier 2 Browser Compute** | Launched | $0.000500 |
| **Tier 3 LLM Tokens** | 0 in / 0 out | $0.000000 |
| **Total Scan Cost** | - | **$0.000504** |
