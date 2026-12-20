# Quota: watching it, switching, and coming back

Detail behind the quota paragraph in "Start" and "Channels and fallbacks" in [SKILL.md](../SKILL.md). External channels run on quota: a subscription window that refills on a schedule, prepaid credits with an expiry date, or a per-model allowance. Quota belongs to a **channel · model** pair or a **user-declared account**: one model or account can be used up while others still work.

## Keep a ledger (`quota` and `accountQuota`)

Quota belongs to the account, so both ledgers live in the global compute plan, `~/.subagent-team/compute.json` ([compute-plan.md](compute-plan.md)):

- **Resource quota (`quota`)**: `compute-config.mjs quota <resource-id> --state exhausted --resets <time> --source "error text"`
- **Account quota (`accountQuota`)**: `compute-config.mjs account quota <account-id> --state low --remaining 15 --resets <time> --source user` (global by default; `--scope project` only for a project-only allowance)

Never copy quota state into the project policy, a progress record or agent memory. As a table:

| Resource or account | State | Remaining | Checked | Resets | Source | Substitute |
|---|---|---|---|---|---|---|
| Codex CLI · strong model | exhausted | — | 2026-11-11 14:20 +08:00 | 2026-11-11 19:00 +08:00 | error text | OpenCode · strong model, then in-house |
| Declared account (`codex-primary`) | low | 15% | 2026-11-11 10:00 +09:00 | 2026-11-12 09:00 +09:00 | user | Secondary declared account (if allowed), else fallback |

State is `plenty`, `ok`, `low`, `exhausted` or `unknown`; `accountQuota` also accepts `--remaining <0-100>`. Reset times are absolute, with a zone; convert "in 3 hours" when you write it down, and write `unknown` rather than a guess.

## Where the signals come from

1. **The job itself**: usage or cost figures in the wrapper's `summary.json` when the runner exposes them, rate-limit or retry warnings in the result or log, and the error text of a failed job, which often carries the reset time. Read these after every job; several throttling warnings in a row mean `low` even when the job succeeded.
2. **The channel's own usage or status view.** Whether a tool offers one headless differs by tool and version and is *unverified* here: check its help, and note what worked.
3. **The user**, who can see dashboards and interactive status views the agent cannot. Ask at session start (`compute-config.mjs start` surfaces accounts or quotas expiring within 3 days), and again when a reset time is unknown.

Never spend a job only to measure quota (recovery probes, below, are the one exception), and read the ledgers via `compute-config.mjs resolve --role <r> --host <id>` before each batch: `resolve` excludes exhausted or undeclared accounts, and a batch that will not fit on a `low` channel goes to the substitute (or gets at most one job under `load-balance`).

## Pacing and throttling

