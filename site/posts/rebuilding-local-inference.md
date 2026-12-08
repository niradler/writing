---
title: "Rebuilding my local inference setup turned into research"
description: "Running Qwen4 at 256K on an RTX 4090 taught me what offloading costs, when caching helps, and why a 580 tok/s result still needs memory and answer checks."
publishedAt: "2026-12-07T12:00:00.000Z"
updatedAt: "2026-12-08T12:00:00.000Z"
tags:
  - llm
  - gpu
  - local-inference
sourceUrl: "https://blog.niradler.com/rebuilding-local-inference"
originalUrl: "https://blog.niradler.com/rebuilding-local-inference"
cover: /media/rebuilding-local-inference/cover-research.png
coverAlt: "Questions about model weights, memory and execution lead from Ollama on WSL to engine research, experiments and a usable local setup."
---

# Rebuilding my local inference setup turned into research

I wanted to run Qwen4 locally on my RTX 4090, including a nearly full 256K-token conversation. Getting there led me from an untuned Ollama setup on WSL into engine code and experiments. The useful gains came from deciding what stays in GPU memory, measuring the whole request, and checking the answers.

I started by asking ChatGPT whether I could load only the parts of a model needed next. It enthusiastically approved the ideas. The conversations became useful when I asked it to explain where they would fail: transfer cost, memory pressure, or changed calculations.

That became the research question: **how much can I move out of GPU memory before the waiting costs more than the saved space?**

::: info Updated December 8
This revision includes the follow-up experiments. It also corrects the storage description: the model files are on a Samsung 860 EVO SATA SSD. The earlier NVMe description was wrong.
:::

## A model file fitting is only the beginning

My workstation has a 24 GiB RTX 4090, an i7-14700K and 64 GiB of RAM.

I wanted a Windows chat interface, a local API for coding tools, vision using my existing model files, and memory released when idle.

The stress target was capacity for one 262,144-token conversation, with at least 1,536 MiB of GPU memory actually free during the request. A token is a unit of text. I tested full inputs too.

Three things compete with the desktop for GPU memory: model weights, conversation state, and temporary calculation buffers. The conversation state is called the KV cache. It retains earlier attention calculations so the model can continue without rebuilding everything.

Moving data into RAM or storage saves GPU space, but introduces waiting. Processing the input is **prefill**. Generating the answer is **decode**. I measured both, plus total request time and an identical replay that could reuse the earlier prompt state.

## Different parts of the model need different loading rules

Qwen4 is a mixture-of-experts model. Inside each expert layer, a learned router chooses eight of 256 expert networks for each token. Think of conditional function dispatch over numeric arrays. The next token can choose different experts, so the unused ones cannot be thrown away.

![A simplified MoE layer uses attention, selects two of four experts, and combines their outputs. Qwen4 selects eight of 256. Shared experts and other layer operations are omitted.](/media/rebuilding-local-inference/moe-routing.svg)

That suggests a bounded cache: retain useful expert weights on the GPU, then fetch or calculate a missing expert elsewhere. A dense layer still uses its main weights for every token, so it offers a different placement problem.

The tested model also has an Engram table: learned numeric rows addressed using short sequences of adjacent tokens, called n-grams. The developer analogy is a read-only indexed file. The runtime reads selected rows, and the operating system can serve repeated reads from its RAM file cache. It needn't read the whole table from disk for every token.

