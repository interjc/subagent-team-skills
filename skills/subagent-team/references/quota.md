# Quota: watching it, switching, and coming back

External channels run on quota: a subscription window that refills on a schedule, prepaid credits with an expiry date, or a per-model allowance inside one channel. Quota belongs to a **channel · model** pair or a **user-declared account**, not blindly to a whole team: one model or account can be used up while others still work. This page is the procedure behind "External teams and the liaison" in [SKILL.md](../SKILL.md): keep an eye on consumption, switch when something runs out, note when it comes back, and let the user steer which quota is spent first. Profiles and batch spreading are in [profiles.md](profiles.md); override scope rules are in [user-overrides.md](user-overrides.md).

## The quota ledgers (`quota` and `accountQuota`)

Quota belongs to the account, so both ledgers live in the **global compute file**, where every session and project on the machine sees them ([compute-config.md](compute-config.md)); `--scope project` only for an allowance that exists in one project alone. They are state, not policy: they never go into `AGENTS.md`, `progress.md` or agent memory. Without Node.js, edit the `quota` and `accountQuota` objects of `compute.json` by hand.

- **Per-resource quota (`quota`)**: tracks a single `resource` (channel · model) via `compute-config.mjs quota <resource-id> ...`.
- **Per-account quota (`accountQuota`)**: tracks a user-declared account in `accounts` (used by `hosts.<id>.serves` or pinned on `resources.<id>.account`) via `compute-config.mjs account quota <account-id> ...`. Supports an optional `--remaining <0-100>` percentage. When `hosts.<id>.serves` is present, `accountQuota` replaces the per-instance table in legacy `harness-<host id>.md` overlays ([host-harness.md](host-harness.md)).

```bash
node scripts/compute-config.mjs quota codex-strong --state exhausted --resets 2026-11-11T19:00+08:00 --source "error text"
node scripts/compute-config.mjs quota agy-flash --state plenty --expires 2026-11-30 --source user --note "spend first"
node scripts/compute-config.mjs account quota acct-primary --state low --remaining 15 --resets 2026-11-12T09:00+09:00 --source user
node scripts/compute-config.mjs start --root <project>    # surfaces account-expiry (<=3 days) in ask[] and quota notes
```

The ledger, shown as a table:

| Resource or account | State | Remaining | Checked | Resets | Source | Substitute |
|---|---|---|---|---|---|---|
| Codex CLI · strong model | exhausted | — | 2026-11-11 14:20 +08:00 | 2026-11-11 19:00 +08:00 | error text | OpenCode · strong model, then in-house mid · high |
| agy · flash | plenty, spend first | — | 2026-11-11 09:00 +08:00 | weekly, Monday | user | OpenCode · fast model |
| Declared account (`acct-primary`) | low | 15% | 2026-11-11 10:00 +09:00 | 2026-11-12 09:00 +09:00 | user | Secondary declared account (if allowed), else fallback |

- **State**: `plenty`, `ok`, `low`, `exhausted` or `unknown`. A `--remaining` percentage (0–100) is better when you have one.
- **Resets**: an absolute time with its zone. Convert "in 3 hours" or "resets at 7pm" when you record it; a relative time is useless to the next session. Write `unknown` rather than a guess.
- **Source**: the channel's own error or usage output, the user, or an estimate. Only the first two count as known.

## Watching consumption

Check at four moments, cheapest source first; never spend a job only to measure quota (the minimal recovery probes in "Recovery probes and returning to the plan" are the one exception).

