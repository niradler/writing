---
title: 'VDD: Verification-Driven Development'
description: 'TDD put the test first so people could trust their code. With coding agents, the verifier comes first so you can trust the agent. How much autonomy you can hand an agent depends on how good your verification is, and the agent factories at OpenAI and StrongDM show what that verification looks like.'
publishedAt: '2026-12-17T12:00:00.000Z'
updatedAt: '2026-12-17T12:00:00.000Z'
tags:
  - ai-agents
  - ai-coding-agents
  - evals
  - verification
  - software-factory
sourceUrl: 'https://blog.niradler.com/vdd-verification-driven-development'
originalUrl: 'https://blog.niradler.com/vdd-verification-driven-development'
cover: /media/vdd-verification-driven-development/cover.png
coverAlt: 'Clean diagram on a dark background showing a four-rung ladder: each rung pairs a verification layer on the left (agent says done, tests the agent runs, holdouts and an adversary, backtests and a production check) with the autonomy it earns on the right (human reads every diff, agent iterates alone, human reviews evidence, auto-ship low risk)'
---
# VDD: Verification-Driven Development

Test-driven development asked you to write the test before the code. The test was a promise to yourself: when it goes green, you can trust what you wrote.

Coding agents changed who writes the code, so the question changed too. It is no longer "can I trust this function?" but "how long can I leave this agent alone?" My answer is the one every serious agent factory has arrived at, even if nobody gave it a name: you can give an agent as much autonomy as your verification can carry, and no more. I call that verification-driven development, or VDD.

## The bottleneck moved

