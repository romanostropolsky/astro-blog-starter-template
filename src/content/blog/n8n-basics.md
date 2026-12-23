---
title: 'n8n Basics: Workflow, Node, Trigger and Execution Explained'
description: 'Four n8n words explained with one small example: a form that picks the right reply. With real screenshots.'
pubDate: 'Dec 23 2026'
heroImage: '/images/n8n-basics-cover.png'
---

You only need **four words** to start with n8n: workflow, node, trigger and execution. Let's learn them with one small example.

**The task:** a person fills in a form. If they ask about price, n8n prepares one reply. If not, it prepares another.

New to the tool? Read [What is n8n?](/blog/what-is-n8n/) first.

## 1. Workflow: the whole chain

A workflow is all your steps joined together. Think of it as a recipe.

![The whole workflow: a form, a check and two replies](/images/n8n-basics-workflow.png)

The green lines show the path the data took. The grey line was not used this time.

## 2. Node: one step

Each box is a node. One node does one job. Our workflow has four:

| Node | Its job |
|---|---|
| On form submission | Shows a form and receives the answers |
| If | Asks a yes or no question |
| Price reply | Writes the reply about prices |
| General reply | Writes the reply for everything else |

The two reply nodes are both **Edit Fields (Set)** nodes. I renamed them so I can tell them apart.

## 3. Trigger: what starts it all

The trigger is the first node. Here it is **On form submission**: nothing happens until someone sends the form.

My form has two fields, *Name* and *Topic*. I typed "Anna" and "price". This is what n8n received:

![Data received from the form: Anna and price](/images/n8n-basics-form-data.png)

## The check: If

The **If** node compares the topic with the word *price*.

![The If condition: Topic is equal to price](/images/n8n-basics-if.png)

`{{ $json.Topic }}` looks scary, but it only means "take the Topic from the previous step". I did not type it. I dragged the *Topic* field into the box with my mouse.

- Yes: the data goes to the **true** output.
- No: it goes to the **false** output.

The topic was "price", so the reply was:

![The result: We will send you our prices](/images/n8n-basics-reply.png)

## 4. Execution: one run

Every time the workflow runs, n8n records an execution. Open the **Executions** tab to see the list and check what happened in each run.

![The list of executions with successful runs](/images/n8n-basics-executions.png)

The **Editor** tab is where you build. The **Executions** tab is where you look back.

## What this example does not do

It **does not send anything** to anyone. It only prepares the text inside n8n. To send it, you would add an email or messenger node and connect your account.

It was also a test run. For real visitors you need to publish the workflow, and they must be able to reach your n8n. An n8n on your home computer (a *localhost* address) is usually not reachable from outside.

## Try it yourself

Run the workflow again and type "hello" as the topic. The data should now go down to **General reply**.

I tried it. The green line turned down, and the reply was "Thank you, we will answer soon":

![With the topic hello the data goes to General reply](/images/n8n-basics-workflow-hello.png)