1. **Session start.** `compute-config.mjs start` reads both ledgers and emits `account-expiry` in `ask[]` when any account or `accountQuota` expires within 3 days (`show` also reports `quotaNotes`). On initialization, or when a row's reset time is unknown, ask what the user knows: which channel or account is nearly out, which has plenty, and when each resets ("Asking the user", below).
2. **Before each batch of dispatches.** Run `compute-config.mjs resolve --role <r> --host <id> [--count <n>]`. It excludes exhausted accounts (`account <id> exhausted until <t>`, or `account <id> exhausted, reset unknown: ask the user once`) and undeclared accounts (`account <id> undeclared`). A batch that would not fit what is left on a `low` channel goes to the substitute as a whole, or is split at a clean boundary (under `load-balance`, a `low` candidate receives at most one job per batch); do not start a job that is likely to die half-way.
3. **When a job returns.** The liaison (or child agent) reports every quota signal it saw: usage figures the runner exposes, rate-limit or retry warnings in the result or the log, and any "resets at" text, quoted exactly. The layer above updates `quota` or `accountQuota`. Several throttling warnings in a row mean `low`, even when the job succeeded.
4. **When a job fails on quota.** See "When a channel · model or account runs out".

Sources, in order: what the job result and log already contain; the channel's own usage or status command where it has a headless one; the user, who can see a dashboard or an interactive status view the agent cannot. Which command each tool offers changes between versions and is *unverified* here: check the tool's help, and record what worked in the roster row. When nothing reports a number, the state is `unknown`; say so instead of assuming plenty.

- **A usage display is a hint, not a gate.** In one session a usage view showed plenty just before a job failed on quota (2026-12). The job's own error decides; a display only helps you order candidates.
- **One channel can hold several allowances.** A channel that serves models from more than one family can run out on one family while the other still works (seen: a channel's own models fine while the other vendor's models it served were out). Record quota per channel · model, or name the shared allowance in `account`, so a fallback inside the same channel is not assumed to share or not share the limit.
- **Two channels to one vendor account may share its limit, or not.** The same subscription reached through two different tools behaved differently in two sessions. Do not move a quota-failed job to the other tool on the assumption that it has fresh quota or that it is dead; one probe settles it.

## Pacing jobs per account

Subscription-backed accounts and multi-vendor harnesses often enforce burst and concurrency limits that do not announce themselves as a quota balance. Pace dispatches per account so routine work does not trip a temporary block:

- **Size jobs moderately, never too fine.** Give an account one self-contained, independently verifiable unit per job (for example "the server fixes", not five micro-edits). Do not cut one coherent change into per-file or per-step jobs to run them side by side: many small concurrent jobs are the most common trigger of a temporary account freeze, seen repeatedly on GPT channels (as of 2026-12). Prefer one medium job over several small ones on the same account, and merge small follow-ups into the next round instead of firing them separately.
- **Cap concurrency per account.** Run at most one or two jobs at a time on a single account by default, unless the user's plan sets a different limit. To run more work in parallel, spread across other allowed channels or user-declared accounts only as the user's strategy allows ("When a channel · model or account runs out" below, "Spending a channel first and spreading across declared accounts", and [profiles.md](profiles.md)).
- **Avoid bursts and ping storms.** Do not fire back-to-back small jobs or repeated health-check pings against one account. After a failure, checks follow the recovery-probe cadence: one probe per account every 10 minutes, never more often.
- **Recognising throttling.** An explicit HTTP `429` or rate-limit message is the clear signal. An account can also start failing every request almost at once with an opaque `4xx` after a burst, or at the start of a job or partway through it on a channel that worked minutes before: HTTP `400` with no error code, or an authorization-layer rejection across models. The same opaque `400` can recur in separate episodes in one session, at job start or mid-job, each typically clearing in 10–20 minutes (as of 2026-12). Treat any `400` or `429` from an external dispatch as throttling or a temporary account block, unless a more specific row of "Telling availability failures apart" fits: do not resend to that account by default. Only when the user's recorded policy explicitly allows a retry, run at most one retry after checking the working tree and lease for partial edits; if that retry fails, follow the ladder immediately. Mark the ledger entry `exhausted` (or `low`) with the observed signal and check time, move the failed job and the related jobs queued for that account to the fallback along the ladder in "When a channel · model or account runs out", and start recovery probes ("Recovery probes and returning to the plan"). Never retry in a loop.
- **"Model at capacity" is the provider's load, not your quota.** Wait a few minutes and retry on the same account, or use another model on that account; do not move accounts for one capacity error. **Two capacity errors in a row on one account** (on any model) count as exhausted: record the account `exhausted` with reset `unknown`, move the work as for exhaustion (to the next declared account under `primary-backup`, otherwise down the ladder), and stay there. Its way back is the recovery probe below, every 10 minutes; a probe that answers clears the entry.
- **Keep running jobs in place on recovery.** When a primary account recovers while a fallback job is already running, let that job finish on its current account (switching mid-job costs a restart) and route only new jobs back to the primary. Between declared accounts of one vendor under `primary-backup`, the account rules in "When a channel · model or account runs out" decide instead (no pre-emption, never two at once).

