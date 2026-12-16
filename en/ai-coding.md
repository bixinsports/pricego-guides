# AI coding

[English index](README.md) · [简体中文](../zh/ai-coding.md) · [Comparison and publication rules](method.md)

**How many seats does a team need, and could an upgrade reduce overage costs?**

Sample a week of actual work. Record completions, multi-file edits, background agents and reviews for each person. Team averages can hide overages concentrated in a few seats.

[View live listings](https://pricego.cc/en/categories/ai-coding/) · [Cursor](https://pricego.cc/en/products/cursor/) · [GitHub Copilot](https://pricego.cc/en/plans/github-copilot-pro/) · [JetBrains AI](https://pricego.cc/en/plans/jetbrains-ai-monthly/) · [Subscription channels and API routes](channels.md)

## Choose your scenario

| Scenario | Priority | Check before deciding |
| --- | --- | --- |
| Solo developer | One primary editor | Check IDE support, models, fast-request reset date and throttled mode |
| Mixed team | A few heavy users | Look for seat-level upgrades, reassignment, pooled requests and caps |
| Automation | Unattended batches | Check concurrency, runtime, retries and any separate API bill |

## Decision process

1. Select the editor or command-line tool, license type, headcount and models. Check administration, privacy controls and repository coverage.
2. Estimate completions, premium requests and agent tasks per member. Show seat minimums, pooling, overage settings and cap behavior.

## Evidence and comparison groups

- **Evidence** Verify seats and term on the plan page. Check model weights, resets, pooling and purchase increments in the usage guide.
- **Grouping** Group by personal or team rights, requests or credits, and per-seat or pooled quotas. Itemize bundled licenses.

## Cost model

Bill the greater of headcount and minimum seats. Weight requests by model. Subtract allowances per person or once across a pool. Floor each overage at zero.

> **Illustration in USD**
>
> 3 seats cost 20 each with 100 requests each. Members use 180, 60 and 60 requests. At 0.10 per extra request, separate quotas cost 60 + 80 × 0.10 = 68. Pooling costs 60.

## Upgrade the heavy user or the whole team?

The USD amounts below illustrate the decision. They are fictional and independent of the linked products.

| Option | Assumptions | Result |
| --- | --- | --- |
| Per-seat overage | 60 + 8 = 68 | Idle quota on seats 2 and 3 cannot move |
| One upgrade | 26 + 20 + 20 = 66 | If mixing is allowed, a 200-request tier covers all 180 requests on that seat |

An upgrade of 6 equals 60 extra requests. At 160 requests the costs tie. From 161 through 200, upgrading wins. A mandatory upgrade for everyone would cost 78, more than paying overages.

## Common questions

### Do 100 calls equal 100 billing units?

Weight each task and exclude free actions. For example, 40 calls at 2 units plus 20 at 1 consume 100 units.

### Can I reduce seats next month?

Check commitment, effective date for reductions and minimum seats. Monthly invoicing can accompany an annual commitment.

---

## Editorial review

The following are review targets. Use the [correction checklist](contributing.md) to report a discrepancy with public evidence.

### Review and exceptions

- Check plans and usage guides daily. Recalculate and review changes to weights, minimums or resets.
- For hard caps, show unmet demand. For starting prices or negotiated rates, show the known floor and withhold exact ranking.

### Acceptance checks

- [ ] A team of 2 on a 5-seat minimum pays for 5 seats.
- [ ] Pooling reduces the example overage from 8 to 0.
- [ ] Disabling overages flags 80 uncovered requests on the per-seat plan.

---

Previous · [AI subscriptions](ai-subscriptions.md) · Next · [Model APIs](model-apis.md)
