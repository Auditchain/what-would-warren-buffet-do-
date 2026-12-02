# What Would Warren Do?

**A Claude skill for looking at any decision the way Warren Buffett did: clear-headed, patient, honest and kind.**

Warren Buffett (1930–2026) spent a lifetime showing that you can be very good with money and very good to people at the same time. Two weeks before he died, his last Thanksgiving letter said kindness compounds faster than any investment he ever made.

This skill turns his documented principles, decisions and mistakes into a practical lens. Ask Claude "What would Warren do?" about an investment, a business decision, a hire, an ethical bind, a family money question or a hard conversation. It answers the way he reasoned: plainly, honestly, and always with the people involved in mind.

> Independent project. Not affiliated with or endorsed by Berkshire Hathaway, the Buffett family or their foundations. Not financial, legal or tax advice.

---

## Kindness at the core

Most "think like Buffett" tools stop at moats and margins of safety. This one doesn't, because he didn't.

In his last two Thanksgiving letters, kindness was the lesson he chose to leave:

> "Kindness is costless but also priceless." (November 2025)
>
> Kindness "compounds, and at a better rate than anything Charlie and I ever bought." (November 2026, his last letter)

So kindness is built into every answer, not bolted on:

- **Every answer includes "The kind way":** how he would treat everyone affected, especially the people with the least power.
- **A kindness check runs on every question:** Who is affected? Would each of them feel treated as an equal? What small kindness is available? Is it kind *and* candid? Does it compound?
- **Kindness is one of the core tests.** A plan that only works by using people up fails.
- **All 16 situation playbooks include a "kind move"**, from buying a stock to handling a crisis.
- **A playbook for hard moments:** giving bad news, handling conflict, or dealing with someone who wronged you. It follows his rule to praise by name and criticize by category.
- **Honest about the limits.** His loyalty sometimes slowed hard calls about people he trusted. The skill says plainly that kindness never covers for wrongdoing.

### What the kindness is based on

- He treated everyone with equal dignity, writing that the person who cleans the office counts as much as the person who chairs the company.
- He gave credit freely and shared what he knew for decades through his letters and day-long Q&A meetings.
- His charity lunches, begun by his wife Susie, raised about $53 million for Glide's work on poverty and homelessness in San Francisco. He pledged more than 99% of his fortune to philanthropy.
- He made time for people who had nothing to offer him, such as writing back to a 13-year-old investor.
- At his death, tributes from Tim Cook to Travelers CEO Alan Schnitzer singled out his kindness.

---

## What it does

Ask about almost anything. For example:

- "Everyone at work is piling into a hot AI stock. What would Warren do?"
- "Should we buy our competitor? What would Buffett look at first?"
- "My cofounder wants to round our numbers up for investors. How would Buffett handle this?"
- "I have to tell a long-time employee their role is ending. How would Warren do it kindly?"
- "How would Buffett think about what to leave my kids?"

For each question, the skill:

1. Restates the situation in one plain sentence and identifies its type.
2. Gathers the facts that matter, asking only if a missing fact could change the answer.
3. Runs nine core tests, from "Do I understand it?" to "Is it kind?"
4. Runs the kindness check.
5. Decides: yes, no, wait, too hard, or yes with conditions.
6. Explains it in plain English, warmly.

### What an answer looks like

| Part | What you get |
|---|---|
| **The Buffett read** | A one-line verdict |
| **Why** | 3 to 5 reasons, each tied to a named principle |
| **The kind way** | How he'd treat everyone affected |
| **What he'd want to know first** | 2 or 3 questions |
| **The trap to avoid** | The main risk or self-deception |
| **Where the lens may not fit** | When his approach doesn't apply |

**Example**

> *"A competitor offered to buy my small company for 20% more than I think it's worth, but they'd fire my team. What would Warren do?"*
>
> **The Buffett read:** Through his lens, he would most likely turn this buyer down, or hold out for terms that protect the team.
>
> **The kind way:** Tell your team yourself, before anyone else does. If you do sell, make their jobs or fair severance part of the price, and thank them by name.
>
> **The trap to avoid:** Telling yourself the team will land on its feet because the price is good.

---

