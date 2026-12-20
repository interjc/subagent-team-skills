# Brief templates

A subagent knows only what you write. The more specific the brief, the less rework. Use the fields that apply; delete the rest.

## Implementer brief

```markdown
## Goal
<one sentence: the observable outcome and why it matters>

## Starting point
Repository: <absolute path>    Branch / HEAD: <branch> @ <short hash>
Working tree: <clean | existing changes and who owns them>

## Background
- Design doc: <path> (sections you must read: ...)
- Decisions that affect this task (only the relevant ones, not the whole doc)

## Verified (do not re-check)
- <fact> (how it was verified: <file:line> or <command + output summary>)
- Write root causes, not just symptoms: not "login fails" but "the session cookie is
  set for the wrong domain, so the API never receives it" (otherwise the worker may fix the wrong file).

## Verify yourself first
- <claim>: check with <command / experiment>.
  - Result A → do <plan X>
  - Result B, or anything that contradicts this brief → stop, report the difference,
    do not widen the scope

## Contract (read-only)
- <types file>, <state/store file>, <interface file> (list the directory first: name an existing file, do not write a second one)
- You export: <component/function names and props>. You use: <others' names and props>

## File lease
May create or edit: <exact paths or narrow globs>
Must not touch: <files other agents are editing>, shared files (locale files, doc indexes, contracts)

## Reference
Imitate <path> for <naming / structure / test style>.

## Behaviour to preserve
- <existing behaviour list; mandatory for refactors and file splits>
- <edge cases>

## Constraints (with reasons)
- No state-changing git operations (add, commit, stash, checkout, reset, push): the director reviews
  the diff and commits. Read-only `git status` / `git diff` is fine and needed for evidence.
- Do not start or restart dev servers; the user's server is already running at <url>.
- Do not edit .env* or read secrets. Never print a secret or token value, in commands, logs or your report; masking fails open, so compare by hash and refer to the file by name.
- No repo-wide rewriting commands (eslint --fix ., formatters): others are editing in parallel.
- [Unattended runs] Use only these tools and commands: <file edit tools, the acceptance commands below,
  read-only git/grep/cat>. Nobody is here to approve a prompt: if an action needs approval, do not
  wait; use another way, or skip it and say so in your report.
- Bound long commands with <the runner's timeout | `timeout <n>` | `gtimeout <n>` on macOS>, run them
  non-interactively (`CI=1`, stdin from /dev/null), and report each command's exit code
  (`set -o pipefail` when piping): a pipe can hide a failure.
- Write your report to <report path inside the lease> before your final reply, and keep it updated
  as you go: if your session ends early, the file is what survives.
- <task-specific prohibitions, each with its reason so you don't "helpfully" work around it>

## New i18n keys / shared-file changes
Do not write them. List them in your report: key + base-language text (+ English).

## Acceptance commands (run until clean; paste real output)
- Type check: <command>
- Lint (changed files): <command>
- Tests: <command>
If a failure already existed before your change, report it as pre-existing; do not fix it.

## Deliverables
1. Code + tests: unit tests for invariants, pure logic, money/permission rules.
   Say why you wrote these tests and not others.
2. Runnable verification list for what cannot be unit-tested: command + expected result, in pairs.
3. Browser steps only where needed: "open X → Y is visible / link goes to Z", concrete enough to follow.
4. Evidence: `git status --short`, `git diff --stat`, real output of every acceptance command,
   `wc -l` of every new file.
5. Every place you deviated from this brief, and why.

## Report format
- Files changed (one line each)
- Deviations from the contract and why
- Unfinished parts / open risks
- New i18n keys or shared-file changes needed
```

## Extra rules for outsourced (external CLI) briefs

External agents only know the brief and cannot ask follow-up questions.

- **Fully self-contained**: paste the spec, key lists, base-language text and insertion points into the brief. Do not just give a path the agent may not be able to read (files outside the workspace especially).
- **Freeze the list first**: an external agent will not pick up keys or endpoints you add after dispatch.
- **Acceptance commands use executable paths** (`./node_modules/.bin/tsc --noEmit -p .`, `./node_modules/.bin/eslint <files>`), not package-manager scripts, which may fail on engine checks or a different shell environment.
- **Name the execution owner and environment for each check** (external or in-house). If the external sandbox refuses a command, report it as not run; the liaison runs it where authorized or escalates. Never weaken permissions to make the checklist green.
- **No end-to-end steps**: acceptance is static checks and unit or snapshot tests only. Do not ask for browser, device, dev-server or full-stack checks; the director arranges those after acceptance ([verification.md](verification.md), "End-to-end checks for outsourced work").
- **No decisions**: "If anything falls outside this spec, stop and explain it in your final reply; do not decide."
- **Prohibitions**: state-changing git operations (read-only status/diff is fine); installing packages, builds, dev servers, database commands; reading `.env*`; editing outside the lease.
- **Over ACP, write the brief so that no action is ever denied.** agy stops its turn at the first rejected request: say "Do not run any shell commands; the checks run elsewhere", and in a read-only job "Do not create or edit any file". The checks then run in-house.
- **Report**: files changed and why, uncertain spots, problems noticed but not fixed.
- **Questions go in the final reply**: "If you are blocked, stop and list each question with what you tried; your liaison will answer and continue this job."

## Liaison brief

The liaison (L3, low tier) tracks one external job, or one team's sequential jobs. It needs everything to act without asking, and a clear line between what it may answer and what it must escalate.

