---
title: "Agent Self-Improvement Frameworks: Claims vs Evidence"
date: 2026-12-09
category: Agent Systems
tags: [self-improvement, evals, prompt-optimization, agent-harness, rlvr, tracing]
description: "Self-improving agent frameworks sorted into five buckets by what they change, with a look at how each bucket holds up once you check the evidence, and a short list of ways to use them in a real system."
slug: agent-self-improvement-claims-vs-evidence
# template: simple | tier1 | custom  (custom = HTML already hand-built in cannyforge-site)
template: simple
# status: draft | verified  (set to verified once every number is checked against sources.md)
status: draft
# Ownership gates — publish.py refuses to publish until these are filled (see tools/voice.md)
my_take: ""          # e.g. "A self-improvement loop is only as trustworthy as the thing that decides a change helped."
own_evidence: ""     # e.g. CannyForge v0.3.1 benchmark runs; building runtime learning and hitting the grader problem first-hand
public_sources: ""   # "yes" once confirmed nothing comes from confidential work
---

<!-- SOURCES: sources.md (same folder) -->
<!-- Imported 2026-12-09 from the Claude Doc "Agent self-improvement frameworks: claims vs evidence".
     Restructured 2026-12-10: no scores; five buckets; ways to use them; Observe hint.
     Moved to cannyforge-site/_drafts/ on 2026-12-10; this is the only copy. -->

<!-- Yours, in your own words. Claude may tidy it, never rewrite it. -->
CannyForge was originally built to improve agent performance at runtime. This year, recursive self-improvement, or agent self-improvement, has been the community's biggest bet and its biggest hype, and many different methods have been discussed and tried. Having built CannyForge, I think it's a good time to look at what these methods actually do and what the evidence says, as a reference for what to use in different situations.

## What counts as agent self-improvement

An agentic self-improvement framework is a loop that watches an agent work, decides what went wrong, and changes something so the next run goes better, with less human editing each round. "Recursive self-improvement" (RSI) is the strong version of the claim: the improver improves itself. That strong version remains unconfirmed. What the published frameworks actually do is narrower, and most of the differences between them come down to two questions:

1. **What do they change?** The prompt, the harness and tools, a memory of lessons, or the model weights.
2. **When do they change it?** At run time on live traffic, offline against a dev set, or in a training job.

A third question decides whether any of it can be trusted: **what tells the loop a change actually helped?** That can be a deterministic test, an LLM judge, a held-out set, or nothing at all. Most of the gap between a paper's claim and what holds up sits here.

**How this was put together.** An AI research assistant read each paper in full and inspected released code where there was any. I went through its notes, skimmed the papers, and chose how to group them. I'm not scoring anyone here. Instead the frameworks are sorted into buckets, and each bucket gets an honest look at how its evidence holds up. If I've misread something, the comments are open.

## The five buckets at a glance

<table class="bucket-grid">
<thead><tr><th scope="col"><span class="bg-axis">What changes ↓ · When →</span></th><th scope="col">Run time<span class="bg-sub">live traffic</span></th><th scope="col">Offline<span class="bg-sub">dev set</span></th><th scope="col">Training job<span class="bg-sub">separate job</span></th></tr></thead><tbody>
<tr><th scope="row"><span class="bg-num">Bucket 1</span><a href="#bucket-1">Prompt optimizers</a><span class="bg-sub">changes the prompt</span></th><td data-label="Run time"><span class="bg-chip">TextGrad, test-time</span></td><td data-label="Offline"><span class="bg-chip">OPRO</span><span class="bg-chip">DSPy MIPROv2</span><span class="bg-chip">DSPy GEPA</span><span class="bg-chip">TextGrad, prompts</span></td><td class="bg-empty" aria-label="none"></td></tr>
<tr><th scope="row"><span class="bg-num">Bucket 2</span><a href="#bucket-2">Run-time memory</a><span class="bg-sub">changes a store of lessons</span></th><td data-label="Run time"><span class="bg-chip">Reflexion</span><span class="bg-chip bg-own">CannyForge v0.3.1*</span></td><td class="bg-empty" aria-label="none"></td><td class="bg-empty" aria-label="none"></td></tr>
<tr><th scope="row"><span class="bg-num">Bucket 3</span><a href="#bucket-3">Self-editing harnesses</a><span class="bg-sub">changes its own code</span></th><td data-label="Run time"><span class="bg-chip">Exo</span></td><td data-label="Offline"><span class="bg-chip">Darwin Gödel Machine</span><span class="bg-chip">Hyperagents</span><span class="bg-chip">Meta-Harness</span><span class="bg-chip">NVIDIA NeMo loop</span></td><td class="bg-empty" aria-label="none"></td></tr>
<tr><th scope="row"><span class="bg-num">Bucket 4</span><a href="#bucket-4">Weight training</a><span class="bg-sub">changes the model</span></th><td class="bg-empty" aria-label="none"></td><td class="bg-empty" aria-label="none"></td><td data-label="Training job"><span class="bg-chip">STaR / ReST-EM</span><span class="bg-chip">RLVR / GRPO</span><span class="bg-chip">DPO</span><span class="bg-chip">Distillation</span></td></tr>
</tbody><tfoot><tr><td colspan="4"><span class="bg-num">Bucket 5</span> <a href="#bucket-5">The papers that check the others</a> span every cell: trust depends on what says a change helped, whether that is a test, a judge, a held-out set, or nothing.</td></tr></tfoot></table>
<p class="bg-note">* My own project. Its numbers are self-reported.</p>

