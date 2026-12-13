# GAMR indexation audit and engineering handoff

A research synthesis and the work list built from it, for [GAMR](https://www.gamrapp.com), a game discovery app. Google had stopped indexing most of the site. These two documents diagnosed why and split the fixes into tasks that engineers and coding agents could pick up in parallel.

| Read | What it is |
|---|---|
| [The visual summary](https://castershell.github.io/gamr-indexation-handoff/) | **The two-minute version.** The findings, how a task works, the 13 tasks by wave, and the five days of pull requests, on one page. |
| [docs/indexation-tasks.md](docs/indexation-tasks.md) | **The handoff.** 13 fix tasks plus one export task for the owner. Start here. |
| [docs/indexation-audit-2026-11-05.md](docs/indexation-audit-2026-11-05.md) | **The research.** The audit the tasks cite: verdict, evidence per page template, ranked plan, and what could not be checked. |

## What made it useful to engineering

- **Every claim says how it is known.** Findings are tagged `[Measured]`, `[Official]`, `[Court]`, `[Leak]`, `[Expert]` or `[Inference]`, so nobody builds on a guess by accident.
- **Every task starts by testing its claim.** A task ends in a verdict of *holds*, *partly holds* or *doesn't hold*, with evidence, before any code changes. A claim that doesn't hold gets a two-line docs change and no code.
- **Tasks are ordered by file ownership.** Each task names the files it owns, and the order table groups tasks that touch different files into the same wave. The first wave was five tasks in parallel.
- **Limits are written once, for every task.** Read-only database access, one change to the indexable set per release, never merge or deploy.
- **Each task says what it is unsure of.** The "Unsure" line tells the reviewer where the reasoning is weakest.

## What happened

- The audit and task list landed on 2026-11-05. Eleven pull requests followed between 2026-11-05 and 2026-11-09.
- Several fixes came out smaller than first planned because the claim only partly held. Task T2 is the clearest case: the audit said two text blocks duplicated the page's main description, and measuring showed only one did.
- The Search Console export the audit lacked arrived on 2026-11-07. It changed the picture and added task T13.
- Whether Google's indexing recovered is not recorded here. The audit expects a site-level reassessment to take months.

## Reading notes

- This is a snapshot from 2026-11-09. Statuses such as "in review" and "blocked" are as they stood that day.
- The product's code is in a private repo, so file paths and pull request numbers (`#161`, `#171`) point there and will not open.
- Three other documents the task list cites (the Search Console findings, the popularity plan and the first-party data counts) are not included.
- A few private details were removed from this copy: a local file path, a note on local setup, a colleague's name and three studio names. Nothing else was changed.
- The audit and task list were produced with Claude Code agents under the direction of [Kenneth Oms](https://github.com/CasterShell), who set the rules, made the decisions and reviewed every pull request.
