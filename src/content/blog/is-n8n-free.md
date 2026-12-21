---
title: 'Is n8n Free? A Simple Guide for Beginners'
description: 'Is n8n free? A plain-language guide to every free and paid way to use n8n, with no technical background needed.'
heroImage: '/images/is-n8n-free-cover.png'
pubDate: 'Dec 04 2026'
updatedDate: 'Dec 17 2026'
---

**Short answer: yes, n8n can be free, if you run it on your own computer.** If you want n8n to run it for you on the internet, you get a free 14-day trial, and after that you pay.

You don't need to be a programmer to read this guide. I'm not one either. I'm a beginner, and I set n8n up on my Windows computer with step-by-step help from an AI assistant, Claude. This is the guide I wished I had on day one.

Prices were checked on n8n's official website on December 4, 2026. They can change, so look again before you pay.

## What is n8n, in one minute?

Imagine a row of dominoes. You tip the first one, and all the others fall by themselves.

n8n lets you build a row of dominoes for your computer work. For example: *"Every morning, find the latest news, and send it to my email."* You build it once, and then it runs by itself. Such a chain is called a **workflow**.

![A row of dominoes: you tip the first one and the rest fall by themselves](/images/ill-dominoes.png)

## A real example: social media on autopilot

Say you run a small page about cooking, and you want to post every day. Each day you must think of an idea, write the text, make a picture and publish. That is a lot of repeating work.

With n8n, you build the dominoes once:

1. **Your idea list.** You keep a simple table with post ideas, one per row.
2. **Every morning at 8:00,** n8n takes the next idea from the table.
3. **An AI tool writes the post** and a short caption.
4. **n8n saves the draft** for you to look at.
5. **You check it, press "OK",** and it goes out to your page. Nothing is posted without your approval.

Your daily work shrinks to one thing: checking the draft.

![Five steps of a daily social media post that runs on autopilot](/images/ill-social-flow.png)

The same dominoes can also make **videos**. That is what I am building: a table of topics, then an AI writes the script, a voice reads it, and a video file comes out at the end. I'll show that whole journey in this blog, step by step.

**How many runs does it use?** One post a day is about 30 runs a month. That fits easily into the free version, and even into the 1,000 runs of the trial.

## Which option fits me?

![Which n8n option fits you](/images/n8n-options.png)

## The options in plain words

There are two ways to use n8n:

- **On your own computer.** Like a game you install. Free, but you look after it.
- **On n8n's computers (called "Cloud").** Like a website you log in to. n8n looks after everything, but it costs money after the trial.

