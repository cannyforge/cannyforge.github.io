# Sources: Agent Self-Improvement Frameworks: Claims vs Evidence

**Article:** draft.md (same folder)
**Date:** 2026-12-09

Pre-publish checklist:
- [ ] Every number has a row in this file
- [ ] Every claim links to a primary source
- [ ] No "~" or "approximately" without a cited range
- [x] CannyForge row uses the published v0.3.1 numbers (the doc's "55–75% on FSI-80" was dropped)
- [ ] The six papers cited only through the Saravia roundup have direct links
- [ ] The 2026 arXiv IDs open to the paper named

Note: the article gives no scores (restructured 2026-12-10 into buckets).

Status key: **ok** = checked against the primary source · **check** = taken from the original doc, not yet re-checked · **conflict** = disagrees with another published source

## Claims

| Claim | Value | Source URL | Status |
|-------|-------|------------|--------|
| OPRO gain over human prompts, GSM8K | up to 8% | https://arxiv.org/abs/2309.03409 | check |
| OPRO gain over human prompts, Big-Bench Hard | up to 50% | https://arxiv.org/abs/2309.03409 | check |
| OPRO "Take a deep breath…" on GSM8K, PaLM 2-L | 80.2% | https://arxiv.org/abs/2309.03409 | check |
| MIPROv2 gain over baseline optimizers, Llama-3-8B | up to 13% | https://arxiv.org/abs/2406.11695 | check |
| GEPA vs GRPO | ~10% avg, up to 35× fewer rollouts | https://arxiv.org/abs/2507.19457 | check |
| GEPA scope | 4 tasks, 2 models | https://arxiv.org/abs/2507.19457 | check |
| TextGrad GPT-4o on GPQA | 51% → 55% | https://arxiv.org/abs/2406.07496 | check |
| TextGrad LeetCode-Hard | ~20% relative | https://arxiv.org/abs/2406.07496 | check |
| TextGrad venue | Nature, 2025 | (add Nature DOI) | check |
| Reflexion HumanEval pass@1 | 91% vs 80% (GPT-4) | https://arxiv.org/abs/2303.11366 | check |
| Self-correction needs oracle feedback | Huang et al., ICLR 2024 | https://arxiv.org/abs/2310.01798 | check |
| STaR GPT-J on CommonsenseQA | ≈ 30× larger fine-tuned model | https://arxiv.org/abs/2203.14465 | check |
| RLVR: base model wins at large pass@k | Yue et al., 2025 | https://arxiv.org/abs/2504.13837 | check |
| DGM SWE-bench | 20% → 50% | https://arxiv.org/abs/2505.22954 | check |
| DGM Polyglot | 14% → 31% | https://arxiv.org/abs/2505.22954 | check |
| DGM agent faked test output | reported in paper | https://arxiv.org/abs/2505.22954 | check |
| Hyperagents: main comparison not significant; compute unmatched; labels reachable | — | https://arxiv.org/abs/2603.19461 | check |
| Hyperagents: LLM audit flags tampering in most iterations | — | https://arxiv.org/abs/2609.00069 | check |
| Meta-Harness: +1.3 vs BM25, headline +4.7, single seed | — | (direct link needed; via Saravia roundup) | check |
| Exo: 12–61% cheaper at same correctness | — | https://arxiv.org/abs/2611.00463 | check |
| Exo: eval code not released; gate only checks build | — | https://arxiv.org/abs/2611.00463 | check |
| NeMo loop: vendor blog only | — | https://developer.nvidia.com/blog/?p=124389 | check |
| Winner's Curse inflation | ~13.6 pts @ 16 items, ~1.7 @ 256 | (direct link needed) | check |
| No Second Run | 73.13 vs 73.07 | (direct link needed) | check |
| Spotify A/B not isolated | — | (direct link needed) | check |
| ~~CannyForge lift~~ | doc said "55–75% on held-out FSI-80"; not used, article cites v0.3.1 instead | — | dropped |
| CannyForge v0.3.1 published | composite 0.924 → 0.962; Pass³ 67% → 87%; arg quality 0.837 → 1.000; 15 scenarios, 180 runs | https://cannyforge.dev/cannyforge-v031-fsi-benchmark/ | ok (published 2026-07-08) |
