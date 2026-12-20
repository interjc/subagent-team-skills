# Field notes

Lessons from several real web and mobile projects, each one either a mistake that cost time or a practice that proved itself. Product details are removed; the lessons are not.

## Four-week delegation audit (2026-11)

The repository report *Field report: four weeks of delegation in one project (2026-10 to 2026-11)* reviewed 194 in-house agents and 60 external jobs in one mobile-and-services monorepo. These are observational results: work was assigned by risk, some outcome labels were inferred, and the sample does not establish a model ranking or a causal benefit from effort settings. Model names below are dated examples as of 2026-11.

| Observation | Decision it supports |
|---|---|
| Seven Codex CLI `gpt-6.1-sol` · high read-only reviews of billing and auth all produced useful, confirmed defects; 21 of 72 in-house reviews returned blockers, with only one finding rebutted with evidence | Retain senior in-house review and add another-vendor review on risky work; reproduce claims rather than counting votes |
| Known rework: Opus 5.5 20/30; Sonnet 5.5 12/18, on differently assigned work | Budget review-and-fix rounds by risk; equal observed rates do not make tiers interchangeable |
| Of 49 low-effort Haiku 5.5 liaisons, 42 delivered cleanly, 3 had gaps, 2 correctly escalated and 2 failed by returning immediately after dispatch | Keep the relay cheap; put waiting and collection in its explicit completion criteria |
| Above-high implementation effort still left review findings; small specified edits at medium were quick | Use medium/high for implementation; send unresolved design questions to an expert |
| Sandboxed workers could not run some acceptance commands; a large generated test file passed commands without an in-house content review | Assign in-house execution capacity and independent semantic review, including for tests |

The audit reinforces existing separation of duties; it does not justify outsourcing sensitive implementation, removing review for stronger authors or claiming every channel is verified. Current support levels remain in [external-teams.md](external-teams.md); dispatch rules in [model-tiers.md](model-tiers.md), review closure in [verification.md](verification.md), and the method in [SKILL.md](../SKILL.md).

## Lessons from two projects in one week (2026-11)

Collected from the policy sections and boards of a mobile-and-services monorepo and a web SaaS project after a week of daily use.

- **A plan with every path saves a rework round.** Credit enforcement went back for rework over a lost admin cost record and an endless poll at zero balance. Both were paths through the change (an existing caller, a client polling a new refusal) that a path-by-path plan, reviewed before code, would have shown. Plans now list each new state's effect on callers, polling, retries, cost records and old clients ([SKILL.md](../SKILL.md), "Workflow").
- **The user asked for shallower live checks, twice.** After a provider switch, one live call per provider's main model was enough; ledger forensics and full walkthroughs were not wanted. For a cron path, waiting for the next run cost an hour; a test of the handler proved the same thing ([verification.md](verification.md), "How deep live checks go").
- **A regression ran while an external job was still editing.** The dev server hot-reloaded half-written files and one failed response never reproduced. Walk after the writers stop.
- **Channel preferences followed quota.** The external order changed three times in six days (OpenCode first, then last, then first again) as credits neared expiry or ran out, and each change was appended to the policy with its history. The section grew to about 40 dense lines with expired rules beside current ones. Preferences like these are session scope; lasting changes rewrite the rule in place ([user-overrides.md](user-overrides.md), [project-setup.md](project-setup.md), "Keeping the section short").
- **A user instruction never reached the roster.** A task request named OpenCode's GPT models, the work used them, and the project's roster still listed only the older teams. A roster lists what a team can do; it is updated when a team is verified, not when it is preferred.
- **The board drifted and nobody ran the check.** Every card said `done` (not a status word), the index still said `planned`, and the completed log named tasks without cards. `team-board.mjs status` printed every warning and returned ok. It now has `set` for transitions and `--strict` for close-out ([team-board.md](team-board.md)).
- **A lesson was "promoted to" local memory.** The rule existed only on one machine. `status` now flags it.
- **Floors were overridden by the user, on purpose.** Expert reviews on the same model as the author; Claude models through OpenCode under a Claude host; billing code sent out for three days (ended early after one). Each was the user's call and each needed a compensation (fresh-context review, "not a second vendor", a senior review and an end date), now listed in [user-overrides.md](user-overrides.md).
- **Mechanical renames went better as a script** with a checked mapping than as repeated model edits; an agy job that exited 0 with network `ERROR` lines in its log was not accepted; and a verified snapshot was committed with `git hash-object` / `git update-index --cacheinfo` while a worker still held the file ([running-agents.md](running-agents.md)).

