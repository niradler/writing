---
title: "Don't Let Your Coding Agent Grade Its Own Work"
description: "An agent that says it fixed a bug has proved nothing. I planted eight security bugs in a small API and let models find, exploit and patch them, while 157 lines of plain scripts decided what counted as real."
publishedAt: "2026-12-31T12:00:00.000Z"
updatedAt: "2026-12-31T12:00:00.000Z"
tags:
  - ai-agents
  - llm
  - orc
  - security
  - claude-code
sourceUrl: "https://blog.niradler.com/dont-let-your-coding-agent-grade-its-own-work"
originalUrl: "https://blog.niradler.com/dont-let-your-coding-agent-grade-its-own-work"
cover: /media/dont-let-your-coding-agent-grade-its-own-work/cover.png
coverAlt: "Five steps in a row under the words Models propose, Scripts decide: plan, test and judge are white boxes labeled script, find and patch are green circles labeled model"
---

# Don't Let Your Coding Agent Grade Its Own Work

I wrote a small billing API with eight security holes in it and handed it to a team of AI agents that had never seen my list. Ten and a half minutes later they had found all eight, written a working exploit for each one, patched the code, and sent in eight fresh agents to break the patch. None got through. My own answer key, which the agents never saw, agreed that every hole was closed.

The agents did all the creative work. They never got to say when any of it was true. A finding counted only after a script had run its exploit against the original code and watched it succeed. A patch counted only after a second script ran the same exploits and watched them fail.

I [argued for mixing deterministic workflows with agents](/your-next-startup-the-agentic-workflow-engine) before. This experiment gave me a shorter way to say it: models propose, scripts decide. Cloudflare's open source audit skill is built the same way, and it is a good place to see the idea at work. After that I will take apart my own version, which runs on [ORC](https://github.com/niradler/orc), the agent orchestrator I build.

## Cloudflare's audit skill is mostly scripts

