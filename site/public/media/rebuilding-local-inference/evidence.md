# Local inference study evidence

Public companion for the December 7, 2026 article. These are reviewed workstation study summaries, not independently reproduced results or raw telemetry. The new results were uncommitted in the source checkout when this snapshot was made. Raw records and private workstation configuration are deliberately excluded. Original filenames below identify provenance within `local-infernace-benchmarks/results/2026-12-07-qwen4-optimization/`. Relative source links are rendered as text because this is a standalone snapshot.

The original study uses the recorded Qwen4 checkpoint and engine names. Main comparisons use two sequential fresh-prompt trials after model loading, not cold-disk trials. Older free-memory estimates subtract the observed 422 MiB driver reservation. Later trials read free memory directly.

See [quality-fixtures.json](quality-fixtures.json) for exact synthetic prompts and expected fields. The quality request uses temperature 0, seed 2741, max_tokens 384, and enable_thinking false. The last-complete-JSON grading policy is documented in the vision follow-up.

## Source: README.md

### Qwen4 inference optimization on one RTX 4090

#### Experimental design

The workstation runs Windows, CUDA driver 610.88, an RTX 4090 with 24,564 MiB of device memory, 64 GiB of host memory, and an i7-14700K. The target is one 262,144-token slot with at least 1,536 MiB free at the sampled peak. The model is Qwen4-35B-A3B UD-IQ4_XS. For each native trial, measure fresh prefill and forced-length generation, replay the same prompt, check retrieval and account for all input tokens. A throughput result at 16K does not establish performance or memory headroom with a full 256K prompt. Runs are sequential on a desktop GPU, so report observed ranges and compare captured device-wide memory for each configuration. Two trials are a screening sample and do not support a p95 estimate.

| Test                         | What changes                                                                       | Expected mechanism                                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Control                      | Studio llama.cpp with automatic fit, q4_0 KV, lazy Engram, 1024/512 batch, MTP off | Reference point for prefill, decode, and peak memory                                                                                                |
| More VRAM headroom           | 3,072 MiB load-time fit target instead of 2,560 MiB                                | Moves some expert weights to host memory and reduces pressure on the desktop                                                                        |
| GPU expert cache             | Up to 384 MiB cache at the same fit target and at a higher target                  | Reuses hot CPU-resident experts on GPU. Allocation can compete with inference headroom                                                              |
| CPU handling of cache misses | 50% CPU miss fraction compared with the unchanged bounded cache                    | Changes the mix of host compute and device uploads while holding the requested cache size constant                                                  |
| KV precision                 | q8_0 instead of q4_0                                                               | Uses more memory for cached attention state and changes precision and kernel work                                                                   |
| Larger logical batch         | 2,048 instead of 1,024                                                             | Changes how prompt tokens are grouped while holding microbatch constant                                                                             |
| Larger microbatch            | 1,024 instead of 512                                                               | Changes physical prefill chunk size and workspace                                                                                                   |
| MTP decoding                 | Embedded drafter depth two and four                                                | Verifies multiple proposed tokens together. Measure gains and memory at matched prompts                                                             |
| Attention kernel and F16 KV  | F16 KV with Flash Attention enabled and disabled                                   | Separates attention kernel selection from the use of quantized KV state                                                                             |
| Static CPU expert placement  | Pin six expert layers to CPU                                                       | Checks a manual placement baseline against the startup memory fitter                                                                                |
| Strata                       | Version 0.2.28 with CUDA Qwen4 engine 0.1.75.1                                     | Reuse the existing Unsloth GGUF and compare the headless inference path. Strata generates derived runtime files from the original quantized weights |

#### Measurements

Each experiment gets a Markdown entry with requested settings, measurements, and memory-floor results. Local raw records stay under `results/raw`. The prior desktop fitting and 384 MiB cache results are preserved in the Studio runbook (`../../docs/unsloth-studio-qwen4.md`).

- Article brief (`article-brief.md`) has the narrative, publishable numbers, evidence links, and comparison limits.
- Studio runtime and workstation handoff (`studio-runtime-handoff.md`) records the saved profile, runtime switching, and idle-cleanup settings.
- Strata vision follow-up (`strata-vision.md`) verifies the local projector, Studio image proxy, text performance, and current managed-engine blocker.
- Headless Strata with native MTP off and suffix lookup active (`same-gguf-20261207-strata.md`) completed the 16K and near-256K probes.
- Headless Strata with both drafter paths off (`no-draft-20261207-strata.md`) passed both workloads with zero draft tokens.
- Studio text-only initial comparison (`no-draft-20261207-studio.md`) passed 16K retrieval. Its smaller load-time reserve crossed the desktop VRAM floor and the 256K probe was skipped.
- Comparison and memory correction (`comparison.md`) summarizes the identical-input Strata/Studio result and the Studio placement matrix.
- Hypothesis ledger (`hypotheses.md`) tracks H1–H24 and identifies which claims the workstation data can substantiate.
- Dense metadata graph (`dense-graph.md`) tested H1 directly and measured the parameter-residency and CPU cost tradeoff for H2.
- Qwen4 router trace (`route-trace.md`) compares cache policies, route prediction, expert co-activation layout, and scheduler behavior on held-out requests.
- Engram row locality (`engram-locality.md`) replays the native hash and real tokenizer output to assess a separate sparse table cache.
- CUDA transfer overlap (`transfer-overlap.md`) measures serialized and double-buffered execution on the 4090.
- Quality guard (`quality.md`) defines three independently scored reasoning fixtures, including a long-context task.
- Optimization map (`optimization-map.md`) covers runtime and hardware methods beyond the Qwen4 matrix.
- Wez, PickleEngine, and the coding harness (`blackwell-engine-and-harness.md`) checks which published results and optimization methods transfer to the workstation.

#### Wider research

The workstation matrix covers runtime placement, memory tiering, batching, precision, speculative decoding, prompt caching, and cross-engine comparison. The follow-on research records other optimization families and the hardware, model, or workload changes needed to test them fairly.

