---
title: "Rebuilding my local inference setup turned into research"
description: "Running Qwen4 at 256K on an RTX 4090 led to experiments with expert caching, memory placement and speculative decoding. The results showed useful speed gains and concrete answer regressions."
publishedAt: "2026-12-07T12:00:00.000Z"
updatedAt: "2026-12-08T23:16:17.000Z"
tags:
  - llm
  - gpu
  - local-inference
sourceUrl: "https://blog.niradler.com/rebuilding-local-inference"
originalUrl: "https://blog.niradler.com/rebuilding-local-inference"
cover: /media/rebuilding-local-inference/cover-research.png
coverAlt: "Expert-weight tiles move from a RAM rack into a 24 GiB GPU tray, illustrating Qwen4 expert caching and memory placement on one RTX 4090."
---

# Rebuilding my local inference setup turned into research

I tested Qwen4 with nearly 256K tokens of input on a 24 GiB RTX 4090. Expert caching and larger input chunks shortened long requests, while one of the fastest decoding profiles produced worse answers. Getting a useful local setup meant measuring where the time went and reading what the model actually returned.

## A model file fitting is only the beginning

The initial stress target was capacity for one 262,144-token conversation, while reserving 1,536 MiB of free GPU memory for the desktop. That was a chosen margin, not a universal minimum. A token is a unit of text. The tests filled nearly all that capacity rather than checking only whether the model loaded.

Three things compete with the desktop for GPU memory: model weights, conversation state, and temporary calculation buffers. The conversation state is called the KV cache. It retains earlier attention calculations so the model can continue without rebuilding everything.

Moving data into RAM or storage saves GPU space, but introduces waiting. Processing the input is **prefill**. Generating the answer is **decode**. I measured both, plus total request time and an identical replay that could reuse the earlier prompt state.

## Different parts of the model need different loading rules

Qwen4 is a mixture-of-experts model. Inside each expert layer, a learned router chooses eight of 256 expert networks for each token. Think of conditional function dispatch over numeric arrays. The next token can choose different experts, so the unused ones cannot be thrown away.

![A simplified MoE layer uses attention, selects two of four experts, and combines their outputs. Qwen4 selects eight of 256. Shared experts and other layer operations are omitted.](/media/rebuilding-local-inference/moe-routing.svg)

That suggests a bounded cache: retain useful expert weights on the GPU, then fetch or calculate a missing expert elsewhere. A dense layer still uses its main weights for every token, so it offers a different placement problem.

The tested model also has an Engram table: learned numeric rows addressed using short sequences of adjacent tokens, called n-grams. The developer analogy is a read-only indexed file. The runtime reads selected rows, and the operating system can serve repeated reads from its RAM file cache. It needn't read the whole table from disk for every token.

## Caching and larger input chunks helped different workloads

Using Qwen4-35B-A3B UD-IQ4_XS GGUF weights, I tested expert caching in Unsloth Studio's llama.cpp build 13019. On 261,632 input tokens and 64 generated tokens, adding a 256 MiB expert cache cut fresh latency from 115.62 to 84.95 seconds at the same loader reserve. Both had two runs. The cache profile retained 2,213 MiB directly measured free VRAM. Fresh requests started after model loading, without reusable prompt state.

The December 8 follow-up tested larger microbatches, the chunks of input processed together. On installed Studio build 13029, three runs per side gave:

| Microbatch   | Fresh request | Output speed | Identical replay |
| ------------ | ------------: | -----------: | ---------------: |
| 512 tokens   |      84.806 s |  77.63 tok/s |          0.973 s |
| 1,024 tokens |      63.988 s |  73.14 tok/s |          1.036 s |

These use the same 261,632/64 native workload, Q4 KV, 256 MiB expert cache and speculation off. Fresh latency fell 24.5%, while decode and replay slowed. Both scored 8/9 on reasoning with thinking enabled and passed the memory floors. Larger chunks helped long fresh inputs at a cost to other request types.

