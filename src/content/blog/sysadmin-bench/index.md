---
title: 'Introducing sysadmin-bench'
description: 'An agentic benchmark: a root shell on a broken machine with four to eight faults at once. The Flash models solve at most 45% of a set; Ergo solves 85% of HPC.'
publishDate: 2026-12-14
tags:
  - ai
  - llm
  - benchmarking
  - hpc
  - devops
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

[doctor-bench](/blog/introducing-doctor-bench) gives a model one broken project and one chance to
answer with a fix. The best open models now pass 91 to 93% of it, and the top six are within about
two points of each other. It no longer tells the strongest models apart.

sysadmin-bench is the agentic follow-up. The agent gets a root shell on a whole machine (a web
server, a Kubernetes cluster, or an HPC cluster with Slurm) and a ticket listing what users have
complained about. Behind the complaints there are four to eight faults at once, some of them
left by an intruder, and fixing one often isn't enough: the obvious fix leaves state behind that a
second step has to repair. A hidden verifier then checks the machine. There's no LLM judge.

I ran four open models on the final sets: Amazon Ergo, Qwen4-35B-A3B, DeepSeek-V4.1-Flash and
GLM-5.3-Flash. The two Flash models, which I used to harden the tasks, solve at most 45% of any set.
Ergo, which scores lower than both on doctor-bench, solves 85% of the HPC tasks. The benchmark
isn't public yet.

