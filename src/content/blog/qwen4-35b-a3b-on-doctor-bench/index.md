---
title: 'Benchmarking Qwen4-35B-A3B on doctor-bench'
description: 'With 3B active parameters and thinking on, Qwen4-35B-A3B scores 86.8, three points above the dense Qwen3.8-27B. With thinking off it scores 80.6.'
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

Qwen4-35B-A3B is the first open model of the Qwen4 series: 35B parameters with 3B active per
token, plus a 20B n-gram embedding table. It uses the same hybrid layout as Qwen3.8-2.4T, three
linear-attention layers for every full-attention layer. In FP8 it fits on a single H200, so I ran it
on one 8×H200 node, a full copy per GPU, and put it through doctor-bench the same way as every other
model.

With thinking off, under the standard rules (4,096 output tokens), it scores 80.6. That's level with
Muse-Spark-Open and slightly below Qwen3.8-27B (82.0), the dense model of about the same size. With
thinking on and 32,768 tokens it scores 86.8, three points above Qwen3.8-27B with thinking. That puts
it ahead of MiMo-V2.6-Flash and about two points below DeepSeek-V4.1-Flash and Mistral Large 4.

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
      <text class="lab" x="220" y="386" text-anchor="end" style="font-weight:600">Qwen4-35B-A3B, thinking *</text>
      <rect x="230" y="374" width="321.2" height="15" rx="2" fill="var(--hl)"/>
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
      <text class="lab" x="220" y="482" text-anchor="end">Ergo, thinking §</text>
      <rect x="230" y="470" width="304.9" height="15" rx="2" fill="var(--mut)" fill-opacity=".45" stroke="var(--mut)" stroke-width="1.2"/>
      <text class="val" x="540.9" y="482">82.4</text>
      <text class="lab" x="220" y="506" text-anchor="end">Qwen3.8-27B</text>
      <rect x="230" y="494" width="303.4" height="15" rx="2" fill="var(--base)"/>
      <text class="val" x="539.4" y="506">82.0</text>
      <text class="lab" x="220" y="530" text-anchor="end" style="font-weight:600">Qwen4-35B-A3B</text>
      <rect x="230" y="518" width="298.2" height="15" rx="2" fill="var(--hl)"/>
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
  <figcaption>Mean task success over the 14 canonical benchmarks, one greedy attempt per problem. Orange: Qwen4-35B-A3B. Grey: other open models. Blue: base models with my LoRA adapters. Light: the same base models without them. Every row has 4,096 output tokens except † side runs with reasoning at its maximum and 32,768 tokens (not leaderboard rows), * thinking mode with 32,768, and § Ergo, which always thinks, with 65,536. ‡ Kimi K3 is also the teacher behind part of the benchmark.</figcaption>
</figure>

## Thinking on and off

Qwen4 switches thinking on and off through the chat template (`enable_thinking`). With it off, a
probe request returned 0 reasoning tokens, and only 46 of the 4,722 answers ran out of room. With it
on, at the default effort and 32,768 tokens, 205 did.

Thinking mostly fixes broken edits. With it off, 484 answers applied cleanly but left a build or test
that still failed. With it on, that drops to 98. Edits that don't apply go from 286 to
208. Counted per problem, 563 fail with thinking off and pass with it on, and 264 go
the other way.

The gain isn't even across domains:

| category | thinking off | thinking on | change |
|---|---:|---:|---:|
| build | 75.6 | 86.2 | +10.6 |
| linux | 79.1 | 92.9 | +13.8 |
| hpc | 86.4 | 92.8 | +6.4 |
| ml-systems | 76.4 | 88.0 | +11.6 |
| gromacs | 76.8 | 80.5 | +3.7 |
| slurm-admin | 79.8 | 80.5 | +0.7 |
| kubernetes | 89.7 | 93.1 | +3.4 |

Builds, Linux services and ML systems gain 10 to 14 points. GROMACS gains little because 72 of its
491 answers hit the 32,768-token cap, more than any other category, and Slurm administration barely
moves at all. Within Slurm, the transfer benchmark goes up six points while v2 and in-distribution
each go down about two, within the noise of a single benchmark (±3).

## Against Qwen3.8-27B