## Source: comparison.md

### RTX 4090 optimization results

The two comparisons use Qwen4-35B-A3B UD-IQ4_XS from the same local shards, one 262,144-token slot, and sequential runs. The Studio native probes force exactly 64 output tokens for 261,632 input tokens. The engine-to-engine probes send the same three-code retrieval requests through the OpenAI-compatible APIs, where output lengths and engine token accounting can vary. The desktop memory threshold is 1,536 MiB free at the sampled peak.

#### Headless Strata versus Studio

Both engines processed the same 260,835 input tokens and returned all three codes in 30 output tokens on both fresh requests. Both used q4_0 KV and no speculation. Strata reported zero draft tokens. Studio ran with speculation off and its API left those counters absent.

| 256K text engine                                                            | Fresh seconds | Fresh prefill tok/s | Fresh decode tok/s | Replay seconds | Estimated free VRAM MiB |
| --------------------------------------------------------------------------- | ------------: | ------------------: | -----------------: | -------------: | ----------------------: |
| Strata, both drafters off (`no-draft-20261207-strata.md`)                   |   36.50–37.71 |         6,990–7,238 |            112–145 |      0.26–0.44 |                   1,643 |
| Studio CPU/CUDA auto-fit, 3,200 MiB (`matched-headroom-20261207-studio.md`) | 134.44–148.85 |         1,936–1,952 |           2.2–68.7 |     1.25–10.40 |                     822 |

Strata completed the fresh retrieval 3.82× as fast by median wall time. Its 32K device-resident KV window, host tier, expert layout, and 4,096-token prefill chunks differ from Studio's allocation and kernels. This comparison estimates the combined effect of each working configuration. Individual mechanism effects require ablations. The separate suffix-lookup trial (`same-gguf-20261207-strata.md`) had a 36.98 s near-full median and about 1,446 MiB free. On two 16K runs it reached 246–248 output tok/s versus about 159 with both drafters off.

A later 2,048 MiB reserve probe measured 1,501 MiB free at 16K and skipped the full prompt. Raising Strata's reserve to 2,560 MiB gave a fresh 256K time of 37.88 s, 6,996 prefill tok/s, 108.3 decode tok/s, 0.33 s replay, and 1,891 MiB of directly measured headroom in one run. Its reasoning score was 3/9. Lower-reserve probe (`direct-free-20261207-strata.md`), Higher-reserve probe (`reserve-2560-20261207-strata.md`)

#### Studio native 256K

Every row recovered the midpoint code and completed both fresh repetitions. Prefill and decode are fresh medians. Replays reuse 261,628 input tokens. The original sampler measured used VRAM. The estimates below subtract the workstation's observed 422 MiB of driver-reserved VRAM. The follow-up measures NVIDIA's free-memory counter directly.

| Fit target and expert policy                                                            | Prefill tok/s | Decode tok/s | Fresh seconds | Replay seconds | Free VRAM MiB | Memory floor |
| --------------------------------------------------------------------------------------- | ------------: | -----------: | ------------: | -------------: | ------------: | ------------ |
| 3,072 MiB, auto (`matrix-20261207-fit-3072.md`)                                         |         3,228 |         82.7 |         82.21 |           0.96 |        ~1,363 | Crossed      |
| 2,816 MiB, auto (`matrix-20261207-fit-2816.md`)                                         |         3,499 |         88.0 |         75.65 |           0.94 |        ~1,124 | Crossed      |
| 2,816 MiB, 384 MiB cache (`matrix-20261207-fit-2816-cache-384.md`)                      |         4,241 |         86.2 |         62.58 |           0.92 |        ~1,074 | Crossed      |
| 2,816 MiB, 384 MiB cache, 50% CPU misses (`matrix-20261207-fit-2816-cache-cpu-miss.md`) |         2,453 |         72.9 |        107.96 |           1.03 |          ~916 | Crossed      |

The bounded cache reduced fresh wall time by 17.3% at the tested fit target while further reducing free VRAM. Routing half its misses to CPU then increased fresh wall time by 72.5% relative to the same cache with GPU uploads for misses. Fresh processing dominates latency on this workload. Replaying an unchanged prefix has a substantially larger effect than changing decode speed.

#### Studio profiles screened at 16K

These requests ran with a 256K slot already allocated and forced 256 output tokens. The table shows the initial screen under its original desktop load. A load-only failure means inference never ran for that setting.

| Profile                                                                                | Fresh seconds | Prefill tok/s | Decode tok/s | Free VRAM MiB | Outcome               |
| -------------------------------------------------------------------------------------- | ------------: | ------------: | -----------: | ------------: | --------------------- |
| 2,560 MiB control (`matrix-20261207-control.md`)                                       |          5.82 |         4,798 |        108.9 |        ~1,032 | Crossed during prompt |
| 2,560 MiB, 384 MiB expert cache (`matrix-20261207-cache-384.md`)                       |             — |             — |            — |             — | Crossed at load       |
| Q8 KV (`matrix-20261207-kv-q8.md`)                                                     |             — |             — |            — |             — | Crossed at load       |
| F16 KV, Flash Attention on (`matrix-20261207-kv-f16.md`)                               |         15.54 |         1,363 |         73.5 |          ~875 | Crossed during prompt |
| F16 KV, Flash Attention off (`matrix-20261207-kv-f16-no-flash.md`)                     |         38.89 |           557 |         29.3 |          ~671 | Crossed during prompt |
| Logical batch 2,048 (`matrix-20261207-batch-2048.md`)                                  |             — |             — |            — |             — | Crossed at load       |
| Microbatch 1,024 (`matrix-20261207-microbatch-1024.md`)                                |          6.07 |         5,150 |         91.2 |          ~993 | Crossed during prompt |
| MTP depth two (`matrix-20261207-mtp-2.md`) and depth four (`matrix-20261207-mtp-4.md`) |             — |             — |            — |             — | Crossed at load       |
| Six static CPU expert layers (`matrix-20261207-cpu-experts-6.md`)                      |          9.27 |         2,649 |         85.1 |        ~1,097 | Crossed during prompt |

