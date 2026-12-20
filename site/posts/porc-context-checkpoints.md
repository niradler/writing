---
title: "Letting a Coding Agent Checkpoint Its Own Context"
description: "We added a context checkpoint mode to porc, where Pi replaces its history with its own notes, and ran it in Harbor against full history. On a 20-turn session it sent 61% fewer prompt tokens and passed the same 3/3, but prompt caching kept the cost saving to 10%."
publishedAt: "2026-12-17T12:00:00.000Z"
updatedAt: "2026-12-17T12:00:00.000Z"
tags:
  - ai-agents
  - ai-coding-agents
  - context-engineering
  - evals
  - harbor
  - orc
  - pi
sourceUrl: "https://blog.niradler.com/porc-context-checkpoints"
originalUrl: "https://blog.niradler.com/porc-context-checkpoints"
cover: /media/porc-context-checkpoints/cover.jpg
coverAlt: "Line chart of context per model call: full history climbs to 138K tokens while the checkpoint setup drops back to about 9K at each checkpoint and stays under 51K"
---

# Letting a Coding Agent Checkpoint Its Own Context

A coding agent's history only grows. Every tool output it read an hour ago is still sent on every call, and the model pays attention to all of it. The usual fix is automatic compaction when the window fills up, which happens late and is decided by the harness, not by the agent that knows what it still needs.

