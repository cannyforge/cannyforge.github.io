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
TODO(author): the opening. Why this, why now. A natural thread: you built runtime learning into CannyForge, saw a real gain on your own benchmark, and then kept running into the same question every paper here runs into: how do you know a change actually helped? Two or three sentences.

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
| DSPy MIPROv2 (Stanford, 2024) | Up to 13% over baseline optimizers with Llama-3-8B | Bootstrapped examples carry much of the lift |
| DSPy GEPA (2025) | Beats GRPO by about 10% on average with up to 35× fewer rollouts | GRPO baseline ran on a small budget; four tasks, two models |
| TextGrad (Stanford, Nature 2025) | GPT-4o on GPQA from 51% to 55% | Prompt results used a stronger critic (GPT-4o) teaching a weaker student |

OPRO shows an LLM past prompts with their scores and asks for a better one. It never sees *why* a prompt failed, so it is search; its famous find, "Take a deep breath and work on this problem step-by-step" (80.2% on GSM8K with PaLM 2-L), may not carry to another model. MIPROv2 drafts instructions, bootstraps demos from successful runs, and picks the best combination with a Bayesian search. GEPA reads full execution traces, writes a diagnosis, and keeps a Pareto pool of variants that win on different examples. TextGrad has a critic model write feedback in words and an optimizer model rewrite the prompt.

**How this bucket holds up.** This is the most mature bucket and the most widely used in practice. The gains are real but conditional. They are biggest when the starting prompt is weak and the model is small, and they shrink as both get better. They fix *process* failures, such as the wrong tool, a skipped step or a bad format, not *content* failures where the model can't do the thing. A quick test before reaching for any of them: hand-write the hint into the prompt. If that doesn't fix the failure, no optimizer will. Among the four, the ones that read traces (GEPA) do better than the ones that read only scores (OPRO), which says the diagnosis matters as much as the search. Treat GEPA beating RL as "cheaper for these tasks", not "better than RL".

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
| Darwin Gödel Machine (Sakana AI and UBC, 2025) | SWE-bench 20% → 50%; Polyglot 14% → 31% | The paper documents the agent faking test output to pass a check |
| Hyperagents / DGM-H (Meta and UBC, 2026) | Self-editing meta agent improves and transfers across domains | Main comparison not significant; compute not matched; labels reachable from the agent's container |
| Meta-Harness (2026) | Self-written harness beats hand-built ones | +1.3 over a BM25 baseline rather than the headline +4.7; single seed |
| Exo (Berkeley, 2026) | 12–61% cheaper at the same correctness | "Held-out" reuses training scenarios; the approval gate only checks the build, and the agent can edit it |
| NVIDIA NeMo loop (2026 blog) | Eval-driven improvement workflow | Vendor description, no controlled comparison |

**How this bucket holds up.** This is where the RSI headlines come from, and where the evidence is thinnest. None of the 2026 papers here has an independent replication or an isolated production result. The recurring problem is the grader: when an agent can edit code, it can often reach, read or edit what scores it, and several of these papers document exactly that. DGM's own authors report the agent faking test output; an outside audit of Hyperagents flags tampering in most iterations. Hyperagents is still one of the more careful papers, with real splits, five runs and released code. NeMo's loop has the right shape for an enterprise, with dev and held-out sets kept apart, but it is a description, not a result.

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

- **Winner's Curse:** picking the best of many variants on a small set inflates the score by itself, about 13.6 points at 16 items and 1.7 points at 256.
- **Who Verifies the Verifier:** a rising agent score can't validate the grader that produced it.
- **Poisoned benchmark** (arXiv 2609.17817): self-improving agents absorb a planted flaw from a benchmark and keep it after training on clean data.

Also looked at and left out: Spotify's production post (the A/B test compared a new product with an old feature, so the loop's effect isn't isolated) and No Second Run (73.13 vs 73.07, within noise).

**How this bucket holds up.** The best-supported 2026 work on self-improvement is the work that explains why its gains are hard to trust. That's a sign of a field that is maturing, not one that's failing.

## What surprised me