![Two ways to use n8n: on your own computer, or on n8n's computers](/images/ill-two-ways.png)

| Option | Price | Where it runs | In one sentence |
|---|---|---|---|
| Community edition | Free | Your computer | The free version. It does almost everything |
| Registered Community | Free | Your computer | The same, plus a few free extras for signing up with your email |
| Cloud free trial | Free for 14 days | n8n's computers | Try it before you decide |
| Cloud Starter | €20 a month if you pay for a year | n8n's computers | For one person with small tasks |
| Cloud Pro | €50 a month if you pay for a year | n8n's computers | For tasks that run often |
| Business | €667 a month if you pay for a year | Your computer | For companies, with extra team features |
| Enterprise | Ask n8n | Either | For very large companies |

Paying month by month costs more. Paying for a whole year saves 17%. Your website may show another currency.

## What does "a run" mean?

Paid plans don't count your steps. They count **runs**. A run is one full trip of your dominoes, from the first to the last. n8n's own word for it is "execution".

A small chain with 3 steps is one run. A big chain with 30 steps is also one run. That makes your bill easy to predict.

## Option 1: The free version on your computer

This is the **Community edition**. You install it on your own computer, and you pay n8n nothing. It has almost everything n8n can do, and there is no limit on how many runs you do.

What is missing? Mostly things that big teams need. Here they are in plain words:

| Missing | What it is |
|---|---|
| Teamwork | Sharing your workflows and passwords with other people |
| Company login | Signing in with a work account |
| Test and real copies | Keeping a safe copy for testing, away from the real one |
| Change history | Tracking every change in a special tool |
| Saved values | Keeping values you can reuse everywhere |
| Secret keeper | Storing passwords in a separate vault |
| Extra monitoring | Sending reports to other tools |

If you work alone, you will probably not miss any of these.

## Option 2: Sign up for free extras

This is a step many beginners miss, and it costs nothing. You give n8n your email, and n8n sends you a free key. The key unlocks:

- **Folders**, to keep your workflows tidy.
- **A fix-it helper**, to copy information from an old run and use it while you repair a problem.
- **Notes on your runs**, to save and search extra information about them.

![Email, then a free key, then free extras](/images/ill-free-key.png)

### How to get the key

1. Open n8n on your computer.
2. In the bottom-left corner, click the **three dots**.
3. Click **Settings**, then **Usage and plan**. On some versions it is called **Plan & usage**.
4. Click **Unlock**, type your email and click **Send me a free license key**.
5. Open your email. Click the button inside it. Or go back to the same page, click **Enter activation key** and paste the key.

After you register, the page looks like this. Look for the little **Registered** label next to "Community Edition".

![The Usage and plan page in n8n, showing Community Edition with a Registered label](/images/n8n-usage-and-plan.png)

n8n says the key never expires once it is activated.

<div class="callout tip">

**Tip.** Keep the key private, like a password. Hide it in screenshots.

</div>

## Option 3: The 14-day free trial

Don't want to install anything? Use the trial. You make an account, and n8n opens in your web browser.

![The 14 days of the trial, day by day](/images/ill-calendar.png)

**What you get**

- 14 days to try it.
- Up to **1,000 runs** in total.
- Most of the Pro features.
- **No bank card** needed.

**What you don't get:** a few Pro extras, such as admin roles and the connection n8n gives to programmers (called the "public API"). You also can't leave a long job running for more than 3 minutes.

### What happens when the trial ends

Nothing is charged. If you don't pay, n8n **deletes your account**. You have 90 days to download your workflows. After that, they are gone forever. In the Cloud settings, find **Export**, choose a backup and click **Download workflows**.

One catch: the download holds only your workflows, **not your passwords and logins**. You'll need to add those again.

<div class="callout tip">

**Tip.** Download your work while the trial is still on. Don't wait for the last day.

</div>

### How fast can 1,000 runs disappear?

![Plan limits compared with how often your workflow runs](/images/n8n-executions.png)

If your workflow runs **every 5 minutes**, that is 288 runs a day. 1,000 runs would be gone in about three and a half days. When you are testing, start the workflow yourself by hand, or make it run only once a day.

## Option 4: Paid plans

Pay when something really stops you, not before.

- **Starter** is for one person with small jobs. It allows 2,500 runs a month.
- **Pro** is for jobs that run often. It allows 10,000 runs a month.
- **Business** is for small companies that need team features. Remember: it runs on **your** computer, not on n8n's.
- **Enterprise** is for very large companies.

Tiny companies with fewer than 20 people may get 50% off Business with n8n's Startup plan.

## "Free" doesn't mean it costs nothing

The n8n program is free. The things around it may not be:

- **Your computer must be on.** If it sleeps, your workflow sleeps too.
- **Other services have their own prices.** For example, AI writing tools and voice tools usually charge you separately.
- **You are the boss of your own n8n.** Updates, backups and safety are your job.
- **Special doorbells need extra work.** Some tools need to "ring" your n8n from the internet. A computer at home is hidden from the internet by default.
- **A computer that is always on costs money** if you rent one.

n8n itself says that running it on your own is for experienced people. As a beginner, I think the best start is on your own computer, just for learning.

## How to install it for free (optional)

This part is a bit technical. You can skip it and use the trial first.

You need a free program called **Docker Desktop**. Think of it as a lunchbox: n8n sits inside, and nothing spills onto the rest of your computer. [Download it here](https://docs.docker.com/get-docker/), install it and open it.

Then open a text window for typing commands. On Windows, search the Start menu for **PowerShell** and open it.

**Step 1.** Make a place to keep your data. Copy this line, paste it, and press Enter:

```shell
docker volume create n8n_data
```

**Step 2.** Start n8n. Replace `Europe/London` with [your own time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). Everything must stay on one line:

```powershell
docker run -it --rm --name n8n -p 5678:5678 -e GENERIC_TIMEZONE="Europe/London" -e TZ="Europe/London" -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true -v n8n_data:/home/node/.n8n n8nio/n8n
```

**Step 3.** Open your web browser and go to `http://localhost:5678`. Make your account. You're in!

After you log in, you will see your n8n home page. Mine looks like this (I cropped my own workflows out of the picture):

![The n8n home page, called Overview, at localhost:5678](/images/n8n-overview.png)

In Docker Desktop, on the **Containers** tab, a green dot next to **n8n** means it is running:

![Docker Desktop with the n8n container running](/images/docker-containers.png)

Keep the black window open while you use n8n. Your work is saved in the data place from Step 1, so it is still there next time.

<div class="callout warn">

**Careful.** If you already use n8n, **don't run these lines again**. They are for a brand new start.

</div>

Also, n8n now calls this method "outdated" and recommends a newer one, called Docker Compose. It is good for learning, but before you do anything serious, [read n8n's current guide](https://docs.n8n.io/deploy/host-n8n/install-options/install-using-docker-compose/) or ask an AI assistant to walk you through it.

## Can I use free n8n to make money?

Mostly yes. n8n isn't "open source" in the strict sense. It uses its own rules, called the **Sustainable Use License**. In plain words:

- **Yes:** personal projects, learning and automating your own business.
- **Yes:** helping a client by building automations for their own work.
- **No (without asking n8n first):** selling a product or service that is mostly n8n itself, such as letting people pay to use your n8n.

Not sure? [Read the rules](https://docs.n8n.io/n8n-community-license/sustainable-use-license/) or write to license@n8n.io. This is not legal advice.

## My simple plan for beginners

1. **Just curious?** Take the 14-day trial. Download your work before it ends.
2. **Want to keep learning for free?** Install the free version on your computer.
3. **Already installed it?** Get the free key for the extras.
4. **Need it to work day and night?** Compare renting a computer with Cloud Starter.
5. **Working in a company or team?** Find out which missing feature you truly need, then pick the plan that has it.

![Five steps from curious to team, like a staircase](/images/ill-stairs.png)

## Quick questions

**Is there a free forever plan on n8n Cloud?**
No. There is a 14-day trial, and then you pay.

**Is the version on my computer really free?**
Yes, n8n charges nothing for it. Other services you connect may still cost money.

**Do I need a bank card for the trial?**
No.

**Does the free key run out?**
n8n says it doesn't, once it is activated.

## Where the facts come from

- [n8n pricing](https://n8n.io/pricing/)
- [Free and paid editions on your computer](https://docs.n8n.io/deploy/host-n8n/community-edition-features/)
- [The Cloud free trial](https://docs.n8n.io/deploy/use-n8n-cloud/start-your-free-trial/)
- [Install with Docker](https://docs.n8n.io/deploy/host-n8n/install-options/install-with-docker/)
