<div align="right">

[English](README.md) | [简体中文](README_ZH.md) | [日本語](README_JA.md)

</div>

# Subagent Team Skills

Agent Skills for running coding work as a **small software organisation**: four layers, plus a human who is asked as little as possible.

- **L1 Director**: one main session. Splits the work, picks each task's flow, writes contracts, integrates, commits
- **L2 In-house experts**: strong subagents. Detail design, task lines, review and acceptance, expert calls
- **L3 In-house execution**: cheap, fast subagents. Implement and test, review independently, search, and act as **liaisons** for external teams
- **L4 External teams**: other vendors' agents reached through a CLI, a plugin, ACP or MCP (agy, Codex CLI, OpenCode, ...), for well-specified bulk work
- **Human**: asked everything at once, at the end

```
L1  Director            1 main session at high tier, high effort       e.g. Claude Opus 5.5 / GPT-6.1 Sol
L2  In-house experts    detail design, task leads, review, expert calls  e.g. GPT-6.1 Sol / Claude Opus 5.5 / Claude Fable 5.1
L3  In-house execution  implement + test, review, search, liaisons       e.g. Claude Sonnet 5.5 / Claude Haiku 5.5
L4  External teams      translations, bulk edits, test backfills, 2nd opinions  e.g. Gemini 4 / Gemini 3.8 Flash (agy) / GPT-6.1 Sol (Codex CLI) / DeepSeek 4.1 Flash
    Human               one batched "grill me" list at the end
```

*(Model names are examples as of 2026-10. The skills themselves use abstract tiers.)*

A **layer** is responsibility and decision rights; a **tier** is model strength. They are chosen independently: an L3 liaison runs on a low tier, an L3 implementer of risky work on a high one. In-house and external teams both have tiers.

The method is distilled from the author's day-to-day work on several production projects, mostly with **Claude Code** and also with **Codex**. It covers:

- how to break work down like an engineering manager, and give each task a flow (which layers take part, which are skipped)
- what to delegate and to whom; how to write briefs that do not come back wrong
- how a low-tier liaison tracks external work, so only hard questions reach the experts or the director
- how to verify with commands instead of opinions
- when to stop and ask the human
- how team state persists in the project, with `AGENTS.md` and `docs/` cross-referencing each other and capturing lessons, so work can be handed over at any time

The [four-week delegation report](docs/field-report-2026-11-delegation.md) informed the current rules: another-vendor read-only review alongside in-house senior review for risky work; medium/high implementation effort; review-and-fix capacity planned by risk; liaisons that collect results and run checks before finishing; and independent content review of generated tests. Its single-project observations guide the workflow, not a model ranking.

## Which agents are supported

Compatibility has two levels: the **host agent** that runs your main session, and the **external teams** it can reach.

Host agents:

