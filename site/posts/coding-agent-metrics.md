---
title: "Don't wait for your company to collect your coding agent metrics"
description: "One Claude Code session lasted 13 hours. How I use OpenTelemetry, ClickHouse and Grafana to estimate active time, trace uncached input and investigate tool failures in Claude Code and Codex."
publishedAt: "2026-12-20T12:00:00.000Z"
updatedAt: "2026-12-20T12:00:00.000Z"
tags:
  - ai-coding-agents
  - ai-agents
sourceUrl: "https://blog.niradler.com/coding-agent-metrics"
originalUrl: "https://blog.niradler.com/coding-agent-metrics"
cover: /media/coding-agent-metrics/cover.png
coverAlt: "One Claude Code session measured 13 hours elapsed and an estimated 3 hours active."
---

# Don't wait for your company to collect your coding agent metrics

Did I really leave Claude Code running for 13 hours?

I had 46 prompts, 618 tool results and four context compactions in one session that started on December 19. The first and last events were about 13 hours apart. Add up the gaps of five minutes or less between consecutive events and you get about three hours.

Now look at the very next row in my dashboard. Four hours elapsed, also about three hours active. Grafana recorded **two prompts**.

That's the session I'd open first. What did Claude do with two prompts and 157 tool calls?

I built [agent-telemetry](https://github.com/niradler/agent-telemetry) because I want to ask questions like that while I still remember what I was working on. Even if my company hands me a monthly usage report, I'm going to need the sequence of events from that afternoon.

## How I pick a session to investigate

I sort the Long sessions panel at the bottom of this dashboard by estimated active time. Then I read across to the prompt and tool counts. These are my Claude Code and Codex events in Grafana with the range set to the last 30 days.

![Grafana operations dashboard with MCP failures, skill activations and the two Claude Code sessions showing three active hours in adjacent rows.](/media/coding-agent-metrics/agent-operations.png)

The [panel query](https://github.com/niradler/agent-telemetry/blob/86e7518cbdf84066acdd0c8d122ade64bac3f75d/server/grafana/dashboards/operations.json) is simple enough to do by hand. Say I send a prompt at 10:00, get a tool result at 10:02 and get another at 10:14. That's 14 minutes elapsed and two minutes active. The whole 12-minute gap drops out.

If the second tool was running an integration test for 12 minutes, the estimate just threw away the part I care about. I check the tool duration before I decide I left a session idle.

For the two-prompt session I'd also want to see the order of those 157 calls. A test run after each edit makes sense. Running the same failing command over and over without an edit in between is where I'd start looking at the instructions I gave the agent.

## Which tool would I fix first?

The top of the same screenshot gives me a place to start. Across 21 Model Context Protocol (MCP) servers I have 175 recorded failures. One server, `taskboard`, accounts for 153 of them.

Even within that server the totals hide something useful. I see 26 failures for `tool_invoke` and 24 for `tool_execute`. The dashboard shows 105 calls for the first tool and 817 for the second. Grafana excludes calls with no recorded outcome from the failure rate. Among calls with a known outcome, `tool_invoke` failed 25.7% of the time and `tool_execute` failed 3.2%. I'd look at `tool_invoke` first.

I want to know what happened immediately after a failure. Did the agent correct an argument and succeed? Did it try the same call five more times? Did I have to step in?

Those lead to different fixes. If the agent keeps guessing a required field, I'd put a working example in the tool description. Then I'd check how often the first call succeeds on the next few comparable tasks. A dashboard can tell me where to look. I still need the error to know what to change.

## How much context did one prompt bring along?

![Grafana usage dashboard showing 96.9% cache read share and a Codex session with one prompt, 15 tools and 55.7 thousand uncached input tokens.](/media/coding-agent-metrics/agents.png)

My overall cache read share was 96.9%. Scroll down to the sessions sorted by uncached input and the second row is a Codex session with one prompt, 15 tool calls and about 55,700 uncached input tokens.

That number covers uncached input across model requests. It tells me very little about the length of the prompt I typed. That distinction changes what I check next.

If most of the uncached input arrived on the first request, I'd check which project instructions and tool definitions loaded at startup. If it jumped halfway through, I'd look at the tool result just before the jump. A command that prints an entire build log when I only need the failing test is an easy one to change.

I also wouldn't read the zero in the Codex cost column as free usage. The [dashboard query](https://github.com/niradler/agent-telemetry/blob/86e7518cbdf84066acdd0c8d122ade64bac3f75d/server/grafana/dashboards/agents.json) sums reported cost and reads missing values as zero.

## Start with one session on your machine

My setup uses a local Go gateway. Claude Code and Codex send OpenTelemetry events to it over HTTP on loopback. For the dashboards I use the [self-hosted stack](https://github.com/niradler/agent-telemetry/blob/86e7518cbdf84066acdd0c8d122ade64bac3f75d/docs/server.md) with an OpenTelemetry Collector, ClickHouse and Grafana.

On a work machine, check what you're allowed to collect and where it can go before changing the agent settings. The [default gateway filter](https://github.com/niradler/agent-telemetry/blob/86e7518cbdf84066acdd0c8d122ade64bac3f75d/docs/gateway.md#privacy-and-failure-behavior) drops log bodies and prompt and argument attributes. The separate [transcript shipper](https://github.com/niradler/agent-telemetry/blob/86e7518cbdf84066acdd0c8d122ade64bac3f75d/docs/client.md) can send full conversation text. You can leave it off and still collect counters.

You can start locally. With Go 1.27.5 or newer, CGO enabled and a C compiler, build the binary and put it on your path.

```bash
git clone https://github.com/niradler/agent-telemetry
cd agent-telemetry
make build
export PATH="$PWD:$PATH"
```

The local queue and databases store data in plaintext. Use a private directory outside the checkout on an encrypted disk. Preview the settings before applying them.

```bash
agent-telemetry init
agent-telemetry apply --dry-run
agent-telemetry apply
agent-telemetry serve
```

Leave the gateway running. Start a fresh Claude Code or Codex session in another terminal, give it a small task, then run these from the gateway's configuration directory.

```bash
agent-telemetry status
agent-telemetry report
```

I check delivery first. A quiet dashboard can mean the events are still sitting in the local queue.

That's also the limit of my two-prompt example. I can see how busy Claude was. To find out if it did what I asked, I'd open the diff and check the tests. [That's the part I want to verify](/vdd-verification-driven-development) before I teach the agent to do it again.
