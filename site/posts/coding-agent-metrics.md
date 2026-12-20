---
title: "Don't wait for your company to collect your coding agent metrics"
description: "How I collect telemetry from Claude Code, Codex and OpenCode and use Grafana to see which tools run most, which skills get reused and where tokens go."
publishedAt: "2026-12-20T12:00:00.000Z"
updatedAt: "2026-12-20T12:00:00.000Z"
tags:
  - ai-coding-agents
  - ai-agents
sourceUrl: "https://blog.niradler.com/coding-agent-metrics"
originalUrl: "https://blog.niradler.com/coding-agent-metrics"
cover: /media/coding-agent-metrics/cover.png
coverAlt: "Claude Code, Codex and OpenCode send telemetry to a gateway for analyzing tool calls, token usage and skill activations."
---

# Don't wait for your company to collect your coding agent metrics

Did I really leave Claude Code running for 13 hours?

I had 46 prompts, 625 tool results and four context compactions in one session that started on December 19. The first and last events were about 13 hours apart. Add up the gaps of five minutes or less between consecutive events and you get about three hours.

Now look at the very next row in my dashboard. Four hours elapsed, also about three hours active. Grafana recorded **two prompts**.

That's the session I'd open first. What did Claude do with two prompts and 157 tool calls?

I built [agent-telemetry](https://github.com/niradler/agent-telemetry) because I want to ask questions like that while I still remember what I was working on. Even if my company hands me a monthly usage report, I'm going to need the sequence of events from that afternoon.

## How three agents send data to one gateway

I run a Go gateway on my machine. Each agent sends OpenTelemetry data to a local HTTP endpoint. The gateway filters each event before it queues a copy for each destination.

- Claude Code picks up the export settings from the environment block in `~/.claude/settings.json`.
- Codex CLI reads the `[otel]` section in `~/.codex/config.toml`.
- OpenCode gets its export settings from the `agent-telemetry opencode` launcher. It starts a standalone instance and leaves the shared service alone.

The [agents emit different signals](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/docs/agents.md). For example, OpenCode sends logs and traces, and the gateway derives model duration from spans. The screenshots below show Claude Code and Codex. The skill activation counts come from Claude Code.

<a href="/media/coding-agent-metrics/gallery/architecture.png" target="_blank" rel="noopener"><img src="/media/coding-agent-metrics/gallery/architecture.png" alt="Agent telemetry routes from each developer machine through a local filter and queue to SQLite or DuckDB, an OpenTelemetry Collector or ClickHouse, with Grafana reading ClickHouse.">Open the architecture diagram ↗</a>

## Who needs to see the session?

**On one laptop**, I'd start with [local storage](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/docs/storage.md). SQLite lets me query events while the gateway runs. DuckDB is useful for looking back across sessions. Neither needs a server.

**For my own machines**, I want one place to look when I move between them. I use the [self-hosted stack](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/docs/server.md). The OpenTelemetry Collector writes to ClickHouse and Grafana queries it. Each gateway sets `host.name` from a device label I choose. That's how I can filter the dashboard by machine. The Docker Compose setup binds to loopback by default, so a second machine needs a private connection such as an SSH tunnel.

**For a company**, I'd start with a question the platform team can act on. Did the failure rate for a shared tool go up after a release? Each developer's gateway can send tool outcomes and durations to the company's collector backed by a central ClickHouse database. For this dashboard I need the tool name, timestamp and success flag. I can leave prompt events off that route.

The useful part is that I can do both. I'd keep session IDs locally to reconstruct those 13 hours and [redact them on the company route](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/docs/customize.md) along with branch names. If I strip session IDs globally, I lose the ability to group events into sessions on my laptop too.

On a work machine, check what you're allowed to collect and where it can go before changing the agent settings. The [default gateway filter](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/docs/gateway.md#privacy-and-failure-behavior) drops log bodies, prompts and tool arguments. It also scrubs recognizable email addresses, IP addresses, home directory paths and tokens from the values it keeps. The separate [transcript shipper](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/docs/client.md) can send full conversation text. You can leave it off and still collect counters.

Open any image at full resolution to inspect the numbers or see what the filter removes.

<div class="post-gallery">
<a href="/media/coding-agent-metrics/gallery/agent-operations.png" target="_blank" rel="noopener"><img src="/media/coding-agent-metrics/gallery/agent-operations.png" alt="MCP failures and Claude Code sessions ranked by active time">Operations ↗</a>
<a href="/media/coding-agent-metrics/gallery/agents.png" target="_blank" rel="noopener"><img src="/media/coding-agent-metrics/gallery/agents.png" alt="Uncached input by session and cache reads by agent">Usage ↗</a>
<a href="/media/coding-agent-metrics/gallery/privacy-filter.png" target="_blank" rel="noopener"><img src="/media/coding-agent-metrics/gallery/privacy-filter.png" alt="A tool result before and after the gateway removes sensitive fields">Privacy filter ↗</a>
</div>

## How I pick a session to investigate

The Long sessions panel at the bottom of the Operations dashboard ranks sessions by estimated active time. I read across to the prompt and tool counts. These are my Claude Code and Codex events in Grafana with the range set to the last 30 days.

The [panel query](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/server/grafana/dashboards/operations.json) is simple enough to do by hand. Say I send a prompt at 10:00, get a tool result at 10:02 and get another at 10:14. That's 14 minutes elapsed and two minutes active. The whole 12-minute gap drops out.

If the second tool was running an integration test for 12 minutes, the estimate just threw away the part I care about. I check the tool duration before I decide I left a session idle.

For the two-prompt session I'd also want to see the order of those 157 calls. A test run after each edit makes sense. Running the same failing command over and over without an edit in between is where I'd start looking at the instructions I gave the agent.

## Which tools do I use most?

Bash tops the Agent tools panel with 11,211 Claude Code calls in the 30-day window. Read has 206. I wouldn't conclude that Claude rarely reads files. A single Bash call can run `cat`, search a whole repository with `rg` or run the test suite.

I'd split those calls by command before changing my setup. If most of them are searches, I'd check whether the agent keeps looking for the same entry point. If it does, I'd add that path to the project instructions and compare search counts on similar tasks.

For Model Context Protocol (MCP) tools I also check how widely they're used. On the same dashboard, `taskboard`'s `tool_execute` shows 817 calls across 263 sessions. I'd include it in a smoke test before rolling out a server change.

## Which skills do I keep using?

The Skills panel shows 25 activations of `operating-manual` across 13 sessions. Compare that with `team-workflow`, which had eight activations across eight sessions. That gives me 12 repeat activations for the first skill and none for the second. I'd open a session with repeat activations and check whether Claude needed the instructions again after a context compaction.

I can also look for references to a skill file. The [history importer](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/internal/history/history_details.go) extracts skill names from `SKILL.md` paths in supported tool arguments when I import with `--details`. On a ClickHouse instance with that import, I can rank skills by how many different sessions mention them.

```sql
SELECT source, label AS skill, count() AS file_references,
       uniqExact(session_key) AS sessions
FROM agents.observations
WHERE kind = 'skill_file'
GROUP BY source, label
ORDER BY sessions DESC, file_references DESC
LIMIT 10
```

A command can mention a file and fail to open it. That's why I keep these counts separate from Claude's `skill_activated` events.

## How much context did one prompt bring along?

My overall cache read share was 96.9%. The Usage dashboard ranks sessions by uncached input. The second row is a Codex session with one prompt, 15 tool calls and about 55,700 uncached input tokens.

That's input across model requests. Which of those 15 tools returned the most text? I can't tell from this dashboard. Output tokens measure what the model generated. A tool result can become input to the next request, alongside instructions and other context.

To rank tools by result size directly, I'd record the byte count of each result alongside the tool name before discarding its contents. For now I use the timing as a clue.

If most of the uncached input arrived on the first request, I'd check which project instructions and tool definitions loaded at startup. If it jumped halfway through, I'd look at the tool result just before the jump. A command that prints an entire build log when I only need the failing test is an easy one to change.

I also wouldn't read the zero in the Codex cost column as free usage. The [dashboard query](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/server/grafana/dashboards/agents.json) sums reported cost and reads missing values as zero.

## Start with one session on your machine

Download the binary for your operating system and CPU from the [latest agent-telemetry release](https://github.com/niradler/agent-telemetry/releases/latest). On Windows, rename it to `agent-telemetry.exe` and put it in a directory on your `PATH`.

On macOS or Linux, save the download as `~/Downloads/agent-telemetry` and install it with the commands below. Repeat the `export` command in each new terminal if `~/.local/bin` isn't already on your `PATH`.

```bash
mkdir -p ~/.local/bin
install -m 755 ~/Downloads/agent-telemetry ~/.local/bin/agent-telemetry
export PATH="$HOME/.local/bin:$PATH"
```

The local queue and databases store data in plaintext. Use a private directory on an encrypted disk. Select the agents you use during initialization and preview the settings before applying them.

```bash
mkdir -p ~/.config/agent-telemetry/gateway
chmod 700 ~/.config/agent-telemetry/gateway
cd ~/.config/agent-telemetry/gateway
agent-telemetry init
agent-telemetry apply --dry-run
```

If the changes look right, apply them and start the gateway.

```bash
agent-telemetry apply
agent-telemetry serve
```

Leave the gateway running. Start a fresh Claude Code or Codex session in another terminal and give it a small task. For OpenCode, enable `opencode` during initialization and use the [launcher](https://github.com/niradler/agent-telemetry/blob/3546a43e3d4761b5e84ea5ba43674d0d3c679d89/docs/gateway.md#first-run) from your project with the binary on your path.

```bash
agent-telemetry opencode --config ~/.config/agent-telemetry/gateway/agent-telemetry.json -- run "Hello"
```

To check delivery, run these commands in another terminal.

```bash
cd ~/.config/agent-telemetry/gateway
agent-telemetry status
agent-telemetry report
```

I check delivery first. A quiet dashboard can mean the events are still sitting in the local queue.

That's also the limit of my two-prompt example. I can see how busy Claude was. To find out if it did what I asked, I'd open the diff and check the tests. [That's the part I want to verify](/vdd-verification-driven-development) before I teach the agent to do it again.
