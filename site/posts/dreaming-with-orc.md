---
title: 'How I test what my coding agents learn with ORC'
description: 'Inside my weekly dreaming flow in ORC, from checking repeated corrections to testing proposed skill changes in nir-bench before I approve an update to nir-way.'
publishedAt: '2026-12-20T12:00:00.000Z'
updatedAt: '2026-12-20T12:00:00.000Z'
tags:
  - ai-coding-agents
  - evals
  - harness-engineering
sourceUrl: 'https://blog.niradler.com/dreaming-with-orc'
originalUrl: 'https://blog.niradler.com/dreaming-with-orc'
cover: /media/dreaming-with-orc/cover.png
coverAlt: 'A proposed skill change goes through a benchmark and human approval before installation.'
---

# How I test what my coding agents learn with ORC

If I correct a coding agent five times in one session, how many examples do I have?

One. I might be trying to get the agent past a single bad assumption. Counting each message as another vote would give my most frustrating afternoon a lot of influence over how an agent works next week.

I call the process of going back over those sessions **dreaming**. Every Friday, ORC runs a flow called `weekly-learn`. It records what went wrong and proposes changes to `nir-way`, my collection of skills and agent profiles. I get to see how the proposed instructions perform on a benchmark before I decide whether to install them.

The model weights stay the same. The part I'm changing is the [agent harness](/harness-engineering), specifically the instructions an agent gets when it starts work.

## A user message can come from a machine

Reading the user side of a transcript sounds like a reasonable way to find out what I asked for. It picks up scheduled prompts, summaries from context compaction and messages relayed by ORC. If a scheduled job repeats the same instruction every week, it can look like a remarkably consistent preference.

So the first pass is code. It keeps the main thread, filters out machine-generated turns and skips unchanged sessions. Then a model reads each new digest without tools and returns structured labels. For a proposed preference I want both the passage that supports it and the rule the model inferred.

Those are two separate things to check. A script looks for the passage in the digest. A second model groups similar observations, then code counts the distinct sessions in each group. A perfectly accurate quote can still lead to a terrible generalization.

For an inferred rule I look for three independent sessions. Two are enough if one contains an explicit rule or a saved feedback memory. A rule I write by hand takes precedence over anything mined.

## What ORC does every Friday

![ORC records evidence separately from the proposed skills it tests and sends for review and approval.](/media/dreaming-with-orc/weekly.svg)

The first useful output of the run is a private ledger of preferences, lessons and mistakes. ORC runs the sync and mining scripts, then records the ledger before asking a curator agent to edit anything. I can reject the entire proposal and still have that week's evidence next time.

The curator has to decide where a lesson belongs. A review instruction can go in the reviewer profile. A procedure that only applies to one task can live in a skill. A fact about a project belongs in the knowledge base. Putting all three in the instructions every agent loads would make a writer read about code review before drafting a paragraph.

ORC gives the curator a place to leave the proposed edits and a scratchpad where I can read the proposal. The benchmark runs against the staged skills. A reviewer starts with fresh context and checks the evidence, the wording and whether the change belongs in that skill. Then the flow waits for my decision.

## How I turn a correction into a benchmark

I built `nir-bench` around a question I can ask twice. Given the original task, would the agent still need the correction?

Here's a synthetic example. Give an agent a tiny repository with a broken link in the README and ask it to fix the link. Include a generated copy of the documentation and a build script. The mistake I want to catch is editing only the generated copy.

If I put "edit the source and rebuild" in the prompt, I've given away the answer. Instead, the verifier can rebuild the docs in a clean directory and check the link in the output. It can also check whether the agent touched unrelated files. A diff that looks right before the build can fail immediately afterward.

Each task has a small fixture, an instruction, checks and a reference solution. I use Harbor to run the tasks. Before a new task counts, Harbor runs the reference solution through the verifier. It has to score 1.0.

If it fails, I have a problem with the test or the reference solution to sort out first.

I prefer executable checks for anything I can observe in files, tests or the final response. For the rest I use a judge with yes-or-no rubric questions. I can compare a plain agent with one given a profile and skills. The weekly update has a different baseline.

## Why new tasks don't get a vote on regressions

The curator can propose up to three new tasks a week. Suppose the new instructions solve all three but make the reviewer worse on last week's tasks. A single average across the expanded suite could hide that.

The weekly script compares each role against its accepted average on the same previously accepted tasks. It flags a drop of more than 0.07 in any role. If any accepted task is missing a score, the check fails. New tasks get reported separately.

If I approve the change, the final step installs the skills, records the accepted scores and adds an entry to the benchmark history. That's the baseline the next proposal has to clear.

## What can still slip through

A role average can hide a regression on a single task. A passing reference solution shows that the checks are possible to satisfy. It says very little about whether a bad solution can pass too.

For the README example, I'd try the broken solution on purpose. Edit the generated file, leave the source alone and run the verifier. If that passes, I'd fix the benchmark before spending another Friday tuning the skill.
