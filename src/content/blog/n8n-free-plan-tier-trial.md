---
title: "n8n Free Plan, Free Tier and Free Trial: What You Actually Get"
description: "n8n has no permanent free Cloud plan. Here is what the 14-day trial, the free Community Edition and the Starter plan really include."
pubDate: "Dec 03 2026"
heroImage: "/blog-placeholder-3.jpg"
---

Short answer: **there is no permanent free n8n Cloud plan.** The free options are the self-hosted Community Edition and a 14-day Cloud trial. After the trial, Cloud starts at €20 per month.

I run the Community Edition on my own PC. The trial and plan details below come from n8n's official pages, not from my own testing.

## What you get

n8n's own documentation lists the Cloud options as a free trial, Starter, Pro and Enterprise. I found no always-free Cloud plan on that list. That leaves three ways to start without paying:

- **Community Edition.** Free software that you run yourself. See [Is n8n Free?](/blog/is-n8n-free/) for the license rules and the setup steps.
- **Cloud free trial.** n8n hosts it for 14 days. You get Pro features, with a limit of 1,000 executions. No credit card is required.
- **Cloud Starter.** Not free, but the cheapest hosted plan, at €20 per month when billed annually.

Not everything is in the trial. It does not include admin roles, the project editor role, named versions, workflow diffs and the n8n public API.

## What it costs

| | Community Edition | Cloud free trial | Cloud Starter |
|---|---|---|---|
| Price | €0 for the software | €0 for 14 days | €20/month billed annually |
| Credit card | Not needed | Not needed | Needed to subscribe |
| Who hosts it | You | n8n | n8n |
| Executions | Limited by your hardware | 1,000 | 2,500 per month |
| Concurrent executions | Not set by a plan | 5 | 5 |
| AI assistant | Bring your own key, no credit limits | 800 credits plus 100 AI credits | 1,600 credits per month |
| After the period ends | Keeps running | Instance is deleted | Keeps running while you pay |

Prices were checked on 30 November 2026. Plans change, so check the [official pricing page](https://n8n.io/pricing) before you decide. An execution is one full run of a workflow, no matter how many steps it has.

## Free path step by step

1. **Decide who should run n8n.** Your own computer means the Community Edition. If you would rather not run anything, use the Cloud trial.
2. **For the trial, sign up on n8n's site.** No credit card is needed, and you have 14 days.
3. **Build one or two real workflows,** not a demo. You only have 1,000 executions, so avoid schedules that run every few minutes.
4. **Check your usage.** The Insights dashboard shows your execution counts.
5. **Download your workflows before the trial ends.** If you do not upgrade, n8n deletes the instance. You have 90 days after the trial to download your workflows and reuse them later.

## When paying makes sense

1. **You want to keep the Cloud instance after the trial.** Starter is €20 per month billed annually for 2,500 executions. Pro is €50 per month for 10,000.
2. **You are running into the limits.** Starter and the trial allow 5 concurrent executions. Pro allows up to 50, and has more shared projects and workflow history.
3. **You need team features or a discount.** SSO, multiple environments and Git version control come with Business, which is self-hosted only. Companies under 20 employees can check n8n's Startup plan, which gives 50% off Business.

## Common mistakes

- **Waiting for a free plan that does not exist.** If you want free, self-host or use the trial.
- **Building on the public API during the trial.** It is not included.
- **Letting the trial run out.** The instance is deleted. Export your workflows first.
- **Burning the 1,000 executions on a frequent schedule.** Each scheduled run counts as one execution.
- **Comparing prices without the billing period.** The €20 and €50 figures assume annual billing.
