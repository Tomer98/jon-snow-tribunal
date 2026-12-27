# The Tribunal: context for agents

University course project. Seven AI agents try case TRB-JS-001: was Jon Snow justified in killing Daenerys Targaryen (TV series)? Due Monday 18 January 2027, 23:59 Israel time.

Current state (2026-12-27): framing and design drafted, no code yet. The case asset pack (version 1.0) has been received but is not in the repo until Tomer confirms it may be published.

## Read first

- `docs/framing.md`: problem, definition of done, out of scope.
- `docs/design.md`: architecture, models, hosting, costs.
- `docs/log.md`: what was done and decided, by date.

## Rules that must not break

1. Never combine the three verdicts: no majority, tally, average, winner or summary ruling, in code, files or page text.
2. The case, charge sheet, panel and protocol come from the course asset pack. Use their exact words. Never invent, paraphrase or "improve" them. If something is missing, stop and ask Tomer.
3. Every agent runs separately. Advocates get the charge sheet and their own profile. Judges get the charge sheet, all four arguments, the verdict format and their own profile. No judge ever sees another judge's ruling.
4. Every run writes two files, the protocol and the budget. Failed calls and retries count in the budget.
5. A run with a missing role is a failed run. Never fill the gap with made-up text.
6. The OpenRouter key exists only as the server's `OPENROUTER_API_KEY` environment variable. Never commit it, log it or send it to the browser.
7. Tests never call a paid model. They use the fake model client.

## How we work

- Commit before every agent run, so that each run's changes can be seen on their own.
- One change per commit. The message says what changed and is true. "Update files" is not acceptable.
- Never backdate, squash or rewrite history, and never write a log entry for work that did not happen that day.
- Add to `docs/log.md` in the same session as the work: date, what was asked of the agent, what it did, what was accepted or rejected and why.
- When a decision changes, update the design and this file in the same commit as the code.
- A new check must first be shown failing on a bad example. Keep that example as a test.
- Never weaken or skip a failing check to get a green run.
- Follow the order of the class schedule. Do not build ahead of it.

## Commands

None yet. Add the install, test, check and start commands here with the first code commit.
