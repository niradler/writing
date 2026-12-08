---
title: "Rebuilding my local inference setup turned into research"
description: "Trying to run Qwen4-35B-A3B at 256K context on one RTX 4090 turned my untuned Ollama setup into engine research. Strata ran 3.8x faster (37.1 s vs 141.6 s) while keeping desktop VRAM free."
publishedAt: "2026-12-07T12:00:00.000Z"
updatedAt: "2026-12-07T12:00:00.000Z"
tags:
  - llm
  - gpu
  - local-inference
sourceUrl: "https://blog.niradler.com/rebuilding-local-inference"
originalUrl: "https://blog.niradler.com/rebuilding-local-inference"
cover: /media/rebuilding-local-inference/cover.png
coverAlt: "Architecture diagram on a light dot grid showing three hardware input cards (24 GiB RTX 4090, 64 GiB PINNED RAM, and NVMe ENGRAM SSD) feeding a dark teal STRATA + QWEN4 block labeled 35B MoE (8/256) and 256K Context, outputting a 256K RETRIEVAL card (141.6s to 37.1s, 3.8x faster, 1.6+ GiB free) connected underneath by a dotted coral UNSLOTH STUDIO UI to LOCAL STRATA ENGINE line."
---

# Rebuilding my local inference setup turned into research

For months I ran Ollama on WSL, pulled whatever checkpoint looked good, and never looked underneath. When `Qwen4-35B-A3B` dropped, I wanted to run it at a full `262,144`-token context on my Windows desktop (`RTX 4090` with 24 GiB VRAM and 64 GiB RAM) while keeping at least `1,536 MiB` of VRAM free so the desktop stayed usable.

