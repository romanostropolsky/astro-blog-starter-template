---
title: 'Is n8n Free? Every Free and Paid Option Explained'
description: 'Is n8n free? Compare Community, Registered Community, the 14-day Cloud trial and paid plans, with limits, a Docker setup and a free-first path.'
pubDate: 'Dec 04 2026'
updatedDate: 'Dec 04 2026'
---

**Short answer: yes, if you host it yourself.** The n8n Community edition costs nothing in license fees for personal projects and for running your own business. n8n Cloud, where n8n hosts everything for you, has a free trial but no permanent free plan.

I'm a beginner. I run n8n on a Windows computer with Docker, and I set it up with step-by-step help from Claude, an AI assistant. This guide is the map I wanted before I started. Prices and limits were checked against n8n's official pricing page and documentation on December 4, 2026. They can change, so check again before you pay.

![Decision diagram: which n8n option fits you](/images/n8n-options.png)

## All your options at a glance

| Option | Price | Who hosts it | Main limit |
|---|---|---|---|
| Community edition | Free | You | Some team and company features are missing |
| Registered Community | Free | You | Same, plus a few extras |
| Cloud free trial | Free for 14 days | n8n | 1,000 executions |
| Cloud Starter | €20/month, billed annually | n8n | 2,500 executions per month |
| Cloud Pro | €50/month, billed annually | n8n | 10,000 executions per month |
| Business | €667/month, billed annually | You | 40,000 executions per month |
| Enterprise | Contact sales | n8n or you | Custom |

n8n may show other currencies depending on where you are. Paying monthly costs more: the pricing page says annual billing saves 17%.

## First, what is an execution?

An **execution** is one run of a whole workflow. A workflow with 3 steps and a workflow with 30 steps both use one execution per run. This matters because n8n's paid plans are priced by monthly executions, not by the number of steps.

A **workflow** is your automation: a chain of blocks called **nodes**. For example: "every morning, read a news feed, then send me an email".

## Option 1: Community edition (free, self-hosted)

"Self-hosted" means n8n runs on a computer you control: your laptop, a home server or a rented server. The Community edition includes almost the complete feature set of n8n, and there is no monthly execution quota to buy.

### What the Community edition does not include

According to n8n's documentation, these features are missing:

| Missing feature | What it means in plain words |
|---|---|
| Custom variables | Saved values you can reuse across workflows |
| Environments | Separate spaces for testing and for real work |
| Version control using Git | Tracking workflow changes in a Git repository |
| External secrets | Keeping passwords and API keys in a separate secrets service |
| External storage for binary data | Storing files such as images and videos in outside storage |
| Log streaming | Sending logs to a monitoring service (normal logging is included) |
| Multi-main mode | Running several main servers for reliability (queue mode is included) |
| Team projects | Grouping workflows by team |
| SSO (SAML, OIDC, LDAP) | Signing in with a company account |
| Sharing workflows and credentials | Only the instance owner and the creator can access them |

If you work alone and are just learning, you will probably not miss most of these.

## Option 2: Registered Community edition (still free)

This is the step many beginners skip. You register your Community edition with an email address and receive a free license key. It unlocks:

- **Folders**, to keep your workflows organized.
- **Debug in editor**, to copy data from a past run into the editor and fix a problem using that data.
- **Custom execution data**, to save, find and annotate information about your runs.

### How to unlock it

1. Open your n8n and click the **three dots** icon in the lower-left corner.
2. Choose **Settings**, then **Plan & usage** (some versions call it **Usage and plan**).
3. Click **Unlock**, enter your email and select **Send me a free license key**.
4. Open the email from n8n.
5. Click the activation button in the email, or return to the same settings page, select **Enter activation key** and paste the key.

On a brand new installation, you can also choose to register while creating your account.

n8n's documentation says that once activated, the license does not expire. Registering does not unlock the paid features in the table above. Treat your key like a password and hide it in screenshots.


## Option 3: The 14-day Cloud free trial

If you don't want to install anything, n8n Cloud is the fastest start. You sign up, and the editor opens in your browser.

### What you get

- **14 days** with Pro-level features, such as global variables, the Insights dashboard and 5 days of workflow history
- **1,000 executions** in total
- **5 concurrent executions** (runs happening at the same moment)
- A **180-second timeout** for a single execution
- **1 team project**
- Limited AI credits
- **No credit card** needed

### What you don't get

The trial is not a full copy of Pro. According to the pricing page, it does not include admin roles, the project editor role, named versions, workflow diffs or the n8n public API. If your plan depends on controlling n8n through its API, the trial won't let you test that.

### What happens when it ends

You don't need to cancel anything, and you are not charged. If you don't upgrade, the trial expires and n8n deletes your instance.

You have **90 days** after the trial ends to download your workflows. After that, they are permanently deleted. In the Cloud console, open **Export**, pick a backup under **Workflow backups** and select **Download workflows**. These backups contain workflows only, **never credentials**, so you will have to connect your accounts again in a new instance.

My advice: don't wait for the last day. Export any workflow you care about while the trial is still running.

*There is also a separate 14-day trial of the Business plan. Unlike the Cloud trial, it requires a credit card.*

### How fast 1,000 executions can disappear

| Your schedule | Runs in about a month | Fits in 1,000? |
|---|---|---|
| Once a day | about 30 | Yes |
| Once an hour | about 720 | Yes |
| Every 15 minutes | about 2,900 | No |
| Every 5 minutes | about 8,600–8,900 | No |

