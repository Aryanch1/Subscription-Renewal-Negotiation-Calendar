---
name: Subscription Renewal Negotiation Calendar
description: "Builds a renewal negotiation calendar: renewal dates, usage check, negotiation windows, and cancel-or-keep decisions."
author: Aryanmouli Cherupalli
---

# Subscription Renewal Negotiation Calendar

Author: Aryanmouli Cherupalli

Theme: Personal Finance Automation

Builds a renewal negotiation calendar: renewal dates, usage check, negotiation windows, and cancel-or-keep decisions.

## How to trigger this skill

**Command style**

- `/subscription-renewal-negotiation-calendar`
- `/subscription-renewal-negotiation-calendar` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Subscription Renewal Negotiation Calendar for this"
- "Builds a renewal negotiation calendar: renewal dates, usage check, negotiation windows, and cancel-or-keep decisions."
- "Run /subscription-renewal-negotiation-calendar on my details"

**Help style** - hear what this skill does without running it:

- `/subscription-renewal-negotiation-calendar help`
- "What does /subscription-renewal-negotiation-calendar do?"
- "Explain the Subscription Renewal Negotiation Calendar skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. subscriptions and renewal dates
2. usage level per subscription
3. alternatives for pricey ones

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List renewals by month with price and auto-renew status.
2. Score usage honestly before each renewal window opens.
3. Set negotiation timing: contact support two weeks before renewal.
4. Decide keep, downgrade, pause, or cancel with a named owner.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SUBSCRIPTION RENEWAL NEGOTIATION CALENDAR RESULT
Renewal calendar: <...>
Usage scores: <...>
Negotiation windows: <...>
Keep or cancel decisions: <...>
```

## Honesty rules

- Negotiate with real alternatives and real intent; bluffing cancellations you fear is weak.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Six subscriptions, design tool $600 yearly renews March, music and storage monthly, one unused.

Output:

```
SUBSCRIPTION RENEWAL NEGOTIATION CALENDAR RESULT
Renewal calendar: Design tool March, others monthly, auto-renew flags shown
Usage scores: Design tool daily, music daily, one service unused 4 months
Negotiation windows: Design tool support contacted mid-February with alternative quote
Keep or cancel decisions: Cancel unused now, downgrade storage, keep music
```
