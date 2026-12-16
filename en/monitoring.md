# Monitoring & self-hosting

[English index](README.md) · [简体中文](../zh/monitoring.md) · [Comparison and publication rules](method.md)

**What do managed and self-hosted monitoring cost at the same interval and retention?**

Start with the failure you most need to detect. A reachable homepage, a working checkout and a completed background job are three separate signals.

[View live listings](https://pricego.cc/en/categories/monitoring/) · [Better Stack](https://pricego.cc/en/products/better-stack/) · [Checkly](https://pricego.cc/en/products/checkly/) · [Grafana Cloud](https://pricego.cc/en/products/grafana-cloud/) · [Multi-service budgets](scenarios.md)

## Choose your scenario

| Scenario | Priority | Check before deciding |
| --- | --- | --- |
| Uptime | Outages or error responses | Choose locations, failure threshold and alerts. Check certificate expiry coverage |
| User journey | Checkout fails but homepage works | Budget browser runs and duration with a test flow that makes no real payment |
| Scheduled work | Missed backup or sync | Check heartbeat grace periods, on-call routing, retention and recovery messages |

## Decision process

1. Enter targets, probe locations, interval, retention and alert channels. Check on-call, status page and seat needs.
2. Show managed headroom. Add compute, storage, backups and maintenance hours for self-hosting. Compare coverage gaps.

## Evidence and comparison groups

- **Evidence** Check how the plan counts monitors and checks. For self-hosting verify release, license scope, maintenance status and resource minimums.
- **Grouping** Separate per-target, per-check and volume pricing. Group single-region and multi-region probes, uptime checks and log analytics.

## Cost model

Where locations count independently, multiply targets by locations and scheduled checks per target, then add retries. Itemize license, resources, alerts and labor for self-hosting.

> **Illustration in USD**
>
> For 10 targets in 2 locations every 5 minutes over 30 days, expect 172,800 checks without retries. A plan at 9 includes 150,000. Each started block of 10,000 adds 1, totaling 9 + 3 = 12.

## How does self-hosting compare with a managed service at 25 per month?

The USD amounts below illustrate the decision. They are fictional and independent of the linked products.

| Option | Assumptions | Result |
| --- | --- | --- |
| Self-hosted | 9 for server and backups | At 20 per hour, 0.5 hours costs 19 in total and 2 hours costs 49 |
| Managed | 25 per month | Assume equal coverage, no alert extras and exclude shared on-call work from both |

Incremental maintenance breaks even at 0.8 hours monthly. Rehearse a host failure and verify alerts arrive externally, so monitoring survives the outage.

## Common questions

### Does a 5-minute interval guarantee an alert within 5 minutes?

Failure thresholds, retries and notification queues can add delay. Record both check and receipt times.

### Can logs and monitors share one estimate?

Estimate ingestion, retention and checks separately. Dashboard seats and alerts can carry additional fees.

---

## Editorial review

The following are review targets. Use the [correction checklist](contributing.md) to report a discrepancy with public evidence.

### Review and exceptions

- Check prices, releases and quotas daily. Flag the last version and date when maintenance ends and reassess eligibility.
- Show cash outlay alone if labor is unknown. Price SMS by destination and mark missing rates pending.

### Acceptance checks

- [ ] A 10-minute interval reduces the example to 86,400 checks.
- [ ] A 90-day requirement excludes 30-day retention plans.
- [ ] Self-hosted software with a zero license fee still shows server costs.

---

Previous · [Databases & storage](data.md) · Next · [Digital subscriptions](subscriptions.md)
