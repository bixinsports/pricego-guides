# Merchant payments

[English index](README.md) · [简体中文](../zh/merchant-payments.md) · [Comparison and publication rules](method.md)

**At equal sales volume, how do transaction count, method and settlement path affect fees?**

Group sales by ticket size. Fixed fees can dominate small orders while percentage charges matter more for larger purchases. First match payment, settlement and service scope.

[View live listings](https://pricego.cc/en/categories/merchant-payments/) · [Adyen](https://pricego.cc/en/products/adyen/) · [Paddle](https://pricego.cc/en/products/paddle/) · [Airwallex](https://pricego.cc/en/products/airwallex-payments/) · [Multi-service budgets](scenarios.md)

## Choose your scenario

| Scenario | Priority | Check before deciding |
| --- | --- | --- |
| Small frequent orders | Fixed charge | Use actual count and smallest ticket, checking minimums and rounding |
| Recurring billing | Payment events | Track initial charges, retry and partial refund rules. Separate successful charges from attempts |
| Cross-market sales | Funds flow | Separate customer, settlement and payout currencies, surcharges and timing |

## Decision process

1. Choose merchant market, account type, method, payer location and settlement currency. Check eligibility first.
2. Enter counts, amounts, refunds and payouts for each path. Compare fee components, estimated net proceeds and effective rates.

## Evidence and comparison groups

- **Evidence** Check public eligibility, fee schedules, minimum fees, refund treatment, cross-border extras and payout terms. Use fictional orders only.
- **Grouping** Separate domestic and cross-border, online and in-person, standard and negotiated accounts. Keep each fixed fee’s currency and trigger.

## Cost model

Compute percentage and fixed charges per transaction, then apply documented minimums and rounding. Add cross-border, FX, payout and monthly costs. Divide fees by positive gross sales for the effective rate.

> **Illustration in USD**
>
> For 100 sales of 20 at 2% plus 0.30 each and no other charges, fees are 2,000 × 2% + 100 × 0.30 = 70. Net proceeds are 1,930 and the effective rate is 3.5%.

## At what ticket size does a lower fixed fee help?

The USD amounts below illustrate the decision. They are fictional and independent of the linked products.

| Option | Assumptions | Result |
| --- | --- | --- |
| Option A | 2% + 0.30 | A sale of 10 costs 0.50 and a sale of 100 costs 2.30 |
| Option B | 2.5% + 0.10 | A sale of 10 costs 0.35 and a sale of 100 costs 2.60 |

With one currency and no extras, both charge 1.10 on 40. For 80 sales of 10 and 20 sales of 100, A costs 86 and B costs 80. Apply actual minimums and tiers to your distribution.

## Common questions

### Is a processing fee the full cost?

Where method or network fees also apply, the processing component is a subtotal. Check the applicable schedule and contract.

### How can I check the first statement?

Reconcile one domestic sale, refund and cross-border sale against actual settlement. Keep statements out of public issues.

---

## Editorial review

The following are review targets. Use the [correction checklist](contributing.md) to report a discrepancy with public evidence.

### Review and exceptions

- Check fees and eligibility daily. Review term changes and schedule the new version for its effective date.
- Flag per-sale minimum uncertainty when only an average is available. Show known costs alone when negotiated, refund or FX terms are missing.

### Acceptance checks

- [ ] Splitting 2,000 into 200 sales of 10 raises fees to 100.
- [ ] Zero volume leaves the effective rate undefined and monthly fees visible.
- [ ] Domestic same-currency sales omit cross-border-only charges.

---

Previous · [Digital subscriptions](subscriptions.md) · Next · [Payment & virtual cards](cards.md)