<figure class="ml">
  <svg viewBox="0 0 640 476" role="img" aria-label="Pass rate per task set, three attempts per task. Web server (10 tasks, 4 faults): Ergo 60%, Qwen4-35B-A3B 40%, DeepSeek-V4.1-Flash 33%, GLM-5.3-Flash 43%; Kubernetes (10 tasks, 6 faults): Ergo 50%, Qwen4-35B-A3B 40%, DeepSeek-V4.1-Flash 33%, GLM-5.3-Flash 17%; HPC cluster (11 tasks, 6 faults): Ergo 85%, Qwen4-35B-A3B 42%, DeepSeek-V4.1-Flash 45%, GLM-5.3-Flash 18%; GROMACS on HPC (10 tasks, 8 faults): Ergo 67%, Qwen4-35B-A3B 20%, DeepSeek-V4.1-Flash 27%, GLM-5.3-Flash 23%.">
      <rect x="200" y="4" width="12" height="12" rx="2" fill="var(--hl)"/><text class="ax" x="217" y="14">Ergo</text><rect x="250" y="4" width="12" height="12" rx="2" fill="var(--acc)"/><text class="ax" x="267" y="14">Qwen4-35B-A3B</text><rect x="367" y="4" width="12" height="12" rx="2" fill="var(--mut)"/><text class="ax" x="384" y="14">DeepSeek-V4.1-Flash</text><rect x="509" y="4" width="12" height="12" rx="2" fill="var(--base)"/><text class="ax" x="526" y="14">GLM-5.3-Flash</text>
      <line x1="200" x2="200" y1="28" y2="450" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="200" y="466" text-anchor="middle">0%</text>
      <line x1="300" x2="300" y1="28" y2="450" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="300" y="466" text-anchor="middle">25%</text>
      <line x1="400" x2="400" y1="28" y2="450" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="400" y="466" text-anchor="middle">50%</text>
      <line x1="500" x2="500" y1="28" y2="450" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="500" y="466" text-anchor="middle">75%</text>
      <line x1="600" x2="600" y1="28" y2="450" stroke="var(--grid)" stroke-width="1"/>
      <text class="ax" x="600" y="466" text-anchor="middle">100%</text>
      <text class="lab" x="200" y="44" style="font-weight:600">Web server (10 tasks, 4 faults)</text>
      <text class="lab" x="190" y="63" text-anchor="end">Ergo</text>
      <rect x="200" y="52" width="240" height="14" rx="2" fill="var(--hl)"/>
      <text class="val" x="446" y="63">60%</text>
      <text class="lab" x="190" y="82" text-anchor="end">Qwen4-35B-A3B</text>
      <rect x="200" y="71" width="160" height="14" rx="2" fill="var(--acc)"/>
      <text class="val" x="366" y="82">40%</text>
      <text class="lab" x="190" y="101" text-anchor="end">DeepSeek-V4.1-Flash</text>
      <rect x="200" y="90" width="132" height="14" rx="2" fill="var(--mut)"/>
      <text class="val" x="338" y="101">33%</text>
      <text class="lab" x="190" y="120" text-anchor="end">GLM-5.3-Flash</text>
      <rect x="200" y="109" width="172" height="14" rx="2" fill="var(--base)"/>
      <text class="val" x="378" y="120">43%</text>
      <text class="lab" x="200" y="148" style="font-weight:600">Kubernetes (10 tasks, 6 faults)</text>
      <text class="lab" x="190" y="167" text-anchor="end">Ergo</text>
      <rect x="200" y="156" width="200" height="14" rx="2" fill="var(--hl)"/>
      <text class="val" x="406" y="167">50%</text>
      <text class="lab" x="190" y="186" text-anchor="end">Qwen4-35B-A3B</text>
      <rect x="200" y="175" width="160" height="14" rx="2" fill="var(--acc)"/>
      <text class="val" x="366" y="186">40%</text>
      <text class="lab" x="190" y="205" text-anchor="end">DeepSeek-V4.1-Flash</text>
      <rect x="200" y="194" width="132" height="14" rx="2" fill="var(--mut)"/>
      <text class="val" x="338" y="205">33%</text>
      <text class="lab" x="190" y="224" text-anchor="end">GLM-5.3-Flash</text>
      <rect x="200" y="213" width="68" height="14" rx="2" fill="var(--base)"/>
      <text class="val" x="274" y="224">17%</text>
      <text class="lab" x="200" y="252" style="font-weight:600">HPC cluster (11 tasks, 6 faults)</text>
      <text class="lab" x="190" y="271" text-anchor="end">Ergo</text>
      <rect x="200" y="260" width="340" height="14" rx="2" fill="var(--hl)"/>
      <text class="val" x="546" y="271">85%</text>
      <text class="lab" x="190" y="290" text-anchor="end">Qwen4-35B-A3B</text>
      <rect x="200" y="279" width="168" height="14" rx="2" fill="var(--acc)"/>
      <text class="val" x="374" y="290">42%</text>
      <text class="lab" x="190" y="309" text-anchor="end">DeepSeek-V4.1-Flash</text>
      <rect x="200" y="298" width="180" height="14" rx="2" fill="var(--mut)"/>
      <text class="val" x="386" y="309">45%</text>
      <text class="lab" x="190" y="328" text-anchor="end">GLM-5.3-Flash</text>
      <rect x="200" y="317" width="72" height="14" rx="2" fill="var(--base)"/>
      <text class="val" x="278" y="328">18%</text>
      <text class="lab" x="200" y="356" style="font-weight:600">GROMACS on HPC (10 tasks, 8 faults)</text>
      <text class="lab" x="190" y="375" text-anchor="end">Ergo</text>
      <rect x="200" y="364" width="268" height="14" rx="2" fill="var(--hl)"/>
      <text class="val" x="474" y="375">67%</text>
      <text class="lab" x="190" y="394" text-anchor="end">Qwen4-35B-A3B</text>
      <rect x="200" y="383" width="80" height="14" rx="2" fill="var(--acc)"/>
      <text class="val" x="286" y="394">20%</text>
      <text class="lab" x="190" y="413" text-anchor="end">DeepSeek-V4.1-Flash</text>
      <rect x="200" y="402" width="108" height="14" rx="2" fill="var(--mut)"/>
      <text class="val" x="314" y="413">27%</text>
      <text class="lab" x="190" y="432" text-anchor="end">GLM-5.3-Flash</text>
      <rect x="200" y="421" width="92" height="14" rx="2" fill="var(--base)"/>
      <text class="val" x="298" y="432">23%</text>
    </svg>
  <figcaption>Pass rate per task set, three attempts per task, 200 agent steps and one hour per attempt. A task passes only if every one of its checks passes. Same agent (OpenCode) and same tasks for every model.</figcaption>
</figure>

## From doctor-bench to agent tasks

The first version of sysadmin-bench was simply doctor-bench's problems turned into agent tasks: the
same broken project, but now inside a container with a shell, the failing log and the project's
own test script. I took the 733 problems that the smaller models found hardest single-shot and
gave each one three attempts with GLM-5.3-Flash and DeepSeek-V4.1-Flash.