## Telling availability failures apart

Read the error before acting on it: each kind has its own response, and treating them alike either wastes quota or abandons a working channel. A specific row wins over the general `400`/`429` rule in "Pacing jobs per account".

| Signal | What it is | Response |
|---|---|---|
| "usage limit reached", "quota reached", "credit balance too low", often with "resets in …" | quota exhausted | The ladder below; record the reset as an absolute time; no probe before it |
| HTTP `429`, or an opaque `400` after a burst or mid-job | throttling or a temporary block | At most one policy-allowed retry, then the ladder; probe every 10 minutes ("Recovery probes and returning to the plan") |
| "model at capacity", "overloaded" | provider load | Retry later on the same account; two in a row on one account count as exhausted, reset unknown, cleared by a probe |
| a `400` whose recovery probe fails at the lowest effort while another model or effort on that account answers | possibly a bad parameter, not the account | Make the next scheduled probe use the job's exact model and effort, and fix the dispatch parameters if that answers; the 10-minute cadence still holds |
| sign-in or membership error | the account is gone, not throttled | Take the next substitute the user's strategy allows (the ladder below); ask the user at the end; do not probe |
| "instance disabled", provider unavailable | turned off by the user | Skip it; mention once; no probe, no quota entry |
| no start long after dispatch, or no progress far past the usual time | a stall | Cancel, then re-dispatch ([running-agents.md](running-agents.md), "Watchdog for stuck work"); not quota |
| a pending approval in an unattended run | blocked on a prompt | Cancel and re-dispatch without the action ([running-agents.md](running-agents.md), "Unattended runs and approvals"); not quota |

Log each failed job with `compute-config.mjs record`, not by hand, so the usage log keeps one shape: outcome `quota` for the first three rows, `failed` for a parameter or sign-in error, `cancelled` for a stall or a blocked approval, with the signal quoted in `--note`.

## When a channel · model or account runs out

Exhaustion is an availability failure, not a quality one: it does not count against the team ([external-teams.md](external-teams.md), "Quality of a channel"), and it is an exception to "rework goes to the same agent": the rest of the job moves to the substitute.

1. **The liaison stops and reports**: the error text, the reset time if the channel gave one, the job's state and ids, and the partial diff against the lease. It does not retry, wait for the reset, or switch on its own.
2. **Record it** in the ledger (`compute-config.mjs quota <id> --state exhausted --resets <time>` or `account quota <account-id> --state exhausted --resets <time>`), and log the job with `record <id> --outcome quota [--host <id>] [--account <acct>] [--instance <inst>]`.
3. **Settle the partial work.** The layer above, never the liaison, keeps for review what passes the acceptance checks, has the rest reverted inside the lease, and writes the remaining scope as a fresh brief that states what is already done. Besides the partial diff, salvage useful findings from the failed job's last report and carry them into the substitute's brief marked "from the failed attempt, verify before relying on it", so the substitute does not redo the research. Kept work still gets its independent review. Where each job has its own task branch, the layer above can instead, once the failed job is stopped, commit the partial work there as a WIP commit and name that commit as the substitute's base ("review the WIP critically, then finish"); the WIP still gets the normal review. When the job ran out only at its final report or its checks, the layer above runs the acceptance commands itself instead of waiting for the account; a report the job had already written to a file counts ([brief-template.md](brief-template.md), "Implementer brief", its Constraints field). Do not resume the dead conversation on another channel. **Close the failed job on its host** (cancel or stop it) when you re-dispatch the rest. Some multi-vendor hosts resume a job that failed on quota by themselves once the limit resets. That job then finishes on its old base, which duplicates work already merged and can take a different contract. Its result is never merged; record it as superseded. (Seen under T3 Code, 2026-12; other hosts *unverified*.)
4. **Pick the substitute** down this ladder, staying in the job's tier (`compute-config.mjs resolve --role <role> --host <id>` applies declared account expansion, the fallback chain and both quota ledgers for you), and say the switch in one line on the card ("Codex strong model exhausted until 19:00; T4.b goes to OpenCode `<model>` · high"):