Fitting takes place at model load. GPU usage can change afterward, and a fit target specifies an allocation reserve at load. Real free memory during a request also reflects driver and desktop use. The previous day's probe at 2,560 MiB corresponds to about 1,254 MiB free if the observed driver reservation applied.

Host commit was a separate limit. During one Studio cache trial, Windows reported about 2.4 GiB remaining against its commit limit while it still had about 16.3 GiB of available physical RAM. Strata also logged a startup warning about low commit headroom in an earlier run. No part of the study ran the two full-size engines concurrently.

#### Studio follow-up with direct free-memory sampling

The 4,352 MiB control (`matrix-headroom-20261207-control.md`) processed the full 261,632-token prompt twice with a median fresh time of 115.62 s, 2,289 prefill tok/s, 73.0 output tok/s, and 2,535 MiB free at peak. Identical replay took 1.14 s. This is a verified 256K Studio profile with a directly measured desktop margin. The routing comparison (`approximate-routing.md`) scored a faster prefill shortcut against the baseline and found worse constraint adherence.

The 3,840 MiB profile (`matrix-headroom-20261207-fit-3840.md`) brought median fresh time down to 100.41 s, with 2,633 prefill tok/s and 78.8 output tok/s. Both runs passed retrieval. The sampled free minimum was 2,111 MiB. Identical replay took 0.95 s.

The 4,352 MiB fit with a 256 MiB cache (`matrix-headroom-20261207-cache-256.md`) took 84.95 s and left 2,213 MiB free. It improved median full-context wall time by 26.5% versus the same fit without caching. Fresh prefill reached 3,116 tok/s and decode 76.1 tok/s. The matched reasoning check (`matrix-headroom-20261207-cache-256-16k-quality.md`) tied the no-cache control at 3/9, with identical pass/fail fields. This profile was saved on the five Qwen4 model override keys.

After unloading the experimental profile, a new call to the public Studio alias loaded the saved 256K slot, reported the 4,352 MiB fit and 256 MiB expert cache, returned `42`, and correctly identified the red and blue halves of a PNG. A separate near-256K run on that cold-loaded alias took 112.07 s, recovered the native verification code, and left 2,265 MiB directly measured free. Replay took 1.14 s.

##### 16K settings at a matched 4,352 MiB fit target

All rows reserved one 256K slot. The 16K workload forced 256 output tokens. Equal fit targets let the same placement policy choose new offload layouts as KV or workspace changes. The result is the performance of each usable setting, including its effect on placement.

| Variant                                                                     | Fresh seconds | Prefill tok/s | Decode tok/s | Free VRAM MiB |
| --------------------------------------------------------------------------- | ------------: | ------------: | -----------: | ------------: |
| Q4 KV control (`matrix-headroom-20261207-control.md`)                       |         10.60 |         2,288 |         77.7 |         2,621 |
| 256 MiB expert cache (`matrix-headroom-20261207-cache-256.md`)              |          7.15 |         3,779 |         91.5 |         2,234 |
| Q8 KV (`matrix-headroom-20261207-kv-q8.md`)                                 |         12.45 |         1,756 |         82.4 |         2,330 |
| F16 KV (`matrix-headroom-20261207-kv-f16.md`)                               |         16.55 |         1,270 |         70.5 |         2,360 |
| F16 KV, Flash Attention off (`matrix-headroom-20261207-kv-f16-no-flash.md`) |         32.74 |           620 |         43.1 |         2,306 |
| Logical batch 2,048 (`matrix-headroom-20261207-batch-2048.md`)              |         10.03 |         2,479 |         75.0 |         2,161 |
| Microbatch 1,024 (`matrix-headroom-20261207-microbatch-1024.md`)            |          8.45 |         3,212 |         76.7 |         2,145 |
| MTP depth two (`matrix-headroom-20261207-mtp-2.md`)                         |         13.14 |         1,512 |        112.3 |         2,250 |
| MTP depth four (`matrix-headroom-20261207-mtp-4.md`)                        |         12.23 |         1,682 |        105.3 |         2,312 |

Q8 and F16 both tied the Q4 control on the three-task quality screen. Q8 changed allocation details in the generated text, and none of these KV configurations got the stock balance correct. Turning Flash Attention off with F16 nearly doubled fresh latency with no improvement on the spot check. The sample does not establish precision equivalence or a quality gain from increasing KV precision.

Doubling the microbatch increased the screened prefill rate about 40% and reduced wall time by about 20%. Doubling the logical batch alone reduced wall time about 5%. Neither variant was tested at full 256K. The saved cache profile has a full-length result at the default batch settings.

MTP depth two accepted 327 of 364 proposals across its fresh trials. Depth four accepted 362 of 584. Relative to the control, depth two increased decode by about 45% and fresh latency by 24%. Depth four increased decode by 36% and fresh latency by 15%. The depth-two quality fixture dropped from 3/9 to 1/9. Depth four tied the control. These are results for the tested 16K workload with a 256K allocation. Inspected answers (`quality.md`)

## Source: no-draft-20261207-strata.md

### strata OpenAI-compatible retrieval

Strata 0.2.28 and engine 0.1.75.1

Qwen4 UD-IQ4_XS from local GGUF, one 256K text slot, `q4_0` KV, 32,768 GPU-resident KV cells, 4,096-token prefill chunk, and a 2,048 MiB GPU fit reserve. Native MTP was disabled. Suffix drafting was disabled with `suffix-draft=0` and `lookup-max-t=0`. The API returned zero drafted and accepted tokens for the near-256K requests.