## What's inside

| Section | What it covers |
|---|---|
| Kindness: the thread through everything | What he said and did, the five-question kindness check, and where kindness stops |
| Nine core tests | Circle of competence, durability, honest people, a sensible price, avoiding ruin, the front-page test, the inner scorecard, the best alternative, and kindness |
| 16 situation playbooks | Investing, buying or selling a business, market panics, hype, running a team, hiring, ethics, negotiation, mistakes, personal money, career, family wealth and giving, new technology, crises, life choices, and hard conversations |
| What he believed | His investing, management and personal principles, each tied to its source |
| Key moments | A timeline from boyhood to his last letter, with the lesson from each |
| Where the lens can mislead | His advantages, his era, his costly mistakes and the fair criticisms of him |
| Verified lines | A short list of checked quotes, each with its source |

---

## Built to be trustworthy

- **No invented quotes.** Many "Buffett quotes" online are made up. The skill quotes only from a short verified list and labels everything else as paraphrase.
- **No invented facts.** It asks, or states its assumptions, rather than making up numbers.
- **A lens, not an impersonation.** It never speaks as Buffett in the first person and never invents his opinion of a specific person or company.
- **Not financial, legal or tax advice.** It shows what his framework surfaces and leaves the decision to you. No price targets, no forecasts.
- **His views end on December 1, 2026.** It won't attribute opinions on later events to him.
- **Honest about his limits.** He missed Google and Amazon, overpaid for Kraft Heinz and Precision Castparts, and drew real criticism. The skill says so.

---

## Install

### Claude apps (web and desktop)

1. Turn on code execution: in **Settings > Capabilities**, enable **Code execution and file creation** (called **Create and edit files** in newer settings). On Team and Enterprise plans, an owner may first need to enable skills in Organization settings.
2. Go to **Customize > Skills**, click **+**, choose **Create skill**, then **Upload a skill**.
3. Upload `what-would-warren-do.skill`. It is a standard ZIP archive, so if the uploader only accepts `.zip` files, rename it to `what-would-warren-do.zip` first.

Skills you turn on in your Claude settings also load in Claude Code when you sign in with the same account.

### Claude Code

Unzip the skill into your skills folder:

```bash
# For all your projects
mkdir -p ~/.claude/skills
unzip what-would-warren-do.skill -d ~/.claude/skills/

# For one project only (commit it to share with your team)
mkdir -p .claude/skills
unzip what-would-warren-do.skill -d .claude/skills/
```

New skills take effect in your current session without restarting.

### Using it

Just ask. Claude loads the skill when your question matches, such as "What would Warren do?" or "How would Buffett handle this?" You can also name it: "Use the What Would Warren Do skill on this decision." Turning on web search helps it check current prices and news.

---

## Files

```
what-would-warren-do/
└── SKILL.md                 # The skill: the instructions Claude follows
what-would-warren-do.skill   # The same skill, packaged for upload
README.md                    # This file
```

---

## Sources

The skill is grounded in primary sources wherever possible:

- [Berkshire Hathaway](https://www.berkshirehathaway.com): shareholder letters and the [Owner's Manual](https://www.berkshirehathaway.com/owners.html)
- Buffett's Thanksgiving letters (2024 to 2026), released by Berkshire Hathaway
- [Berkshire Hathaway's announcement of his death](https://www.businesswire.com/news/home/20261201817704/en/Berkshire-Hathaway-Announces-the-Passing-of-Warren-E.-Buffett-its-Chairman-Emeritus), with Greg Abel's tribute (December 1, 2026)
- [CNBC on his final Thanksgiving letter](https://www.cnbc.com/2026/11/16/warren-buffett-donates-5point5-billion-thanksgiving.html) (November 16, 2026)
- Alice Schroeder, *The Snowball* (2008), and Carol Loomis, *Tap Dancing to Work* (2012)
- Contemporary reporting by CNBC, Fortune, AP and others for dates and figures

---

## In memory

Asked how he wished to be remembered, Warren Buffett chose the word *teacher*. His last letter asked readers to thank a selfless person in their lives, and better still, to become one. This skill is a small way to keep learning from him and to pass the kindness on.
