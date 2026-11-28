# Privacy Policy — Rovo & AI Readiness Guard

**Effective Date:** November 27, 2026  
**Vendor:** Holden Greene (Atlassian Vendor ID: `57653711`)  
**Platform Architecture:** 100% Pure Atlassian Forge (`Runs on Atlassian` zero-egress architecture)

---

## 1. Zero External Data Egress

**Rovo & AI Readiness Guard** executes exclusively inside Atlassian Forge infrastructure. Confluence pages, comments, labels, space permissions, page restrictions, Jira issues, Jira comments, Jira permission schemes, Jira filters, and scan results **never leave Atlassian Cloud** and are **never transmitted to external servers, third-party analytics services, or third-party AI/LLM APIs**.

The app manifest declares zero external `remotes`, zero external `providers`, and zero `permissions.external` egress rules. URL-based heuristic rules (such as outbound exfiltration beacon checks) inspect strings deterministically in memory and never dereference or fetch external URLs.

## 2. Zero Raw Secret Persistence & Data Minimization

Rovo & AI Readiness Guard is engineered to **never store or log raw plaintext secrets, passwords, private key bodies, or full PII values**:

- **Per-Rule Redaction Policy:**
  - **Secrets (`SEC_*`):** Redacted previews reveal strictly `<= 25%` of entropy-bearing characters (static non-secret prefix + `****` + at most 4 trailing characters; secrets with `<= 16` entropy characters are fully redacted as `[REDACTED len=N]`; private key PEM blocks reveal `0%` of the key body as `[REDACTED-PEM len=N]`).
  - **PII (`PII_*`):** Limited strictly to industry-standard last-4 truncation (SSA `***-**-NNNN` for SSN, PCI DSS `****-****-****-NNNN` for payment cards, ISO country code + last-4 for IBAN).
- **Title & Summary Scrubbing:** Confluence page titles and Jira issue summaries are scanned through the full secret and PII detection engine before storage; any matched span inside a title or summary is replaced with its redacted preview prior to writing to Forge storage.
- **Salted Fingerprints:** Deduplication and suppression allowlists use per-tenant salted HMAC-SHA256 fingerprints (`tenant_hmac_key_v1` stored in Forge Secret Storage), never plaintext values.
- **Allowlisted Logging:** Runtime logs accept only strictly allowlisted non-content metadata fields (`jobId`, `stage`, `ruleId`, `statusCode`, `durationMs`, `count`). Raw HTTP bodies, ADF text, page titles, and regex matches are never logged.

## 3. Data Retained in Customer Atlassian Data Residency Region

All persisted app state resides in tenant-isolated Forge Storage within the customer's pinned Atlassian Data Residency region:

- Entity identifiers (Confluence space IDs/keys, page IDs, comment IDs; Jira project IDs/keys, issue keys, filter IDs) and relative URL paths.
- Scrubbed page titles, container names, and Jira summaries.
- Finding metadata: rule ID, severity, status (`open` / `suppressed` / `remediated`), structural location hint, redacted preview, salted HMAC-SHA256 fingerprint, and timestamps.
- Aggregate container readiness scores, scan coverage metrics (`pagesSkippedForbidden`), and scan job progress metadata.
- Admin-configured allowlists and suppression hashes.
- Append-only hash-chained remediation and governance audit logs (actor Atlassian `accountId`, action type, entity ID, timestamp, outcome, and `historyPurged: false` notice). No raw email addresses are persisted.

## 4. Access Controls & Remediation Safety

- Detailed findings, compliance exports, scan triggers, allowlist edits, and remediation actions are strictly gated by fail-closed `asUser()` capability checks (Confluence Global Administrator, Space Administrator scoped strictly to administered spaces, or Jira Administrator).
- Non-admin users never receive restricted space names, restricted space counts, or masked finding previews.
- Write remediations are strictly opt-in, require single-use 5-minute HMAC-bound confirmation tokens, execute via `asUser()`, and warn administrators that current-version masking does not purge Confluence version history (requiring credential rotation).

## 5. Data Retention & Uninstallation

Customer data persists only while the app is installed in the customer's Atlassian Cloud site. Uninstalling the app triggers Atlassian's standard Forge app storage retention and automated cleanup lifecycle. Administrators may contact support for privacy inquiries or assistance.