| Workload | Phase            | Input tokens | Output tokens | Markers | Prefill tok/s | Decode tok/s | Wall s | Estimated free VRAM MiB at run peak |
| -------- | ---------------- | -----------: | ------------: | ------: | ------------: | -----------: | -----: | ----------------------------------: |
| 16k      | retrieval_first  |        16808 |            30 |     3/3 |         7,588 |        158.8 |   2.48 |                                1554 |
| 16k      | retrieval_replay |        16808 |            30 |     3/3 |           284 |        155.8 |   0.23 |                                1554 |
| 16k      | retrieval_first  |        16808 |            30 |     3/3 |         8,048 |        158.9 |   2.30 |                                1554 |
| 16k      | retrieval_replay |        16808 |            30 |     3/3 |           281 |        169.6 |   0.20 |                                1554 |
| 256k     | retrieval_first  |       260835 |            30 |     3/3 |         7,238 |        144.6 |  36.50 |                                1643 |
| 256k     | retrieval_replay |       260835 |            30 |     3/3 |           255 |        147.9 |   0.26 |                                1643 |
| 256k     | retrieval_first  |       260835 |            30 |     3/3 |         6,990 |        112.1 |  37.71 |                                1643 |
| 256k     | retrieval_replay |       260835 |            30 |     3/3 |           138 |         90.0 |   0.44 |                                1643 |

The two near-256K fresh tests had a median wall time of 37.10 s and a median prompt rate of 7,114 tok/s. The replay reused 260,830 input tokens in each trial. This is a same-workstation, unassisted-decoding result. Compare suffix lookup separately because it used the same requests with a different drafting configuration.

Free VRAM estimates subtract the 422 MiB driver reservation observed on this workstation from the original total-minus-used reading. The original run did not sample the free-memory counter directly.

## Source: matched-headroom-20261207-studio.md

### studio OpenAI-compatible retrieval

Studio 2026.12.3 and llama.cpp 13019

Qwen4 UD-IQ4_XS from local GGUF; one 256K text slot; q4_0 KV; MTP off; fit target 3200 MiB

| Workload | Phase            | Input tokens | Output tokens | Markers | Prefill tok/s | Decode tok/s | Wall s | Estimated free VRAM MiB at run peak |
| -------- | ---------------- | -----------: | ------------: | ------: | ------------: | -----------: | -----: | ----------------------------------: |
| 16k      | retrieval_first  |        16808 |            30 |     3/3 |         2,776 |         76.5 |   6.56 |                                1637 |
| 16k      | retrieval_replay |        16808 |            30 |     3/3 |            60 |         87.2 |   0.41 |                                1637 |
| 16k      | retrieval_first  |        16808 |            30 |     3/3 |         2,398 |         94.4 |   7.43 |                                1637 |
| 16k      | retrieval_replay |        16808 |            30 |     3/3 |            78 |         97.4 |   0.36 |                                1637 |
| 256k     | retrieval_first  |       260835 |            30 |     3/3 |         1,952 |         68.7 | 134.44 |                                 822 |
| 256k     | retrieval_replay |       260835 |            30 |     3/3 |            41 |         49.8 |   1.25 |                                 822 |
| 256k     | retrieval_first  |       260835 |            30 |     3/3 |         1,936 |          2.2 | 148.85 |                                 822 |
| 256k     | retrieval_replay |       260835 |            30 |     3/3 |            10 |          2.9 |  10.40 |                                 822 |

Free VRAM estimates subtract the observed 422 MiB driver reservation from total-minus-used. Both full-context trials returned all three codes and replay reused 260,831 tokens. The full-context run crossed the desktop floor. Decode throughput varied sharply during the run, so the raw decode range is more informative than a median of two samples.

## Source: hypotheses.md

### Router-aware runtime hypotheses

This ledger follows H1–H24 in the workstation research proposal. The engine tests establish the behavior of the tested configurations. The separate graph and trace experiments cover selected claims about compilation, scheduling, locality, and routing. Retrieval and token accounting screen capacity and basic accuracy.

