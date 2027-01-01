---
title: "Stop Asking Your AI Agent to Remember Every Step"
description: "A deterministic flow runs the steps in code and calls an AI only for the ones that need thinking. How to build one, which companies already work this way, and when a single agent is the better choice."
publishedAt: "2027-01-01T12:00:00.000Z"
updatedAt: "2027-01-01T12:00:00.000Z"
tags:
  - ai-agents
  - llm
  - orc
  - automation
  - claude-code
sourceUrl: "https://blog.niradler.com/stop-asking-your-ai-agent-to-remember-every-step"
originalUrl: "https://blog.niradler.com/stop-asking-your-ai-agent-to-remember-every-step"
cover: /media/stop-asking-your-ai-agent-to-remember-every-step/cover.png
coverAlt: "The words Let AI do the work. Let a script check it. Below them, three boxes joined by arrows: AI writes the fix, Script runs the test, Person approves it."
---

# Stop Asking Your AI Agent to Remember Every Step

A deterministic flow is a program that runs the same steps in the same order every time. Put an AI inside some of those steps and you get something useful: the AI does the parts that need thinking, and the program makes sure that nothing is skipped.

This post shows how to build one, which companies already work this way, and when you are better off with a single agent.

If you have used a coding agent for a while, you probably have a file of instructions for it. Run the linter. Run the tests. Don't touch the old migrations. The agent follows most of them most of the time, and the file grows by a line whenever it doesn't.

In a flow, those lines move out of the prompt and into code. "Run the tests" is no longer something the agent has to remember, because the program runs them and won't start the next step until they pass. The AI can still be wrong, and it can still write a bad test, but it can't skip a step or just say that the tests passed.

## A flow for fixing a bug

Here is one I built. The bug was in a small billing app, where an invoice for twelve hundred dollars said "1200 USD" when it should have said "1200.00 USD".

![Diagram of a flow for fixing a bug. An AI writes a test that shows the bug. A script checks that the test fails. An AI fixes the code. A script checks that the test passes. Another AI looks for a case that is still wrong and writes a test for it. A script runs that test. If a test fails after the fix, the work goes back to the AI that fixes the code. After four tries a person is asked. If everything passes, the fix is ready for a person to review.](/media/stop-asking-your-ai-agent-to-remember-every-step/flow.svg)

First an AI writes a test that shows the bug. A script runs the test, and it has to fail, because a test that passes before the fix proves nothing. Then an AI fixes the code and the script runs the same test again. This time it has to pass.

After that, a second AI looks for a case that is still wrong. It can't reject the fix by complaining about it. It has to write a test, and the script runs that one too. If the test fails, the fix goes back to be improved. After four tries the flow stops and asks a person.

