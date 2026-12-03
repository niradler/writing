---
title: "Fine-Tuning a Pi Harness Adapter for porc with RL"
description: "Stacking two-stage GSPO reinforcement learning on top of Hugging Face's Pi harness adapter lifts Qwen3.8-27B on porc-bench from 67.1% to 80.7% pass rate and from 24 to 37 tasks solved on all 5 attempts, after catching a silent seed bug and a group std-normalization trap."
publishedAt: "2026-12-03T12:00:00.000Z"
updatedAt: "2026-12-03T12:00:00.000Z"
tags:
  - ai-agents
  - ai-coding-agents
  - post-training
  - rl
  - orc
  - pi
sourceUrl: "https://blog.niradler.com/fine-tuning-a-pi-harness-adapter-for-porc"
originalUrl: "https://blog.niradler.com/fine-tuning-a-pi-harness-adapter-for-porc"
cover: /media/fine-tuning-a-pi-harness-adapter-for-porc/cover.jpg
coverAlt: "Architecture diagram on a light dot grid showing three input cards (Qwen3.8-27B + Pi Adapter, 227 porc RL tasks, and ORC + Pi container) feeding a dark teal PI-PORC ADAPTER block labeled GSPO LoRA r96 and Mean-Centred RL, outputting a PORC-BENCH (56x5) card (67.1% to 80.7%, 37/56 solved 5/5) connected back via a dotted coral Stage 1 Pass-Only to Stage 2 Token Tie-Break loop"
---

# Fine-Tuning a Pi Harness Adapter for porc with RL

In [How We Evaluate and Improve porc (Pi + ORC) with Harbor](/porc-pi-orc-evaluated-with-harbor), prompt tuning and harness fixes took a frontier model from `6/24` to `24/24` on cross-session ORC tasks. That still left the harder question for smaller open models: can a 27B model learn to check shared memories, follow stored procedures, and write back workspace state reliably without a long prompt doing all the work?

Hugging Face's [Harness Adapters at Scale](https://huggingface.co/blog/harness-adapters-at-scale) gave a clean starting point. Their team trained a specialist LoRA for [Pi](https://pi.dev) ([`harness-hub/Qwen3.8-27B-pi-adapted`](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted)) directly inside the Pi harness, lifting `Qwen/Qwen3.8-27B` on SWE-bench Pro and Terminal-Bench 2.1 while cutting tool calls in half. I stacked two-stage GSPO reinforcement learning on top of that Pi adapter inside containerized `porc` environments and published the resulting adapter as [`niradler/Qwen3.8-27B-pi-porc`](https://huggingface.co/niradler/Qwen3.8-27B-pi-porc).

On a 56-task benchmark across 15 task families (5 attempts per task, 280 trials per arm, thinking off), the adapter lifted `porc` pass rate from **67.1% to 80.7%** (+13.6 points, paired bootstrap 95% CI `[+7.5, +20.0]`). Consistency moved even faster than the average: tasks solved on all 5 attempts rose from **24 to 37**, while inconsistent mixed-outcome tasks dropped from **23 to 15**. Getting there took fixing two real traps that would have ruined the run if I had only watched the aggregate curve.

## Why stack RL on top of the Pi harness adapter

Starting from [`harness-hub/Qwen3.8-27B-pi-adapted`](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted) (`LoRA r=32 / alpha=64`) instead of base `Qwen/Qwen3.8-27B` saved me from re-teaching basic coding-agent habits. That adapter already knows Pi's `read`, `write`, `edit`, and `bash` tools, runs cleanly with thinking off, and solves coding tasks without meandering.

When I added `porc` (`@orc/pi`) on top of the Pi adapter, the extension alone delivered a huge jump: across 56 tasks, pass rate rose from `11.4%` without `porc` to `67.1%` with `porc`. Even with that jump, the baseline model missed a third of all attempts and only passed all 5 attempts on 24 of 56 tasks.

The gaps clustered around multi-step shared state. Reading a short team convention from memory already sat at `97%`, and creating jobs, skills, or pads was already at `100%`. Following a multi-step procedure stored in an ORC task sat at `13%`, following a procedure in a knowledge base sat at `60%`, following one in a pad sat at `0%`, and writing a guardrail rule sat at `60%`. That is the exact gap an extension-specific harness adapter should close.

