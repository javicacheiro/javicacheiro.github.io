---
title: 'Benchmarking Amazon Ergo on doctor-bench'
description: 'Amazon''s 1.1T-parameter Ergo always thinks and scores 82.4. One answer in ten runs out of tokens; on the rest it passes as often as Qwen4.'
publishDate: 2026-12-14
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

Ergo is Amazon's first open-weights model: 1.1T parameters, 55B of them active per token, and a
1M-token context, released for software engineering and agentic work. The MXFP4 checkpoint is
626 GB and fits on one 8×H200 node. I ran it through doctor-bench the same way as every other model.

It scores 82.4. That's below every other model of its size class. Kimi K3.1 Pro and
Qwen3.8-2.4T at maximum effort score 93.4 and 93.5, and Qwen4-35B-A3B with thinking, a model with
3B active parameters, scores 86.8. Most of the gap comes from answers it never finishes: one in ten
runs out of tokens, even with a budget of 65,536.

On agentic tasks, where it gets a shell and half an hour, the order reverses: in
[sysadmin-bench](/blog/sysadmin-bench) Ergo is the strongest of the four models I tested.

<figure class="ml">
  <svg viewBox="0 0 640 724" role="img" aria-label="Mean task success over 14 doctor-bench benchmarks: Qwen3.8-2.4T, effort xhigh † 93.5; Kimi K3.1 Pro, thinking max † 93.4; Mistral Large 4, high effort † 92.6; Kimi K3 ‡ 91.7; GLM-5.3 91.6; Kimi K3.1 Pro 91.4; GLM-5.3-Flash 90.9; Qwen3.8-27B + LoRA, thinking * 89.8; DeepSeek-V4.1-Flash-1017 89.3; Qwen3.8-2.4T, effort low 89.1; Qwen3.8-27B + LoRA 88.6; Mistral Large 4 88.6; DeepSeek-V4.1-Flash 88.6; MiMo-V2.6-Pro 88.4; Nemotron Super VL + LoRA 88.4; Qwen4-35B-A3B, thinking * 86.8; Nemotron Super VL, thinking * 84.2; MiMo-V2.6-Flash 84.2; Qwen3.8-27B, thinking * 83.6; Ergo, thinking § 82.4; Qwen3.8-27B 82.0; Qwen4-35B-A3B 80.6; Muse-Spark-Open 80.4; Kolibri-1 + LoRA 78.9; Nemotron Super VL 78.7; Qwen3-4B + 7 domain LoRAs 68.6; Kolibri-1 60.5; Qwen3-4B 51.3.">
      <line x1="230" x2="230" y1="8" y2="690" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="230" y="708" text-anchor="middle">0%</text>
      <line x1="322.5" x2="322.5" y1="8" y2="690" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="322.5" y="708" text-anchor="middle">25%</text>
      <line x1="415" x2="415" y1="8" y2="690" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="415" y="708" text-anchor="middle">50%</text>
      <line x1="507.5" x2="507.5" y1="8" y2="690" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="507.5" y="708" text-anchor="middle">75%</text>
      <line x1="600" x2="600" y1="8" y2="690" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="600" y="708" text-anchor="middle">100%</text>
      <text class="lab" x="220" y="26" text-anchor="end">Qwen3.8-2.4T, effort xhigh †</text>
      <rect x="230" y="14" width="345.9" height="15" rx="2" fill="var(--mut)" fill-opacity=".45" stroke="var(--mut)" stroke-width="1.2"/>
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
      <text class="lab" x="220" y="242" text-anchor="end">Qwen3.8-2.4T, effort low</text>
      <rect x="230" y="230" width="329.7" height="15" rx="2" fill="var(--mut)"/>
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
      <text class="lab" x="220" y="386" text-anchor="end">Qwen4-35B-A3B, thinking *</text>
      <rect x="230" y="374" width="321.2" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="557.2" y="386">86.8</text>
      <text class="lab" x="220" y="410" text-anchor="end">Nemotron Super VL, thinking *</text>
      <rect x="230" y="398" width="311.5" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="547.5" y="410">84.2</text>
      <text class="lab" x="220" y="434" text-anchor="end">MiMo-V2.6-Flash</text>
      <rect x="230" y="422" width="311.5" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="547.5" y="434">84.2</text>
      <text class="lab" x="220" y="458" text-anchor="end">Qwen3.8-27B, thinking *</text>
      <rect x="230" y="446" width="309.3" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="545.3" y="458">83.6</text>
      <text class="lab" x="220" y="482" text-anchor="end" style="font-weight:600">Ergo, thinking §</text>
      <rect x="230" y="470" width="304.9" height="15" rx="2" fill="var(--hl)" fill-opacity=".45" stroke="var(--hl)" stroke-width="1.2"/>
      <text class="val" x="540.9" y="482">82.4</text>
      <text class="lab" x="220" y="506" text-anchor="end">Qwen3.8-27B</text>
      <rect x="230" y="494" width="303.4" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="539.4" y="506">82.0</text>
      <text class="lab" x="220" y="530" text-anchor="end">Qwen4-35B-A3B</text>
      <rect x="230" y="518" width="298.2" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="534.2" y="530">80.6</text>
      <text class="lab" x="220" y="554" text-anchor="end">Muse-Spark-Open</text>
      <rect x="230" y="542" width="297.5" height="15" rx="2" fill="var(--mut)"/>
      <text class="val" x="533.5" y="554">80.4</text>
      <text class="lab" x="220" y="578" text-anchor="end">Kolibri-1 + LoRA</text>
      <rect x="230" y="566" width="291.9" height="15" rx="2" fill="var(--acc)"/>
      <text class="val" x="527.9" y="578">78.9</text>
      <text class="lab" x="220" y="602" text-anchor="end">Nemotron Super VL</text>
      <rect x="230" y="590" width="291.2" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="527.2" y="602">78.7</text>
      <text class="lab" x="220" y="626" text-anchor="end">Qwen3-4B + 7 domain LoRAs</text>
      <rect x="230" y="614" width="253.8" height="15" rx="2" fill="var(--acc)"/>
      <text class="val" x="489.8" y="626">68.6</text>
      <text class="lab" x="220" y="650" text-anchor="end">Kolibri-1</text>
      <rect x="230" y="638" width="223.9" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="459.9" y="650">60.5</text>
      <text class="lab" x="220" y="674" text-anchor="end">Qwen3-4B</text>
      <rect x="230" y="662" width="189.8" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="425.8" y="674">51.3</text>
    </svg>
  <figcaption>Mean task success over the 14 canonical benchmarks, one greedy attempt per problem. Orange: Ergo. Grey: other open models. Blue: base models with my LoRA adapters. Light: the same base models without them. Every row has 4,096 output tokens except † side runs with reasoning at its maximum and 32,768 tokens (not leaderboard rows), * thinking mode with 32,768, and § Ergo, which always thinks, with 65,536. ‡ Kimi K3 is also the teacher behind part of the benchmark.</figcaption>
