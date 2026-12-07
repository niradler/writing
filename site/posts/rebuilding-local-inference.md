---
title: "Rebuilding my local inference setup, one hypothesis at a time"
description: "How I researched model splitting, dynamic expert loading, and long-context inference, then tested the ideas on an RTX 4090. The results, failed shortcuts, and final Studio and Strata setup."
publishedAt: "2026-12-07T12:00:00.000Z"
updatedAt: "2026-12-07T12:00:00.000Z"
tags:
  - llm
  - gpu
  - local-inference
sourceUrl: "https://blog.niradler.com/rebuilding-local-inference"
originalUrl: "https://blog.niradler.com/rebuilding-local-inference"
cover: /media/rebuilding-local-inference/cover.png
coverAlt: "Fresh near-256K retrieval took 141.64 seconds in the tested Studio profile and 37.10 seconds in Strata, using the same Qwen4 weights on one RTX 4090."
---

# Rebuilding my local inference setup, one hypothesis at a time

I wanted a local model with a 256K context window on the RTX 4090 that also runs my desktop. Using the same Qwen4 weights, Strata processed a fresh near-full-context retrieval request in 37.10 seconds median. The initial Studio comparison configuration took 141.64 seconds.

Getting there involved more than choosing a faster server. I had to understand what occupies GPU memory, which parts of a model can move, and whether a promising optimization still produces useful answers.

This is the research path behind my rebuilt setup. I started with ways to improve inference, looked for frameworks that implement those ideas, and tested them on my workstation. Some experiments improved the daily profile. Others rejected assumptions I had started with.

