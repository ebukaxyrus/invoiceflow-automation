# InvoiceFlow | Automated Invoice Generation

**Project 002 · Make.com automation portfolio · v1.0**

InvoiceFlow turns a structured invoice request into a calculated NGN invoice, a stored PDF and an automated email attachment. It reduces manual data entry and provides a traceable record of generation and delivery.

**Status:** deployed and successfully tested in a controlled live environment on 15 December 2026. Demonstration only; not a payment system. Live form access is available on request, not published here.

## Highlights

| Metric | Observed result |
|---|---|
| Successful instant execution | 13 seconds |
| Optimised successful execution | 12 credits / 12 operations |
| Earlier comparison execution | 16 credits / 16 operations (temporary comparison workflow) |
| Error handling | 7 Retry handlers; Gmail error logging |

## Workflow

![System architecture](assets/diagrams/system-architecture.png)

Tally captures business and customer details. Make validates numerical ranges, checks and registers the submission ID, calculates the invoice, writes the database record, creates a Google Docs document, exports and stores a PDF, sends Gmail with the attachment, and updates delivery status.

![Make workflow](assets/screenshots/02-make-workflow.png)

## Features

- Instant custom webhook; API-key configuration reported by the developer.
- Submission-ID duplicate prevention using Make Data Store and sequential processing.
- Consolidated calculation engine with currency rounding and discount validation.
- Google Sheets invoice database, Google Docs template, Drive PDF storage and Gmail delivery.
- Seven Retry handlers, Gmail error logs and manual incomplete-execution recovery.
- CAPTCHA on the Tally form and a demonstration/privacy notice.

## Evidence

- [Tally form](assets/screenshots/01-tally-form.png)
- [Invoice records (cropped)](assets/screenshots/03-invoice-database.png)
- [Sample invoice (identifiers replaced)](samples/sample-invoice.pdf)
- [Email delivery](assets/screenshots/05-email-delivery.png)
- [Error log](assets/screenshots/06-error-logs.png)
- [Execution history](assets/screenshots/08-live-execution.png)

## Reproduce the project

Read the [setup guide](docs/setup-guide.md), then import the [sanitised blueprint](blueprints/invoiceflow-v1.0.json). Bind your own resources and test before activation. The public export is intentionally disconnected from the author's accounts; its import has not been tested in a separate Make account.

## Documentation

[Architecture](docs/architecture.md) · [Manual QA](docs/qa-report.md) · [Performance](docs/performance-report.md) · [Security](docs/security.md) · [Troubleshooting](docs/troubleshooting.md)

## Scope and limitations

Single line item, NGN, no payment processing or tax engine. Manual QA was performed by the developer; a formal test register and pass rate are not available. Public recipient ownership checks, rate controls and spreadsheet formula-injection hardening remain outstanding. Controlled testing is not unrestricted production readiness.
