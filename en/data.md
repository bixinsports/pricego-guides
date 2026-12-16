# Databases & storage

[English index](README.md) · [简体中文](../zh/data.md) · [Comparison and publication rules](method.md)

**How much of a workload’s cost comes from compute, storage, operations and egress?**

Trace the data path. Files uploaded once and downloaded often can cost very different amounts from frequently updated small records occupying the same space.

[View live listings](https://pricego.cc/en/categories/data/) · [Amazon S3](https://pricego.cc/en/products/amazon-s3/) · [Backblaze B2](https://pricego.cc/en/products/backblaze-b2/) · [Cloudflare R2](https://pricego.cc/en/products/cloudflare-r2/) · [Multi-service budgets](scenarios.md)

## Choose your scenario

| Scenario | Priority | Check before deciding |
| --- | --- | --- |
| Operational database | Frequent transactions | Fix engine, memory, availability zones and backups before comparing instance or compute prices |
| Public files | Read-heavy | Separate internet egress, cache hits, origin reads and cross-region transfer |
| Cold backup | Rare retrieval | Check retention minimum, restore delay and full recovery cost |

## Decision process

1. Select a database engine or object store, region, redundancy, storage class and availability target. Enter compute time, average storage and backups.
2. Add reads, writes, retrievals, replication and internet egress. Inspect cost drivers and the next threshold.

## Evidence and comparison groups

- **Evidence** Verify regional rates, request classes, free-tier scope, minimum billable duration and early deletion fees.
- **Grouping** Match engine, durability and data path. Separate provisioned and consumed capacity, hot storage and archives.

## Cost model

Price compute time, storage-months, request groups, retrieval, backups and egress in their own units. Allocate shared allowances once before applying tiers.

> **Illustration in USD**
>
> Compute costs 12. Average storage is 100 GB at 0.10 per GB-month. 2,000,000 reads cost 0.50 per million. Of 30 GB egress, 10 GB are included and the rest cost 0.05 per GB. Total is 12 + 10 + 1 + 1 = 24.

## How much can a cooler tier save on 1,000 GB?

The USD amounts below illustrate the decision. They are fictional and independent of the linked products.

| Option | Assumptions | Result |
| --- | --- | --- |
| Hot tier | 0.020 per GB-month | Storage costs 20 with no retrieval surcharge |
| Cool tier | 0.012 per GB-month plus 0.02 per GB retrieved | Storage costs 12. Totals are 14 for 100 GB retrieved and 24 for 600 GB |

At equal request and network costs the tie is 400 GB. Reject the cooler tier if retrieval misses the recovery deadline even when reads are rare.

## Common questions

### Does 10 GB at month-end determine the bill?

Use the provider’s time basis. Over 30 days, 15 days at 100 GB and 15 at 10 GB average 55 GB.

### How should I budget backups?

Estimate retained full and incremental copies. Then simulate one cross-region restore with reads, retrieval and transfer.

---

## Editorial review

The following are review targets. Use the [correction checklist](contributing.md) to report a discrepancy with public evidence.

### Review and exceptions

- Check regions, request units and tiers daily. Reprice after changes to storage class or replication.
- Show a storage subtotal for capacity-only rates. Flag missing cross-region directions and withhold total ranking.

### Acceptance checks

- [ ] Two instances sharing one allowance receive a single deduction.
- [ ] Normalize rates per ten thousand and per million before comparison.
- [ ] Itemize minimum-retention charges for early archive deletion.

---

Previous · [Email](email.md) · Next · [Monitoring & self-hosting](monitoring.md)
