---
title: "Privacy Policy — Tape Domain Broadcast"
---

# Privacy Policy — Tape Domain Broadcast

**Effective Date:** December 22, 2026  
**Operator:** Holden Greene  
**Application:** Tape Domain Broadcast (`tape-domain-broadcast`)  
**Homepage:** [https://hgreene624.github.io/studio-docs/tape-domain/](./)

## 1. Private Single-Owner Scope

Tape Domain Broadcast is a private administrative tool operated exclusively by Holden Greene to manage his own YouTube channel, **Tape Domain (`@tapedomain`)**. The application does not accept public sign-ups, does not offer services to third-party users, and does not collect personal data from visitors to this static documentation page.

## 2. Google Account & YouTube Data Accessed

When authorized by the channel owner via Google OAuth 2.0, the application requests two YouTube scopes strictly for `@tapedomain`:

- **YouTube account management (`https://www.googleapis.com/auth/youtube.force-ssl`):** Used to verify the target channel (`@tapedomain`), read and update scheduled live broadcast metadata, upload approved videos and thumbnails, and organize channel playlists.
- **YouTube Analytics read-only (`https://www.googleapis.com/auth/yt-analytics.readonly`):** Used strictly to read aggregated channel and video performance metrics (such as views, watch time, retention, and subscriber changes) for `@tapedomain`.

The application does not request access to Gmail, Google Drive, Contacts, Calendar, or other non-YouTube Google Account scopes.

## 3. Storage, Logging & Third-Party Processing

- **Credentials:** OAuth client credentials and refresh tokens are stored in a private, access-controlled secrets manager hosted on operator-controlled server infrastructure and retrieved over HTTPS into memory on the operator's workstation (using a local macOS Keychain device credential) to mint short-lived access tokens. Credentials are not committed to source repositories or intentionally logged, and temporary setup files are removed after installation.
- **Operational Records & Logs:** Upload ledgers (video IDs, file hashes, schedule timestamps), broadcast logs, and runtime CLI output (non-secret IDs, status codes, and timestamps) are stored locally on the operator's workstation and may appear in local terminal or session logs.
- **Private Tools & Third-Party Processing:** Non-secret operational outputs and aggregated channel/video performance summaries (such as video IDs, titles, broadcast status, and analytics totals) may be recorded in the operator's private GitHub repositories or private project-tracking tools (such as Linear) and may pass through third-party AI assistant services used by the operator strictly to run, troubleshoot, or review `@tapedomain` workflows. Raw OAuth tokens and secrets are withheld from those tools and repositories.
- **No Sale or Advertising Use:** Data received from Google APIs is not sold, rented, shared publicly, or used for targeted advertising or third-party model training by the operator.

## 4. Google API Services User Data Policy (Limited Use)

Tape Domain Broadcast's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 5. Access Revocation & Manual Deletion

- **Revoking Access:** The channel owner may revoke Tape Domain Broadcast's Google OAuth access at any time at [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions). Revocation immediately stops the application from refreshing tokens or calling Google APIs, but does not automatically delete previously stored credentials or local operational records.
- **Deletion:** Following revocation, or upon request to the contact address below, the operator manually deletes stored OAuth tokens from the secrets manager and removes retained local ledgers, cached analytics, and operational logs.

## 6. Contact

For questions or deletion requests regarding this policy, contact: `hgreene624@gmail.com`.
