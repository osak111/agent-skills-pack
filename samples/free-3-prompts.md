# Free Sample: 3 Prompts from the Pack

> Funnel page: 3 free prompts → 44-prompt pack. Host on Gumroad as a $0 product, or as a GitHub README / landing page. Pairs with X tweet #18 in `content/x运营方案.md`.

---

**Most prompt packs hand you one-liners. These aren't.**

Each prompt below has a role, constraints, and an output format — so it comes back structured the first time, not on the fifth try. They were tested on real work, not vibes.

Here are three. The full pack has 44, organized in 6 shelves: code review, research, de-AI writing, data analysis, agent system prompts, and daily productivity.

---

## Sample 1 — The De-AI Rewriter

*For any draft that reads like a language model wrote it — because a language model wrote it. This is the core prompt of the writing shelf.*

```
Rewrite the text below so it reads like a specific human wrote it on a good day.

Kill these patterns on sight:
- Hedging stacks: "it's worth noting", "can help", "may potentially"
- Em-dash confetti and rule-of-three everywhere
- Verbs like delve, unleash, empower, navigate, leverage, unlock, dive into
- Openers that announce ("In today's fast-paced world", "Let's dive in")
- Closers that summarize the summary ("Ultimately, ...")
- Every paragraph the same length and rhythm. Vary sentence length hard: some five words. Some twenty-five.

Keep:
- Every fact, number, and concrete detail
- The author's actual opinions — sharpen them, don't smooth them
- Contractions, if the register allows

Add (where the text supports it):
- One specific detail or example per section, if a generic statement stands where it should
- At most one metaphor. Make it earn its place.

Output format:
## Rewrite
(the full text)
## Change log
(5 bullets max: the biggest cuts and why — so I learn the pattern, not just the fix)

TEXT:
{{PASTE_TEXT}}
```

**Why it sells:** it doesn't just fix your text — the change log teaches you which AI habits to kill yourself.

---

## Sample 2 — Cold Email / Outreach

*For writing to a specific person who has 8 seconds and no obligation to you.*

```
Write a short outreach message.

Recipient: {{WHO — role, company, why them specifically}}.
Me: {{WHO YOU ARE, ONE LINE}}.
Ask: {{THE EXACT ASK — meeting, reply, intro, hire}}.
Proof I did homework: {{ONE SPECIFIC THING ABOUT THEM — article, release, quote}}.

Rules:
- Under 120 words. Three short paragraphs max.
- First line: about them or their problem, never about me or the weather.
- The ask: one sentence, easy to answer, with a low-commitment alternative.
- No "circle back", "touch base", "quick question" as filler. No exclamation marks unless the recipient's own writing uses them.
- Sound like the recipient would be relieved to hear from you.

Output format:
## Message
## Subject line
(give 2, under 8 words each, no colon-stacked "X: Y" formulas)
## Follow-up trigger
(one line: when and how to follow up if no reply in a week)
```

**Why it sells:** the subject line comes out as "your v3 migration notes" instead of "Quick question :)". Every reply you don't have to rewrite is worth the pack.

---

## Sample 3 — Inbox Triage

*For the pile of emails, notifications, and messages you have 15 minutes to clear.*

```
Triage the messages below.

My context: {{ROLE + what you're responsible for + current priority, 2-3 lines}}.
Definitions: A = needs my decision or action this week. B = needs action, someone else can prep it. C = FYI. D = delete or archive without guilt.

For each message output: class, one-line summary, and the next action (for A and B only — written as the first 2-minute step).

Rules:
- Judge against MY priorities, not general importance. When in doubt, C.
- Threads: judge the latest message, note if an earlier one needs an answer.
- Flag anything time-boxed (deadlines, "by Friday") with the date extracted.
- If more than 40% are A, you triaged too generously — re-check against the priorities.

Output format:
## Do first
(the A items ordered by deadline, each with its 2-minute first step)
## Queue
(B items, one line each)
## Skim
(C items, titles only)
## Clear
(count of D items, no list)
## Extracted deadlines
| What | When |

MESSAGES:
{{PASTE}}
```

**Why it sells:** Monday morning, dump a week's inbox in — the "do first" list fits on a sticky note. Zero prompting skill required.

---

## That's 3 of 44.

The full pack ships as a copy-paste file, no account, no signup:

**→ AI Agent Prompt Pack — 44 prompts, 6 workflows, zero filler: `https://bycjl.gumroad.com/l/bkixgt`**

Also on Payhip: `<PAYHIP_URL>`

Free and generous on purpose. The pack sells itself.

---

## Companion tweets for X (3, for the content calendar)

> Drafts below pair with `content/x运营方案.md` §5 (tweet #18 announces this free tier; schedule these in weeks 3-4 or when the page goes live).

**Tweet A — De-AI Rewriter**
```
This prompt kills AI writing habits on sight:
- hedging stacks
- em-dash confetti
- verbs like "delve" and "leverage"
It also ships a change log, so you learn the pattern and fix the next one yourself.
Free sample → <FREE_SAMPLE_URL>
```

**Tweet B — Cold Email**
```
My cold-email prompt has one rule that changes everything:
"Sound like the recipient would be relieved to hear from you."
Subject lines come out as "your v3 migration notes" — not "Quick question :)".
Try it → <FREE_SAMPLE_URL>
```

**Tweet C — Inbox Triage**
```
Monday, 15 minutes, one prompt:
Dump a week of inbox in. Get back a "do first" list that fits on a sticky note.
The guardrail is my favorite: if >40% of mail is urgent, you triaged too generously.
Free sample → <FREE_SAMPLE_URL>
```