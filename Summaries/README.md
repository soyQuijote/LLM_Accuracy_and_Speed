# LLM Accuracy and Speed Research - Paper Summaries Index

**Generated:** December 19, 2025  
**Total Papers:** 12 (10 main + 2 outside scope)

---

## Quick Navigation

### Main Research Papers (KV Cache & LLM Efficiency)

| #   | Paper                                                                                | Key Focus                                      | Tags                           |
| --- | ------------------------------------------------------------------------------------ | ---------------------------------------------- | ------------------------------ |
| 01  | [Cross-Layer KV Sharing](01_Cross-Layer_KV_Sharing.md)                               | Unified framework for KV sharing across layers | `KV-Cache` `Memory`            |
| 02  | [Activation-Aware Probe-Query](02_Activation-Aware_Probe-Query.md)                   | Long-context KV retrieval via anchor tokens    | `Long-Context` `Retrieval`     |
| 03  | [Batch-Max](03_Batch-Max.md)                                                         | Higher throughput via P&D compression          | `Throughput` `Batch`           |
| 04  | [MDEval](04_MDEval.md)                                                               | Markdown awareness benchmark for LLMs          | `Benchmark` `Formatting`       |
| 05  | [Shadow in the Cache](05_Shadow_in_the_Cache.md)                                     | Privacy risks and defense for KV-cache         | `Security` `Privacy`           |
| 06  | [ShadowKV](06_ShadowKV.md)                                                           | Low-rank key cache with CPU offloading         | `KV-Cache` `Offloading`        |
| 07  | [SpeCache](07_SpeCache.md)                                                           | Speculative KV caching with CPU offload        | `Offloading` `Speculative`     |
| 08  | [Table Meets LLM](08_Table_Meets_LLM.md)                                             | LLM structural understanding of tables         | `Benchmark` `Tables`           |
| 09  | [Towards Efficient KV Cache Management](09_Towards_Efficient_KV_Cache_Management.md) | Prefix prefilling infrastructure analysis      | `Infrastructure` `Distributed` |
| 10  | [WeightedKV](10_WeightedKV.md)                                                       | Value merging for KV cache compression         | `Compression` `Merging`        |

### Outside Scope Papers

| Paper                                        | Key Focus                            | Tags               |
| -------------------------------------------- | ------------------------------------ | ------------------ |
| [ReaderLM-v2](_Outside_Scope/ReaderLM-v2.md) | HTML to Markdown/JSON conversion     | `SLM` `Extraction` |
| [SEALQA](_Outside_Scope/SEALQA.md)           | Search-augmented reasoning benchmark | `Benchmark` `RAG`  |

---

## Papers by Category

### 🔧 KV Cache Optimization

- [Cross-Layer KV Sharing](01_Cross-Layer_KV_Sharing.md) - Layer sharing strategies
- [Activation-Aware Probe-Query](02_Activation-Aware_Probe-Query.md) - Smart KV retrieval
- [Batch-Max](03_Batch-Max.md) - Throughput via batch optimization
- [SpeCache](07_SpeCache.md) - Speculative prefetching
- [WeightedKV](10_WeightedKV.md) - Value merging approach
- [Towards Efficient KV Cache Management](09_Towards_Efficient_KV_Cache_Management.md) - Distributed systems

### 🔒 Security & Privacy

- [Shadow in the Cache](05_Shadow_in_the_Cache.md) - Attack vectors and KV-Cloak defense

### 📊 Benchmarks & Evaluation

- [MDEval](04_MDEval.md) - Markdown output quality
- [Table Meets LLM](08_Table_Meets_LLM.md) - Tabular understanding
- [SEALQA](_Outside_Scope/SEALQA.md) - Search-augmented reasoning

### 🛠️ Practical Tools

- [ReaderLM-v2](_Outside_Scope/ReaderLM-v2.md) - Web content extraction

---

## Common Tags Reference

| Tag                        | Description                     | Papers                     |
| -------------------------- | ------------------------------- | -------------------------- |
| `#KV-Cache`                | Key-Value cache optimization    | 01, 02, 03, 05, 07, 09, 10 |
| `#Benchmark`               | Evaluation benchmarks           | 04, 08, SEALQA             |
| `#Training-Free`           | No additional training required | 02, 07, 10                 |
| `#Long-Context`            | Extended context handling       | 02, 07, 10                 |
| `#Memory-Optimization`     | Memory efficiency               | 01, 03, 07                 |
| `#Throughput-Optimization` | Inference speed                 | 03, 07                     |
| `#Security`                | Privacy and security            | 05                         |

---

## Summary Statistics

- **KV Cache papers:** 7
- **Benchmark papers:** 3
- **Security papers:** 1
- **Extraction tools:** 1
- **Papers with code:** Multiple (see individual summaries)
