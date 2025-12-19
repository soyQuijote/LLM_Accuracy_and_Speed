# WeightedKV: Attention Scores Weighted Key-Value Cache Merging for Large Language Models

**Authors:** Jian Yuan, Ziwei He, Haoli Bai, Jingwen Leng, Bo Jiang  
**Institutions:** Shanghai Jiao Tong University, Huawei Noah's Ark Lab  
**Date:** March 2025  
**arXiv:** 2503.01330v1

---

## Tags

`#KV-Cache` `#Cache-Compression` `#Value-Merging` `#Training-Free` `#Attention-Mechanism` `#Long-Context`

---

## Summary

WeightedKV proposes a novel, training-free approach to KV cache compression that addresses a fundamental limitation of existing eviction-based methods: the permanent loss of valuable information. Through singular value decomposition (SVD) analysis, the authors discover a crucial asymmetry between keys and values—while keys exhibit strong low-rank properties (information is redundant), values show a much heavier tail in their singular value distribution (information is distributed more evenly). This insight suggests that while discarding keys may be acceptable, simply evicting values risks losing crucial contextual information.

The core innovation of WeightedKV is to discard the keys of less important tokens while merging their values into neighboring tokens via a convex combination weighted by their average attention scores. This approach ensures that retained keys serve as "anchors" that guide the generation process, while merged values provide a rich contextual backdrop that preserves information from discarded tokens.

The convex combination of values is not arbitrary—it derives from a theoretical analysis of how evicting keys and merging values can approximate an ideal merging that minimizes perturbations in the attention output. The authors also demonstrate that their value merging approach in a single step has only minimal impact on the attention score distribution in future decoding steps, validating the theoretical foundation.

The method contrasts with existing approaches in important ways. Unlike static cache management methods like StreamingLLM and LM-Infinite that evict KV pairs outside predefined scopes, and unlike dynamic methods like H2O, TOVA, and Scissorhands that remove pairs based on importance measures, WeightedKV takes a more nuanced approach that distinguishes between the treatment of keys and values. Compared to CaM (another value merging method), WeightedKV uses deterministic merging that accounts for token importance rather than probabilistic merging with constant scaling factors.

Experimental evaluation on four language modeling datasets (PG19, OpenWebText2, ProofPile, and ArXiv) demonstrates that WeightedKV achieves state-of-the-art perplexity for long text generation compared to all baselines, with particularly strong performance at lower budget ratios where compression is more aggressive.

---

## Key Findings

- Values contain more evenly distributed information than keys (SVD analysis)
- Weighted value merging preserves context better than simple eviction
- Achieves SOTA perplexity across four benchmarks
- Particularly effective under aggressive compression budgets

---

## Relevance

Valuable for practitioners needing KV cache compression without sacrificing generation quality in long-context scenarios.