</figure>

## Ergo always thinks

The model card says it plainly: "Amazon Ergo always reasons", with a fixed reasoning effort. The
chat template does accept `enable_thinking: false`, but all it does is close the reasoning block
before the model starts, which the card doesn't offer as a mode. So there is no standard row for
Ergo. I ran it with thinking on, as it's meant to be used, and treated the result like the other
maximum-effort runs: a side run, not a leaderboard row.

For the budget I first ran a 70-problem sample, five from each benchmark, with 131,072 tokens, the
most the card recommends. 65 answers used fewer than 20,000 tokens, and the other 5 ran all the way
to the cap. None ended between 20,000 and 100,000. A larger budget doesn't rescue the answers that
don't finish, so I used 65,536 for the full run, more than three times the longest finished answer.

## Where the points go

Of the 4,722 answers, 480 hit the 65,536-token cap: 10%, against 25 for Kimi K3.1 Pro at maximum
effort with half the budget, and 205 for Qwen4 with thinking. It isn't only the hard problems. 9% of
the easy problems ran out, against 13% of the hard ones. Kimi K3.1 Pro solves 414 of those 480, and
Qwen4 solves 363.

Leave the truncated answers out and Ergo passes 91.7% of the rest, the same as Qwen4 with thinking
(91.8%) and two points below Kimi K3.1 Pro at maximum effort (93.8%). When it finishes, it's a
reasonable model. It just doesn't finish often enough.

