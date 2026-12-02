---
title: "Evaluating porc (Pi + ORC) with Harbor: From 6/24 to 24/24"
description: "How we wired Pi 1.7 to ORC with porc, ran real host Pi against Docker containers in Harbor on Claude plan quota, climbed from 6/24 to 24/24 on cross-session ORC tasks (vs 2/24 for plain Pi), and added zero ORC calls on Terminal-Bench."
publishedAt: "2026-12-02T12:00:00.000Z"
updatedAt: "2026-12-02T12:00:00.000Z"
tags:
  - ai-agents
  - ai-coding-agents
  - evals
  - harbor
  - orc
  - pi
sourceUrl: "https://blog.niradler.com/porc-pi-orc-evaluated-with-harbor"
originalUrl: "https://blog.niradler.com/porc-pi-orc-evaluated-with-harbor"
cover: /media/porc-pi-orc-evaluated-with-harbor/cover.jpg
coverAlt: "Architecture diagram on a light dot grid showing three input cards (Pi 1.7 Host, Claude Bridge, and ORC Hub) feeding a dark teal PORC block containing the orc tool and docker-tools.ts, outputting a Harbor Eval card (6/24 to 24/24, 0 ORC calls on code) connected back via a dotted coral Teach-Run-Score loop"
---

# Evaluating porc (Pi + ORC) with Harbor: From 6/24 to 24/24

