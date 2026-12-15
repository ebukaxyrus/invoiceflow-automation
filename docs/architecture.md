# Architecture

The exported blueprint contains 12 main-route modules and eight error-route modules (seven Retry directives and one logging action).

| ID | Module | Responsibility |
|---|---|---|
| 1 | Custom Webhook | Receive Tally event |
| 2 | Set Variables | Extract ten form fields by label |
| 14 | Data Store ExistRecord | Validate range filter; check submission ID |
| 15 | Data Store AddRecord | Reserve new ID, overwrite disabled |
| 26 | Set Variables | Subtotal, discount amount, total, invoice ID |
| 7 | Sheets Add Row | Create initial record |
| 8 | Docs Create from Template | Fill 15 tags |
| 9 | Docs Export | PDF bytes |
| 10 | Drive Upload | Save PDF |
| 11 | Sheets Update Row | Set Generated, PDF link, Pending |
| 12 | Gmail Send | Send HTML summary and PDF |
| 13 | Sheets Update Cell | Set column T to Sent |

The invoice ID is `INV-` plus the webhook submission ID. Subtotal is rounded to two decimal places, discount is rounded separately, and the final difference is rounded again. The source uses submission ID and timestamp directly from module 1.

Retry directives 18, 19, 21 and 23 use manual completion; 20, 22 and 24 use three attempts at 15-minute intervals. Gmail errors pass through module 25 before Retry 23. Other errors are not automatically written to Error Logs. Sequential processing and incomplete execution storage are enabled.

![Architecture](../assets/diagrams/system-architecture.png)
