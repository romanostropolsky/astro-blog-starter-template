---
title: "Is n8n Free? What You Get at $0 and When Paying Makes Sense"
description: "n8n is free to self-host for your own use, with limits. Here is what costs nothing, what costs money, and the real plan prices."
pubDate: "Dec 02 2026"
heroImage: "/blog-placeholder-3.jpg"
---

Short answer: **yes, n8n can cost $0, but only in one specific way.** You run the free Community Edition on your own computer or server. If you want n8n to host it for you, you pay.

## What you get

n8n comes in two forms:

- **Community Edition (self-hosted).** A standard version you install yourself. The software is free under n8n's Sustainable Use License. You pay only for the machine it runs on.
- **n8n Cloud.** n8n hosts everything for you. There is a 14-day free trial, then paid plans starting at €20 per month when billed annually.

The free license has rules. You may use n8n to run your own business, for personal projects, and for learning or research. You may build automations for clients on your instance, as long as the clients can't create or edit them, and you may charge for setup, training and consulting. You may not host n8n as a service where clients build their own workflows, and you may not remove n8n's branding and resell it.

I'm new to n8n and to working with APIs. I run n8n on my own Windows PC in Docker, and I set it up step by step with the help of an AI assistant. I use it for a growing list of automations, including sending drafts to this blog's GitHub repository.

## What it costs

| | Free | Cheap | Paid |
|---|---|---|---|
| Option | Community Edition on your own computer | Cloud Starter, or Community Edition on a small server | Cloud Pro, Business or Enterprise |
| Price | €0 for the software | €20/month billed annually (Starter) | €50/month (Pro), €667/month (Business), Enterprise on request |
| Executions per month | Limited by your hardware | 2,500 | 10,000 (Pro), 40,000 (Business) |
| Who hosts it | You | n8n (Starter) or you | n8n (Pro), you (Business is self-hosted only) |
| Good for | Learning, personal automations | First real workflows | Production work and teams |

Prices are per month when billed annually, and were checked on 30 November 2026. Annual billing saves 17%, so paying monthly costs more. Plans change, so check the [official pricing page](https://n8n.io/pricing) before you decide. An execution is one full run of a workflow, no matter how many steps it has.

## Free path step by step

1. **Check the license fits your use.** Personal projects, your own business and learning are covered (see above).
2. **Install Docker Desktop.** It is available for Windows, Mac and Linux, and n8n recommends Docker for self-hosting.
3. **Run n8n.** Open a terminal and run:

```
docker volume create n8n_data
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

   The official guide also sets your timezone with the `GENERIC_TIMEZONE` variable. Set it, so scheduled workflows run at the right time, and copy the current full command from the n8n docs.
4. **Open the editor.** Go to http://localhost:5678 in your browser.
5. **Build your first workflow** and keep an eye on the limits below.

Two things to know. n8n says self-hosting is meant for experienced users, and mistakes can lead to data loss, security issues and downtime. And your workflows and data live in the `n8n_data` volume, so back it up. Scheduled workflows only run while the container runs.

The software has cost me €0 so far. I haven't measured what the PC's electricity costs, so I won't give a number. My first mistakes were small but real: a file I sent from n8n to GitHub lost its line breaks and broke my site build, and a GitHub connection failed with "Couldn't connect" because one field was empty.

## When paying makes sense

1. **You don't want to run a server.** Start with the Cloud free trial: 14 days, Pro features, 1,000 executions, no credit card. If you don't upgrade, n8n deletes the instance, but you have 90 days to download your workflows.
2. **Your workflows must run all the time.** A daily schedule is about 30 to 31 executions a month. A workflow that runs every 5 minutes is about 8,600 to 8,900. That is far above Starter's 2,500 and fits inside Pro's 10,000. The other way to solve this is an always-on server, where you pay for the server instead.
3. **You need team or governance features.** SSO and LDAP, multiple environments and Git version control are not in Starter or Pro. They start with Business (self-hosted only) or Enterprise.

## Common mistakes

- **Treating "free" as "no cost".** The software is free. The machine, the electricity and your time are not.
- **Giving clients access to build workflows on your instance.** The free license does not allow it.
- **Counting steps instead of runs.** Cloud plans are priced by executions, and one run is one execution however many steps it has.
- **Forgetting the trial ends.** After 14 days without upgrading, the Cloud instance is deleted.
- **Skipping backups.** If the `n8n_data` volume is lost, your workflows are lost.
