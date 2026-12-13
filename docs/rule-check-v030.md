# Rule check for v0.3.0

Written 13 December 2026, before any review in this check. Committed before the first review, so the bar below cannot move after the results are seen.

## Why

The four shipped rules almost never fire on ordinary pull requests: 1 finding in 100 in the [new-project check](new-project-check.md#result). Five rules in development target code that is touched far more often, by a research review of documentation, empirical studies and how often such code changes in real apps (each rule file lists its sources): SW-MAIN-THREAD, SW-TASK-LIFETIME, SW-SWIFTUI-OWNERSHIP, ERR-SWALLOWED and RN-SECRET-STORAGE. This check decides which of them ship in v0.3.0.

## What was done first

- **Rule texts:** unchanged. They already include the research report's corrections.
- **Development run** ([dev-v030-B1-1](../results/dev/dev-v030-B1-1.md)): all nine rules, 224 development cases, one review each. No false positives on look-alikes or clean diffs; 100% recall except SW-TASK-LIFETIME, 7 of 8. These are development numbers: the rules were tuned on these cases.

## The pull requests

- **Projects:** group 2 of the new-project check, chosen by that check's frozen procedure ([sections 2 and 3](new-project-check.md#2-choosing-the-projects)): 3 Swift and 2 React Native open-source apps with 100 to 499 stars, sorted by a hash of their name, none reviewed by this project before. Group 2 was never run, because that check closed after group 1.
- **Pull requests:** 20 per project, merged from 1 July to 30 November 2026, in the same hash order. 100 in total.
- The list and its hash are published in this page's change before the first review.

**The list** ([eval/rulecheck/list-v030.json](../eval/rulecheck/list-v030.json), hash `586f194c3d611ac3d89f46ad2eac3ff5159a47b46856fd70a3b5dbf1e1159a94`):

| Project | Kind | Stars | Licence |
|---|---|---|---|
| [mylxsw/typeflux](https://github.com/mylxsw/typeflux) | Swift (macOS app) | 424 | AGPL-3.0 |
| [duckduckgo/apple-browsers](https://github.com/duckduckgo/apple-browsers) | Swift (iOS and macOS browsers) | 286 | Apache-2.0 |
| [ralph/Spotifly](https://github.com/ralph/Spotifly) | Swift (Spotify client) | 192 | MIT |
| [blinkbitcoin/blink-mobile](https://github.com/blinkbitcoin/blink-mobile) | React Native (wallet) | 199 | MIT |
| [firetower-cloud/firetower](https://github.com/firetower-cloud/firetower) | React Native (Expo app in `mobile/`) | 175 | AGPL-3.0 |

**Removed before any review:** jjjkkkjjj/Matft, a NumPy-like array library and not an app. Claude made this call, as the owner did for group 1; it is recorded in [eval/rulecheck/decisions.json](../eval/rulecheck/decisions.json) with group 1's decisions. The next Swift project in hash order, ralph/Spotifly, took its place. The list was generated with the new-project check's code at its last commit (`039eb60`), because that check's own guard refuses to run on later code.

These five projects are added to the bug-fix test's exclusions, like group 1's.

## Running it

- Configuration B1, the Action's default, with all nine rules, model `claude-sonnet-5-5`, effort medium, Claude Code CLI 2.1.341, the code of v0.2.1. One review per pull request.
- **Spend limit:** 30 USD at API prices. The run stops there.
- A usage limit pauses the run; failed reviews are retried and listed, and do not count as clean.

## Labelling

Claude labels every distinct finding as true, plausible or false, reading the code, by the owner's decision of 7 December 2026 ([dated change](new-project-check-labelling-change.md)). **The labels are Claude's, not a person's, and every published number says so.** A distinct finding is the same rule, project, file and quoted code, ignoring spacing.

## The bar

For each of the five rules in development, decided per rule:

- **Ships in v0.3.0** (opt-in, like the other rules) if it has **at least 2 distinct findings labelled true, and at least half of its distinct findings are labelled true**. Plausible counts as not true.
- Otherwise it stays in development, and the reason is published.

The four shipped rules are reported but not gated by this check.

Results are published whatever they are.