Trying to make a 35B model with 3B active parameters fit turned into a week of reading [Strata](https://github.com/Niko1221/Strata)'s C++ and CUDA internals and building a benchmark harness in [`local-infernace-benchmarks`](https://github.com/niradler/local-infernace-benchmarks). On an identical 260,835-token retrieval prompt using the same `UD-IQ4_XS` GGUF shards, Strata finished in **37.10 s** median (`1,643 MiB` free) compared with **141.64 s** (`822 MiB` free) in Unsloth Studio's auto-fit `llama.cpp`. That is **3.8x faster** while staying above the desktop floor. Along the way, router traces showed why adaptive LRU caching beat static popular experts **85.6% to 47.7%**, and a 9-field reasoning check caught two speed shortcuts that silently broke answers.

## Stress-testing ideas before writing code

My first instinct was to question the whole loading model. Why keep inactive weights parked in VRAM at all? Could I pin the hottest 10% of experts on the GPU, fetch misses from RAM on demand, or drop the router from eight experts to four to double throughput?

I started bouncing those ideas off ChatGPT. It enthusiastically called every pitch brilliant. That was useless. The conversation only became productive when I forced it to attack each assumption on three concrete fronts: whether PCIe transfer latency would wipe out the compute savings, whether the optimization applied to dense layers or only sparse experts, and whether the trick changed the actual math.

Separating device placement from math shortcuts became my rule for the rest of the project. Moving the exact same matrix multiply from GPU to CPU preserves the calculation. Skipping half the router's selected experts alters the answer. Both can print a prettier tokens-per-second number.

## What actually fills a 24 GiB desktop GPU

Before changing engines, I had to map everything competing for the RTX 4090's `24,564 MiB` of VRAM.

Model weights are multidimensional numeric arrays (tensors) stored in the checkpoint file, and they are only the starting cost. Conversation state lives in the KV cache, which stores attention's key and value arrays from earlier tokens so the engine avoids recomputing the entire history on every step. Think of it as request state held across turns, not a cache of finished replies. At 256K tokens, that state grows fast. Temporary prefill buffers, Windows desktop surfaces, and roughly `422 MiB` reserved by the NVIDIA driver all take their cut from the same pool.

![Model weights, 32K GPU KV window, workspace buffers, and Windows desktop/driver headroom share 24 GiB of VRAM, backed by 64 GiB of host RAM and NVMe SSD](/media/rebuilding-local-inference/memory.svg)

Quantization compresses numbers into fewer bits (`Q4`, `Q8`, or `F16`), shrinking memory and bandwidth at the risk of shifting outputs. Weight quantization and KV-cache quantization are separate knobs.

Request latency splits cleanly into two phases as well: **prefill** reads and processes the prompt, while **decode** generates output tokens one step at a time. A tweak that speeds up decode can still make a long-context request slower overall if it hurts prefill.

## Why Qwen4 needs tiered placement: MoE experts and Engram rows

A transformer runs tokens through a pipeline of layers, each updating a numeric vector and passing it downstream. How you split that work depends on the layer type:

| Splitting strategy | What moves | Tradeoff on one 4090 |
| --- | --- | --- |
| Whole-layer offload | Entire dense or MoE layers sit on CPU/RAM | Saves VRAM, but every token still waits on those layers |
| Expert-level caching | Hot MoE experts stay on GPU, cold ones live in RAM | Matches sparse routing, sensitive to miss cost |
| Multi-GPU parallelism | Tensors or stages split across cards | Outside this single-GPU workstation study |

Dense layers touch their full weight matrices on every token. Offloading them to CPU frees VRAM, yet the math never disappears.

Mixture-of-experts (MoE) layers work differently. After attention incorporates context, a learned router scores the layer's experts and dispatches the token to only a tiny subset. Think of conditional function dispatch driven by learned scores, not hand-labeled "math" or "code" modules. `Qwen4-35B-A3B` activates **8 of 256 experts** per token in each MoE layer, touching just **3.125%** of that layer's logical expert bytes on a single step.

![Inside one simplified MoE layer: attention reads context, the router selects 2 of 4 experts (representing 8 of 256 in Qwen4), selected experts run in parallel, and routing weights combine their outputs for the next layer](/media/rebuilding-local-inference/moe-routing.svg)

That sparsity looked like a natural fit for caching: keep hot experts resident on the GPU and fetch or compute misses elsewhere. Consecutive tokens still shift which eight experts they pick, so you cannot discard the remaining 248.

![Animated dynamic expert cache flow: router picks 8 experts, GPU hits run with zero transfer wait, and misses fetch from pinned RAM or run on CPU before promoting hot experts back into the cache](/media/rebuilding-local-inference/expert-loading.svg)

### Engram n-gram lookup behaves like a read-only file

Qwen4 also includes an Engram conditional-memory table, described in the [Engram paper](https://arxiv.org/abs/2601.07372) and its [reference demo](https://github.com/deepseek-ai/Engram/blob/main/engram_demo_v1.py). For a working developer, it acts like a read-only indexed array. Given token IDs `[12, 7, 41]`, the runtime slices trailing n-gram windows such as `[7, 41]`, feeds them into a model-defined hash, and reads specific learned vectors (`16` rows per token in Qwen4) from a large table.

![Engram n-gram lookup: token window 7, 41 hashes to a row address in a read-only NVMe SSD table, reading only the selected learned vector into layer math, with 59 to 86 percent same-request hit locality](/media/rebuilding-local-inference/ngram-lookup.svg)

Because each token touches only a handful of rows, parking the full Engram table in VRAM wastes scarce memory. Keeping the file on NVMe SSD lets the OS page cache serve hot rows from RAM automatically. When I replayed native tokenizer IDs and GGUF hash metadata across four synthetic prompts (`3,300` to `4,000` tokens each), a 512-row same-request cache hit **59.4% to 86.2%** of lookups versus **1.5% to 5.5%** when trained on other requests. Strata's [`ple_reader.cpp`](https://github.com/Niko1221/Strata/blob/main/engine/src/ngram/ple_reader.cpp) implements this exact sparse-read path.

Putting all three structures side by side explains why a single placement rule underperforms:

| Tensor structure | Familiar software analog | Best workstation home |
| --- | --- | --- |
| Dense layers + hot experts | Bounded cache of heavy compute resources | RTX 4090 VRAM |
| Long-context KV overflow | Request state retained across turns | Pinned host RAM |
| Engram table | Read-only indexed data file | NVMe SSD + OS page cache |

Once I understood those mechanisms, ordinary search led me back to software already sitting on my machine: Strata. I had installed it earlier for oversized models without reading how it worked. Reading its code showed that expert caching, pinned host arenas, and lazy Engram reads already existed. The real question was how each runtime behaved under my workload.

## Workstation target and benchmark harness

The research had to produce a setup I actually use every day on Windows (`RTX 4090`, `i7-14700K`, `64 GiB` RAM, local NVMe, CUDA driver `610.88`). My requirements were practical:

- A Windows UI for chatting and managing models, plus a local OpenAI-compatible API for coding tools.
- Shared local GGUF shards and vision projector files instead of duplicate downloads per app.
- Full `262,144`-token stress capacity in one slot while leaving at least `1,536 MiB` of free VRAM at peak.
- Automatic memory unload when idle, and disk cleanup that never wipes manually imported weights.

To keep comparisons honest, I froze the exact verified `Qwen4-35B-A3B UD-IQ4_XS` GGUF shards across engines and ran everything through [`scripts/benchmark.py`](https://github.com/niradler/local-infernace-benchmarks/blob/main/scripts/benchmark.py) following [`docs/methodology.md`](https://github.com/niradler/local-infernace-benchmarks/blob/main/docs/methodology.md).

The API retrieval probe embeds three marker codes near the start, middle, and end of a `260,835`-token input and asks for a 30-token answer with speculation turned off. A fresh run starts after model load (warm weights, empty prompt cache). An identical replay immediately tests prefix reuse. Separately, a native `llama-server` probe sends `261,632` input tokens and forces `64` output tokens to read engine-native timers.

Halfway through, I caught a measurement bug: `total - used` VRAM missed roughly `422 MiB` reserved by the NVIDIA driver. Early tables below subtract that observed offset, and every follow-up run samples NVIDIA's free-memory counter directly.

## Strata beat llama.cpp 3.8x on 256K context (37.1 s vs 141.6 s)

On December 7, I ran the identical API retrieval workload against **Strata 0.2.28** (CUDA engine `0.1.75.1`, `2,048 MiB` reserve) and **Unsloth Studio 2026.12.3** (`llama.cpp` build `13019`, `3,200 MiB` auto-fit baseline before expert-cache tuning). Both served one 256K slot with `Q4` KV and zero draft tokens, and both recovered all three codes.

| Metric (260,835 in / 30 out, 2 trials) | Unsloth Studio llama.cpp | Strata |
| --- | ---: | ---: |
| Fresh wall time range | 134.44 to 148.85 s | 36.50 to 37.71 s |
| Fresh median | 141.64 s | **37.10 s** |
| Fresh prefill throughput | 1,936 to 1,952 tok/s | 6,990 to 7,238 tok/s |
| Fresh decode throughput | 2.2 to 68.7 tok/s | 112 to 145 tok/s |
| Identical prefix replay | 1.25 to 10.40 s | 0.26 to 0.44 s |
| Estimated minimum free VRAM | 822 MiB (crossed floor) | **1,643 MiB** |

![Comparison chart of the 260,835-token API retrieval on RTX 4090: Unsloth Studio auto-fit llama.cpp took 141.64 s median and crossed the 1,536 MiB desktop floor, while Strata finished in 37.10 s (3.82x faster) at 1,643 MiB free and 37.88 s at 1,891 MiB direct free](/media/rebuilding-local-inference/engine-comparison.svg)

Prefill drove the gap. Strata chewed through the prompt at over `7,000 tok/s` while keeping only `32,768` KV positions on the GPU and paging the remaining 224K window into pinned host RAM. Unsloth Studio's auto-fit baseline crossed my `1,536 MiB` desktop floor and saw decode collapse to `2.2 tok/s` on its second trial.

Raising Strata's reserve to `2,560 MiB` barely touched speed: a single follow-up finished in **37.88 s** (`6,996` prefill tok/s, `108.3` decode tok/s, `0.33 s` replay) with **1,891 MiB** directly measured free.

One Windows landmine also surfaced during these runs: host commit limit. In one Studio cache trial, Windows had `16.3 GiB` of physical RAM free yet only `2.4 GiB` of virtual commit headroom left, and Strata logged a similar low-commit warning on startup. Running two full-size engines concurrently was off the table.

## What actually helped in llama.cpp, and what backfired

I still wanted a tuned Studio-managed `llama.cpp` fallback using the same model files (see the [Studio 256K preset](https://github.com/niradler/local-infernace-benchmarks/blob/main/examples/workstation-4090/studio-qwen4-256k.json) and [tuning guide](https://github.com/niradler/local-infernace-benchmarks/blob/main/docs/unsloth-studio-qwen4.md)).

On the native `261,632`-input / `64`-output probe at a safe `4,352 MiB` reserve, adding a **256 MiB GPU expert cache** delivered the clearest win: median wall time dropped **26.5%**, from `115.62 s` to **84.95 s**, while directly measured free VRAM stayed comfortable at `2,213 MiB` (a later cold-loaded check through the saved Studio alias finished in `112.07 s` with `2,265 MiB` free). Still slower than Strata's `37.9 s`, yet completely usable as a fallback.

Several other knobs either broke the memory floor or slowed total wall time:

| Experiment | Observed result | Takeaway |
| --- | --- | --- |
| 384 MiB expert cache (`2,816 MiB` fit, 256K) | `62.58 s`, `~1,074 MiB` free | Faster, but crossed the `1,536 MiB` desktop floor |
| Route 50% of those cache misses to CPU | Fresh latency jumped to `107.96 s` | Fixed CPU-miss fallback added `+72.5%` wall time |
| Microbatch `1,024` vs `512` (16K screen, `4,352 MiB` fit) | `8.45 s` vs `10.60 s` (`-20%`), `2,145 MiB` free | Strong prefill lift (`3,212 tok/s`), untested at 256K |
| `F16` KV with Flash Attention off (16K screen) | `32.74 s` vs `16.55 s` with Flash Attention on | Memory-hierarchy kernels ([FlashAttention](https://arxiv.org/abs/2205.14135)) halved latency |
| MTP depth 2 (16K screen, `4,352 MiB` fit) | Decode `77.7 -> 112.3 tok/s`, total `10.60 -> 13.14 s` | Higher decode speed still lost on whole-request latency |

Every setting pulls from the same 24 GiB pie. Raising KV precision to `Q8` or `F16`, expanding workspace, or loading a multi-token drafter immediately pushes model layers off the GPU. You have to benchmark the entire request, not a single counter.

## Speed shortcuts broke answers: top-4 routing and MTP depth 2

Retrieving three planted codes proves context capacity, not reasoning. To catch silent accuracy regressions, I ran three independently graded JSON tasks (`9` total fields, `temperature=0`, `seed=2741`, `max_tokens=384`, thinking disabled, with exact prompts in <a href="/media/rebuilding-local-inference/quality-fixtures.json" download>quality-fixtures.json</a>):

- Dependency schedule (`2` fields): earliest start times and finish minute for a six-task DAG.
- Constrained allocation (`3` fields): knapsack with budget 12, prerequisite (`F` requires `B`), and mutual exclusion (`C` vs `D`), optimum value `32`.
- Long-context stock reconciliation (`4` fields): three live ledger lines buried inside 600 archive entries, true closing stock `109`.

The normal eight-expert baseline scored **3/9**: `2/2` on scheduling, `0/3` on allocation (it picked a valid subset worth `30` instead of `32`), and `1/4` on stock (closing balance `174`, off by `65` units). Knowing that baseline mattered the moment scores looked tied.

Cutting the router from eight experts to four sped up 16K prefill by **11%** (`3,246 -> 3,601 tok/s`) and still printed **3/9**. Reading the raw JSON exposed the damage: the four-expert run output an infeasible allocation costing `18` against a budget of `12` while omitting `F`'s prerequisite `B`, and its closing-stock error swelled from `65` to `106` units (`215` vs `109`).

Enabling **MTP depth 2** dropped the score outright to **1/9**. On the schedule task, it started task `D` at minute 3 even though prerequisite `A` does not finish until minute 4. (MTP depth 4 tied the `3/9` control.) Because enabling a drafter also shifts automatic layer placement, that run flags a profile regression rather than proving speculation itself is broken. Either way, I kept standard eight-expert routing and left MTP off.

One grading lesson popped up in the Strata vision check too: the model emitted a wrong stock JSON followed by a corrected JSON (`closing: 109`), and my original regex spanned both blocks and marked it zero. Updating the parser to grade the last complete JSON object lifted that spot check to **6/9** (the baseline Strata text run scored `3/9`). Always inspect raw outputs before trusting a summary score.

## Router traces: LRU hit 85.6% vs 47.7% for static popular experts

To test my original dynamic-loading ideas directly, I captured real Qwen4 router logs across six prompts (code, Hebrew translation, math, support, graph algorithms, and science, at 96 generated tokens each) and replayed 39 aligned layers through an offline cache simulator. Three prompts trained static rankings and predictors, and three stayed held out.

Treat each layer's GPU cache like a bounded `Map<expertId, weights>`. Suppose it holds two entries `[A, B]` after accesses `A, B, A`, and now `C` arrives:

- LRU (least recently used) evicts `B`, so the very next access to `B` misses.
- LFU (least frequently used) favors higher access counts ([Redis documents both](https://redis.io/docs/latest/develop/reference/eviction/)).
- Belady's offline oracle ([CMU lecture notes](https://www.cs.cmu.edu/afs/cs/academic/class/15740-f19/www/lectures/02-03-memory-hierarchy.pdf#page=71)) reads the future trace log, sees `B` coming before `A`, evicts `A`, and gets a hit.

![Two-slot cache walkthrough: after A, B, A and a miss on C, LRU evicts B and misses the next B, whereas Belady's offline oracle sees future accesses B, A, evicts A, and hits B](/media/rebuilding-local-inference/cache-example.svg)

At a matched **30% expert-weight capacity per layer**, adaptive policies crushed static popularity:

![Offline router trace replay across 39 Qwen4 layers at 30 percent capacity: fixed popular experts hit 47.7 percent, online LFU 78.4 percent, LRU 85.6 percent, and Belady oracle 90.3 percent, with 44.0 percent adjacent-token reuse and 0.413 within-request distance vs 0.815 between requests](/media/rebuilding-local-inference/cache-policies.svg)

The fixed popular set even started preloaded from the training prompts, whereas LFU, LRU, and the oracle started cold and paid every first-access miss. LRU still beat static placement by **37.9 percentage points** (`85.6%` vs `47.7%`), and beat frozen placement even during the first 16 decode steps (`64.5%` vs `50.2%`).

Two locality measurements explain why:

- Adjacent-token reuse: **44.0%** of a token's eight experts matched the previous token in the same layer, compared with **27.0%** after shuffling token order and **11.2%** for static top-8.
- Request-specific working sets: total variation distance between halves of the *same* request averaged **0.413**, versus **0.815** across different requests. Each prompt activates its own neighborhood of experts.

Next-layer prefetching looked much weaker. A trained transition table predicted only **18.8%** of the next layer's experts (against `11.4%` for fixed frequency), missing more than four out of five.

I also ran two small hardware sanity checks. First, staging dense `Qwen2.5-0.5B` layers one at a time on CPU matched FP32 reference logits identically across 16 positions (`0.0` max diff) and cut peak live parameter bytes by **72.4%**, but slowed the forward pass from `0.150 s` to `0.487 s` (`3.24x`) because weights had to materialize every pass. Second, a standalone CUDA microbenchmark copying twelve `2,048 x 2,048` FP16 blocks (`96 MiB`) to the 4090 with double-buffered async streams reduced median latency by **10%** at 1 activation row (`5.25 -> 4.71 ms`) and **15%** at 512 rows (`5.06 -> 4.29 ms`) with bit-identical outputs. Transfer hiding helps, yet weight materialization and miss latency remain the real cost.

## Daily setup: Unsloth Studio UI in front of local Strata

My daily setup pairs Unsloth Studio as the front door with Strata as the Qwen4 engine. Because the installed Studio `2026.12.3` package still shipped a Linux-only Strata adapter on Windows (upstream main documents newer Windows support), I run Strata as a separate local Windows process and point Studio's saved Custom connection at it.

![Daily Windows setup: browser chat and coding clients hit Unsloth Studio, which forwards Qwen4 requests to local Strata (256K slot, Q4 KV, 2,560 MiB reserve, CPU vision, 120 s unload) backed by RTX 4090 VRAM, 64 GiB pinned RAM, and NVMe SSD, with tuned managed llama.cpp as fallback](/media/rebuilding-local-inference/final-setup.svg)

Strata keeps one 256K slot, `Q4` KV (`32,768` GPU-resident cells plus `224K` in pinned RAM), a `2,560 MiB` reserve, `4,096`-token prefill chunks, and the existing F16 vision projector on CPU. Direct and Studio-proxied PNG checks both identified the red and blue halves of a test image, and enabling the CPU vision path added zero text slowdown on the 256K probe:

| Strata (`2,560 MiB` reserve, 1 run each) | Fresh 260,835-token retrieval | Direct minimum free VRAM |
| --- | ---: | ---: |
| Text only | 37.88 s | 1,891 MiB |
| CPU vision projector enabled | 37.30 s | 2,162 MiB |

Both Strata and the tuned Studio `llama.cpp` fallback (`4,352 MiB` fit, `256 MiB` expert cache) use a built-in **120-second idle watchdog**. After two idle minutes, Strata unloaded its main and vision workers completely, returning device free VRAM to `22,163 MiB`. Embeddings, image generation, and speech still run sequentially rather than alongside a loaded 256K model.

The only custom automation I added to the workstation is disk hygiene: [`scripts/studio_cache_retention.py`](https://github.com/niradler/local-infernace-benchmarks/blob/main/scripts/studio_cache_retention.py) ([lifecycle docs](https://github.com/niradler/local-infernace-benchmarks/blob/main/docs/workstation-model-lifecycle.md#retain-selected-unsloth-studio-downloads)). It checks an explicit allowlist of cached Studio repositories for 90 days without file access or modification before requesting deletion, leaving manually imported GGUFs and shared media models untouched.

## What this workstation study can't prove

Every number above comes from one Windows workstation, so keep four hard limits in view:

- Small samples, not p95 latency: most engine comparisons used two sequential trials, and the `2,560 MiB` Strata reserve and CPU vision checks were single runs on a live desktop where background apps can swing free VRAM by a few hundred MiB.
- Whole configurations, not isolated kernels: Strata's 3.8x API lead combines its 32K GPU KV window, pinned RAM tier, 4,096-token prefill chunks, and packed layout against Studio's uncached `3,200 MiB` auto-fit baseline. It does not prove an intrinsic ceiling for `llama.cpp`, and Studio's updater later moved `llama.cpp` from build `13019` to `13029` without a full re-benchmark.
- Narrow quality guard: three synthetic tasks with nine fields were enough to reject top-4 routing and MTP depth 2 for my daily profile, not enough to certify general coding, multilingual, or 256K reasoning accuracy.
- Offline replays ignore live PCIe contention: the `4.7`-point hit-rate gap between LRU (`85.6%`) and Belady's oracle (`90.3%`) measures simulated byte hits across six short prompts, not a `4.7%` end-to-end speedup.

## For the geeks: Strata files worth reading

Before this project, passing flags to `llama-server` was as deep as I went. Reading Strata's source made the difference between tuning flags and understanding memory layout click.

::: details Weight layout, expert residency, and CUDA execution

Start with Strata's [Qwen4 preparation recipe](https://github.com/Niko1221/Strata/blob/main/docs/QWEN4_35B.md). It shows how the runtime packs a model-specific view from the source GGUF so kernels consume contiguous layouts. Its example numbers use different hardware and checkpoints than my workstation.

Next, open [`expert_cache.cpp`](https://github.com/Niko1221/Strata/blob/main/engine/src/core/expert_cache.cpp) for slot bookkeeping. The cleanest mental shift is separating three states: an expert existing in the checkpoint, being resident on the GPU, and being required for the current layer step.

From there, read [`pinned.cu`](https://github.com/Niko1221/Strata/blob/main/engine/src/core/pinned.cu) and [`device.cu`](https://github.com/Niko1221/Strata/blob/main/engine/src/core/device.cu). Pinned host memory gives the GPU direct DMA transfer paths, and tracing allocations, copies, and stream completion events teaches more about real latency than staring at inner math kernels first. Buffers must stay alive until the GPU stream actually finishes reading them.

Finally, read [`layout.cpp`](https://github.com/Niko1221/Strata/blob/main/engine/src/core/layout.cpp). Its checks enforce tensor shapes against physical byte storage, including comments on misreading two-byte BF16 numbers as four-byte FP32. Allocation succeeds silently when a layout check is wrong, and the model just outputs plausible garbage.

That explains why CLI flags only go so far. The tested `llama.cpp` build already exposed expert caching, offloading, quantized KV, lazy Engram, and speculation. Flags can toggle features an engine already implements, not swap out its underlying weight packing, scheduling, and CUDA memory path.

:::

## What I want to test next

Next, I want to fork Strata and test causal eviction policies directly inside the engine. The offline replay puts `4.7` percentage points between cold LRU (`85.6%`) and Belady's oracle (`90.3%`), and a learned co-activation four-expert page layout cut modeled page accesses by `10.4%` in the same trace. Whether either idea survives real PCIe traffic, kernel overlap, and correctness checks is something only live instrumentation can answer.

Two newer open-source projects also map directly onto the two halves of this work:

- [Basalt](https://github.com/jesdga95/basalt) is an active fork of Strata targeting NVIDIA Blackwell (`sm_120`) GPUs. On `Qwen4-35B-A3B`, it pushes tiered packing even further: NVFP4 routed experts, `int8` dense projections, `IQ4_NL` n-gram tables streamed from SSD or RAM (`--ple-io direct` or `ram`), adaptive RAM-to-GPU expert swapping on 16 GB cards, and dynamic vision that borrows expert-cache slots only while decoding an image. It requires Blackwell rather than my Ada RTX 4090, so it is a useful architectural blueprint for what to try inside a 4090 Strata fork.
- [Tensward](https://github.com/Tensward/tensward) automates the exact `llama.cpp` and Ollama tuning loop I ran by hand: spin up an isolated server copy, run a realistic workload, propose one flag change at a time (such as `--n-cpu-moe` or `--load-mode none`), and keep a change only when it beats run-to-run noise and passes answer and tool-call checks. Running it against my tuned `llama.cpp` fallback is on the list for [`local-infernace-benchmarks`](https://github.com/niradler/local-infernace-benchmarks).

Until then, Unsloth Studio in front of local Strata gives me a fast, quiet 256K Qwen4 workstation setup I actually use. The full harness and presets live in [`niradler/local-infernace-benchmarks`](https://github.com/niradler/local-infernace-benchmarks), and the <a href="/media/rebuilding-local-inference/evidence.md" download>companion evidence file</a> preserves the December 7 study summaries, H1-H24 hypothesis ledger, failed profiles, and exact quality fixtures.