The measurements below come from December 6 and 7, 2026. I have included a <a href="/media/rebuilding-local-inference/evidence.md" download>companion evidence file</a> with the study summaries, conditions, negative results, and quality checks. The original project is [local-infernace-benchmarks](https://github.com/niradler/local-infernace-benchmarks). Its name retains my original typo.

## Start with a constraint you can test

My workstation has an RTX 4090 with 24 GiB of VRAM, an Intel i7-14700K, 64 GiB of RAM, and local NVMe storage. It runs Windows. The GPU also drives the screen, so filling its memory to the last megabyte is a poor daily configuration.

The target was one 262,144-token context slot, with at least 1,536 MiB actually free at the sampled peak during inference. A token is a unit of text used by the model. A context slot holds the input and generated history for one active sequence.

I used the existing Unsloth Qwen4-35B-A3B UD-IQ4_XS GGUF shards. GGUF is the weight-file format used here. UD-IQ4_XS identifies this checkpoint's quantization format, which stores weights at reduced precision. Keeping the files fixed let me investigate runtime behavior without also changing the model's weight precision.

My earlier [inference-server comparison](/gpu-inference-servers-comparison-triton-vs-tgi-vs-vllm-vs-ollama) looked at server choices. This time the question was narrower: how should this model execute on this machine?

## A model needs more memory than its weight file

Weights are the learned numbers that define the model. During inference, the engine also needs temporary calculation space and persistent information about the conversation. The weights are only one part of the allocation.

![Four distinct allocations compete for GPU memory: model weights, conversation KV state, temporary workspace, and the desktop. RAM and SSD can hold selected offloaded data.](/media/rebuilding-local-inference/memory.svg)

The KV cache stores attention information from earlier tokens so the model does not have to calculate all of it again for each new token. Longer conversations increase this state. Temporary workspace depends on the kernels and how many input tokens the engine processes together.

This explains a confusing failure mode: a model can load successfully, then run out of useful desktop headroom while processing a large prompt. A startup memory estimate cannot certify every later allocation.

There are also two different speed problems. **Prefill** processes the input prompt. **Decode** generates the answer one token at a time. For a huge input and a short answer, prefill dominates. Improving the advertised generation rate can leave the actual request slower.

::: details Under the hood: weight precision and KV precision are separate

Quantizing weights reduces the bytes needed to store and read the model's learned parameters. Quantizing KV reduces the bytes used for conversation state. They affect different tensors and can select different kernels.

In these tests, the GGUF weights stayed fixed while KV changed between Q4, Q8, and F16. A higher-precision KV setting also changed automatic CPU/GPU placement because it consumed more of the shared memory budget. That experiment measures the usable configuration, including placement changes. It does not isolate numerical precision alone.
:::

## Splitting a model can mean several different things

I initially needed to separate ideas that often appear together in discussions of offloading.

A dense model uses its major layer weights repeatedly. You can keep some layers on the CPU, but then the CPU must calculate those layers or the runtime must transfer their weights. The work still has to happen.

A mixture-of-experts model, or MoE, has several expert networks inside a layer. A router selects which experts process each token. That creates an opportunity to keep frequently used experts on the GPU and fetch or calculate the others when needed.

![Three model-splitting strategies: place whole layers on CPU and GPU, cache selected MoE experts across RAM and GPU, or distribute work across multiple GPUs. Only the first two were tested on this workstation.](/media/rebuilding-local-inference/splitting.svg)

There is another kind of sparse access in the tested Qwen4 model: its Engram lookup table. A lookup needs selected rows, rather than the full table. Treating that table like a matrix that must always reside on the GPU wastes an opportunity to use memory differently.

Splitting across multiple GPUs is a separate option. Tensor parallelism splits tensor calculations, pipeline parallelism places stages on different devices, and expert parallelism distributes experts. Those approaches add communication between devices. This study used one GPU and cannot establish how well they scale.

The research question became more precise: can the engine manage each kind of data according to how the model accesses it?

## Dynamic loading means moving the required data at the right time

In the tested Qwen4 router, each token selects eight of 256 experts per layer. If an expert is already on the GPU, the engine can use it. If it is absent, the engine must fetch its weights or perform that calculation elsewhere.

A cache retains experts that are likely to be needed again. Eviction chooses what to release when the cache is full. Prefetch tries to move data before the calculation needs it.

![The router selects experts, the runtime checks GPU residency, and a miss loads weights or computes on the CPU. After execution, useful experts remain cached for later tokens.](/media/rebuilding-local-inference/expert-loading.svg)

The router's choice still matters. Keeping an expert because it is convenient is different from replacing the model's selected expert with a cached one. The first changes memory management. The second changes the calculation and needs a separate quality evaluation.

Nor can a runtime know every future router decision for free. A later layer depends on the hidden state produced by earlier layers. A prediction can prepare likely weights, but exact execution must still handle a wrong prediction.

::: details Under the hood: moving weights versus computing on the CPU

For a missing expert, transferring weights to the GPU competes with computing the expert on the CPU and transferring the smaller activation result. The better choice depends on matrix size, CPU speed, transfer bandwidth, queueing, and reuse.

The proposal gives an illustrative transfer bound. At an assumed effective 25 GB/s, moving 0.5 GB per token takes 20 ms before overlap. That is arithmetic about bandwidth, not a measured inference rate. A useful scheduler must reduce bytes or hide transfers behind useful calculation.

I tested a fixed policy that sent half the cache misses to the CPU. It slowed the full-context workload. That rejects this policy on this workload, while leaving a selective cost-based policy open.
:::

## Research the mechanism before choosing the framework

I organized the research around hypotheses, then looked for implementations and ways to disprove each hypothesis.

![Research proceeds through identifying the bottleneck, stating a hypothesis, finding an implementation, testing a controlled workload, and retaining or rejecting the approach based on latency, memory, and correctness.](/media/rebuilding-local-inference/research.svg)

The starting questions included whether a small hot set of experts exists, whether adjacent tokens reuse experts, and whether prefill and decode need different placement policies. I also wanted to know whether a graph could describe the computation independently of where its weights live.

The framework search had different roles:

| Tool or project                         | What I needed to learn                                         | Role in this study                                     |
| --------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------ |
| Unsloth Studio                          | Model management, a local UI, and client integration           | Daily interface and managed llama.cpp baseline         |
| llama.cpp and llama-server              | CPU/GPU placement, KV formats, expert caching, and speculation | Direct configuration experiments                       |
| Strata                                  | Model-specific execution, expert residency, and memory tiering | Same-GGUF alternative engine on the 4090               |
| PyTorch and Transformers                | Metadata-only construction and reference model operations      | Small dense correctness experiment                     |
| Other sparse and heterogeneous runtimes | Existing approaches and possible baselines                     | Research candidates, without a local performance claim |

Studio is the application I interact with. llama-server exposes an HTTP service around llama.cpp inference. Strata supplies a different inference path. An OpenAI-compatible API makes clients easier to connect, but says nothing about how an engine executes a model.

That separation let me keep Studio while testing a separate engine behind a saved Custom connection.

::: details For the curious: why llama-server flags do not reproduce Strata

Some techniques overlap. The tested Studio llama.cpp build already had a bounded expert cache, CPU/GPU placement, quantized KV, lazy Engram reads, and speculative decoding options. I used those capabilities before considering new engine work.

Strata's tested Qwen4 path combined a derived model layout, a 32K GPU-resident KV window with the rest in pinned host memory, phase-specific expert placement, and 4,096-token prefill chunks. Its low-level execution differs from the llama.cpp path in the comparison.

A server flag can select a behavior the engine implements. It cannot add a new packed weight layout, data-transfer schedule, or CUDA kernel. Reproducing the complete execution path would require implementation work and numerical validation. The comparison does not prove that llama.cpp could never implement the same ideas.

If you enjoy reading this code, start with Strata's [architecture notes](https://github.com/Niko1221/Strata/blob/main/docs/HOW_IT_WORKS.md) and [engine directory](https://github.com/Niko1221/Strata/tree/main/engine). Follow how weights become runtime data, how a router selection reaches the expert cache, and where copy completion must precede CUDA execution. Then inspect how the engine changes placement between prefill and decode.

These are useful reading questions, rather than claims that I audited every kernel. The engine comparison measures the combined system. It does not assign a percentage of the speedup to CUDA kernels or any other individual mechanism.
:::

## Test capacity, speed, and quality separately

The main performance tests ran sequentially, with one full-size engine active at a time. The workstation used CUDA driver 610.88. The matched engine comparison used Studio 2026.12.3 with llama.cpp build 13019, and Strata 0.2.28 with CUDA engine 0.1.75.1.

I used two workloads that answer different questions:

1. The OpenAI-compatible retrieval comparison sent the same text to both engines. Both reported 260,835 input tokens and returned the three required codes in 30 output tokens. The codes appeared near the opening, middle, and end. Speculation was off.
2. The native Studio capacity probe used 261,632 input tokens and forced 64 generated tokens. It checked a verification code, truncation, and token accounting. This was the full-length test for the daily profile.

Each fresh prompt had a changed opening to avoid accidental reuse from an earlier trial. An identical replay then measured prefix caching. Here, "fresh" means a new prompt after the model is loaded. It does not mean a cold SSD or an unloaded model.

Most tuning rows have two repetitions. That is enough for a screening comparison and an observed range. It cannot support a p95 latency claim.

I also ran a small reasoning check, separately from retrieval. It had three tasks and nine scored fields: a dependency schedule, a constrained allocation, and stock reconciliation with relevant records spread through a longer input. Temperature was zero, the seed was fixed, thinking was disabled, and the answer budget was 384 tokens.

Retrieving a code demonstrates that a request reached and used those positions. It does not demonstrate reliable reasoning across a 256K context.

## Strata completed matched fresh retrieval about 3.8 times as fast

Both engines used the same verified GGUF shards, Q4 KV, one 256K slot, and no speculation. Each returned all three codes in both fresh trials.

| Matched API workload        |     Studio llama.cpp |               Strata |
| --------------------------- | -------------------: | -------------------: |
| Fresh request, two trials   |   134.44 to 148.85 s |     36.50 to 37.71 s |
| Fresh median                |             141.64 s |              37.10 s |
| Fresh prefill               | 1,936 to 1,952 tok/s | 6,990 to 7,238 tok/s |
| Identical replay            |      1.25 to 10.40 s |       0.26 to 0.44 s |
| Estimated minimum free VRAM |              822 MiB |            1,643 MiB |

![Two bars compare fresh matched retrieval: Studio at 141.64 seconds and Strata at 37.10 seconds. Both used 260,835 input tokens and returned 30 tokens. Studio crossed the selected desktop memory floor.](/media/rebuilding-local-inference/engine-comparison.svg)

This was a comparison between working configurations, with different placement and execution strategies. Memory headroom was not matched. The Studio configuration crossed my desktop floor and had highly variable decode speed. Its result establishes what that configuration did, rather than a universal limit for llama.cpp.

The original sampler also needed correction. It calculated total memory minus used memory, which included approximately 422 MiB reserved by the driver. The table above subtracts that observed reservation. Later trials sampled NVIDIA's free-memory counter directly.

A later Strata run with a larger 2,560 MiB reserve completed the same near-full retrieval in 37.88 seconds, with 1,891 MiB directly measured free. That is one follow-up run. It addresses headroom without pretending to be another two-run median.

## A small expert cache improved the daily Studio profile

I still wanted a good Studio-managed configuration. At a 4,352 MiB load-time fit target, adding a 256 MiB GPU expert cache improved the native full-context workload.

| Studio native workload              | No expert cache | 256 MiB expert cache |
| ----------------------------------- | --------------: | -------------------: |
| Fresh median, two trials            |        115.62 s |              84.95 s |
| Fresh prefill                       |     2,289 tok/s |          3,116 tok/s |
| Decode                              |      73.0 tok/s |           76.1 tok/s |
| Identical replay                    |          1.14 s |               0.99 s |
| Directly measured minimum free VRAM |       2,535 MiB |            2,213 MiB |

The cache reduced fresh wall time by 26.5% while retaining more than my required desktop margin. These are the 261,632-input, 64-output native tests. They belong in their own table, separate from the 30-token API comparison.

A faster earlier configuration used a 384 MiB cache and a smaller reserve. It finished in 62.58 seconds, but left only about 1,074 MiB free after the driver correction. I did not choose that configuration for daily use.

Forcing half of that configuration's cache misses onto the CPU increased fresh latency to 107.96 seconds. More CPU participation did not help here.

The saved daily alias also needed its own check. A new client-triggered load used the intended settings, answered a basic text request, and identified the red and blue halves of a PNG. An independent full-context run then took 112.07 seconds and left 2,265 MiB free. That slower validation run remains part of the result. The tuned 84.95-second median is not a latency guarantee.

## Faster generation sometimes made the request worse

The 16K screening tests ran with a 256K slot allocated and forced 256 output tokens. They helped separate prefill from generation before attempting a full-length run.

| Setting at the same 4,352 MiB fit target | Fresh wall time |     Prefill |      Decode |
| ---------------------------------------- | --------------: | ----------: | ----------: |
| Q4 KV control                            |         10.60 s | 2,288 tok/s |  77.7 tok/s |
| Larger microbatch                        |          8.45 s | 3,212 tok/s |  76.7 tok/s |
| MTP depth two                            |         13.14 s | 1,512 tok/s | 112.3 tok/s |
| F16 KV                                   |         16.55 s | 1,270 tok/s |  70.5 tok/s |
| F16 KV, Flash Attention off              |         32.74 s |   620 tok/s |  43.1 tok/s |

A microbatch is the chunk of prompt tokens physically processed together. Increasing it helped this screen, but I had not qualified that setting at full 256K. The saved profile retains the tested default batch sizes.

Multi-token prediction, or MTP, proposes tokens that the target path verifies together. In this screen, depth two improved decode by about 45%, yet the complete fresh request took 24% longer. Extra work and changed placement reduced prefill speed.

The [llama.cpp speculation documentation](https://github.com/ggml-org/llama.cpp/blob/master/docs/speculative.md) explains the general draft-and-verify approach. My deployment check also found a quality difference: the depth-two profile scored 1/9, compared with the control's 3/9. It started a dependent task at minute three even though a prerequisite ended at minute four.

That observation does not establish that speculative decoding inherently reduces quality. Enabling it changed the tested deployment configuration. Diagnosing the discrepancy needs token and logit comparisons, with the other execution changes isolated.

## A passing retrieval test can hide a bad answer

I separately tried reducing the number of selected experts from eight to four. Prefill improved by about 11%, but the model's calculation had changed.

Both profiles scored 3/9 on the reasoning check. Their answers were still meaningfully different. The eight-expert allocation was feasible, although below the optimum. The four-expert JSON exceeded the budget and omitted a prerequisite. It mentioned the optimum later in prose without correcting the requested JSON.

For the stock task, the correct closing quantity was 109. The eight-expert answer gave 174, and the four-expert answer gave 215. The absolute error increased from 65 to 106 units.

The control already made mistakes. An equal score could therefore conceal a worse mistake in an already failing field. I kept the ordinary eight-expert routing and left MTP off in the daily profile.

::: details Under the hood: inspect the grader as well as the model

The answer key computed the schedule, enumerated all feasible allocation subsets, and calculated the stock balance independently. The optimal allocation was B, C, and F, with cost 12 and value 32. The stock result was 204 released, 109 closing, nine full packs, and one remaining unit.

A later Strata vision-enabled response contained an incorrect JSON object followed by a corrected one. The original parser rejected the combined text. Taking the last complete JSON object changed the recorded assessment to 6/9. Both assessments were retained.

That is a grading-policy correction. It does not demonstrate that enabling vision improved reasoning. The companion includes the exact synthetic fixtures and expected fields so readers can inspect what these scores mean.
:::

## Router traces rejected the small static hot-set assumption

The runtime experiments showed useful configurations. I also wanted evidence about the proposed mechanisms.

I captured real router choices on six short requests covering code, translation, math, support, graph algorithms, and science. Three requests trained the profiles. Three were held out, reserved for evaluation. Thirty-nine layers had reconciled request boundaries and entered the analysis.

Then I replayed those traces with different cache policies. LRU evicts the least recently used expert. LFU favors frequently used experts. The offline oracle knows future accesses, so it provides a comparison that a live policy cannot directly implement.

![At a 30 percent per-layer expert cache budget, frozen frequency covers 47.7 percent of routed bytes, online LFU 78.4 percent, LRU 85.6 percent, and a future-aware oracle 90.3 percent. These are offline replays.](/media/rebuilding-local-inference/cache-policies.svg)

My initial hope was that keeping 30% to 40% of experts resident could approach a 90% hit rate. A fixed hot set failed that target: it covered 47.7% at 30% capacity and 57.2% at 40%. Adapting to recent accesses worked much better.

Adjacent tokens reused experts. Previous-token choices recalled 44.0% of the next token's same-layer selections, compared with 27.0% after shuffling token order. That supports investigating locality.

Predicting the next layer was harder. A learned transition table recalled 18.8%, compared with 11.4% for fixed frequency. It improved the baseline but still missed most experts. I would need useful lead time and a measured end-to-end gain before enabling that predictor as a prefetch policy.

::: details Under the hood: what the replay can and cannot establish

At 30% capacity, LRU had 14.4% misses and the oracle had 9.7%. That leaves roughly one-third fewer misses available to an ideal future-aware policy in this replay. It does not imply one-third lower request latency.

The replay assumed equal-sized entries within each layer and fixed per-layer capacity. Online policies started empty, while static rankings started resident. A compulsory miss is the first access before an expert has entered the cache. Those misses explain why cold LRU did not reach 100% coverage even at full capacity.

A four-expert page layout reduced modeled page accesses by 10.4%. Physical reads and read amplification remained unmeasured. An expert-affinity scheduler reduced misses by only 0.38% and made the maximum dispatch gap worse. Neither result established a live serving gain.
:::

## A graph can separate computation from weight residency

I tested the smallest useful version of the graph idea on Qwen2.5-0.5B. The compiler built model metadata without initially materializing the weights, then executed the embedding, decoder blocks, normalization, and output projection in stages.

Across two fixed eight-token sequences, staged execution matched every reference logit. Logical live parameter bytes fell by 72.4%. The forward pass took 0.487 seconds instead of 0.150 seconds. Staged timing includes weight materialization during execution. The resident reference starts after its weights have loaded.

That is a real memory and latency tradeoff. It is also a small CPU correctness experiment. The byte count excludes file cache, activations, and allocator pages. It does not establish a 72.4% reduction in process RAM or GPU memory, and it does not validate an MoE graph executor.

Two other tests explored the data movement. Reconstructed Engram row accesses showed much stronger locality within a synthetic request than across requests. A separate CUDA copy-and-multiply test found 10% to 15% lower median latency from double buffering at two activation sizes, and essentially no benefit at another.

Those observations justify more targeted experiments. They do not add up to a finished learned runtime.

## The setup I ended with

Studio remains the local interface and client endpoint. The saved `qwen4-256k` alias uses the existing GGUF shards and vision projector.

| Daily Studio setting         | Saved value                                |
| ---------------------------- | ------------------------------------------ |
| Context and concurrency      | 262,144 tokens, one slot                   |
| KV and attention             | Q4 KV, Flash Attention on                  |
| Memory placement             | Automatic fit, 4,352 MiB load-time reserve |
| Expert cache                 | 256 MiB                                    |
| Logical batch and microbatch | 1,024 and 512                              |
| Sparse lookup                | Lazy Engram reads                          |
| Routing and MTP              | Eight experts, MTP off                     |
| Idle unload                  | 120 seconds, release chat KV state         |

Strata is available through a saved Studio Custom connection and a separate Windows runtime. I tested it both without vision and with the vision projector on the CPU.

| Strata at a 2,560 MiB reserve | Fresh text request | Directly measured minimum free VRAM |
| ----------------------------- | -----------------: | ----------------------------------: |
| Text only                     |            37.88 s |                           1,891 MiB |
| CPU vision projector enabled  |            37.30 s |                           2,162 MiB |

Each row is one run with the same 260,835-input, 30-output retrieval workload. Both recovered all three codes. The vision profile also passed direct and Studio-proxied image checks. This screen found no material text slowdown, but changing desktop use and one run per setting prevent attributing the memory difference to vision.

The tested Strata profile used a 2,560 MiB reserve, a 32,768-position GPU KV window, 4,096-token prefill chunks, and disabled native and suffix drafting. The vision follow-up added the CPU projector. These are study settings rather than a claim about universal defaults.

The GPU-resident KV window does not mean that the context shrinks to 32K. In the tested Strata configuration, the rest of the allocated KV capacity lives in pinned host RAM. Keeping that state accessible has different transfer and memory costs from placing it all on the GPU.

The installed Studio package still rejected managed Strata on Windows, even after its supported updater. The study's upstream documentation check found newer Windows support. The working route on this installation was the Custom connection, rather than a claim that Strata requires Linux everywhere.

The updater also changed llama.cpp from build 13019 to 13029. The Studio timings in this article belong to 13019. I had not repeated the full performance qualification on 13029.

I kept only one full-size model active. Idle unloading matters because the desktop needs its memory back. The observed Studio watchdog released its model process after about two minutes. The later Strata vision test also observed automatic unload. The test engines were released afterward, while Studio could remain available on loopback.

For the wider setup, I reused local embedding, image, and speech assets through separate workflows. Those smoke tests ran sequentially. They do not demonstrate that a 256K chat and image generation can share the 4090 at the same time.

## What I still cannot claim

This is one workstation, mostly two-run performance screens, and synthetic long-context probes. It does not establish broad coding quality, multi-user tail latency, or multi-GPU scaling.

The learned graph scheduler remains a proposal. The completed dense control, router replay, row-locality analysis, and transfer test validate specific pieces. A portable compiler, live predictive scheduling, and equal-budget comparisons between storage tiers still need work.

I also kept Blackwell engine reports separate. An RTX 5090 result using NVFP4 weights and different kernels cannot predict the outcome of my 4090 GGUF configuration. A framework can offer useful ideas without providing a transferable benchmark number.

The next research step is to compare a practical causal cache policy against LRU under the same live memory budget, with transfer bytes and task correctness recorded. The <a href="/media/rebuilding-local-inference/evidence.md" download>evidence companion</a> records which hypotheses survived and the experiments that could change the remaining answers.
