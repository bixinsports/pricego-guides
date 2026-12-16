# VPS & hosting

[English index](README.md) · [简体中文](../zh/hosting.md) · [Comparison and publication rules](method.md)

**What does a server that meets demand cost over a year including traffic, addresses and renewals?**

Budget test machines by runtime, always-on services by full months and download sites by peak transfer. RAM and a starting price alone tell you little about production cost.

[View live listings](https://pricego.cc/en/categories/hosting/) · [Lightsail](https://pricego.cc/en/products/aws-lightsail/) · [DigitalOcean](https://pricego.cc/en/products/digitalocean/) · [Hetzner](https://pricego.cc/en/products/hetzner-cloud/) · [Multi-service budgets](scenarios.md)

## Choose your scenario

| Scenario | Priority | Check before deciding |
| --- | --- | --- |
| Development VM | Runs a few days a month | Check minimum increments, stop versus destroy, snapshots and reserved addresses |
| Always-on site | Predictable invoices | Check sustained shared CPU performance, recovery window and full renewal price |
| Media delivery | Transfer dominates | Check egress direction, regional differences, excess rates and throttling |

## Decision process

1. Select region, VM or managed app, architecture, shared or dedicated CPU, memory, disk class and public address needs.
2. Enter runtime and outbound transfer. Filter available configurations, then inspect initial, recurring and annual costs and upgrade terms.

## Evidence and comparison groups

- **Evidence** Check SKU, regional availability, network rates and billing periods. Record GPU and VRAM, backups, IPv4, port speed and transfer allowance.
- **Grouping** Separate capped hourly, monthly and prepaid annual plans. Filter port speed and transfer volume independently. Preserve GB and GiB.

## Cost model

Sum compute, addresses, backups and excess egress each month. Add setup once. Apply monthly caps only to covered components.

> **Illustration in USD**
>
> Pay 4 initially, then 8 monthly, plus 1 monthly for an address. With 600 GB used, 500 GB included and 0.02 per extra GB, a year costs 4 + 11 × 8 + 12 × (1 + 100 × 0.02) = 128.

## When should an egress-heavy site upgrade?

The USD amounts below illustrate the decision. They are fictional and independent of the linked products.

| Option | Assumptions | Result |
| --- | --- | --- |
| Small | 8 includes 500 GB, then 0.02 per GB | 600 GB costs 10 and 900 GB costs 16 |
| Higher allowance | 14 includes 1,000 GB | Both workloads cost 14 with equal compute, IP and backup terms |

The tie is 800 GB. With 1 month at 900 GB and 11 at 600 GB, the small plan costs 126 a year versus 168 for the larger plan. One spike alone does not justify a year-long upgrade.

## Common questions

### Does a 1 Gbps port tell me monthly transfer?

It describes speed. Check monthly volume, traffic direction and fair-use terms. Normalize GB and GiB.

### What should I check after shutdown?

Review billing status separately for the instance, volumes, snapshots and public addresses. Verify recovery before relying on retained data.

---

## Editorial review

The following are review targets. Use the [correction checklist](contributing.md) to report a discrepancy with public evidence.

### Review and exceptions

- Check regular rates daily and short promotions every 6 hours. Retire discounts at expiry.
- Remove sold-out regions. Regroup changed resources or locations. Show only the first term when renewal is unknown.

### Acceptance checks

- [ ] The same SKU has independent availability in two regions.
- [ ] At 500 GB the example incurs no overage.
- [ ] Persistent storage charges remain at zero runtime when applicable.

---

Previous · [Model APIs](model-apis.md) · Next · [Domains & DNS](domains.md)