Every model here gets greedy decoding, so that runs can be repeated. The card recommends sampling
at temperature 1.0, and greedy decoding is known to make some reasoning models loop. I didn't test
whether sampling would help.

The second loss is Kubernetes. Ergo names the wrong injected fault in 88 of the 544 Kubernetes
problems, against 50 for Kimi K3.1 Pro at maximum effort and 22 for Qwen4. The misses are spread
over many fault types (removed API versions, typos in RBAC rules and node selectors, wrong enum
case), not concentrated in one. With the 49 Kubernetes truncations on top, that's 73.3 on the
category, 20 points below Qwen4.

Builds are the third. The in-distribution build benchmark scores 66.8, lower than every other frontier
model except MiMo-V2.6-Flash (65.6), from 45 truncations and 35 edits that don't apply.

## Results by category

Mean task success per category (the mean of that category's benchmarks):

| model | build | linux | hpc | ml-systems | gromacs | slurm-admin | kubernetes |
|---|---:|---:|---:|---:|---:|---:|---:|
| Kimi K3.1 Pro, thinking max † | 87.4 | **95.2** | **97.5** | **96.5** | **96.3** | 92.4 | 89.8 |
| Mistral Large 4, high effort † | **91.2** | 89.1 | 97.0 | 94.0 | 91.9 | 89.3 | **95.9** |
| GLM-5.3 | 84.8 | 91.3 | 95.9 | 94.5 | 92.1 | 90.9 | 91.8 |
| GLM-5.3-Flash | 85.2 | 90.7 | 93.1 | 92.2 | 90.5 | **91.6** | 92.8 |
| DeepSeek-V4.1-Flash-1017 | 87.3 | 84.9 | 93.1 | 89.8 | 87.5 | 86.8 | 94.9 |
| Qwen4-35B-A3B, thinking \* | 86.2 | 92.9 | 92.8 | 88.0 | 80.5 | 80.5 | 93.1 |
| **Ergo, thinking §** | 73.3 | 84.6 | 91.1 | 84.3 | 86.2 | 84.4 | 73.3 |

Ergo does best on HPC jobs (91.1), GROMACS (86.2) and Slurm administration (84.4). On the last two
it's ahead of Qwen4, by six and four points, but still behind the Flash models. On Kubernetes it's last among the frontier models by 16
points, and on builds only MiMo-V2.6-Flash scores lower (72.3).

Counted per problem, Kimi K3.1 Pro at maximum effort passes 597 that Ergo fails, and Ergo passes 80
that Kimi fails. Against Qwen4 with thinking it's 563 against 304.

The ml-systems column covers only the 269 of 530 problems that can be validated without a GPU.

## How it was run

Ergo ran from the official `Amazon-FMR/Ergo` checkpoint (MXFP4) on one 8×H200 node, with the
published vLLM recipe for H200: the `vllm/vllm-openai:amazon-fmr-ergo` image, tensor parallelism 8
with expert parallelism, and DSpark speculative decoding with 8 draft tokens. It needed three
changes to start on this node:

- **Expert kernels.** On Hopper vLLM picks a MoE kernel that Ergo doesn't support, so I set
  `--moe-backend marlin`.
- **Context and sequences.** The weights take 83.7 GiB of each GPU's 141 GB, which leaves room for
  at most 64 sequences and 262,144 tokens of context, not the 1M in the recipe.
- **NVLS off.** The node has a stale NVLink SHARP state that makes NCCL fail at startup. I set
  `NCCL_NVLS_ENABLE=0`, which has nothing to do with the model.

Startup took three minutes once the weights were on local disk. Everything else was the same as
for every other model: greedy decoding, the answer forced to the JSON schema, and the edits applied
and checked by the real build and tests in a Docker container with no network. The server didn't
hang or crash during the run.

| run | budget | thinking | truncated | mean |
|---|---:|---|---:|---:|
| Ergo § | 65,536 | always on, fixed effort | 480 / 4,722 | 82.4 |

Run to run, the mean of a model moves by about ±0.2 and a single benchmark by about ±3.
