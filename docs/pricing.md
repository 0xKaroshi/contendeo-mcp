# Pricing

Credit-based pricing. Each tool call consumes credits based on the tool and mode. Cache hits are free. Failed calls auto-refund.

## Plans

| Plan | Price | Monthly credits | Rollover cap | Notes |
|---|---|---|---|---|
| **Free** | $0 | 10 (one-time, on signup) | No rollover | All 4 tools, no card required |
| **Pro** | $12/mo (₹999) | 100 | 200 | Priority queue |
| **Power** | $39/mo (₹3,299) | 500 | 1,000 | Priority queue, batch, webhooks |
| **PAYG** | $0.15 per credit | On demand | — | No subscription, card on file, no rollover |

All plans use the same tools with the same capabilities. Paid plans add queue priority and higher rate limits (see [`tools.md`](tools.md#rate-limits)).

## Credit costs per tool

| Tool | Credits |
|---|---|
| `quick_transcribe` | 1 |
| `deep_analyze` | 5 |
| `clip_context` (quick mode) | 1 |
| `clip_context` (deep mode) | 3 |
| `batch_analyze` | per-video rate, 10% discount at 5+ videos |

Cache hits: **0 credits** regardless of tool.

## Billing rules

### Deduction timing

Credits are deducted **before** processing starts. This prevents runaway costs from retries or race conditions.

### Refunds

If a job fails at any stage (download error, platform-blocked, processing failure), credits are automatically refunded to your balance. No support ticket required.

Refund is visible in your transaction history at [contendeo.app/dashboard](https://contendeo.app/dashboard) within a minute of the failure.

### Cache hits

If a URL + parameter combination has been processed by any Contendeo user in the last 7 days, your call returns cached results and consumes **0 credits**. You still see the full response; `meta.cache_hit: true` flags it.

### Rollover

Monthly credits on Pro/Power plans roll over up to the cap listed above. Unused credits beyond the cap are forfeited at month-end. PAYG balances never expire.

### Downgrades

Downgrading from Pro/Power to Free cancels the subscription at the end of the current billing period. You keep any remaining credits in your balance (subject to the new plan's rollover cap — e.g., downgrading Power → Free caps balance at 10).

Upgrading is immediate — new credits are added to your balance on the first payment.

## Payment

- **Credit/debit cards** (via Razorpay)
- **UPI** (India)
- **Net banking** (India)

International cards supported. All prices are displayed in USD on the site and charged in the local currency at current FX rates.

## Refund policy (subscriptions)

Pro and Power subscriptions are refundable within **7 days** of first purchase, provided you've used fewer than 10 credits that billing cycle. Contact [support](https://contendeo.app) from your registered email.

PAYG credit purchases are non-refundable but never expire.

## Enterprise / custom

For volumes beyond Power, custom integrations, or self-hosted options: reach out to [@0xKaroshi](https://x.com/0xKaroshi) on X or email support from your dashboard.