| Agent | Status |
|---|---|
| **Claude Code** | Primary. Developed and used daily; plugin with skills and reviewer agents. |
| **Codex** | Secondary. Used as the main session on real projects; skills install as a plugin. The reviewer agents are Claude Code definitions (use `reviewer-prompt.md` instead). |
| Others (T3 Code, OpenCode, Cursor, agy, Orca, Pi, Gemini CLI, bot front ends, ...) | T3 Code is partly exercised (detection and child agents on another vendor's provider); OpenCode, Cursor, agy and Gemini CLI are *unverified*; Orca, Pi and bot front ends are *not tested*. The skills follow the open [Agent Skills](https://agentskills.io) format and the method is tool-neutral, so any agent that supports skills can install and load them. Install through `npx skills` or your agent's own plugin/skill marketplace, then adapt the harness-specific parts yourself. |

You do not have to say which host you use: the environment check makes a first guess from environment variables, confirms it with you on first use, and records it in the project policy. The team then adapts to what that host can do, such as spawning subagents, choosing a model and effort per subagent, or a native task list.

The check also settles what **kind** of client the host is, and checks again when a session is resumed or handed over. A **vendor-native client** (Claude Code, Codex, agy) reaches other vendors' models only as external teams, through ACP with a liaison per job. A **multi-vendor harness** (T3 Code, OpenCode, Cursor) already serves several vendors' models, so external work becomes an in-house model switch: a subagent or child agent on the other vendor's model, with no wrapper and no liaison, and the director's own model never switched. When the choice is not clear-cut (an unknown client, unreliable per-subagent models, both routes with different accounts or quota), the agent asks you to pick, with a recommendation. Details: [host kind](skills/subagent-team/references/host-harness.md).

External teams:

| External team | Channel | Status |
|---|---|---|
| **agy** (Google Antigravity) | ACP (`agy acp`, agy 1.5.0+), with briefs built from the [agy-staff](https://github.com/keli-wen/agy-staff) personas; print mode only as a stated fallback | Used in real projects. ACP wrapper included and checked against agy 1.5.14 on small read-only, write and resume jobs |
| **Codex CLI** | CLI (`codex exec`), or OpenAI's [Codex plugin](https://github.com/openai/codex-plugin-cc) for Claude Code | CLI used in real projects; wrapper script included. The plugin is covered for reviews and as a second channel, from its docs and source |
| **OpenCode** | [ACP](https://opencode.ai/v2/docs/cli/acp/) (`opencode acp`) | Wrapper script included: pinned model and effort, a deny-by-default permission set, timeout and resume. Checked against OpenCode 2.2.5 on small jobs; not yet used in real projects |
| Grok Build, Cursor, Pi and the rest of the [ACP Registry](https://agentclientprotocol.com/get-started/registry) | ACP | Not tested for work. Session setup was checked against Grok Build and Cursor. Gemini CLI is deprecated (merged into agy): use agy. [An onboarding guide](skills/cli-agent-delegation/references/acp-agents.md), based on how [T3 Code](https://github.com/pingdotgg/t3code) supports many agents, gives the admission checklist, the permission policy and the traps |
| Other CLIs, agents exposed through MCP | CLI / MCP | Not tested. The skill gives a checklist for adapting a new CLI and verifying it with one small read-only job first |

**ACP first.** External agents are called through their official ACP server wherever one exists; Codex, which has none, through its own CLI. When a job cannot use ACP (an agy too old for `agy acp`, say), the agent tells you the risk before dispatch. When it finds an outdated agent CLI or plugin, it offers to run the upgrade and runs it only after you agree. Plugins such as agy-staff contribute their role prompts and job discipline, while the call itself stays on ACP. Accounts and sign-in stay yours: no shared or rotated accounts, no ambient API keys, no community bridges. Rules: [compliance.md](skills/cli-agent-delegation/references/compliance.md).

**Your external compute plan lives in local files, not in the agent's memory.** Which team · model · effort takes which job (translations, bulk edits, code-reading syncs, second-opinion reviews), each one's fallback chain, when it may be used (weekdays only, at night, until credits expire on a date), its quota and a log of every job (outcome, time, tokens, cost, per day and per hour) are kept in `~/.subagent-team/` for every project on your machine, and in a git-ignored `.agent-team/` for one project's differences. The agent asks about this **once**: when no plan exists, it drafts one from what it detected and a fresh model ranking (OpenRouter prices plus LMArena's Code Arena scores), you confirm or edit it in one dialog, and you say where to keep it (globally, this project, or this session only). After that it routes by the plan on its own and **tells** you when it changes something (a newer model your CLI now offers, a fallback after a quota error), going ahead unless you object; every few days it shows the plan for a quick look. Every change you ask for gets one question: this session, this project, or globally? When a ranked new model is missing from your CLI, it tells you the update command and asks before running it. Details: [compute-config.md](skills/subagent-team/references/compute-config.md).

You can re-check and adjust teams whenever you ask: "can Codex review this?", "add OpenCode", "stop using agy". Every team has a fallback ladder: another channel of the same team, then another team of the same tier, then in-house. When a channel · model runs out, the agent records it in the quota ledger with its reset time (or asks you), switches along the fallback chain, comes back in-house once every external option is used up, and returns after the reset. Jobs stay coarse so no account sees a burst of small parallel jobs; after a `400` or `429` that signals throttling the work moves to the fallback, the original channel is probed every 10 minutes, and roles go back to the plan as soon as it answers. Unless you allow spreading work across them, several accounts of one vendor are used one at a time: the backup takes over all of that vendor's work (including reviews and coordinating roles) only when the primary runs out, and work switches back as a whole once the primary resets. If you give an order for more accounts, it follows it one account at a time, and never sweeps a job through accounts that are already out. It reads each error before acting: quota, throttling, "model at capacity" (two in a row count as exhausted), a disabled account and a stuck job each get their own response. In unattended runs no job waits on an approval prompt, and if you ask for it a slow watchdog cancels jobs that are visibly stuck. If a channel has plenty left or credits about to expire, it asks whether to spend that first. How far each external team is trusted with your code is also your call: the agent asks for a confidentiality level per team, and a lasting answer is kept in a project file that stays out of git unless you want it tracked.

### Scenarios and profiles

Each session starts with `compute-config.mjs start`, which detects the current host, selects that host's own plan (never reusing the last session's host plan after a switch), and keeps machine-written session state in a separate `compute-state.json`. Hosts fall into five **scenarios** — `vendor-native`, `harness`, `open-router`, `bot` (*not tested*) and `unknown` — separating *how* work is dispatched from *which vendor family* runs it (family still decides review independence and confidentiality). Details: [scenarios.md](skills/subagent-team/references/scenarios.md).

Four built-in **profiles** (`performance`, `balanced` default, `frugal`, `load-balance`), custom profiles extending them, and vendor **constraints** (`onlyVendors`, `denyVendors`, `inHouseOnly`) control spending, parallelism and batch ordering without ever lowering safety floors. Work may be spread across multiple accounts only when you explicitly declared and signed into them; the agent never discovers credentials or rotates accounts on its own. Mid-session overrides default to session scope and are never promoted without your yes; a 7-day model review notice and a 30-day Keep / Adjust / Later preferences check keep the plan current in at most one start-up dialog per session. Details: [profiles.md](skills/subagent-team/references/profiles.md).

## Install

**Any agent** (via the [skills CLI](https://github.com/vercel-labs/skills)):

```bash
npx skills add interjc/subagent-team-skills                               # all skills
npx skills add interjc/subagent-team-skills --skill subagent-team         # just the core
```

**Claude Code** (plugin: three skills plus two read-only reviewer agents):

```bash
claude plugin marketplace add interjc/subagent-team-skills
claude plugin install subagent-team@subagent-team-skills
```

In a session, `/plugin marketplace add interjc/subagent-team-skills` followed by `/plugin install subagent-team@subagent-team-skills` opens the plugin panel so you can choose a scope. Third-party marketplaces do not auto-update by default. Update with `claude plugin marketplace update subagent-team-skills && claude plugin update subagent-team@subagent-team-skills`.

**Codex**:

```bash
codex plugin marketplace add https://github.com/interjc/subagent-team-skills
codex plugin add subagent-team@subagent-team-skills
```

Restart the agent afterwards.

**Requirements.** The method itself needs nothing. The optional helper scripts have no dependencies, but they need:

- **Node.js 22 or newer** (hard minimum, measured on Node 22 / 24). Below it the scripts refuse to run with a clear message.
- **Your own Node.js wins**: if the version you run, or the one your project pins (`.nvmrc`, `.node-version`, `volta.node`), is 22 or newer, it is used as it is. **Node.js 24 or newer** (pinned in [`.nvmrc`](.nvmrc)) is only the choice for a new install, through **nvm** first; a native install only if you do not want nvm. If Node.js is missing, the agent offers to install it with nvm, and asks first.
- **git**.

At the start of a session the core skill runs an **environment health check** (`env-check.cjs`). It reports:

- blockers and warnings, with the exact fix for each;
- a first guess at the host agent (for you to confirm);
- which external teams are available: Codex CLI and its plugin, agy and agy-staff, OpenCode, other agent CLIs on `PATH`, MCP servers in the project's `.mcp.json`;
- whether your project already has a team policy, a team board and an external compute plan.

The agent installs anything only with your consent and then re-checks. If you decline, it continues with documented fallbacks.

## How the team works

**The director gives every task a flow**, written on the task's card. Layers a task does not need are skipped, and brought in on demand when a question needs them:

| Flow | Path | Use when |
|---|---|---|
| `solo` | the director does it | one or two files, obvious change |
| `direct` | director → execution → director | the director's brief already settles every decision |
| `outsource` | director → liaison → external team → in-house review → director | bulk, fully specified work with command-based acceptance |
| `designed` | director → experts → execution → expert acceptance → director | needs detail design, spans modules, or touches a sensitive area |
| `designed+outsource` | as above, with a mechanical tail the experts freeze and send out | a design task with bulk work inside |
| `consult` | director → expert → director | a decision only, no code |

- **L2** settles the details: sub-tasks, briefs, acceptance commands. **L3 and L4** execute and test, and hand in real acceptance output; an independent reviewer re-runs it and hunts for risks. Integration and commit always stay with the director.
- **Questions go up one layer at a time**: external team → liaison → experts → director → human. Each layer answers what it can and passes the rest up; only questions that need a human (product trade-offs, money, credentials, public or irreversible actions) reach the final grill-me list.
- **The liaison** is a low-tier in-house subagent assigned to one external job: it dispatches, waits with bounded waits, collects the result, checks the changes stayed in scope, runs the acceptance commands, answers straightforward questions whose answer is already in the brief, and sends one round of mechanical rework. Only questions that need judgement go to the experts or the director, so waiting and routine checks never fill the main session's context.
- **Persistent state**: where the host has a native mechanism (such as Claude Code's shared task list), use it for live coordination. Whenever external teams, several sessions or Strict mode are involved, or the host has nothing native, state goes onto the **team board** in the repository, which is the source of truth:

```text
docs/agent-team/
├── README.md       # board index: reading order, task table, link back to AGENTS.md
├── progress.md     # status snapshot, completed log, next-up queue, user decisions, open questions, pitfalls
├── decisions.md    # numbered decisions, appended, never rewritten
├── lessons.md      # user adjustments and lessons learned; promoted rules link to AGENTS.md
└── tasks/<ID>.md   # one card per task or external job: flow, holder (its only writer), lease, log, questions, result
```

- **Docs that reference each other**: the `## Subagent team` section of `AGENTS.md` holds the team policy and links to the board; the board links back. Each rule has one home and everything else links to it. When you adjust the process, it goes into `lessons.md` right away (dated, in your words), and project-wide rules go into `AGENTS.md`.

## Skills

| Skill | What it covers | Loads when |
|---|---|---|
| [`subagent-team`](skills/subagent-team/SKILL.md) (core) | Detecting and confirming the host agent; first-use team policy; the four layers and the layer / tier split; task breakdown and per-task flows; the outsourcing gate and liaisons; the team board and `AGENTS.md` / `docs/` cross-references; modes (solo / standard / strict); brief templates; executable verification and three-step review; the layer-by-layer escalation ladder; agent reuse and slot limits; Claude Code and Codex specifics | A task spans several files or phases; you split work, pick a flow, delegate, choose a model or effort, write a brief, track external work, review delegated work, record a lesson, or wonder whether to ask the user |
| [`cli-agent-delegation`](skills/cli-agent-delegation/SKILL.md) | Outsourcing to Google Antigravity (`agy acp`, briefs from the [agy-staff](https://github.com/keli-wen/agy-staff) personas) and OpenCode through ACP, and to OpenAI Codex CLI (wrapper, or OpenAI's Codex plugin): ACP first and the compliance rules, upgrade offers, choosing the teams with the user and re-checking them on request, which team for which work, safe wrappers, fallback ladders, tracking, resuming, acceptance, measured runs; bounded waiting for liaisons; an onboarding guide for other ACP agents from the ACP Registry, and a checklist for adapting other CLIs and MCP | Sending bulk, fully specified work to another vendor's agent, or checking which external agents are available |
| [`agent-handover`](skills/agent-handover/SKILL.md) | Progress records, task cards and lessons, rules in the repo instead of local memory, commit-hash placeholders, decision records, hand-off and take-over checklists | After accepting work, before a session may end, when switching agents or tools, when resuming someone else's work |

Agents shipped with the Claude Code plugin: `team-reviewer` (routine changes, medium effort) and `team-reviewer-deep` (risky or cross-module changes, high effort). Both are read-only by instruction and have no edit or write tools; they keep Bash so they can run tests, so fingerprint the working tree when it matters (see `verification.md`).

## Helper scripts

| Script | Purpose |
|---|---|
| `skills/subagent-team/scripts/env-check.cjs` | Environment health check at session start: Node.js (minimum 22, recommended 24 or newer, nvm), git, a host-agent hint, external teams (Codex CLI and its plugin, agy and whether it has `agy acp`, agy-staff, OpenCode, other agent CLIs, project MCP servers), the project's team policy (including whether to ask which external teams to use) and team board. Written in conservative syntax so it still runs and explains on an old Node. |
| `skills/subagent-team/scripts/team-board.mjs` | The team board: `init` creates the `docs/agent-team/` skeleton (never overwrites), `new` adds a task card and its index row, `set` changes a card's status and its index row together, `status` summarises task states and open questions, and reports drift between the index, the cards, `lessons.md` and `AGENTS.md` (`--strict` fails on any drift). |
| `skills/subagent-team/scripts/model-roster.mjs` | Lists the newest Anthropic / OpenAI / Google / DeepSeek models with price and context, from OpenRouter's public model list; `--arena` adds performance from LMArena's Code Arena leaderboard (no key), `--save` keeps the ranking for `compute-config.mjs`. Use it to map abstract tiers to current models. |
| `skills/subagent-team/scripts/compute-config.mjs` | The compute plan in local files (global, project, host and session state): `start` (session start host check, profile, `ask[]`/`say[]`), `show`, `profile`, `account` (declared accounts and `accountQuota`), `seat`, `host`, `set` / `route` / `schedule` (with `--scope session`), `promote`, `resolve --role <role>` (with `--host`, `--profile`, `--count`), `plan check|render|apply`, `migrate --dry-run`, `quota`, `reviewed` (models and preferences), `record` and `usage`, `check-models`. Writes under a lock; `.agent-team/` is kept out of git. |
| `skills/subagent-team/scripts/audit-dispatch.mjs` | Lists what actually ran in a session, from the harness transcripts: each agent's model and effort, plus external jobs. Claude Code only. |
| `skills/cli-agent-delegation/scripts/codex-run.mjs` | Runs `codex exec` / `exec resume` with a required explicit effort. Refuses `ultra` and `danger-full-access`, supports a timeout, writes the log and final message to files, and prints a JSON summary with the session id. |
| `skills/cli-agent-delegation/scripts/agy-acp-run.mjs` | An ACP client for agy's official server, `agy acp`. `run` pins model and thinking level, uses agy's `default` mode for read-only jobs and `accept-edits` for edits, rejects every permission request, names itself truthfully, removes ambient Google credentials, refuses agy older than 1.5.0, supports timeout and resume, and prints a JSON summary. `probe` is a handshake only, or lists modes and models in an empty directory with `--session-check`. Shares its ACP core (`acp-core.mjs`) with the OpenCode wrapper. |
| `skills/cli-agent-delegation/scripts/agy-run.mjs` | Fallback for an agy without ACP: runs `agy -p` in print mode, warns about that risk on every run, validates model ids, refuses routing back to Claude/GPT models, maps `--write` to unrestricted mode, and supports continuation by conversation id. |
| `skills/cli-agent-delegation/scripts/opencode-acp-run.mjs` | An ACP client for `opencode acp`. `run` pins model and effort, injects an OpenCode agent that denies everything except reads, allowed edits and an allow-listed shell, rejects permission requests so a run never waits, supports timeout and resume, and prints a JSON summary. `probe` lists OpenCode's models and effort levels without spending tokens. |
| `skills/cli-agent-delegation/scripts/doctor.mjs` | Read-only environment report: CLIs and versions, Codex's default effort footgun, available models, the agy-staff (with its version; `--check-updates` compares it with the newest release) and Codex plugins, whether `agy acp` and `opencode acp` exist, and a list of upgrades to offer, with exact commands. |

## First use: agree on the team policy

The first time the core skill runs in a project, it looks for a `## Subagent team` section in `AGENTS.md` (or `CLAUDE.md`).

If there is none, it detects the host agent, the available models, the external teams and the project's existing docs, then asks you seven short questions. Each comes with a recommended answer pre-filled from what it found, and you can accept them all in one go. It writes the answers into that section, and later sessions follow it without asking again:

1. **Host agent**: confirm the detected one, and say whether the project is also used from other agents.
2. **Model policy**:
   - `auto` (recommended): the main session picks the recommended model and effort for each role from what is available, and says what it picked.
   - `fixed`: you set the model and effort for every tier.
   - `hybrid`: fixed for some roles, auto for the rest.
3. **Spending profile** (stored in the compute plan, pointed to from the policy): `balanced` / `frugal` / `performance` / `load-balance` (legacy `Cost preference:` values `economize` / `max-quality` map automatically).
4. **External teams**: which ones, through which channel (CLI / plugin / ACP / MCP), which may edit files and which only review, and whether later sessions should ask again at the start which teams to use. If you have no compute plan yet, the same dialog confirms the drafted one (model and effort per role, fallbacks, time windows) and where to keep it.
5. **Team board**: `docs/agent-team/` plus the host's native task list is recommended.
6. **Never outsourced and shared files**: e.g. billing, payment and auth paths; locale files and doc indexes.
7. **Commit and push rules**.

Edit the section any time. Template and rules: [project-setup.md](skills/subagent-team/references/project-setup.md). When you later adjust the process, the section is updated and the change is recorded in `lessons.md`.

## Development

```bash
npm test          # offline unit tests (fake codex/agy/opencode binaries, fixtures)
npm run check     # frontmatter, links, version sync, reviewer prompt sync, privacy scan
```

Put private terms (project names, internal hosts) in an untracked `.privacy-denylist`, one per line. `npm run check` then fails if any of them appear in the repository. Contributor rules: [AGENTS.md](AGENTS.md).

## Credits

- [agy-staff](https://github.com/keli-wen/agy-staff) by Keli Wen: the agy plugin whose personas and job discipline this repository borrows, and a blueprint for wrapping other worker CLIs.
- [T3 Code](https://github.com/pingdotgg/t3code): its ACP-first provider design and account rules shaped the onboarding guide and the compliance rules.
- [anthropics/skills](https://github.com/anthropics/skills) and the [Agent Skills specification](https://agentskills.io/specification).

## Author

**Justin** · 𝕏 [@interjc](https://x.com/interjc) · [interjc.net](https://interjc.net) · GitHub [@interjc](https://github.com/interjc)

## License

Starting with v0.3.4, this project is licensed under [MIT with Commons Clause v1.0](LICENSE).

- Free use, modification and redistribution are permitted, including use in commercial work, subject to the license terms.
- You may not sell the project or a product or service whose value derives entirely or substantially from its functionality. This includes paid hosting, consulting or support when that condition is met.
- When redistributing the original or modified project, retain the copyright notice, the MIT permission notice and the Commons Clause notice.

This is a source-available license, not an OSI-approved open-source license. Previously released MIT versions remain under MIT; this change does not revoke existing MIT grants. The full license text controls.