The trial lasts only 14 days, but the lesson is the same: a workflow that runs every 5 minutes makes 288 runs a day and would use up 1,000 executions in about three and a half days. While testing, run your workflow by hand or choose a long interval.

![Bar chart: n8n plan execution limits compared with schedule usage](/images/n8n-executions.png)

## Option 4: Paid plans, and when they make sense

| Plan | Executions per month | Concurrent executions | Worth considering when |
|---|---|---|---|
| Starter | 2,500 | 5 | You want hosting handled for you and your workflows are light |
| Pro | 10,000 | 20 or 50, depending on plan size | You run important workflows often, or need global variables and admin roles |
| Business | 40,000 | Check with n8n | A company with fewer than 100 employees needs SSO, Git or environments on its own servers |
| Enterprise | Custom | 200+ | You need external secrets, log streaming or dedicated support |

Two details are easy to miss. Business is **self-hosted only**, so paying for it does not give you hosting. And Starter limits a single execution to 5 minutes, while Pro allows 40.

Small companies with fewer than 20 employees can check n8n's **Startup plan**, which offers 50% off Business if you qualify.

## "Free" does not mean zero cost

Self-hosting has no license fee, but keep these in mind:

- **Your computer must be on.** If n8n runs on your laptop and the laptop sleeps, scheduled workflows don't run.
- **Outside services have their own prices.** AI models, voice generators and other APIs bill you separately.
- **You are the administrator.** Updates, backups and security are your job.
- **Webhooks need extra setup.** A service on the internet cannot reach `localhost` on your computer by default.
- **A server costs money** if you want n8n online around the clock.

n8n itself recommends self-hosting for experienced users, because mistakes can lead to data loss or security problems. As a beginner, I think running it **locally, for learning**, is a reasonable place to start. Putting it on the public internet is a bigger step.

## How to run n8n for free with Docker

**Docker** is a program that runs applications in isolated boxes called **containers**. Install [Docker Desktop](https://docs.docker.com/get-docker/) and start it.

A note before you copy anything: n8n currently marks its simple Docker instructions as outdated and recommends [Docker Compose](https://docs.n8n.io/deploy/host-n8n/install-options/install-using-docker-compose/). The official Compose guide also sets up extra services for the n8n Assistant, asks for at least 4 GB of RAM and 2 vCPUs, and asks Windows users to work inside WSL. The single command below is shorter and fine for a first local experiment. For anything serious, follow the current official guide.

If you already run n8n, don't switch commands blindly. A different volume name will open an empty n8n.

**Step 1.** Create a volume, a place where Docker keeps your data:

```shell
docker volume create n8n_data
```

**Step 2.** Start n8n. Replace `Europe/London` with [your time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

On **Windows PowerShell**, use this one line:

```powershell
docker run -it --rm --name n8n -p 5678:5678 -e GENERIC_TIMEZONE="Europe/London" -e TZ="Europe/London" -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true -v n8n_data:/home/node/.n8n n8nio/n8n
```

On **Mac or Linux**:

```shell
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE="Europe/London" \
  -e TZ="Europe/London" \
  -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

**Step 3.** Open `http://localhost:5678` in your browser and create your account.

What the settings do:

- `-p 5678:5678` lets your browser reach n8n.
- `GENERIC_TIMEZONE` sets the time used by schedule nodes.
- `TZ` sets the system time inside the container.
- `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true` protects the n8n settings file.
- `-v n8n_data:/home/node/.n8n` keeps your workflows and credentials after a restart.

Keep the terminal window open while you use n8n. Closing n8n removes the container, but your data stays in the `n8n_data` volume. To update, stop n8n, run `docker pull n8nio/n8n`, then start it again with the same command. Back up your data before updating.


## Can you use free n8n for business?

n8n is not "open source" in the strict sense. It is **fair-code**, under the **Sustainable Use License**. In simple terms:

- **Allowed:** personal projects, learning and automating your own business.
- **Also allowed:** being paid to consult or to build workflows for a client's internal use.
- **Not allowed without another agreement:** selling a product or service whose value comes mostly from n8n, such as charging people for access to your hosted n8n.

If your case is unclear, read the [license page](https://docs.n8n.io/n8n-community-license/sustainable-use-license/) or ask n8n at license@n8n.io. This is a summary, not legal advice.

## The free-first path I suggest

1. **Just curious?** Use the Cloud trial to see if you like how n8n works. Export your workflows before it ends.
2. **Want to keep learning for free?** Install the Community edition locally.
3. **Installed it?** Register it and unlock the free extras.
4. **Need workflows running day and night?** Compare the cost and effort of your own server with Cloud Starter.
5. **Working in a team or company?** Check which missing feature you really need, then pick the plan that includes it.

Pay when a real limit is blocking you, not before.

## FAQ

**Is there a free n8n Cloud plan?**
No. Cloud has a 14-day free trial, then a paid plan.

**Is self-hosted n8n really free?**
The Community edition has no license fee. Your hardware, server and third-party services can still cost money.

**Do I need a credit card for the trial?**
Not for the n8n Cloud trial. The Business plan trial does require one.

**Does the registration key expire?**
n8n's documentation says that once activated, it does not.

## Official sources

- [n8n pricing](https://n8n.io/pricing/)
- [Compare self-hosted editions](https://docs.n8n.io/deploy/host-n8n/community-edition-features/)
- [Cloud free trial](https://docs.n8n.io/deploy/use-n8n-cloud/start-your-free-trial/)
- [Install with Docker](https://docs.n8n.io/deploy/host-n8n/install-options/install-with-docker/)
