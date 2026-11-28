# Privacy Policy — Diagram-as-Code Studio (`diagram-markdown-studio`)

**Effective Date:** November 27, 2026  
**Vendor:** Holden Greene (Atlassian Vendor ID `57653711`)  
**Platform:** 100% Pure Atlassian Forge (`nodejs24.x`, `arm64`, Zero External Egress)

## 1. Zero External Data Egress
Diagram-as-Code Studio runs exclusively on Atlassian Forge infrastructure and inside your web browser. Diagram source code, Confluence page bodies, labels, attachments, and exported Markdown, ZIP, or `.docx` files are **never transmitted to any third-party vendor server, AI API, or external service**.

All diagram rendering (Mermaid v11, PlantUML-compatible subset, D2 Lite), PNG rasterization, Markdown conversion, OOXML `.docx` generation, and `fflate` ZIP packaging happen strictly client-side in your browser.

## 2. Data Stored & Data Residency
- **Atlassian Forge Key-Value Store (KVS):** Stores per-version macro snapshots (`snap:*`), snapshot indices (`idx:*`), overflow source for diagrams between 30 KB and 60 KB (`overflow:*`), and administrator-configured workspace preferences/templates (`settings:*`). All Forge KVS data is tenant-isolated and natively inherits your Confluence site's Atlassian Data Residency region.
- **Minimal Identifiers (No Email PII):** Revision history records store only opaque Atlassian `accountId` strings to attribute diagram versions. The app does not store email addresses, display names, or profile photos. During Markdown/DOCX export, ADF `mention` nodes render safely as `@user` without looking up user PII.
- **Native Confluence Page Storage:** Inline diagram definitions (`<= 30 KB`) are stored directly in the Confluence macro's ADF parameters. Native PDF/Word export caches are stored directly on the host Confluence page as a `diagram-studio-<localId>.png` attachment (`minorEdit=true`) and a `< 4 KB` page content property (`diagram-studio-export-<localId>`).

## 3. Permissions & Least Privilege
Every Confluence REST API read and write executes in the calling user's permission context (`asUser()`), honoring all Confluence space and page restrictions. The app intentionally declares **zero** `write:page:confluence` scope and **zero** external network permissions.

## 4. Retention, Personal Data Reporting, Cleanup & Uninstall
- **Forge KVS Data & Account Erasure:** Uninstalling Diagram-as-Code Studio schedules deletion of all tenant Forge KVS data in accordance with Atlassian's standard Forge app lifecycle. Because revision records store only opaque Atlassian `accountId` references (zero names or emails), closed-account anonymization aligns with Atlassian's Forge Personal Data Reporting lifecycle and Space Admins can purge KVS history at any time.
- **Confluence Page Attachments & Properties:** Because cached PDF export PNG attachments (`diagram-studio-*.png`) and export metadata properties (`diagram-studio-export-*`) live natively on your Confluence pages, Atlassian does not automatically delete them upon uninstall. Space and Global Administrators (verified server-side via Confluence v2 operations APIs) can remove them cleanly at any time — even after license expiry — using the built-in **"Purge Export Cache & History"** tool inside the Space Export Hub.

## 5. Contact
For privacy or security inquiries, contact the vendor through the Atlassian Marketplace support portal for Vendor ID `57653711`.