```markdown
## Job
Card: <docs/agent-team/tasks/<ID>.md> (you are its holder; keep Status, Job, Log and Questions current)
External team: <team> via <ACP | CLI | plugin | MCP> (not ACP: <the risk, stated to the user>); model <id>; effort <level>; sandbox <read-only | workspace-write>; confidentiality <full | standard | restricted>; must not open: <confidential paths, or "none">
Frozen brief for the external agent: <path> (do not change it; continuations quote from it)
Workspace: <absolute path>; lease of the job: <paths>; must not touch: <paths>
Running at the same time in this workspace: <jobs and their paths, or "none"> (their changes in `git status` are not yours to report or reject)
Dispatch: <exact command, or "already running as job <id>, collect from <worktree>">
Timeout: <duration>; wait in bounded slices (<how, for this host>)

## Acceptance (run yourself; paste real output)
- <command> → <expected>; execution environment: <authorized in-house environment>
- `git status --short` and `git diff --stat`: nothing outside the lease
- External commands that were refused or not run: <list>; keep pending until checked in-house
- Independent content reviewer: <agent / assigning layer>; command success alone does not accept generated tests

## Completion
Stay with this job until the final result is collected and the checks above are complete,
or explicitly escalate a blocker with job state, ids and the next action.
A successful dispatch or an expired wait slice is not a final delivery.
At the job timeout, report partial results and the resumable id; do not restart or resume on your own.

## You may answer (by continuing the same job, quoting the source)
- Facts in the frozen brief, the contract files <paths>, this card, and the repository (where a file is, what an existing convention is)
- One rework round for mechanical failures, with the concrete failure output

## Escalate to <L2 name | L1> (message + `[open]` question on the card), then wait
- Any decision the brief does not make; contradictions in the spec
- A second failed round; changes outside the lease; a resumable timeout; the team unavailable
- Quota or credit exhaustion: report the error text, the reset time if given, job state and ids, and the partial diff. Do not retry, do not wait for the reset, do not switch teams: escalate and stop

## Never
Edit code, commit, talk to the user, start a second job for the same work, widen the lease.

## Report (at transitions only: dispatched, returned, accepted / rework, escalated)
One line each: job id, verdict, changed files, acceptance numbers, open questions, quota signals (usage figures, rate-limit or retry warnings, reset time quoted exactly, or "none"), and for user-facing changes "E2E: pending director" with the flows to walk.
```

## Reviewer brief

Reviewers start cold and are read-only.

1. **Task background**: the original problem, root-cause judgement, what the implementer was told, scope limits.
2. **"Before" evidence**: reviewers usually cannot reach production or stash changes to build a baseline. If you have pre-fix data (captured HTML, error output, screenshots), paste it; otherwise the honest verdict is "cannot confirm".
3. **Where the implementer's tests and verification list are**, and the order: audit them, then execute them, only then read code.
4. **The implementer's main claims, one per line**, each to be verified independently.
5. **The points in the implementer's brief that required its own judgement**: check those hardest.
6. **Output format**: verdict (PASS / NEEDS_CHANGES) · test-quality assessment · execution results (real output) · findings outside the checklist (location, trigger, evidence, impact, by severity) · what was checked and what was not.
7. Give code and requirements, **not your conclusion**. State "read-only: do not modify, revert, stage or clean anything".

## Expert brief

The expert (L2) is a read-only high or top-tier subagent. It answers "how should this be decided", not "is this diff correct".

1. **Question**: what must be decided, why now, what happens if nothing is decided.
2. **Verified facts**, each with a source (file:line, command + output summary).
3. **Candidate options** with pros and cons; or "none yet, please propose".
4. **Constraints**: decisions already made by the user, hard rules, out-of-bounds areas.
5. **Output**: conclusion, reasons, confidence, risks, and what information is missing if no reliable conclusion is possible. Ask it to name the model and effort it actually ran with, and whether a fallback was used.

## Pre-dispatch checklist

- [ ] Is there an objective definition of done (commands that pass, a behaviour list)?
- [ ] Do the leases of parallel agents overlap? (They must not.)
- [ ] Did you write a guess as a fact? Mark uncertain items "verify first".
- [ ] Verified facts and things-to-verify are separate, with an instruction for mismatches.
- [ ] Deliverables require real output, `wc -l` of new files, and mutation checks where applicable.
- [ ] Review briefs carry code and requirements, not your conclusion.
- [ ] Outsourced editing passes all four implementation gate criteria; otherwise reassign in-house.
- [ ] A read-only second opinion uses the separate review route: authorized scope, no edits, evidence required, acceptance in-house.
- [ ] The task's flow is on its card, and the brief names the card and the escalation target.
- [ ] Every external job has a liaison (or the director tracks it), and its ids go on the card at dispatch.
- [ ] The next step depends on this result? Then dispatch in the foreground or plan how you will be notified.
- [ ] No secret can reach a report: secrets are compared by hash and named by file. If one reaches a report anyway, treat that report as exposed, do not quote it, and compare hashes against the deployed config to judge scope.
- [ ] Unattended run? Every command the job needs runs without an approval prompt, the brief and its inputs live inside the agent's workspace, and nothing in it conflicts with the repository's `AGENTS.md`.
- [ ] Model and effort are passed explicitly, in the channel's own option key; a default effort can be `low`.
- [ ] Authorization for anything beyond the default (editing docs or agent config, deploying) is quoted verbatim from the user, with the files it covers.
