# Media Flow Skill

By rckwstudio.

[繁體中文](README.zh.md)

Scattered posting, one calm week: your agent prepares, you approve, and every result is judged against your own past posts — never against a stranger's screenshot.

Media Flow Skill is a free agent skill for creators, shops, coaches and small brands with real accounts and too few hours. Free covers the weekly rhythm end to end for seven platforms, with complete sample playbooks for Threads, YouTube, TikTok, Instagram, X, Facebook and Xiaohongshu. It prepares and checks; it never publishes for you.

## What it does

- One account context, filled in once: positioning, audience, pillars, taboos, official support route, and the named approver. Blank fields are asked about, never guessed.
- Routing: context and the approval gate are always loaded; each task then adds only the section it needs — planning, writing, comments, a platform playbook, or review.
- Hook and payoff checks: the opening promise must be the promise the body actually delivers.
- A condensed comment writer: triage for praise, questions, fair criticism, your own errors, provocation and spam, plus three self-tests that reject template-sounding drafts.
- Seven complete playbook samples — Threads, YouTube, TikTok, Instagram, X, Facebook, Xiaohongshu — each with primary signals, creation, sharing, replies, limits, measurement, reject rules, a worked example, a decision tree, thresholds, templates and counter-examples.
- A weekly review loop judged against your own median at the same post age, on each platform's own clock.
- A human approval hard gate: publishing, paid spend, crisis replies, corrections and pinning always wait for explicit owner approval for that item on that occasion. Silence is not approval.

## Sample ceiling, stated plainly

Six sample playbooks are complete at the Pro core-tier depth; Facebook is included with its algorithm unverified and no official page obtained, stated plainly. They are a ceiling sample, not a promise of equal depth everywhere: Pro grades its 26 playbooks into core-supported, supporting, and optional-or-caution tiers, and says so in the package.

## Evidence without the link list

Main claims carry a grade — official, official-but-unmeasured, human method, unverified, basis-limited, or starting hypothesis — with a verification date, so you know what to trust and what to test on your own account. Free states the grades in one page and contains no external source links and no source-title list, because no permission was obtained to republish them. Thresholds marked as starting hypotheses are first test targets, not benchmarks, and nothing here guarantees reach, completion, orders or sales.

## How to use it

1. Fill in the account context from section 2 of `SKILL.md` with your agent, and save it as your own separate note, for example `media-flow-context.md` — never edit your account rules into `SKILL.md` itself. Answer who it serves, what must never be said, which one to three platforms you actually run, and who approves.
2. Ask for the week: for example, "Use media-flow-skill to propose this week's Threads posts and sort the replies I owe."
3. Approve, edit or discard each draft individually. Drafts may be presented together; approval is never batched. Before each publish, approve that publish on that occasion as a separate gate — approving a draft never approves publishing it.
4. On Friday, read the early signals with your agent, and judge formats at their verdict checkpoint — 7 days for Threads, TikTok, Instagram, X and Facebook, 30 to 90 days for YouTube and Xiaohongshu.

The human who owns the account makes every publish decision. Never ship an unapproved direction.

## Free vs Pro

| Area | Free (this repo) | Pro (media-flow-pro) |
|---|---|---|
| Account context and routing | Included | Included, fuller template |
| Hook and payoff | Included | Included in core modules |
| Comment writer | Condensed: triage, three tests, DM and injection safety | Full: example bank, platform reply matrix, voice calibration, sixteen-item QA |
| Platform playbooks | 7 complete samples: Threads, YouTube, TikTok, Instagram, X, Facebook, Xiaohongshu | Remaining 19 playbooks (26 total in three support tiers, not 26 equal depths) |
| Review loop | Condensed weekly loop, own-median comparison | Measurement state machine, judged sets, retry limits, review records, reuse ledger |
| Video clipping and repurposing | Not included | Included workflows |
| Monetisation and crisis modules | Approval gate and safety lines only | Full modules with authority tiers |
| Shadow mode | Every draft waits for individual approval | Graduation counted per draft kind changes only presentation cadence and batch size; item-by-item approval never loosens |

Pro is offered through its sales page when it is listed; price, refund terms and any update commitments are stated there, and this repo does not promise them in advance. Neither Free nor Pro guarantees reach, completion, orders or sales.

## Install

```bash
npx skills add rckwstudio/media-flow-skill
```

Or copy `SKILL.md` into your agent's skills folder, for example `~/.claude/skills/media-flow-skill/SKILL.md`, and restart the agent. Other agents use their own skills folder; put the file where your agent loads skills from.

## Safe by design

The skill file itself is pure text: no scripts, no downloads, no network calls and no credentials inside it. The `npx skills add` install route is different — that tool itself downloads and runs code to fetch the file. If you want no install-time execution at all, read `SKILL.md` line by line first, then copy it into your skills folder manually. Read every line before you trust it — that is the point.

By rckwstudio.

## Copyright

Copyright (c) 2026 rckwstudio. All rights reserved. Free to use as-is; no resale, redistribution or derivative distribution without permission. See [COPYRIGHT](COPYRIGHT).