## Building a 56-task eval bench and 227 disjoint training tasks

Every rollout runs the real harness inside an isolated Docker container: `pi 1.7.0`, the built `porc` extension connected to a live `ORC v0.1.75` daemon over HTTP MCP, and a non-root `agent` user. Before Pi starts, the entrypoint seeds the task's workspace files and ORC state, deletes the temporary seed folder, and locks `/tests` away from the agent. After Pi exits, an end-state grader checks files, simulated app records, and ORC objects, returning a binary `0` or `1` with no partial credit.

![Containerized RL rollout loop and two-stage GSPO training schedule: starting from Qwen3.8-27B plus the Pi adapter, each rollout runs Pi 1.7.0, porc, and a live ORC v0.1.75 daemon inside an isolated container and grades only the final state, running 21 pass-only RL steps on 207 tasks in Stage 1 and resuming for 3 mean-centred RL steps with a token tie-break on the fixed, 295/295-audited 227-task set in Stage 2, with all headline scores re-measured on the fixed 56-task bench](/media/fine-tuning-a-pi-harness-adapter-for-porc/rl-rollout-loop.svg)

To test real procedure following alongside ORC primitives, I combined hand-templated workspace tasks with offline business-app reconciliation workflows adapted from [`harness-hub/automation-adapter-envs`](https://huggingface.co/datasets/harness-hub/automation-adapter-envs) (simulated CRM, payroll, order, dispatch, and invoicing apps). In each procedure task, the prompt strips out the rules and points the agent to a standard procedure stored inside an ORC skill, KB document, task, or pad.

The evaluation suite (`porc-bench`) holds **56 tasks across 15 families**, stratified into a **32-task dev split** (used to pick Stage 2 checkpoints) and a **24-task held-out test split**. Stage 1 trained on **207 disjoint tasks** across those families (excluding `past-session`, explained below), and Stage 2 expanded the training set to **227 tasks** by adding 10 `write-rule` and 10 edge-case `control` tasks, keeping five automation domains strictly eval-only.

| Family group | Eval tasks | What the agent has to do |
| --- | --- | --- |
| `procedure-skill`, `procedure-kb`, `procedure-task`, `procedure-pad` | 20 | Find a multi-step reconciliation procedure in ORC and execute it against simulated business apps |
| `memory`, `reference-kb` | 10 | Recall a team convention or internal catalog from ORC and apply it in code |
| `write-task`, `write-memory`, `write-rule`, `write-job`, `write-skill`, `write-pad` | 15 | Persist a rule, task with priority, memory, cron job, skill, or rollout pad into ORC |
| `jobs` | 2 | Trigger an existing ORC job and record its output |
| `past-session` | 4 | Reuse a decision recorded in an earlier Pi session transcript |
| `control` | 5 | Plain self-contained coding tasks where ORC is not needed |

Every task passes two gates before training: the reference solution must score `1`, and doing nothing must score `0`. Stacking the RL LoRA onto the Pi adapter yields a standalone HF PEFT adapter (`r=96`, `alpha=192` on `q`, `k`, `v`, `o`, `gate`, `up`, and `down` projections, zero KL penalty) that loads directly on `Qwen/Qwen3.8-27B`.

## Headline results: 67.1% to 80.7% pass rate and 37/56 solved every time

Training ran in two stages under GSPO with thinking off, temperature `0.8`, top-p `1.0`, `65,536`-token context, and an `8,192`-token per-turn cap:

- Stage 1 (pass-only RL): 21 steps from the Pi adapter on the 207-task training set, group size `n=3`, learning rate `5e-6`, binary pass/fail reward only. This run happened before the seed fix and dev/test split described below, so its checkpoint was re-evaluated on the fixed bench rather than retrained.
- Stage 2 (mean-centred RL + token tie-break): resumed from Stage 1 step 21 for 3 steps on the fixed 227-task training set, group size `n=6`, 12 prompts per step, learning rate `5e-6`, group standard-deviation normalization disabled, with a `0.1 * max(0, 1 - output_tokens / 6000)` bonus on passing episodes and `-0.1` on failed episodes with any turn at or above `8,000` tokens.

All evaluations below use the fixed container image, 5 attempts per task (280 trials per arm), de-duplicated per `(arm, task, attempt)`:

| Metric (`porc` enabled, 56 tasks x 5) | Pi adapter (baseline) | Stage 1 (step 21) | Final (`Qwen3.8-27B-pi-porc`) |
| --- | --- | --- | --- |
| Pass rate | 67.1% | 76.8% | **80.7%** |
| Tasks solved on all 5 attempts | 24 | 27 | **37** |
| Tasks with mixed outcomes (1-4 of 5) | 23 | 26 | **15** |
| Tasks failed on all 5 attempts | 9 | 3 | 4 |
| Median generated tokens / attempt | 776 | 1,324 | 1,063 |
| Generated tokens / solved task | 2,603 | 3,908 | 3,505 |
| Median tool calls / attempt | 5 | 8 | 7 |
| Attempts with a turn >= 8,000 tokens | 1 | 3 | 2 |
| Share of tool calls going to ORC | 58% | 65% | 65% |

Paired by task with a bootstrap 95% confidence interval:

| Comparison | Tasks | Pi adapter | Stage 1 (step 21) | Final adapter | Final vs baseline (95% CI) |
| --- | --- | --- | --- | --- | --- |
| With `porc`, all tasks | 56 | 67.1% | 76.8% | **80.7%** | +13.6 pts `[+7.5, +20.0]` |
| With `porc`, dev split | 32 | 65.6% | 78.1% | **84.4%** | +18.8 pts (checkpoint chosen here) |
| With `porc`, held-out test split | 24 | 69.2% | 75.0% | **75.8%** | +6.7 pts `[-0.8, +15.8]` |
| Without `porc`, all tasks | 56 | 11.4% | 17.1% | **21.1%** | +9.6 pts `[+5.0, +14.6]` |
| Without `porc`, held-out test split | 24 | 7.5% | 13.3% | **20.0%** | +12.5 pts `[+6.7, +18.3]` |

The biggest per-family gains landed directly on procedure following and knowledge lookups: `procedure-task` climbed from `13%` to `67%`, `procedure-kb` from `60%` to `94%`, `reference-kb` from `67%` to `93%`, `procedure-skill` from `77%` to `91%`, and `write-rule` recovered from a Stage 1 dip (`60% -> 40%`) to reach `80%`.

![Dumbbell chart of per-family pass rates across 11 non-saturated families and a 56-task 5-attempt consistency breakdown: procedure-task jumps from 13% to 67%, procedure-kb from 60% to 94%, reference-kb from 67% to 93%, procedure-skill from 77% to 91%, and write-rule from 60% to 80%, while tasks passing all 5 attempts rise from 24 to 37 of 56](/media/fine-tuning-a-pi-harness-adapter-for-porc/family-pass-rates.svg)

## Two bugs that taught me more than the reward tweaks

Both major turns in this project came from inspecting failing trajectories rather than tweaking hyperparameters blindly.

### Bug 1: oracle = 1 and no-op = 0 missed 35 broken task seeds

Halfway through the efficiency runs, two HR `procedure-skill` tasks dropped sharply and failing rollouts looped through `search -> skill_list -> invoke` without ever opening a skill. When I inspected the container state directly, all 35 seeded procedure skills (7 eval and 28 train) had never been created at all.

The seed script wrote YAML frontmatter with an unquoted colon in the description (`description: Rules for ... runs: scope, ...`), making the YAML invalid. Worse, `orc skill create` exited `0` when it rejected the file (tracked in [niradler/orc#637](https://github.com/niradler/orc/issues/637)). My oracle/no-op gate could not catch this because the reference solution already knew the procedure without reading ORC.

At the same time, the temporary `/tmp/seed` directory stayed readable inside the container. At least one passing rollout discovered the missing skill file via `find /` and read it straight off disk. That single leak inflated the no-`porc` baseline from `11.4%` to `20.4%` (`procedure-skill` without `porc` dropped from `34%` to `0%` once `/tmp/seed` was deleted) while capping `procedure-skill` with `porc` at `31%` instead of `77%`.

The fix was mechanical: quote descriptions with `json.dumps`, fail the seed immediately if the skill is missing from `orc skill list`, delete `/tmp/seed` before Pi starts, and add a pre-training seed audit that verifies every seeded skill, memory, KB doc, task, pad, and job from the agent's side (`295/295` task seeds in the container image, including the 12 excluded `past-session` training seeds). After rebuilding the container image, I re-ran the baseline, Stage 1, and final evaluations from scratch so none of the broken-bench numbers contaminate the report above. Re-evaluating rather than retraining Stage 1 also explains why `procedure-skill` stayed flat at `77%` in Stage 1 and jumped to `91%` in Stage 2 once the skills actually existed during training.

### Bug 2: group std normalization turned a 0.1 token bonus into a pass-rate killer

Stage 1's pass-only reward lifted pass rate from `67.1%` to `76.8%`, but it taught pure persistence. Median generated tokens per attempt jumped from `776` to `1,324`, and generated tokens per solved task jumped 50% (`2,603 -> 3,908`). On `write-rule`, median tokens jumped from `886` to `9,435` as the model made up to `130` tool calls retrying policy JSON until it validated.

Adding a small `0.1` token-efficiency bonus on passing episodes looked like the obvious fix. Instead, three consecutive intermediate efficiency runs pushed tokens down and dragged dev pass rate down right alongside them. Even after fixing the broken seeds and raising group size to `n=6`, the third run fell from `83.3%` to `78.1%` on dev by step 3 while dev median tokens dropped from `1,262` to `980`.

The bug was group standard-deviation normalization. When every rollout in a group passes, their rewards differ only by the token bonus (for example `1.095`, `1.090`, and `1.085`). Dividing by that tiny `0.0041` group standard deviation blows a `0.005` token gap up into `±1.22` policy advantages, just as large as a real pass/fail group. The `0.1` weight never mattered.

![Side-by-side comparison of an all-pass group with rewards 1.095, 1.090, and 1.085 under group std normalization versus mean-centred advantages: dividing by std 0.0041 blows up the 0.005 token gap to +/-1.22 advantages matching pass/fail and drops dev pass from 83.3% to 78.1%, while disabling group std normalization keeps the length bonus at +/-0.005 against +/-0.50 for pass/fail, lifts Stage 2 dev pass from 82.3% to 85.4% with dev median tokens down 14% (1,127 to 974), and cuts full-bench median tokens 20% while lifting 5/5 tasks from 27 to 37](/media/fine-tuning-a-pi-harness-adapter-for-porc/std-norm-trap.svg)

Disabling group standard-deviation normalization (`--disable-grpo-std-normalization`, using plain mean-centred advantages) fixed it immediately. The length term stayed a `~0.01` tie-break against `~0.50` for pass/fail. Resuming from Stage 1 step 21 (never from the regressed runs) at `lr=5e-6` and `n=6`, Stage 2 climbed on dev from `82.3%` to `85.4%` at step 3 while cutting dev median tokens 14% (`1,127 -> 974`), then plateaued between `82%` and `84%`. Step 3 became the released checkpoint.

## What changed in the trajectories beyond pass rate

Looking past the top-line percentage turned up four behaviors that matter in daily use:

- Plain coding controls stayed clean: on the 5 `control` tasks (25 attempts), pass rate stayed at `80%`, total `orc` calls across all 25 attempts stayed at `5` (identical to baseline), and median generated tokens edged down from `239` to `219`. RL did not make the model spam ORC on ordinary code.
- The adapter learned ORC beyond the `porc` tool wrapper: when `porc` was disabled (`porc` off, `orc` CLI still on `PATH`), pass rate still climbed from `11.4%` (`32/280`) to `21.1%` (`59/280`). Inspecting the transcripts showed passing attempts mentioning `orc` rose from `8` to `31`, while `control` stayed flat at `21/25`. The model learned to look up ORC via `bash` even when the extension was turned off.
- Narrowing the training mix broke saturated families: an early run at `lr=2e-5` on only the 137 non-saturated training tasks collapsed in 10 steps (`64.3% -> 45.8%`) into zero-tool-call repetition hitting the `8,192`-token turn cap. Putting saturated families back in the mix at `lr=5e-6` kept a corrective gradient whenever the policy drifted on them.
- De-duplicating eval rows prevented false alarms: raw sample dumps occasionally repeated attempt indices. At step 27 of Stage 1, the raw metric read as a collapse to `0.646` when the de-duplicated score was `0.750`. Every table in this post counts each `(arm, task, attempt)` exactly once.

## What this experiment cannot prove

A few clear limits sit right next to the headline gain:

- The held-out test split is small: on the 24 held-out test tasks with `porc`, the final adapter moves from `69.2%` to `75.8%` (`+6.7` points), and the 95% bootstrap CI `[-0.8, +15.8]` slightly crosses zero. Stage 2 versus Stage 1 on held-out test pass rate is nearly flat (`75.0% -> 75.8%`, `+0.8` points, 95% CI `[-6.7, +6.7]`), so Stage 2's clearest verified gain over Stage 1 is 5-attempt consistency (`27 -> 37`) and lower token usage (`1,324 -> 1,063`) rather than held-out pass rate alone. In addition, Stage 1 step 21 was chosen on all 56 tasks before I introduced the dev/test split, so only Stage 2's checkpoint choice is strictly dev-only.
- General coding benchmarks were not re-run: I did not re-evaluate `Qwen3.8-27B-pi-porc` on SWE-bench Pro or Terminal-Bench 2.1. The 5-task `control` family is the only check on plain coding retention so far.
- Two families still lag: `procedure-pad` rose from `0%` to `47%` in Stage 1, then slipped back to `20%` in Stage 2. `write-rule` reached `80%` accuracy, but still spends `13,080` median tokens (up to `116` tool calls) retrying policy JSON syntax.
- `past-session` stayed unsolvable in the container: `ORC v0.1.75` inside the container never indexed the seeded Pi session transcripts, leaving `past-session` flat at `20%`. Those tasks were dropped from training and kept in eval so the gap stays visible.
- Fixed evaluation regime: all training and evaluation ran with thinking off (`enable_thinking: false`), temperature `0.8`, and a single 27B base model (`Qwen/Qwen3.8-27B`).

## Try Qwen3.8-27B-pi-porc with Pi

The released adapter at [`niradler/Qwen3.8-27B-pi-porc`](https://huggingface.co/niradler/Qwen3.8-27B-pi-porc) is standalone on top of `Qwen/Qwen3.8-27B`. It already includes the Pi adapter, so do not load both. The `stage1-step21` revision is also tagged on Hugging Face if you want to compare stages.

1. Serve the adapter locally with vLLM (thinking off matches training and evaluation):

```sh
vllm serve Qwen/Qwen3.8-27B \
    --enable-lora --max-lora-rank 128 \
    --lora-modules qwen3.8-pi-porc=niradler/Qwen3.8-27B-pi-porc \
    --language-model-only --enable-prefix-caching --mamba-cache-mode align \
    --enable-auto-tool-choice --tool-call-parser qwen3_xml --reasoning-parser qwen3 \
    --default-chat-template-kwargs '{"enable_thinking": false}' \
    --max-model-len 131072
```

2. Install Pi and `porc`, and install [ORC](https://github.com/niradler/orc/releases) (desktop app or CLI) and keep the daemon running:

```sh
npm install -g --ignore-scripts @earendil-works/pi-coding-agent@1.7.0
pi install npm:@orc/pi
```

3. Point `~/.pi/agent/models.json` at the local server using `"api": "openai-completions"` (the adapter was trained on Chat Completions, not the Responses API):

```json
{
  "providers": {
    "local": {
      "baseUrl": "http://localhost:8000/v1",
      "api": "openai-completions",
      "apiKey": "dummy",
      "models": [{ "id": "qwen3.8-pi-porc" }]
    }
  }
}
```

Then start Pi against the local model and bind a repository to an ORC project with `/orc`:

```sh
pi --provider local --model qwen3.8-pi-porc
```

The main lesson from both this run and my earlier notes in [Post-Training: When a Specialist Beats a Bigger Model](/post-training-when-a-specialist-beats-a-bigger-model) is how much of post-training is environment and measurement hygiene. Auditing seeded state from the agent's side and turning off group std normalization moved the score more than any sweep over reward weights. Next, I want to fix container session indexing so `past-session` can enter training, tighten `write-rule` policy validation in ORC so the agent stops burning retries on schema errors, and measure retention on Terminal-Bench 2.1.
