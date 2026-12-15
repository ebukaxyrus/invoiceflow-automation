# Manual quality assurance report

The developer manually checked functional behaviour, calculations, boundary and negative inputs, duplicate prevention, error recovery and regression after optimisation. The planned formal QA worksheet was not populated; no 25/25 pass claim or formal pass rate is made.

| Check | Evidence / status |
|---|---|
| Instant execution | History screenshot: success, 13 seconds, 12 credits |
| Calculation and delivery | Sample: 5 × NGN 35,000 = 175,000; discount 30% = 52,500; total 122,500; email and PDF agree |
| Decimal rounding | Database screenshot: 9,999.99 at 99% discount gives 100.00 |
| Gmail failure logging | Error Logs screenshot: BundleValidationError, resolution marked resolved |
| Recovery without duplicates | Developer-reported controlled tests; not independently replayed |
| Boundary and negative checks | Developer-reported manual checks; no individual test log |
| Regression | Developer-reported successful checks; optimised execution evidence available |
| Public security | Not verified; recipient ownership and abuse controls outstanding |

Screenshots are snapshots, not a complete audit trail. Identical input rows do not establish duplicate submission IDs. No formal load or security penetration testing was performed or supplied.
