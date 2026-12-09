---
title: 'NV-Reason-CT vs RADAR on 5,000 abdominal CTs'
description: "NVIDIA's generative CT model against DAMO's RADAR on the MERLIN test set: same 30 findings, same studies, paired bootstrap, plus what it takes to serve it."
publishDate: 2026-10-18
draft: false
tags:
  - ai
  - medical-imaging
  - ct
  - benchmarking
  - gpu
---

<style>
.ct {
  --ok: #0e9384;
  --bad: #c2410c;
  --grid: hsl(var(--border));
  --ink: hsl(var(--foreground));
  --dim: hsl(var(--muted-foreground));
  margin: 2rem 0;
}
.dark .ct { --ok: #2f9e8f; --bad: #cf6238; }
.ct svg { width: 100%; height: auto; display: block; overflow: visible; }
.ct figcaption { font-size: .875rem; line-height: 1.55; color: var(--dim); margin-top: .8rem; }
.ct .lab { font-size: 12px; fill: var(--ink); }
.ct .sub { font-size: 10.5px; fill: var(--dim); }
.ct .val { font-size: 11.5px; font-weight: 600; fill: var(--ink); }
.ct rect:hover { opacity: .8; }
</style>

Two weeks ago I reproduced [RADAR](https://github.com/alibaba-damo-academy/damo-radar),
DAMO Academy's abdominal CT model, on the 5,125 CTs of the MERLIN test set, and got its
published zero-shot numbers back to the third decimal: a mean AUROC of 0.918 on the 21
organ-level findings and 0.876 over all 30. In late September NVIDIA released
[NV-Reason-CT](https://huggingface.co/nvidia/NV-Reason-CT), a very different kind of CT
model: a generative 3D vision-language model that writes structured reports, walks
through its reasoning and answers follow-up questions about a scan. Its
[paper](https://arxiv.org/abs/2609.27511) also reports results on Merlin.

So I ran it on the same test set, scored it on the same studies with the same metric
code, and compared the two head to head.

**RADAR wins, clearly.** NV-Reason-CT reaches a macro AUROC of **0.825** where RADAR
reaches **0.876**, a gap of −0.052 with a 95 % confidence interval of −0.062 to −0.041.
The gap has a shape, though: NV-Reason-CT is better on 8 of the 9 findings that RADAR
reads from the whole image, and worse on all 21 that RADAR reads organ by organ from its
own segmentation. And RADAR has seen MERLIN's training split, while NV-Reason-CT has not.

## Two very different readers

| | RADAR+ (fine-tuned on MERLIN) | NV-Reason-CT |
|---|---|---|
| From | Alibaba DAMO Academy, *Science* 2026 | NVIDIA, NIH, University of Zurich, Sept 2026 |
| Kind | contrastive (CLIP-style) image–text model | generative vision-language model |
| Image encoder | 3D encoder with a 36-structure segmentation | Primus 3D ViT (COLIPRI init), 8×8×8 patches |
| Language side | BERT text encoder, prompts only | Qwen3.5-4B, all 13,824 visual tokens with 3D MRoPE |
| Input | whole scan at 1 × 1 × 5 mm, sliding windows | one 192³ cube at 2 mm (384 mm per side), chest or abdomen |
| How a finding is scored | image vs. "finding" and "normal" prompt similarity, on that organ's region | P(Yes) to "{Finding}: present or absent in this CT?" |
| Saw MERLIN in training | yes (fine-tuned on the training split) | no |
| Writes reports | no | yes, with reasoning and follow-ups |
| Licence | CC BY-NC-SA 4.0 | OpenMDW-1.1 |

RADAR scores each finding on its organ. For "renal cyst" it segments the kidneys, crops
around them and compares that crop's features with "renal cyst" against "kidney is
normal". Nine findings without a single organ, such as ascites or free air, are scored on
the whole image instead.

NV-Reason-CT has no segmentation step. Its processor resamples the scan to 2 mm, finds the
lungs with a simple air-threshold heuristic, and cuts one 384 mm cube: centred on the lungs
for the chest, or from the lung base down for the abdomen. Everything the model knows about
the scan is in that cube, as a 24 × 24 × 24 grid of visual tokens fed straight into the
language model.

## Method

**Data.** The MERLIN test split: 5,125 abdominal CTs from Stanford, of which 5,082 carry
the 30 report-derived zero-shot labels (positive, negative, or not mentioned). MERLIN is
under a Stanford AIMI data-use agreement, so only aggregate numbers leave the machine.

**Scoring NV-Reason-CT.** I followed the paper's Merlin protocol (Section 5.2.1). Each
finding is one question with thinking disabled. The score is the two-way softmax of the
"Yes" and "No" logits at the first generated position. Six lower-thoracic findings (aortic
valve and coronary calcification, cardiomegaly, pleural effusion, atelectasis, hiatal
hernia) use the chest cube, the other 24 the abdominal one. The paper says its prompt was
"selected after prompt exploration on this same released test cohort", but does not print
it, so I used the uniform prompt it gives for CT-RATE:

```text
{Finding}: present or absent in this CT? Answer Yes (for present) or No (for absent).
```

**Two protocols.**

- *All labelled studies*: per finding, every study labelled positive or negative, "not
  mentioned" left out. This is MERLIN's own protocol and the one behind RADAR's 0.876.
  RADAR's per-study scores from my earlier run go through the same script, which
  reproduces its 0.8761 exactly. Both models are scored on the same 5,082 studies, so the
  difference can be bootstrapped by resampling studies.
- *Balanced* (the paper's Table 5): per finding, the larger class is subsampled to the size
  of the smaller one. F1 at P(Yes) ≥ 0.5, no threshold tuning. The paper's case IDs are not
  released, so I report the mean of 20 random balanced draws.

## Results

| MERLIN test set, 30 findings | NV-Reason-CT (mine) | NV-Reason-CT (paper) | RADAR (same studies) |
|---|---|---|---|
| Macro AUROC, all labelled studies | **0.825** | — | **0.876** |
| … 21 findings RADAR reads per organ | 0.830 | — | 0.918 |
| … 9 findings RADAR reads on the whole image | 0.812 | — | 0.779 |
| Balanced cohort, study–finding pairs | 11,348 | 11,348 | — |
| Balanced macro F1 at 0.5 | 0.756 | 0.766 | — |
| Balanced macro AUROC | 0.823 | 0.833 | — |
| Time for 5,125 CTs on 8× H200 | 37.7 min | — | ~23 min |

The balanced cohort comes out at exactly the paper's 11,348 study–finding pairs, and my
numbers land about one point under NVIDIA's. That is about what a prompt tuned on the test
set should be worth, so I read it as a successful reproduction.

Against RADAR, the paired bootstrap over studies gives NV-Reason-CT − RADAR = −0.052
(95 % CI −0.062 to −0.041). Dropping the 59 CTs (1.2 %) where the lung heuristic failed and
the processor fell back to a crop at the top of the scan changes nothing: −0.053.

<figure class="ct">
<svg viewBox="0 0 640 708" role="img" aria-label="Difference in AUROC, NV-Reason-CT minus RADAR, for the 30 MERLIN findings. Pancreatic atrophy: 0.737 versus 0.940; Hepatic steatosis: 0.716 versus 0.902; Renal hypodensities: 0.738 versus 0.906; Renal cyst: 0.794 versus 0.944; Gallstones: 0.810 versus 0.947; Biliary ductal dilation: 0.815 versus 0.950; Submucosal edema: 0.751 versus 0.884; Appendicitis: 0.730 versus 0.839; Bowel obstruction: 0.871 versus 0.977; Hydronephrosis: 0.836 versus 0.939; Surgically absent gallbladder: 0.840 versus 0.938; Metastatic disease: 0.862 versus 0.956; Splenomegaly: 0.891 versus 0.979; Hiatal hernia: 0.845 versus 0.886; Cardiomegaly: 0.865 versus 0.903; Atherosclerosis: 0.854 versus 0.891; Atelectasis: 0.833 versus 0.861; Aortic valve calcification: 0.952 versus 0.975; Hepatomegaly: 0.841 versus 0.863; Abdominal aortic aneurysm: 0.978 versus 0.996; Pleural effusion: 0.965 versus 0.981; Fracture: 0.767 versus 0.774; Coronary calcification: 0.838 versus 0.831; Anasarca: 0.911 versus 0.893; Thrombosis: 0.613 versus 0.592; Lymphadenopathy: 0.676 versus 0.648; Ascites: 0.951 versus 0.895; Osteopenia: 0.917 versus 0.852; Prostatomegaly: 0.677 versus 0.583; Free air: 0.866 versus 0.758.">
  <line x1="260" y1="28" x2="260" y2="698" stroke="var(--grid)"/>
  <text class="sub" x="260" y="22" text-anchor="middle">-0.2</text>
  <line x1="365" y1="28" x2="365" y2="698" stroke="var(--grid)"/>
  <text class="sub" x="365" y="22" text-anchor="middle">-0.1</text>
  <line x1="470" y1="28" x2="470" y2="698" stroke="var(--dim)" stroke-width="1.5"/>
  <text class="sub" x="470" y="22" text-anchor="middle">0</text>
  <line x1="575" y1="28" x2="575" y2="698" stroke="var(--grid)"/>
  <text class="sub" x="575" y="22" text-anchor="middle">+0.1</text>
  <text class="lab" x="200" y="45" text-anchor="end">Pancreatic atrophy</text>
  <text class="sub" x="200" y="55" text-anchor="end">RADAR: organ · 0.737 vs 0.940</text>
  <rect x="257.6" y="38" width="212.4" height="12" rx="2" fill="var(--bad)"><title>Pancreatic atrophy: NV-Reason-CT 0.7374, RADAR 0.9397 (161 positive / 3197 negative studies)</title></rect>
  <text class="val" x="252.6" y="48" text-anchor="end">-0.202</text>
  <text class="lab" x="200" y="67" text-anchor="end">Hepatic steatosis</text>
  <text class="sub" x="200" y="77" text-anchor="end">RADAR: organ · 0.716 vs 0.902</text>
  <rect x="274.6" y="60" width="195.4" height="12" rx="2" fill="var(--bad)"><title>Hepatic steatosis: NV-Reason-CT 0.7163, RADAR 0.9024 (272 positive / 27 negative studies)</title></rect>
  <text class="val" x="269.6" y="70" text-anchor="end">-0.186</text>
  <text class="lab" x="200" y="89" text-anchor="end">Renal hypodensities</text>
  <text class="sub" x="200" y="99" text-anchor="end">RADAR: organ · 0.738 vs 0.906</text>
  <rect x="293.4" y="82" width="176.6" height="12" rx="2" fill="var(--bad)"><title>Renal hypodensities: NV-Reason-CT 0.7376, RADAR 0.9058 (122 positive / 1355 negative studies)</title></rect>
  <text class="val" x="288.4" y="92" text-anchor="end">-0.168</text>
  <text class="lab" x="200" y="111" text-anchor="end">Renal cyst</text>
  <text class="sub" x="200" y="121" text-anchor="end">RADAR: organ · 0.794 vs 0.944</text>
  <rect x="312.5" y="104" width="157.5" height="12" rx="2" fill="var(--bad)"><title>Renal cyst: NV-Reason-CT 0.7939, RADAR 0.9440 (546 positive / 1412 negative studies)</title></rect>
  <text class="val" x="307.5" y="114" text-anchor="end">-0.150</text>
  <text class="lab" x="200" y="133" text-anchor="end">Gallstones</text>
  <text class="sub" x="200" y="143" text-anchor="end">RADAR: organ · 0.810 vs 0.947</text>
  <rect x="326.0" y="126" width="144.0" height="12" rx="2" fill="var(--bad)"><title>Gallstones: NV-Reason-CT 0.8098, RADAR 0.9469 (148 positive / 248 negative studies)</title></rect>
  <text class="val" x="321.0" y="136" text-anchor="end">-0.137</text>
  <text class="lab" x="200" y="155" text-anchor="end">Biliary ductal dilation</text>
  <text class="sub" x="200" y="165" text-anchor="end">RADAR: organ · 0.815 vs 0.950</text>
  <rect x="327.3" y="148" width="142.7" height="12" rx="2" fill="var(--bad)"><title>Biliary ductal dilation: NV-Reason-CT 0.8145, RADAR 0.9504 (52 positive / 211 negative studies)</title></rect>
  <text class="val" x="322.3" y="158" text-anchor="end">-0.136</text>
  <text class="lab" x="200" y="177" text-anchor="end">Submucosal edema</text>
  <text class="sub" x="200" y="187" text-anchor="end">RADAR: organ · 0.751 vs 0.884</text>
  <rect x="330.5" y="170" width="139.5" height="12" rx="2" fill="var(--bad)"><title>Submucosal edema: NV-Reason-CT 0.7514, RADAR 0.8842 (144 positive / 162 negative studies)</title></rect>
  <text class="val" x="325.5" y="180" text-anchor="end">-0.133</text>
  <text class="lab" x="200" y="199" text-anchor="end">Appendicitis</text>
  <text class="sub" x="200" y="209" text-anchor="end">RADAR: organ · 0.730 vs 0.839</text>
  <rect x="356.1" y="192" width="113.9" height="12" rx="2" fill="var(--bad)"><title>Appendicitis: NV-Reason-CT 0.7301, RADAR 0.8386 (43 positive / 52 negative studies)</title></rect>
  <text class="val" x="351.1" y="202" text-anchor="end">-0.108</text>
  <text class="lab" x="200" y="221" text-anchor="end">Bowel obstruction</text>
  <text class="sub" x="200" y="231" text-anchor="end">RADAR: organ · 0.871 vs 0.977</text>
  <rect x="358.9" y="214" width="111.1" height="12" rx="2" fill="var(--bad)"><title>Bowel obstruction: NV-Reason-CT 0.8709, RADAR 0.9767 (72 positive / 1345 negative studies)</title></rect>
  <text class="val" x="353.9" y="224" text-anchor="end">-0.106</text>
  <text class="lab" x="200" y="243" text-anchor="end">Hydronephrosis</text>
  <text class="sub" x="200" y="253" text-anchor="end">RADAR: organ · 0.836 vs 0.939</text>
  <rect x="362.1" y="236" width="107.9" height="12" rx="2" fill="var(--bad)"><title>Hydronephrosis: NV-Reason-CT 0.8363, RADAR 0.9390 (112 positive / 2079 negative studies)</title></rect>
  <text class="val" x="357.1" y="246" text-anchor="end">-0.103</text>
  <text class="lab" x="200" y="265" text-anchor="end">Surgically absent gallbladder</text>
  <text class="sub" x="200" y="275" text-anchor="end">RADAR: organ · 0.840 vs 0.938</text>
  <rect x="367.7" y="258" width="102.3" height="12" rx="2" fill="var(--bad)"><title>Surgically absent gallbladder: NV-Reason-CT 0.8404, RADAR 0.9378 (843 positive / 2186 negative studies)</title></rect>
  <text class="val" x="362.7" y="268" text-anchor="end">-0.097</text>
  <text class="lab" x="200" y="287" text-anchor="end">Metastatic disease</text>
  <text class="sub" x="200" y="297" text-anchor="end">RADAR: whole image · 0.862 vs 0.956</text>
  <rect x="371.4" y="280" width="98.6" height="12" rx="2" fill="var(--bad)"><title>Metastatic disease: NV-Reason-CT 0.8617, RADAR 0.9556 (46 positive / 123 negative studies)</title></rect>
  <text class="val" x="366.4" y="290" text-anchor="end">-0.094</text>
  <text class="lab" x="200" y="309" text-anchor="end">Splenomegaly</text>
  <text class="sub" x="200" y="319" text-anchor="end">RADAR: organ · 0.891 vs 0.979</text>
  <rect x="377.8" y="302" width="92.2" height="12" rx="2" fill="var(--bad)"><title>Splenomegaly: NV-Reason-CT 0.8913, RADAR 0.9791 (141 positive / 3225 negative studies)</title></rect>
  <text class="val" x="372.8" y="312" text-anchor="end">-0.088</text>
  <text class="lab" x="200" y="331" text-anchor="end">Hiatal hernia</text>
  <text class="sub" x="200" y="341" text-anchor="end">RADAR: organ · 0.845 vs 0.886</text>
  <rect x="427.7" y="324" width="42.3" height="12" rx="2" fill="var(--bad)"><title>Hiatal hernia: NV-Reason-CT 0.8455, RADAR 0.8857 (312 positive / 1847 negative studies)</title></rect>
  <text class="val" x="422.7" y="334" text-anchor="end">-0.040</text>
  <text class="lab" x="200" y="353" text-anchor="end">Cardiomegaly</text>
  <text class="sub" x="200" y="363" text-anchor="end">RADAR: organ · 0.865 vs 0.903</text>
  <rect x="430.1" y="346" width="39.9" height="12" rx="2" fill="var(--bad)"><title>Cardiomegaly: NV-Reason-CT 0.8647, RADAR 0.9027 (119 positive / 291 negative studies)</title></rect>
  <text class="val" x="425.1" y="356" text-anchor="end">-0.038</text>
  <text class="lab" x="200" y="375" text-anchor="end">Atherosclerosis</text>
  <text class="sub" x="200" y="385" text-anchor="end">RADAR: organ · 0.854 vs 0.891</text>
  <rect x="431.1" y="368" width="38.9" height="12" rx="2" fill="var(--bad)"><title>Atherosclerosis: NV-Reason-CT 0.8540, RADAR 0.8911 (879 positive / 55 negative studies)</title></rect>
  <text class="val" x="426.1" y="378" text-anchor="end">-0.037</text>
  <text class="lab" x="200" y="397" text-anchor="end">Atelectasis</text>
  <text class="sub" x="200" y="407" text-anchor="end">RADAR: organ · 0.833 vs 0.861</text>
  <rect x="439.9" y="390" width="30.1" height="12" rx="2" fill="var(--bad)"><title>Atelectasis: NV-Reason-CT 0.8327, RADAR 0.8613 (903 positive / 990 negative studies)</title></rect>
  <text class="val" x="434.9" y="400" text-anchor="end">-0.029</text>
  <text class="lab" x="200" y="419" text-anchor="end">Aortic valve calcification</text>
  <text class="sub" x="200" y="429" text-anchor="end">RADAR: organ · 0.952 vs 0.975</text>
  <rect x="446.2" y="412" width="23.8" height="12" rx="2" fill="var(--bad)"><title>Aortic valve calcification: NV-Reason-CT 0.9522, RADAR 0.9748 (72 positive / 69 negative studies)</title></rect>
  <text class="val" x="441.2" y="422" text-anchor="end">-0.023</text>
  <text class="lab" x="200" y="441" text-anchor="end">Hepatomegaly</text>
  <text class="sub" x="200" y="451" text-anchor="end">RADAR: organ · 0.841 vs 0.863</text>
  <rect x="447.2" y="434" width="22.8" height="12" rx="2" fill="var(--bad)"><title>Hepatomegaly: NV-Reason-CT 0.8413, RADAR 0.8630 (57 positive / 1150 negative studies)</title></rect>
  <text class="val" x="442.2" y="444" text-anchor="end">-0.022</text>
  <text class="lab" x="200" y="463" text-anchor="end">Abdominal aortic aneurysm</text>
  <text class="sub" x="200" y="473" text-anchor="end">RADAR: organ · 0.978 vs 0.996</text>
  <rect x="451.6" y="456" width="18.4" height="12" rx="2" fill="var(--bad)"><title>Abdominal aortic aneurysm: NV-Reason-CT 0.9780, RADAR 0.9955 (17 positive / 79 negative studies)</title></rect>
  <text class="val" x="446.6" y="466" text-anchor="end">-0.017</text>
  <text class="lab" x="200" y="485" text-anchor="end">Pleural effusion</text>
  <text class="sub" x="200" y="495" text-anchor="end">RADAR: organ · 0.965 vs 0.981</text>
  <rect x="452.5" y="478" width="17.5" height="12" rx="2" fill="var(--bad)"><title>Pleural effusion: NV-Reason-CT 0.9647, RADAR 0.9813 (834 positive / 556 negative studies)</title></rect>
  <text class="val" x="447.5" y="488" text-anchor="end">-0.017</text>
  <text class="lab" x="200" y="507" text-anchor="end">Fracture</text>
  <text class="sub" x="200" y="517" text-anchor="end">RADAR: organ · 0.767 vs 0.774</text>
  <rect x="462.3" y="500" width="7.7" height="12" rx="2" fill="var(--bad)"><title>Fracture: NV-Reason-CT 0.7669, RADAR 0.7742 (177 positive / 196 negative studies)</title></rect>
  <text class="val" x="457.3" y="510" text-anchor="end">-0.007</text>
  <text class="lab" x="200" y="529" text-anchor="end">Coronary calcification</text>
  <text class="sub" x="200" y="539" text-anchor="end">RADAR: whole image · 0.838 vs 0.831</text>
  <rect x="470.0" y="522" width="6.5" height="12" rx="2" fill="var(--ok)"><title>Coronary calcification: NV-Reason-CT 0.8376, RADAR 0.8314 (63 positive / 372 negative studies)</title></rect>
  <text class="val" x="481.5" y="532" text-anchor="start">+0.006</text>
  <text class="lab" x="200" y="551" text-anchor="end">Anasarca</text>
  <text class="sub" x="200" y="561" text-anchor="end">RADAR: whole image · 0.911 vs 0.893</text>
  <rect x="470.0" y="544" width="18.9" height="12" rx="2" fill="var(--ok)"><title>Anasarca: NV-Reason-CT 0.9114, RADAR 0.8934 (352 positive / 1992 negative studies)</title></rect>
  <text class="val" x="493.9" y="554" text-anchor="start">+0.018</text>
  <text class="lab" x="200" y="573" text-anchor="end">Thrombosis</text>
  <text class="sub" x="200" y="583" text-anchor="end">RADAR: whole image · 0.613 vs 0.592</text>
  <rect x="470.0" y="566" width="21.9" height="12" rx="2" fill="var(--ok)"><title>Thrombosis: NV-Reason-CT 0.6130, RADAR 0.5921 (77 positive / 32 negative studies)</title></rect>
  <text class="val" x="496.9" y="576" text-anchor="start">+0.021</text>
  <text class="lab" x="200" y="595" text-anchor="end">Lymphadenopathy</text>
  <text class="sub" x="200" y="605" text-anchor="end">RADAR: whole image · 0.676 vs 0.648</text>
  <rect x="470.0" y="588" width="29.1" height="12" rx="2" fill="var(--ok)"><title>Lymphadenopathy: NV-Reason-CT 0.6759, RADAR 0.6482 (49 positive / 205 negative studies)</title></rect>
  <text class="val" x="504.1" y="598" text-anchor="start">+0.028</text>
  <text class="lab" x="200" y="617" text-anchor="end">Ascites</text>
  <text class="sub" x="200" y="627" text-anchor="end">RADAR: whole image · 0.951 vs 0.895</text>
  <rect x="470.0" y="610" width="58.7" height="12" rx="2" fill="var(--ok)"><title>Ascites: NV-Reason-CT 0.9506, RADAR 0.8947 (365 positive / 183 negative studies)</title></rect>
  <text class="val" x="533.7" y="620" text-anchor="start">+0.056</text>
  <text class="lab" x="200" y="639" text-anchor="end">Osteopenia</text>
  <text class="sub" x="200" y="649" text-anchor="end">RADAR: whole image · 0.917 vs 0.852</text>
  <rect x="470.0" y="632" width="68.1" height="12" rx="2" fill="var(--ok)"><title>Osteopenia: NV-Reason-CT 0.9172, RADAR 0.8523 (147 positive / 1069 negative studies)</title></rect>
  <text class="val" x="543.1" y="642" text-anchor="start">+0.065</text>
  <text class="lab" x="200" y="661" text-anchor="end">Prostatomegaly</text>
  <text class="sub" x="200" y="671" text-anchor="end">RADAR: whole image · 0.677 vs 0.583</text>
  <rect x="470.0" y="654" width="98.2" height="12" rx="2" fill="var(--ok)"><title>Prostatomegaly: NV-Reason-CT 0.6766, RADAR 0.5831 (81 positive / 1213 negative studies)</title></rect>
  <text class="val" x="573.2" y="664" text-anchor="start">+0.094</text>
  <text class="lab" x="200" y="683" text-anchor="end">Free air</text>
  <text class="sub" x="200" y="693" text-anchor="end">RADAR: whole image · 0.866 vs 0.758</text>
  <rect x="470.0" y="676" width="113.3" height="12" rx="2" fill="var(--ok)"><title>Free air: NV-Reason-CT 0.8659, RADAR 0.7579 (45 positive / 929 negative studies)</title></rect>
  <text class="val" x="588.3" y="686" text-anchor="start">+0.108</text>
  <text class="sub" x="462" y="707" text-anchor="end">← RADAR better</text>
  <text class="sub" x="478" y="707" text-anchor="start">NV-Reason-CT better →</text>
</svg>
  <figcaption>AUROC difference per finding, NV-Reason-CT minus RADAR, on all labelled
  studies of the MERLIN test set. Under each name: how RADAR scores it (per organ or on the
  whole image) and the two AUROCs. Hover a bar for the number of positive and negative
  studies.</figcaption>
</figure>

The pattern is consistent. Every finding RADAR scores per organ goes to RADAR, and the
largest gaps are small or subtle abdominal targets: pancreatic atrophy (−0.20), hepatic
steatosis (−0.19), renal hypodensities (−0.17), renal cysts (−0.15) and gallstones (−0.14).
These are exactly the cases where cropping the organ out of a 1 × 1 × 5 mm volume should
beat reading a 384 mm cube at 2 mm, where a pancreas is a few dozen voxels wide.

The findings RADAR reads on the whole image are a different story. NV-Reason-CT wins 8 of
the 9, some by a lot: free air +0.11, prostatomegaly +0.09, osteopenia +0.07, ascites +0.06.
RADAR's whole-image mode is its weak spot (0.779 on average), and there a model that sees
all visual tokens with their 3D positions, rather than one pooled embedding, does better.
The one whole-image finding RADAR keeps is metastatic disease.

Three things keep this from being a verdict on the architectures:

- **RADAR has seen MERLIN.** The English checkpoint is "RADAR+ fine-tuned on MERLIN", trained
  on MERLIN's training split. NV-Reason-CT was trained on CT-RATE, an NIH collection and
  CancerVerse, and the result above is its general checkpoint. Some of RADAR's lead is
  in-domain adaptation.
- **It is not NV-Reason-CT's native task.** The model is built to write reports. Yes/no
  probabilities are a way to rank it, not how it is meant to be used.
- **The prompt is not the paper's.** About one point of AUROC, judging by the reproduction.

## Making 154,000 questions cheap

Thirty questions for each of 5,125 CTs is 153,750 forward passes, each over a prompt of
about 13,900 tokens, almost all of them the image.

All questions about one crop share the same prefix: `<|im_start|>user\n<|vision_start|>`
plus the 13,824 image tokens. Only the ~40 question tokens after it differ. So the scorer
prefills each image prefix once, copies the cache once per question, and runs the
questions of both crops together in one batch. Per CT, that is about 29,000 tokens through
the model instead of 416,000, roughly 14 times fewer, and the full run took 37.7 minutes on
eight H200s (3.4 s per CT per GPU).

There is a trap here. The language model is Qwen3.5, a hybrid in which three of every four
layers are Gated-DeltaNet linear attention with a recurrent state. In transformers 5.6.2,
those layers ignore a cached recurrent state whenever they are given more than one new token
(`initial_state=None` on the chunked path). Feed the question tokens in one call after a
cached prefix and the answers come out plausible but silently wrong. Feeding them one
token at a time goes through the same code path that `generate()` uses, and that is what
the scorer does. Before trusting it, I checked it against a plain full forward pass: median
difference in P(Yes) of 5 × 10⁻⁵, within bf16 noise.

Two smaller details:

- **bf16 ties.** The logits come out in bf16, which at typical magnitudes moves in steps of
  0.125, so many P(Yes) values tie. I also recorded a tie-free score that projects the last
  hidden state onto the Yes and No rows of the output head in fp32. The AUROCs agree to
  0.0005, so the ties do not matter here, but it is worth checking.
- **Triton autotuning.** Re-scoring a few cases later reproduced the evaluation bit for bit
  for shards that had run on five of the eight GPUs, and differed by up to 0.015 for the
  other three. With eight processes autotuning at once, timing noise picked different
  kernel configurations for flash-linear-attention, and each process kept its choice.
  Harmless here, but it means the same model on the same GPU type is not bitwise
  reproducible across processes.

## What NV-Reason-CT does that RADAR cannot

RADAR gives you 30 scores and a segmentation. NV-Reason-CT gives you a radiology report.
On one of NVIDIA's example CTs, the "full chest CT reasoning analysis" prompt produced a
900-token walkthrough that goes through the scan the way a radiologist dictates. It covers
airways, lungs, mediastinum, heart, vessels, oesophagus, chest wall and bones in turn, and
ends with an impression and a machine-readable list:

```text
So overall, the most significant thoracic findings are fusiform aneurysmal dilatation of the
ascending aorta, coronary artery calcific atherosclerosis, bilateral mosaic lung attenuation
suggesting small airway disease versus less likely small vessel-related change, mild
paracardiac atelectatic change, elevation of the left hemidiaphragm, and a sliding hiatal
hernia. I do not see a lung mass, pleural effusion, pneumothorax, or thoracic adenopathy.

<answer> Coronary artery wall calcification, Hiatal hernia, Atelectasis, Mosaic attenuation
pattern, Thoracic vascular abnormality, Esophageal abnormality </answer>
```

You can then ask "where is the nodule, and how large is it?" and get an answer in the
context of that report. That is a different product from a classifier.

It also has a failure mode a classifier cannot have: it contradicts itself. On that same
scan, asked separately with thinking off whether a chest wall or breast mass is present, it
answers "Yes" (P = 1.00), and it says "No" to the hiatal hernia that its own report
describes. I checked that this is the model and not my scorer: plain generation gives the
same answers, and an H200 gives the same probabilities as an RTX 4090. One-question-at-a-time
answers and the reasoning-first report are two different modes, and they do not always agree.

## Serving it on a workstation GPU

Like RADAR, NV-Reason-CT now has a browser dashboard. You can open or upload a CT, see the
exact cube the model reads drawn over the axial, coronal and sagittal views, ask for a
report or a reasoning walkthrough, chat about the scan, and score the model's own 59 chest
and abdominal findings. It uses the same deployment as the RADAR dashboard: an RTX 4090
workstation as the main backend, which loads the model on the first request and unloads it
after 15 idle minutes, with the H200 node as overflow and fallback.

The 4B model fits comfortably:

| | RTX 4090 | H200 |
|---|---|---|
| Model load | 13–16 s | 21 s |
| Peak GPU memory while generating | 11.2 GiB | 11.2 GiB |
| Time to first token (13.8k-token prompt, warm) | 1.8 s | 0.6 s |
| Generation (HF `generate`, batch 1) | ~25–30 tokens/s | ~18 tokens/s |
| A 900-token reasoning walkthrough | ~40 s | ~50 s |
| Scoring 59 findings | 16–18 s | 4–6 s |

The H200 is not faster at generating single answers. One stream at batch 1 in Hugging Face
`generate` is bound by the CPU and kernel launches, not by the GPU.

Two Windows Subsystem for Linux surprises are worth writing down:

- **Spilling instead of failing.** Scoring all 59 findings at once copies the 13.8k-token cache
  59 times, about 26 GB. On a 24 GB card under WSL the driver does not fail; it quietly spills
  into system RAM and the request takes forever. RADAR hit the same thing. The fix was to
  score eight questions at a time.
- **No `libcuda.so`.** WSL exposes only `libcuda.so.1`, but Triton links the launcher it
  compiles for the linear-attention kernels with `-lcuda`, so the worker creates a
  `libcuda.so` link at startup and points `TRITON_LIBCUDA_PATH` at it.

## Takeaways

- On MERLIN's 30 findings, a contrastive model fine-tuned on MERLIN, with organ-level crops,
  still beats a general-purpose generative CT model by about five AUROC points. The gap is all
  in organ-specific findings; on whole-image findings the generative model is ahead.
- NVIDIA's Merlin numbers reproduce to about a point with a prompt that was not tuned on the
  test set, and the balanced cohort size matches exactly.
- If you want a report, a second reader to argue with, or answers to free-form questions,
  only one of these two models can do it. Read what it writes critically: its single
  yes/no answers and its reports can disagree.
- Hybrid linear-attention models make the usual inference shortcuts riskier. Prefix caching
  with a multi-token suffix is silently wrong in transformers 5.6.2 for Qwen3.5. Check any
  shortcut against a plain forward pass before you trust it.
