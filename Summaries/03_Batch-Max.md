# Batch-Max: Higher LLM Throughput using Larger Batch Sizes and KV Cache Compression

**Authors:** Michael R. Metel, Boxing Chen, Mehdi Rezagholizadeh  
**Institutions:** Huawei Noah's Ark Lab, Advanced Micro Devices, Inc.  
**Date:** July 2025  
**Conference:** ES-FoMo III Workshop at ICML 2025  
**arXiv:** 2412.05693v3

---

## Tags

`#KV-Cache` `#Throughput-Optimization` `#Batch-Processing` `#Memory-Efficiency` `#Prefilling` `#Decoding`

---

## Summary

Batch-Max presents a novel approach to maximizing LLM inference throughput by challenging the conventional practice of only compressing KV cache during the decoding phase. The paper demonstrates that for scenarios with limited GPU memory where input context exceeds generation length (such as summarization or in-context learning), compressing the KV cache during both prefilling and decoding (P&D) enables significantly larger batch sizes and consequently higher throughput.

The key insight is that when sequence length s exceeds the KV cache budget |kv| and compression only occurs during decoding, the GPU memory allocated for (s - |kv|)b KV pairs during prefilling remains idle during decoding. This fundamentally limits the maximum batch size b that can be utilized. By restricting KV cache size to |kv| during both phases, P&D compression enables higher GPU utilization through increased batch sizes.

The authors acknowledge three new challenges introduced by prefilling compression: (1) slower prefilling due to block-wise processing with KV eviction algorithms, (2) KV pair error after the first block where non-evicted pairs are computed using compressed cache of past tokens, and (3) suboptimal KV pair eviction since all input prompt KV pairs cannot be observed before making eviction decisions.

Batch-Max implements P&D KV cache eviction through a specific algorithm that processes tokens in blocks, evicting p KV pairs every p tokens once the cache reaches maximum size. The method was evaluated against decoding-only compression baselines across different tasks, LLM architectures, and GPU models. Results demonstrate 44.0% higher throughput on average compared to an upper bound on decoding-only compression throughput, while maintaining accuracy within 2.2% of the full KV cache model.

The paper also compares against existing eviction policies including H2O, SqueezeAttention, FastGen, SnapKV, Scissorhands, TOVA, SimLayerKV, and EasyKV's RoCo method, providing comprehensive benchmarking of KV cache compression strategies.

---

## Key Findings

- P&D compression enables 44% higher throughput than decoding-only approaches
- Accuracy maintained within 2.2% of full KV cache models
- Larger batch sizes offset any slowdown from block-wise prefilling
- Particularly effective for summarization and long-context tasks

---

## Relevance

Critical for production deployments where throughput optimization under memory constraints is essential.