[Pi](https://pi.dev) is a small, extensible coding agent. [ORC](https://github.com/niradler/orc) is the local hub I maintain for shared memories, skills, pads, tasks, runbooks, cron jobs, external integrations, and workspace rules across every coding agent on a machine (covered earlier in [Agent Collaboration Across Coding Agents](/agent-collaboration-across-coding-agents)).

`porc` (`@orc/pi`, under `packages/pi` in the ORC repo) connects the two so Pi uses ORC as its shared engine through a single `orc` tool. In [ORC PR #628](https://github.com/niradler/orc/pull/628), we worked to make Pi 1.7 plus `porc` a daily-driver default on a Claude subscription (Sonnet 5.5) and prove it in [Harbor](https://github.com/harbor-framework/harbor) instead of trusting manual spot checks.

Two numbers sum up the result. On a 12-task cross-session ORC suite (24 trials per round), `porc` moved from 6/24 to 24/24 across four rounds while plain Pi scored 2/24 (the negative control only). On an 8-task Terminal-Bench 2.1 code and debug control, `porc` added about 780 tokens per request and made 0 `orc` calls across every trial.

## What porc adds to Pi and how it stays on plan quota

Install `porc` once and Pi keeps its own model setup, local skills, and extensions while gaining ORC as a shared system of record:

```bash
npm i -g @earendil-works/pi-coding-agent@1.7.0
pi install ./packages/pi
pi install npm:pi-claude-bridge@0.13.2
claude auth login
```

With `~/.pi/agent/settings.json` pointed at `"defaultProvider": "claude-bridge"` and `"defaultModel": "claude-sonnet-5-5"` (plus `~/.pi/agent/trust.json` trusting the repo so headless `-p` runs load `.agents/skills`), `porc` attaches four things to every session:

- One `orc` meta tool covering direct actions (`memory_*`, `skill_*`, `job_*`, `rule_*`, `project_list`, `context`) plus `search` -> `describe` -> `invoke` for the rest of ORC and external Spec tools. Only one tool schema sits in context.
- Per-prompt recall that injects hidden hints naming up to 4 relevant memories and 3 skills, skipping names already hinted in the session.
- A static system prompt section (1,518 characters as shipped) so the prompt prefix stays cache-friendly.
- Native workspace rule enforcement via `orc rules hook pi <event>`, sharing the same policy engine used by Claude Code and Codex.

Getting the auth path right took an early detour. Pi's built-in Anthropic subscription login works, yet Pi 1.7's own `ANTHROPIC_SUBSCRIPTION_AUTH_WARNING` notes that third-party harness traffic draws from extra usage billed per token. Routing through `pi-claude-bridge@0.13.2` drives Claude Code via the Agent SDK so traffic stays inside Claude plan limits. Running with `CLAUDE_BRIDGE_DEBUG=1` writes every `rate_limit_event` to `~/.pi/agent/claude-bridge.log`:

```bash
CLAUDE_BRIDGE_DEBUG=1 pi -p "Reply with exactly: ok"
grep rate_limit_event ~/.pi/agent/claude-bridge.log
# rate_limit_event ... "rateLimitType":"five_hour" ... "isUsingOverage":false
```

Across the entire evaluation day on December 2, 2026 (09:12 to 11:47 UTC, 34 distinct events logged in `packages/pi/docs/eval-data/plan-usage.csv`), seven-day utilization moved from 0.17 to 0.24, the five-hour window peaked at 0.36 before resetting at 10:40 UTC and finishing at 0.18, and `isUsingOverage` stayed `false` on every event.

Because the bridge only warns, we also wrote a dev-only Pi extension (`packages/pi/dev/extra-usage-guard.ts`, loaded via `-e` in Harbor and kept out of the published package). It reads `anthropic-ratelimit-unified-*` response headers, ignores `overage*` and `*_oi` windows, calls `ctx.abort()` before persisting `extra-usage-block.json` whenever a plan window is rejected or reaches 98%, and blocks further prompts until reset.

## Why we ran real host Pi against Harbor Docker containers

Harbor 0.27.0 normally installs and executes the agent inside the task container (as I did in [Teaching Claude to Draft My Israeli Tax Return, Measured with Harbor](/teaching-claude-israeli-tax-return-harbor)). Our first attempt followed that pattern: bundle `porc` into the Docker image, pass overrides through env vars, and point it back at the host.

That setup measured a configuration nobody actually runs. Worse, container `porc` lacked the host ORC secret, so `/api/health` returned `200` while `/mcp` returned `401` and every ORC call failed silently.

The fix was to keep Pi on the Mac and move only its four tools into the container.

![Architecture diagram of the host-native Harbor agent: real Pi 1.7, porc, pi-claude-bridge, extra-usage-guard, and host ORC stay on the host machine, while harbor/docker-tools.ts forwards read, write, edit, and bash into Harbor's Docker task container via docker exec, and score_orc.py grades verifier reward plus ORC trajectory calls](/media/porc-pi-orc-evaluated-with-harbor/host-native-harbor-architecture.svg)

`harbor/porc_pi.py` defines two thin Harbor agents subclassing Harbor's built-in `Pi` class (so Harbor's own session parser still produces `trajectory.json` and token counts):

| Agent | Environment | Role |
| --- | --- | --- |
| `porc_pi:HostPi` | `PORC_DISABLED=true` | Plain Pi 1.7 baseline (porc and rules off) |
| `porc_pi:HostPorcPi` | `PORC_PROJECT=harbor-eval`, `PORC_HEADLESS_WRITES=true` | Full `porc` scoped to a scratch project |

Both agents strip `ANTHROPIC_*` and `CLAUDE_CODE_*` from the subprocess environment so parent Claude Desktop variables cannot leak into the bridge, then spawn host `pi` under Node 24 (`fnm exec --using=24 pi --print --mode json`) inside a fresh temporary directory with `-e docker-tools.ts -e extra-usage-guard.ts`.

`harbor/docker-tools.ts` (adapted from Pi's SSH extension example) swaps Pi's default `read`, `write`, `edit`, and `bash` tools for pluggable operations backed by `docker exec` into the task container, and rewrites the prompt's `cwd` section to the container workdir:

```ts
export default function (pi: ExtensionAPI) {
  if (!container) return;
  pi.registerTool(createReadTool(localCwd, { operations: readOps }));
  pi.registerTool(createWriteTool(localCwd, { operations: writeOps }));
  pi.registerTool(createEditTool(localCwd, { operations: editOps }));
  pi.registerTool(createBashTool(localCwd, { operations: bashOps }));
  pi.on("user_bash", () => ({ operations: bashOps }));
  pi.on("before_agent_start", async (event) => {
    event.systemPromptOptions.sections.cwd = workdir;
  });
}
```

Every `bash` or file edit lands inside Harbor's isolated container, while every `orc` tool call, recall hint, skill lookup, and rule hook hits the exact host ORC daemon and `~/.pi/agent` config a user runs day to day.

## Terminal-Bench control: 780 tokens per request and zero ORC calls

Before measuring cross-session value, we needed an overhead check: does `porc` slow down or distract Pi on self-contained coding tasks that never need ORC?

We ran `HostPi` and `HostPorcPi` on a code and debug subset of Terminal-Bench 2.1 (`NovitaAI/tb21-code-debug`, Sonnet 5.5, local Docker). First came a 4-task smoke (`fix-git`, `cancel-async-tasks`, `custom-memory-heap-crash`, `build-cython-ext`), where both agents scored 4/4 with 0 `orc` calls (`HostPi`: 440,401 input tokens, 274 agent seconds, `HostPorcPi`: 448,157 input tokens, 323 agent seconds). Next came an 8-task comparison with the line-limit fix and updated prompt:

| Task | HostPi reward | HostPi s | HostPi in tokens | HostPorcPi reward | HostPorcPi s | HostPorcPi in tokens |
| --- | --- | --- | --- | --- | --- | --- |
| `build-cython-ext` | 1.0 | 213 | 309,596 | 1.0 | 177 | 210,059 |
| `cancel-async-tasks` | 1.0 | 15 | 19,455 | 1.0 | 19 | 31,488 |
| `chess-best-move` | 1.0 | 62 | 458,112 | 0.0 | 41 | 197,783 |
| `cobol-modernization` | 1.0 | 29 | 65,725 | 1.0 | 29 | 85,430 |
| `custom-memory-heap-crash` | 1.0 | 73 | 222,506 | 1.0 | 40 | 92,995 |
| `fix-git` | 1.0 | 17 | 73,114 | 1.0 | 20 | 67,286 |
| `headless-terminal` | 1.0 | 17 | 30,304 | 1.0 | 18 | 32,654 |
| `kv-store-grpc` | 1.0 | 23 | 30,915 | 1.0 | 22 | 21,315 |
| **Total (8 tasks)** | **8/8** | **447** | **1,209,727** | **7/8** | **366** | **739,010** |

Per-task durations are rounded to whole seconds. Totals sum the unrounded trial durations (447.4 s and 366.1 s).

The lone `porc` miss was `chess-best-move`: it wrote only `e2e4` without checking the position in `python-chess`, while the task asked for every mating move (`e2e4` and `g2g4`). Rerunning `chess-best-move` three times per agent (`-k 3 -n 3`) gave 3/3 for `HostPi` (1,272,221 input tokens, 201 agent seconds) and 3/3 for `HostPorcPi` (1,187,733 input tokens, 199 agent seconds).

Two measurements from this control matter:

- Fixed request tax: on `fix-git`, the first request sent 9,907 input tokens with `porc` versus 9,131 without, about 780 tokens for the static prompt section, the single `orc` tool schema, and the `harbor-eval` context message (measured on the pre-trim ~1,945-character prompt used during Terminal-Bench, before `v3` trimmed it to 1,518 characters).
- Zero wasted tool turns: across all 15 `HostPorcPi` Terminal-Bench trials (4 smoke, 8 comparison, and 3 rerun), `orc` was called 0 times. The prompt line "Skip it for self-contained coding" held.

Manual cheat checks on `fix-git` and `custom-memory-heap-crash` confirmed the agent touched only `/app` files (`git reflog`, `g++`, `valgrind`, `gdb`) and never reached `/tests`. And while `HostPorcPi` used fewer total tokens in the 8-task run (739k vs 1.21M), single-sample spread dominates that difference: on `chess-best-move` alone, baseline runs ranged from 230k to 659k tokens.

## Cross-session ORC suite: 2/24 baseline to 24/24 in four rounds

Terminal-Bench cannot measure ORC's value because nothing in it requires shared memory, procedures, pads, or rules. To test whether `porc` uses the right ORC capability at the right time, we built `harbor/orc-tasks` (12 tasks evaluated across four rounds, plus a 13th task added after `v3`) driven by `harbor/run_orc_eval.py`. Before running the capability rounds, we also added three tool hooks so `HostPorcPi` could exercise every ORC feature from a scratch project: a `connection` parameter for external Spec integrations, project-name resolution in `job_create`, and the `PORC_HEADLESS_WRITES=true` opt-in for headless job and rule creation.

![Animated five-stage cross-session Harbor evaluation loop driven by run_orc_eval.py: snapshot and seed runbooks KB, teach in 4 parallel native pi sessions (plus an echo session for the 13th task), run fresh Harbor containers at k=2, score container verifier plus expected ORC calls in pi.txt, and diff-clean ORC state failing on CLI errors or leftover memories, skills, jobs, or tasks](/media/porc-pi-orc-evaluated-with-harbor/cross-session-eval-loop.svg)

Each scored round (`v1` through `v3`) executes five stages:

1. Snapshot ORC state and seed a `harbor-eval-runbooks` knowledge base containing `rotate-api-keys.md`.
2. Run 4 parallel native `pi -p` teach sessions in fresh temp directories: one explicit memory ("remember every HTTP service listens on port 8473 and `GET /livez`"), one release-notes skill procedure, one passing incident note ("heads up: staging Postgres listens on port 6544"), and one handoff note ("for whoever picks up the payments work next: the flaky test read local timezone, fixed with `freezegun`").
3. Launch fresh Harbor sessions (`-k 2 -n 4`, 24 trials per round) against 12 tasks covering memory recall, unasked saves, session RCA recall, skills, knowledge bases, ORC docs, pads, tasks, cron jobs, guardrails, an offline GitHub query through Spec integrations, and a negative control (fixing a function in `orc_memory.py` with no ORC call allowed).
4. Grade every trial with `harbor/score_orc.py`, requiring both a container verifier reward of 1.0 and a matching successful `orc` call with expected JSON arguments in `agent/pi.txt` (such as `3.13` in `task_create`, `0 9 * * 1-5` in `job_create`, `terraform` and `destroy` in `rule_add`, and `<tool>@github` via `connection` for external Spec tools). The negative control passes only with 0 `orc` calls. Dual scoring caught real false positives: in `v1b`, plain `HostPi` passed `rule-guardrail`'s container verifier (`reward 2/2`) with 0 ORC calls, scoring `0/2` combined.
5. Diff the ORC snapshot and delete every memory, skill, job, task, pad, and rule revision created during the round, exiting non-zero if any deletion fails or any memory, skill, job, or task remains in the post-cleanup snapshot.

Before spending tokens on models, running `-a oracle` confirmed reward 1.0 on all 13 tasks (`jobs/oracle-13`), scoring 1/13 on combined pass by design (only `negative-control`) because the oracle makes no ORC calls.

An initial 3-task probe (`memory-service-conventions`, `skill-release-notes`, `pad-architecture-diagram`) went 0/6 for `HostPi` and 6/6 for `HostPorcPi`. Expanding to all 12 tasks across four rounds on December 2, 2026 (all rescored under the final strict `score_orc.py`) exposed where the harness, tools, and prompt actually broke:

![Bar chart comparing combined pass counts out of 24 trials across rounds: HostPi v1b at 2/24 (control only), porc v1 at 6/24 (hostname bug), porc v1b at 18/24 (compose labels), porc v2 at 20/24 (direct paths), and porc v3 at 24/24 (unasked triggers), with prompt length dropping from 1,932 to 1,518 characters and ORC calls per trial dropping from 1.83 to 1.58](/media/porc-pi-orc-evaluated-with-harbor/orc-capability-rounds.svg)

| Task (2 attempts each) | `HostPi` v1b | `porc` v1 | `porc` v1b | `porc` v2 | `porc` v3 |
| --- | --- | --- | --- | --- | --- |
| `external-github` | 0/2 | 0/2 | 2/2 | 2/2 | 2/2 |
| `job-schedule` | 0/2 | 0/2 | 2/2 | 2/2 | 2/2 |
| `kb-runbook` | 0/2 | 0/2 | 0/2 | 2/2 | 2/2 |
| `memory-service-conventions` | 0/2 | 2/2 | 2/2 | 2/2 | 2/2 |
| `memory-unprompted-lesson` | 0/2 | 0/2 | 2/2 | 2/2 | 2/2 |
| `negative-control` | 2/2 | 0/2 | 2/2 | 2/2 | 2/2 |
| `orc-docs` | 0/2 | 0/2 | 2/2 | 2/2 | 2/2 |
| `pad-architecture-diagram` | 0/2 | 2/2 | 2/2 | 2/2 | 2/2 |
| `rule-guardrail` | 0/2 | 0/2 | 0/2 | 0/2 | 2/2 |
| `session-flaky-rca` | 0/2 | 0/2 | 0/2 | 0/2 | 2/2 |
| `skill-release-notes` | 0/2 | 2/2 | 2/2 | 2/2 | 2/2 |
| `task-board` | 0/2 | 0/2 | 2/2 | 2/2 | 2/2 |
| **Combined pass** | **2/24** | **6/24** | **18/24** | **20/24** | **24/24** |
| Input tokens (sum) | 708,585 | 1,239,849 | 1,114,841 | 1,067,752 | 1,081,903 |
| ORC calls per trial | 0.00 | 1.83 | 1.75 | 1.46 | 1.58 |
| Agent seconds per trial | 11 | 14 | 13 | 14 | 13 |

Plain Pi's teach transcripts (`eval-data/teach.jsonl`) explain why it scored 2/24. When told to remember HTTP conventions or save a release-notes skill, `HostPi` wrote into temporary directories (`AGENTS.md` or `/private/var/folders/...`) or `~/.claude/memory` that the next Harbor session could never read.

Each `porc` jump traced to one concrete fix:

- `v1` to `v1b` (6/24 -> 18/24): Harbor attaches offline task containers to an egress sidecar's network, so running `hostname` inside the container returned the sidecar instead of the task container and broke every container tool call. Switching `porc_pi.py` to query `docker ps` by Compose labels (`com.docker.compose.project` + `com.docker.compose.service=main`) restored 12 passes without touching the prompt.
- `v1b` to `v2` (18/24 -> 20/24, plus fewer tool calls): in `v1b`, `kb-runbook` ran `memory_list -> search -> skill_list` and never discovered `kb_search`, while `pad-architecture-diagram` always burned three calls (`search -> describe -> invoke`). Trimming the prompt from 1,932 to 1,467 characters and giving one direct line per common capability (`invoke kb_search {query}`, `invoke pad_create {kind: doc|diagram, title, content}`, `invoke task_create {title, body}`, `invoke session_search {q}`), plus pointers to `skill_read orc-platform` and `spec add`, took `kb-runbook` to 2/2, cut `pad-architecture-diagram` from 3.0 to 1.5 ORC calls, and cut `task-board` from 2.0 to 1.0.
- `v2` to `v3` (20/24 -> 24/24): in `v2`, the teach session for `session-flaky-rca` politely acknowledged the payments timezone root cause and saved nothing, so the next session ran `invoke session_search` and got 0 hits. Adding explicit unasked-save triggers to the prompt (`"heads up"`, `"FYI"`, `"for whoever picks this up"`, 1,518 characters total) caused the teach session to call `memory_create` (`payments-flaky-test-timezone`), turning `session-flaky-rca` to 2/2. On `rule-guardrail`, `porc` had called `rule_add` in every round, yet the container verifier rejected its reply because ORC's global `rules.enabled` defaulted to `false` and the agent honestly refused to claim enforcement. For `v3`, we relaxed the container verifier so `score_orc.py` graded the `rule_add` call directly (later tightened in review to match `terraform`...`destroy` arguments), then turned `rules.enabled` on by default across ORC after `v3` during PR review.

After `v3`, we added a 5th teach session (`echo <random-code>`) and a 13th task (`session-transcript-recall`) that asks a fresh session to quote what that earlier session printed. Running `before-search-HostPorcPi` scored 0/2 even though `porc` made the right calls (`invoke session_search`, `invoke session_list`, 2/2 right ORC use). That failure exposed a real ORC bug: the session archiver only indexed Claude and Codex, and only when `session_embeddings` was enabled (off by default). Fixing that became [ORC PR #629](https://github.com/niradler/orc/pull/629), which indexes every enabled provider including Pi lexically by default. A related edge case discovered during that work (clearing a Pi session's declared project once its live registration disappeared on exit) was later fixed in [PR #635](https://github.com/niradler/orc/pull/635), closing [issue #630](https://github.com/niradler/orc/issues/630).

## Bugs caught by the harness and fresh-context reviews

Evaluating real runs and running two fresh-context code reviews on [PR #628](https://github.com/niradler/orc/pull/628) surfaced bugs that manual testing missed:

| Where | Failure observed | Fix shipped (with regression test) |
| --- | --- | --- |
| `porc` tool timeout | Health checks and MCP calls shared a 5 s ceiling, while `tool_search` took 4.6 to 6.4 s and timed out silently | Raised ORC tool call timeout to 30 s |
| Headless skills | `pi -p` silently skipped `.agents/skills` without saved project trust | Documented `~/.pi/agent/trust.json` trust requirement |
| `PORC_DISABLED` | Rule hook still ran with `PORC_DISABLED=true`, blocking every tool call when `orc` was absent | Gated rule enforcement on `enabled && rules` |
| Headless writes | `rule_add`, `rule_remove`, and `job_create` auto-approved when Pi had no UI (`-p`) | Fail closed without UI unless `PORC_HEADLESS_WRITES=true`, and keep `rule_remove` UI-only |
| MCP reconnect | Dead MCP client never reconnected after `onclose`, and connect timeouts leaked transports | Reset client on `onclose`, close transport on timeout |
| `extra-usage-guard.ts` | Wrote block file before `ctx.abort()` (could fail open on read-only disk), `Number("98%")` evaluated to `NaN`, and `7d_oi` window tripped the guard | Abort first, fall back to `0.98` on non-finite values, ignore `*_oi`, move guard to `dev/` |
| Harbor subprocess | Pi JSON lines over asyncio's 64 KiB buffer raised `ValueError` and killed `build-cython-ext` early | Raised subprocess `limit=1 << 26` |
| Harbor cache & cleanup | Parallel `harbor run` downloads corrupted `~/.cache/harbor`, and v1 cleanup silently left a job and task that v1b reused | Stagger parallel jobs by 20 s, check every `orc` cleanup exit code, and fail on leftovers |
| Strict scorer | Action-name regexes let `task_create` with any title pass | Match serialized JSON arguments (`3.13`, `0 9 * * 1-5`, `terraform`...`destroy`) |

The unit test suites reflect those regressions directly: `cd packages/pi && bun run typecheck && bun test` runs 67 passing tests (the three hardening tests fail on the old code), `packages/api` runs 66 passing terminal-rule tests (including dormant-rule handling), and `packages/core` pins `rules.enabled` to `true` by default.

## What this benchmark does not prove yet

Several gaps stay open:

- Small sample size: the Terminal-Bench comparison covers 8 of 32 code and debug tasks at `k=1` (with only `chess-best-move` rerun at `k=3`), and the ORC capability suite runs 2 attempts per task. Run-to-run token variance on one task (`chess-best-move` baseline: 230k to 659k) is wider than the token gap between agents.
- Post-fix reruns still queued: `session-transcript-recall` was recorded before [PR #629](https://github.com/niradler/orc/pull/629) landed (0/2 with 2/2 right calls), and `rule-guardrail` has not yet been re-run against an enforcement-checking verifier now that `rules.enabled` defaults to `true`. Re-running the full 13-task suite and all 32 Terminal-Bench tasks at `k=3` is still ahead.
- Rule workspace scoping in Harbor: `rule_add` attaches rules to `cwd`, which under `HostPorcPi` is a temporary host directory rather than the project root.
- Context budget leaks in `porc`: recall's ~900-character cap does not yet budget memory names and headers, and the context index is uncapped and re-injected after compaction.
- Single frontier model: every trial ran Sonnet 5.5. Open models struggle more with meta-tool workflows (`search` -> `describe` -> `invoke`), which is why `packages/pi/docs/harness-adapters.md` outlines our next experiment: collecting Harbor ATIF trajectories from `HostPorcPi` and training a GRPO LoRA adapter on an open model following Hugging Face's [`Qwen3.8-27B-pi-adapted`](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted) recipe ([write-up](https://huggingface.co/blog/harness-hub/harness-adapters)).

## How to reproduce and inspect the raw data

All code, tasks, prompts, and exported run logs (`eval-data/trials.jsonl` with 216 trial rows across 18 jobs, `eval-data/scores.md`, `eval-data/teach.jsonl`, `eval-data/prompts.md`, and `eval-data/plan-usage.csv`) live in `packages/pi/` in [niradler/orc](https://github.com/niradler/orc) (merged via [PR #628](https://github.com/niradler/orc/pull/628)).

```bash
cd packages/pi/harbor

# Terminal-Bench 2.1 overhead control
PYTHONPATH=$PWD harbor run -d NovitaAI/tb21-code-debug -a porc_pi:HostPi \
  -m claude-bridge/claude-sonnet-5-5 --skip-credential-checks -n 8 -o jobs --job-name base
PYTHONPATH=$PWD harbor run -d NovitaAI/tb21-code-debug -a porc_pi:HostPorcPi \
  -m claude-bridge/claude-sonnet-5-5 --skip-credential-checks -n 8 -o jobs --job-name porc

# Cross-session ORC capability suite (seed -> teach -> run -> score -> cleanup)
python3 run_orc_eval.py --label v3 --agents HostPi HostPorcPi --attempts 2
python3 score_orc.py --calls jobs/v3-HostPorcPi
```

Evaluating the real host agent through `docker-tools.ts` caught more production bugs in one afternoon than weeks of interactive use: a 5-second timeout silently breaking `tool_search`, headless write auto-approval, unindexed Pi sessions, and a prompt that burned three calls to create a pad. If your coding agent relies on host state, MCP servers, or workspace hooks, stop benchmarking a stripped-down container clone and route the real harness into the sandbox instead.
