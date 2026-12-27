# Design: the Tribunal

Status: proposal, written 2026-12-27 by Claude. Not yet reviewed by Tomer. The trial sequence follows the case asset pack, version 1.0.

## Overview

One small TypeScript web service on Node 22. It serves the page, runs the trial, and is the only part that talks to OpenRouter.

```
browser ── start trial ──> server ──> trial engine ──> OpenRouter ──> models
   ^                          |             |
   └──── live progress ───────┘             └──> protocol file + budget file
```

| Part | Job |
|---|---|
| Case loader | Reads the charge sheet, profiles and output formats, and checks that they match the asset pack |
| Trial engine | Runs the turns in order and decides what each agent may see |
| Model client | Sends one request to OpenRouter and returns text, tokens and cost. Has a fake version for tests |
| Budget | Records every call and stops the run at the spending limit |
| Protocol writer | Builds the protocol file and rejects anything that breaks the rules |
| Web layer | Starts trials, streams progress to the page, serves the two files |

The engine does not know about the web layer, so the same trial can run from the command line.

## Trial flow

1. Load and check the charge sheet. Stop here if it is invalid.
2. Four arguments, requested separately. Each advocate gets the charge sheet, their own profile and the required advocate output. There are no rebuttals, because the pack has none.
3. Three rulings, requested separately. Each judge gets the charge sheet, all four arguments, their own profile and the verdict format.
4. Check and write both files.

That is 7 model calls. The four advocates can run at the same time, and so can the three judges.

Agents answer in a fixed structure that mirrors the pack's five parts. An answer that breaks it is retried once, then the run fails.

**Files.** `protocol.md` is written for a person to read: the charge sheet, four arguments, three rulings side by side, and the model behind each role. `budget.json` lists every call with role, model, tokens, cost and status, plus totals. The rules are checked on the structured answers before the protocol is written.

## Models

**Stage 1, one model for all roles.** Get the trial correct with one cheap model, so that problems come from our code or prompts and not from differences between models.

**Stage 2, several models.** Proposed assignment, with prices in US dollars per million tokens (input / output):

| Role | Model | Price |
|---|---|---|
| Jon Snow and Daenerys Targaryen | `deepseek/deepseek-v4.1-flash` | 0.05 / 0.24 |
| Tyrion Lannister and Grey Worm | `mistralai/mistral-large-4-0` | 0.70 / 2.10 |
| Judge A, Duty and Right | `anthropic/claude-sonnet-5.6` | 2.00 / 10.00 |
| Judge B, Harm and Liberty | `openai/gpt-6.2-sol` | 2.00 / 10.00 |
| Judge C, Power and Responsibility | `google/gemini-4-hydrogen` | 1.50 / 7.50 |

- **Both sides get the same pair of models,** so neither side wins by having the stronger one.
- **Each judge gets a different model.** The catch: a difference between two verdicts can then come from the model as well as the principle. The stage 1 run, where all judges share a model, is kept in the repo as the comparison.

Ids and prices were read from OpenRouter's own model list on 2026-12-27; check again before the final run. All five are listed as supporting structured answers. The assignment lives in one configuration file, so changing a model needs no code change.

## OpenRouter: use and payment

- One account and one API key cover every model. OpenRouter is prepaid: you buy credits, and each call is deducted.
- Buying credits costs an extra 5.5% on the Standard plan, so $10 of credits costs about $10.55 before any tax.
- Free models allow 50 requests a day, or 1,000 after buying $10 of credits, and 20 a minute. At 7 calls a trial, 50 requests is seven trials, and failed attempts count. That is fine for early experiments and too tight for the public app.
- Each response reports its tokens and actual cost, so the budget file uses OpenRouter's own figures and not our price table.

**Estimated cost of one trial.** Assumes 7 calls, about 27,000 input tokens and 6,300 output tokens in total. These are guesses until the first real run.

