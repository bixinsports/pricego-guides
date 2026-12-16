# Model APIs

[English index](README.md) · [简体中文](../zh/model-apis.md) · [Comparison and publication rules](method.md)

**Compare a direct provider with a specific relay route for one model version and workload.**

Freeze the version and a batch of requests. Separate reusable prefixes from changing input and record generation length. The cheapest input can produce the costliest long answers.

[View live listings](https://pricego.cc/en/categories/model-apis/) · [DeepSeek API](https://pricego.cc/en/products/deepseek-api/) · [Anthropic API](https://pricego.cc/en/products/anthropic-api/) · [Gemini API](https://pricego.cc/en/products/gemini-api/) · [Subscription channels and API routes](channels.md)

## Choose your scenario

| Scenario | Priority | Check before deciding |
| --- | --- | --- |
| Direct API | Build a baseline | Record the snapshot, context tier, input, cache reads and writes, output and tools |
| Relay sites | Shortlist vendors | Check top-up units, minimum funding, groups and evidence. The representative model is just a starting point |
| Relay models | Price a route | Pin site, group, route and model. Check whether displayed rates already include multipliers |

## Decision process

1. Select snapshot, provider, route, context length, time window and service tier. Enter uncached input, cache reads, cache writes and output.
2. Inspect costs, minimum top-up and fees. Show the time, sample count and target of performance measurements. Open the selected integration guide.

## Evidence and comparison groups

- **Evidence** Check the versioned rate card and endpoint guide. Record units, currency, context cutoffs, time zone and cache lifetime. Never submit keys.
- **Grouping** Fix version, modality, speed and billing basis. List each route separately. Group text, image, audio, per-call and batch prices. Split history when an alias changes targets.

## Cost model

Divide each quantity by its quoted unit and multiply by the rate. Use disjoint usage buckets. Add explicit write surcharges, tools and platform fees. Show prepaid balances separately.

> **Illustration in USD**
>
> Per million tokens, uncached input costs 2, cache reads 0.5 and output 6. For 0.8, 0.2 and 0.3 million respectively, the bill is 0.8 × 2 + 0.2 × 0.5 + 0.3 × 6 = 3.50.

## Should you switch when output grows from 0.3 million to 1 million tokens?

The USD amounts below illustrate the decision. They are fictional and independent of the linked products.

| Option | Assumptions | Result |
| --- | --- | --- |
| Route A | 1.70 + 6 × output in millions | Using the previous example, short output costs 3.50 in total and long output 7.70 |
| Route B | 2.40 + 4 × output in millions | Input costs 2.40. Short output costs 3.60 in total, long output 6.40 |

The routes tie at 0.35 million output tokens. Run typical and peak volumes. A minimum top-up of 10 belongs in the cash budget separately.

## Common questions

### Does high site uptime guarantee model access?

Distinguish reachable pricing pages, successful endpoint calls and correct results. Check sample size, window and route. Leave missing observations unknown.

### Is the same model label enough to switch?

Compare version, tools, structured output and data handling. Repeat a nonsensitive sample on both routes and check charges and output quality.

---

## Editorial review

The following are review targets. Use the [correction checklist](contributing.md) to report a discrepancy with public evidence.

### Review and exceptions

- Check structured rates every 6 hours and documentation daily. Suspend the previous rate when version, route or tier boundaries change.
- Show a subtotal if a required rate is missing. Distinguish whole-request tiers from graduated pricing. Send ambiguous cases for review.

### Acceptance checks

- [ ] When input includes hits, charge those tokens once.
- [ ] Test just below, at and above the context cutoff using the source’s inclusive or exclusive boundary.
- [ ] Reprice on route changes. Distinguish rate-page availability from successful model calls.

---

Previous · [AI coding](ai-coding.md) · Next · [VPS & hosting](hosting.md)
