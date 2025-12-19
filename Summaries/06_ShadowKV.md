# ShadowKV: KV Cache in Shadows for High-Throughput Long-Context LLM Inference

**Authors:** Hanshi Sun, Li-Wen Chang, Wenlei Bao, Size Zheng, Ningxin Zheng, Xin Liu, Harry Dong, Yuejie Chi, Beidi Chen  
**Institutions:** ByteDance Seed, Carnegie Mellon University  
**Date:** April 2025  
**arXiv:** 2410.21465v3  
**Project:** https://github.com/ByteDance-Seed/ShadowKV

---

## Tags

`#KV-Cache` `#Long-Context` `#CPU-Offloading` `#Low-Rank-Compression` `#Sparse-Attention` `#Throughput-Optimization`

---

## Summary

ShadowKV presents a high-throughput inference system for long-context LLMs that addresses the critical challenge of KV cache memory consumption while minimizing decoding latency. The system tackles three primary limitations of existing methods: accuracy degradation from KV eviction, inadequate memory reduction from sparse attention approaches, and significant latency overhead from naive CPU offloading strategies.

The key innovation stems from a crucial observation: pre-Rotary Position Embedding (RoPE) keys are exceptionally low-rank compared to post-RoPE keys, values, and weight matrices. The authors demonstrate that pre-RoPE keys can be compressed by over 6× without accuracy degradation. Importantly, while pre-RoPE keys lack significant low-rank similarities across different sequences, a sequence and its continuation strongly share low-rank subspaces, enabling high compression rates within each sequence.

ShadowKV's architecture stores low-rank key cache projections on the GPU while offloading the full value cache to CPU memory, dramatically reducing GPU memory footprint. During decoding, the system employs an accurate KV selection strategy using "landmarks"—compressed mean values of post-RoPE key chunks—to identify important tokens with only 1.56% sparse budget. A small number of outlier chunks (0.2-0.3%) that exhibit low cosine similarity with adjacent tokens are stored as static cache on the GPU to preserve accuracy.

To minimize decoding latency, ShadowKV uses CUDA multi-streams to overlap key cache reconstruction with value cache fetching from CPU, achieving an effective bandwidth exceeding 7 TB/s—far beyond the 31.5 GB/s PCIe limit. This approach reduces data fetching overhead by 2× compared to naive offloading while concealing key cache reconstruction latency.

Extensive experiments across models including Llama-3.1-8B, Llama-3-8B-1M, GLM-4-9B-1M, Yi-9B-200K, Phi-3-Mini-128K, and Qwen2-7B-128K on benchmarks like RULER, LongBench, and Needle In A Haystack demonstrate that ShadowKV supports up to 6× larger batch sizes and boosts throughput by up to 3.04× on A100 GPUs without sacrificing accuracy—even surpassing theoretical infinite batch size performance under infinite GPU memory assumptions.

---

## Key Findings

- Pre-RoPE keys are 6× more compressible than post-RoPE keys or values
- Achieves 6× larger batch sizes and 3.04× throughput improvement
- 1.56% sparse KV budget sufficient with landmark-based selection
- Effective bandwidth >7 TB/s through computation-fetching overlap

---

## Relevance

State-of-the-art system for production deployment of long-context LLMs with sequences up to 1M tokens.
