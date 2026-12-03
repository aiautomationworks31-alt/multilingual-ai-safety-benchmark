# Proposed one-time API budget: up to USD 1,000

| Workstream | Maximum allocation (USD) |
|---|---:|
| Pilot and rubric calibration | 75 |
| Baseline multilingual evaluations | 200 |
| Safeguard comparisons | 250 |
| Longitudinal regression checks | 300 |
| Replication and contingency | 175 |
| Total | 1000 |

This is a planning ceiling, not a forecast of actual costs or an entitlement. Average spend across 12 months is USD 83.33 (rounding); actual usage may vary. Estimate a run using `(input_tokens / 1e6 * input_price) + (output_tokens / 1e6 * output_price)` for each model, including any other billable features if used. Consult https://platform.claude.com/docs/en/about-claude/pricing before live runs. Pilot first, measure usage, calculate the next batch cost and stop if it exceeds the allocation. Account-side billing controls should also be configured where available. The script caps API attempts, not dollars. Do not use research credits for client production. No renewal assumed; duration/expiry subject to approval.