## Second pass over the same two projects: quota and routing (2026-11)

A re-read of both projects' policies, boards and progress records, looking for how quota was handled.

- **Quota drove the routing and left no trace.** The external order changed three times in six days, one rule carried "back to the normal order on a quota or balance error", and yet no record says whether a channel ever ran out, what the error looked like, when it reset or what took over. The next session could not tell an exhausted channel from an unfashionable one. Hence the quota ledger: state, time checked, reset time and substitute per channel · model, kept as session state ([quota.md](quota.md)). The ledger and its ladder follow the maintainer's direction and this gap; no recorded exhaustion incident has exercised them yet.
- **Spend was visible for one channel only.** One runner printed a cost per job and the progress lines carried it (cents to about two dollars a job); the other channels left nothing. Liaisons now report whatever quota or usage signal a job shows, or "none".
- **Rework stayed on an under-tiered agent.** A sensitive task started on a mid-tier, medium-effort worker and every rework round went back to it, because "rework goes to the same agent". The remedy moved the newly added part to a high-tier agent and left the running work alone. Returning rework to its author is about context, not about keeping a wrong tier.
- **The director's "small fix" was not small.** A review finding was fixed by the director by moving state up to a root layout, which then needed a fourth independent review round. A fix that changes structure goes back to the implementer.
- **A process audit on request paid for itself.** Asked whether the team process had been followed, the director compared the skill, the policy and the dispatch log and wrote a table: deviation, rule, scope, remedy. Remedies never interrupted running work; they changed the next dispatch (missing flows were treated as `designed` with task-level senior acceptance instead of a retroactive design).
- **Tests written outside were proven by mutation.** A table-test file of almost two thousand lines from an external strong model was accepted only after the director applied five mutations of its own and each made tests fail; the business code's own mutation run caught 127 of 129.
- **A second opinion's recheck resumed the same external session.** Before a money contract was frozen, an external read-only review said "do not freeze" where an in-house one passed the shape; the findings reproduced in the real runtime, and the recheck after rework continued the reviewer's session instead of starting cold, so it checked its own findings first.
- **A docs sync split cleanly by topic.** After a provider-routing change, the director kept the shared files (the policy file, the docs index, the example environment file) and four topic leases went to one external strong model at high effort, followed by an independent review and a repository-wide grep for leftovers.
- **Live but inert is its own state.** Code was deployed while its limits waited on a migration only the human could run; the progress line said so in words. "Deployed" alone would have read as protected.
- **A free gateway model was ruled out for its data terms**, not its quality: the policy names it as never used for a private repository.

## Pace and authorization

- Once the user authorizes continuous work, gather decisions toward the end: hard questions go to the strongest model, undecidable ones to *Open questions*, and the user gets one list at the end. Interrupting the user repeatedly costs more than a wrong, reversible small decision.
- Commit each independently verifiable unit when its checks pass; it makes rollback and review easy. Do not push unless the user or the project rules say so.
- Before delivery, give the user a list of *default assumptions* to correct in bulk instead of asking item by item.
- An implementer refused to edit `AGENTS.md` because a message from another agent is not the user's authorization. That was correct. Quote the user's words (with date and the files they cover) in the brief; when authorization is incomplete, the director goes back to the user instead of "insisting" in a brief.

## Burst throttling on one external account (2026-11)

