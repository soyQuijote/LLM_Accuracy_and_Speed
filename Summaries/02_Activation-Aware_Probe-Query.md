# Activation-aware Probe-Query: Effective Key-Value Retrieval for Long-Context LLMs Inference

**Authors:** Qingfa Xiao, Jiachuan Wang, Haoyang Li, Cheng Deng, Jiaqi Tang, Shuangyin Li, Yongqi Zhang, Jun Wang, Lei Chen  
**Institutions:** HKUST (Guangzhou), HKUST, HK PolyU, South China Normal University, UCL  
**Date:** February 2025  
**arXiv:** 2502.13542v1

---

## Tags

`#KV-Cache` `#Long-Context` `#Retrieval` `#Attention-Mechanism` `#Training-Free` `#Inference-Efficiency`

---

## Summary

This paper introduces ActQKV, a training-free approach for efficient long-context LLM inference that addresses the critical challenge of retrieving relevant key-value (KV) pairs from massive cached context. As LLMs increasingly handle extended contexts, the quadratic computational complexity O(N²) of attention mechanisms creates severe efficiency bottlenecks, particularly during inference where each new token generation triggers expensive computations across the entire context.

The core innovation lies in the activation-aware probe-Query mechanism. The authors observed that existing sliding window approaches fail to effectively retrieve relevant KV pairs because attention becomes distracted by massive candidate pairs, resulting in "nondescript" probe-Query representations that cannot distinguish semantically important tokens. Their key insight is that only a subset of "anchor tokens" within each context window plays a dominant role in representing the probe-Query for retrieval.

ActQKV introduces a window-level activation-aware strategy that monitors the fluctuation of query values for each token during inference. The method identifies tokens with prominent "Activation Bias"—characterized by outlier activation features—and designates these activated query vectors to dominate the probe-Query representation. This approach aligns more closely with state-of-the-art embedding models like BGE-M3 for semantic representation.

The system operates in two stages: KV matching and KV recall. During matching, the probe-Query is constructed for each context window to retrieve relevant KV pairs in a streaming manner. During recall, a dynamic KV cut-off mechanism adjusts the number of selected pairs based on information density across layers. This is particularly important during decoding, where sensitivity to factual correctness means irrelevant KV pairs can cause hallucinations and degrade output quality.

Experimental results on LongBench and ∞ Benchmarks demonstrate state-of-the-art performance with competitive inference quality and resource efficiency, reducing complexity from O(N² + MN²) to O(kN + kM) where k represents the retrieved KV pairs.

---

## Key Findings

- Anchor tokens with high Activation Bias are critical for effective KV retrieval
- Dynamic KV cut-off mechanism improves recall while reducing irrelevant pairs
- Achieves SOTA performance on long-context benchmarks without training
- Successfully addresses attention distraction in sparse attention patterns

---

## Relevance

Highly relevant for practitioners deploying LLMs on long-context tasks requiring efficient memory management.
