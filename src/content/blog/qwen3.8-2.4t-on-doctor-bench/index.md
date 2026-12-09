---
title: 'Benchmarking Qwen3.8-2.4T on doctor-bench'
description: 'Qwen3.8-2.4T at its maximum reasoning effort ties Kimi K3.1 Pro for the best doctor-bench score so far. At low effort it trails by two to three points.'
publishDate: 2026-11-21
tags:
  - ai
  - llm
  - benchmarking
draft: false
---

<style>
.ml {
  --acc: #2f6fd6;
  --hl: #d9822b;
  --mut: #b9b7ad;
  --base: #dedcd4;
  --grid: hsl(var(--border));
  --ink: hsl(var(--foreground));
  --dim: hsl(var(--muted-foreground));
  --bg: hsl(var(--background));
  margin: 2rem 0;
}
.dark .ml { --acc: #6b9cf0; --hl: #f0a35e; --mut: #6f6d66; --base: #4a4944; }
.ml svg { width: 100%; height: auto; display: block; overflow: visible; }
.ml figcaption { font-size: .875rem; line-height: 1.55; color: var(--dim); margin-top: .8rem; }
.ml .lab { font-size: 12px; fill: var(--ink); }
.ml .val { font-size: 12px; font-weight: 600; fill: var(--ink); }
.ml .ax  { font-size: 11px; fill: var(--dim); }
</style>

Qwen3.8-2.4T-A95B is the first Qwen model at Max size with open weights: 2.4T parameters, 95B of them
active per token. It fits on a single 8×B300 node in NVFP4. I ran it through doctor-bench the same
way as [Kimi K3.1 Pro](/blog/kimi-k31-pro-on-doctor-bench), plus the same throughput tests and
standard benchmarks.

At its maximum reasoning effort it scores 93.5, level with Kimi K3.1 Pro at maximum effort (93.4),
which was the best result so far. Under the closest thing to the standard rules (thinking can't be
switched off, so the lowest effort and 4,096 output tokens) it scores 89.1, two to three points
behind Kimi K3.1 Pro, Kimi K3 and GLM-5.3.

<figure class="ml">
  <svg viewBox="0 0 640 652" role="img" aria-label="Mean task success over 14 doctor-bench benchmarks: Qwen3.8-2.4T, effort xhigh † 93.5; Kimi K3.1 Pro, thinking max † 93.4; Mistral Large 4, high effort † 92.6; Kimi K3 ‡ 91.7; GLM-5.3 91.6; Kimi K3.1 Pro 91.4; GLM-5.3-Flash 90.9; Qwen3.8-27B + LoRA, thinking * 89.8; DeepSeek-V4.1-Flash-1017 89.3; Qwen3.8-2.4T, effort low 89.1; Qwen3.8-27B + LoRA 88.6; Mistral Large 4 88.6; DeepSeek-V4.1-Flash 88.6; MiMo-V2.6-Pro 88.4; Nemotron Super VL + LoRA 88.4; Nemotron Super VL, thinking * 84.2; MiMo-V2.6-Flash 84.2; Qwen3.8-27B, thinking * 83.6; Qwen3.8-27B 82.0; Muse-Spark-Open 80.4; Kolibri-1 + LoRA 78.9; Nemotron Super VL 78.7; Qwen3-4B + 7 domain LoRAs 68.6; Kolibri-1 60.5; Qwen3-4B 51.3.">
      <line x1="230" x2="230" y1="8" y2="618" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="230" y="636" text-anchor="middle">0%</text>
      <line x1="322.5" x2="322.5" y1="8" y2="618" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="322.5" y="636" text-anchor="middle">25%</text>
      <line x1="415" x2="415" y1="8" y2="618" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="415" y="636" text-anchor="middle">50%</text>
      <line x1="507.5" x2="507.5" y1="8" y2="618" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="507.5" y="636" text-anchor="middle">75%</text>
      <line x1="600" x2="600" y1="8" y2="618" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="600" y="636" text-anchor="middle">100%</text>
      <text class="lab" x="220" y="26" text-anchor="end" style="font-weight:600">Qwen3.8-2.4T, effort xhigh †</text>
      <rect x="230" y="14" width="345.9" height="15" rx="2" fill="var(--hl)" fill-opacity=".45" stroke="var(--hl)" stroke-width="1.2"/>
      <text class="val" x="582.0" y="26">93.5</text>
      <text class="lab" x="220" y="50" text-anchor="end">Kimi K3.1 Pro, thinking max †</text>
      <rect x="230" y="38" width="345.6" height="15" rx="2" fill="var(--mut)" fill-opacity=".45" stroke="var(--mut)" stroke-width="1.2"/>
      <text class="val" x="581.6" y="50">93.4</text>
      <text class="lab" x="220" y="74" text-anchor="end">Mistral Large 4, high effort †</text>
      <rect x="230" y="62" width="342.6" height="15" rx="2" fill="var(--mut)" fill-opacity=".45" stroke="var(--mut)" stroke-width="1.2"/>
      <text class="val" x="578.6" y="74">92.6</text>
      <text class="lab" x="220" y="98" text-anchor="end">Kimi K3 ‡</text>
      <rect x="230" y="86" width="339.3" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="575.3" y="98">91.7</text>
      <text class="lab" x="220" y="122" text-anchor="end">GLM-5.3</text>
      <rect x="230" y="110" width="338.9" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="574.9" y="122">91.6</text>
      <text class="lab" x="220" y="146" text-anchor="end">Kimi K3.1 Pro</text>
      <rect x="230" y="134" width="338.2" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="574.2" y="146">91.4</text>
      <text class="lab" x="220" y="170" text-anchor="end">GLM-5.3-Flash</text>
      <rect x="230" y="158" width="336.3" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="572.3" y="170">90.9</text>
      <text class="lab" x="220" y="194" text-anchor="end">Qwen3.8-27B + LoRA, thinking *</text>
      <rect x="230" y="182" width="332.3" height="15" rx="2" fill="var(--acc)"/>
      <text class="val" x="568.3" y="194">89.8</text>
      <text class="lab" x="220" y="218" text-anchor="end">DeepSeek-V4.1-Flash-1017</text>
      <rect x="230" y="206" width="330.4" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="566.4" y="218">89.3</text>
      <text class="lab" x="220" y="242" text-anchor="end" style="font-weight:600">Qwen3.8-2.4T, effort low</text>
      <rect x="230" y="230" width="329.7" height="15" rx="2" fill="var(--hl)"/>
      <text class="val" x="565.7" y="242">89.1</text>
      <text class="lab" x="220" y="266" text-anchor="end">Qwen3.8-27B + LoRA</text>
      <rect x="230" y="254" width="327.8" height="15" rx="2" fill="var(--acc)"/>
      <text class="val" x="563.8" y="266">88.6</text>
      <text class="lab" x="220" y="290" text-anchor="end">Mistral Large 4</text>
      <rect x="230" y="278" width="327.8" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="563.8" y="290">88.6</text>
      <text class="lab" x="220" y="314" text-anchor="end">DeepSeek-V4.1-Flash</text>
      <rect x="230" y="302" width="327.8" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="563.8" y="314">88.6</text>
      <text class="lab" x="220" y="338" text-anchor="end">MiMo-V2.6-Pro</text>
      <rect x="230" y="326" width="327.1" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="563.1" y="338">88.4</text>
      <text class="lab" x="220" y="362" text-anchor="end">Nemotron Super VL + LoRA</text>
      <rect x="230" y="350" width="327.1" height="15" rx="2" fill="var(--acc)"/>
      <text class="val" x="563.1" y="362">88.4</text>
      <text class="lab" x="220" y="386" text-anchor="end">Nemotron Super VL, thinking *</text>
      <rect x="230" y="374" width="311.5" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="547.5" y="386">84.2</text>
      <text class="lab" x="220" y="410" text-anchor="end">MiMo-V2.6-Flash</text>
      <rect x="230" y="398" width="311.5" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="547.5" y="410">84.2</text>
      <text class="lab" x="220" y="434" text-anchor="end">Qwen3.8-27B, thinking *</text>
      <rect x="230" y="422" width="309.3" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="545.3" y="434">83.6</text>
      <text class="lab" x="220" y="458" text-anchor="end">Qwen3.8-27B</text>
      <rect x="230" y="446" width="303.4" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="539.4" y="458">82.0</text>
      <text class="lab" x="220" y="482" text-anchor="end">Muse-Spark-Open</text>
      <rect x="230" y="470" width="297.5" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="533.5" y="482">80.4</text>
      <text class="lab" x="220" y="506" text-anchor="end">Kolibri-1 + LoRA</text>
      <rect x="230" y="494" width="291.9" height="15" rx="2" fill="var(--acc)"/>
      <text class="val" x="527.9" y="506">78.9</text>
      <text class="lab" x="220" y="530" text-anchor="end">Nemotron Super VL</text>
      <rect x="230" y="518" width="291.2" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="527.2" y="530">78.7</text>
      <text class="lab" x="220" y="554" text-anchor="end">Qwen3-4B + 7 domain LoRAs</text>
      <rect x="230" y="542" width="253.8" height="15" rx="2" fill="var(--acc)"/>
      <text class="val" x="489.8" y="554">68.6</text>
      <text class="lab" x="220" y="578" text-anchor="end">Kolibri-1</text>
      <rect x="230" y="566" width="223.9" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="459.9" y="578">60.5</text>
      <text class="lab" x="220" y="602" text-anchor="end">Qwen3-4B</text>
      <rect x="230" y="590" width="189.8" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="425.8" y="602">51.3</text>
    </svg>
  <figcaption>Mean task success over the 14 canonical benchmarks, one greedy attempt per problem. Orange: Qwen3.8-2.4T. Grey: other open frontier models. Blue: base models with my LoRA adapters. Light: the same base models without them. Every row has 4,096 output tokens except † side runs with reasoning at its maximum and 32,768 tokens (not leaderboard rows) and * thinking mode with 32,768. Qwen3.8-2.4T can't switch thinking off, so its standard row uses its lowest effort. ‡ Kimi K3 is also the teacher behind part of the benchmark.</figcaption>
</figure>

## Thinking can't be switched off

Qwen3.8-2.4T always thinks. Its chat template raises an error if you ask for `enable_thinking: false`
(the hosted Qwen3.8-Max has a non-thinking mode; the open weights don't), and the only control is
`reasoning_effort`: `low`, `medium` or `xhigh`, the default. So for the standard run I used `low`,
as I did for GLM-5.3, and kept the 4,096-token budget every other model gets.

Even at low effort the thinking eats into that budget. 235 of the 4,722 answers (5%) ran out of room
before the model wrote its answer, 88 of them on the C/C++ build benchmarks. Kimi K3.1 Pro with
thinking off ran out on 0 and 3. That explains most of the gap on builds (79.5 against 86.8 for Kimi's
repeat) and Linux services (83.0 against 94.5). It doesn't explain Kubernetes, where Qwen is six points
behind (88.4 against 94.8) with only 17 truncations: there it names the wrong fault more often. On HPC,
ML systems and Slurm the two are level.

The low-effort run is also noisy. I ran it twice with the same settings. The mean barely moved (89.1,
then 89.0), but 441 problems changed result, 227 up and 214 down, against 156 for Kimi K3.1 Pro's
repeat. Thinking under a tight budget sometimes finishes and sometimes doesn't, even at temperature 0.

## Maximum effort

With `reasoning_effort: xhigh` and 32,768 output tokens, the same settings as the maximum-effort Kimi
run, Qwen3.8-2.4T scores 93.5. Truncations drop from 235 to 77. Of the problems, 378 that failed at
low effort now pass and 126 go the other way.

Against Kimi K3.1 Pro at maximum effort it's a real tie, not just on the mean: 147 problems pass with
Qwen and fail with Kimi, and 148 the other way. They get there differently. Qwen is ahead on C/C++
builds (90.5 against 87.4) and Slurm administration (95.3 against 92.4). Kimi is ahead on GROMACS
(96.3 against 92.5), ML systems (96.5 against 93.0) and Linux services (95.2 against 93.2).

Kubernetes shows the same pattern as with Kimi. More reasoning names the wrong injected fault more
often: 43 diagnosis mismatches at maximum effort against 36 at low effort (Kimi: 50 against 18).
Qwen's Kubernetes score still goes up slightly, from 88.4 to 90.9, because the truncations go away.

## Results by category

Mean task success per category (the mean of that category's benchmarks):

| model | build | linux | hpc | ml-systems | gromacs | slurm-admin | kubernetes |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Qwen3.8-2.4T, effort xhigh †** | **90.5** | 93.2 | **97.7** | 93.0 | 92.5 | **95.3** | 90.9 |
| Kimi K3.1 Pro, thinking max † | 87.4 | **95.2** | 97.5 | **96.5** | **96.3** | 92.4 | 89.8 |
| Mistral Large 4, high effort † | 91.2 | 89.1 | 97.0 | 94.0 | 91.9 | 89.3 | 95.9 |
| Kimi K3.1 Pro, repeat | 86.8 | 94.5 | 94.5 | 93.5 | 93.0 | 89.9 | 94.8 |
| Kimi K3 ‡ | 87.6 | 91.3 | 94.5 | 92.4 | 92.1 | 89.5 | 95.1 |
| GLM-5.3 | 84.8 | 91.3 | 95.9 | 94.5 | 92.1 | 90.9 | 91.8 |
| **Qwen3.8-2.4T, effort low** | 79.5 | 83.0 | 95.2 | 92.4 | 90.2 | 90.9 | 88.4 |
| **Qwen3.8-2.4T, effort low, repeat** | 79.4 | 83.9 | 95.7 | 90.9 | 91.2 | 89.6 | 89.4 |

The ml-systems column covers only the 269 of 530 problems that can be validated without a GPU.
Mistral at high effort still has the best build score, by a whisker (91.2 against 90.5), and a clear
lead on Kubernetes.

## Throughput

These are the synthetic workloads from my [throughput post](/blog/throughput-benchmarking-on-b300),
sent with GuideLLM exactly as for Kimi K3.1 Pro: synthetic prompts, a fixed output length, and the
server's default reasoning effort. The client was on another node, so time to first token includes
about 0.1 s of network.

| workload (in → out) | Qwen3.8-2.4T, peak tok/s | at concurrency | first token p95 at peak | Kimi K3.1 Pro | change |
|---|---:|---:|---:|---:|---:|
| API-S (2k → 256) | 2,545 | 256 | 15.5 s | 1,914 | +33% |
| CHAT-S (2k → 512) | 3,538 | 256 | 16.3 s | 2,617 | +35% |
| CODE-I (16k → 2k) | 1,496 | 256 | 225 s | 1,246 | +20% |
| CODE-A (64k → 4k) | 686 | 256 | 954 s | 586 | +17% |
| BATCH-D (4k → 8k) | 4,189 | 512 | 579 s | 2,252 | +86% |
| single stream (CHAT-S) | 130 | 1 | 0.4 s | 85 | +52% |

Qwen is faster on every workload. The biggest gain is on long outputs, where Kimi was short of KV cache: Qwen's linear-attention layers
leave room for 3.4M tokens, so all 256 sequences the recipe allows fit at once, and BATCH-D gives the
same 4,190 tok/s at 256 and 512 concurrent requests. The limit there is the recipe's 256 sequences,
not memory. The long-prompt workloads gain least: past 64 requests the first token waits minutes,
as with Kimi.

**Against other models.** These come from the same steady-state tests as the table in the Kimi
post (vLLM's server-side output rate after warm-up, long fixed windows), so they compare directly
with the other models there.

| model | one user, tok/s | chat peak | long prompts peak | long outputs peak | users at ≥ 50 tok/s |
|---|---:|---:|---:|---:|---:|
| GLM-5.3 | 204 | 4,390 at 512 | 1,814 at 64 | 4,832 at 512 | 16–32 |
| **Qwen3.8-2.4T** | **129** | **3,220 at 512** | **1,662 at 128** | **3,943 at 256** | **8** |
| Qwen3.8-2.4T + MTP-3 † | 150 | 2,542 at 512 | 1,545 at 128 | 2,771 at 64 ‡ | ~23 |
| Mistral Large 4, half node | 106 | 2,276 at 256 | 1,220 at 64 | 3,794 at 256 | 16 |
| Kimi K3.1 Pro | 73 | 2,343 at 256 | 1,405 at 64 | 2,341 at 256 | 4 |

Chat is 2k → 512 tokens, long prompts 16k → 2k and long outputs 4k → 8k. "Users at ≥ 50 tok/s" is
how many concurrent chat requests still each get 50 tok/s with the first token in under about a
second. † Multi-token prediction with 3 draft tokens. ‡ The only concurrency tested with a long window.

Qwen3.8-2.4T is about 40% above Kimi K3.1 Pro and ahead of Mistral, but behind GLM-5.3, and well behind
the small-active-parameter models in the Kimi post (MiMo, DeepSeek-Flash, GLM-5.3-Flash), which are
2.5–4 times faster.

**Multi-token prediction.** The model ships with an MTP head, and the recipe offers it as an option,
so I also ran it with 3 draft tokens. The server accepted 2.34 tokens per step on average out of a
possible 4. It's a trade:

| test | standard | MTP-3 | change |
|---|---:|---:|---:|
| chat, 1 user | 129 tok/s | 150 tok/s | +17% |
| long prompts, 1 user | 127 tok/s | 177 tok/s | +39% |
| long prompts, 4 users, per user | 93 tok/s | 112 tok/s | +21% |
| chat, 32 users, total | 1,457 | 1,279 | −12% |
| chat, 128 users, total | 2,654 | 2,275 | −14% |
| long prompts, 128 users, total | 1,662 | 1,545 | −7% |
| long outputs, 64 requests, total | 2,144 | 2,771 | +29% |

MTP-3 helps a few users and long generations, and costs 12–14% of total output on a busy chat
server. It also brings the first token down at medium load (0.5 s against 1–2.5 s for chat at 16–128
users), so it serves more users at 50 tok/s, about 23 against 8. With 128 long-prompt users it falls
apart, though: only about 93 requests fit at once (126 without MTP), because the draft layer takes
memory from the KV cache, and the first token waits 80 s. For a shared endpoint I'd keep the
standard recipe.

With requests arriving at random (Poisson arrivals, as in my [users post](/blog/how-many-users-on-one-b300))
the two end up level. At about 3.5 chat requests per second, around 70 requests are running at any
moment with either configuration, each gets about 25 tok/s, and the median first token takes under
half a second. That's roughly 280 people sending one message a minute.

## Standard benchmarks

These use the harness, prompts and settings from my [Kolibri-1 post](/blog/kolibri-1-benchmarks), with
the model card's sampling (temperature 1.0, top-p 0.95, top-k 20) and the default effort, `xhigh`.

| model | GPQA Diamond | AIME 2025 | AIME 2026 | IFBench loose / strict | GPQA tokens per answer |
|---|---:|---:|---:|---:|---:|
| **Qwen3.8-2.4T** | 92.2 | 99.6 | 98.3 | **82.4** / 74.0 | 10,087 |
| Kimi K3.1 Pro | **93.4** | **99.8** | **100.0** | 77.2 / 69.3 | 5,192 |
| Kimi K3 | 92.6 | 93.8 | 95.2 | 76.5 / 72.1 | 4,948 |
| DeepSeek-V4.1-Flash | 89.1 | 98.8 | 98.8 | 79.7 / **75.0** | 10,088 |
| Qwen3.8-27B | 89.3 | 97.7 | 95.6 | 81.7 / 74.4 | 11,925 |
| Mistral Large 4, high | 86.6 | 99.0 | 99.0 | 76.7 / 73.1 | 13,874 |
| Kolibri-1 | 82.6 | 95.6 | 95.2 | 78.8 / 70.3 | 15,954 |

The model card reports 92.6 on GPQA Diamond and 82.8 on IFBench for Qwen3.8-Max, the hosted version
of these weights. Our 92.2 (95% interval 88.5–95.5) and 82.4 loose reproduce both. GPQA and AIME
are within noise of Kimi K3.1 Pro, and IFBench is the best I've measured, five points above Kimi on
loose. But Qwen needs about twice the tokens per GPQA answer (10k against 5k), the same as the
smaller models.

## How it was run

Qwen3.8-2.4T ran from the `Inferact/Qwen3.8-2.4T-A95B-NVFP4` checkpoint on one 8×B300 node with
the published vLLM recipe for B300 and NVFP4: tensor parallelism 8, the `vllm/vllm-openai:qwen38`
image (which runs vLLM's new Rust frontend), the `flashinfer_cutedsl` linear-attention backend,
8,192 batched tokens, 95% of GPU memory, at most 256 sequences and the full 262k context. Three of
every four layers use linear attention (Gated DeltaNet), so the KV cache is large: 3.4M tokens, 13
full-length requests. Startup took about 30 minutes, almost all of it loading 1.74 TB of weights.

The effort goes in the chat template (`chat_template_kwargs: {"reasoning_effort": ...}`). A top-level
`reasoning_effort` field is silently ignored and you get `xhigh`; I checked the rendered prompts to
make sure the low-effort runs really were low. Everything else was the same as for every other
model: greedy decoding, the answer forced to the JSON schema, and the edits applied and checked by
the real build and tests in a Docker container with no network. The server never hung or crashed
in about 20 hours of benchmarking, which is more than I could say for Kimi K3.1 Pro.

| run | budget | reasoning | truncated | mean |
|---|---:|---|---:|---:|
| Qwen3.8-2.4T | 4,096 | `reasoning_effort: low` | 235 / 4,722 | 89.1 |
| Qwen3.8-2.4T, repeat | 4,096 | `reasoning_effort: low` | 240 / 4,722 | 89.0 |
| Qwen3.8-2.4T † | 32,768 | `reasoning_effort: xhigh` | 77 / 4,722 | 93.5 |

The maximum-effort run sent 32 requests at a time for its first four benchmarks and 128 for the rest,
after I paused it to free the node for another job. Concurrency doesn't change greedy results beyond
the usual batch-level noise.
