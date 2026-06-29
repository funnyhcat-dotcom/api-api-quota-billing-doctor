# API quota and billing

Quota model: each plan includes monthly included usage in UTC billing period. Units include API requests, AI tokens, GB storage, seats, operations, and events.

## Limits, overages, and rate limits

Free plan includes 100k requests/month. Pro includes 10M requests/month. Overage is charged as pay-as-you-go line items unless a hard limit cap blocks usage. Soft limits send warnings while allowing overage. Hard limits block with quota_exceeded.

Quota/billing limits are different from rate limits/throttling. Rate limits are per second/per minute and may return 429, while quota is monthly included usage.

Reset window: quotas renew monthly at 00:00 UTC on the first calendar day.

## Usage API and headers

```bash
curl 'https://api.example.com/v1/billing/usage?period=2026-01'
```

```json
{"limit":100000,"used":80000,"remaining":20000,"reset":"2026-02-01T00:00:00Z"}
```

Headers: `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, `X-Quota-Limit`, `X-Quota-Remaining`.

## Alerts, plans, invoices, disputes

Alerts are sent by email and webhook at 80% and 90% thresholds. Customers can upgrade, downgrade, change plan, and receive proration. Grace period and temporary extension may allow bursts/overrun for 24 hours.

```json
{"error":{"code":"quota_exceeded","message":"Monthly quota exceeded","status":402}}
```

Invoices include line item charges, credits, billing statements, and overage units. Audit logs, reconciliation, disputes, refunds, and incorrect usage reviews are supported. Usage metadata minimizes PII/personal data and redacts private values for privacy.
