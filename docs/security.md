# Security and deployment limitations

The source blueprint enables sequential processing and incomplete execution storage, and contains numeric range filters plus submission-ID deduplication. CAPTCHA is visible on the form. Webhook API-key authentication and restricted Google resource access were reported by the developer, not independently verified from the export.

## Before broader use

- Do not publish the live Tally URL while recipients are unrestricted. CAPTCHA does not verify email ownership. Use access control, verified recipient ownership or an allowlist, rate limits and monitoring.
- The original export uses USER_ENTERED for Sheets writes, including user-controlled text. This permits spreadsheet formula interpretation. Switch to RAW or safely encode untrusted text and verify numeric columns and date formatting. The public blueprint preserves original logic; this hardening is not represented as already implemented.
- Validate nonempty submission IDs and required fields independently of Tally. Numeric checks alone do not enforce integer quantities or maximum text length.
- Keep Google resources private. Review confidential logging and retention; logs can contain personal data. Do not store genuine customer information in portfolio screenshots.
- Reservation of submission IDs before downstream work helps suppress repeats but is not exactly-once delivery. A failed execution can leave a reserved ID. Reconcile existing side effects before retrying, especially Gmail and file creation.
- Protect API keys and webhook URLs, rotate any exposed secrets, and never upload the raw blueprint. The public copy removes connection IDs, resource IDs and cached selection metadata. Rebind your own resources before testing.
