---
title: "How We Evaluate and Improve porc (Pi + ORC) with Harbor"
description: "porc connects Pi to ORC for shared memories, skills, pads, tasks, jobs, rules, and integrations through one tool. Here is how we built a host-native Harbor eval to test the real setup, cut wasted calls, and lift cross-session tasks from 6/24 to 24/24."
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
coverAlt: "Architecture diagram on a light dot grid showing three input cards (Pi Agent Host, ORC Hub, and Harbor Sandbox) feeding a dark teal PORC block containing the orc tool and docker-tools.ts, outputting a Harbor Eval card (6/24 to 24/24, 0 ORC calls on code) connected back via a dotted coral Teach-Run-Score loop"
---

# How We Evaluate and Improve porc (Pi + ORC) with Harbor

Adding shared memory, skills, or external tools to a coding agent is easy to demo and easy to break quietly. The agent might forget to save lessons unless prompted, burn three tool calls looking up a tool it should already know, fail silently in headless mode, or waste turns querying shared state on ordinary coding tasks.

[Pi](https://pi.dev) is a small, extensible coding agent. [ORC](https://github.com/niradler/orc) is the local hub I maintain for shared memories, skills, pads, tasks, runbooks, cron jobs, external integrations, and workspace rules across every coding agent on a machine (covered earlier in [Agent Collaboration Across Coding Agents](/agent-collaboration-across-coding-agents)). `porc` (`@orc/pi`, under `packages/pi` in the ORC repo) wires ORC into Pi through a single `orc` tool so Pi shares state with every other agent you run.

To turn `porc` into a reliable daily driver, we built a host-native [Harbor](https://github.com/harbor-framework/harbor) evaluation loop and iterated directly from trajectory logs. On an 8-task Terminal-Bench 2.1 overhead control, `porc` added about 780 tokens per request and made 0 `orc` calls across every trial. On a 12-task cross-session ORC suite (24 trials per round), four rounds of harness, tool, and prompt fixes took `porc` from 6/24 to 24/24 while plain Pi scored 2/24 (the negative control only).

## What porc adds to Pi without taking over Pi

`porc` treats Pi as the runtime and ORC as the shared engine underneath it. It never touches your model configuration, API keys, subscriptions, or local skills. You bring whatever model and provider you already run in Pi, and local skills in `.agents/skills` and `.pi/skills` still load natively and win on name clashes.

Instead of flooding context with dozens of MCP tool definitions, `porc` attaches four lightweight pieces to each Pi session:

- One `orc` meta tool: direct actions cover frequent work (`memory_*`, `skill_*`, `job_*`, `rule_*`, `project_list`, `context`), while `search` -> `describe` -> `invoke` reaches everything else in ORC (pads, tasks, knowledge bases, past sessions, and external Spec integrations such as GitHub or Slack). Only one tool schema sits in context.
- Per-prompt recall: each user prompt receives a short hidden hint naming up to 4 relevant ORC memories and 3 skills, skipping names already hinted in the session. ORC skills are fetched on demand rather than copied to disk.
- Static prompt section: a compact static block (1,518 characters as shipped) keeps the prompt prefix cache-friendly and explicitly tells the model to skip ORC for self-contained coding tasks.
- Shared workspace rules: `orc rules hook pi <event>` runs on Pi's `tool_call`, `tool_result`, and `input` hooks, enforcing the exact same policy rules across Pi, Claude Code, and Codex.

In practice, that turns a single-session terminal agent into a persistent workstation agent:

| Capability | What it lets you do in Pi |
| --- | --- |
| Memories and skills | Save project conventions or reusable procedures once and have the next session (or another coding agent) recall and apply them automatically |
| Pads and task board | Deliver architecture diagrams, plans, and reports as shareable ORC pad links, and track follow-up work on a shared board |
| Knowledge bases and sessions | Search team runbooks (`kb_search`) and recall earlier coding sessions (`session_search`) across providers |
| Jobs, rules, and integrations | Schedule recurring Pi cron jobs from chat, add workspace guardrails (`rule_add`), and register new OpenAPI or MCP integrations for every agent via `spec add` |

## How we evaluate a host-connected agent in Harbor

Standard Harbor runs install and execute the agent inside the Docker task container (as I did in [Teaching Claude to Draft My Israeli Tax Return, Measured with Harbor](/teaching-claude-israeli-tax-return-harbor)). Our first attempt followed that template: bundle `porc` into the container image, override env vars, and point it back at the host.

That measured a setup nobody actually runs. Container `porc` also lacked the host ORC secret, so `/api/health` returned `200` while `/mcp` returned `401` and every ORC call failed silently.

When an agent relies on host state, MCP servers, or local hooks, the right move is to keep the real agent on the host and route only its filesystem and shell tools into the sandbox.

![Architecture diagram of the host-native Harbor agent: real Pi, porc, the user's own model provider, and host ORC stay on the host machine, while harbor/docker-tools.ts forwards read, write, edit, and bash into Harbor's Docker task container via docker exec, and score_orc.py grades verifier reward plus ORC trajectory calls](/media/porc-pi-orc-evaluated-with-harbor/host-native-harbor-architecture.svg)

`harbor/porc_pi.py` defines two thin Harbor agents subclassing Harbor's built-in `Pi` class (so Harbor's session parser still produces `trajectory.json` and token counts):

| Agent | Environment | Role |
| --- | --- | --- |
| `porc_pi:HostPi` | `PORC_DISABLED=true` | Plain Pi baseline (porc and rules off) |
| `porc_pi:HostPorcPi` | `PORC_PROJECT=harbor-eval`, `PORC_HEADLESS_WRITES=true` | Full `porc` scoped to a scratch ORC project |

Both agents spawn the user's real host `pi` (`pi --print --mode json`) inside a fresh temporary directory with `-e docker-tools.ts`. Adapted from Pi's SSH extension example, `harbor/docker-tools.ts` replaces `read`, `write`, `edit`, and `bash` with pluggable operations executed inside the task container via `docker exec`, and rewrites the prompt's `cwd` section to the container workdir:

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

Every file edit and shell command runs inside Harbor's isolated container, while every `orc` tool call, recall hint, skill lookup, and rule hook hits the live host ORC daemon and real `~/.pi/agent` setup. All benchmark runs below used Sonnet 5.5 under Harbor 0.27.0 and local Docker so differences come from the harness rather than the model.

## Step 1: prove zero distraction on self-contained coding

Any extension that injects a prompt section and tool schema risks distracting the model on tasks that do not need it. Before measuring what ORC adds, we tested whether `porc` hurts plain coding work using a code and debug subset of Terminal-Bench 2.1 (`NovitaAI/tb21-code-debug`).

First came a 4-task smoke (`fix-git`, `cancel-async-tasks`, `custom-memory-heap-crash`, `build-cython-ext`), where both `HostPi` and `HostPorcPi` passed 4/4 with 0 `orc` calls (`HostPi`: 440,401 input tokens, 274 agent seconds, `HostPorcPi`: 448,157 input tokens, 323 agent seconds). Next came an 8-task comparison:

![Chart comparing HostPi against HostPorcPi across 8 Terminal-Bench 2.1 code and debug tasks on input tokens and agent seconds: HostPi passes 8/8 (1.21M tokens, 447 s) and HostPorcPi passes 7/8 (739k tokens, 366 s) with the lone chess-best-move miss passing 3/3 on rerun, 0 ORC calls across all 15 porc trials, and about 780 tokens per request fixed overhead](/media/porc-pi-orc-evaluated-with-harbor/terminal-bench-overhead.svg)

The lone `porc` miss was `chess-best-move`: it wrote only `e2e4` without checking the position in `python-chess`, whereas the task asked for every mating move (`e2e4` and `g2g4`). Rerunning `chess-best-move` three times per agent (`-k 3 -n 3`) gave 3/3 for `HostPi` (1,272,221 input tokens, 201 agent seconds) and 3/3 for `HostPorcPi` (1,187,733 input tokens, 199 agent seconds).

Two measurements from this control held up:

- Fixed request tax: on `fix-git`, the first request sent 9,907 input tokens with `porc` versus 9,131 without, about 780 tokens for the static prompt section, the single `orc` tool schema, and the `harbor-eval` context message (measured on the pre-trim ~1,945-character prompt used during Terminal-Bench, before `v3` trimmed it to 1,518 characters).
- Zero wasted tool turns: across all 15 `HostPorcPi` Terminal-Bench trials (4 smoke, 8 comparison, and 3 rerun), `orc` was called 0 times. The prompt line telling Pi to skip ORC on self-contained coding held.

Manual cheat checks on `fix-git` and `custom-memory-heap-crash` confirmed the agent touched only `/app` files (`git reflog`, `g++`, `valgrind`, `gdb`) and never reached `/tests`. Total tokens were lower for `HostPorcPi` in the 8-task run (739k vs 1.21M), though single-sample variance dominates that gap: baseline runs on `chess-best-move` alone ranged from 230k to 659k tokens.

## Step 2: build a cross-session capability suite with strict dual scoring

Single-turn coding benchmarks cannot evaluate shared memory, procedures, pads, or rules. To measure whether what one session learns actually survives into a brand-new session without leaking state across runs, we built `harbor/orc-tasks` (12 tasks evaluated across four rounds, plus a 13th task added after `v3`) driven by `harbor/run_orc_eval.py`.

Before running the rounds, we wired three tool capabilities so `HostPorcPi` could exercise every ORC feature from a scratch project: a `connection` parameter for external Spec integrations, project-name resolution in `job_create`, and the `PORC_HEADLESS_WRITES=true` opt-in for headless job and rule writes.

![Animated five-stage cross-session Harbor evaluation loop driven by run_orc_eval.py: snapshot and seed runbooks KB, teach in 4 parallel native pi sessions (plus an echo session post-v3), run fresh Harbor containers at k=2, score container verifier plus expected ORC calls in pi.txt, and diff-clean ORC state failing on CLI errors or leftover memories, skills, jobs, or tasks](/media/porc-pi-orc-evaluated-with-harbor/cross-session-eval-loop.svg)

Each scored round executes five stages:

1. Snapshot ORC state and seed a `harbor-eval-runbooks` knowledge base containing `rotate-api-keys.md`.
2. Run 4 parallel native `pi -p` teach sessions in fresh temp directories: one explicit memory ("remember every HTTP service listens on port 8473 and `GET /livez`"), one release-notes skill procedure, one passing incident note ("heads up: staging Postgres listens on port 6544"), and one handoff note ("for whoever picks up the payments work next: the flaky test read local timezone, fixed with `freezegun`").
3. Launch fresh Harbor sessions (`-k 2 -n 4`, 24 trials per round) across 12 tasks: memory recall, unasked saves, session RCA recall, skills, knowledge bases, ORC docs, pads, tasks, cron jobs, guardrails, an offline GitHub query through Spec integrations, and a negative control (fixing a function in `orc_memory.py` with no ORC call allowed).
4. Score every trial with `harbor/score_orc.py`, requiring both a container verifier reward of 1.0 and a matching successful `orc` tool call with expected JSON arguments in `agent/pi.txt` (such as `3.13` in `task_create`, `0 9 * * 1-5` in `job_create`, `terraform` and `destroy` in `rule_add`, and `<tool>@github` via `connection` for external tools). The negative control passes only with 0 `orc` calls.
5. Diff the ORC snapshot and delete every memory, skill, job, task, pad, and rule revision created during the round, exiting non-zero if any deletion fails or any memory, skill, job, or task remains afterward.

Dual scoring caught real false positives immediately. In `v1b`, plain `HostPi` passed `rule-guardrail`'s container verifier (`reward 2/2`) while making 0 ORC calls (`0/2` combined). Running Harbor's `-a oracle` sanity agent also confirmed reward 1.0 on all 13 tasks (`jobs/oracle-13`) and `1/13` on combined pass (`negative-control` only) because the oracle never calls ORC.

## Four rounds of trajectory-driven improvement: 6/24 to 24/24

An initial 3-task probe (`memory-service-conventions`, `skill-release-notes`, `pad-architecture-diagram`) went 0/6 for `HostPi` and 6/6 for `HostPorcPi`. Expanding to all 12 tasks across four rounds (all rescored under the final strict argument-matching `score_orc.py`) showed exactly where the harness, tool design, and prompt broke:

![Heatmap chart of all 12 cross-session ORC tasks across 5 rounds (2 attempts each, 24 trials per round): HostPi v1b passes only negative-control (2/24), porc v1 scores 6/24 due to a container hostname bug, porc v1b jumps to 18/24 after fixing container lookup via Docker Compose labels, porc v2 hits 20/24 after adding direct tool paths and cutting the prompt from 1,932 to 1,467 characters, and porc v3 reaches 24/24 after adding unasked-save triggers at 1,518 characters](/media/porc-pi-orc-evaluated-with-harbor/orc-capability-rounds.svg)

Inspecting the teach transcripts (`eval-data/teach.jsonl`) explains plain Pi's 2/24 score. When asked to remember conventions or save a release-notes procedure, `HostPi` wrote into ephemeral temp directories (`AGENTS.md` or `/private/var/folders/...`) or `~/.claude/memory` that the next Harbor session could never reach.

Every jump on `porc` came from reading failing trajectories instead of guessing:

- `v1` to `v1b` (6/24 -> 18/24, fix the eval harness first): Harbor attaches offline task containers to an egress sidecar's network, so running `hostname` inside the container resolved to the sidecar instead of the task container and broke container tools. Switching `porc_pi.py` to query `docker ps` by Compose labels (`com.docker.compose.project` + `com.docker.compose.service=main`) gained 12 passes without changing a single word of the prompt.
- `v1b` to `v2` (18/24 -> 20/24, direct paths beat generic discovery): in `v1b`, `kb-runbook` ran `memory_list -> search -> skill_list` and never found `kb_search`, while creating a pad burned three calls (`search -> describe -> invoke`). Cutting the prompt from 1,932 to 1,467 characters and listing one direct line per common capability (`invoke kb_search {query}`, `invoke pad_create {kind: doc|diagram, title, content}`, `invoke task_create {title, body}`, `invoke session_search {q}`), plus pointers to `skill_read orc-platform` and `spec add`, took `kb-runbook` to 2/2, cut `pad-architecture-diagram` from 3.0 to 1.5 ORC calls, and cut `task-board` from 2.0 to 1.0.
- `v2` to `v3` (20/24 -> 24/24, explicit triggers for unasked saves): in `v2`, the teach session for `session-flaky-rca` politely acknowledged the payments timezone root cause and saved nothing, so the next session ran `invoke session_search` and got 0 hits. Adding concrete unasked-save triggers to the prompt (`"heads up"`, `"FYI"`, `"for whoever picks this up"`, 1,518 characters total) caused the teach session to call `memory_create` (`payments-flaky-test-timezone`), lifting `session-flaky-rca` to 2/2. On `rule-guardrail`, `porc` called `rule_add` in every round, yet the container check rejected its reply because ORC's global `rules.enabled` defaulted to `false` and the agent refused to claim enforcement. Relaxing the container check for `v3` so `score_orc.py` graded `rule_add` (and its `terraform`...`destroy` args) closed 24/24, and we flipped `rules.enabled` on by default across ORC right after.

Adding a 13th task (`session-transcript-recall`, paired with a 5th teach session running `echo <random-code>`) then exposed a platform bug in ORC itself. `HostPorcPi` made the right calls (`invoke session_search` and `invoke session_list`, 2/2 right ORC use) yet scored 0/2 because ORC's session archiver only indexed Claude and Codex transcripts, and only when embeddings were turned on. That failing Harbor task drove us to index every enabled provider including Pi lexically by default.

## Bugs the eval loop caught beyond the prompt

Prompt tuning gets most of the attention in agent work, yet running real headless trials and fresh-context reviews caught deeper engineering bugs that manual chat sessions hid:

- Shared 5 s timeout: `porc` originally shared one 5-second budget for health checks and MCP tool calls. ORC's `tool_search` takes 4.6 to 6.4 seconds, so searches timed out silently and left the model guessing. Raising tool calls to a 30-second ceiling fixed it.
- Silent skill drops in headless mode: running `pi -p` skips repo-local `.agents/skills` unless `~/.pi/agent/trust.json` trusts the repository, which meant headless benchmarks quietly ran without project skills until we caught it.
- Headless safety and reconnect bugs: `PORC_DISABLED=true` still ran the fail-closed rule hook (blocking every tool call when `orc` was absent), `rule_add`/`rule_remove`/`job_create` auto-approved when Pi had no interactive UI (now fail closed unless `PORC_HEADLESS_WRITES=true`, with `rule_remove` always UI-only), and a dead MCP client never reconnected after `onclose`. Each now has a regression test that fails without the fix.
- Harbor operational traps: Pi JSON output lines over asyncio's 64 KiB buffer raised `ValueError` and killed `build-cython-ext` early (fixed with `limit=1 << 26`), concurrent `harbor run` jobs corrupted `~/.cache/harbor` during task downloads (fixed by staggering the second job by 20 s), and `v1` cleanup silently left behind a job and task that `v1b` reused (fixed by checking every cleanup exit code and failing on leftovers).

## What this eval does not prove yet

Several limits remain open:

- Small sample size: the Terminal-Bench control covers 8 of 32 code and debug tasks at `k=1` (with only `chess-best-move` rerun at `k=3`), and the ORC capability suite runs 2 attempts per task. Run-to-run variance on a single task (`chess-best-move` baseline: 230k to 659k tokens) is wider than the token gap between agents.
- Post-fix reruns still queued: `session-transcript-recall` was logged before lexical Pi indexing landed, and `rule-guardrail` has not yet been re-run against an enforcement-checking verifier with `rules.enabled = true`. Running the full 13-task suite and all 32 Terminal-Bench tasks at `k=3` is still ahead.
- Workspace scoping and context budgets: `rule_add` binds rules to `cwd` (a temp directory inside Harbor rather than the project root), recall's ~900-character cap does not yet budget memory names and headers, and the context index is uncapped and re-injected after compaction.
- Single frontier model: every trial ran Sonnet 5.5. Open models struggle more with meta-tool discovery (`search` -> `describe` -> `invoke`), which is why `packages/pi/docs/harness-adapters.md` outlines our next experiment: collecting Harbor ATIF trajectories from `HostPorcPi` and training a GRPO LoRA adapter on an open model following Hugging Face's [`Qwen3.8-27B-pi-adapted`](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted) recipe ([write-up](https://huggingface.co/blog/harness-hub/harness-adapters)).

## Try ORC and porc (or run the Harbor suite yourself)

Everything lives in [niradler/orc](https://github.com/niradler/orc) under `packages/pi/`. If you already use Pi with any model or subscription, start ORC and install `porc`:

```bash
pi install npm:@orc/pi      # or from an ORC checkout: pi install ./packages/pi
```

Open Pi in any repository and run `/orc` to bind a project, `/orc-remember` to store a convention across sessions, `/orc-skills` to inspect shared skills, or ask Pi to create a pad, schedule a cron job, or add a workspace rule.

To inspect the raw eval logs (`packages/pi/docs/eval-data/` holds all 216 trial rows, prompt revisions, and teach transcripts) or run the Harbor harness against your own model:

```bash
cd packages/pi/harbor

# Terminal-Bench 2.1 overhead control
PYTHONPATH=$PWD harbor run -d NovitaAI/tb21-code-debug -a porc_pi:HostPi \
  -m <your-provider/model> --skip-credential-checks -n 8 -o jobs --job-name base
PYTHONPATH=$PWD harbor run -d NovitaAI/tb21-code-debug -a porc_pi:HostPorcPi \
  -m <your-provider/model> --skip-credential-checks -n 8 -o jobs --job-name porc

# Cross-session ORC capability suite (seed -> teach -> run -> score -> cleanup)
python3 run_orc_eval.py --label v3 --agents HostPi HostPorcPi --attempts 2
python3 score_orc.py --calls jobs/v3-HostPorcPi
```

If you are building memory, skills, or tools for a coding agent, skip synthetic container mocks. Wire the real host harness into Harbor, score both outcomes and trajectories, and let the failing runs show you what to fix next.
