# Towards Efficient Key-Value Cache Management for Prefix Prefilling in LLM Inference

**Authors:** Yue Zhu, Hao Yu, Chen Wang, Zhuoran Liu, Eun Kyung Lee  
**Institution:** IBM T. J. Watson Research Center  
**Date:** May 2025  
**Conference:** IEEE Cloud 2025  
**arXiv:** 2505.21919v1

---

## Tags

`#KV-Cache` `#Prefix-Prefilling` `#Distributed-Systems` `#Metadata-Management` `#RAG` `#Infrastructure`

---

## Summary

This paper analyzes the critical gap between LLM inference workload requirements and existing key-value store solutions for KV cache management. As LLMs with extended context windows become prevalent, efficient Key-Value Cache (KVC) management is essential for optimizing inference performance. Workloads like Retrieval-Augmented Generation (RAG) and agent-based systems exhibit high cache reusability, making efficient caching critical for reducing redundancy and improving latency.

The authors analyze real-world KVC access patterns using publicly available traces from Mooncake's production LLM applications. Their analysis reveals fundamentally different access patterns from traditional key-value store workloads: (1) high temporal locality for both recent and initial tokens, (2) substantial initial token reusability across requests, and (3) the need for a combination of range queries and random access operations. Specifically, over 75% of requests have a block hit rate exceeding 50%, and 86.8% of blocks within each request are sequential.

Current key-value stores like Redis (used in MoonCake), FoundationDB (used in DeepSeek 3FS), and state-of-the-art RDMA-based systems like CHIME and Sherman are not optimized for these unique characteristics. While solutions like Mooncake, LMCache, IMPRESS, and DeepSeek 3FS aim to reduce redundant KVC computation and improve time-to-first-token (TTFT), they rely on conventional metadata management approaches not tailored for prefix prefill workloads.

The experimental evaluation compares CHIME, Sherman, and Redis on the production traces using 100 Gbps Ethernet connections. Results show Redis exhibits significantly higher latency compared to CHIME and Sherman for both range queries and search operations, primarily due to Redis's high operational overhead as a full database. However, despite CHIME's advantages in YCSB benchmarks, none of the tested systems are fully optimized for the mixed sequential and random access patterns characteristic of LLM prefix prefill workloads.

The paper concludes that there is an urgent need for developing tailored KVC management systems that efficiently support the combination of range queries and random accesses while leveraging the intrinsic locality in LLM inference workloads.

---

## Key Findings

- 75%+ of requests have >50% KV block hit rate, indicating high reusability
- 86.8% of blocks within requests are sequential, enabling range query optimization
- Existing key-value stores are not optimized for LLM prefix prefill patterns
- Need for specialized distributed caching systems for LLM workloads

---

## Relevance

Important for infrastructure engineers designing scalable LLM serving systems and distributed KV cache solutions.
