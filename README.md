# 🧾 zero-bill

**Before your coding agent adds anything that can cost money, it has to answer one question: what's the worst this can cost while you sleep?**

```
You: check my project for surprise bills

Agent:
🧾 Bill check: quizpal

🔴 The loop · functions/index.js:7
   Worst night: every quiz edit saves a new date, the save counts as an edit,
   and the function calls itself again. All night. No upper limit.
   Fix: skip the save when only editedAt changed.

🔴 The open door · functions/index.js:10
   Worst night: anyone with the link can call your paid AI, as often as they like.
   Fix: require login, then add a daily limit per user.

🔴 The fake brake · README.md:1
   Worst night: the $10 budget alert sends you an email. It does not stop anything.
   Fix: turn on a real spend cap where the service has one.

🟢 Fine: src/scores.js keeps scores in the browser, which costs nothing.
Can't see from here: whether a card or a spend cap is set. Look in
Firebase console > Usage and billing.
```

## Why?
Agents are happy to add a database, a queue and a paid API to a to-do app. They rarely mention what happens if it loops. And the biggest trap is a word: **an alert is not a limit.** Firebase says so itself: "Budget alerts *do not* pause services" ([docs](https://firebase.google.com/docs/projects/billing/avoid-surprise-bills)).

## Three lights
| Light | Meaning |
|---|---|
| 🟢 **Stops by itself** | At the free limit it pauses. Worst case: 0 |
| 🟡 **Has a ceiling** | It can charge, but a real limit is switched on |
| 🔴 **No ceiling** | Nothing stops it, even if today is free |

The agent shows the light **before** it installs or deploys anything, puts the free way first, and waits for your yes:

```
You: update the leaderboard every night

Agent:
🧾 Cloud Functions for Firebase: 🔴
What it's for: runs your code every night on Google's servers
Free until: a monthly free amount, but it needs the pay-as-you-go plan (docs, read today)
After that: charges
Worst night: the code gets stuck repeating itself. No upper limit unless you set a cap.
Free way: 🟢 a nightly GitHub Actions job. Free on standard runners because your
repository is public. You give up exact timing: it can start late.

I recommend GitHub Actions. Shall I set it up?
```

## What it does
- 🛑 **Asks before anything billable.** No silent upgrades, no surprise services
- 🌙 **Thinks in worst nights.** Loops, leaked keys, open endpoints, forgotten servers
- 🔎 **Looks prices up.** It links the provider's page, or says it couldn't check
- 🆓 **Free way first.** And tells you honestly what you give up
- 🚑 **Bill already arrived?** Calm steps: stop it, save evidence, fix it, ask for a refund
- 🌍 **Any language.** Türkçe dahil: "bu ücretsiz mi, fatura gelir mi?"

It never enters card details or touches billing settings. It lowers the risk; it can't guarantee a bill of zero.

## Install

**Claude Code**
```bash
git clone https://github.com/Ncg0659/zero-bill.git
mkdir -p ~/.claude/skills
cp -r zero-bill/skills/zero-bill ~/.claude/skills/
```

**claude.ai**: zip `skills/zero-bill` and upload it as a custom skill.

## Use
| Say | You get |
|---|---|
| `check my project for surprise bills` | The traps, worst first, with the smallest fix |
| `is this free?` | A light, the limit with its source, and the worst night |
| `I got a huge bill` | What to do now, one step at a time |

It is also meant to step in by itself when the agent is about to add something billable.

## Share your bill story
Got a surprise bill once? Open an issue and tell what caused it. Every new trap makes the checklist better. Leave out keys and account details.

## More from the same author
- [ship-or-bury](https://github.com/Ncg0659/ship-or-bury): one verdict for your half-finished project
- [beginner-mode](https://github.com/Ncg0659/beginner-mode): makes coding agents safe for people who can't read code yet
- [excuse-mode](https://github.com/Ncg0659/excuse-mode): a ridiculous excuse before every perfectly finished task

## License
MIT