| ID                                   | Answer on current evidence                                                                                                                                                                                                                                                                                                                                      | Test that can change the answer                                                                                              |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| H1 Graph compilation                 | Supported on a dense control. A 27-node Qwen2.5-0.5B metadata graph matched every reference logit for two fixed eight-token sequences. Dense graph test (`dense-graph.md`)                                                                                                                                                                                      | Validate autoregressive KV and implement a Qwen4 or OLMoE adapter before generalizing to MoE or a portable IR.               |
| H2 Lazy residency                    | Dense staging reduced logical live parameter bytes by 72.4% and took 3.24× as long in the tested forward pass. Separately, Studio served 256K while lazily reading Engram.                                                                                                                                                                                      | Sweep GPU budgets and account for device weights, KV, allocator, mapped pages, and host working set independently.           |
| H3 Hot expert set                    | The 90% target fails for static placement in this replay. Static frequency covers 47.7% at 30% capacity and 57.2% at 40%. LRU reaches 85.6% and 88.6%. Strata's roughly 99% decode hit rate occurred with near-full expert residency. Trace (`route-trace.md`)                                                                                                  | Expand the held-out set and measure capacity curves and device bytes.                                                        |
| H4 Consecutive-token reuse           | Supported. Previous-token selections recall 44.0% of the next token's experts in the same layer, versus 27.0% shuffled and 11.2% static top eight. Trace (`route-trace.md`)                                                                                                                                                                                     | Measure longer token lags, context sizes, and task families.                                                                 |
| H5 Request-specific working sets     | Supported on these prompts. Expert distributions are closer between halves of the same request (0.413 total variation) than between requests (0.815). LRU beats frozen global frequency. Trace (`route-trace.md`)                                                                                                                                               | Run an explicitly request-aware policy under live concurrency and a common memory budget.                                    |
| H6 Phase-specific working sets       | Semantic phase claim remains open. Prefill has a measurable specialization signal, with 30% static coverage rising from 52.1% to 78.4% using a prefill-trained profile. Trace (`route-trace.md`)                                                                                                                                                                | Independently label reasoning, tool calls, code, and verification inside held-out sessions.                                  |
| H7 Predict future routes             | Weak but measurable next-layer signal. A learned transition table recalled 18.8% versus 11.4% for static frequency at equal prediction width. It misses most experts. Trace (`route-trace.md`)                                                                                                                                                                  | Measure useful lead time, prediction overhead and PCIe traffic before enabling prefetch.                                     |
| H8 Graph-aware eviction              | Offline opportunity. At 30% capacity LRU hit 85.6% and equal-slot Belady hit 90.3%. No practical future-aware policy has shown a measured live gain. Trace (`route-trace.md`)                                                                                                                                                                                   | Implement a causal next-use estimate and compare against LRU and online LFU at equal allocation.                             |
| H9 Transfer/compute overlap          | A 96 MiB CUDA copy/GEMM benchmark with double buffering reduced median latency 10% at one activation row and 15% at 512, with essentially no change at 64. Outputs were bit-identical. Strata's end-to-end overlap contribution remains unisolated. CUDA microbenchmark (`transfer-overlap.md`)                                                                 | Profile matched in-engine sync and async expert loads with CUDA events or Nsight Systems.                                    |
| H10 Co-activation layout             | Promising in replay. A learned four-expert page layout produced 10.4% fewer modeled page accesses. Physical I/O and read amplification remain untested. Trace (`route-trace.md`)                                                                                                                                                                                | Benchmark real binary layouts under controlled cold and warm storage.                                                        |
| H11 Affinity scheduling              | The tested replay produced only 0.38% fewer misses and a worse maximum dispatch gap (5 versus 3). This policy lacks a demonstrated serving gain. Trace (`route-trace.md`)                                                                                                                                                                                       | Compare alternative bounded policies on live concurrent streams with queue and tail-latency measurement.                     |
| H12 Prefill/decode policies          | Supported by a larger prefill coverage result with phase-specific ranking and by the observed Strata change of 1,274 borrowed expert slots. Transition and wall-time benefit remain unisolated. Trace (`route-trace.md`)                                                                                                                                        | Hold kernels and budget fixed, disable borrowing, and measure misses and transition cost.                                    |
| H13 Pareto frontier                  | Several existing profiles define a local tradeoff. The 256 MiB cache with the 4,352 MiB fitter target beat the 3,840 MiB no-cache profile on both median wall time and free VRAM. A custom dynamic executor has no measured frontier yet. Comparison (`comparison.md`)                                                                                          | Measure the custom executor with the same checkpoint, same outputs and a range of equal budgets.                             |
| H14 Learned generalization           | The small cross-workload test carries a mixed result. The learned next-layer table beats frozen frequency but has 18.8% recall. Frozen residency loses to LRU. A learned scheduler remains open. Trace (`route-trace.md`)                                                                                                                                       | Evaluate against simple policies on disjoint families, languages, context lengths and offered loads.                         |
| H15 Routing approximation            | Fixed top four produced 11% higher prefill and 3% lower decode throughput in the 16K screen. Both top four and normal top eight scored 3/9, but reducing routing produced an infeasible allocation in the requested JSON and a larger stock error. No acceptable shortcut established. Routing (`approximate-routing.md`)                                       | Test near-tie policies separately, with a broader quality margin and baseline-eligible tasks.                                |
| H16 Access-aware placement           | Practical support. Keeping sparse Engram rows on demand while fitting dense work and experts across CPU/GPU made 256K feasible. The equal-budget uniform control remains open.                                                                                                                                                                                  | Match total residency and compare uniform placement versus tensor-type-aware placement.                                      |
| H17 Sub-tensor loading               | Mechanism confirmed. Selected experts total 3.125% of the logical full-layer expert bytes on this trace. The physical byte ratio depends on cache residency, alignment and read amplification. Trace (`route-trace.md`)                                                                                                                                         | Instrument bytes and operation counts for whole tensors, expert slices, and row fetches.                                     |
| H18 N-gram request locality          | Supported on synthetic prompts. Reconstructing row IDs from native tokens and GGUF hash metadata gave 59–86% held-out coverage for a 512-row same-request frequency cache, versus 1–6% trained on other requests. Cold 512-row LRU reached 52–85%. Engram locality (`engram-locality.md`)                                                                       | Collect runtime row IDs on diverse requests and compare live storage traffic and latency.                                    |
| H19 Storage-backed sparse lookup     | Feasibility demonstrated. Full 256K inference completed with SSD-backed Engram on this workstation. The equal-precision comparison against pinned host and device storage is open.                                                                                                                                                                              | Move the same table between tiers and compare warm/cold tail latency and memory.                                             |
| H20 Joint budgeting                  | Measurable benefit from choosing cache size and fit together. The 384 MiB cache at low reserve crossed the floor. A 256 MiB cache at the 4,352 MiB fit cut fresh wall time by 26.5% and retained 2,213 MiB free. Comparison (`comparison.md`)                                                                                                                   | Compare an online joint planner against fixed allocations with equal context, MTP, and concurrency budgets.                  |
| H21 Speculation and transfers        | Strata increased short-answer decode with suffix drafts. Studio MTP increased decode about 45% at depth two and 36% at depth four, while fresh 16K total latency increased in both settings. Transfer bytes per accepted token remain unmeasured. Comparison (`comparison.md`)                                                                                  | Compare exact output budgets with speculation on/off and collect PCIe or per-expert transfer bytes.                          |
| H22 Architecture-aware compiler      | Open. Qwen4 and Flash Next are supported by existing runtimes, but the proposed compiler is still untested.                                                                                                                                                                                                                                                     | Compile and measure policies for a dense control and a separate MoE architecture against tuned baselines.                    |
| H23 CPU/GPU miss cost                | A fixed 50% CPU miss fraction performed worse here. With the same 2,816 MiB fit target and 384 MiB cache, median fresh 256K latency rose from 62.58 to 107.96 s. The runtime log confirmed the 50% policy. Both profiles crossed the memory floor. This does not rule out a selective cost model. CPU-miss trial (`matrix-20261207-fit-2816-cache-cpu-miss.md`) | Replay identical misses with CPU-only, upload, and a per-miss cost policy, recording bytes, critical-path time, and overlap. |
| H24 Cross-request placement learning | The tested frozen frequency profile lost to cold LRU over the first 16 decode steps. Coverage was 50.2% versus 64.5% at 30% capacity, and 59.0% versus 64.5% at 40%. Trace (`route-trace.md`)                                                                                                                                                                   | Compare a language or task-specific profile with online adaptation on later independent sessions.                            |