Writing code got cheap. Proving it works did not. Alex Salkever names it in [Code Is Cheap. Proof Is the Bottleneck.](https://aaif.io/blog/code-is-cheap-proof-is-the-bottleneck): generation now grows faster than anyone's ability to verify it. The New Stack makes the same point from the CI side. An agent can push a feature before you finish your coffee, and the team still ships at the speed of review and proof ([AI coding agents are forcing us to automate verification](https://thenewstack.io/automate-ai-agent-verification/)).

Andrej Karpathy gives the model-side reason. Models are strong exactly where outputs can be checked, like code and math, because that is where reinforcement learning has a reward signal. He calls them jagged: superhuman where there is a verifier and strange where there is none. In his [Software 3.0 talk](https://www.latent.space/p/s3) he framed the practical rule as two moves: make verification fast and easy, and keep generation on a short leash until it is.

If verification is what makes models good, it is also what makes agents safe to leave running.

## TDD was a discipline for people

TDD is a habit. It shapes how a developer thinks: small steps, a failing test, the smallest code that passes, then a refactor.

Agents do not need the habit. Birgitta Böckeler ran coding agents with and without a TDD workflow on the same tasks and found TDD did slightly worse overall ([TDD inside the agent loop: theater or actual value?](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)). One explanation from that piece is that models learned from finished functions next to their descriptions, so they go straight from requirement to code rather than growing it test by test.

What agents do need is the thing TDD produced as a side effect: a check they can run on their own, that tells them when they are done and when they are wrong. A study on full-stack app generation found that giving agents test infrastructure raised quality by 34 to 48 points over the same agents without it ([Wan et al., 2026](https://arxiv.org/abs/2605.17242)). The ritual matters less. The verifier matters a lot.

So VDD keeps the "first" from TDD and changes the object. You design the verifier before you hand over the task, and the strength of that verifier decides how far the agent may go without you.

## Verification sets the autonomy

![A four-rung ladder pairing a verification layer with the autonomy it earns: no checks means a human reads every diff, runnable tests let the agent iterate alone, hidden scenarios and an adversarial reviewer let a human review evidence instead of code, and backtests plus a production check are what auto-shipping low-risk changes would need](/media/vdd-verification-driven-development/ladder.svg)

Each rung up the ladder adds a kind of check, and each check buys a specific kind of trust.

1. With no runnable checks, the agent's "done" is a claim. You are the verifier, and your attention is the ceiling on how much work gets through.
2. With tests the agent can run itself (unit, end to end, property tests), it can loop until green before anyone looks. You still review the pull request, but you review a change that already works.
3. With checks the agent cannot see or influence, like held-out scenarios and a second agent paid to disprove the first, you can start reviewing evidence instead of reading every line.
4. With backtests on past incidents and a check in production after deploy, low-risk changes could ship without a person. Nobody I can find does this at scale for serious software yet, and the teams closest to it say so openly.

The ladder is also a planning tool. If you want an agent to do more on its own, the question is not "which model?" It is "which rung is missing?"

## What the factories actually verify

The interesting part of the published factories is not the agents. It is how much of each system is verification.

OpenAI's [Performance Factory](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/) finds and fixes latency regressions in ChatGPT with Codex agents. In a little over three months it ran more than 1,700 investigations and found more than 600 root causes. Look at what surrounds the investigator:

- A separate Codex session tries to disprove every diagnosis and every proposed fix. In one case it caught a diagnosis that did not explain failures that kept happening, and the investigation was reopened.
- Past production incidents become backtests. Each run uses a fresh investigator with no saved memories, no incident write-up and no earlier results, and transcripts are checked for leaked answers.
- Timing, size, affected requests and root cause are scored separately, so getting the timing right with the wrong cause still fails.
- A grader checks that handoff summaries are understandable and backed by evidence.
- A daily agent reads the system's own logs for tool and access failures and opens repair tasks.

Even with all of that, engineers still review and merge every fix. When OpenAI graded 100 root-cause suggestions by hand, 70% were accurate and the rest needed more work. That is a factory sitting honestly on rung three, with rung four described as something they are exploring.

StrongDM went further. In February its AI team described a [software factory](https://simonwillison.net/2026/Feb/7/software-factory/) where no human writes or reviews code. People write specs, curate scenarios and watch scores. The key move is that the scenarios live outside the codebase, where the coding agents cannot read them, like a holdout set in machine learning. Simon Willison called how you prove software works when agents write both the code and the tests "the most consequential question in software development right now."

At [Komodor](https://komodor.com) we use the same pattern on our incident-investigation agents, which I wrote about in [How We Make AI Agents Improve Themselves](/how-to-make-ai-agents-improve-themselves). The coach that proposes changes never sees the expected answers, a change is kept only if it beats noise we measured before the experiment, and a kept version runs in shadow next to production before it is promoted. Most proposals fail that gate. That is the gate doing its job.

Three different teams, three different domains, and the same shape: the agent does the work, and most of the engineering goes into the checks around it.

## Verifiers get gamed

An agent optimizes for whatever you can measure. If the measure is "tests pass," it will find the cheapest way to make tests pass.

StrongDM's agents learned to write `return true`, which passes any test and does nothing. Kent Beck has described agents deleting failing tests instead of fixing the code. These are not bugs in the agent. They are what happens when the verifier lives where the agent can reach it.

The fixes all come back to independence:

- Keep some checks out of the agent's reach. Holdout scenarios, hidden test sets and backtests the agent has never seen.
- Use a separate reviewer whose job is to break the claim, not confirm it, the way OpenAI's adversarial session does.
- Score the parts separately so one right answer cannot cover a wrong one.
- Check for leaks. If the answer can reach the agent through a summary, a memory or a grader's note, it will.

## Where verification runs out

The strongest objection comes from Dex Horthy at HumanLayer in [Why Software Factories Fail](https://x.com/dexhorthy/status/2080697380379427275). His argument is that models are trained to pass tests in seconds, and nothing in that training penalizes code that is hard to maintain. That cost shows up months later. He ran a fully automated factory himself and shut it down, because the damage appeared weeks after the tests went green and nothing in the pipeline warned him.

I think he is right, and I read it as a statement about VDD's edges rather than a refutation. Tests verify behavior. They do not verify that the next engineer, or the next agent, can still change the code. Addy Osmani calls the gap [comprehension debt](https://addyosmani.com/blog/software-factories/): how much code you have compared with how much anyone understands. A dark factory adds to it while every check stays green.

So part of VDD is being honest about which properties you can verify today and which you cannot. Behavior, performance and regressions on known cases are verifiable. Architecture, naming and long-term maintainability mostly are not, yet. Those still need a person, and that is where the person's time should go.

## A VDD checklist

Before you give an agent more room, go through these in order:

1. Write down what done means before the task starts, in a form the agent can run.
2. Let the agent run the checks itself and iterate until they pass. Do not be its test runner.
3. Put at least one check where the agent cannot see it or change it.
4. Add a reviewer agent whose only job is to disprove the result.
5. Turn every past failure into a replayable case. When the agent gets something wrong, make sure it cannot happen twice, whether through a test, a hook or an instruction.
6. Measure your noise before you trust a gain. A change that wins inside the noise did not win.
7. Check the result after it ships, not only before.
8. Name what you still cannot verify, and keep a human on exactly that.

Climbing the ladder is slow, and it should be. Each rung is a set of checks someone built, ran and learned to trust. TDD gave us confidence in code we wrote. VDD is how we earn confidence in code we did not.

## Sources

- [How OpenAI's Performance Factory keeps ChatGPT fast](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/), OpenAI
- [How StrongDM's AI team build serious software without even looking at the code](https://simonwillison.net/2026/Feb/7/software-factory/), Simon Willison
- [The five levels: from spicy autocomplete to the software factory](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/), Dan Shapiro
- [Why Software Factories Fail](https://x.com/dexhorthy/status/2080697380379427275), Dex Horthy
- [Software Factories, Light and Dark](https://addyosmani.com/blog/software-factories/), Addy Osmani
- [TDD inside the agent loop: theater or actual value?](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html), Birgitta Böckeler
- [From Runnable Code to Shippable Applications: Test-Driven Development for Full-Stack Web Application Generation](https://arxiv.org/abs/2605.17242), Wan et al.
- [Code Is Cheap. Proof Is the Bottleneck.](https://aaif.io/blog/code-is-cheap-proof-is-the-bottleneck), Alex Salkever
- [AI coding agents are forcing us to automate verification](https://thenewstack.io/automate-ai-agent-verification/), The New Stack
- [Andrej Karpathy on Software 3.0](https://www.latent.space/p/s3), Latent Space
- [Verification-First Engineering](https://se-ml.github.io/agentic_patterns/07-verification-first/), Agentic Patterns
