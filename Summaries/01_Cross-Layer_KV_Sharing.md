# A Systematic Study of Cross-Layer KV Sharing for Efficient LLM Inference

**Authors:** You Wu, Haoyi Wu, Kewei Tu  
**Institution:** ShanghaiTech University  
**Date:** February 2025  
**arXiv:** 2410.14442v2

---

## Tags

`#KV-Cache` `#Cross-Layer-Sharing` `#Efficient-Inference` `#Memory-Optimization` `#Transformer-Architecture`

---

## Summary

This paper presents a comprehensive, unified framework for systematically investigating cross-layer key-value (KV) sharing techniques in large language models (LLMs). The KV cache, which stores intermediate attention computations, represents a major memory bottleneck in LLM deployment. The authors propose a framework that unifies several existing methods—including Layer-Condensed KV Cache (LCKV), You Only Cache Once (YOCO), and Cross-Layer Attention (CLA)—while also introducing novel configurations that had not been previously explored.

The framework defines configurations by combining layer partitioning strategies (pizza, sandwich, lasagna) with target layer positioning options (bottom, top, middle). In the pizza partitioning, the first l-1 layers are designated as KV layers. The sandwich approach distributes KV layers at both the top and bottom of the transformer. The lasagna method uniformly divides layers into groups where KV sharing occurs within each group. For each partitioning strategy, the target layer from which other layers borrow KVs can be positioned at the bottom, middle, or top of the layer group.

The researchers conducted extensive experiments evaluating all nine possible configurations, measuring both generation throughput and performance on language modeling and downstream tasks. Their key findings reveal that when reducing KV cache size by 2×, most configurations achieve higher throughput than standard transformers while maintaining competitive performance. However, when pushing compression further, pairing queries from all layers with KVs from upper layers performs better, though this comes at the cost of additional training overhead and increased prefilling latency.

The study also addresses the challenge of cyclic dependencies that arise when using top or middle positioning for target layers. To resolve this, the authors follow the approach of masking the diagonal of the attention matrix, effectively dropping each token's attention to itself. This enables parallel training despite the sequential dependencies introduced by cross-layer sharing.

---

## Key Findings

- 2× KV cache reduction achievable with minimal performance loss
- Layer partitioning strategy significantly impacts throughput vs. accuracy tradeoffs
- Upper-layer KV pairing provides better compression at higher computational cost
- Framework unifies LCKV, YOCO, and CLA under common methodology

---

## Relevance

Essential reading for researchers working on memory-efficient LLM deployment and KV cache optimization strategies.