## Source: quality.md

### Quality guard for inference variants

These fixtures look for a regression on the same short reasoning tasks and one long input. The script independently computes the expected answers, runs Qwen4 with temperature zero, a fixed seed, and thinking disabled, and saves each actual answer. A change in wording is not scored as a regression when the JSON values match.

| Task                              | Expected behavior                                                                                                           |    Score |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | -------: |
| Dependency schedule               | Compute all earliest starts and project finish from a six-task dependency graph                                             | 2 fields |
| Constrained allocation            | Maximize value with a budget, a prerequisite, an exclusion, and a tie-break rule. The answer key enumerates all subsets     | 3 fields |
| Long-context stock reconciliation | Reconcile stock, shipments, receipts, and packaging using the three relevant records distributed across 600 archive entries | 4 fields |

The scored check can reveal errors in these outputs or changes in the model's ability to follow the JSON format. Identical scores do not establish unchanged quality across languages, held-out coding tasks, tools, or the entire 256K context. Inspect actual field differences and compare against the control before attributing a failure to an optimization. The local raw JSON includes the exact output, expected fields, score, token counts, and request time.

| Profile                                                                                | Schedule | Allocation | Stock | Total |
| -------------------------------------------------------------------------------------- | -------: | ---------: | ----: | ----: |
| Studio eight experts (`matrix-routing-top-8-16k-quality.md`)                           |      2/2 |        0/3 |   1/4 |   3/9 |
| Studio four experts (`matrix-routing-top-4-16k-quality.md`)                            |      2/2 |        0/3 |   1/4 |   3/9 |
| Studio 50% CPU cache misses (`matrix-20261207-fit-2816-cache-cpu-miss-16k-quality.md`) |      2/2 |        0/3 |   1/4 |   3/9 |
| Q4 KV at 4,352 MiB fit (`matrix-headroom-20261207-control-16k-quality.md`)             |      2/2 |        0/3 |   1/4 |   3/9 |
| Q4 KV and 256 MiB expert cache (`matrix-headroom-20261207-cache-256-16k-quality.md`)   |      2/2 |        0/3 |   1/4 |   3/9 |
| Q8 KV at 4,352 MiB fit (`matrix-headroom-20261207-kv-q8-16k-quality.md`)               |      2/2 |        0/3 |   1/4 |   3/9 |
| F16 KV at 4,352 MiB fit (`matrix-headroom-20261207-kv-f16-16k-quality.md`)             |      2/2 |        0/3 |   1/4 |   3/9 |
| MTP depth two at 4,352 MiB fit (`matrix-headroom-20261207-mtp-2-16k-quality.md`)       |      0/2 |        0/3 |   1/4 |   1/9 |
| MTP depth four at 4,352 MiB fit (`matrix-headroom-20261207-mtp-4-16k-quality.md`)      |      2/2 |        0/3 |   1/4 |   3/9 |

At a 4,352 MiB requested fit, the expert cache and Q8 KV each returned a feasible allocation worth 30. The Q4 control and F16 returned a feasible allocation worth 27. All missed the optimum of 32. The fixed fixture detects output changes, and the equal field scores do not establish exact numerical parity.

MTP depth two failed a task the same-fit control solved. The task D depends on both A, which ends at minute four, and B, which ends at minute three. The control started D at minute four and finished the project at minute 11. The depth-two run started D at minute three and finished the project at minute 10. This establishes a quality difference on the tested deployment profiles. Enabling the drafter can also change automatic runtime placement and kernels, so the probe does not isolate the operation that changed the output. A teacher-forced logit and token-parity run is needed to diagnose it.

The eight-expert run returned a feasible allocation worth 30 versus the optimum of 32. The four-expert run returned an infeasible JSON allocation while identifying the optimum later in prose. The stock error grew from 65 to 106 units with four experts. The coarse field score masks both differences. In the separate CPU-miss probe the allocation was feasible and worth 27. The stock answer repeated the eight-expert control's 174, so these responses do not establish a CPU-miss quality penalty. Matched routing experiment (`approximate-routing.md`)

## Source: approximate-routing.md

### Approximate routing and quality

This test changes the maximum selected experts per token while holding the checkpoint, KV format, batch settings, and fit target fixed. Each route variant must be confirmed in the native engine log. The three reasoning tasks are an exploratory quality check.

- Top 8 quality (`matrix-routing-top-8-16k-quality.md`). The native log confirmed 8 selected experts.
- Top 6 completed both fresh retrievals with six experts confirmed. One replay was unusually slow. The run crossed the VRAM floor at 1,186 MiB, so its quality probe was skipped.
- Top 4 quality (`matrix-routing-top-4-16k-quality.md`). The native log confirmed 4 selected experts.

| Experts per token | Prefill tok/s | Decode tok/s | 16K fresh median | Minimum free VRAM | Scored fields |
| ----------------: | ------------: | -----------: | ---------------: | ----------------: | ------------: |
|                 8 |         3,246 |         98.4 |           7.76 s |         1,721 MiB |           3/9 |
|                 6 |         3,409 |         97.2 |           7.48 s |         1,186 MiB |       Skipped |
|                 4 |         3,601 |         95.0 |           7.31 s |         1,778 MiB |           3/9 |

Top four improved the tested prefill rate by about 11%, lowered the decode rate by 3%, and cut the fresh request by about 6%. These are two-run screening results. The exact-field scores tied, but inspection exposed two regressions. The eight-expert output selected A and D, a feasible allocation with cost 11 and value 30. The four-expert output's only JSON selected A, D, E and F, which costs 18 against a budget of 12 and omits F's required B. It later cited the optimal B, C and F in prose but never corrected the JSON under the fixed output budget. In the stock question, absolute closing-stock error rose from 65 (174 versus 109) to 106 (215 versus 109). The small latency change and these failures do not support enabling reduced routing in the daily profile.