An earlier [Strata](https://github.com/Niko1221/Strata) comparison completed a 260,835-input/30-output retrieval in 37.10 seconds against 141.64 seconds for the then-untuned Studio profile. Both recovered the codes across two runs. That dated whole-configuration comparison is preserved in the <a href="/media/rebuilding-local-inference/evidence.md" download>original evidence</a>, rather than treated as a ranking of today's tuned engines.

## Compare vision and text under the same workload

The December 9 comparison held the Qwen4 weights, source vision projector and 128K context capacity fixed. Ollama v0.40.21 used Q4_0 KV, while Seppia v0.6.3 through Unsloth Studio used Seal2 with no drafter. Both had vision enabled. Each row is the median of three short-input, 512-output-token requests, with thinking off. Decode timing excludes time to first output.

| Output type |       Ollama |       Seppia |
| ----------- | -----------: | -----------: |
| Prose       | 112.69 tok/s | 210.82 tok/s |
| Code        | 115.82 tok/s | 200.48 tok/s |
| Explanation | 112.78 tok/s | 204.77 tok/s |

These are practical profile comparisons with different KV implementations. The allocated 128K capacity doesn't make them full-context generation rates. Sampled free GPU memory reached a minimum of 394 MiB for Ollama versus 3,859 MiB for Seppia.

Both engines passed two mock tool calls and the image fixture, and both scored 8/9 reasoning fields with thinking on. Seppia's default quantized vision path failed the image fixture, while its BF16 vision path passed. Precision choices need image checks as well as text checks. The <a href="/media/rebuilding-local-inference/update-2026-12-09.md" download>comparison evidence</a> records the conditions.

## Moving data can cost more than the saved memory

Faster NVMe reads reduce waiting when loading weights or fetching disk-backed model data. Calculations using data already in RAM or GPU memory don't depend on disk speed.

Preparing RAM for GPU transfers helped in a separate copy test. Pinned memory reached 23.919 GB/s against 17.857 GB/s for ordinary pageable memory. Overlapping copies with matrix calculations reduced a small fixture's time by 3.6% to 16.0%, with identical outputs. Those are measured mechanics, not demonstrated LLM speedups.

Windows also needs room against its commit limit, the memory it has promised to back. Eagerly loading the model without memory mapping failed that budget even after host memory recovered. Free VRAM alone wasn't enough to start.

## Speculative decoding accelerated short answers

I tested [Seppia](https://github.com/sfumato-ai/seppia) v0.6.3 on Windows with the same source GGUFs. It uses a different execution and precision policy, so shared weight files don't imply identical calculations.

Speculative decoding proposes several future tokens, then asks the main model to verify them. In [Seppia's Qwen4 implementation](https://github.com/sfumato-ai/seppia/blob/d42194aed7479cf794520764b5d1d5e0fd26c704/README.md), native MTP (multi-token prediction) uses the prediction module supplied with Qwen4. DFlash2 uses a separate smaller model to draft token blocks. Both depend on how many proposals the main model accepts.

The KV format is a separate choice about storing earlier attention calculations. FP8 KV uses eight-bit floating-point values. [Seal2](https://github.com/sfumato-ai/seppia/blob/d42194aed7479cf794520764b5d1d5e0fd26c704/docs/sealkv.md) compresses older KV blocks with two-bit codes plus metadata, while keeping recent state at higher precision. It saves cache memory and changes its numerical representation.

![MTP uses a built-in prediction module and DFlash2 a separate drafter. Qwen4 verifies their token proposals. Independently, FP8 and Seal2 determine how attention state is stored, producing combinations such as DFlash2 plus FP8 KV or DFlash2 plus Seal2 KV.](/media/rebuilding-local-inference/drafting-and-kv.svg)

On short coding prompts, it produced these median decode rates:

| Drafting   | KV format | Output speed |
| ---------- | --------- | -----------: |
| Plain      | FP8       | 227.23 tok/s |
| Native MTP | FP8       | 336.51 tok/s |
| DFlash2    | FP8       | 580.25 tok/s |
| DFlash2    | Seal2     | 568.05 tok/s |

Each row has three trials, 54 to 71 input tokens and exactly 512 output tokens, one request at a time, thinking off. Decode timing starts after the first output. Generated code wasn't executed, so this measures output speed rather than coding accuracy.

The earlier FP8 profiles retrieved all markers near full context but missed the chosen desktop-memory margin. Seal2 completed three fresh/replay pairs per profile at 260,839 input and 30 output tokens, around 20.3 to 20.5 seconds fresh. Plain Seal2 retained 2,609 MiB free. MTP Seal2 cleared that margin by only 40 MiB. On separate reasoning checks with thinking enabled, DFlash2 plus FP8 scored 8/9 fields and DFlash2 plus Seal2 scored 5/9, so the memory saving also needed an answer check.

That retrieval workload differs from Studio's forced 261,632/64 test, so their timings don't support a direct speedup percentage. The <a href="/media/rebuilding-local-inference/update-2026-12-08.md" download>Seppia evidence</a> separates short decode, full retrieval, replay and resource failures.

## Faster output still needed answer checks

Finding planted codes checks retrieval. I used three additional tasks to screen reasoning: a dependency schedule, a constrained allocation and stock reconciliation. They grade nine fields, with <a href="/media/rebuilding-local-inference/quality-fixtures.json" download>exact prompts and an independently computed answer key</a>.

The December 7 thinking-off baseline scored only 3/9. Cutting routing from eight experts to four improved prefill about 11% and still scored 3/9. But the allocation became infeasible, and the stock error grew from 65 to 106 units. The tied total hid worse answers.

The follow-up tested the model's thinking mode with equal 4,096-token output budgets. Enabling that reasoning mode improved those native fixtures from 3/9 to 8/9, at higher latency. Stock reconciliation remained wrong.

Seppia's DFlash2 plus Seal2 exposed another regression. With thinking on, plain Seal2 chose the correct allocation B,C,F. DFlash2 changed it to D,F, omitting F's required B. The score fell from 8/9 to 5/9. That combination lost a correct allocation despite its fast short-request generation.

## Choose by the work the engine needs to do

| If your workload is mostly...    | Compare these first                                                       |
| -------------------------------- | ------------------------------------------------------------------------- |
| Long, fresh documents            | Prefill and total request time. Larger microbatches helped here.          |
| Follow-ups sharing a long prefix | Cached replay and time to first output.                                   |
| Short text or code output        | Decode with plain, MTP and DFlash2 profiles, then grade the answers.      |
| Images and tool calls            | Projector precision and actual image/tool fixtures, alongside text speed. |
| Context near the memory budget   | KV format and peak free memory during the full request, not just loading. |

The 200-211 tok/s vision-capable comparison and the 580 tok/s text-only DFlash2 result describe different workloads and profiles. Thinking-on reasoning checks are also separate from thinking-off speed tests. Choose the comparison that matches your requests before choosing an engine.

## Recent expert use beat fixed popularity

I captured six short requests and replayed 39 aligned layers offline. Three requests supplied training profiles, and three were held out. At a cache capacity of 30% of each layer's expert weights, the fixed popular set covered 47.7% of requested expert bytes. LRU, which evicts the least recently used entry, covered 85.6%.

![At 30 percent per-layer expert capacity, offline byte coverage is 47.7 percent for fixed popularity, 78.4 percent for LFU, 85.6 percent for LRU and 90.3 percent for a future-aware oracle.](/media/rebuilding-local-inference/cache-policies.svg)

The oracle in the chart can read future accesses in the saved trace. It is an ideal offline comparison. The fixed set starts preloaded, while adaptive policies start empty. These percentages describe simulated byte hits, not inference speedups.

Predicting the next layer was weaker: a learned table guessed 18.8% of selected experts against 11.4% for fixed popularity. Most required experts were still missing.

The trace result gives a concrete candidate for a live engine test: retain recently used experts instead of a frozen popular set, then measure transfer time and check the answers. The [benchmark project](https://github.com/niradler/local-infernace-benchmarks), <a href="/media/rebuilding-local-inference/evidence.md" download>original research ledger</a> and <a href="/media/rebuilding-local-inference/update-2026-12-08.md" download>December 8 results</a> contain the experiments behind this article.
