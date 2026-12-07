---
title: "Rebuilding my local inference setup turned into research"
description: "Qwen4's release made me revisit my untuned Ollama setup on WSL. Figuring out how to run it locally led to research, Strata internals, and experiments on my RTX 4090."
publishedAt: "2026-12-07T12:00:00.000Z"
updatedAt: "2026-12-07T12:00:00.000Z"
tags:
  - llm
  - gpu
  - local-inference
sourceUrl: "https://blog.niradler.com/rebuilding-local-inference"
originalUrl: "https://blog.niradler.com/rebuilding-local-inference"
cover: /media/rebuilding-local-inference/cover.png
coverAlt: "Questions about weights, memory, and GPU execution connect an Ollama setup to research and hands-on experiments."
---

# Rebuilding my local inference setup turned into research

I had Ollama running on WSL. I downloaded models, ran them, and hadn't put much effort into optimization. It worked well enough that I could keep using it without understanding much about what happened underneath.

Then Qwen4 was released, and I wanted to run it locally. Figuring out how to run it on my hardware got me thinking about the way we run models in the first place.

Why does so much of a model need to stay loaded? Could we split it differently? Could we load only the parts needed for the next calculation?

I started talking through these questions with ChatGPT. It was very willing to tell me my ideas were brilliant. That wasn't particularly useful. I needed it to explain where they would fail.

Getting Qwen4 running gradually became a research project. I ended up reading inference-engine code, testing assumptions on my own hardware, and changing the software I use to run local models. This is how I worked through those questions and arrived at my Qwen4 setup.

## Asking ChatGPT to break the ideas

The useful conversations started when I pushed past the enthusiastic answers. For each idea, I wanted to know whether it was possible, what it would cost, and whether someone had already implemented it.

Could I load part of a model only when needed? Would moving that part take longer than calculating with it? Could I predict which part comes next? If the prediction is wrong, does the engine wait, or does the answer change?

Accuracy became a recurring question. Moving the same calculation to another device is one kind of change. Asking the model to skip a calculation is another. I didn't want to confuse the two because both produced a better speed number.

I also had to ask which models an idea applied to. An optimization that depends on a model selecting a few experts cannot be assumed to work on a dense model that uses its main weights for every token.

These questions gave me something more useful than a list of flags. I started to understand the different kinds of work an inference engine does, and where an optimization could help.

## First I had to understand what was actually loaded

A model's weights are the learned numbers used in its calculations. They are stored in tensors, which are multidimensional numeric arrays. A vector is a one-dimensional array, and a matrix has rows and columns. The weight file is large, but it isn't the only thing that occupies GPU memory.

There is also the conversation state. An attention model keeps information from earlier tokens in a KV cache so it doesn't have to calculate that information again at every step. KV abbreviates attention's key and value arrays. Think of request state retained between processing steps, rather than a cache of finished answers. A token is a unit of text used by the model. Longer conversations need more stored state.

Temporary calculation buffers need memory too. On my machine, the same GPU also runs the desktop and other applications.

![Model weights, conversation KV state, temporary workspace, and desktop use all compete for GPU memory. Selected data can live in RAM or on SSD.](/media/rebuilding-local-inference/memory.svg)

That changed how I thought about fitting a model. A file fitting in memory is only the beginning. The engine also needs room to process the prompt and generate an answer.

Another approach is quantization, which stores numbers with fewer bits to reduce memory and data movement. That can change the model's answers. Quantizing its weights and quantizing its conversation state are separate choices.

I learned to separate two parts of request time. Prefill is reading and processing the input. Decode is generating the answer. A model that writes faster can still take longer to answer if it spends more time reading a large prompt.

## Splitting the model became a more specific question

A model has a sequence of layers. Each layer updates the token's numerical representation and passes it to the next layer. For a developer, the structure resembles a pipeline of functions that pass numeric arrays to the next function.