## Source: dense-graph.md

### Dense metadata graph and layer-at-a-time execution

This test answers the dense feasibility portion of H1 and the logical-residency portion of H2. It ran Qwen2.5-0.5B revision `060db6499f32faf8b98477b0a26969ef7d8b9987` in Transformers on the workstation CPU. The BF16 safetensors file matched the published SHA-256 `88c142557820ccad55bb59756bfcfcf891de9cc6202816bd346445188a0ed342`. Both execution paths used FP32 weights and eager attention arithmetic. [Reference checkpoint](https://huggingface.co/Qwen/Qwen2.5-0.5B/tree/060db6499f32faf8b98477b0a26969ef7d8b9987)

The graph compiler created an empty model on the `meta` device and checked the safetensors shapes for each node's named dependencies. The executor materialized the embedding, 24 decoder blocks, and normalization one at a time, then read the tied embedding again for the output projection. The full-resident path called the standard Transformers model with the same two fixed eight-token sequences and KV caching disabled. Both run paths called the same per-layer Transformers kernels.

| Metric                            | Resident reference |     Layer-at-a-time execution |
| --------------------------------- | -----------------: | ----------------------------: |
| Live parameter bytes              |      1,976,131,072 | 544,538,624 peak for one node |
| Forward wall time                 |            0.150 s |                       0.487 s |
| Tested input positions            |                 16 |                            16 |
| Maximum absolute logit difference |          Reference |                           0.0 |
| Top-token agreement               |          Reference |            16 of 16 positions |

The staged path reduced logical live parameter bytes by 72.4% and took 3.24× as long in this observation. The resident timer starts after weights are loaded. The staged timer includes materialization because that work occurs during every forward in this design. These are one-pass CPU measurements. The weight count excludes file cache, host allocator pages, activations and graph metadata. It does not measure RSS or GPU VRAM. The result establishes exact teacher-forced logits in this small dense adapter. Autoregressive decode with persistent KV, Qwen4 MoE routing, and GPU staging require separate validation.

## Source: route-trace.md

### Qwen4 router trace and policy replay

We ran the original eight-expert Qwen4 router with a 512 MiB runtime expert cache. Six requests covered code, Hebrew translation, math, customer support, graph algorithms, and science explanation. Each ran 96 generated tokens with a fixed seed. The first three requests trained static rankings, co-activation groups and the transition predictor. The other three formed the held-out set.

The first launch lacked Studio's CUDA 13 library directory and detected no devices. Prepending the installed PyTorch CUDA library directory restored CUDA detection. The trace records included a startup graph probe and multiple prefill chunks per request. The analysis used the native timing token counts to reconcile those chunks. Thirty-nine layers matched all six request boundaries. One layer with a different lookup cadence was excluded.

#### Coverage and eviction

| Cache as share of each layer | Frozen decode frequency | Online LFU |   LRU | Offline next-use oracle | Generic prefill placement | Prefill-trained placement |
| ---------------------------- | ----------------------: | ---------: | ----: | ----------------------: | ------------------------: | ------------------------: |
| 10%                          |                   23.4% |      46.8% | 65.8% |                   79.2% |                     23.7% |                     51.6% |
| 20%                          |                   37.3% |      67.1% | 79.7% |                   87.5% |                     40.0% |                     68.7% |
| 30%                          |                   47.7% |      78.4% | 85.6% |                   90.3% |                     52.1% |                     78.4% |
| 40%                          |                   57.2% |      85.4% | 88.6% |                   91.4% |                     62.3% |                     85.0% |
| 60%                          |                   72.9% |      91.3% | 91.3% |                   92.0% |                     78.7% |                     90.4% |
| 80%                          |                   86.3% |      92.0% | 92.0% |                   92.0% |                     90.1% |                     95.4% |
| 100%                         |                    100% |      92.0% | 92.0% |                   92.0% |                      100% |                      100% |

Coverage is weighted by routed expert bytes. Replay assumes fixed per-layer capacity and equal-sized entries within each layer. The static rankings start resident and use expert ID to fill remaining slots after all observed training experts. The online policies and oracle start empty, so they include compulsory misses even at 100% capacity. A small static residency set fell well short of the 90% target, which LRU reached at 60%. At 30%, the offline oracle reduced misses from 14.4% to 9.7%, an estimated opportunity of about one-third fewer misses for that cold-demand replay. The oracle sees future accesses. Live GPU speedup remains unmeasured.

#### Locality, scheduling, and layout

| Measurement                   | Result                                                                                                         | Scope                                                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Same-layer top-eight reuse    | 44.0% from the previous token, 27.0% with shuffled token order, 11.2% from frozen frequency top eight          | Tests adjacent-token locality on held-out decode                                                                   |
| Request distribution distance | 0.413 within requests and 0.815 between requests                                                               | Total variation between held-out half-requests, averaged across layers                                             |
| Next-layer prediction         | 18.8% recall from trained expert transitions, 11.4% from fixed frequency                                       | Useful signal, low recall at equal eight-expert prediction width. Timing and late prefetch costs remain unmeasured |
| Co-activation layout          | 76,362 simulated four-expert page accesses versus 85,246 in expert-ID order, down 10.4%                        | A page-access model with no measured I/O wait or read amplification                                                |
| Expert affinity scheduling    | 20,283 replay misses versus 20,361 round robin, down 0.38%. Maximum dispatch gap grew from three to five steps | Per-layer 30% LRU. A small miss reduction paired with worse dispatch fairness                                      |
| Frozen cold-start placement   | 50.2% hit coverage at 30% and 59.0% at 40%, against cold LRU at 64.5% on the first 16 decode steps             | Keeping a frozen training profile underperformed adapting within each held-out request                             |
| Ideal selected slice bytes    | Routing selected 8 of 256 experts per layer, 3.125% of full-layer expert bytes                                 | Logical volume before aligned reads, cache hits, or transfer overhead                                              |

These are route traces from the real GGUF runtime followed by offline replays. The corpus has three held-out prompts and no repeated family-level trials. The comparison cannot estimate a p95 or generalization across long inputs, languages, or concurrent live serving.

Raw workstation records are `results/raw/qwen4-research-20261207-cuda.trace`, its same-name timing JSON and engine log, and `results/raw/qwen4-research-20261207-route-budgets-filled.json`.

## Source: engram-locality.md

### Qwen4 Engram row locality

Studio's running llama.cpp tokenizer supplied token IDs for four synthetic requests, about 3,300–4,000 tokens each. The replay used the local GGUF's multipliers, offsets, table sizes, and EOS token to reproduce the native Engram row-address calculation in `src/models/qwen4exp.cpp`. Each token selected 16 rows. We trained a fixed-frequency cache on the first half of each request and counted hits on the second half. Comparisons used training halves from the three other requests or cold online LRU at the same entry count.

| Request                | Held-out row reads | Distinct rows | Same-request 512 rows | Cross-request 512 rows | Cold LRU, 512 rows |
| ---------------------- | -----------------: | ------------: | --------------------: | ---------------------: | -----------------: |
| Stock ledger           |             31,680 |         5,048 |                 59.4% |                   2.4% |              52.4% |
| Expedition records     |             33,200 |         4,560 |                 65.9% |                   5.3% |              63.8% |
| Python functions       |             30,704 |         4,416 |                 71.6% |                   1.5% |              74.3% |
| Repeated documentation |             27,584 |         2,792 |                 86.2% |                   5.5% |              84.7% |

The same-request profile consistently beat the cross-request profile. Cold LRU matched or beat the same-request profile on some inputs at a 512-row budget. At 128 rows, cyclic templates caused cold LRU to miss almost every lookup in three requests. This points to request-aware admission or frequency protection for repeated documents and code. The fixture uses repetitive synthetic inputs and replays reconstructed addresses. Real disk reads, OS page-cache hits, random long-context prompts, and end-to-end latency remain unmeasured.

Raw workstation data is in `results/raw/qwen4-research-20261207-engram.json`.

## Source: transfer-overlap.md

### CUDA transfer and compute overlap

An isolated PyTorch CUDA test copied twelve pinned 2,048 × 2,048 FP16 weight blocks from host to the RTX 4090 and multiplied each block by a fixed activation. Both schedules uploaded 96 MiB per pass. One stream serialized copies and matrix multiplications. The second configuration used a separate copy stream and two reusable buffers, with CUDA events protecting the copy and compute dependencies.

| Activation rows | Serialized median | Pipelined median | Effect            |
| --------------: | ----------------: | ---------------: | ----------------- |
|               1 |           5.25 ms |          4.71 ms | 10% lower latency |
|              64 |           4.79 ms |          4.81 ms | Similar           |
|             512 |           5.06 ms |          4.29 ms | 15% lower latency |

Twelve paired repeats alternated the trial order. Output tensors matched bit-for-bit between schedules at all sizes. This experiment measures a CUDA pipeline on the target hardware. It does not measure Strata's overlap contribution or reproduce Qwen4's quantized expert kernels. The raw timing samples are in `results/raw/qwen4-research-20261207-transfer-overlap.json`.

## Source: strata-vision.md

### Strata vision follow-up

The existing F16 GGUF projector is configured on the CPU in the isolated Windows Strata profile. Both direct PNG requests correctly returned red, blue, in 0.55 s and 0.17 s. The saved Studio Custom connection also returned red, blue. That proxy request waited behind the long benchmark and took 15.44 s, so its latency includes queueing.

With vision enabled, a fresh 260,835-token text request took 37.30 s, recovered all three markers, and generated 30 tokens at a reported 135.4 tok/s. Prefill was 7,078 tok/s. The sampled minimum free VRAM was 2,162 MiB. The prior text-only profile at the same 2,560 MiB reserve took 37.88 s. This one-run comparison shows no material text slowdown with the CPU vision reader. The earlier tuned llama.cpp result was 84.95 s for 261,632 input and 64 output tokens, and its verification run was 112.07 s. These differ in output budget and runtime version.

An intervening Studio image request replaced Strata's single conversation state before the retrieval replay. The replay therefore reprocessed the full text and took 37.20 s. It cannot measure prefix reuse. The recorded fresh request completed before that image request ran.

The quality response included an initial incorrect stock JSON followed by a corrected JSON that gives released 204, closing 109, nine packs, and one remaining unit. The original parser spanned both JSON objects and rejected the whole response. The parser now takes the last complete JSON object. Under that policy the vision-enabled spot check scores 6/9. Both the original grader output and corrected assessment are retained. This scoring correction does not establish a quality gain from enabling vision.

#### Studio installation result

The supported Studio updater completed successfully. The latest packaged Python version remains 2026.12.3, with a Strata adapter pinned to 0.2.23 and Linux-only support. Its managed engine picker still rejects Windows. Upstream main documents a newer Windows adapter. The configured and verified route on this machine is the saved Qwen4 Strata (local) Custom connection. Fully managed Strata selection remains blocked on obtaining a Studio release containing that adapter.

The updater also changed the llama.cpp binary from build 13019 to 13029. The earlier llama.cpp timings belong to 13019. No full llama.cpp performance qualification was run on 13029 in this follow-up.

Raw evidence is stored under results/raw in strata-vision-20261207.json, studio-strata-vision-20261207.json, vision-cpu-20261207-strata-256k.json, and vision-cpu-20261207-strata-quality-final-answer.json.

The 120-second Strata watchdog automatically unloaded the model and vision worker. The model catalog reported unloaded and no strata.exe, strata-vision.exe or llama-server.exe remained. Device-wide free VRAM measured 22,163 MiB. The standalone HTTP host was then stopped. Studio remained on loopback. Evidence is in results/raw/strata-vision-idle-20261207.json.