| Setup | Estimate |
|---|---|
| Stage 1, `anthropic/claude-haiku-5.5` (0.10 / 0.50) for all | about $0.01 |
| Stage 2, the table above | about $0.07 |
| Every role on a 2.00 / 10.00 model | about $0.12 |

Models that reason before answering bill that as output, which could double these. $10 of credits should still cover development and the final demonstrations.

**Limits, because the public page spends real money:**

1. A spending cap on the API key, set at OpenRouter. This holds even if our code is wrong.
2. A cost limit for each run, checked before every call, plus a maximum answer length.
3. One trial at a time, and a daily maximum for the whole site.
4. Visitors cannot supply prompts, so the page cannot be used as a free chatbot.

When a limit is reached, the page says so and still offers a saved real run to read, clearly labelled as saved.

## Hosting

**Proposal: Render, free plan,** deployed from the GitHub repo.

- A trial may take minutes, and a normal long-running server handles that simply.
- The free service sleeps after 15 minutes without traffic, and the next visit takes about a minute to wake it. The README and submission should say so. A paid instance does not sleep, and could be used around grading.
- Its disk is wiped on sleep, restart and redeploy. Visitors download their two files when the trial ends, and we commit chosen real runs to `runs/`. This is why no database is needed.
- A restart during a trial loses that trial. The page reports it as failed.

**Alternative: Vercel.** It runs code as functions with a time limit, and a multi-minute trial may need splitting into steps. We have not checked its current limits; look at them only if Render does not work out.

## Verification

All of these run in CI on every push, without an API key. Each has a deliberately broken example that it must reject.

| Check | Failure it catches |
|---|---|
| Asset comparison with the original pack | An agent "improving" the charge sheet or a profile |
| Protocol rules | A combined verdict; a missing or duplicate ruling; a verdict other than the two allowed; any of the five required parts missing; not exactly three argument points; fewer than two reasons; a closing over 120 words |
| Message inspection | A judge seeing another judge's ruling or profile, or an advocate seeing another argument |
| Budget sums | Unrecorded retries, or totals that do not add up |
| Failure tests: timeout, empty answer, malformed answer, error from OpenRouter | A broken run shown as complete |
| Spending limit | A run that keeps calling models after the limit |
| Secret scan | A committed key |
| Types, lint and unit tests | Ordinary coding errors |

A rule-based check cannot catch every combined verdict written in free text by a judge. So the protocol structure has no field for one, judges never see each other's rulings, and committed runs are read by a person.

One live trial against the public address is run by hand before submission and logged. It is not in CI because it costs money and its answers vary.

## Proposed order of work

Follows the course's module order (numbers in brackets). Dates are not known yet.

1. Commit the framing, context file, design, asset pack and first log entry (06, 07).
2. Sketch the page: start, live progress, three separate rulings, downloads (08).
3. Set the budget format and limits (09), then write the detailed specification (10).
4. Revise the context file for coding agents (11), and set recovery and permission rules (12).
5. Build the checks, engine and file writers with the fake client, and CI (13).
6. First real run with one model, then the web page and public hosting (14).
7. Several models, compared with the one-model run (14, 15).
8. Review and Merge-Readiness Pack (16), then security audit (17).
9. Audit against the definition of done, final live trial, submission.

The page should be public well before step 9, so that hosting problems appear early.

## Decisions for Tomer

1. TypeScript on Node, or another language you would rather explain and defend?
2. Render's free plan, accepting the one-minute wake-up?
3. The model assignment and a $10 starting credit?

## Sources

[OpenRouter pricing](https://openrouter.ai/pricing), [OpenRouter usage accounting](https://openrouter.ai/docs/cookbook/administration/usage-accounting.md), [OpenRouter limits](https://openrouter.ai/docs/limits), [OpenRouter model list](https://openrouter.ai/api/v1/models), [Render free plan](https://render.com/free), [Render sleep behaviour](https://render.com/articles/do-render-apps-sleep-or-have-cold-starts)
