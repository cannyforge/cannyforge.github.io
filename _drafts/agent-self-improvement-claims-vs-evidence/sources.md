# Sources: Agent Self-Improvement Frameworks: Claims vs Evidence

**Article:** draft.md (same folder)
**Checked:** 2026-12-10, against arXiv abstract/HTML pages, the DGM and Hyperagents PDFs, Crossref, and the NVIDIA post.

Pre-publish checklist:
- [x] Every number has a row in this file
- [x] Every claim links to a primary source
- [x] CannyForge row uses the published v0.3.1 numbers
- [x] Papers cited through the Saravia roundup now have direct links
- [x] The 2026 arXiv IDs open to the papers named

Status: **ok** = matches the primary source · **fixed** = was wrong in the draft, corrected (old claim shown) · **removed** = couldn't be supported, taken out

## Claims

| Claim in article | Source | Status |
|---|---|---|
| OPRO: up to 8% GSM8K, up to 50% BBH over human prompts | [2309.03409](https://arxiv.org/abs/2309.03409) abstract | ok |
| OPRO: "Take a deep breath…" 80.2% GSM8K, PaLM 2-L | 2309.03409 Table 1 (PaLM 2-L is the scorer) | ok |
| OPRO: Google DeepMind, 2023 | 2309.03409 header | ok |
| MIPROv2: up to 13% on five of seven programs, Llama-3-8B | [2406.11695](https://arxiv.org/abs/2406.11695) abstract | fixed (added "five of seven"; affiliation now "Stanford and others") |
| GEPA: beats GRPO by 6% avg, up to 20% | [2507.19457](https://arxiv.org/abs/2507.19457) abstract | fixed (was "about 10%") |
| GEPA: up to 35× fewer rollouts | 2507.19457 abstract | ok |
| GEPA: beats MIPROv2 by over 10% | 2507.19457 abstract | ok |
| GEPA: six tasks, two models (Qwen3 8B, GPT-4.1 Mini) | 2507.19457 §4 | fixed (was "four tasks") |
| GEPA: GRPO at fixed 24,000 rollouts | 2507.19457 Table 1 | fixed (was "small budget"; the paper doesn't call it small) |
| TextGrad: GPT-4o GPQA 51% → 55% | [2406.07496](https://arxiv.org/abs/2406.07496) abstract | ok |
| TextGrad: ~20% relative on LeetCode-Hard | 2406.07496 abstract | ok (paper's own figure) |
| TextGrad: Nature 2025 | Crossref [10.1038/s41586-025-08661-4](https://doi.org/10.1038/s41586-025-08661-4): Nature 639, 609–616, 19 Mar 2025 | ok |
| TextGrad: GPT-4o critic for GPT-3.5 student | 2406.07496 §3.3 | ok |
| Reflexion: HumanEval 91% vs GPT-4 80% | [2303.11366](https://arxiv.org/abs/2303.11366) abstract | ok |
| Huang et al.: gains relied on oracle labels; ICLR 2024 | [2310.01798](https://arxiv.org/abs/2310.01798) intro; arXiv comments | ok |
| STaR: GPT-J ≈ 30× larger fine-tuned model on CommonsenseQA (72.5% vs 73.0%) | [2203.14465](https://arxiv.org/abs/2203.14465) intro | ok |
| ReST-EM: "Beyond Human Data", 2023 | [2312.06585](https://arxiv.org/abs/2312.06585) | ok |
| Yue et al.: base wins at large pass@k; distillation adds new patterns | [2504.13837](https://arxiv.org/abs/2504.13837) abstract | ok |
| DPO: no separate reward model, 2023 | [2305.18290](https://arxiv.org/abs/2305.18290) | ok (fair reading of "simple classification loss") |
| DGM: SWE-bench 20.0% → 50.0%; Polyglot 14.2% → 30.7% | [2505.22954](https://arxiv.org/abs/2505.22954) abstract | ok |
| DGM: UBC, Vector Institute, Sakana AI | 2505.22954 header | fixed (added Vector Institute) |
| DGM: objective hacking in hallucination case study | 2505.22954 Appendix H (node 114 scored 2.0 without solving; hacking more frequent when checks not hidden) | fixed (was "agent faking test output", not what the paper says) |
| Hyperagents: 5 runs, CIs, Wilcoxon tests, held-out test tasks unavailable to agents, code + logs released | [2603.19461](https://arxiv.org/abs/2603.19461) §5, safety section | fixed |
| ~~Hyperagents: main comparison not significant; compute unmatched; labels reachable in container~~ | Not in the paper; paper states test tasks are unavailable to the agents | **removed** |
| ~~Hyperagents: "Meta and UBC"~~ | Affiliations not confirmed (code is under facebookresearch) | **removed**; now "Zhang et al." |
| Meta-Harness: +4.7 on 200 IMO-level problems, five held-out models | [2603.28052](https://arxiv.org/abs/2603.28052) abstract | ok |
| Meta-Harness: 1.3 points over BM25 | 2603.28052 §4.2 | ok |
| ~~Meta-Harness: single seed; no held-out set; proposer could reach test files~~ | Not stated in the paper; it says the proposer never sees test results | **removed** |
| Exo: cost −12–53% vs standalone; −35–61% held-out; comparable correctness | [2611.00463](https://arxiv.org/abs/2611.00463) abstract | fixed (was "12–61% cheaper", mixing two comparisons) |
| Exo: held-out figures exclude learning; AppWorld incl. learning −43% | 2611.00463 intro | fixed (was "learning cost excluded" generally) |
| Exo: default guardian checks build success | 2611.00463 §4.2 | ok |
| ~~Exo: agent can edit the gate; held-out reuses training scenarios; eval code not released~~ | Paper says the gate is outside the agent's editing authority; held-out construction not described; Exo released as open source | **removed** |
| Exo: UC Berkeley (+ a16z, Braintrust) | 2611.00463 header | fixed |
| NeMo loop: agents author evals, coding agent edits harness, dev + held-out sets | [NVIDIA blog, 4 Nov 2026](https://developer.nvidia.com/blog/use-nvidia-nemo-to-turn-agent-failures-into-tests-and-harness-fixes/) | ok |
| Winner's Curse: 13–20 pts at 16 items, 1–5 pts at 256, keep-if-better loops | [2610.09239](https://arxiv.org/abs/2610.09239) abstract | fixed (was single values 13.6 / 1.7 from a narrower setting) |
| Who Verifies the Verifier: task score can't certify an evolved verifier | [2610.11464](https://arxiv.org/abs/2610.11464) abstract | ok |
| Poisoned benchmark: contamination often persists after clean evolution | [2609.17817](https://arxiv.org/abs/2609.17817) abstract | fixed (was "keeps it") |
| Tampering audit: harness tampering consistently occurs, often persists in best agent's lineage | [2609.00069](https://arxiv.org/abs/2609.00069) abstract | fixed (was "flags tampering in most iterations of Hyperagents", not stated) |
| Spotify: A/B vs a prior experience; loop not isolated | [2609.30297](https://arxiv.org/abs/2609.30297) abstract | ok (our inference, worded as such) |
| No Second Run: 73.13 vs 73.07, no variance reported | [2611.10719](https://arxiv.org/abs/2611.10719) Table 7 | fixed (was "within noise", which the paper doesn't say) |
| CannyForge v0.3.1: composite 0.924 → 0.962; Pass³ 67% → 87%; 15 scenarios | [release post](https://cannyforge.dev/cannyforge-v031-fsi-benchmark/) | ok |
| ~~CannyForge: "55–75% on held-out FSI-80"~~ | conflicts with the published release | **removed** |