Cloudflare published [security-audit-skill](https://github.com/cloudflare/security-audit-skill), a skill that lets a coding agent audit a repository. You might expect a long prompt about vulnerabilities. There are prompts, but the work between them is done by Node scripts, and some of those run to several hundred lines.

[`plan-units.cjs`](https://github.com/cloudflare/security-audit-skill/blob/ff8913ca900023b4b50b7d0db54fb9c321d7d29f/skills/security-audit/unit-review/plan-units.cjs) splits the code into units, by default up to 12 files or 96,000 bytes each. One read-only reviewer gets each unit and returns JSON. [`merge-units.cjs`](https://github.com/cloudflare/security-audit-skill/blob/ff8913ca900023b4b50b7d0db54fb9c321d7d29f/skills/security-audit/unit-review/merge-units.cjs) checks every answer against a contract before it reaches the report. A different agent then checks the findings.

Two comments in that merge script explain the design better than a diagram would. The first says a missing or malformed output "is never read as 'no findings'". If a reviewer crashes, the script exits with code 3 and leaves that unit out of the baseline, so the next audit reviews it again. The second says text from a reviewer is data, so it gets length-limited and escaped before it is written anywhere.

The skill's own numbers are a good reason to keep the scripts in charge. Its documentation says a single run finds roughly half of what repeated runs find, and that about half of the medium and low findings were noise or overstated. The scripts do not fix that. They make sure you know which units were reviewed, by whom, and what happened to each finding.

## From finding bugs to fixing them

In the Cloudflare skill, the coding agent reads the instructions and starts the scripts and reviewers. In ORC, an engine does that part. A [flow](https://niradler.github.io/orc/docs/task-flows) is a graph of nodes and edges, where a node can be a script job, an agent, a loop, a human approval or an end state. An agent cannot skip a node, because it never starts the next one.

Cloudflare's skill ends with a report. I wanted mine to end with a patch, so it has to prove each bug and then repair it:

![Diagram of the flow in two rows. In the first row a plan script splits the code, a model reviews each unit, a merge script checks every quote, a second model tries to refute each finding, and a select script picks the targets. In the second row a model writes an exploit test, the red script confirms it works on the original code, a model patches the code, the green script confirms every exploit has stopped, other models attack the patch, and the judge script runs whatever they wrote. A failed green or judge step goes back to the patch, up to four patches in total, and then to a human. Otherwise the run ends as ready for review.](/media/dont-let-your-coding-agent-grade-its-own-work/audit-flow.svg)

There are five model steps, and each one hands its work to a script. The scripts that do the checking come to 157 lines of Node, and none of them knows anything about security.

## Ask the model for something a script can check

A script in an ORC flow is an ordinary command registered as a job. What it prints to stdout becomes a variable for later nodes, so the `plan` script's list of folders arrives as `plan_output`. A `gate` node decides where the run goes next. With a loop on it, the gate follows its `body` edge for each item and its `done` edge at the end.

The first model step uses that to review the code, one fresh agent per folder:

```js
each_unit: {
  kind: "gate",
  loop: { for_each: "plan_output", max_parallel: 6, max_retries: 1, collect: "reviews" },
},
review: {
  kind: "agent", backend: "claude", model: "haiku",
  outcomes: ["reviewed", "failed"], timeout_secs: 900,
  prompt: "Review the files listed in vars.each_unit_item ... " +
    "Copy the offending source line exactly into quote ... " +
    "An empty list is a correct result for sound code.",
  output_schema: { /* findings: file, line, quote, claim, severity */ },
},
```

The important field is `quote`. A script cannot test a claim such as "this is injectable", but it can compare a line of text. ORC already rejects an answer with a missing or mistyped field. The merge script then opens the file and checks the content:

```js
if (!own.includes(finding.file))
  rejected.push({ ...finding, reason: "file is not in this unit" });
else if (line === undefined)
  rejected.push({ ...finding, reason: "line does not exist" });
else if (line.trim() !== finding.quote.trim())
  rejected.push({ ...finding, reason: "quote does not match the line" });
```

A quote proves the line exists. It does not prove the bug does, so the flow asks for something stronger next. For every finding that survives a second model's attempt to refute it, another agent writes a test file with exactly two tests. `control` uses the feature normally and must pass. `exploit` attacks it and asserts the secure behavior, so it fails for as long as the bug is there.

Now "is this bug real?" is a question with an exit code. The `red` script runs each file against the untouched source, with file writes and child processes switched off, and reads the two results:

```js
const { control, exploit } = runProof(path);
const proven = control && exploit === "works";
```

`works` means the exploit test failed on an assertion. A test that crashes, times out or never runs is recorded as something else and proves nothing. Then `red` stores a hash of every accepted file.

## Do not let the fixer grade the fix

The agent that patches the code is told to run the exploits itself, and its opinion of the result is ignored. The `green` script checks that no exploit file was edited, that no source file was deleted, that the normal request in each test file still works, and that every exploit has stopped. On a real project I would run the existing test suite here too.

That still leaves a gap. A patch can block the exact string in the test and leave the hole open. I wrote such a patch by hand to see what would happen, and `green` passed it.

This is why the flow continues to `attack`. Fresh agents get the patched code and one job: reach the same harm with a different request, and write it down as another two-test file. The `judge` script runs whatever they wrote. A bypass that works joins the suite permanently, and the run goes back to the fixer. When I gave `judge` a bypass for my bad patch, it accepted the bypass, and from then on `green` refused the patch until I replaced it with one that closed the hole.

The loop is bounded by the graph, so no agent can talk its way into another round:

```js
rework: { kind: "gate", loop: { while: { visits: { node: "fix", lt: 4 } } } },

{ from: "judge", to: "ready_for_review", when: { outcome: "passed" } },
{ from: "judge", to: "rework", when: { outcome: "failed" } },
{ from: "rework", to: "fix", when: { outcome: "body" } },
{ from: "rework", to: "needs_human", when: { outcome: "done" } },
```

After four patches the run stops and asks for a person. A review that fails twice halts the run, and a merge that cannot trust its input ends as `incomplete`. Neither one looks like "nothing found".

## What three runs showed

The target is a 330-line Node API with no dependencies: accounts, invoices, file downloads, password reset and a payment webhook. The eight bugs are ones you would meet in a real review, such as SQL injection in a filter, an invoice page that skips the tenant check, and a webhook that verifies the signature only when the caller sends one.

I ran it three times, each on a fresh copy of the same code. After the first run I had to rename the attack step's outcomes, which I explain below. In the third run I also gave the patching to the smaller model.

| Step | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| Findings reported | 8 | 8 | 8 |
| Rejected by `merge` | 0 | 0 | 0 |
| Second opinion | 7 confirmed, 1 refuted | 8 confirmed | 8 confirmed |
| Exploits proven by `red` | 7 of 7 | 8 of 8 | 8 of 8 |
| Patches needed to pass `green` | 1 | 1 | 1 |
| Attackers that got through | 0 of 6, one never attacked | 0 of 8 | 0 of 8 |
| How it ended | halted by the engine | `ready_for_review` | `ready_for_review` |
| My answer key | 7 of 8 closed | 8 of 8 closed | 8 of 8 closed |
| Time | 9 min 18 s | 10 min 28 s | 9 min 15 s |
| Tokens | 20.0 million | 22.6 million | 21.2 million |

The run in the opening is run 2. No attacker got past a first patch in any run, so no model ever had to go around the repair loop. The only patch that `judge` sent back was the bad one I wrote by hand. `merge` had nothing to reject either, and I tested it by feeding it made-up findings, which it threw out. In these runs the scripts were insurance, and they cost a few seconds each time.

The first run halted because of a word. I had given the attackers the outcomes `attacked` and `failed`. All six that had started could not get past the patch, and all six reported `failed`. To the engine that means the worker broke, so it retried them, and the first retry to give the same honest answer stopped the run. I replaced the outcomes with `patch_held`, `bypassed` and `failed`, and the next two runs went through. Outcome names are part of the interface, and a model reads them as plain English.

The finding that was refuted taught me more. The password reset token was a hash of the user's id, email and the current second, so anyone could compute it. In the first run the checker traced the calls and noticed that `main.js` never configures a mailer, and without one the app never creates a token at all. It refuted the finding, and it was right about the app as shipped. In the other two runs the checker confirmed the finding without mentioning the mailer. The exploit then worked, because my test setup does configure one.

So the same bug was dropped once and fixed twice, and both verdicts can be defended. It would become a real hole on the day someone connected email. It also shows the weak spot in my flow: a model's opinion can drop a finding without any test behind it. A `low` severity rating does the same, although no run produced one. Next time I would write the exploit for refuted findings too, and have a person read the ones where the test and the opinion disagree.

The `haiku` and `opus` names in my flow are aliases. In my setup they pointed to DeepSeek V4.1 Flash for the reviewers and Qwen4 Max for everyone else, except the fixer in run 3, so read the numbers as results for those models.

## When this is worth building

Twenty million tokens for 330 lines is a lot, even though that count includes cached reads. A single agent with a good prompt would probably have cost far less. I did not run that comparison, and it might have found the same bugs. What the flow adds is evidence you can rerun: a test file for every bug, and a script that shows it working before the patch and stopped after it.

I would build one when the job has many similar parts and skipping one matters, when a wrong "done" is expensive, or when the same job will run again next month and has to behave the same way. Audits, migrations, dependency upgrades and bulk refactors fit. The strongest signal is that you can name the check. If you can say "the old test fails, the new one passes, nothing else changed", you have a script, and the model step in front of it can be as creative as it likes.

I would not build one for a question, an exploration or a one-off edit you are going to read anyway. If you do not know the steps yet, let an agent work freely a few times first and watch what it does. The steps that come out the same every time are the ones to move into code.

Setting this up in ORC takes four steps. Register each script as a job, save the graph as a flow, use the built-in simulation to check the routing without calling a model, and then start it on a project. I have not published the billing app or this exact flow, but the [task flow docs](https://niradler.github.io/orc/docs/task-flows) cover every node type used here. The pattern does not need ORC either. Cloudflare's version is scripts and a skill file.

To start small, take a prompt you already run and split off its last line. Wherever it says "make sure that", write a script that makes sure, and give it an exit code. That is the same idea as [verification-driven development](/vdd-verification-driven-development), applied to each step of the job.

## What the scripts cannot fix

I wrote the app and I planted the bugs. They are textbook bugs in a small, clean codebase, and finding all eight there says little about how many would be found in yours. Three runs show how the flow behaves, but they are too few for a success rate.

A proof covers only what it tests. Eight attackers failing to break a patch is good evidence, and it is still models checking models, with the same blind spots if they share a model. When an attacker writes no file, "the patch held" is only its word. Nothing in the flow would notice a ninth bug that no reviewer reported.

The scripts also check less than they seem to. `red` sees that an assertion failed, not that the assertion was a fair one, so somebody should read the exploit tests. The stored hashes sit in the working copy, where only the prompt tells agents to keep out, and nothing runs `green` again after the attackers finish. Before using this on real code I would move that state somewhere the agents cannot write and add a final `green`.

The sandbox is thin. On Node 24, the permission flag stopped the exploit tests from writing files or starting processes, but it does not limit the network, and the agents themselves ran with normal access to the working copy. For code you do not trust, put the whole flow in a container.

So the last word still belongs to a person, which is why the final state is called `ready_for_review`. The flow ends with a small diff, eight exploits that used to work, and a record of who tried to break the fix. Whoever merges it can skip the agent's summary and run the evidence again.