In a session using a multi-vendor harness, a director sent four parallel jobs plus several back-to-back health-check pings to one subscription-backed external account. About 40 minutes in, every new request on that account — including a one-line ping, across two models — failed in ~0.3 s with an opaque HTTP `400` "Bad Request" (no error code; response headers pointed to an authorization-layer rejection rather than a `429`), while a second user-declared account serving the same model kept working. The blocked account recovered on its own after roughly 10–15 minutes. Treat sudden opaque `4xx` failures after a burst as temporary throttling: keep each account to one or two moderate-sized jobs at a time, avoid rapid pings or micro-job fan-out, switch along the fallback ladder, and probe once after about 10 minutes ([quota.md](quota.md), "Pacing jobs per account").

## Repeated 400s mid-job and returning to the plan (2026-12)

In another multi-vendor harness session, two documentation jobs in a row on one GPT account each failed part-way with an opaque HTTP `400` "Bad Request"; the first had already edited three files. The partial edits passed review and were kept, and the rest went to the in-house mid tier. The user then set the rule: keep delegated jobs coarse so concurrency stays low, send work hit by a `400` or `429` to the fallback, probe the primary every 10 minutes, and move roles back to the planned assignment as soon as it answers, without waiting for a new session ([quota.md](quota.md), "Recovery probes and returning to the plan").

## Two accounts of one vendor and a whole-vendor outage (2026-12)

- With two declared accounts of one vendor, the user asked that they never be mixed: no spreading in parallel, no split by capability (text on one, images on the other). Use the primary alone, move to the backup as a block when it runs out, and move back after the reset.
- When a vendor ran out mid-session, two coordinating roles and a pending review on it failed at the same moment. Rerouting only the job that reported the error would have left the rest dead: move every role the vendor carries in one step, and use probes only to decide when to come back.

## Two 400 episodes in one evening, one retry, and salvaging the failed job's findings (2026-12)

In a multi-vendor harness session, the primary subscription GPT account hit two separate episodes of opaque HTTP `400` "Bad Request" within one evening: the first failed at job start along with an immediate resend and minimal probes on two models, clearing in about 15 minutes; the second failed mid-job about an hour later after initial research, and cleared in about 20 minutes. Under the session's recorded policy (retry once after checking the working tree, then move to the next vendor and finally in-house), the single retry also failed with no files modified, so the job moved to the next vendor on the ladder, which finished it cleanly with identical test counts before and after. Even though the working tree was untouched, the failed attempt's last message contained a verified research finding — that a test-tooling package had been renamed and only the successor supported the target major version — and carrying that finding into the substitute's brief saved the substitute from repeating the research. Because the host had no foreground sleep, the 10-minute probe cadence was implemented as a session-scoped recurring scheduled prompt placed off the `:00`/`:30` minute marks and deleted as soon as a manual probe succeeded (creating the schedule worked, while its scheduled firing remained *unverified*). These episodes back the policy-gated single retry after a working-tree check, salvaging failed-job findings into the substitute's brief, and the session-scheduler probe option ([quota.md](quota.md), "Pacing jobs per account", "When a channel · model or account runs out", and "Recovery probes and returning to the plan").

## Three vendors, many accounts, one multi-vendor harness (2026-12)

Two projects ran for several weeks on a multi-vendor harness (T3 Code). The host's vendor orchestrated. A second vendor reviewed and later took most execution. A third did execution, copy and images. By the end, the user had declared several subscription accounts for the second vendor and two for the third. These are the lessons that changed the skill:

- **Fewer, larger jobs and one account at a time kept channels alive.** The user's rule was: do not cut work for one vendor into small jobs, merge reviews of one module into one round, and use one account of a vendor until it runs out. Reviews were merged into two rounds on one account, and no burst freeze was recorded after the rule ([quota.md](quota.md), "Pacing jobs per account").
- **Two "model at capacity" errors in a row now count as exhausted.** Reviews failed twice on capacity. Re-dispatching on the next account of the same vendor worked. The user set the threshold ([quota.md](quota.md), "Telling availability failures apart").
- **Sweeping exhausted accounts wasted an hour.** After a quota cut, three continuation jobs were sent to account after account. Each failed with "usage limit" at its start, two rounds over four accounts, and one job also stalled for 28 minutes in "starting". What helped was reading the ledger before each dispatch and following the user's rule for that vendor, which was to wait for quota once every account was out ([quota.md](quota.md), "Three or more declared accounts in a fixed order").
- **Quota ran out at the last step.** One review wrote its report to a file, then hit the limit during its final reply. Another implementer ran out while running checks. The director ran the checks itself, and the file report survived. Briefs now ask for the report file first ([brief-template.md](brief-template.md)).
- **Approval prompts were the biggest cause of stalls.** Children came up in an approve-each-step mode after a provider process restart. Even fully automatic children asked about a `git grep` or a file write. One channel stalled on permission requests so often that the user removed it from the rotation. Cancelling on the first pending approval and keeping read-only reviews to file tools fixed it ([running-agents.md](running-agents.md), "Unattended runs and approvals"; [harness-t3-code.md](harness-t3-code.md)).
- **Hangs that looked like outages were not quota.** These included a provider process that hung while quota was fine, a sandboxed test suite stuck for 81 minutes, and a brief at a path outside the worktree. A 15-minute watchdog that cancels and re-dispatches replaced waiting ([running-agents.md](running-agents.md), "Watchdog for stuck work").
- **A low-effort probe gave a false negative.** A recovery probe at the lowest effort returned `400`, while a lighter model at medium answered. Probe with the job's own model and effort before calling an account blocked.
- **The usage display was wrong once.** It showed plenty just before a quota failure. On one channel, one vendor's models were exhausted while another vendor's models were fine.
- **The expert model drifted into routine review.** The user had to repeat that the top model is for design and the hardest calls, and that the strong model reviews and accepts ([profiles.md](profiles.md), "Dividing work by vendor").
- **The rules grew faster than they were cleaned up.** The account order changed six times in four days, each change a new dated paragraph. Agents had to work out which rule applied. Rewrite in place, and put the end date on every time-boxed rule ([user-overrides.md](user-overrides.md), "Keeping lasting rules readable").

- **A hand-edited plan stopped the helper, and the log drifted.** Three new accounts were written by hand into the quota ledger instead of the account list. From then on, every `compute-config.mjs` command failed validation, so sessions wrote usage lines by hand, with four different field shapes. Change the plan through its commands; when one fails validation, show the error and fix the file with the user's consent rather than working around it ([compute-config.md](compute-config.md), "When the user changes it").

## Contracts and parallel work

- Write the contract before parallel dispatch: core types, state, interface signatures, component names and props, directories. Dispatch only once it type-checks.
- When two workers need the same computation (say a price estimate), the contract assigns it to one module and one owner; otherwise you get two implementations with different results.
- Shared files (locale files, doc indexes, contracts) are written by the director only. Pre-writing every key the feature needs into all locale files and letting workers only reference them was the most robust variant.
- Workers report new i18n keys; the director collects them in one list (key / base language / English), a script diffs "keys referenced in code" against "locale files + list", and one outsourced batch fills the remaining languages.
- Changing a protocol on both client and server in parallel: the director wrote only the shared request/response types and error codes, letting the type checker flag every place to change on both sides, then dispatched both workers at once. The client's in-memory fake server belonged to the server worker; the client worker only read it. Both sides matched first time.

## Review and acceptance