I run this on [ORC](https://github.com/niradler/orc), my open source tool for running AI agents. This is the middle of the flow, shortened to fit here:

```js
nodes: {
  fix:    { kind: "agent", outcomes: ["patched", "blocked"], prompt: "Fix the bug..." },
  green:  { kind: "job", job_id: runTheTest },
  rework: { kind: "gate", loop: { while: { visits: { node: "fix", lt: 4 } } } },
},
edges: [
  { from: "fix",    to: "green",       when: { outcome: "patched" } },
  { from: "green",  to: "review",      when: { outcome: "passed" } },
  { from: "green",  to: "rework",      when: { outcome: "failed" } },
  { from: "rework", to: "fix",         when: { outcome: "body" } }, // try again
  { from: "rework", to: "needs_human", when: { outcome: "done" } }, // out of tries
]
```

The `agent` is an AI step, the `job` is a script, and the `gate` counts the tries. `review` is the second AI, and `needs_human` is where the flow stops and asks a person. The agent can only answer with one of the outcomes you gave it, so the flow never has to guess what a long, friendly message meant. The [flow docs](https://niradler.github.io/orc/docs/task-flows) cover the rest, including how to try out the whole path without running any AI.

You don't need ORC for this. A shell script that calls an agent, runs the tests and loops a few times is already a deterministic flow.

## Who else works this way

Stripe has coding agents that take a task and come back with a pull request. Their flows, which they call [blueprints](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), mix agent steps with plain code. Writing the feature is a job for the agent. Running the linters and pushing the branch is code. If the tests fail after the first push, the agent gets one more chance, and after the second push the branch goes to a person either way. Stripe's reason is a practical one: letting a model go round and round on failing tests costs money and helps less each time.

Airbnb had almost 3,500 test files to move from one testing library to another. They built a [flow that took each file through a series of checks](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/). When a check failed, the model got the error and the latest version of the file and tried again. A file only moved on when it passed, and people finished the last hundred or so by hand. They had expected the job to take a year and a half without AI, and finished in six weeks.

It isn't only for code. BILL [reads details from supplier invoices](https://www.bill.com/engineering/hyper-accurate-invoice-extraction-for-supplier-payments-plus), such as who sent the invoice and which customer it is for. Ordinary code recognizes the layout, and then a small model reads the fields using instructions written for that exact layout. If the model isn't sure, it must leave the field empty, and a person fills in the gap. An empty field costs someone a few minutes, while a wrong one could send the payment to the wrong account.

Security reviews fit too. Cloudflare's [security-audit-skill](https://github.com/cloudflare/security-audit-skill) has agents look for problems while scripts hand out the work and check the reports that come back. It is also the kind of job where my own flow earned its cost, which I'll get to below.

These jobs have little in common, but the work is split in the same way. The model handles what is hard to write as a rule, code handles the rest, and a person steps in when a check keeps failing or the model isn't sure.

## Splitting the work

I start by writing down the steps as if a careful person were doing them by hand. Then I ask of each step whether I could write the rule for it. Running tests, counting files, checking that a field is a valid date and opening a pull request all have rules, so they become scripts. Finding the cause of a bug or summarizing a customer's complaint doesn't, so an AI gets it.

Then I look at every AI step and ask how a script could catch it being wrong. For a code change, run a test. For a summary of twenty documents, check that all twenty are mentioned. For data taken from an invoice, check that the lines add up to the total. None of these proves that the work is good, but each one catches a mistake that an AI would happily report as done.

Last, I decide when the flow gives up. Every loop needs a limit and a person at the end of it. Without a limit, an agent that can't solve the problem will keep trying at your expense.

## When the flow gets in the way

I gave that invoice bug to a single agent as well. It changed one line, tested it and was done in under three minutes.

The flow made the same fix, and then the second AI went looking for trouble. It ordered a sextillion seats, which is a one with twenty-one zeros, and wrote a test showing that the invoice came out as "2e+22 USD". The script ran the test, the test failed, and the fix was rejected. Twenty-two minutes after the start I had special code for enormous numbers, a new database column and a migration for the old invoices.

Every step did what I had asked. The script was right that the test failed, but it had no way to know that nobody orders a sextillion seats. A flow follows your rules exactly, including the ones you forgot to write. Mine was missing a sentence about what a normal order looks like.

![Bar chart of tokens used to fix the invoice bug, three runs each. One agent: 1.3 million, 1.5 million and 1.7 million, a one-line fix every time. The flow: 2.3 million for a one-line fix, 3.6 million with extra code nobody needed, and 8.7 million with a database change nobody needed.](/media/stop-asking-your-ai-agent-to-remember-every-step/runs.svg)

I ran each of them three times. The single agent made the one-line fix every time, and the flow did it once. Tokens are what you pay for when you use an AI model, and the flow used more of them in every run. For a fix I could check by looking at one invoice, it wasn't worth it.

The flow did better on a larger job. I hid eight security bugs in the same app and asked for all of them to be found and fixed, again three times each. The single agent fixed seven every time. It always noticed the eighth, and always decided that the app was meant to work that way. The flow made the agents write a test for each bug they suspected, and it fixed all eight in every run, for about seven times the tokens. It also had a second model as an extra reviewer on this job, so I can't say how much of the difference came from the scripts.

This was one small app and a handful of runs, so I wouldn't read too much into the exact figures. Both sides used Qwen4 Max, and the extra reviewer was DeepSeek V4.1 Flash.

## When I would use one

| The job | What I would use | Why |
| --- | --- | --- |
| A small fix | One agent | You can check it yourself in a minute |
| A question, or an idea to explore | One agent | You don't know the steps yet |
| The same change in hundreds of files | A flow | A script notices the file that was skipped |
| Work that repeats every day | A flow | You write the checks once and use them every time |
| Work where a mistake is expensive and a script can catch it | A flow | Nothing moves on until it passes a check |
| Work with fixed rules from start to end | A plain script | There is nothing for an AI to decide |

Before I build a flow now, I ask whether a script could tell me that the job is done. If it could, the flow has something solid to stand on. If the only check I can think of is asking another AI whether the work looks good, I stay with one agent and read the result myself.

The easiest way to start is with something you already ask an agent to do every week. Find the step you always check afterwards, and make a script check it before the agent is allowed to finish. Add another check when you find you need one.
