---
title: 'What Is n8n? A Simple Explanation for Non-Programmers'
description: 'n8n is a tool that does your repeat tasks for you. Here is how it works, what you can build, and what it costs, in plain words.'
pubDate: 'Dec 22 2026'
heroImage: '/images/what-is-n8n-cover.png'
---

**n8n is a tool that does repeat tasks for you.** You show it the steps once. After that, it follows them again and again.

Think of a row of dominoes. You push the first one, and the rest fall by themselves.

I am a beginner. I set up n8n on my Windows computer with Docker, using hints from an AI assistant (Claude). So this guide is written for people who do not code.

> **Good to know:** Claude has a free plan, but it has limits. You can only send a certain amount in a 5-hour window and in a week, and not all models are included. Check the current terms on the [Claude pricing page](https://claude.com/pricing).

## How does it work?

An automation is like packing a lunchbox in the same order every morning. First something starts it, then the steps happen, then you have a result.

![The three parts of an automation: trigger, action, result](/images/ill-n8n-three-parts.png)

In n8n you will see a few new words:

- **Workflow**: the whole chain of steps.
- **Node**: one step, shown as a small box on the screen.
- **Trigger**: the first box. It decides when the chain starts.
- **Execution**: one run of the whole chain, from start to finish.

You connect the boxes with lines. Most of the time you click and fill in fields. Sometimes you need a small formula. Code is possible, but you can start without it.

## A small example

Someone fills in your sign-up form. Without automation, you copy their details and answer them yourself. With n8n, you build those steps once.

![Doing a task by hand compared with doing it with n8n](/images/ill-n8n-hand-vs-auto.png)

The first setup takes some time. You also need to connect your accounts, such as email or a spreadsheet, and test that everything works. The time you save comes later.

## What can you automate?

n8n says it has more than 500 ready-made connections to apps and services. You can start with something small.

![Four ideas for a first workflow](/images/ill-n8n-ideas.png)

Pick a task that you do often and that always has the same steps. That is the best first project.

## Where does n8n run?

You have two main choices.

| | n8n Cloud | Your own computer or server |
|---|---|---|
| Who takes care of it | n8n | You |
| Setup | Sign up in a browser | Install it, for example with Docker |
| Price | Free 14-day trial, then paid | Community Edition is free |
| Good for | An easy start | Learning and saving money |

> **Watch out:** if n8n runs on your home computer, your workflows work only while that computer is on. Also, other websites and people usually cannot reach it without extra setup.

## How much does n8n cost?

The self-hosted Community Edition has no subscription fee. A server, if you rent one, costs money, and so can other services you connect, such as AI tools.

As of December 2026, the smallest n8n Cloud plan is about €20 a month ($20 in the US) when you pay for a year. Prices change, so check the official pricing page before you buy.

Read more: [Is n8n free?](/blog/is-n8n-free/) and [the n8n free trial](/blog/n8n-free-trial/).

## Is n8n open source?

Not in the strict sense. n8n calls its license "fair-code". You can see the code and run it yourself, but there are limits, mostly on selling it to others.

## Is n8n right for you?

It can be a good fit if:

- you repeat the same computer task every week;
- you like seeing the steps as boxes and lines;
- you are ready to spend a few evenings learning.

It may be the wrong choice if you want something that works with no learning at all. You can also compare it with another popular tool: [n8n vs Make](/blog/n8n-vs-make/).

## Your first step

Write down one boring task in three lines: what starts it, what you do, and what you get. That is your first workflow on paper.

*Why the strange name? It comes from "nodemation" (node + automation). There are 8 letters between the two n's. You say it "n-eight-n".*