Qwen3.8-27B is the closest model in the series: dense, 27B parameters, all active. I also trained
my LoRA adapters on it, so it has the most results in the table.

| run | Qwen4-35B-A3B | Qwen3.8-27B | Qwen4 only | Qwen3.8 only |
|---|---:|---:|---:|---:|
| thinking off, 4,096 | 80.6 | 82.0 | 360 | 377 |
| thinking on, 32,768 | 86.8 | 83.6 | 437 | 288 |

"Qwen4 only" counts the problems Qwen4 passes and Qwen3.8-27B fails, and "Qwen3.8 only" the
reverse. With thinking off the two are level: the 1.4-point gap on the mean comes from a near-even
swap of problems. With thinking on, Qwen4 is clearly ahead. Qwen3.8-27B gains only 1.6 points from
thinking; Qwen4 gains 6.2, with a ninth of the active parameters.

The gap closes again once Qwen3.8-27B gets my adapters: 88.6 with thinking off and 89.8 with it on,
both above Qwen4 with thinking. The adapters were trained on the same domains as the benchmarks, so
that isn't a like-for-like comparison, but it shows how much of the gap a domain fine-tune covers.

## Results by category

Mean task success per category (the mean of that category's benchmarks):

| model | build | linux | hpc | ml-systems | gromacs | slurm-admin | kubernetes |
|---|---:|---:|---:|---:|---:|---:|---:|
| GLM-5.3 | 84.8 | 91.3 | **95.9** | **94.5** | **92.1** | 90.9 | 91.8 |
| GLM-5.3-Flash | 85.2 | 90.7 | 93.1 | 92.2 | 90.5 | **91.6** | 92.8 |
| DeepSeek-V4.1-Flash-1017 | **87.3** | 84.9 | 93.1 | 89.8 | 87.5 | 86.8 | **94.9** |
| **Qwen4-35B-A3B, thinking \*** | 86.2 | **92.9** | 92.8 | 88.0 | 80.5 | 80.5 | 93.1 |
| MiMo-V2.6-Flash | 72.3 | 86.5 | 88.2 | 86.4 | 81.6 | 84.8 | 90.2 |
| Qwen3.8-27B, thinking \* | 74.2 | 87.8 | 88.5 | 89.3 | 77.4 | 82.8 | 87.8 |
| Qwen3.8-27B | 70.3 | 87.1 | 83.3 | 83.7 | 76.8 | 82.6 | 92.5 |
| **Qwen4-35B-A3B** | 75.6 | 79.1 | 86.4 | 76.4 | 76.8 | 79.8 | 89.7 |

With thinking on, Qwen4 is level with the best Flash models on builds, Linux services, HPC and
Kubernetes, and has the best Linux score of the table. It falls behind on GROMACS and Slurm
administration, by 6 to 12 points, and that's where most of the gap on the mean comes from. These
are the two most specialised domains in the benchmark, and the ones where it truncates most often
(72 and 50 answers).

The ml-systems column covers only the 269 of 530 problems that can be validated without a GPU.

## How it was run

Qwen4-35B-A3B ran from the official `Qwen/Qwen4-35B-A3B-FP8` checkpoint on one 8×H200 node, with the
published vLLM recipe for H200: the `vllm/vllm-openai:qwen4` image (with vLLM's Rust frontend),
tensor parallelism 1, an NVFP4 KV cache, multi-token prediction with 3 draft tokens, and the Qwen4
reasoning and tool parsers. The recipe serves one GPU, so I ran eight copies behind one endpoint
with data parallelism 8.

Thinking goes in the chat template (`chat_template_kwargs: {"enable_thinking": ...}`). Everything
else was the same as for every other model: greedy decoding, the answer forced to the JSON schema,
and the edits applied and checked by the real build and tests in a Docker container with no network.

| run | budget | thinking | truncated | mean |
|---|---:|---|---:|---:|
| Qwen4-35B-A3B | 4,096 | off | 46 / 4,722 | 80.6 |
| Qwen4-35B-A3B \* | 32,768 | on, default effort | 205 / 4,722 | 86.8 |

Run to run, the mean of a model moves by about ±0.2 and a single benchmark by about ±3.