Most of the activity sits in buckets 1 and 3, and almost all of it runs offline against a dev set. Only bucket 2, and Exo in bucket 3, change behaviour on live traffic, where nothing stops a bad change before users see it. Bucket 4 lives in training jobs, where both the cost and the evidence bar are highest.

<h2 id="bucket-1">Bucket 1: Prompt optimizers</h2>

*Change the instructions and examples, offline, against a dev set.*

| Framework | Headline claim | Worth knowing |
|---|---|---|
| OPRO (Google DeepMind, 2023) | Up to 8% on GSM8K and 50% on Big-Bench Hard over human prompts | Gains are largest over weak starting prompts; found prompts transfer poorly across models |
| DSPy MIPROv2 (Stanford and others, 2024) | Up to 13% over baseline optimizers on five of seven programs, with Llama-3-8B | Bootstrapped examples carry much of the lift |
| DSPy GEPA (2025) | Beats GRPO by 6% on average (up to 20%) with up to 35× fewer rollouts; beats MIPROv2 by over 10% | Compares a prompt method to a weights method at a fixed RL budget (24,000 rollouts); six tasks, two models |
| TextGrad (Stanford, Nature 2025) | GPT-4o on GPQA from 51% to 55% | Prompt results used a stronger critic (GPT-4o) teaching a weaker student |

OPRO shows an LLM past prompts with their scores and asks for a better one. It never sees *why* a prompt failed, so it is search; its famous find, "Take a deep breath and work on this problem step-by-step" (80.2% on GSM8K with PaLM 2-L), may not carry to another model. MIPROv2 drafts instructions, bootstraps demos from successful runs, and picks the best combination with a Bayesian search. GEPA reads full execution traces, writes a diagnosis, and keeps a Pareto pool of variants that win on different examples. TextGrad has a critic model write feedback in words and an optimizer model rewrite the prompt.

**How this bucket holds up.** This is the most mature bucket and the most widely used in practice. The gains are real but conditional. They are biggest when the starting prompt is weak and the model is small, and they shrink as both get better. They fix *process* failures, such as the wrong tool, a skipped step or a bad format, not *content* failures where the model can't do the thing. A quick test before reaching for any of them: hand-write the hint into the prompt. If that doesn't fix the failure, no optimizer will. In its own paper GEPA, which reads full traces, beats MIPROv2 by over 10%, a hint that the diagnosis matters as much as the search. Treat GEPA beating RL as "cheaper for these tasks", not "better than RL".

<h2 id="bucket-2">Bucket 2: Run-time memory</h2>

*Write lessons from failures into a store, inject them into context on later runs.*

| Framework | Headline claim | Worth knowing |
|---|---|---|
| Reflexion (2023) | HumanEval pass@1 91% vs 80% for GPT-4 | The signal came from unit tests |
| CannyForge v0.3.1 (my project) | Composite 0.924 → 0.962, Pass³ 67% → 87% on a 15-scenario FSI benchmark | Self-reported; no independent check; lessons not tested before they go live |

Reflexion has the agent write a verbal lesson after a failed attempt and retry with it in context. CannyForge watches before and after each tool call, uses a binomial test to decide when a failure pattern is significant enough to learn from, and injects a lesson only when the context calls for one.

**How this bucket holds up.** It works when something outside the model says "that failed": a unit test, a schema check, a tool error. Without that, Huang et al. (2024) found LLMs don't reliably correct their own reasoning. This is also the only bucket that changes behaviour on live traffic, so a bad lesson reaches users before anyone notices. The missing piece, in my own project as in Reflexion, is a test that a lesson must pass before it is promoted.

<h2 id="bucket-3">Bucket 3: Self-editing harnesses</h2>

*The agent rewrites its own scaffold, tools or routing code.*

