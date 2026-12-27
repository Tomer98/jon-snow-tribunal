# Framing: the Tribunal

Status: draft, written 2026-12-27 by Claude from the assignment text and the case asset pack, version 1.0. Not yet reviewed by Tomer.

## Problem

A hard moral decision rarely has one right answer, but a single AI model asked about it gives one answer in one voice. The reader cannot see which arguments were weighed, or how a different principle would have changed the result.

The Tribunal puts one such decision on trial. The case is TRB-JS-001: was Jon Snow justified in killing Daenerys Targaryen, in the TV series Game of Thrones? Four advocates argue it and three judges, each reasoning from a different principle, rule on it separately. The reader gets the arguments and three verdicts, and no combined answer.

**Who it is for:** a reader who wants to see how the conclusion depends on the principle, and the course lecturer, who needs to run a full trial from a public address.

## Fixed by the assignment

- Case TRB-JS-001, its charge sheet and its agent profiles, all from the course asset pack.
- Four advocates: Jon Snow and Tyrion Lannister for the defense, Daenerys Targaryen and Grey Worm for the prosecution.
- Three judges: A, Duty and Right (based on Kant); B, Harm and Liberty (Mill); C, Power and Responsibility (Arendt).
- The sequence: each advocate runs separately with the same charge sheet. Then each judge runs separately with the charge sheet, all four arguments and the verdict format.
- What each advocate and judge must output: five numbered parts each, listed in the asset pack.
- Two allowed verdicts: JUSTIFIED or NOT JUSTIFIED.
- The three verdicts are never combined.
- Each run starts from a charge sheet and produces two files: the protocol, and a budget of the run's tokens and cost.
- The project moves from one model for all roles to several distinct models, through OpenRouter.
- The app is publicly hosted and can run a full live trial.

## Definition of done

Each item passes or fails. "Test" means automated and run in CI; "live" means checked by hand on the public address, with the result recorded in `docs/log.md`.

| # | Done when | Checked by |
|---|---|---|
| 1 | A run with a valid charge sheet calls all seven roles: 2 defense, 2 prosecution, 3 judges | Test |
| 2 | A missing or invalid charge sheet stops the run before any model is called | Test |
| 3 | The charge sheet, profiles and output formats used in prompts match the original asset pack file word for word | Test |
| 4 | Every completed run has a protocol file with four arguments and three separate rulings, each with all five parts the asset pack requires | Test |
| 5 | A protocol with a combined verdict, vote count or majority field is rejected | Test, using a deliberately bad protocol |
| 6 | No advocate receives another advocate's argument, and no judge receives another judge's ruling | Test on the exact messages sent |
| 7 | Every run has a budget file with tokens, cost and model for each call, including retries, and its totals equal the sum of the calls | Test |
| 8 | If a role fails after its retries, the run is marked failed and never shown as a complete trial; the budget file still records what was spent | Test |
| 9 | A run stops before its next call once it reaches the spending limit | Test |
| 10 | The final configuration uses at least three distinct models, and each protocol names the model behind each role | Test and live |
| 11 | From a signed-out browser, a visitor can start a trial at the public address, watch it finish and download both files | Live |
| 12 | No API key is in the repo, its history or anything sent to the browser | Secret scan in CI, and live |
| 13 | On a clean clone, the README's steps start the app and pass the tests without an API key | CI |

"At least three" in item 10 is our reading of "several distinct models".

## Out of scope

- Other cases, or visitors writing their own charge sheet or prompts.
- Any combined verdict, score, winner or majority, including in the page's wording.
- User accounts and sign-in.
- A database or permanent archive of visitors' trials.
- Visitors taking part in the trial.
- Training or fine-tuning models.
- Claims that the verdicts are correct, or legal advice.

## Open items

1. File formats. The pack sets what each agent must say, but not the format of the protocol or budget file. The design proposes one.
2. Whether the asset pack may be published in full in a public repo. The app needs its text, so we assume yes; worth one question to the lecturer.
3. The dates of the class schedule. We have the module order only.