A dense model uses its main layer weights for every token. Placing some layers on the CPU saves GPU memory, but those layers still have to run. This placement is called offloading. The CPU can calculate those layers, or the engine can transfer their weights to the GPU. Neither option makes the work disappear.

A mixture-of-experts model, or MoE, offered a different possibility. Inside a layer, a router chooses a few expert networks to process each token. Each MoE layer has its own router and its own expert weights. The tested Qwen4 router selected eight of 256 experts per layer.

![A token's numerical representation passes from the previous model layer through an MoE layer and into the next layer. Each MoE layer has a separate router and expert weights.](/media/rebuilding-local-inference/model-layers.svg)

Inside the simplified layer below, attention first uses information from other tokens in the available context to update the current representation. The router then scores the experts and selects which ones should process it. This is conditional function dispatch based on learned scores.

The experts are learned numerical functions, not manually assigned services for subjects such as code or math. The selected experts each process that same representation and calculate their outputs. The layer combines those outputs using the router's weights, then continues through the model.

![Simplified MoE layer: attention uses the context, the router scores four experts and selects experts 1 and 3, those experts process the token representation, and their outputs combine using routing weights before the next layer. The illustration selects two of four experts, while the tested Qwen4 selected eight of 256.](/media/rebuilding-local-inference/moe-routing.svg)

The diagram uses two selected experts out of four to keep the paths readable. It omits shared experts, residual connections, and normalization. It shows selection inside the model, independently of whether the selected weights live on the GPU or in RAM.

That suggested a cache: keep useful expert weights on the GPU, and handle the others when the router asks for them. A cache hit means the needed weights are already there. A miss means the runtime must fetch them or calculate that expert elsewhere. It still has to generate the answer.

![Whole-layer offload places different layers on CPU and GPU. Expert caching manages smaller conditional parts. Multi-GPU splitting distributes calculations across devices and was outside this workstation test.](/media/rebuilding-local-inference/splitting.svg)

There was an important limit. The eight experts selected for one token are not necessarily the eight selected for the next. A small active part of a model doesn't mean the rest can be discarded.

### An n-gram lookup reads learned rows

The model also had an Engram lookup table. An n-gram is a sequence of n adjacent tokens. With illustrative token IDs `[12, 7, 41]`, the final two-token sequence is `[7, 41]`. A three-token sequence includes all three IDs. The IDs are numbers assigned by the tokenizer, not necessarily whole words.

The useful developer comparison is an indexed array lookup. A model-defined hash maps a short token sequence to row addresses. The table contains learned numeric vectors, and the model reads the selected rows as inputs to further calculation.

![Illustrative n-gram lookup: token IDs 12, 7, and 41 produce the final two-token window 7, 41. A model-defined hash chooses a row in a learned numeric table. Only the selected row is read, then its vector is used in the model's calculation.](/media/rebuilding-local-inference/ngram-lookup.svg)

Those rows are part of the trained model, rather than answers saved from previous chats. The [Engram paper](https://arxiv.org/abs/2601.07372) and its [demonstration code](https://github.com/deepseek-ai/Engram/blob/main/engram_demo_v1.py) explain the general conditional-memory approach. The tested Qwen4 path uses its own checkpoint metadata and multiple row lookups. The picture simplifies that to one lookup.

This matters for placement. Reading a few rows resembles reading selected records from a large data file. It doesn't require loading the entire table onto the GPU. The runtime can keep the backing file on SSD, and the operating system may serve repeated reads from its RAM file cache. Each lookup does not necessarily cause a physical disk read. Strata's [table reader](https://github.com/Niko1221/Strata/blob/main/engine/src/ngram/ple_reader.cpp) is one implementation to inspect.

I began to see why one placement rule for every tensor would be a poor starting point:

| Data                  | Familiar software comparison                    | What is retained or read       |
| --------------------- | ----------------------------------------------- | ------------------------------ |
| Expert GPU cache      | A bounded cache of expensive-to-load resources  | Selected expert weight arrays  |
| Conversation KV state | Request state retained between processing steps | Earlier attention calculations |
| Engram table          | A read-only indexed data file                   | Selected learned rows          |

The question I wanted to test became: can the runtime keep the useful parts close to the GPU, and move or calculate the rest without spending all its time waiting?

![The router selects required experts. A GPU cache hit uses resident weights. A miss requires a load or CPU calculation, after which the runtime can retain useful weights.](/media/rebuilding-local-inference/expert-loading.svg)

Predicting future use was an appealing extension. But a later layer depends on what earlier layers calculate. A prediction can prepare likely weights. It cannot replace the actual router decision if I want to preserve the original calculation.

## Then I searched for people already doing this

Once I had a rough understanding of the mechanisms, I did some ordinary Google searches and read more about existing implementations. I wanted to connect each idea to actual software before deciding it needed a new engine.

I already had Strata. I'd used it for large models that needed work split across the machine. I hadn't paid much attention to how it achieved that.

This time I read more carefully.

Strata already implemented many of these placement ideas. I could read how it handled expert weights, sparse table rows, and conversation state, then test those choices on my workstation.

These were concrete implementations of questions I'd been asking. Reading them also exposed assumptions in my ideas. Expert caching already existed. CPU/GPU execution already existed. The useful next question was whether a particular policy improved my workload on my hardware.

![The investigation moved through questions, existing implementations, engine code, controlled experiments, and a choice of local setup.](/media/rebuilding-local-inference/research.svg)

Before this, running `llama-server` was about as low-level as I'd gone. Reading Strata took me into weight layouts, memory allocation, and CUDA, NVIDIA's GPU programming platform. I found that part especially interesting, but you don't need to follow the CUDA code to understand the experiments below. I've kept a short reading section near the end.

## I needed a setup I would actually use

The research still had to end in a usable workstation. My notes had requirements scattered across model inventory, client configuration, and the setup runbook. Together, they came down to the following:

- A local interface on Windows for managing models and chatting, with a local API my coding tools could use.
- Reuse of existing model files, including the vision projector, rather than downloading another copy for each application.
- Chat and vision, alongside access to embedding, image, and speech workflows.
- Long-context capacity when I needed it, with enough GPU memory left for the desktop.
- Models releasing working memory when idle, and old downloaded checkpoints not accumulating indefinitely on disk.

The test machine was an RTX 4090 with 24 GiB of VRAM, an i7-14700K, 64 GiB of RAM, and local NVMe storage. The demanding target was one 262,144-token context slot while retaining at least 1,536 MiB of free GPU memory at the sampled peak. One slot means capacity for one active conversation.

That full context was a stress test. It wasn't a recommendation to reserve 256K for every small request.

## Turning the research into experiments

I started benchmarking what my hardware could do and testing the ideas from the earlier research. That meant measuring more than generated tokens per second.

For the main engine comparison, I kept the verified Qwen4-35B-A3B UD-IQ4_XS GGUF shards fixed. GGUF is the weight-file format. Shards are pieces of the same checkpoint stored in separate files, rather than a decision about where the model runs. The quantization name identifies the reduced-precision weights used here. Changing engines without changing those files made the comparison more useful.

I checked fresh input processing, generated output, memory, and a repeat of the same prompt. I also kept the tasks that failed.

The long API test placed three codes near the opening, middle, and end of the input. Both engines received the same text, reported 260,835 input tokens, and returned all three codes in 30 output tokens. Speculation was off, so this comparison did not use a helper to propose future tokens. That checked retrieval at several positions rather than assuming a configured context size meant the full input had been used.

An identical replay checked prefix reuse. If the engine keeps state for a prompt it has already processed, the next request can reuse that work. Here, a fresh prompt means new input after the model has loaded. It does not mean a cold disk or include model startup.

Most performance settings got two repetitions. These are workstation screening results, not a production latency study. A separate native Unsloth Studio probe used the engine's own timing and token counters. It processed 261,632 input tokens and forced 64 output tokens to check capacity and token accounting. I keep those results separate because it is a different workload.

## What the engine comparison showed

The December 7 comparison used Strata 0.2.28 with CUDA engine 0.1.75.1, and Unsloth Studio 2026.12.3 with llama.cpp build 13019. Both used Q4 KV and one 256K slot. Q4, Q8, and F16 describe numerical storage formats with roughly 4, 8, and 16 bits per stored value. Actual memory also includes format metadata. Here these labels describe conversation state, separately from the quantized model weights.

| Same API retrieval workload | Unsloth Studio llama.cpp |               Strata |
| --------------------------- | -----------------------: | -------------------: |
| Fresh request, two trials   |       134.44 to 148.85 s |     36.50 to 37.71 s |
| Fresh median                |                 141.64 s |              37.10 s |
| Fresh input processing      |     1,936 to 1,952 tok/s | 6,990 to 7,238 tok/s |
| Identical replay            |          1.25 to 10.40 s |       0.26 to 0.44 s |
| Estimated minimum free VRAM |                  822 MiB |            1,643 MiB |

![The tested Unsloth Studio profile took 141.64 seconds median and Strata took 37.10 seconds on identical fresh retrieval input and output. Placement differed, and Unsloth Studio crossed the desktop memory floor.](/media/rebuilding-local-inference/engine-comparison.svg)

Strata completed this request about 3.8 times as fast by median wall time. The biggest difference was processing the input.

The comparison also needed a caveat that affects the choice: the Unsloth Studio profile crossed my desktop memory floor. These were different placement strategies, with different headroom. The result describes those configurations and doesn't establish an intrinsic speed limit for llama.cpp.

I caught a measurement mistake too. Total memory minus used memory included approximately 422 MiB reserved by the driver. The table above corrects for that reservation. Later tests sampled NVIDIA's free-memory counter directly.

With a larger 2,560 MiB Strata reserve, a follow-up completed in 37.88 seconds and left 1,891 MiB directly measured free. That was one run, but it showed I could retain the long-context result with more room for the desktop.

## Which optimizations helped, and which didn't

I also tuned the Unsloth Studio-managed llama.cpp path. It was a useful baseline and a fallback I could keep using through the same interface.

A small GPU expert cache helped. At the same 4,352 MiB load-time reserve, a 256 MiB cache reduced the native full-context median from 115.62 to 84.95 seconds. Directly measured free memory fell from 2,535 to 2,213 MiB, which still passed my threshold.

Those are the native 261,632-input, 64-output tests, not the API comparison above. An independent check through the saved Unsloth Studio alias later took 112.07 seconds and left 2,265 MiB free. The faster tuning median wasn't a guarantee for every run.

Flash Attention is an optimized implementation of the attention calculation. It reorganizes work to reduce reads and writes between GPU memory levels. This is the same kind of concern as improving data access in a hot loop, though the actual algorithm is GPU-specific. The [original paper](https://arxiv.org/abs/2205.14135) explains the method.

Some settings produced a faster number at a cost I didn't want:

| Experiment                                         | What happened                                                               | What I learned                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Larger 384 MiB expert cache with a smaller reserve | 62.58 s on the native full-context test, about 1,074 MiB free               | Faster, but below my desktop memory threshold                |
| Send half that cache's misses to CPU               | Fresh time increased to 107.96 s                                            | More CPU execution wasn't automatically better               |
| MTP depth two at the matched 16K screen            | Decode rose from 77.7 to 112.3 tok/s, total time rose from 10.60 to 13.14 s | Faster generation can accompany slower input processing      |
| F16 KV with Flash Attention disabled               | 32.74 s versus 16.55 s with it enabled                                      | The attention implementation mattered for that configuration |

Multi-token prediction, or MTP, proposes several tokens for the target model to verify together. It can help when enough proposals are accepted. My screen showed why I had to measure the whole request too.

These options also competed for memory. Raising KV precision, adding a drafter, or increasing temporary workspace could change how much of the model remained on the GPU. Each usable configuration had to be measured as a whole.

## Speed tests needed actual answer checks

The next problem was deciding whether an optimization had preserved useful behavior. Finding codes inside a long prompt was a capacity and retrieval check. It didn't establish reasoning quality.

I used three small tasks with nine scored fields: a dependency schedule, a constrained allocation, and stock reconciliation with relevant records distributed through a longer input. The expected answers were computed independently. The model ran with temperature zero, a fixed seed, thinking disabled, and a 384-token answer budget.

The baseline scored only 3/9. That matters when interpreting a tie.

Reducing the router from eight experts to four improved input-processing speed by about 11%. Both versions still scored 3/9, but the four-expert answer was worse in ways that the total concealed. Its allocation exceeded the budget and missed a prerequisite. Its stock error grew from 65 to 106 units.

MTP depth two also failed a scheduling task the control had solved, reducing the score to 1/9. A task began before its prerequisite had finished. That flags a regression in the tested deployment profiles. It doesn't prove that speculative decoding inherently reduces quality, because enabling it can also change placement and execution.

I kept normal routing and left MTP off in the selected profiles. The small quality check was enough to reject those shortcuts for this setup. It wasn't enough to certify general model quality.

## Testing my own assumptions about dynamic loading

I still wanted to know whether the earlier ideas had any support beyond an engine comparison. In particular, did a small set of experts account for most of the work?

I captured actual router selections on six short requests. A trace is the saved log of which experts were requested and in what order. Replay feeds that log into a cache simulator, without rerunning the neural model. Three requests supplied the training profiles. Three were reserved for evaluation. I analyzed 39 layers whose event logs matched the measured request lengths.

### Choosing what stays cached is a familiar problem

Imagine a bounded `Map<expertId, weights>` that can hold two equal-sized entries. It contains A and B. A was used most recently. Now the model needs C, so one entry must leave.

LRU means least recently used. It removes B because B has gone longer without an access. LFU means least frequently used. It favors entries with higher access counts. These are familiar choices in application caches. [Redis documents both policies](https://redis.io/docs/latest/develop/reference/eviction/), although its production implementations use approximations rather than my exact replay rules.

An oracle is an ideal comparison that gets information the real system doesn't have. My cache oracle can read the rest of the saved trace. If B is needed immediately after C, but A is needed later, it removes A. A live cache cannot read requests that haven't happened.

![A two-entry cache contains A and B after accesses A, B, A. C is requested next. LRU removes B because it was used less recently, so the following request for B misses. The offline oracle sees future accesses B, A, removes A, and gets a hit on B.](/media/rebuilding-local-inference/cache-example.svg)

This future-aware rule is a standard offline cache comparison, often called Belady's algorithm. [CMU's memory-hierarchy notes](https://www.cs.cmu.edu/afs/cs/academic/class/15740-f19/www/lectures/02-03-memory-hierarchy.pdf#page=71) describe it. In this equal-entry, per-layer replay, it helps estimate how much room remains to improve replacement decisions. It doesn't predict the fastest complete inference engine.

### Reading the cache chart

Every policy below gets the same capacity: 30% of each layer's expert-weight storage. The bar measures the share of requested expert bytes already in the simulated cache. It counts repeated requests too. An 85.6% result means 85.6% of that requested byte volume hit the cache. It does not mean 85.6% faster inference.

![Offline cache comparison at 30 percent per-layer capacity. A fixed popular set covers 47.7 percent of requested expert bytes, running frequency LFU 78.4 percent, recent use LRU 85.6 percent, and a future-aware oracle 90.3 percent. Higher coverage means more requested bytes already cached, not the same percentage speedup. The fixed set starts loaded, while the other simulations start empty.](/media/rebuilding-local-inference/cache-policies.svg)

The fixed set starts preloaded. LFU, LRU, and the oracle start empty and must load an entry on its first access. Those first-access misses remain in their scores. The policies do not begin with the same cached entries.

That changed the hypothesis. Recent use mattered more than a fixed selection on these requests. Adjacent tokens reused experts more than shuffled token order did, which supported investigating a cache that adapts to the request.

Predicting the next layer was much less convincing. A learned transition table guessed 18.8% of the experts the next layer actually selected, against 11.4% for a fixed ranking with the same number of guesses. That fraction is called recall. There was a signal, but most required experts were still missing from the guesses. A predictor would need to save real waiting time after paying for its own work and wrong guesses.

The gap between LRU and the oracle gave me a specific target for a better cache policy. Any proposed improvement would still need a live test with actual data movement and calculation time.

I also tried a small dense-model experiment: a one-pass CPU comparison using Qwen2.5-0.5B. Staged execution matched reference logits, the scores for possible next tokens, on two fixed eight-token inputs and reduced logical live parameter bytes by 72.4%. The forward pass took 0.487 seconds instead of 0.150 seconds. Staging includes materializing weights during execution, while the resident reference starts after loading.

So the model could execute with fewer live parameter bytes in that experiment, at a latency cost. It didn't establish a GPU memory saving of the same percentage, or a working MoE graph engine. Those are still separate questions.

## I chose Unsloth Studio for the interface and Strata for the engine

The setup I chose pairs Unsloth Studio with Strata. Unsloth Studio gives me the model interface and the API my clients use. Strata runs the Qwen4 inference path behind a saved Custom connection.

The installed Unsloth Studio package didn't support managed Strata on Windows, even after its updater. I ran Strata alongside it and pointed Unsloth Studio at the local endpoint instead. Upstream documentation described newer Windows support, so this was a limitation of my installed package, not a claim that Strata only works on Linux.

![Coding clients and the browser connect to Unsloth Studio. Unsloth Studio forwards Qwen4 requests to a separate local Strata process, which manages GPU execution, host memory, and sparse table reads from SSD.](/media/rebuilding-local-inference/final-setup.svg)

The tested Strata settings kept one 262,144-token slot, Q4 KV, a 2,560 MiB reserve, and 4,096-token input chunks. The reserve asks the loader to leave room at load time. I still measured the actual free minimum during inference. Only 32,768 KV positions were GPU-resident, meaning already stored in GPU memory. The remaining capacity lived in pinned host RAM, system memory prepared for GPU transfers. The context didn't shrink to 32K when its state moved off the GPU.

I checked vision as well. The vision projector is the component that converts image input into representations the model can use. With the existing projector on the CPU, direct and Unsloth Studio-proxied image requests correctly identified the red and blue halves of a test image.

| Strata at the same 2,560 MiB reserve | Fresh text retrieval | Directly measured minimum free VRAM |
| ------------------------------------ | -------------------: | ----------------------------------: |
| Text only                            |              37.88 s |                           1,891 MiB |
| CPU vision projector enabled         |              37.30 s |                           2,162 MiB |

Each row is a single 260,835-input, 30-output run, with all three codes recovered. This screen found no material text slowdown from the CPU vision path. Desktop activity and the small sample prevent attributing the memory difference to vision.

I retained the tuned Unsloth Studio llama.cpp alias as a fallback. It uses the 256 MiB expert cache, 4,352 MiB reserve, Q4 KV, and ordinary eight-expert routing. The Unsloth Studio results quoted here belong to build 13019. Its updater later installed 13029, which I hadn't requalified for performance.

The broader model inventory also gave me existing files for embeddings, image generation, and speech. Those workflows had separate smoke checks and some integration limits. I ran them sequentially, not alongside a fully loaded 256K chat model. Choosing a common interface didn't make the memory budget disappear.

## The custom addition was cleanup of unused downloads

I wanted models to stop occupying memory when I wasn't using them. Both the Unsloth Studio and Strata profiles use a 120-second idle policy, and the tests observed automatic model unload. That releases working memory while leaving the downloaded files available for a later cold load. It is built into the runtimes.

Disk cleanup is different. The custom addition on top of this setup was a [retention job for selected cached downloads](https://github.com/niradler/local-infernace-benchmarks/blob/main/docs/workstation-model-lifecycle.md#retain-selected-unsloth-studio-downloads). It checks for 90 days without file access or modification, then asks Unsloth Studio to remove an eligible cached repository.

The job uses an explicit allowlist. It doesn't sweep through my manually imported GGUFs or the shared media-model library. File activity is also only a proxy for actual model use, so the rule is deliberately conservative.

The benchmark scripts were research tools. I didn't turn the proposed scheduler into another layer my everyday setup depended on.

## For the geeks: the engine code that made this interesting

This was my first look below server flags into this much inference-engine implementation. A few places are worth reading if you want to follow the same questions.

::: details Weight layout, expert residency, and CUDA execution

Start with Strata's [Qwen4 preparation recipe](https://github.com/Niko1221/Strata/blob/main/docs/QWEN4_35B.md). It shows how the runtime prepares a model-specific view and pack from the source GGUF. File format and tensor layout affect what a kernel can consume. The recipe uses its own example checkpoint and hardware, so its benchmark numbers aren't my workstation results.

Then read [expert_cache.cpp](https://github.com/Niko1221/Strata/blob/main/engine/src/core/expert_cache.cpp). It implements slot storage and residency bookkeeping. The useful distinction is between an expert existing in the model, being resident on the GPU, and being needed for the current calculation.

[pinned.cu](https://github.com/Niko1221/Strata/blob/main/engine/src/core/pinned.cu) handles the pinned host arena and expert loading. Pinned memory is host memory managed so the GPU can access or transfer it through supported paths. Memory placement has consequences for bandwidth and lifetime, not just capacity.

[device.cu](https://github.com/Niko1221/Strata/blob/main/engine/src/core/device.cu) takes the reading into CUDA-side runtime operations. A kernel is a function launched to run on the GPU. Follow allocations, copies, and completion dependencies before attempting to understand every calculation kernel. A buffer must remain valid until the GPU has finished using it.

One especially instructive file is [layout.cpp](https://github.com/Niko1221/Strata/blob/main/engine/src/core/layout.cpp). Its checks distinguish tensor shapes and their actual stored representation. The comments describe a BF16 tensor read incorrectly as FP32: interpreting two-byte numbers as four-byte numbers. Getting the layout wrong can produce invalid or plausible-looking wrong answers, even when memory allocation succeeds.

This helped me understand the distinction from `llama-server`. The tested llama.cpp build already supported expert caching, offloading, quantized KV, lazy Engram, and speculation. I tested those features. But a flag can only select an implementation that exists. It cannot supply Strata's complete weight layout, scheduling, and CUDA execution path.

llama.cpp could implement related techniques. My experiment doesn't prove otherwise. It compares the complete tested configurations, and doesn't isolate how much of the difference came from any individual kernel or policy. These source links point to the current tree for reading, not a claim that every current code path ran in my benchmark binary.
:::

## Next I want to experiment inside the engine

The next thing I want to do is fork Strata and start experimenting, including with different ways to split and load model work. I have a better starting point now than I did when ChatGPT was approving every idea.

A learned scheduler is still a hypothesis. So is the possibility that a different split will improve this workload once transfer costs, memory, and correctness are measured together. The cache replay and dense control give me specific experiments to try before claiming that either idea works.

For now, I'm enjoying running the models locally with Unsloth Studio and Strata, and thinking about how to run them more efficiently. The setup works well enough for me to use while the research continues.

The [benchmark project](https://github.com/niradler/local-infernace-benchmarks) contains the public workflow. A <a href="/media/rebuilding-local-inference/evidence.md" download>companion evidence file</a> preserves the December 7 study summaries, hypothesis ledger, failed settings, and exact quality fixtures. The limits are part of those results: one workstation, mostly two-run screens, synthetic long inputs, and no broad quality or multi-GPU qualification.