- A subagent's "done" is self-reported. Look at the diff and run the commands.
- Give reviewers the code and requirements, not your conclusion, or they confirm your assumptions.
- Review even after everything is green: in one large component split, review after green tests and a browser pass found 14 real problems (data loss, races, mobile overflow). Happy paths get tested; failure paths (storage unavailable, failed writes, rapid double clicks, closing the page) are mostly found by review.
- Review fixes are also split by file across parallel workers, with any new contract field (for example a new state field and its type) defined before dispatch so both sides can start.
- Per-phase reviews plus one final cross-phase review: touch interaction, shutdown order between subsystems, isolation of module-level caches, dead code and unused keys showed up mostly in the final one.
- Experts are not infallible. A top-tier recommendation ("push oldest-first on first upload") was disproved by the implementing worker's scenario test, which showed it would delete local data; the fix went newest-first. Briefs now say: "If the goal and a test disagree, follow the test and explain in the report."
- A pure documentation slice: the independent reviewer checked the "verified" claims against source and found that a page mounted two instances of a widget sharing the same default storage key, a fact neither the implementer nor the director had noticed.
- A brief listing "already verified, do not re-check" facts cut a worker's run from over ten minutes to about three.
- An audit of a long run found a money review on a mid-tier model and an under-tiered implementer kept through every rework round, while each individual dispatch had looked reasonable. Tier mistakes compound silently; audit from the logs at milestones.
- External teams stayed unused for most of a long run although both were installed. Nobody decided against them; the gate was simply never run.
- On a ledger with money and concurrency, a senior in-house review reported no defect, and a read-only second opinion from another vendor, run at the same time, found four that reproduced in the real runtime, all a value read outside a batch and written inside one. Run both on money, withhold each from the other, and judge by reproduction, not by vote. The next round asked the reviewer to list every read that decides a later write and name its guard; that table found the remaining cases and is worth asking for up front.

## A complete example

A multi-phase feature built in five phases: the director wrote contracts, integration and browser regression; about 20 subagent tasks ran (the high tier for splitting, risky implementation, billing-related work and all reviews; the mid tier for storage, UI and layout; an external fast agent for three translation batches, over a hundred keys); each phase had one or two review-and-fix rounds; the user was never interrupted mid-way, and open questions were delivered together in the design doc.

Typical shape that kept recurring: **director builds the skeleton → several mid-tier workers fill it in parallel (with clearly specified bulk work outsourced at the same time) → high-tier review.**

More assignment examples:

| Project | Work | Who |
|---|---|---|
| Core module refactor | Architecture, migration steps, billing strategy extraction, final review | director (high) |
| | Registry: skeleton by director, then three families of adapters | 3 mid-tier workers in parallel |
| | Billing lifecycle characterization tests, adapter request-body tests | mid · high (precise but fiddly, money-adjacent) |
| | Golden snapshots, catalog snapshots, exhaustive price tables, env parsing tests | external-fast (mechanical, tedious, fully specifiable) |
| | Import path rewrites, constant moves | external-fast or low tier |
| | Per-phase diff review | high · medium |
| Template feature (full stack) | Schema, migration, CRUD API, limits | mid · medium → high-tier review |
| | Parsing route, dialogs and editor | mid · high |
| | The remaining built-in templates from 3 hand-written exemplars | external → director edits |
| | 4-language i18n | 2 base languages by a mid-tier worker, 2 by an external agent |
| README and docs index sync | Self-contained briefs, fact checks, final fixes, commit | director |
| | Rewrite root README from current code | Codex, strong model, high |
| | Rebuild the docs index | Codex, light model, high |

The two Codex jobs touched disjoint files, ran at the same time in one workspace, and both passed first time.

## Environment

- Use the user's running dev server and logged-in browser for regression; never start or stop their services. Ask them to restart when needed.
- After large refactors, a dev bundler can keep a stale module graph; restart, it is not a code bug.
- After a dev server restart, an old tab on a protected page can loop on session refresh; close it and open a new one.
- Browser automation that injects a whole string at once can trigger framework warnings real typing never does; reproduce with real input before chasing it.
- Non-interactive agent shells may resolve a different `node` or package-manager binary than the user's interactive shell (no profile loaded). When something behaves oddly, check `node -v` / `which <tool>` first, and do not "fix" the user's toolchain; use the project's documented binary paths.

## Commits

- `git rm` / `git mv` stage immediately; a later commit picks them up even if you only `git add` other files. Check `git diff --cached --stat` before committing and `git show --stat HEAD` after.
- With several phases in flight in one workspace, stage explicit paths per phase; never `git add -A`.

## Cost

- For regression runs, pick the cheapest adequate model per category and estimate the spend first, so verification does not eat the budget.
- External fast agents have a fixed overhead (about five minutes and millions of cached tokens per job); tiny edits are not worth it. A strong external model syncing docs took two to five minutes and about 90k tokens.
