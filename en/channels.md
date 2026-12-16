# Reading subscription offers and API relay prices

[English index](README.md) · [简体中文](../zh/channels.md) · [Method](method.md)

A product name can lead to monthly plans, redemption codes, reseller seats and metered rates. Follow two comparison paths to learn what each column answers. All numbers below are independent illustrations.

## 1. Renew an existing account for one month

1. Open the [ChatGPT Plus plan](https://pricego.cc/en/plans/chatgpt-plus-monthly/). Check market, term and original currency under [official plans](https://pricego.cc/en/categories/ai-subscriptions/?channel=official). Choose a baseline you can actually buy.
2. Switch to [third-party offers](https://pricego.cc/en/categories/ai-subscriptions/?channel=third). Use the lowest in-stock listing to find candidates. Open the item for delivery, eligibility, expiry and seller details.
3. Treat keeping your account and history as a requirement. Set aside cheaper offers that cannot meet it.

| Listing | Verify | Effect on this renewal |
| --- | --- | --- |
| Direct renewal | Next charge, taxes and subscription controls | Baseline. Check for existing auto-renewal first |
| Introductory code | Account status, market and expiry | Current subscribers may be ineligible |
| Top-up on your account | Requested access and failed-delivery refunds | Stop if asked for passwords, codes or session data |
| Team invitation or shared seat | Removal rights and workspace ownership | Different rights. Do not assume history transfers |
| Pre-created account | Recovery rights and long-term control | Fails the existing-account requirement |

### Four amounts for the same plan

Assume one market and currency. Official renewal costs 20. A reseller lists 14 plus a mandatory 2 at checkout, with the discount limited to the first month.

| Question | Calculation | Result |
| --- | --- | ---: |
| Apparent saving | 20 − 14 | 6 |
| Actual first saving | 20 − (14 + 2) | 4 |
| Cost with 2 more months at the regular rate | 16 + 2 × 20 | 56 |
| Savings over 3 months | (60 − 56) ÷ 60 | 6.67% |

The difference assumes continuous benefits, no double billing and no other fees. If retention of the existing account is uncertain, the whole comparison is inconclusive.

## 2. Choose a route for an application

| View | Check in order | Limit |
| --- | --- | --- |
| [Official rates](https://pricego.cc/en/categories/model-apis/?channel=official) | Snapshot, tier, currency, input and output | Input alone cannot price a whole request |
| [Relay sites](https://pricego.cc/en/categories/model-apis/?channel=third&view=sites) | Representative model, group, funding ratio, availability and response | One model cannot represent every route |
| [Relay models](https://pricego.cc/en/categories/model-apis/?channel=third&view=models) | Fix model, service tier and route before comparing rates | Names alone cannot establish features, context or logging terms |

### Funding, consumption and cash paid

Suppose CNY 60 buys 10 credits, so each credit costs CNY 6. Base input is 2 credits per million tokens and output is 8. Assume a documented group factor of 0.5 on both components with no other multipliers.

| Component | Volume | Credits used | CNY value |
| --- | ---: | ---: | ---: |
| Input | 1 million | 1 × 2 × 0.5 = 1 | 6 |
| Output | 0.25 million | 0.25 × 8 × 0.5 = 1 | 6 |
| Total | 1.25 million | 2 | 12 |

Cash paid is CNY 60, usage costs CNY 12 and 8 credits remain. If the displayed rates already show CNY 6 input and CNY 24 output per million, calculate 1 × 6 + 0.25 × 24 = CNY 12 directly. Applying 0.5 again would incorrectly report CNY 6.

### Reconcile a trial

- Keep the route fixed. Use nonsensitive samples and record input, output, cache use, tools and starting and ending balances. Keep keys and request bodies out of public discussions.
- Test short questions, long contexts and long responses separately. Check whether crossing a threshold reprices the entire request or only the excess.
- Measure time to first output and total duration separately. High throughput can coexist with a long initial wait. Record failed charges and retries.
- Investigate units and currency first, then groups, cache and tiers, then minimums and rounding. Review data handling and retention before sending sensitive workloads.

[Subscriptions](ai-subscriptions.md) · [Coding seats](ai-coding.md) · [API break-even point](model-apis.md) · [Combined budgets](scenarios.md)