Reading [Strata's source](https://github.com/Niko1221/Strata) showed me implementations of ideas I had been discussing: expert placement, sparse table reads, and conversation state split between GPU and host RAM. I already had Strata installed. This time I started testing how it worked.

## Caching and larger input chunks helped different workloads

The December 7 engine comparison used the same Qwen4-35B-A3B UD-IQ4_XS GGUF weight files and the same retrieval prompt: 260,835 input tokens, 30 output tokens, three planted codes, two runs per engine, Q4 KV and speculation off.

Strata 0.2.28 finished in 37.10 seconds median. Unsloth Studio's llama.cpp build 13019 took 141.64 seconds. Both recovered the codes, but Studio's initial auto-fit profile crossed my free-memory floor. This compared whole configurations, including different placement and kernels, against a baseline I subsequently tuned. It doesn't establish a permanent engine ranking. The <a href="/media/rebuilding-local-inference/evidence.md" download>December 7 evidence</a> retains the failed profiles and memory accounting.

Tuning Studio produced useful gains too. In its separate native test, with 261,632 input tokens and 64 generated tokens, adding a 256 MiB expert cache cut fresh latency from 115.62 to 84.95 seconds at the same loader reserve. Both had two runs. The cache profile retained 2,213 MiB directly measured free VRAM.

The December 8 follow-up tested larger microbatches, the chunks of input processed together. On installed Studio build 13029, three runs per side gave:

| Microbatch   | Fresh request | Output speed | Identical replay |
| ------------ | ------------: | -----------: | ---------------: |
| 512 tokens   |      84.806 s |  77.63 tok/s |          0.973 s |
| 1,024 tokens |      63.988 s |  73.14 tok/s |          1.036 s |

These use the same 261,632/64 native workload, Q4 KV, 256 MiB expert cache and speculation off. Fresh latency fell 24.5%, while decode and replay slowed. Both scored 8/9 on reasoning with thinking enabled and passed the memory floors. Larger chunks are a candidate for long fresh inputs, with a cost for other request types. <a href="/media/rebuilding-local-inference/update-2026-12-08.md" download>December 8 settings, ranges and results</a> keep this separate from the independent build 12966 experiment.

## The disk and host-memory limits were real

The SATA correction changes the offloading budget. A read-only test measured about 0.548 GB/s for sequential reads and 0.0325 GB/s for random 4 KiB reads, at queue depth one across three samples. An assumption of 7 GB/s NVMe would badly understate this drive's cost.

Preparing RAM for GPU transfers helped in a separate copy test. Pinned memory reached 23.919 GB/s against 17.857 GB/s for ordinary pageable memory. Overlapping copies with matrix calculations reduced a small fixture's time by 3.6% to 16.0%, with identical outputs. Those are measured mechanics, not demonstrated LLM speedups.

Windows also needs room against its commit limit, the memory it has promised to back. Eagerly loading the model without memory mapping failed that budget even after host memory recovered. Free VRAM alone wasn't enough to start.

WSL complicated the diagnosis. Its host footprint changed while guest and container counters showed much smaller live allocations. A configured memory cap wasn't a fixed reservation. I needed both host and guest measurements before blaming containers. The <a href="/media/rebuilding-local-inference/update-2026-12-08.md" download>storage, transfer and loading evidence</a> records the conditions and failed attempts.

## More than 300 tok/s was real on short requests

I tested [Seppia](https://github.com/sfumato-ai/seppia) v0.6.3 on Windows with the same source GGUFs. It uses a different execution and precision policy, so shared weight files don't imply identical calculations.

On short coding prompts, it produced these median decode rates:

| Seppia FP8 KV profile               | Output speed |
| ----------------------------------- | -----------: |
| Plain                               | 227.23 tok/s |
| Native multi-token prediction (MTP) | 336.51 tok/s |
| DFlash2 drafter                     | 580.25 tok/s |

Each row has three trials, 54 to 71 input tokens and exactly 512 output tokens, one request at a time, thinking off. Decode timing starts after the first output. The slow first plain sample remains included. Generated code was capped and wasn't executed, so this measures output speed rather than coding accuracy.

MTP and DFlash2 propose future tokens for the model to verify. Their usefulness depends on the request and how many proposals are accepted.

Those FP8 profiles retrieved all markers near full context but failed the free-VRAM floor. Using Seppia's alternate compressed KV format, Seal2, completed three fresh/replay pairs per profile at 260,839 input and 30 output tokens, around 20.3 to 20.5 seconds fresh. Plain Seal2 retained 2,609 MiB free. MTP Seal2 passed with only 40 MiB above my floor.

That retrieval workload differs from Studio's forced 261,632/64 test. I haven't turned the two timings into a speedup percentage. The <a href="/media/rebuilding-local-inference/update-2026-12-08.md" download>Seppia evidence</a> separates short decode, full retrieval, replay and resource failures.

## Reading the wrong answers changed what I would keep

Finding planted codes checks retrieval. I used three additional tasks to screen reasoning: a dependency schedule, a constrained allocation and stock reconciliation. They grade nine fields, with <a href="/media/rebuilding-local-inference/quality-fixtures.json" download>exact prompts and an independently computed answer key</a>.

The December 7 thinking-off baseline scored only 3/9. Cutting routing from eight experts to four improved prefill about 11% and still scored 3/9. But the allocation became infeasible, and the stock error grew from 65 to 106 units. The tied total hid worse answers.

The follow-up tested thinking with equal 4,096-token output budgets. Thinking on improved those native fixtures from 3/9 to 8/9, at higher latency. Stock reconciliation remained wrong.

Seppia's DFlash2 plus Seal2 exposed another regression. With thinking on, plain Seal2 chose the correct allocation B,C,F. DFlash2 changed it to D,F, omitting F's required B. The score fell from 8/9 to 5/9. I rejected that combination as the default despite its fast short-request generation.

The earlier MTP depth-two profile had also lost a scheduling answer. The later Studio build retained 8/9 with MTP but took longer on its 16K workload. These are results for particular profiles, rather than evidence that speculation always harms quality. Full budgets and examples of wrong control answers remain in the evidence companions.

## The trace research gave me a smaller next experiment

My original idea was to keep a fixed set of popular experts on the GPU. Actual router logs challenged it.

I captured six short requests and replayed 39 aligned layers offline. Three requests supplied training profiles, and three were held out. At a cache capacity of 30% of each layer's expert weights, the fixed popular set covered 47.7% of requested expert bytes. LRU, which evicts the least recently used entry, covered 85.6%.

![At 30 percent per-layer expert capacity, offline byte coverage is 47.7 percent for fixed popularity, 78.4 percent for LFU, 85.6 percent for LRU and 90.3 percent for a future-aware oracle.](/media/rebuilding-local-inference/cache-policies.svg)

The oracle in the chart can read future accesses in the saved trace. It is an ideal offline comparison. The fixed set starts preloaded, while adaptive policies start empty. These percentages describe simulated byte hits, not inference speedups.

Predicting the next layer was weaker: a learned table guessed 18.8% of selected experts against 11.4% for fixed popularity. Most required experts were still missing.

On a separate small dense model running on CPU, staging weights as needed reproduced the reference scores for two fixed eight-token inputs with 72.4% fewer live weight bytes. It ran slower. That tested staged execution, without establishing an equivalent GPU-memory saving.

Together, those results point toward testing adaptive caching inside a live engine. A learned scheduler and portable model compiler remain hypotheses. The <a href="/media/rebuilding-local-inference/evidence.md" download>H1-H24 ledger</a> preserves the rest, including request-local table rows, layout experiments and failed scheduling ideas.

## What I use, and what remains unqualified

The setup I selected on December 7 pairs Unsloth Studio's interface and API with a separate local Strata process through a saved Custom connection. That worked around the installed package's managed-Strata limitation on Windows. I retained tuned Studio llama.cpp as a fallback. The follow-up candidates weren't silently promoted into those saved profiles.

A different Strata refresh profile failed the host commit floor on December 8 before timing could begin. The older successful runs remain historical results. Smaller explicit-cache refresh profiles still need qualification.

The Strata setup was also checked with a CPU vision projector. The memory-unload and download-retention details remain in the evidence companions.

::: details Other methods and the limits of this study

The broader Studio screen tested cache size, CPU expert placement and miss handling, KV precision, batching, Flash Attention and MTP. More CPU work or higher precision didn't consistently help. The December 8 F16/Flash-off profile failed the host commit floor.

A Nomic embedding experiment first silently fell back to CPU. After CUDA execution was verified, Q4 was 34.5% faster than F16 and Q8 was 7.9% slower on warm batches. Four semantic fixtures passed, but Q4 vectors changed measurably. This doesn't establish Qwen quantization quality.

NInfer initialization failed local resource qualification, so I have no reproduced throughput claim for it. Basalt's build rejected the RTX 4090 architecture. MFlashKV's hardware requirements excluded this workstation. External RTX 5090 benchmarks use different hardware and checkpoints.

A separate AtomicChat Qwen4 checkpoint passed full-context retrieval/resource checks, two mock tools and image extraction, with reasoning still at 8/9. It is a functional setup result for different weights.

These are single-workstation screens, mostly two or three performance repeats and three synthetic reasoning tasks. Fresh runs follow model loading, not a controlled cold-disk start. Sampled memory can miss peaks. Neither marker retrieval nor 8/9 reasoning certifies general coding, tool use or long-context accuracy. The <a href="/media/rebuilding-local-inference/update-2026-12-08.md" download>December 8 companion</a> records failures alongside completed measurements.
:::

Next I want to test cache replacement inside Strata with real transfer costs and answer checks. The [benchmark project](https://github.com/niradler/local-infernace-benchmarks) and the evidence companions are the starting point for that experiment.
