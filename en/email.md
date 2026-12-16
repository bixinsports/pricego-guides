# Email

[English index](README.md) · [简体中文](../zh/email.md) · [Comparison and publication rules](method.md)

**Which plans cover team mailboxes and application delivery, and what happens above quota?**

Separate inboxes people use from messages an application sends. Support staff need login, archives and replies. Order notifications depend on burst capacity, bounce handling and logs.

[View live listings](https://pricego.cc/en/categories/email/) · [Amazon SES](https://pricego.cc/en/products/amazon-ses/) · [Fastmail](https://pricego.cc/en/products/fastmail/) · [Google Workspace](https://pricego.cc/en/products/google-workspace/) · [Multi-service budgets](scenarios.md)

## Choose your scenario

| Scenario | Priority | Check before deciding |
| --- | --- | --- |
| Team inboxes | Separate history | Compare users, aliases, shared mailboxes and archive fees after departure |
| Transactional | Sign-ups and orders | Translate recipients into billable volume. Check throughput, daily limits and attachments |
| Campaigns | Audience segments | Check billable contacts, duplicate lists, unsubscribes and monthly send multiples |

## Decision process

1. Choose inboxes, transactional delivery or campaigns. Enter users, storage per inbox, domains, monthly sends and peak daily volume.
2. Check aliases, shared inboxes, contact limits, attachments and dedicated IP needs. List combinations that handle peaks.

## Evidence and comparison groups

- **Evidence** Verify billable mailboxes on the plan page. Check recipient versus message counts, retries and overages in the usage guide.
- **Grouping** Compare inboxes by seats and capacity and delivery by matching meters. Test daily, monthly and contact limits separately.

## Cost model

Sum paid seats, delivery base, extra blocks and options. Round excess volume up to whole blocks for block billing.

> **Illustration in USD**
>
> 5 mailboxes cost 3 each. Delivery costs 10 for 20,000 sends. At 22,100 sends, extra blocks of 1,000 cost 2 each. Monthly total is 5 × 3 + 10 + 3 × 2 = 31.

## Why can a campaign miss its deadline despite spare monthly capacity?

The USD amounts below illustrate the decision. They are fictional and independent of the linked products.

| Option | Assumptions | Result |
| --- | --- | --- |
| Average day | 30,000 messages ÷ 30 days = 1,000 | A daily cap of 2,000 looks sufficient |
| Campaign day | 4,500 messages due that day | The shortfall is 2,500 despite remaining monthly capacity |

A fixed daily cap requires at least 3 days even with no other traffic. Reserve sufficient peak capacity for time-sensitive orders. Schedule campaigns in batches where permitted.

## Common questions

### Does every address require a seat?

Check for independent login and storage. Aliases can share an inbox, and a shared inbox may require licensed users.

### How do multiple recipients count?

One message to 5 people can consume 5 units under recipient billing. Check copy, blind-copy and retry rules.

---

## Editorial review

The following are review targets. Use the [correction checklist](contributing.md) to report a discrepancy with public evidence.

### Review and exceptions

- Check plans, sending limits and extras daily. Rebuild usage assumptions when the meter changes.
- Show unmet demand and upgrade options for suspension or throttling. Keep a subtotal for undisclosed overages.

### Acceptance checks

- [ ] Free aliases add no paid seats.
- [ ] Increasing usage from 22,000 to 22,001 adds one block.
- [ ] Flag a daily peak breach even with monthly capacity remaining.

---

Previous · [Domains & DNS](domains.md) · Next · [Databases & storage](data.md)
