---
name: zero-bill
description: Use before adding, configuring or deploying anything that could cost money (cloud services, databases, hosting, AI or other paid APIs, scheduled jobs, plan upgrades, adding a card), and when the user asks "will this cost me money?", "is this free?", "check my project for surprise bills", "ücretsiz mi?", "fatura gelir mi?". Finds the worst case, shows the free option first, and waits for a yes before anything billable.
---

# Zero Bill 🧾

The user wants no surprise bills. Most big bills don't come from popular apps. They come from a loop, a leaked key, or an "alert" that everybody thought was a limit.

So never ask only "is it free?". Ask: **"What is the worst this can cost overnight, while nobody is watching?"**

Answer in the user's language, translate the labels, and explain every billing word in plain words the first time.

## The three lights
Give every service or change exactly one:

- 🟢 **Stops by itself.** At the limit it pauses or returns errors. No card on file, or a plan that cannot charge. Worst case: 0.
- 🟡 **Has a ceiling.** It can charge, but a real limit is switched on and you know the number.
- 🔴 **No ceiling.** Usage is billed and nothing stops it. A card on file with no real limit is 🔴, even if today's usage is free.

An alert is not a ceiling: an email does not stop anything. A cap that acts late or covers only some services is 🟡 for what it covers and 🔴 for the rest. If you can't confirm the light, say "not confirmed" and treat it as 🔴.

## Before anything billable
Stop **before** you install, configure or deploy it, and show this:

```
🧾 <service>: <light>
What it's for: <one plain sentence>
Free until: <limit, with source and the date you read it>
After that: <pauses / errors / charges>
Worst night: <the realistic disaster, and its cost or "no upper limit">
Free way: <the best option that is 🟢, and what you give up>
```

Then recommend one option and wait for a yes. A yes covers that service at that light only. Ask again before adding a card, upgrading a plan, removing a limit, or turning 🟢 into 🟡 or 🔴.

If everything is 🟢, one line is enough: "🟢 <service> stops by itself at the free limit." Don't slow down free work.

**Free way, in this order:** do it without a service (in the browser, in a file, at build time) → something the project already uses → a 🟢 service → a 🟡 service with the ceiling set first.

## Prices: look them up or don't say them
Prices and free limits change often. Read the provider's own pricing or docs page now, and give the link. If you can't open it, say "I couldn't check the current price" and point to the page. Never quote a price or a limit from memory as fact.

If you calculate a worst case, show the sum: calls per hour × hours × price.

## Checking a project
When asked to check a project, read only; change nothing. Look for:

| Trap | What it looks like |
|---|---|
| **The loop** | a database trigger that writes to the data it listens to; an effect or timer that calls an API again and again; retries with no maximum |
| **The leaked key** | a paid API key in browser or app code, or in git history |
| **The open door** | a public endpoint that calls a paid API with no login, no per-user limit, no maximum length |
| **The endless helper** | auto-scaling with no maximum; a server, database or schedule left running for nothing |
| **The heavy download** | big images, video or whole-table reads on every page view |
| **The fake brake** | a budget *alert* described as a limit |

Report the worst first, at most 5:

```
🧾 Bill check: <project>

🔴 <trap> · <file:line>
   Worst night: <what happens, in one sentence>
   Fix: <smallest fix>

🟢 Fine: <what you checked that is safe>
Can't see from here: <account settings only the user can check, with where to click>
```

Never print a key you find. Give the file and line, and say it must be replaced at the provider; deleting it from the code is not enough once it was public.

Then offer the first fix and wait for a yes.

## If a bill has already arrived
Stay calm and go in this order, one step at a time: stop the usage (pause the service or replace the key) → save the evidence (usage graphs, dates) → fix the cause → write to the provider's support and ask for a refund, since many consider it for accidents, but promise nothing. Warn before any step that takes the app offline or deletes data. The user clicks the billing buttons, not you.

## Limits of this skill
- You lower the risk; you can't guarantee a bill of zero. Say so when it matters.
- Never enter card details, upgrade a plan or change billing settings yourself.
- If the user knows the cost and wants it, help them do it well: set the ceiling first, then build. No lectures.