We tried the other way around in [porc](https://github.com/niradler/orc/tree/master/packages/pi), the ORC extension for [Pi](https://pi.dev): give the agent a tool that replaces everything so far with a note it writes, and let it decide when. Then we measured it in [Harbor](https://github.com/harbor-framework/harbor) against plain full history, using the same setup as [How We Evaluate and Improve porc with Harbor](/porc-pi-orc-evaluated-with-harbor).

On a 20-turn session the checkpoint setup sent 61% fewer prompt tokens, kept peak context at 51K instead of 138K, and passed the same 3/3. It cost only 10% less, because prompt caching had already made the long history cheap. That result, and the fact that the agent would not checkpoint unless the harness pushed it, are the two things worth taking away.

## What others found

Several recent papers point the same way: less history can mean the same or better results.

| Work | What it reports |
| --- | --- |
| [The Complexity Trap](https://arxiv.org/abs/2508.21433) (JetBrains) | Masking old observations matches LLM summarization on SWE-bench at about half the cost |
| [Less Context, Better Agents](https://arxiv.org/abs/2606.10209) (Microsoft) | Keeping the last 5 turns scored 79.0% at 535K tokens, against 71.0% at 1.48M for full history |
| [Self-GC](https://arxiv.org/abs/2607.00692) | A planner decides to fold, mask or prune once 30% of the window is used |

The provider APIs have caught up too. Anthropic offers server-side context editing that clears old tool results, and server-side compaction that summarizes history. Both work inside the API, so the harness does not have to rewrite messages itself.

## How the checkpoint mode works

With `PORC_CONTEXT_MODE=managed`, porc registers one tool, `context_checkpoint(note)`. Its description tells the agent to call it after finishing a subtask, and that the note must hold everything still needed: conventions, decisions, files changed, exact values and the next step.

The tool itself does nothing. The work happens in Pi's `context` hook, which porc uses to rewrite the message list before every model call:

![Diagram comparing the append-only pi session file with the message view the model receives after a checkpoint. The session keeps every turn: the task, tool calls, 6,045 raw rows and turns 2 to 9. The view keeps only the first user message with the task and house rules, the checkpoint note, the current request, the checkpoint call with thinking removed, and everything after it.](/media/porc-context-checkpoints/checkpoint-view.svg)

Three details mattered:

- The session file is never edited. Pi still stores every turn, so the full record exists for debugging, session search and evals. Only the model's view is short.
- The first and current user messages stay. The first version kept only the task and the note, and dropped the request the user had just sent when the agent checkpointed before answering it.
- Thinking is stripped from the checkpoint call. Claude ties thinking blocks to the exact history they were produced in. Once earlier turns are gone, the old thinking block no longer matches, so it is removed rather than sent stale.

Two hooks add the trigger, both keyed on `PORC_CONTEXT_LIMIT` (40K by default). When a new user message arrives above the limit, `before_agent_start` adds a hidden instruction to checkpoint first. In the middle of a long run, `tool_result` appends the same instruction to the next tool output. Both change stored messages, not the view, so they do not break the cache.

## Writing the note prompt

The first tool description asked for "everything still needed" in free form. The notes kept the rules, but in the agent's own words, and each checkpoint rewrote the previous note from scratch. The second version borrows from three published compaction prompts:

| Source | Idea taken |
| --- | --- |
| Claude Code `/compact` (community copies) | Fixed sections, every user instruction kept word for word, errors with their fixes, the next step |
| [Factory, Evaluating Context Compression](https://factory.ai/news/evaluating-compression) | Update the existing summary instead of regenerating it. Their structured method scored 3.70 against 3.44 and 3.35 for Anthropic and OpenAI, and every method was weakest at tracking changed files |
| [Codex CLI compaction](https://codex.danielvaughan.com/2026/03/31/codex-cli-context-compaction-architecture/) | Write it as a handoff to whoever continues |

The note now has seven sections: User rules (quoted, copied forward unchanged), Done (with how it was verified), Files, Values, Decisions and dead ends, Errors, and Next. The trigger says to update the previous note section by section rather than start over.

On the heavy chat, all 9 notes followed the sections and quoted the six house rules word for word, for example "Rounding is half-to-even, applied per transaction, never to a sum." Notes grew from about 2,400 to 3,200 characters, and the runs still passed 3/3 at $2.41.

## Finding a task long enough to matter

Our earlier Harbor runs were too short to show anything. Across 188 old trajectories, Terminal-Bench 2.1 tasks had a median peak context of 16K, and the ORC suite 10K. A mode that trims history has nothing to trim there.

So we built three local Harbor tasks around one job: a ledger CLI over 6,045 generated transactions with a buggy date parser, duplicates, void rows and daily FX rates. A checker computes every expected value itself and gives partial credit for 8 stages. The oracle solution scores 1.0 and an empty `/app` scores 0.0.

| Task | Shape | Why |
| --- | --- | --- |
| `ledger-marathon` | the whole spec in one instruction | the classic single long task |
| `ledger-chat` | 13 user turns in one Pi session | house rules appear only in turn 1 |
| `ledger-chat-heavy` | 20 turns, 7 of them ask for raw dumps | real tool output that piles up |

The multi-turn tasks needed one harness change: the instruction is split on a `<<<TURN>>>` marker, and each part runs as `pi --print --continue` in the same session. That makes it a real conversation, where the user's rules from turn 1 have to survive until the summary report in turn 20.

## Results

Each setup ran 3 attempts per task with Sonnet 5.5 through the same subscription bridge. Costs use API rates (input $2/M, cache read $0.10/M, cache write $2.50/M, output $10/M) applied to the token counts Pi recorded.

| Task | Setup | Pass | Total prompt tokens | Largest call (median run) | Checkpoint calls | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| ledger-chat-heavy | full history | 3/3 | 10.0M | 138K | 0 | $2.75 |
| ledger-chat-heavy | checkpoint + trigger | 3/3 | 3.9M | 51K | 9 | $2.48 |
| ledger-chat-heavy | checkpoint + trigger, structured note | 3/3 | 3.79M | 49K | 9 | $2.41 |
| ledger-chat | full history | 3/3 | 2.67M | 43K | 0 | $1.18 |
| ledger-chat | checkpoint + trigger | 3/3 | 1.75M | 27K | 6 | $1.21 |

Totals add up every model call in every run of that setup. Checkpoint calls count how often the agent called `context_checkpoint`. The full-history setup has no such tool, so it is 0 there by design.

The 13-turn chat shows the lower limit of the idea. Checkpoints cut total tokens by 35% and the largest call from 43K to 27K, but at that length the extra cache writes cost slightly more than the tokens saved: $1.21 against $1.18. We also ran 10 long Terminal-Bench 2.1 tasks with a 20K trigger. No run passed 18K of context, so the trigger never fired and there was nothing to trim.

Per run, the heavy chat totals were:

| Run | Full history | Checkpoint |
| --- | --- | --- |
| 1 | 3.44M | 1.20M |
| 2 | 3.10M | 1.35M |
| 3 | 3.46M | 1.34M |

The heavy chat is where it shows. Full history grows on every call. The checkpoint setup grows to around 50K, the agent writes a note, and the next call starts again near 9K:

![Line chart of context tokens sent per model call over a 20-turn ledger conversation. Full history grows steadily from 11K to 138K over 48 calls. The checkpoint setup grows to 50K, drops to about 9K at each of three checkpoints at calls 10, 27 and 41, and ends at 33K after 50 calls.](/media/porc-context-checkpoints/context-per-call.svg)

Quality held. All 9 heavy-chat checkpoint notes carried the turn-1 rules forward: integer cents, void rows never count, half-even rounding per transaction, currency from `config.ini`. Every run passed all 8 verifier stages, including the summary in the last turn that depends on all of them.

## Why 61% fewer tokens saved only 10%

![Paired bar chart comparing full history and checkpoint setups on the 20-turn ledger chat: prompt tokens 10.0M vs 3.9M (61% fewer), median peak context 138K vs 51K (63% lower), cache writes 0.39M vs 0.54M (39% more, one cache miss per checkpoint), and cost for 3 runs $2.75 vs $2.48 (10% lower). Both setups passed 3 of 3.](/media/porc-context-checkpoints/tokens-vs-cost.svg)

In the full-history setup, 96% of prompt tokens were cache reads. A cache read costs a twentieth of fresh input, so a long, append-only history is cheap: each call pays full price only for the few new messages at the end.

A checkpoint breaks that. Caching works on exact prefixes, and the checkpoint changes everything after the first user message. The next call writes a new cache entry at $2.50/M instead of reading the old one at $0.10/M. That is why cache writes went up 39% in the checkpoint setup while total tokens fell by 61%.

Here is where the money went, for the 3 heavy-chat runs of each setup:

| Part of the bill | Rate | Full history | Checkpoint |
| --- | --- | --- | --- |
| Cache reads | $0.10/M | 9.62M = $0.96 | 3.36M = $0.34 |
| Cache writes | $2.50/M | 0.39M = $0.97 | 0.54M = $1.34 |
| Output | $10/M | 82K = $0.82 | 79K = $0.79 |
| Total | | $2.75 | $2.48 |

The 6.3M tokens that checkpoints removed were cheap cache reads, worth $0.62. The extra cache writes after each checkpoint cost $0.37 of that back, and output, 30% of the bill, did not change. Without caching, the same 10M tokens would have cost $20 at $2/M, and cutting 61% of them would have saved about $12.

The practical rules that came out of it:

- Keep the prefix stable. System prompt and tools first, then history, appended and never edited. Anything that changes per request (a timestamp, a reordered tool list) goes after the last cached part, or it turns every call into a cache miss.
- Edit history rarely and in one place. One checkpoint costs one cache miss. A view that changes a little on every call costs a miss on every call and is far worse than no trimming at all.
- Price on cached tokens, not raw ones. Counting raw prompt tokens would have promised a 61% saving. The real number was 10%.
- The savings grow with length. Every token removed at call 10 would have been re-read on every later call. A 40-turn session, or a provider without caching, gains more.

## Sessions that can keep going

The bigger win is how long a session can run. Full history grew by about 2.7K tokens per model call and never stopped. At that rate it passes 200K around call 70 and the 1M window around call 360, and every call before that resends the whole pile. With checkpoints the context went up and down between 9K and 51K, and nothing in that pattern depends on how many turns came before. A session can keep taking requests for hours with the model looking at 10K to 50K tokens on every call, instead of hitting the window limit or the harness's emergency compaction.

It did not buy speed in these runs: median agent time was 335 seconds in both setups.

## The agent will not do it on its own

This was the clearest result. With the tool available and described, Sonnet 5.5 called it 0 times in 3 runs of `ledger-chat`, a 13-turn session that reached 43K. With a 1M window it was never short on context, so it never cleaned up.

| Trigger | Checkpoints per run |
| --- | --- |
| Tool only | 0 |
| Rule in the system prompt: checkpoint when a new request starts | 1 |
| porc trigger at 25K, ledger-chat | 2 |
| porc trigger at 40K, ledger-chat-heavy | 3 |

A rule in the system prompt got exactly one checkpoint, right after the first exploratory turn, and none after that. Only a trigger tied to the measured context size produced checkpoints at the points where they help. The same pattern showed up in the [porc Harbor work](/porc-pi-orc-evaluated-with-harbor): an available tool is not a used tool until the harness says when.

The agent still decides what goes in the note, and it did that well. The harness decides when.

## Try it

The mode, the three ledger tasks and the scorer are in [niradler/orc#875](https://github.com/niradler/orc/pull/875). From `packages/pi/harbor`:

```bash
PYTHONPATH=$PWD harbor run -p ctx-tasks/ledger-chat-heavy \
  -a porc_pi:HostPorcPiCheckpoint -m claude-bridge/claude-sonnet-5-5 \
  --skip-credential-checks -n 3 -k 3 -o jobs --job-name heavy-checkpoint
python3 score_ctx.py jobs/heavy-full jobs/heavy-checkpoint --tasks
```

Set `PORC_CONTEXT_MODE=managed` to turn the mode on in your own Pi sessions, and `PORC_CONTEXT_LIMIT` to move the trigger.

## Up next

The trigger works, but it is a rule bolted onto a model that does not see the need itself. The next step is to train it in: add checkpoint behavior to the [porc fine-tune](/fine-tuning-a-pi-harness-adapter-for-porc), rewarding runs that checkpoint at the right time and keep everything later turns need.
