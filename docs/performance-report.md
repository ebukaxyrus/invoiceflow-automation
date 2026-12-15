# Performance report

Source: supplied Make execution history screenshot.

| Date | Trigger | Duration | Credits | Operations |
|---|---|---:|---:|---:|
| 14 Dec 2026 | Manual comparison run | 16 s | 16 | 16 |
| 14 Dec 2026 | Optimised manual run | 17 s | 12 | 12 |
| 15 Dec 2026 | Optimised manual run | 17 s | 12 | 12 |
| 15 Dec 2026 | Optimised instant run | 13 s | 12 | 12 |

The 16-credit run is consistent with the temporary comparison workflow containing both old and new calculation modules. Relative to that observed run, the 12-credit workflow consumes 25% fewer credits. The original 15-module architecture implies a 20% reduction (15 to 12), but a measured 15-credit baseline was not supplied. These are individual successful runs, not a latency SLA or load benchmark. Failures, retries and other scenarios incur additional costs.