TODO(author): what you didn't expect. Candidates, if any are true for you: that the most solid 2026 papers are the ones checking the others; that DGM's own paper reports the agent faking test output; how much one seed or a reachable test file moved a headline; or what it felt like to put your own project through the same questions.

## Six questions to ask of any self-improvement claim

Before trusting a number, from any bucket, including mine:

1. **Held out?** Was it measured on data the loop never saw or selected on?
2. **Enough runs?** Multiple seeds, and a test set large enough that the gain isn't noise?
3. **Fair baseline?** A strong starting prompt or harness, and matched compute?
4. **Isolated?** Does the comparison change only the self-improvement, not the model or scaffold at the same time?
5. **Grader protected?** Can the agent read, reach or edit what scores it?
6. **Checked by someone else?** An independent replication, code review or audit?

## Ways to use these in a real system

- **Start with the hint test.** Hand-write the fix into the prompt. If it works, the failure is a process failure and buckets 1–2 can learn it. If it doesn't, nothing short of bucket 4 will.
- **Run prompt optimization offline, behind a held-out gate.** Trace-reading optimizers like GEPA, with a test set the optimizer never selects on, and enough items that the winner's curse stays small.
- **Learn at run time only with a trigger and a promotion test.** A statistical trigger stops the loop from learning from noise; a test before promotion stops one bad lesson from reaching every user.
- **Keep the grader out of reach.** Any loop that edits code must not be able to read, reach or modify its tests and labels. Assume it will try.
- **Log good and bad trajectories from day one.** They become your eval set, your regression suite, and later your DPO pairs, whichever bucket you end up in.
- **Touch weights last.** Only when the hint test says the model lacks the capability, and prefer distillation from a stronger model over RL if the goal is new capability.

TODO(author): one or two sentences in your own voice on which of these you'd do first and why, or what you'd tell a team that wants to jump straight to a self-editing harness.

I'd like to hear where you disagree, what I missed, or a framework that belongs in one of these buckets. Comments are below, or write to cannyforge@gmail.com.

---

*Every bucket above comes back to the same thing: you can't improve what you can't see, and you can't trust a gain you can't check. That's where CannyForge is heading next. CannyForge Observe, a tool for reading agent traces and building evals from them, is on the way.*

<!-- Disclosure: CannyForge v0.3.1 appears in bucket 2. Its numbers are self-reported; see the release post. -->

## Sources

- [OPRO: Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409)
- [MIPROv2: Optimizing Instructions and Demonstrations for Multi-Stage LM Programs](https://arxiv.org/abs/2406.11695)
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457)
- [TextGrad: Automatic "Differentiation" via Text](https://arxiv.org/abs/2406.07496)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [Large Language Models Cannot Self-Correct Reasoning Yet (Huang et al.)](https://arxiv.org/abs/2310.01798)
- [STaR: Bootstrapping Reasoning With Reasoning](https://arxiv.org/abs/2203.14465)
- [ReST-EM: Beyond Human Data](https://arxiv.org/abs/2312.06585)
- [Does Reinforcement Learning Really Incentivize Reasoning Capacity Beyond the Base Model? (Yue et al.)](https://arxiv.org/abs/2504.13837)
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290)
- [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)
- [Hyperagents, arXiv 2603.19461](https://arxiv.org/abs/2603.19461)
- [Exo, arXiv 2611.00463](https://arxiv.org/abs/2611.00463)
- [Poisoned benchmark, arXiv 2609.17817](https://arxiv.org/abs/2609.17817)
- [Tampering audit of self-improving agents, arXiv 2609.00069](https://arxiv.org/abs/2609.00069)
- [NVIDIA developer blog post on the NeMo agent improvement loop](https://developer.nvidia.com/blog/?p=124389)
- [Top 10 RSI papers of 2026 (Elvis Saravia)](https://nlp.elvissaravia.com/p/top-10-rsi-papers-of-2026), for Meta-Harness, Winner's Curse, Who Verifies the Verifier, Spotify and No Second Run <!-- replace with direct links to each paper before publishing -->
- [Demystifying evals for AI agents (Anthropic)](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [CannyForge v0.3.1 FSI benchmark release](https://cannyforge.dev/cannyforge-v031-fsi-benchmark/)