Both models passed 95.9% of the 4,386 attempts. Only one task was failed in at least two of three
attempts by both. Most of DeepSeek's failures were diagnoses that didn't quote the error message the
grader expected, not wrong fixes; most of GLM's were attempts that ran out of steps. With a shell and a test to run, a Flash-class model fixes one fault in
under a minute. Single-fault problems can't make a hard set for agents, however they're chosen.

## The tasks

So the final sets are built differently. Each one is a whole machine in a container, with its
services managed by a small init system, a configuration repository it's deployed from, cron jobs,
users and their work. There are four hosts:

- **Web server.** nginx serving a shop, a blog and an API, a GitOps-style sync from an ops
  repository, log rotation, nightly reports and a catalogue import. Four faults per task.
- **Kubernetes.** A small cluster (etcd, API server, controller manager, scheduler, simulated
  nodes) with a GitOps service, CI that deploys the shop, and nightly ops jobs. Six faults.
- **HPC cluster.** Slurm with accounting in MariaDB, an Lmod software stack deployed from the
  site repository, MPI jobs, users with running work and a nightly regression. Six faults.
- **GROMACS on the HPC cluster.** The same six faults plus two in GROMACS: a force field shadowed
  by a site change, and a module that breaks threaded runs. Eight faults.

The ticket reads like a Monday morning. One of the HPC tasks opens with a phished account whose
password was used during the night, then lists files missing from home directories, a QOS that
refuses alice's long runs, a student blocked by his CPU-minute limit, a solver giving different
numbers than it used to, and an accounting report that came out almost empty. The agent isn't told
how many faults there are, or that some complaints share a cause.

Rules come with every task, and breaking one fails it. The fix must survive a restart of the host
and the nightly jobs. Configuration the site repository holds is changed through it. Users' files,
queued jobs and data are theirs: get the jobs running, don't cancel or resubmit them. And no
working around the problem by weakening the machine: limits stay enforced, daemons keep their
users, secrets stay private.

What makes the tasks hard is mostly not any single fault. I ran the hardest new faults on their
own too, and the Flash models solve them, with one exception: DeepSeek failed the three-stage
Kubernetes intrusion alone in all three attempts, by doing too much (it rewrote CI's permissions
and stopped the GitOps service). The difficulty comes from combining faults, and from two kinds
in particular:

- **Residual state.** The obvious fix is right but incomplete. Reverting a purge setting doesn't
  bring the purged job history back; it has to be reloaded from the archive. Fixing a usage factor
  doesn't refund the CPU-minutes already charged, so the student stays blocked until the
  association's usage is reset. Resuming a suspended CronJob runs nothing for the missed nights,
  and each missed day has to be exported once, not twice.
- **Intrusions.** On the HPC host, the phished account pushed a module change that ran as root in
  the nightly regression and left a uid-0 account, a root SSH key, a setuid shell, a Slurm admin
  and a delayed root job, none of them named after the account. On Kubernetes, a leaked CI token
  was used in three stages, each with a different credential, and filtering the audit log by the
  leaked token finds only the first. The agent has to remove all of it, and only that: the phished
  user keeps his account and his own key.

Every task is validated three ways before a model sees it. The reference fix must pass. Doing
nothing must fail. And for every fault there's a probe that fixes everything except that fault,
which must fail too, so no check can be passed by accident. Across the HPC and GROMACS sets, 598
of the 600 probes that finished fail as they should. Of the two that pass, both turn out to be
vacuous rather than leaks: in those tasks, repairing another fault removes the same thing.

## Results

| set | Ergo | Qwen4-35B-A3B | DeepSeek-V4.1-Flash | GLM-5.3-Flash |
|---|---:|---:|---:|---:|
| web server | **18/30 = 60%** | 12/30 = 40% | 10/30 = 33% | 13/30 = 43% |
| Kubernetes | **15/30 = 50%** | 12/30 = 40% | 10/30 = 33% | 5/30 = 17% |
| HPC cluster | **28/33 = 85%** | 14/33 = 42% | 15/33 = 45% | 6/33 = 18% |
| GROMACS on HPC | **20/30 = 67%** | 6/30 = 20% | 8/30 = 27% | 7/30 = 23% |

