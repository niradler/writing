---
title: "My AI Workflow Turned a One-Line Fix Into a Database Migration"
description: "I gave the same two jobs to one AI agent and to a team of agents that check each other. The team caught a security bug the single agent had explained away, and badly overbuilt a tiny fix. Here is when I would use each."
publishedAt: "2027-01-01T12:00:00.000Z"
updatedAt: "2027-01-01T12:00:00.000Z"
tags:
  - ai-agents
  - llm
  - orc
  - security
  - claude-code
sourceUrl: "https://blog.niradler.com/my-ai-workflow-turned-a-one-line-fix-into-a-database-migration"
originalUrl: "https://blog.niradler.com/my-ai-workflow-turned-a-one-line-fix-into-a-database-migration"
cover: /media/my-ai-workflow-turned-a-one-line-fix-into-a-database-migration/cover.png
coverAlt: "Two cards under the words I asked for a tiny fix. The One AI agent card says: changed one line, under 3 minutes. The My AI workflow card says: changed the database, 22 minutes."
---

# My AI Workflow Turned a One-Line Fix Into a Database Migration

The invoices in my test app didn't show cents. A bill for twelve hundred dollars said "1200 USD" when it should have said "1200.00 USD". The amount was right and it only looked wrong, so this was about as small as bugs get.

I asked an AI coding agent to fix it. It changed one line, tested it and was done in under three minutes.

Then I gave the same bug to a workflow I had built. In the workflow, several AI agents share the job: one fixes the bug, and another tries to prove that the fix is bad. Between them sit ordinary scripts, which run the tests and decide what happens next.

The first agent made the same one-line fix, and it was right. But the second agent's job was to find something wrong, so it kept looking until it did. It ordered a sextillion seats, which is a one with twenty-one zeros, and wrote a test showing that the total on that invoice came out as "2e+22 USD".

A script ran the test. The total really did print like that, so the fix was rejected.

Twenty-two minutes after it started, the workflow gave me special code for enormous numbers, a new database column and a migration for the old invoices. All I had wanted was the cents. I ran it two more times, and neither run went that far, but only one of them stopped at the one-line fix.

I could have thrown the workflow away right there. But I had also given both of them a harder job, and there the single agent made the same mistake every time.

## The agent found the bug, then explained it away

The harder job was a security audit. I wrote a small billing app, hid eight security bugs in it, and asked for all of them to be found and fixed. Afterwards I attacked the result with my own tests, which the agents never saw. I ran the whole thing three times with the single agent and three times with the workflow.

The single agent did well. It fixed seven of the eight bugs in every run. The one it left open was the same each time: you could order minus five seats.

A negative order has a negative price, so the app added money to your account as credit. Any customer could do that, as often as they liked. In a real billing app, that is free money.

The agent didn't miss this. It noticed the negative order in all three runs, and each time it decided that this was how the app was meant to work. One run called it "an explicit credit-note feature". I can see why, because the app does have code that turns a negative total into credit. But the agent never tried to abuse it, and nobody was there to disagree.

In the workflow, one agent reported the bug, a second one tried to argue it away and couldn't, and a third wrote an attack that worked. The workflow fixed all eight bugs in all three runs.

![Bar chart of tokens used per run. Security audit: find and fix 8 bugs, one agent: 3.8M, 7 of 8 bugs fixed; 2.3M, 7 of 8 bugs fixed; 3.4M, 7 of 8 bugs fixed. Security audit: find and fix 8 bugs, workflow: 23M, 8 of 8 bugs fixed; 27M, 8 of 8 bugs fixed, then asked a person for help; 21M, 8 of 8 bugs fixed. Tiny fix: show cents on an invoice, one agent: 1.3M, fixed; 1.5M, fixed; 1.7M, fixed. Tiny fix: show cents on an invoice, workflow: 8.7M, fixed, plus a database change nobody needed; 2.3M, fixed; 3.6M, fixed, plus extra code nobody needed.](/media/my-ai-workflow-turned-a-one-line-fix-into-a-database-migration/runs.svg)

That eighth bug wasn't cheap. Tokens are what you pay for when you use an AI model, and on the audit the workflow used about seven times as many as the single agent. On the invoice it also used more, and two of the three runs added code I didn't need.

## How the workflow checks itself

In the workflow, an AI never decides that its own work is good.

When an agent says it found a security bug, that is only an opinion. So the workflow asks for an attack, a small program that uses the bug to do something it shouldn't. A script runs the attack. If it works, the bug is real. After the fix, the script runs the same attack again, and this time it has to fail. The script also checks that normal customers can still use the app.

![Diagram of the audit workflow. One AI finds a bug, a second AI argues against it, and a third writes an attack. A script runs the attack to see if the bug is real. An AI fixes the bug, a script runs the attack again, and a new AI tries to beat the fix. If any attack still works, the bug goes back to be fixed again. After four tries a person is asked. If nothing works, the fix is ready for review.](/media/my-ai-workflow-turned-a-one-line-fix-into-a-database-migration/audit-flow.svg)

Then a new agent, which had no part in the fix, tries to break in another way. In one run, customers could print each other's invoices. The fix stopped them but made an exception for admins, so the new agent logged in as an admin from a different company and printed the invoice anyway. The script saw that attack work and sent the fix back.

I built this with [ORC](https://github.com/niradler/orc), my open source tool for running AI agents. Its [flows](https://niradler.github.io/orc/docs/task-flows) let you mix AI steps and scripts like this. Cloudflare does something similar in its [security-audit-skill](https://github.com/cloudflare/security-audit-skill), where AI agents review the code while scripts hand out the work and check what comes back. If you want to see the idea in somebody else's project, start there.

## Which one I would use

| The job | What I would use | Why |
| --- | --- | --- |
| A small fix | One agent | You can check it yourself in a minute |
| A question about the code | One agent | There is nothing to test |
| One bug that worries you | One agent and a test | Run the test before and after the fix |
| A security audit | A workflow | One bug explained away can cost you a lot |
| The same change in many places | A workflow | A script notices the place that was skipped |

I tested the small fix and the security audit. The other rows are my judgment from building this.

Before I build a workflow now, I ask whether a script could tell me that the job is done. "The attack worked before and fails now" is something a script can check. "The code is better" isn't. Without a real check, you are paying several AIs to agree with each other.

I would also tell the reviewer when to stop. I asked mine to find a problem, so it found one, even if it had to order a sextillion seats. The same instructions gave me a different result each time: once the database migration, once a clean one-line fix, and once some extra code I didn't need. A sentence about what a normal order looks like would probably have helped.

And I would keep a person nearby. In one audit, two of the tests the agents had written contradicted each other, so no fix could pass both. The workflow stopped and asked for help. The code was already right and one of the tests was wrong, but it took a person to say so.

## How far to trust this

This was one small app, the bugs were ones I planted, and three runs each is not many. I ran one of the workflow audits before I decided to compare the two, so it wasn't planned as part of the test. The token counts include text the models had already read once, which is usually billed at a lower price. Both sides used Qwen4 Max as the main model, and the audit workflow had DeepSeek V4.1 Flash as an extra reviewer.

I also can't say which part of the workflow made the difference. Maybe a single agent would catch the eighth bug if you told it to attack everything it is about to dismiss. That costs one more sentence in your prompt, so I would try it before building anything.

As for the invoices, they show cents now. They would also be correct for a sextillion seats, if anybody ever orders them.