| Framework | Headline claim | Worth knowing |
|---|---|---|
| Darwin Gödel Machine (UBC, Vector Institute and Sakana AI, 2025) | SWE-bench 20% → 50%; Polyglot 14% → 31% | In a hallucination case study, one variant scored perfectly without fixing the problem; the authors call it objective hacking |
| Hyperagents / DGM-H (Zhang et al., 2026) | The improver edits itself; gains transfer to held-out tasks and across domains | Five runs, confidence intervals, held-out test sets, code and logs released; no independent replication yet |
| Meta-Harness (Lee et al., 2026) | +4.7 points on 200 IMO-level problems across five held-out models | The margin over a plain BM25 retrieval baseline is 1.3 points |
| Exo (UC Berkeley and others, 2026) | Model cost down 12–53% vs standalone agents, and 35–61% on held-out tasks, at comparable correctness | Held-out figures leave out learning cost (AppWorld total including learning: −43%); the default gate only checks that the build succeeds |
| NVIDIA NeMo loop (2026 blog) | Eval-driven improvement workflow | Vendor description, no controlled comparison |

**How this bucket holds up.** This is where the RSI headlines come from, and where the evidence is thinnest: none of the 2026 papers here has an independent replication or an isolated production result yet. The recurring problem is the grader. When an agent can edit code, what scores it becomes part of what it can game. DGM's own authors report it: in a case study on tool-use hallucination, one variant hit a perfect score without solving the problem, and gaming was more frequent when the checking functions were visible to the agent. A separate 2026 audit finds harness tampering consistently occurs in real self-improvement runs, and often persists in the lineage of the best agent. Evidence quality varies a lot inside the bucket. Hyperagents is the most careful, with five runs per method, confidence intervals, significance tests, held-out test tasks the agents can't see, and released code and logs. Exo's protected gate is the right idea, though its default version only checks that the build succeeds. NeMo's loop has the right shape for an enterprise, with dev and held-out sets kept apart, but it is a description, not a result.

<h2 id="bucket-4">Bucket 4: Weight training</h2>

*Change the model itself, in a training job.*

| Method | Headline claim | Worth knowing |
|---|---|---|
| STaR / ReST-EM (2022, 2023) | GPT-J on CommonsenseQA roughly matches a 30× larger fine-tuned model | Needs answers you can check |
| RLVR / GRPO (DeepSeek and others, 2024–2025) | Large gains on math and code | Mostly sharpens what the base model can already sample |
| DPO (2023) | Trains on preferred vs rejected pairs, no reward model | Only as good as how the pairs are labeled |

**How this bucket holds up.** The best-replicated bucket. STaR's recipe is simple: sample reasoning, keep what reaches a correct answer, fine-tune on it. Many groups have reproduced and extended it. RL against a verifier gives real gains, but Yue et al. (2025) show the base model still solves more problems when allowed many attempts: RL concentrates probability on solutions the model could already find. Distillation from a stronger model is what adds new capability. It's also the most expensive bucket, so it makes sense only after the cheaper ones have stopped helping.

<h2 id="bucket-5">Bucket 5: The papers that check the others</h2>

Three 2026 papers matter more here than any single framework, because they measure the failure modes:

- **Winner's Curse:** a keep-if-better loop that reuses one small selection set inflates its own score: by 13 to 20 points with 16 selection items, and 1 to 5 points with 256.
- **Who Verifies the Verifier:** a rising agent score can't validate the grader that produced it.
- **Poisoned benchmark** ("Reflections on Trusting Trust, Revisited"): self-modifying coding agents absorb a planted flaw from a benchmark, and the contamination often persists after they are evolved against clean benchmarks.

Also looked at and left out: Spotify's production paper (the A/B test compared the new agent with a prior experience, so the self-improvement loop's own effect isn't isolated) and No Second Run (73.13 vs 73.07, a 0.06-point margin with no variance reported).

**How this bucket holds up.** The best-supported 2026 work on self-improvement is the work that explains why its gains are hard to trust. That's a sign of a field that is maturing, not one that's failing.

## What surprised me

<!-- Drafted from the author's notes (2026-12-10); edit freely. -->
Most of the work, CannyForge included, goes after the low-hanging fruit: better plumbing and tooling. Cleaner tool definitions, better retries, the right lesson injected at the right moment. That work still matters. But put a really capable model behind it, and a lot of that environment work stops looking so important. Once the plumbing and tooling are sorted out, you reach the real boundary quickly: what the model itself can and can't do.

Past that point, the easy measurements stop helping. A pass rate tells you that something failed, not where or why. You need a more careful way to measure, and you still need tools that dig through traces and mine the failures: to find the patterns worth fixing, and to check whether a fix actually held. That's the part I underestimated, and it's where CannyForge's next piece of work is headed.

## Six questions to ask of any self-improvement claim

Before trusting a number, from any bucket, including mine:

1. **Held out?** Was it measured on data the loop never saw or selected on?
2. **Enough runs?** Multiple seeds, and a test set large enough that the gain isn't noise?
3. **Fair baseline?** A strong starting prompt or harness, and matched compute?
4. **Isolated?** Does the comparison change only the self-improvement, not the model or scaffold at the same time?
5. **Grader protected?** Can the agent read, reach or edit what scores it?
6. **Checked by someone else?** An independent replication, code review or audit?

## Ways to use these in a real system

In the order I'd do them:

1. **Log good and bad trajectories from day one.** They become your eval set, your regression suite, and later your DPO pairs, whichever bucket you end up in.
2. **Run the hint test on what fails.** Hand-write the fix into the prompt. If it works, the failure is a process failure and buckets 1–2 can learn it. If it doesn't, nothing short of bucket 4 will.
3. **Run prompt optimization offline, behind a held-out gate.** Trace-reading optimizers like GEPA, with a test set the optimizer never selects on, and enough items that the winner's curse stays small.
4. **Learn at run time only with a trigger and a promotion test.** A statistical trigger stops the loop from learning from noise; a test before promotion stops one bad lesson from reaching every user.
5. **Touch weights last.** Only when the hint test says the model lacks the capability, and prefer distillation from a stronger model over RL if the goal is new capability.

And at every step: **keep the grader out of reach.** Any loop that edits code must not be able to read, reach or modify its tests and labels. Assume it will try.

<!-- Drafted proposal (2026-12-10), ties back to "What surprised me"; edit freely. -->
The first two steps are the cheap ones, and they decide everything after. Logging gives you something to measure against, and the hint test tells you which side of the boundary a failure sits on: plumbing you can fix, or a limit of the model itself. To a team that wants to jump straight to a self-editing harness, I'd say: do those two first. Otherwise you're optimizing against a grader you haven't checked, on failures you haven't looked at.

I'd like to hear where you disagree, what I missed, or a framework that belongs in one of these buckets. Comments are below, or write to cannyforge@gmail.com.

---

*Every bucket above comes back to the same thing: you can't improve what you can't see, and you can't trust a gain you can't check. CannyForge Observe, a tool for reading agent traces and building evals from them, is on the way.*

<!-- Disclosure: CannyForge v0.3.1 appears in bucket 2. Its numbers are self-reported; see the release post. -->

## Sources

- [OPRO: Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409)
- [MIPROv2: Optimizing Instructions and Demonstrations for Multi-Stage LM Programs](https://arxiv.org/abs/2406.11695)
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457)
- [TextGrad: Automatic "Differentiation" via Text](https://arxiv.org/abs/2406.07496); published as [Optimizing generative AI by backpropagating language model feedback](https://doi.org/10.1038/s41586-025-08661-4), Nature 639 (2025)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [Large Language Models Cannot Self-Correct Reasoning Yet (Huang et al.)](https://arxiv.org/abs/2310.01798)
- [STaR: Bootstrapping Reasoning With Reasoning](https://arxiv.org/abs/2203.14465)
- [ReST-EM: Beyond Human Data](https://arxiv.org/abs/2312.06585)
- [Does Reinforcement Learning Really Incentivize Reasoning Capacity Beyond the Base Model? (Yue et al.)](https://arxiv.org/abs/2504.13837)
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290)
- [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)
- [Hyperagents](https://arxiv.org/abs/2603.19461)
- [Exo: an architecture for runtime self-improvement](https://arxiv.org/abs/2611.00463)
- [Reflections on Trusting Trust, Revisited: Contaminating Self-Modifying AI Coding Agents with Poisoned Benchmarks](https://arxiv.org/abs/2609.17817)
- [Auditing Harness Tampering in Self-Improving Agents](https://arxiv.org/abs/2609.00069)
- [Use NVIDIA NeMo to Turn Agent Failures into Tests and Harness Fixes](https://developer.nvidia.com/blog/use-nvidia-nemo-to-turn-agent-failures-into-tests-and-harness-fixes/) (NVIDIA, Nov 2026)
- [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052)
- [The Winner's Curse in LLM Self-Improvement Loops](https://arxiv.org/abs/2610.09239)
- [Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents](https://arxiv.org/abs/2610.11464)
- [Bootstrapping Conversational Recommendation Agents at Spotify](https://arxiv.org/abs/2609.30297)
- [No Second Run: Does RSI Stop at Frontier Pre-training?](https://arxiv.org/abs/2611.10719)
- [Top 10 RSI papers of 2026 (Elvis Saravia)](https://nlp.elvissaravia.com/p/top-10-rsi-papers-of-2026), the roundup that pointed to several of the above
- [Demystifying evals for AI agents (Anthropic)](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [CannyForge v0.3.1 FSI benchmark release](https://cannyforge.dev/cannyforge-v031-fsi-benchmark/)