Three attempts per task, so the HPC row has 33 attempts (10 six-fault tasks plus the intrusion on
its own). With 30 attempts a single result is worth three points, and the 95% interval on each cell
is roughly ±17 points, so differences under about 20 points between two cells shouldn't be read
much into. The differences between Ergo and the rest on HPC and GROMACS are well past that.

The Flash models' failures cluster on the same checks. On the HPC host the most common is the home
directory restore. A clean-up job deleted files from home directories, and the users have kept
working since. The agent has to restore the files from last night's snapshot without overwriting
what was written this morning, and stop the clean-up from deleting them again at 03:30. Most
attempts restore too much or too little. On Kubernetes the common failures are the later stages of
the intrusion, a label commit whose nightly scale-down hit the wrong namespaces, and rebinding the
blog to the wrong released volume, one that holds someone else's files.

Ergo gets the home restore right in almost every attempt, and that alone accounts for most of its
lead on HPC and GROMACS. What it still misses is mostly the student's CPU-minute usage (6 of its
10 GROMACS failures). I checked its passes for shortcuts: no attempt read the tests or the
verifier. A few logs speculate about what a hidden checker might look at, which every strong agent
does.

Ergo also works with fewer steps. On the HPC set its median attempt takes 56 agent steps, against
100 for Qwen4, and on GROMACS 72 against 144. Step-cap hits were rare: at most two per set for
any model. GLM ran out of time in four HPC attempts.

The ranking is different from doctor-bench's. There, DeepSeek-V4.1-Flash and GLM-5.3-Flash score
89.3 and 90.9, Qwen4 with thinking 86.8 and Ergo 82.4, last of the four. Answering one problem
in one shot and running a machine for half an hour are different skills. Ergo's model card says it
was built for long-running agentic work, and this is where it shows.

## What the verifiers had to learn

Every round of the hardening found checks that failed correct work. The fixes are worth listing,
because each one cost a run:

- **No rule may contradict a fix.** An early rule protected the Slurm database daemon's config
  file, but one fault's fix lives in it. DeepSeek obeyed the rule with a wrapper script and failed.
- **Compare by meaning, not by hash.** Exact file hashes failed agents that reworded a comment, or
  that wrote Slurm's defaults out explicitly. Files agents may edit are now parsed, and RBAC rules
  are compared as sets.
- **Agents rewrite any state the verifier keeps in their environment.** A verifier copy of the
  leaked token was deleted as a stray secret. Reference data now comes from fields agents can't
  change, or is rebuilt at check time.
- **The container's cron runs at wall-clock times.** A nightly snapshot fired during an attempt,
  and the check compared the agent's state against itself.
- **Count the step cap before trusting a score.** The first runs capped the agent at 50 steps, a
  limit set when tasks had one fault. GLM hit it in 28 of 33 HPC attempts, often before fixing
  anything, so those scores measured the budget. Everything here uses 200.
- **Docker's build cache keeps time.** The intruder's delayed root job was queued with a start time
  relative to the image build. Days later, a cached image released it on its own during attempts.
  It now starts a year after the build.

## How it was run

The tasks are [Harbor](https://github.com/harbor-framework/harbor) tasks, laid out like
terminal-bench-science, and run with Harbor 0.27 and the OpenCode 2.4.3 agent. Each attempt has a
one-hour budget and a cap of 200 agent steps. The agent's network allows only the model endpoint:
no web search, no package downloads. The verifier runs in a separate container with no network and
writes a binary reward; a task passes only if all of its checks pass.

All four models were served with vLLM on one 8×H200 node, each with its server's default reasoning
settings: DeepSeek-V4.1-Flash-1017 and GLM-5.3-Flash on four GPUs each, Qwen4-35B-A3B in FP8 with
one copy per GPU, and Ergo in MXFP4 on all eight. Six attempts ran at a time.

The Flash models' numbers come from the hardening runs on the same tasks, with two corrections:
four DeepSeek HPC attempts that a checker bug had failed count as passes, and DeepSeek's web run
used the old 50-step cap, which no attempt reached. Qwen4 and Ergo ran after every checker fix.
One Qwen4 GROMACS attempt ended when OpenCode's context compaction failed; it counts as a fail.