Subscription accounts and multi-vendor harnesses enforce burst and concurrency limits that do not show as a balance. Give each account one self-contained, moderate-sized job at a time (two at most unless the user's plan says otherwise), and never cut one coherent change into many small parallel jobs: that fan-out is the most common trigger of a temporary freeze, seen repeatedly on GPT channels (as of 2026-12). Treat any HTTP `400` or `429` from a dispatch, including an opaque `400` with no error code, as throttling: do not resend to that account, record it, move that job and the related queued jobs to the fallback below, and start recovery probes.

Read the error before acting on it; a specific case below wins over the general `400`/`429` rule:

- **"usage limit" or "quota reached"**: exhausted. Record the reset as an absolute time and use the ladder below.
- **"model at capacity" or "overloaded"**: provider load. Retry later on the same account, or use another model on it. Two in a row on one account count as exhausted with an unknown reset; the 10-minute recovery probe below clears it.
- **A `400` whose low-effort probe fails while other calls on that account answer**: may be a bad parameter. Send the next scheduled probe with the job's exact model and effort before calling the account blocked; the 10-minute cadence still holds.
- **A sign-in or membership error, or a disabled instance**: not quota. Take the next substitute the user's strategy allows and tell the user; do not probe.
- **An observable blocker**: no start long after dispatch, a pending approval in an unattended run, or no progress far past the usual time while no legitimate long command (a test suite, a build) is still running. Cancel the job, confirm it stopped, and re-dispatch with the cause removed. Silence alone is not a stall.

A usage display is a hint, not a gate: the job's own error decides. When the user declared several accounts of one vendor as `primary-backup` in an order, stay on one until it runs out, then move all of that vendor's work to the next; under `spread` or `fixed`, follow that strategy instead. Read the ledger before each dispatch, and never sweep a job through account after account to find one that still answers. Switching only along an order the user declared is not the self-directed rotation that [compliance.md](compliance.md) forbids.

## When a channel · model or account runs out

Quota exhaustion is availability, not quality; it does not count toward "two failed rounds".

1. Whoever tracks the job stops it there: no retry, no waiting for the reset. A liaison reports the error text, the reset time if given, job ids and the partial diff, and never switches on its own; the layer that assigned the job does steps 2 and 3.
2. Record it in `quota` or `accountQuota` and log the job with `record <id> --outcome quota [--host <id>] [--account <acct>] [--instance <inst>]`. Keep for review the partial work that passes the acceptance checks, revert the rest inside the lease, and write the remaining scope as a fresh brief that says what is already done. Do not resume the dead conversation on another channel.
3. Switch, staying in the job's tier, and say it in one line on the job's record:
   - another **user-declared account** for the same served team, when listed in `accounts` and `hosts.<id>.serves.<team>.accounts` under `primary-backup` or `spread` (never under `fixed`, and never an undeclared account);
   - then the same-tier model on **another allowed channel** (the table in "Channels and fallbacks", "Team unavailable");
   - then another same-tier model on the same channel when it has its own allowance (a drop below the job's tier is not a ladder step: state it, and use it only for work the weaker model can carry);
   - never discover credentials, sign in, or rotate accounts on your own to get round a limit, and never route through a proxy that pools accounts ([compliance.md](compliance.md));
   - then **in-house**, once every allowed external option for that tier is out: a cheap in-house model for purely mechanical work, the in-house mid tier otherwise.
4. A read-only second opinion has no in-house substitute: an in-house review is not another vendor's opinion. Keep the in-house senior review, record the missing external opinion, and for money, auth, schema or irreversible-data work ask the user whether to wait for the reset.

Ask the user before switching only when no substitute was agreed and the switch would add a team they did not allow. In an unattended run, follow the ladder, record the switch and report it at the end. The ladder never leaves the teams the user allowed; with none of them left, the work comes in-house. A user rule to wait for a vendor's quota replaces this whole ladder for that vendor's work: the work waits for the reset, other work carries on, and the first job after the reset doubles as the probe.

## Coming back

After throttling, probe the primary every 10 minutes while the session still has work for its roles: one minimal request ("reply OK" at the lowest effort, or at the job's own effort when a low-effort probe failed while other calls on that account answered; or a channel call that exercises authorization), never a real job, never faster, never a retry loop, and never before a reset time the error gave. Use the host's timer (a background sleep or a scheduled wake-up), not a foreground wait. Record each probe in the ledger. Once a probe succeeds, mark the entry `ok` and return to the planned role assignment without asking: new and queued jobs go back to their planned channel, role-based review routing is restored, and jobs already running on the substitute finish there (between accounts of one vendor under `primary-backup`, a recovered account does not pre-empt the current one, and two never run at once); ramp up with one job first. After an hour of failed probes, ask the user once whether they know the reset, and keep probing until they answer. Exhaustion with a known reset hours away is not throttling: wait for the reset, then the next suitable job doubles as the probe; if it fails on quota again, record the new time. Apart from these probes, do not poll or hold work waiting for a reset unless the user asks. The ledger file outlives the session, so the next session starts from it; record every quota event there as it happens, and log the job with outcome `quota`.

## Spending a channel first and spreading across declared accounts

When a channel or declared account has plenty left, or credits that expire soon, the user may want it used before the others, or may authorize spreading batch jobs across multiple declared accounts (`load-balance` profile or `spread` strategy in `subagent-team`). That is always the user's choice: ask, do not infer it from a full ledger. A spend-first or `load-balance` preference reorders candidates that fit the job; it never sends out work that fails the gate, never drops a job below its tier silently, and never replaces a review. Overrides default to session scope (`--scope session --session <key>`); lasting rules go to project or global `compute.json` via `profile use` (with optional `--until`), `schedule add` (with `until=`), or `quota` / `account quota` (`--expires`). Plenty of free quota is no reason to send a private repository to a model the user has not cleared for it ([roster-and-verification.md](roster-and-verification.md), "How far each team is trusted").
