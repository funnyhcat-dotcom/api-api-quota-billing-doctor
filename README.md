# api-api-quota-billing-doctor

A zero-dependency CLI that audits API quota and billing documentation.

It checks quota models, billable units, overage policy, hard vs soft limits, quota vs rate limit distinction, reset/billing windows, usage APIs, quota/rate headers, alerts, plan upgrades, grace periods, errors, invoice line items, disputes/reconciliation, and privacy for usage records.

## Quick start

```bash
npx api-api-quota-billing-doctor docs/quota-billing.md
```

## Checks

- quota model by plan and period
- billable units
- overage policy
- hard vs soft limits
- quota vs rate limit distinction
- reset windows/timezone
- usage/quota API examples
- quota/rate limit headers
- threshold alerts
- plan upgrades/downgrades
- grace periods/bursts
- quota exceeded errors
- invoice line items
- audit/dispute/reconciliation
- privacy/minimization

## CI

```bash
api-api-quota-billing-doctor docs/quota-billing.md --min-score 85
```

## License

MIT