| Step | Substitute | Notes |
|---|---|---|
| 1 | Another **user-declared account** for the same served team, when the user's rule allows it | Listed in `accounts` and `hosts.<id>.serves.<team>.accounts` under `primary-backup` or `spread` (never under `fixed`, and never an undeclared account). |
| 2 | The same-tier model on **another allowed channel** | The resource's `fallback` chain in the compute plan decides which. Still another vendor than in-house, and its confidentiality level must cover the job ([confidentiality.md](confidentiality.md)). |
| 3 | Another model of the same tier on the same channel, when it has its own allowance | A drop below the job's tier is not a ladder step: state it, and use it only for work the weaker model can carry. |
| 4 | **In-house**, when every allowed external option for that tier is out | The table below. The flow changes from `outsource` to `direct`; no liaison is needed. |

**A user rule to wait for a vendor's quota replaces this ladder** for that vendor's work, whatever the number of accounts (some users would rather park a vendor's reviews than have another vendor do them). Then nothing moves: the cards go to `waiting-external` with the reason and the earliest known reset in the card log, other work carries on, and the first job after the reset doubles as the probe. With no reset known, probe one account every 10 minutes, and after an hour ask the user ("Recovery probes and returning to the plan", the "Still failing" bullet).

**Alternating the declared accounts of one vendor (`primary-backup`).** Treat the accounts as whole blocks used one at a time, never as a pool:

- Use only the primary while it has quota. When it runs out, move **all** of that vendor's work to the backup in one step.
- Stay on the backup until it runs out or the primary's reset time has passed, then switch back the same way. If both are out, go down the ladder to the next channel or in-house.
- Never run two accounts of one vendor at the same time. Never round-robin dispatches between them, and never split them by capability (for example text work on one account while image work runs on the other). Recovery probes follow the same rule: one account at a time.

### Three or more declared accounts in a fixed order

The same rule extends to a list the user ordered and authorized as `primary-backup` with several entries in `hosts.<id>.serves.<team>.accounts`. It does not apply under `spread` (the user allowed parallel use) or `fixed` (no switching at all):

- Stay on the current account until it reports exhaustion, then move every job of that vendor to the next one in the list. Do not pick an account per job.
- **`resolve` does not know which account is current.** It returns the eligible candidates (declared accounts that are not exhausted, in an order the active profile may change), so after a reset it may name an earlier account first. The director keeps the current account (write it in the card's dispatch line and the ledger note at each switch) and dispatches to it, not to whatever `resolve` lists first.
- An exhausted account rejoins only after its reset time has passed or a probe answers, and it does not pre-empt the current account: it is used when the current one runs out, at its place in the order or at the end, as the user said. Ask once if the plan does not say, and record the answer in the host plan's `note`. With two accounts the user may instead want the switch back to the primary at its reset (the two-account rule above); then let the jobs running on the backup finish before new jobs go to the primary, so the two never run at once.
- **Do not sweep the list.** Before each dispatch, read the ledger (`resolve --role <role> --host <id>` already skips exhausted accounts). A job that fails with "usage limit" at its very start marks that account exhausted; do not send the same job, or its siblings, to the next account and the next in quick succession to "find one that works". In one session that pattern sent three jobs through four exhausted accounts twice within an hour, starting nothing and adding a stall on top (2026-12). With an unknown reset, one probe per account per 10 minutes is the most you send.
- **When every account is out**, follow the user's rule for that vendor: down the ladder to another vendor or in-house, or wait for quota when the user chose that (the paragraph after the ladder table).
- One account at a time also means at most one or two jobs on it ("Pacing jobs per account"); more parallel work goes to another vendor, never to a second account of the same one.

### After the switch

**Move roles, not only the failed job.** When a vendor's channel runs out, everything that vendor was carrying moves to the substitute at once: queued and in-flight jobs, pending reviews, and any coordinating role hosted there (a task orchestrator, a liaison). Do not probe first, and do not wait for the reset before switching; probing is how you decide when to come **back** ("Recovery probes and returning to the plan"). Review independence still holds after the move: if the substitute is the same vendor as the author, the review goes to another vendor (in-house, if no other external vendor is left), and the card says so. Likewise, when the fallback vendor is the one that normally reviews the primary's work, or the reviewer vendor itself is down with no other allowed external vendor available, review goes in-house (director or in-house reviewer) and the card says so.

**Accounts are user-declared only.** The agent uses only accounts the user explicitly listed in `accounts` and signed into, following the strategy (`primary-backup`, `spread`, or `fixed`) and profile the user chose. Never discover credentials, sign in, rotate accounts on your own to dodge a limit, or route through an account-pooling proxy (`cli-agent-delegation`, `references/compliance.md`). Spreading work across two or more accounts the user explicitly declared and authorized ("may work be spread across your accounts of `<vendor>`?" in the planning interview, [profiles.md](profiles.md)) is valid under `spread` or the `load-balance` profile; undeclared accounts are always excluded.

In-house substitutes for an external tier:

| External tier | In-house substitute |
|---|---|
| external-fast | low tier for purely mechanical edits with a checkable result; otherwise mid tier · medium |
| external-strong | mid tier · medium, or mid tier · high for work that needs reading code to get right |
| read-only second opinion | none: an in-house review is not another vendor's opinion. Keep the independent in-house senior review and record the missing external opinion on the card; ask the user whether to wait for the reset when the work is money, auth, schema or irreversible data |

Ask the user before switching only when no agreed substitute exists and the switch would widen the session's roster, or when coming in-house would strain the in-house quota the director itself depends on. Under continuous authorization, do not stop to ask: follow the ladder, record the switch, and put the question in the end-of-task list. The ladder never leaves the teams allowed this session; with none of them left, the work comes in-house.

## Recovery probes and returning to the plan

A role whose primary channel, model or declared account failed on throttling keeps running on its substitute, and the primary is re-checked on a fixed cadence so the plan comes back by itself. This is the one place where checking without a job is allowed.

- **When probes run.** After a `400`, a `429` or another throttling signal ("Pacing jobs per account"), while the session still has work for a role the primary serves. When the error gave a reset time, do not probe before it; the first probe goes out at the reset time. When nothing is left for those roles, stop probing: the ledger carries the state into the next session, whose first suitable dispatch is the probe.
- **Cadence: one probe every 10 minutes per account.** Never faster than every 10 minutes, never two accounts of one vendor at once, never alongside a burst of real jobs on that account. Use the host's own timer, not a foreground wait: a background sleep, or a recurring session-scoped scheduled prompt every 10 minutes (placed off the `:00`/`:30` minute marks and deleted on the first successful probe) where the host provides a session scheduler; otherwise check at each dispatch point whether 10 minutes have passed since the last probe. Under Claude Code, either a `Bash` call with `run_in_background: true` that sleeps 600 seconds wakes the session for the next probe, or a session-scoped cron job sets the 10-minute cadence (creating the cron job is verified under Claude Code; its scheduled firing is *unverified*); other hosts' timers and schedulers are *unverified*.
- **What a probe is.** The cheapest call that proves the account answers requests again: a minimal prompt ("reply OK") on the role's model at the lowest effort (or at the job's own effort when a low-effort probe has failed while other calls on that account answer, "Telling availability failures apart"), or a channel call that exercises authorization when one exists. Never a real job, never resent work, never a loop of retries. Record each probe in the ledger (`compute-config.mjs quota <id> --state exhausted --source "probe <time>: <error>"` while it fails).
- **On recovery, return to the plan automatically.** Mark the entry `ok` with the probe as source, stop probing, and route by the planned role assignment again: once the ledger clears, `compute-config.mjs resolve --role <r> --host <id>` lists the primary among its eligible candidates again. New jobs and queued jobs that have not started go back to their planned channel; jobs already running on the substitute finish there. Between declared accounts of one vendor under `primary-backup`, the account rules above decide instead: a recovered account does not pre-empt the current one, and the two never run at once. Restore role-based review routing too (another vendor's review returns to that vendor). Ramp back up gently: one job first, then the usual one or two in flight. Say the return in one line ("GPT account answers again; reviews go back to it from T6"), with no question to the user.
- **Quota with a known reset.** Exhaustion with a reset time hours away is not throttling: wait for the reset instead of probing, then the next suitable dispatch doubles as the probe; if it fails on quota again, record the new time and do not try again before it.
- **Still failing.** When probes have failed for an hour and the cause is unclear, ask the user once, together with any other pending question, whether they know the reset or want the role moved for the rest of the session; keep probing every 10 minutes until they answer.
- Apart from recovery probes, do not poll, schedule wake-ups or hold work back waiting for a reset unless the user asks for that. Work continues on the substitute.
- Both ledgers are already durable; at session end, make sure every quota event and probe result of the session was written to `quota` or `accountQuota`. Nothing about quota is copied into `progress.md`.

## Spending a channel first and spreading across declared accounts

Sometimes the aim is the opposite: a channel or account has plenty left, or credits that expire soon, and the user wants that quota used before the others, or wants batch work spread across multiple declared accounts.

- A spend-first preference or `load-balance` profile changes the **order among candidates that fit the job**. It does not send work out that fails the outsourcing gate, does not drop a job below its tier without saying so, and does not replace an in-house review. Once the user has chosen spend-first (or `load-balance` near expiry), plenty of quota lowers the cost side of the gate's fourth criterion, and nothing else.
- Under `load-balance`, `resolve --count <n>` prioritizes accounts or resources expiring within 3 days (bucket 0), then `plenty` (bucket 1), `ok`/`unknown` (bucket 2), and `low` (bucket 3, at most one job), weighted by `accounts.<id>.weight` ([profiles.md](profiles.md), "Load-balance rule (`--count` and weights)").
- The director does not decide on its own to burn a quota or spread across accounts because the ledger says `plenty`; it asks once or follows the user's recorded profile and strategy.
- Scope decides where a change is written ([user-overrides.md](user-overrides.md), "How long an instruction lasts"): session scope defaults to `compute-state.json` (`--scope session --session <key>`); lasting rules go to `compute.json` (`--scope project` or `--scope global`) via `profile use` (with optional `--until`), `schedule add` (with `until=`), or `quota` / `account quota` (`--expires`).

## Asking the user

Ask once, in the planning interview ([profiles.md](profiles.md)) or when `start` emits an expiry/quota question, and only what is not already recorded:

1. "Is any channel or declared account nearly out, and when does it reset?"
2. "Is there one you want spent first (plenty left, or credits about to expire), or one to spare? If you have several accounts of `<vendor>`, may work be spread across them?"
3. "If X runs out, use Y, then in-house?" (the fallback chain)
4. "Is that for this session, this project, or global?" Silence keeps it in session scope.

Skip these in a non-interactive run or when the plan and ledgers already answer them, and state what you are using in one line. Ask again mid-run only when a channel runs out with no fallback or a reset time is unknown; batch it with other questions when the user has authorized continuous work.
